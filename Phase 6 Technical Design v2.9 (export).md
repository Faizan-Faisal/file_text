Phase 6 Technical Design

v2.9 · 2026-12-12 · Design Review Only

Overview

[§01 Executive Summary](#s01) [§02 Architecture Findings](#s02) [§03 Implementation Findings](#s03) [§04 Scope](#s04) [§05 Out of Scope](#s05)

Instructor Management

[§06 Instructor Management](#s06) [§07 Department Association](#s07) [§08 Cross-Dept Workflow](#s08)

Assignment Lifecycle

[§09 Assignment Lifecycle](#s09) [§10 Replacement Workflow](#s10) [§11 Content Ownership & Access](#s11) [§12 Semester Restrictions](#s12) [§13 Archival Visibility](#s13)

Import & Notifications

[§14 Bulk Import](#s14) [§15 Notifications](#s15)

Authorization & API

[§16 Authorization Matrix](#s16) [§17 Permissions](#s17) [§18 Database Design](#s18) [§19 Constraints & Indexes](#s19) [§20 API Endpoints](#s20)

Implementation

[§21 Audit Events](#s21) [§22 Concurrency](#s22) [§23 Error Handling](#s23) [§24 Testing](#s24) [§25 Phase 7 Deps](#s25) [§26 Milestones](#s26) [§27 Risks](#s27) [§28 Decisions Log](#s28)

v2.9 · Design Review Only

# Phase 6 — Teaching Assignment Management

Technical Design Report · v2.9 One Targeted Correction

**Project:** NUML University Management System **Phase:** 6 of \~10 **Status:** Awaiting Implementation Approval **Date:** 2026-12-12

Safety Constraints — Absolute

- Do NOT run migrations against the development database (`numl_sums`).
- Do NOT drop, truncate, reset, or delete development database data.
- Do NOT run VALIDATE CONSTRAINT without explicit approval.
- Do NOT commit without explicit user approval.
- Keep `ck_bulk_sessions_terminal_invariant` (Phase 5) as NOT VALID.
- Do NOT modify `frontend/package-lock.json`.
- Do NOT implement Phase 6. This is a design document only.

## §01 Executive Summary

Phase 6 delivers the teaching assignment management system: instructor department membership, offer-based assignment lifecycle, replacement workflows, in-portal and email notifications, bulk CSV import, and student-facing assigned-instructor visibility.

### v2.9 Corrections (Targeted)

| # | Correction | Sections Affected |
| --- | --- | --- |
| C1 | **N≥3 same-transaction limitation was incorrect and is removed.** With `ORDER BY eff.start_date DESC, sp.started_at DESC, sp.ended_at DESC NULLS FIRST`, the final row in any same-transaction correction chain always wins: while current, its `ended_at IS NULL` (NULLS FIRST); after being superseded in a later transaction, its `ended_at = T_tx2 > T_tx` (DESC). The unordered tie among intermediate rows is irrelevant — LIMIT 1 never reaches them. The "application invariant" note was also replaced: the actual service enforces one correction per transaction structurally (one HTTP request → one `correct_placement` call → one close + one insert + one commit), so same-transaction chaining cannot occur through the API. Report header date corrected from 2026-12-04 to 2026-12-12. | §20, §24, §25, §26 |

### All Prior Decisions Preserved

- v2.8: `sp.ended_at DESC NULLS FIRST` added as third ORDER BY key for placement selection tie-breaking. N≥3 limitation noted (now corrected in v2.9).
- v2.7: StudentPlacement timezone semantics: `ended_at` TIMESTAMPTZ vs `start_date` DATE; institutional timezone Asia/Karachi; `req.start_date::timestamp AT TIME ZONE 'Asia/Karachi'` cast.
- v2.6: Case A FOR SHARE callout corrected; student endpoint historical placement selection documented.
- v2.5: Case E orderings corrected; PostgreSQL UPDATE locking clarified; semester CSV column removed; TEACHING_OFFER_CANCELLED covers emergency notification; StudentPlacement confirmed as data source.
- v2.4: NULL cancelled_reason bypass fixed; MAIN_ADMIN in notifications/audit; offer-creation term-status lock (Case E).
- v2.3: SQL AND/OR precedence fix; MAIN_ADMIN normal cancel restricted to UPCOMING/ACTIVE; SKIPPED removed.
- v2.2: Bulk CSV program column; lower(btrim(subject_name)) indexes; Concurrency Cases A–D; emergency cancel for stranded PENDING_OFFERs.
- v2.1: One pending offer per slot; replaces_assignment_id; DepartmentStaffPermission delegation; six open questions resolved.

### All v2.1 Decisions Preserved

- HOD creates PENDING_OFFER; instructor accepts → ACTIVE or declines → DECLINED.
- One pending offer per teaching slot (section + term + normalized subject) at any time.
- Cross-department teaching allowed: INSTRUCTOR role only, no InstructorDepartment membership required.
- COMPLETED = frozen (all assignment changes blocked). ARCHIVED = frozen + operational content hidden.
- In-portal Notification rows written synchronously; email at-most-once via BackgroundTasks.
- Bulk import creates PENDING_OFFER rows only — never direct ACTIVE assignments.
- All six v2.1 open questions remain resolved (see §28).

## §02 Existing Architecture Findings

- FastAPI modular monolith, SQLAlchemy 2.0 sync, `autoflush=False`, `expire_on_commit=False`.
- PostgreSQL READ COMMITTED isolation with parent-first row locking convention.
- All models use `BaseModel` (provides `id` UUID PK, `created_at`, `updated_at`).
- No InstructorProfile table. Instructor = `users` row + INSTRUCTOR in `user_roles`.
- Two-layer authorization: `instructor_departments` = administrative scope; `teaching_assignments` = teaching resource scope.
- Email via `schedule_email(background_tasks, sender, message)` — at-most-once, no retry queue, failures logged.
- Redis client exists but no job workers (no RQ, no Celery). No persistent retry infrastructure.
- No in-portal notification table exists — must be created as Phase 6 deliverable.
- `COURSE_ASSIGN_INSTRUCTOR` permission exists and is seeded to HOD.
- DepartmentStaffPermission system exists for role-bound permission delegation to DEPARTMENT_STAFF. `DepartmentScopeRepository._staff_assignment_grants()` already checks this.
- Section model: `program_id FK→programs`; programs have `department_id FK→departments`. Section has NO term_id — sections persist across terms.
- Section uniqueness: `UniqueConstraint(program_id, semester_level, lower(name))`. Sections with the same name can exist in the same program at different semester levels.

Gap: DepartmentScopeRepository Missing is_active Filter

`user_has_department_permission()` INSTRUCTOR branch checks InstructorDepartment WITHOUT `is_active` filter. After Phase 6 adds `is_active`, this method must be updated in M1. Mandatory — see §07.

## §03 Current Implementation Findings

### InstructorDepartment Table (Current State)

```
-- Current instructor_departments:
-- id, user_id FK→users CASCADE, department_id FK→departments RESTRICT,
-- created_at, updated_at
-- UniqueConstraint(user_id, department_id)
-- MISSING: is_active, assigned_by_user_id
```

### Permission Catalogue Gaps

| Permission | Exists? | Action |
| --- | --- | --- |
| `course.assign_instructor` | YES — HOD | Reuse for all HOD/staff write operations |
| `instructor.view` | NO | Add Phase 6 |
| `instructor.manage` | NO | Add Phase 6 |
| `teaching_assignment.view` | NO | Add Phase 6 |

### Audit Constants Gaps

The following must be added to `backend/app/modules/audit/constants.py`:

```
-- AuditAction additions (exact string values):
INSTRUCTOR_DEPT_ADDED               = "instructor_dept.added"
INSTRUCTOR_DEPT_DEACTIVATED         = "instructor_dept.deactivated"
INSTRUCTOR_DEPT_REACTIVATED         = "instructor_dept.reactivated"
TEACHING_OFFER_CREATED              = "teaching.offer_created"
TEACHING_OFFER_ACCEPTED             = "teaching.offer_accepted"
TEACHING_OFFER_DECLINED             = "teaching.offer_declined"
TEACHING_OFFER_CANCELLED            = "teaching.offer_cancelled"
TEACHING_ASSIGNMENT_CANCELLED       = "teaching.assignment_cancelled"
TEACHING_ASSIGNMENT_REPLACED        = "teaching.assignment_replaced"
TEACHING_OFFER_EMERGENCY_CANCELLED  = "teaching.offer_emergency_cancelled"  -- NEW v2.2
TEACHING_BULK_UPLOADED              = "teaching.bulk_uploaded"
TEACHING_BULK_CONFIRMED             = "teaching.bulk_confirmed"
TEACHING_BULK_COMPLETED             = "teaching.bulk_completed"

-- AuditEntityType additions:
INSTRUCTOR_DEPARTMENT = "instructor_department"
TEACHING_ASSIGNMENT   = "teaching_assignment"
BULK_TEACHING_SESSION = "bulk_teaching_session"
```

## §04 Phase 6 Scope

1. **Instructor department membership management** — HOD adds/deactivates instructors; `is_active` filter on scope checks updated in M1.
2. **Teaching assignment offer lifecycle** — HOD creates one PENDING_OFFER per slot; instructor accepts (→ ACTIVE) or declines (→ DECLINED); HOD can cancel within UPCOMING/ACTIVE terms (→ CANCELLED).
3. **Replacement workflow** — HOD creates new offer to Teacher B; Teacher A remains ACTIVE until Teacher B accepts; atomic REPLACED/ACTIVE swap.
4. **In-portal and email notifications** — new Notification table; instructor notified on offer; HOD notified on response.
5. **Assignment history** — terminal states preserved permanently; `replaces_assignment_id` tracks explicit replacement chain.
6. **Bulk CSV import** — M1/M2/M3 pattern; creates PENDING_OFFER rows only; section resolved by Department + Program + Section.
7. **Student-facing assigned-instructor view** — students see the ACTIVE instructor for their section in the requested term. Data source: `student_placements` (Phase 4). Supports current and historical terms via date-ordered placement selection (see §20 and §25). No Phase 8 enrollment dependency.
8. **Content ownership invariant** — `created_by_user_id` preserved through replacement; Teacher B gains resource access; Teacher A loses active teaching access.
9. **Emergency cancellation** (MAIN_ADMIN only) — cancellation of stranded PENDING_OFFERs in COMPLETED/ARCHIVED terms, separately audited.

### Validation Rules (V-Rules)

| Rule | Check | Enforced At |
| --- | --- | --- |
| V1 | Instructor user exists and `users.is_active = TRUE` | Service layer |
| V2 | User has INSTRUCTOR system role (no InstructorDepartment check — cross-dept allowed) | Service layer |
| V3 | Section exists and `sections.is_active = TRUE` | Service layer |
| V4 Updated v2.4 | Term exists and status ∈ {UPCOMING, ACTIVE} (COMPLETED and ARCHIVED both blocked) | Checked inside the offer-creation transaction using SELECT FOR SHARE on the academic_terms row (see §22-E), AND again inside the acceptance transaction (see §22-A). Both checks are inside their respective transaction boundaries to prevent concurrent term-status changes from bypassing validation. |
| V5 Updated v2.2 | No existing PENDING_OFFER for **(section_id, term_id, lower(btrim(subject_name)))** — one pending offer per slot regardless of instructor | Partial unique index (DB) + service pre-check; service must btrim+lower subject_name before comparison |
| V6 | At acceptance: if existing ACTIVE row for (section_id, term_id, lower(btrim(subject_name))) exists → replacement path, not conflict | Service layer, atomic transaction (see §22) |
| V7 | `btrim(subject_name)` length ≥ 1 | DB CHECK + service layer |
| V8 Updated v2.2 | Bulk import: (a) CSV department + program + section identifies exactly one section — error if 0 or >1 matches; (b) identified section's actual department matches the CSV department value | Bulk service layer during M1 validation |

## §05 Explicit Out-of-Scope Items

- **Course catalog / Course model** — subject_name is free text until Phase 7.
- **Assignment editing after ACTIVE** — ACTIVE assignments are immutable; cancel and re-offer to change subject/section.
- **Content item implementation** (grades, attendance, assignments) — Phases 9/10; Phase 6 establishes the content ownership and access invariant as an architectural rule only.
- **Redis-backed notification queue** — email remains at-most-once BackgroundTasks; a persistent queue is a future enhancement identified in §27.
- **Frontend implementation** — backend only.
- **InstructorProfile extension** — no separate profile table.
- **Instructor self-registration for departments** — only HOD/MAIN_ADMIN can add.

## §06 Instructor Management Design

Instructor identity = `users` row (`is_active = TRUE`) + INSTRUCTOR in `user_roles`.

### Instructor Account Deactivation (Definitive)

Decision (Closed)

- Deactivated instructor cannot log in and cannot accept or decline pending offers.
- Existing PENDING_OFFER rows remain recorded — not auto-cancelled.
- Existing ACTIVE TeachingAssignment records remain recorded as historical fact.
- Department arranges replacement through the normal workflow.
- Setting `users.is_active = FALSE` does NOT trigger any cascade on `teaching_assignments`.

### Instructor Listing for HOD

HOD searches all users with INSTRUCTOR role (global user search filtered by role). InstructorDepartment membership is NOT required to create an offer — it is administrative tracking only.

## §07 Department Association Design

### InstructorDepartment Changes (Phase 6 Additions)

```
-- New columns on instructor_departments:
ALTER TABLE instructor_departments
  ADD COLUMN is_active           BOOLEAN NOT NULL DEFAULT TRUE,
  ADD COLUMN assigned_by_user_id UUID REFERENCES users(id) ON DELETE RESTRICT;

CREATE INDEX ix_instructor_depts_dept_active
  ON instructor_departments(department_id, user_id) WHERE is_active = TRUE;
CREATE INDEX ix_instructor_depts_user_active
  ON instructor_departments(user_id) WHERE is_active = TRUE;
```

M1 Mandatory: Update DepartmentScopeRepository

After adding `is_active`, `DepartmentScopeRepository.user_has_department_permission()` MUST add `InstructorDepartment.is_active == True` to its INSTRUCTOR branch. Mandatory in M1.

### InstructorDepartment Operations

| Operation | Who | Effect on Teaching Assignments |
| --- | --- | --- |
| Add instructor to department | HOD (own dept), MAIN_ADMIN (any) | None — administrative only |
| Deactivate instructor from department | HOD (own dept), MAIN_ADMIN (any) | None — does NOT cancel assignments |
| Reactivate instructor in department | HOD (own dept), MAIN_ADMIN (any) | None |

## §08 Cross-Department Workflow

Confirmed: Cross-Department Teaching Allowed

An instructor from Department A may teach in Department B. Requirements: INSTRUCTOR role + active user. No InstructorDepartment row in the target department is required or checked.

### Two-Layer Authorization Model

| Layer | Table | Grants Access To |
| --- | --- | --- |
| Administrative scope | `instructor_departments` | Department-level visibility for instructors who belong to that department administratively |
| Teaching resource scope | `teaching_assignments` (ACTIVE) | Specific section actions (attendance, grades, materials) — regardless of InstructorDepartment membership |

These two scopes are independent. An ACTIVE cross-department TeachingAssignment grants access only to the specific section being taught — not full department-level administrative access.

## §09 Teaching Assignment Lifecycle

### Status Enum

| Status | Meaning | Terminal? |
| --- | --- | --- |
| PENDING_OFFER | HOD created offer; awaiting instructor response | No |
| ACTIVE | Instructor accepted; currently teaching | No (→ REPLACED or CANCELLED) |
| DECLINED | Instructor declined | Yes |
| CANCELLED | Cancelled by authorized party | Yes |
| REPLACED | Superseded by new instructor accepting an offer | Yes |

### Allowed Transitions Updated v2.2

| From | To | Actor | Condition |
| --- | --- | --- | --- |
| PENDING_OFFER | ACTIVE | Instructor (self only) | Term status ∈ {UPCOMING, ACTIVE} at acceptance time (checked inside transaction — see §22-A) |
| PENDING_OFFER | DECLINED | Instructor (self only) | Always allowed regardless of term status |
| PENDING_OFFER | CANCELLED | HOD (dept scope), AUTH DEPT_STAFF, or MAIN_ADMIN | Term status ∈ {UPCOMING, ACTIVE}; `cancelled_reason` required. MAIN_ADMIN has global scope; HOD/DEPT_STAFF restricted to their department. |
| PENDING_OFFER | CANCELLED (emergency) | MAIN_ADMIN only | Term status ∈ {COMPLETED, ARCHIVED} only; `cancelled_reason` + `emergency_reason` required; logged as TEACHING_OFFER_EMERGENCY_CANCELLED. Cannot be used in UPCOMING/ACTIVE terms. |
| ACTIVE | REPLACED | System only (§10 atomic swap) | Only during replacement acceptance transaction |
| ACTIVE | CANCELLED | HOD (dept scope), AUTH DEPT_STAFF, or MAIN_ADMIN | Term status ∈ {UPCOMING, ACTIVE}; `cancelled_reason` required; blocked if PENDING_OFFER exists for same slot. MAIN_ADMIN has global scope. ACTIVE assignments cannot be cancelled in COMPLETED/ARCHIVED terms by any role. |

Normal vs Emergency Cancellation

Normal cancellation (by HOD, authorized DEPT_STAFF, or MAIN_ADMIN) is restricted to UPCOMING or ACTIVE terms. The difference between roles is scope: HOD/DEPT_STAFF are limited to their department; MAIN_ADMIN has global scope. When a term is COMPLETED or ARCHIVED, normal cancellation is blocked for all roles. MAIN_ADMIN may then use the emergency-cancel endpoint, but only for stranded PENDING_OFFER rows — not for ACTIVE assignments.

### Assignment Detail Field Sources

| Display Field | Source |
| --- | --- |
| Subject / course name | `teaching_assignments.subject_name` |
| Course code | `teaching_assignments.subject_code` (nullable) |
| Program | `sections.program_id → programs.name` |
| Section | `sections.name` |
| Semester | `academic_terms.name` (e.g. "Fall 2026") |
| Department offering the subject | `sections.program_id → programs.department_id → departments.name` |
| Assignment status | `teaching_assignments.status` |
| Assigned by | `teaching_assignments.offered_by_user_id → users.first_name + last_name` |
| Assignment date | `teaching_assignments.created_at` |
| Previous instructor (if replacement) | `teaching_assignments.replaces_assignment_id → instructor_id → users.first_name + last_name` |

## §10 Replacement Workflow

Teacher A is ACTIVE for slot X. HOD creates an offer to Teacher B → one PENDING_OFFER row for slot X. Teacher A continues teaching. On Teacher B's acceptance, an atomic transaction sets Teacher A → REPLACED and Teacher B → ACTIVE.

One Pending Offer Per Slot

Only one PENDING_OFFER may exist per teaching slot at any time (V5). The HOD cannot create two simultaneous competing replacement offers to two different instructors for the same slot.

### replaces_assignment_id

- Self-referencing FK: `teaching_assignments.replaces_assignment_id → teaching_assignments.id ON DELETE RESTRICT`
- Set atomically during acceptance when a replacement occurs; NULL for first-assignment rows.
- Chains: C.replaces_assignment_id → B.id → B.replaces_assignment_id → A.id

### Atomic Replacement Transaction

```
BEGIN;

-- 1. Lock AcademicTerm to prevent concurrent term-status change:
SELECT status FROM academic_terms
  WHERE id = :term_id FOR SHARE;
-- If status NOT IN ('UPCOMING', 'ACTIVE'): ROLLBACK; raise 400.

-- 2. Lock PENDING_OFFER row (Teacher B):
SELECT id, instructor_id, section_id, term_id, subject_name, status
  FROM teaching_assignments
  WHERE id = :offer_id AND status = 'PENDING_OFFER'
  FOR UPDATE;
-- If status ≠ PENDING_OFFER: ROLLBACK; raise 422.

-- 3. Find and lock existing ACTIVE row for same slot (if any):
SELECT id, instructor_id
  FROM teaching_assignments
  WHERE section_id = :section_id
    AND term_id    = :term_id
    AND lower(btrim(subject_name)) = lower(btrim(:subject_name))
    AND status = 'ACTIVE'
  FOR UPDATE;
-- None found → simple first-accept; skip Step 4.

-- 4 (replacement only): Set old ACTIVE → REPLACED:
UPDATE teaching_assignments
  SET status = 'REPLACED', updated_at = NOW()
  WHERE id = :old_active_id;

-- 5. Set PENDING_OFFER → ACTIVE:
UPDATE teaching_assignments
  SET status = 'ACTIVE',
      responded_at = NOW(),
      replaces_assignment_id = :old_active_id,  -- NULL if first-assign
      updated_at = NOW()
  WHERE id = :offer_id;

-- 6. Write Notification rows (in transaction).

-- Safety net: uq_ta_active_section_term_subject fires if two ACTIVE rows
--             would result — rolls back with IntegrityError → 409.

COMMIT;
-- After commit: schedule emails via BackgroundTasks (at-most-once).
```

### Content Ownership on Replacement

Invariant: Never Update created_by_user_id

The replacement transaction touches ONLY `teaching_assignments` and `notifications` rows. It must NOT UPDATE content tables. Content created by Teacher A retains Teacher A's `created_by_user_id` permanently.

## §11 Content Ownership and Resource Access

| Concept | Definition | After Replacement |
| --- | --- | --- |
| **1. Current teaching assignment owner** | Instructor with ACTIVE TeachingAssignment for the slot | Teacher B — full teaching-management access to the section through the ACTIVE assignment |
| **2. Original content creator** | `created_by_user_id` on a content item (Phase 9/10) | Remains Teacher A for items Teacher A created. Never changed. UI shows Teacher A as creator. |
| **3. Historical assignment owner** | Instructor whose row has status REPLACED or CANCELLED | Teacher A — historical record is permanent; no active teaching access is granted through a REPLACED row. |
| **4. Access to existing teaching resources** | Ability to view/use content already in the section | Teacher B gains access to ALL existing course content through the ACTIVE assignment. Teacher A loses access. |

- Teacher A's REPLACED row does NOT grant resource access.
- InstructorDepartment membership in the target department does NOT re-grant Teacher A access to the replaced slot's resources.
- Teacher A retains a view of their own personal assignment status history (their own row) for informational purposes only.
- Students retain uninterrupted access throughout and after a replacement.
- Phases 9/10 must implement `created_by_user_id` FK on content models per this invariant.

## §12 Semester Lifecycle Restrictions

### Term Status Rules Updated v2.2

| Term Status | Create Offer | Accept Offer | Decline Offer | Normal Cancel (All roles: HOD/STAFF/MAIN_ADMIN) | Emergency Cancel (MAIN_ADMIN only — stranded PENDING_OFFERs) |
| --- | --- | --- | --- | --- | --- |
| UPCOMING | YES | YES | YES | YES (MAIN_ADMIN global scope; HOD/STAFF dept scope) | N/A — use normal cancel |
| ACTIVE | YES | YES | YES | YES (MAIN_ADMIN global scope; HOD/STAFF dept scope) | N/A — use normal cancel |
| COMPLETED | NO (frozen) | NO (frozen) | YES | NO — blocked for all roles including MAIN_ADMIN | YES — PENDING_OFFERs only; ACTIVE assignments cannot be cancelled |
| ARCHIVED | NO | NO | YES | NO — blocked for all roles including MAIN_ADMIN | YES — PENDING_OFFERs only; ACTIVE assignments cannot be cancelled |

Emergency Cancellation Scope

Emergency cancellation is available to MAIN_ADMIN only and applies only to PENDING_OFFER rows in COMPLETED or ARCHIVED terms. It cannot change an ACTIVE assignment to CANCELLED — in any term status. The purpose is strictly to resolve stranded PENDING_OFFER records that could not be accepted or declined due to term freezing. Emergency cancellation is separately audited (see §21). Normal cancellation in UPCOMING/ACTIVE terms uses the same `/cancel` endpoint and applies to both PENDING_OFFER and ACTIVE assignments.

### COMPLETED vs ARCHIVED

| Status | Assignment Operations | Portal Content Visibility |
| --- | --- | --- |
| COMPLETED | Frozen: all new assignment changes blocked for HOD/DEPT_STAFF. MAIN_ADMIN emergency cancel available for stranded PENDING_OFFERs. | No change — operational content remains accessible. |
| ARCHIVED | Same as COMPLETED. | Operational content hidden from normal portal access (see §13). |

Term Status Checked Twice During Acceptance

V4 is checked at offer creation time AND again at acceptance time — inside the acceptance transaction with FOR SHARE on the academic_terms row (see §22-A). A term may transition from ACTIVE to COMPLETED between when an offer is created and when the instructor responds.

## §13 Archival Visibility Behavior

Cross-Phase Architectural Requirement

These rules apply to content implemented in Phases 9/10. Phase 6 establishes them. Phases 9/10 must implement the visibility filters. Do NOT implement Phase 9 or 10 content in Phase 6.

### Three Distinct Concerns

| Concern | Rule |
| --- | --- |
| **1. Operational content visibility** | When a term is ARCHIVED, operational content is **hidden** from normal portal access for all roles: students, instructors, HODs, MAIN_ADMIN. Operational content = attendance records, uploaded materials, quizzes, internal marks. Records remain in PostgreSQL — no deletion. |
| **2. Published final academic results** | Published final marks and results from ARCHIVED semesters **remain visible to students**. The visibility filter must NOT apply to published results. |
| **3. Historical database retention** | All records remain stored regardless of term status. ARCHIVED does not trigger deletion, truncation, or cascade. |

### Teaching Assignment Records for Archived Terms

- All TeachingAssignment rows are retained and visible to HOD/MAIN_ADMIN for administrative history.
- PENDING_OFFER rows for an archived term are blocked from acceptance and must be manually cancelled by MAIN_ADMIN via emergency cancellation.
- Assignment metadata is administrative, not operational content — not hidden from HOD/admin.

### Implementation Note for Phases 9/10

Every query returning operational records to portal users must include: `JOIN academic_terms ... WHERE academic_terms.status != 'ARCHIVED'` — except queries for published final results, which must bypass this filter.

## §14 Bulk Import Design Updated v2.2

### Overview

Bulk CSV import follows the Phase 5 M1/M2/M3 pattern. Creates PENDING_OFFER rows — never direct ACTIVE assignments. Instructors must accept individually.

### CSV Column Specification Updated v2.5

Term Is Session-Level — Not a CSV Column

The academic term (`term_id`) is supplied once at the API level when the upload session is created. It applies uniformly to every row in the CSV. There is no per-row `semester` column. This eliminates ambiguity and simplifies row-level error reporting.

| Column | Required | Description |
| --- | --- | --- |
| `instructor_email_or_id` | Yes | Email or UUID of an active user with INSTRUCTOR role |
| `department` | Yes | Department name or code (`departments.code`) that the section belongs to |
| `program` | Yes | Program name within the department. Required to disambiguate sections with identical names across programs. |
| `section` | Yes | Section name within the program |
| `subject_name` | Yes | Free-text subject name (until Phase 7 course catalog). Stored after btrim(). |
| `subject_code` | No | Optional short code |
| `note` | No | Optional note for the offer |

### Section Resolution Logic (V8) Updated v2.2

The section is resolved by joining Department + Program + Section in sequence:

```
-- Resolve section from CSV row:
SELECT s.id
  FROM sections s
  JOIN programs p ON s.program_id = p.id
  JOIN departments d ON p.department_id = d.id
  WHERE (
    lower(d.name) = lower(btrim(:csv_department))
    OR lower(d.code) = lower(btrim(:csv_department))
  )
  AND lower(p.name) = lower(btrim(:csv_program))
  AND lower(s.name) = lower(btrim(:csv_section))
  AND s.is_active = TRUE;
-- Note: departments.code exists (String(20) NOT NULL, unique index uq_departments_code_lower).
-- Parentheses are required: SQL evaluates AND before OR, so without them the OR clause
-- would only pair with the first department-name condition, not the full predicate.
```

| Resolution Outcome | Error Code | Message |
| --- | --- | --- |
| Exactly one section found | — | Proceed with that section |
| Zero sections found | `SECTION_NOT_FOUND` | "No active section named '\[section\]' found in program '\[program\]' under department '\[department\]'. Check that the section exists and is active." |
| Multiple sections found (same name, different semester_level) | `SECTION_AMBIGUOUS` | "Multiple sections named '\[section\]' exist in program '\[program\]'. Specify the section more precisely." (Section names are unique within a program only when semester_level differs; the import format does not currently include semester_level.) |

Section Ambiguity Note

Sections in the same program can share a name when they are at different semester levels (e.g., "BSCS 5-A" might theoretically exist in both "semester_level 5" and "semester_level 7"). If this ambiguity occurs in practice, the import row will fail with `SECTION_AMBIGUOUS`. The HOD must use the manual assignment endpoint for such rows. Never silently choose a section.

The session-level `department_id` records the HOD's owning department for scope authorization. It does not replace per-row V8 validation.

### Cross-Department Instructor in Bulk Import

- V2 applies: instructor only needs INSTRUCTOR role, not InstructorDepartment membership in the target department.
- The assignment detail will show the section's owning department as "Department offering the subject".

### Row Result Status

| Status | Meaning |
| --- | --- |
| `PENDING` | Row awaiting M3 processing (set during M1 validation for valid rows) |
| `CREATED_OFFER` | M3 successfully created a PENDING_OFFER for this row |
| `FAILED` | Row could not be processed — always has an `error_code` and `error_message`. Covers validation failures (V1–V8), DB errors, and V5 slot conflicts. No silent skipping. |

No SKIPPED Status — Every Failure is FAILED

There is no SKIPPED status. Any row that does not result in a CREATED_OFFER is FAILED with an actionable error code. This preserves full row-level traceability: every uploaded row has an auditable outcome. A row's failure does not block other rows in M3.

### Row Error Examples

- V5 violation: error code `SLOT_ALREADY_PENDING` — "A pending offer already exists for section '\[S\]', subject '\[X\]', term '\[T\]'. Cancel the existing offer before uploading a replacement."
- V8 section not found: error code `SECTION_NOT_FOUND` — "No active section named '\[S\]' found in program '\[P\]' under department '\[D\]'."
- V8 ambiguous: error code `SECTION_AMBIGUOUS` — "Multiple sections named '\[S\]' exist in program '\[P\]'. Use the manual assignment endpoint."
- Rows in bulk import never automatically replace existing active instructors.

### Subject-Name Normalization in Bulk

The service applies `btrim()` to `subject_name` before storing and before slot lookup. The normalized value is used in V5 comparison and stored in the PENDING_OFFER row.

### Bulk Table Schema

```
CREATE TABLE bulk_teaching_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    uploaded_by_user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    department_id       UUID NOT NULL REFERENCES departments(id) ON DELETE RESTRICT,
    term_id             UUID NOT NULL REFERENCES academic_terms(id) ON DELETE RESTRICT,
    status VARCHAR(30) NOT NULL
      CHECK (status IN ('PENDING','VALIDATED','CONFIRMING','COMPLETED','FAILED','EXPIRED')),
    file_name VARCHAR(500), file_size_bytes BIGINT, file_sha256 CHAR(64),
    total_rows INTEGER, valid_count INTEGER, invalid_count INTEGER,
    confirmed_rows JSONB,
    imported_count INTEGER DEFAULT 0, failed_count INTEGER DEFAULT 0,
    expires_at TIMESTAMPTZ,
    confirmed_by_user_id UUID REFERENCES users(id) ON DELETE RESTRICT,
    confirmed_at TIMESTAMPTZ, processing_started_at TIMESTAMPTZ, completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE bulk_teaching_row_results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    upload_session_id UUID NOT NULL
      REFERENCES bulk_teaching_sessions(id) ON DELETE CASCADE,
    csv_record_number INTEGER NOT NULL,
    status VARCHAR(30) NOT NULL
      CHECK (status IN ('PENDING','CREATED_OFFER','FAILED')),
    -- SKIPPED removed: every unsuccessful row is FAILED with an actionable error_code.
    teaching_assignment_id UUID REFERENCES teaching_assignments(id),
    was_attempted BOOLEAN NOT NULL DEFAULT FALSE,
    error_code VARCHAR(100), error_message TEXT, is_retryable BOOLEAN NOT NULL DEFAULT FALSE,
    -- display snapshots:
    instructor_email VARCHAR(320), instructor_name VARCHAR(300),
    department_name VARCHAR(200), program_name VARCHAR(200),
    section_name VARCHAR(200), subject_name VARCHAR(200),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### M1/M2/M3 Processing

- **M1 (Upload & Validate)**: Parse CSV; apply V1–V8 on each row; store snapshots in `confirmed_rows` JSONB; return summary.
- **M2 (Preview & Confirm)**: HOD reviews validated preview; confirms — triggers M3; expired sessions cannot be confirmed.
- **M3 (Create Offers)**: For each valid row: normalize subject_name (btrim); INSERT PENDING_OFFER; create Notification; schedule email; record result. Each row in its own sub-transaction.

## §15 Notification Design

### Notification Model

```
class Notification(BaseModel):
    __tablename__ = "notifications"
    user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="CASCADE"), nullable=False
    )
    type: Mapped[str] = mapped_column(String(60), nullable=False)
    is_read: Mapped[bool] = mapped_column(
        Boolean, nullable=False, server_default=text("false")
    )
    payload: Mapped[dict] = mapped_column(JSONB, nullable=False)
    __table_args__ = (
        Index("ix_notifications_user_id_is_read", "user_id", "is_read"),
        Index("ix_notifications_user_created", "user_id", text("created_at DESC")),
        CheckConstraint(
            "type IN ('TEACHING_OFFER_RECEIVED','TEACHING_OFFER_CANCELLED',"
            "'TEACHING_OFFER_ACCEPTED','TEACHING_OFFER_DECLINED',"
            "'TEACHING_ASSIGNMENT_REPLACED','TEACHING_ASSIGNMENT_CANCELLED')",
            name="ck_notification_type",
        ),
    )
```

### Delivery Architecture

Delivery Guarantees — Exact Specification

- In-portal Notification rows written synchronously inside the same DB transaction as the state change. Durable on commit; absent on rollback.
- Email scheduled via `schedule_email(background_tasks, sender, message)` AFTER the transaction commits — not inside the transaction block.
- Email is at-most-once and best-effort. No retry, no queue persistence, no delivery confirmation.
- Email failure does NOT roll back a committed assignment operation.
- No persistent retry infrastructure exists in Phase 6. Redis-backed queue is a future enhancement (§27).

### Notification Types and Triggers

| Type | Trigger | Recipient(s) | Email? |
| --- | --- | --- | --- |
| TEACHING_OFFER_RECEIVED | PENDING_OFFER created | Instructor | Yes |
| TEACHING_OFFER_CANCELLED | (1) Normal cancellation: HOD, DEPT_STAFF, or MAIN_ADMIN cancels PENDING_OFFER in UPCOMING/ACTIVE term. (2) Emergency cancellation: MAIN_ADMIN cancels stranded PENDING_OFFER in COMPLETED/ARCHIVED term. The notification type is the same in both cases; the audit event differs (see §21). | Instructor | Yes |
| TEACHING_OFFER_ACCEPTED | Instructor accepts → ACTIVE | HOD + MAIN_ADMIN(s) | Yes (to HOD) |
| TEACHING_OFFER_DECLINED | Instructor declines | HOD + MAIN_ADMIN(s) | Yes (to HOD) |
| TEACHING_ASSIGNMENT_REPLACED | Atomic replacement completes | Old instructor (Teacher A) | Yes |
| TEACHING_ASSIGNMENT_CANCELLED | HOD, DEPT_STAFF, or MAIN_ADMIN cancels ACTIVE assignment (normal cancellation, term UPCOMING/ACTIVE) | Instructor | Yes |

Normal cancellation by HOD, DEPT_STAFF, or MAIN_ADMIN all use TEACHING_OFFER_CANCELLED (for PENDING_OFFER) or TEACHING_ASSIGNMENT_CANCELLED (for ACTIVE). The notification payload records which actor cancelled and their role for display purposes. Emergency cancellation (MAIN_ADMIN only, COMPLETED/ARCHIVED terms) also sends TEACHING_OFFER_CANCELLED to the instructor for the notification row; the audit action is TEACHING_OFFER_EMERGENCY_CANCELLED (see §21).

## §16 Authorization Matrix Updated v2.2

| Operation | MAIN_ADMIN | HOD | AUTH DEPT_STAFF | INSTRUCTOR | STUDENT |
| --- | --- | --- | --- | --- | --- |
| List/search instructors | YES | YES | NO | NO | NO |
| View instructor details | YES | YES | NO | YES (self) | NO |
| Add/deactivate/reactivate dept instructor | YES (any) | YES (own dept) | NO | NO | NO |
| Create PENDING_OFFER | YES | YES (own dept, term UPCOMING/ACTIVE) | YES (if delegated, same conditions) | NO | NO |
| Normal cancel PENDING_OFFER | YES (global scope, term UPCOMING/ACTIVE only) | YES (dept scope, term UPCOMING/ACTIVE only) | YES (if delegated, term UPCOMING/ACTIVE only) | NO | NO |
| Emergency cancel PENDING_OFFER | YES (COMPLETED/ARCHIVED terms only; PENDING_OFFER rows only; separately audited) | NO | NO | NO | NO |
| Accept PENDING_OFFER | NO | NO | NO | YES (own offer; term UPCOMING/ACTIVE at accept time) | NO |
| Decline PENDING_OFFER | NO | NO | NO | YES (own offer; any term status) | NO |
| Normal cancel ACTIVE assignment | YES (global scope, term UPCOMING/ACTIVE only; no emergency-cancel path exists for ACTIVE assignments) | YES (dept scope, term UPCOMING/ACTIVE only) | YES (if delegated, term UPCOMING/ACTIVE only) | NO | NO |
| View assignment history | YES (all) | YES (dept scope) | YES (if delegated) | YES (own) | NO |
| Bulk import offers | YES | YES (own dept) | YES (if delegated) | NO | NO |
| View own section's assigned instructor | — | — | — | — | YES (own section) |
| View notifications | YES | YES | YES | YES | YES |

Scope Isolation Rule (Preserved)

A permission from one role must never be combined with department scope from another role. AUTH DEPT_STAFF authorization requires explicit DepartmentStaffPermission delegation for `course.assign_instructor` in that specific department. MAIN_ADMIN's emergency cancellation right does not extend to HOD or DEPT_STAFF regardless of any delegation.

## §17 Permission Catalogue Changes

```
# backend/app/core/permissions.py — Phase 6 additions:
class PermissionCode(str, Enum):
    # ... existing ...
    INSTRUCTOR_VIEW          = "instructor.view"
    INSTRUCTOR_MANAGE        = "instructor.manage"
    TEACHING_ASSIGNMENT_VIEW = "teaching_assignment.view"
```

### Role → Permission Grants

| Role | Additions |
| --- | --- |
| MAIN_ADMIN | All permissions (no change) |
| HOD | `instructor.view`, `instructor.manage`, `teaching_assignment.view` |
| INSTRUCTOR | `teaching_assignment.view` |
| DEPARTMENT_STAFF | No automatic additions. Access via DepartmentStaffPermission delegation only. |

## §18 Database Entity Design

### teaching_assignments Updated v2.2

```
class TeachingAssignment(BaseModel):
    __tablename__ = "teaching_assignments"

    instructor_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="RESTRICT"), nullable=False
    )
    section_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("sections.id", ondelete="RESTRICT"), nullable=False
    )
    term_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("academic_terms.id", ondelete="RESTRICT"), nullable=False
    )
    subject_name: Mapped[str] = mapped_column(String(200), nullable=False)
    # subject_name is stored after btrim() normalization in service layer
    subject_code: Mapped[str | None] = mapped_column(String(50), nullable=True)
    offered_by_user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="RESTRICT"), nullable=False
    )
    status: Mapped[str] = mapped_column(String(30), nullable=False)
    cancelled_reason: Mapped[str | None] = mapped_column(String(500), nullable=True)
    responded_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)
    note: Mapped[str | None] = mapped_column(String(500), nullable=True)
    replaces_assignment_id: Mapped[uuid.UUID | None] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("teaching_assignments.id", ondelete="RESTRICT"),
        nullable=True,
    )

    __table_args__ = (
        CheckConstraint(
            "status IN ('PENDING_OFFER','ACTIVE','DECLINED','CANCELLED','REPLACED')",
            name="ck_ta_status",
        ),
        CheckConstraint(
            # NULL-safe: btrim(NULL) returns NULL; char_length(NULL) returns NULL;
            # NULL >= 1 evaluates to NULL (not TRUE) in PostgreSQL CHECK, so NULL would pass.
            # Explicit IS NOT NULL guard ensures all three cases are rejected for CANCELLED:
            # NULL reason, empty string, whitespace-only string.
            "(status = 'CANCELLED'"
            " AND cancelled_reason IS NOT NULL"
            " AND char_length(btrim(cancelled_reason)) >= 1)"
            " OR status != 'CANCELLED'",
            name="ck_ta_cancelled_reason_required",
        ),
        CheckConstraint(
            "char_length(btrim(subject_name)) >= 1",
            name="ck_ta_subject_name_nonempty",
        ),
        # One ACTIVE instructor per slot (normalized subject):
        Index(
            "uq_ta_active_section_term_subject",
            "section_id", "term_id", text("lower(btrim(subject_name))"),
            unique=True,
            postgresql_where=text("status = 'ACTIVE'"),
        ),
        # One PENDING_OFFER per slot (normalized subject):
        Index(
            "uq_ta_pending_section_term_subject",
            "section_id", "term_id", text("lower(btrim(subject_name))"),
            unique=True,
            postgresql_where=text("status = 'PENDING_OFFER'"),
        ),
        Index("ix_ta_instructor_id", "instructor_id"),
        Index("ix_ta_section_term", "section_id", "term_id"),
        Index("ix_ta_status", "status"),
        Index("ix_ta_replaces", "replaces_assignment_id"),
    )
```

### notifications

```
class Notification(BaseModel):
    __tablename__ = "notifications"
    user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="CASCADE"), nullable=False
    )
    type: Mapped[str] = mapped_column(String(60), nullable=False)
    is_read: Mapped[bool] = mapped_column(Boolean, nullable=False, server_default=text("false"))
    payload: Mapped[dict] = mapped_column(JSONB, nullable=False)
    __table_args__ = (
        Index("ix_notifications_user_id_is_read", "user_id", "is_read"),
        Index("ix_notifications_user_created", "user_id", text("created_at DESC")),
        CheckConstraint(
            "type IN ('TEACHING_OFFER_RECEIVED','TEACHING_OFFER_CANCELLED',"
            "'TEACHING_OFFER_ACCEPTED','TEACHING_OFFER_DECLINED',"
            "'TEACHING_ASSIGNMENT_REPLACED','TEACHING_ASSIGNMENT_CANCELLED')",
            name="ck_notification_type",
        ),
    )
```

### instructor_departments Additions

```
is_active: Mapped[bool] = mapped_column(
    Boolean, nullable=False, server_default=text("true")
)
assigned_by_user_id: Mapped[uuid.UUID | None] = mapped_column(
    UUID(as_uuid=True), ForeignKey("users.id", ondelete="RESTRICT"), nullable=True
)
```

### Module File Structure

```
backend/app/modules/
├── teaching/
│   ├── __init__.py
│   ├── models.py          # TeachingAssignment
│   ├── repository.py
│   ├── service.py         # offer/accept/decline/cancel/replace logic
│   ├── router.py
│   ├── schemas.py
│   ├── notifications.py   # email message builders
│   ├── bulk_models.py     # BulkTeachingSession, BulkTeachingRowResult
│   ├── bulk_service.py    # M1/M2/M3
│   └── bulk_router.py
└── notifications/
    ├── __init__.py
    ├── models.py
    ├── repository.py
    ├── service.py
    ├── router.py
    └── schemas.py
```

## §19 Constraints and Indexes Updated v2.2

### teaching_assignments Constraints

| Name | Type | Definition |
| --- | --- | --- |
| `ck_ta_status` | CHECK | `status IN ('PENDING_OFFER','ACTIVE','DECLINED','CANCELLED','REPLACED')` |
| `ck_ta_cancelled_reason_required` | CHECK | `(status='CANCELLED' AND cancelled_reason IS NOT NULL AND char_length(btrim(cancelled_reason)) >= 1) OR status!='CANCELLED'` — rejects all three failure cases for CANCELLED rows: NULL, empty string, whitespace-only. The IS NOT NULL guard is mandatory because `char_length(btrim(NULL))` evaluates to NULL (not FALSE) in PostgreSQL CHECK, which would allow the row. |
| `ck_ta_subject_name_nonempty` | CHECK | `char_length(btrim(subject_name)) >= 1` |
| `uq_ta_active_section_term_subject` | UNIQUE PARTIAL INDEX | `(section_id, term_id, lower(btrim(subject_name))) WHERE status = 'ACTIVE'` |
| `uq_ta_pending_section_term_subject` | UNIQUE PARTIAL INDEX | `(section_id, term_id, lower(btrim(subject_name))) WHERE status = 'PENDING_OFFER'` |

PostgreSQL CHECK NULL Semantics — Why IS NOT NULL Is Required

PostgreSQL CHECK constraints allow a row when the expression evaluates to either TRUE or NULL (only FALSE rejects the row). Without the explicit `cancelled_reason IS NOT NULL` guard: when `cancelled_reason` is NULL, `btrim(NULL)` → NULL, `char_length(NULL)` → NULL, `NULL >= 1` → NULL. The whole left-hand side becomes NULL, and `NULL OR (status != 'CANCELLED')` evaluates to NULL when status = 'CANCELLED', which passes the CHECK. The IS NOT NULL guard short-circuits this: NULL IS NOT NULL evaluates to FALSE, making the entire left-hand side FALSE, which then makes the OR evaluate to FALSE when status = 'CANCELLED', correctly rejecting the row.

Subject-Name Normalization Consistency (v2.2)

Both partial unique indexes use `lower(btrim(subject_name))`. The service layer must apply `btrim()` to `subject_name` before storing any row and before performing any slot lookup (V5, V6 slot comparison). This ensures that "CS 301", " CS 301", and "CS 301 " all map to the same slot. The normalized (btrimmed) value is what gets stored in the row.

Partial Index Semantics

Terminal states (DECLINED, CANCELLED, REPLACED) are not covered by either index — many historical rows may share the same (section, term, subject) values. This is intentional: history rows are never deleted.

### instructor_departments New Indexes

```
CREATE INDEX ix_instructor_depts_dept_active
  ON instructor_departments(department_id, user_id) WHERE is_active = TRUE;
CREATE INDEX ix_instructor_depts_user_active
  ON instructor_departments(user_id) WHERE is_active = TRUE;
```

### notifications Indexes

```
CREATE INDEX ix_notifications_user_id_is_read ON notifications(user_id, is_read);
CREATE INDEX ix_notifications_user_created   ON notifications(user_id, created_at DESC);
```

## §20 API Endpoint Specifications

### Instructor Department Management

GET /api/v1/departments/{dept_id}/instructors

List instructors associated with a department. Query: ?is_active=

instructor.view + dept scope

POST /api/v1/departments/{dept_id}/instructors

Add instructor to department. Body: `{"user_id": "uuid"}`

instructor.manage + dept scope

PATCH /api/v1/departments/{dept_id}/instructors/{user_id}

Activate or deactivate instructor in department. Body: `{"is_active": bool}`

instructor.manage + dept scope

### Teaching Assignment Lifecycle

GET /api/v1/teaching/assignments

List assignments. Query: ?status=, ?section_id=, ?term_id=, ?instructor_id=. Scoped by role. Response includes all assignment detail fields (§09).

teaching_assignment.view + role scope

GET /api/v1/teaching/assignments/{id}

Single assignment detail. All fields from §09 assignment detail table including replacement chain navigation.

teaching_assignment.view + scope

POST /api/v1/teaching/assignments

Create PENDING_OFFER. Inside a transaction: SELECT FOR SHARE on academic_terms row to check term status (see §22-E); then runs V1–V7; btrim()s subject_name; inserts PENDING_OFFER; writes Notification row; writes audit event. Commits; schedules email after commit. Returns 201; 409 if slot already has PENDING_OFFER; 400 if term COMPLETED/ARCHIVED.

course.assign_instructor + dept scope; term status ∈ {UPCOMING, ACTIVE}

```
{"instructor_id":"uuid","section_id":"uuid","term_id":"uuid",
 "subject_name":"string","subject_code":"string|null","note":"string|null"}
```

POST /api/v1/teaching/assignments/{id}/accept

Instructor accepts own PENDING_OFFER. Term status re-checked inside transaction (FOR SHARE on academic_terms row — see §22-A). Atomic replacement if ACTIVE row exists. Returns updated assignment (ACTIVE).

INSTRUCTOR role; offer.instructor_id == current_user.id

POST /api/v1/teaching/assignments/{id}/decline

Instructor declines own PENDING_OFFER → DECLINED. Allowed regardless of term status. Optional body: `{"reason":"..."}`

INSTRUCTOR role; offer.instructor_id == current_user.id

POST /api/v1/teaching/assignments/{id}/cancel

Normal cancel: cancels PENDING_OFFER or ACTIVE assignment. Term must be UPCOMING or ACTIVE for all roles including MAIN_ADMIN — returns 400 if term is COMPLETED or ARCHIVED. For ACTIVE: blocked if PENDING_OFFER exists for same slot. MAIN_ADMIN has global scope (no dept restriction) but is still subject to the term-status check.

course.assign_instructor; HOD/STAFF restricted to dept scope; MAIN_ADMIN global; term status ∈ {UPCOMING, ACTIVE}

```
{"cancelled_reason":"string (required)"}
```

POST /api/v1/teaching/assignments/{id}/emergency-cancel

**Emergency cancel (MAIN_ADMIN only).** Cancels stranded PENDING_OFFER rows in COMPLETED or ARCHIVED terms. Cannot be used on ACTIVE assignments (no cancel path exists for ACTIVE in frozen terms). Cannot be used when term is UPCOMING or ACTIVE (use normal `/cancel` instead). Triggers TEACHING_OFFER_EMERGENCY_CANCELLED audit event. Returns 400 if assignment is not PENDING_OFFER, or if term is UPCOMING/ACTIVE, or if the assignment is ACTIVE.

MAIN_ADMIN role only; no dept scope restriction

```
{"cancelled_reason":"string (required)","emergency_reason":"string (required)"}
```

GET /api/v1/teaching/my-assignments

Instructor's own assignments and pending offers. Query: ?status=, ?term_id=

INSTRUCTOR role (own records only)

GET /api/v1/teaching/stranded-offers

Lists PENDING_OFFER rows in COMPLETED or ARCHIVED terms. Query: ?term_id=. Used by MAIN_ADMIN to identify candidates for emergency cancellation.

MAIN_ADMIN role only

### Student Teaching Information

GET /api/v1/students/me/section-instructors

ACTIVE instructor(s) for the student's section in the requested term. Supports current and historical terms. Query param: `?term_id=` (required). ARCHIVED term → empty list (§13). Student cannot query another student's section.

STUDENT role (own placement scope). No assignment management fields exposed.

#### Placement Selection Rule Updated v2.9

Schema types: `student_placements.ended_at` is **TIMESTAMPTZ**; `academic_terms.start_date` is **DATE**. The institutional timezone is **Asia/Karachi (UTC+5, no DST)**. The comparison must be timezone-explicit — never rely on the PostgreSQL session timezone.

**Boundary rule:** A placement whose `ended_at` is at or after the first instant of `req.start_date` in Karachi time is considered active for that term. A placement whose `ended_at` is strictly before that instant has already ended.

```
-- :term_start_karachi = req.start_date cast to TIMESTAMPTZ at Asia/Karachi midnight
-- i.e. req.start_date::timestamp AT TIME ZONE 'Asia/Karachi'
SELECT sp.*
FROM student_placements sp
JOIN academic_terms eff ON eff.id = sp.effective_term_id
JOIN academic_terms req ON req.id = :term_id
WHERE sp.student_id = :student_id
  AND eff.start_date <= req.start_date
  AND (
    sp.ended_at IS NULL
    OR sp.ended_at >= (req.start_date::timestamp AT TIME ZONE 'Asia/Karachi')
  )
ORDER BY eff.start_date DESC, sp.started_at DESC, sp.ended_at DESC NULLS FIRST
LIMIT 1;
-- eff.start_date DESC: most recently effective placement for the requested term.
-- sp.started_at DESC: NOW() = transaction-start time; two corrections in
--   separate transactions have distinct started_at values, selecting the later.
-- sp.ended_at DESC NULLS FIRST: handles same-transaction corrections where
--   started_at ties. The final row in the correction chain always wins:
--   * while current: ended_at IS NULL (NULLS FIRST puts it first).
--   * after being superseded at T_tx2: ended_at = T_tx2 > T_tx for all
--     intermediate rows (DESC puts T_tx2 first).
--   Intermediate rows in an N≥3 chain remain unordered among themselves,
--   but LIMIT 1 never reaches them — the final row always wins.
-- Note: the correction service enforces one correction per request by design
--   (one HTTP call → one correct_placement() → one close + one insert).
--   Same-transaction chaining cannot occur through the API.
```

If no row is found, or `section_id IS NULL` on the found placement, return an empty list.\
**Shortcut for current term:** if the requested term_id matches the ACTIVE term, use `ended_at IS NULL` directly (single-row lookup via unique partial index `uq_student_placements_one_current`).

**Limitation:** `ended_at` is a wall-clock timestamp, not a term FK. If a student changes placement mid-term, this query returns the placement that was active at `req.start_date`. Mid-term changes are within the placement model's scope (Phase 4); this endpoint does not attempt to resolve them.

**Tie-breaker analysis:** `server_default=func.now()` returns the transaction-start timestamp (not wall-clock time at insertion), so two corrections in the same transaction share identical `started_at`. The third ORDER BY key (`sp.ended_at DESC NULLS FIRST`) resolves this for any chain length: the final correction always has `ended_at IS NULL` (NULLS FIRST) while current, or `ended_at = T_tx2 > T_tx` after being superseded — both sort ahead of all intermediate rows. In practice this scenario cannot arise through the API: `correct_placement` is a single HTTP endpoint that performs one close + one insert per request, so each correction is its own transaction.

```
Response: [{"subject_name":"...","subject_code":"...|null",
  "instructor_name":"First Last","section_name":"...","term_name":"Fall 2026"}]
```

### Bulk Import

POST /api/v1/teaching/bulk/upload

Upload CSV (7 columns: instructor_email_or_id, department, program, section, subject_name, subject_code, note — no semester column; term_id is session-level). Per-row validation including V8 (dept+program+section). No silent skipping. Multipart form: `file` (CSV) + `term_id` (UUID).

course.assign_instructor + dept scope

GET /api/v1/teaching/bulk/{session_id}

Get session status and per-row results.

course.assign_instructor + dept scope

POST /api/v1/teaching/bulk/{session_id}/confirm

Confirm and trigger M3. Creates PENDING_OFFER rows. Session must be VALIDATED and not expired.

course.assign_instructor + dept scope (not restricted to same uploader)

## §21 Audit Events

| AuditAction Constant | Value | Trigger |
| --- | --- | --- |
| INSTRUCTOR_DEPT_ADDED | "instructor_dept.added" | HOD/admin adds instructor to dept |
| INSTRUCTOR_DEPT_DEACTIVATED | "instructor_dept.deactivated" | Deactivate from dept |
| INSTRUCTOR_DEPT_REACTIVATED | "instructor_dept.reactivated" | Reactivate in dept |
| TEACHING_OFFER_CREATED | "teaching.offer_created" | HOD/STAFF creates PENDING_OFFER |
| TEACHING_OFFER_ACCEPTED | "teaching.offer_accepted" | Instructor accepts → ACTIVE |
| TEACHING_OFFER_DECLINED | "teaching.offer_declined" | Instructor declines |
| TEACHING_OFFER_CANCELLED | "teaching.offer_cancelled" | HOD, DEPT_STAFF, or MAIN_ADMIN cancels PENDING_OFFER (normal cancellation, term UPCOMING/ACTIVE). Actor's user_id recorded in audit payload. |
| TEACHING_ASSIGNMENT_CANCELLED | "teaching.assignment_cancelled" | HOD, DEPT_STAFF, or MAIN_ADMIN cancels ACTIVE assignment (normal cancellation, term UPCOMING/ACTIVE). Actor's user_id recorded in audit payload. |
| TEACHING_ASSIGNMENT_REPLACED | "teaching.assignment_replaced" | Old assignment → REPLACED (logged on the old row) |
| **TEACHING_OFFER_EMERGENCY_CANCELLED** | "teaching.offer_emergency_cancelled" | MAIN_ADMIN emergency cancel in COMPLETED/ARCHIVED term. Payload includes emergency_reason. |
| TEACHING_BULK_UPLOADED | "teaching.bulk_uploaded" | Bulk session created and validated |
| TEACHING_BULK_CONFIRMED | "teaching.bulk_confirmed" | HOD confirms bulk session |
| TEACHING_BULK_COMPLETED | "teaching.bulk_completed" | M3 processing finished |

Replacement logs two audit rows in the same transaction: TEACHING_ASSIGNMENT_REPLACED (entity_id = old_id) and TEACHING_OFFER_ACCEPTED (entity_id = new_id). Emergency cancellation audit payload must include `emergency_reason` and `admin_user_id` alongside the standard `cancelled_reason`.

## §22 Transaction and Concurrency Handling Extended v2.2

### Locking Convention

The codebase uses a parent-first locking convention. The lock ordering for acceptance is: AcademicTerm row (FOR SHARE), then PENDING_OFFER row (FOR UPDATE), then existing ACTIVE row (FOR UPDATE) if any. This consistent ordering must be applied to ALL operations that touch the same set of rows.

### Case A: Term Status Changing Concurrently with Acceptance New v2.2

**Scenario:** A term transitions from ACTIVE to COMPLETED at the same moment an instructor attempts to accept a pending offer for that term.

**Problem:** Checking term status before the acceptance transaction begins leaves a window where the term can change between the check and the write.

**Solution:** Check term status *inside* the acceptance transaction using SELECT FOR SHARE on the academic_terms row:

```
BEGIN;

-- Lock the term row with a shared lock:
-- FOR SHARE prevents any concurrent UPDATE to this row (which term-status transitions require)
-- without blocking other concurrent reads.
SELECT status FROM academic_terms
  WHERE id = :term_id
  FOR SHARE;

-- Now check status:
IF status NOT IN ('UPCOMING', 'ACTIVE') THEN
  ROLLBACK;
  RAISE 400 "Teaching assignment offers cannot be accepted for completed or archived terms.";
END IF;

-- ... proceed with PENDING_OFFER lock and state changes ...

COMMIT;
```

FOR SHARE on the Term Row — Lock Compatibility

FOR SHARE is sufficient: we only need to prevent the term status from changing while we are inside the acceptance transaction. A PostgreSQL `UPDATE` on the `academic_terms` row automatically acquires `FOR NO KEY UPDATE` — no explicit `SELECT FOR UPDATE` is required in the term-status service. `FOR NO KEY UPDATE` conflicts with `FOR SHARE`, so both orderings are safe (see Case E for the full two-ordering analysis): if our FOR SHARE is held first, the term UPDATE waits; if the term UPDATE commits first, we acquire FOR SHARE and read the updated status. An explicit `SELECT FOR UPDATE` in the term-status service may still be part of the project's locking convention for other reasons, but its absence does not make the UPDATE non-locking or bypass the FOR SHARE conflict.

### Case B: First Assignment (No Existing ACTIVE)

No ACTIVE row exists for slot X. One PENDING_OFFER exists. Instructor submits duplicate acceptance requests (network glitch / double-submit).

- Both requests: SELECT FOR SHARE on academic_terms row; SELECT FOR UPDATE on the PENDING_OFFER row.
- PostgreSQL serializes these: first acquires the PENDING_OFFER lock, sees status = PENDING_OFFER → updates to ACTIVE → commits.
- Second: acquires the PENDING_OFFER lock → sees status = ACTIVE → raises 422 "Cannot accept an offer with status ACTIVE".
- The `uq_ta_active_section_term_subject` partial unique index acts as the final safety net: even if the app-level status check is bypassed, a second ACTIVE row for the same slot causes IntegrityError → 409.

Two different instructors cannot race on the same slot because V5 / `uq_ta_pending_section_term_subject` prevents two simultaneous PENDING_OFFERs for the same slot.

### Case C: Replacement (Teacher A ACTIVE, Teacher B PENDING_OFFER)

Teacher A ACTIVE. HOD creates offer to Teacher B → one PENDING_OFFER for slot. Teacher B accepts.

1. SELECT FOR SHARE on academic_terms (term_id) — confirm term ∈ {UPCOMING, ACTIVE}.
2. SELECT FOR UPDATE on Teacher B's PENDING_OFFER row — confirm status = PENDING_OFFER.
3. SELECT FOR UPDATE on the ACTIVE row for same slot (lower(btrim(subject_name)) match) — confirm status = ACTIVE.
4. UPDATE old row: ACTIVE → REPLACED.
5. UPDATE new row: PENDING_OFFER → ACTIVE; set `replaces_assignment_id = old_id`.
6. Write Notification rows in transaction.
7. COMMIT. Partial unique index on ACTIVE fires if two ACTIVE rows would result → IntegrityError → 409.
8. After commit: schedule emails.

### Case D: Concurrent Cancellation of ACTIVE and Acceptance of Replacement New v2.2

**Scenario:** Teacher A is ACTIVE. Teacher B has a PENDING_OFFER for the same slot. At the same moment, the HOD tries to cancel Teacher A's ACTIVE assignment AND Teacher B tries to accept their offer.

**Deadlock risk without consistent lock order:**

- Acceptance path: tries to lock PENDING_OFFER, then ACTIVE.
- Cancellation path (if it goes straight for the ACTIVE row): locks ACTIVE, then tries to check for PENDING_OFFER to enforce the guard ("cannot cancel ACTIVE with pending replacement").
- If both paths hold one lock and wait for the other, PostgreSQL will detect the deadlock and abort one transaction with error code `40P01`.

**Solution — consistent lock order for ALL slot operations:**

1. Lock AcademicTerm row (FOR SHARE) — both acceptance and cancellation.
2. Lock PENDING_OFFER row (FOR UPDATE) — if one exists for the slot.
3. Lock ACTIVE row (FOR UPDATE).

The HOD cancellation path must follow this order too:

```
-- HOD cancel-ACTIVE path (consistent with acceptance lock order):
BEGIN;

SELECT status FROM academic_terms WHERE id = :term_id FOR SHARE;
-- Check term ∈ {UPCOMING, ACTIVE} (normal cancel only)

-- Check for and lock any PENDING_OFFER on this slot:
SELECT id, status FROM teaching_assignments
  WHERE section_id = :section_id
    AND term_id    = :term_id
    AND lower(btrim(subject_name)) = lower(btrim(:subject_name))
    AND status = 'PENDING_OFFER'
  FOR UPDATE;
-- If found: ROLLBACK; return 409 "Cancel the pending replacement offer first."

-- Lock the ACTIVE row:
SELECT id, status FROM teaching_assignments
  WHERE id = :assignment_id AND status = 'ACTIVE'
  FOR UPDATE;

-- Set ACTIVE → CANCELLED:
UPDATE teaching_assignments
  SET status = 'CANCELLED', cancelled_reason = :reason, updated_at = NOW()
  WHERE id = :assignment_id;

COMMIT;
```

**Deadlock handling:** If a deadlock is detected by PostgreSQL (`40P01`), the aborted transaction should be surfaced to the caller as 503 Service Unavailable or 409 Conflict with message "Operation conflict — please retry." The service layer must catch `sqlalchemy.exc.OperationalError` with `pgcode == '40P01'` and return an appropriate 409 response. At most one automatic retry per request is acceptable.

### Case E: Concurrent Offer Creation and Term-Status Change New v2.4

**Scenario:** A HOD attempts to create a PENDING_OFFER at the same moment the term transitions from ACTIVE to COMPLETED.

**Problem:** Without a transaction-level term-status check, the service layer can read term status as ACTIVE, observe the validation passes, and then insert the PENDING_OFFER after the term has already become COMPLETED — leaving a stranded PENDING_OFFER that the instructor cannot accept.

**Solution:** Use SELECT FOR SHARE on the academic_terms row inside the offer-creation transaction, before the INSERT:

```
BEGIN;

-- Lock the term row with a shared lock:
SELECT status FROM academic_terms
  WHERE id = :term_id
  FOR SHARE;
-- If status NOT IN ('UPCOMING', 'ACTIVE'): ROLLBACK; raise 400.

-- Run V1–V7 validations (service layer):
-- V1: instructor active; V2: INSTRUCTOR role; V3: section active;
-- V5: no existing PENDING_OFFER for slot; V7: subject_name non-empty after btrim

-- Apply subject_name normalization:
-- normalized_name = btrim(subject_name)

-- Insert PENDING_OFFER:
INSERT INTO teaching_assignments (..., status, ...)
  VALUES (..., 'PENDING_OFFER', ...);

-- Write in-portal Notification row:
INSERT INTO notifications (...);

-- Write audit event:
INSERT INTO audit_logs (..., action='teaching.offer_created', ...);

COMMIT;
-- After commit: schedule email via BackgroundTasks (at-most-once).
```

**Lock compatibility with term-status transitions:**

PostgreSQL UPDATE Acquires a Row-Level Lock Automatically

A plain `UPDATE academic_terms SET status = 'COMPLETED' WHERE id = :id` automatically acquires a **FOR NO KEY UPDATE** row-level lock on each updated row. An explicit `SELECT FOR UPDATE` before the UPDATE is not required for locking — the UPDATE already locks the row. It may still appear as part of the project's locking convention for other reasons (e.g., reading the current value before deciding whether to proceed), but its absence does not make the UPDATE non-locking.

`FOR NO KEY UPDATE` conflicts with `FOR SHARE` and `FOR KEY SHARE`. This means: if offer creation holds `FOR SHARE` on the term row, any concurrent UPDATE on that row waits until the FOR SHARE is released (i.e., until the offer-creation transaction commits or rolls back). Conversely, if the UPDATE is in progress, offer creation waits at the FOR SHARE step until the UPDATE commits, then reads the updated status.

**Two orderings — both produce correct results:**

- **Ordering A — offer creation acquires FOR SHARE first:** The term-status transition's UPDATE waits at the row lock. Offer creation reads ACTIVE, inserts the PENDING_OFFER, writes notifications and audit, commits. The transition then proceeds and changes the term to COMPLETED. The resulting PENDING_OFFER is a valid, historically-recorded row that cannot be accepted (term frozen) but can be declined by the instructor or emergency-cancelled by MAIN_ADMIN.
- **Ordering B — term transition's UPDATE commits first:** Offer creation waits at the FOR SHARE step. After the UPDATE commits and releases its lock, offer creation acquires FOR SHARE, reads COMPLETED, and returns 400. No PENDING_OFFER is inserted.

Both orderings are safe. The window between offer creation committing (Ordering A) and the term freezing is intentional — it cannot create an orphaned row, only a stranded one that the system already handles via the emergency-cancel path.

Interaction with the Pending-Offer Unique Index

The `uq_ta_pending_section_term_subject` partial index remains the final DB-level guard against duplicate PENDING_OFFERs for the same slot (e.g., concurrent HOD submissions). The FOR SHARE term lock is about preventing stranded offers — a distinct problem. Both protections are needed.

### Notification Writes in Transactions

Notification rows are written inside the same transaction as the state change. If the transaction rolls back (including deadlock abort), the notification is not persisted. Email is scheduled via BackgroundTasks after commit — only on successful commit.

### Bulk Import Partial Failure

During M3 processing, each row is inserted in its own sub-transaction. A failure on row N does not roll back successfully created offers for rows 1..N-1. The row result status captures FAILED rows; the session's `failed_count` is updated accordingly.

## §23 Error Handling Updated v2.2

### HTTP Error Code Convention

| Code | When Used |
| --- | --- |
| 400 | Semantic validation failure (V1–V8): missing/invalid field; term is ARCHIVED/COMPLETED; subject_name empty after btrim; section not found or ambiguous in bulk; emergency cancel attempted on ACTIVE row or UPCOMING/ACTIVE term |
| 403 | Authorization failure: wrong role, wrong dept scope, instructor trying to accept another's offer, HOD attempting emergency cancel |
| 404 | Assignment/session not found |
| 409 | DB-enforced conflict: slot already has PENDING_OFFER (V5); two ACTIVE rows attempted; IntegrityError from unique indexes; cancel-ACTIVE blocked by in-flight replacement; deadlock detected (40P01) |
| 422 | Invalid status transition: accepting a non-PENDING_OFFER; cancelling an already-terminal assignment |
| 500 | Unexpected IntegrityError not matching a known constraint; unhandled DB error |

### Specific Error Messages

| Scenario | Code | Message |
| --- | --- | --- |
| V5: slot already has PENDING_OFFER | 409 | "A pending offer already exists for section '\[S\]', subject '\[X\]', term '\[T\]'. Cancel the existing offer before creating a new one." |
| Accepting a non-PENDING_OFFER | 422 | "Cannot accept an offer with status \[STATUS\]." |
| Term COMPLETED/ARCHIVED at accept time | 400 | "Teaching assignment offers cannot be accepted for completed or archived terms." |
| Term COMPLETED/ARCHIVED at normal cancel (any role, including MAIN_ADMIN) | 400 | "Normal cancellation is not available for completed or archived terms. MAIN_ADMIN may use the emergency-cancel endpoint for stranded pending offers." |
| Emergency cancel on UPCOMING/ACTIVE term | 400 | "Emergency cancellation is for completed or archived terms only. Use the standard cancel endpoint." |
| Emergency cancel on ACTIVE assignment | 400 | "Emergency cancellation applies only to pending offers. Active assignments cannot be cancelled in completed or archived terms." |
| CANCELLED with NULL `cancelled_reason` | 400 | "A cancellation reason is required." |
| CANCELLED with empty string `cancelled_reason` | 400 | "A cancellation reason is required and must not be blank." |
| CANCELLED with whitespace-only `cancelled_reason` | 400 | "A cancellation reason is required and must not be blank." |
| Cancel-ACTIVE with in-flight pending replacement | 409 | "A pending replacement offer exists for this slot. Cancel the replacement offer for \[instructor name\] before cancelling this assignment." |
| Concurrent second accept (race) | 422 | "This offer has already been accepted. Please refresh." |
| Unique index violation: ACTIVE slot | 409 | "An active assignment already exists for this section, subject, and term." |
| Deadlock detected (40P01) | 409 | "Operation conflict — please retry." |
| V8: section not found | 400 (row error) | "No active section named '\[S\]' found in program '\[P\]' under department '\[D\]'." |
| V8: section ambiguous | 400 (row error) | "Multiple sections named '\[S\]' exist in program '\[P\]'. Use the manual assignment endpoint." |

### IntegrityError Handling

All service methods writing to `teaching_assignments` must catch `sqlalchemy.exc.IntegrityError`, inspect `constraint_name`, and return the appropriate 409 response. Catch `sqlalchemy.exc.OperationalError` with `pgcode == '40P01'` for deadlocks → 409. Unknown IntegrityError constraint names are re-raised as 500.

## §24 Testing Strategy

### Service Layer (Unit Tests)

- V1–V8 validation: positive and negative case per rule.
- State machine: each allowed and disallowed transition.
- Accept — simple (no existing ACTIVE): slot transitions to ACTIVE, replaces_assignment_id = NULL.
- Accept — replacement: ACTIVE → REPLACED, new → ACTIVE, replaces_assignment_id set.
- ACTIVE cancel guard: blocked when PENDING_OFFER exists for same slot.
- Content ownership: assert replacement transaction issues no UPDATE on content tables.
- Term status at acceptance: COMPLETED or ARCHIVED term blocks acceptance with 400.
- Normal cancel blocked by COMPLETED/ARCHIVED term: 400 for **all roles including MAIN_ADMIN**.
- MAIN_ADMIN normal cancel in UPCOMING/ACTIVE term: succeeds (global scope, no dept restriction).
- Emergency cancel: MAIN_ADMIN can cancel stranded PENDING_OFFER in COMPLETED/ARCHIVED term; non-MAIN_ADMIN gets 403; ACTIVE row gets 400; UPCOMING/ACTIVE term gets 400.
- ACTIVE assignment in COMPLETED term: cannot be cancelled by any role (no emergency-cancel path exists).
- NULL `cancelled_reason` on CANCELLED row: DB CHECK violation → service returns 400. Must be tested directly against the DB to verify the IS NOT NULL guard works (NULL passes `char_length(btrim(NULL)) >= 1` without the guard).
- Empty string `cancelled_reason`: DB CHECK violation → service returns 400.
- Whitespace-only `cancelled_reason` (e.g. `" "`): DB CHECK violation → service returns 400.
- Valid non-empty `cancelled_reason`: CHECK passes.
- Instructor deactivation: deactivated instructor cannot accept (V1 fails).
- Subject normalization: "CS 301 " and "CS 301" treated as same slot.

### DB Integration Tests

- `uq_ta_active_section_term_subject`: second ACTIVE row → IntegrityError.
- `uq_ta_pending_section_term_subject`: second PENDING_OFFER for same slot (any instructor) → IntegrityError.
- lower(btrim()) normalization: "CS 301 " and " CS 301" and "CS 301" collide on both indexes.
- Replacement transaction: concurrent duplicate accept → first succeeds, second gets 422.
- InstructorDepartment `is_active`: deactivated instructor loses dept scope after M1 fix.
- replaces_assignment_id chain: three-link replacement history navigable.
- V8 dept/section mismatch: row fails; other valid rows succeed.
- V8 section ambiguous: row fails with SECTION_AMBIGUOUS.
- Deadlock scenario (Case D): cancellation and acceptance competing on same slot → one proceeds, other gets 409 or is retried.
- Case E Ordering A — offer creation commits first: term status is ACTIVE at time of FOR SHARE; offer-creation transaction commits; term transitions to COMPLETED afterward. Expected: PENDING_OFFER row exists, instructor can decline it, MAIN_ADMIN can emergency-cancel it. Test using synchronization barriers — do not rely on sleep-based timing.
- Case E Ordering B — term transition commits first: term transitions to COMPLETED; offer-creation transaction then acquires FOR SHARE and reads COMPLETED. Expected: service returns 400, no PENDING_OFFER inserted. Test using synchronization barriers.

### Router Tests (HTTP Layer)

- Authorization matrix: each endpoint × each role (401/403 where matrix says NO).
- Accept own offer only: instructor A cannot accept instructor B's offer (403).
- MAIN_ADMIN cannot accept on behalf of instructor (403).
- HOD cross-dept: HOD of Dept A cannot cancel assignment in Dept B (403).
- Normal cancel in COMPLETED term: 400 for HOD/STAFF; MAIN_ADMIN uses emergency-cancel endpoint.
- Emergency cancel by HOD: 403.
- AUTH DEPT_STAFF: with delegation can create offer; without delegation gets 403.
- Student endpoint: ACTIVE only; excludes PENDING_OFFER, REPLACED, CANCELLED; excludes ARCHIVED term.
- Student endpoint — multi-correction placement selection: student has two successive corrections for the same effective_term_id (each in its own transaction at T1 and T2 where T1 \< T2). Query for that term returns the T2 correction (started_at DESC selects later transaction; ended_at of T1 row = T2, ended_at of T2 row = NULL or later). Verify T1 row is not selected.
- Student endpoint — historical placement: student has an INITIAL placement effective for term A, and a CORRECTION effective for term B (B.start_date > A.start_date). Query for term A returns the INITIAL placement. Query for term B returns the CORRECTION. Query for term C (C.start_date > B.start_date, no placement for C) returns the CORRECTION (eff.start_date DESC selects the most recently effective placement whose start_date ≤ req.start_date).
- Stranded-offers endpoint: MAIN_ADMIN only; returns PENDING_OFFERs in COMPLETED/ARCHIVED terms.
- Bulk: valid 7-column CSV (no semester column) with valid term_id creates correct PENDING_OFFER count; term applied uniformly from session.
- Bulk: every unsuccessful row is FAILED (no SKIPPED); error_code and error_message populated on every FAILED row.
- Bulk: section ambiguous (same section name, different semester_levels in same program) → FAILED row with SECTION_AMBIGUOUS, not a silent skip.
- Bulk SQL: dept name match and dept code match both resolve to the same section correctly (operator precedence verified).
- Bulk: CSV with 8 columns (old format including semester column) → rejected with clear format error at upload time.

### Notification Tests

- Notification row in transaction: rolls back with transaction rollback.
- Email scheduled after successful commit only.
- Emergency cancel triggers notification to instructor and audit entry TEACHING_OFFER_EMERGENCY_CANCELLED.

## §25 Phase 7 Dependencies

- Phase 6 uses `subject_name` free text. Phase 7 adds a formal Course catalog. Migration in Phase 7: add nullable `course_id FK→courses.id` on `teaching_assignments`.
- Phase 7 may tighten the partial unique indexes to use `course_id` instead of `lower(btrim(subject_name))`.
- "Department offering the subject" is derived via section→program→department JOIN in Phase 6. Phase 7's course catalog may add a direct course→department FK.
- Phases 9/10 must implement `created_by_user_id` FK on content models per §11 invariant.
- Phases 9/10 must implement the archival visibility filter per §13.
- **Student endpoint — no Phase 8 dependency (confirmed v2.9):** `student_placements` (Phase 4) records `section_id` (nullable), `effective_term_id FK → academic_terms`, `ended_at` (**TIMESTAMPTZ**, NULL = current), and `started_at` (TIMESTAMPTZ, `server_default=NOW()` = transaction-start time). `AcademicTerm.start_date` is **DATE**. Comparison requires explicit timezone conversion: `req.start_date::timestamp AT TIME ZONE 'Asia/Karachi'`. No unique constraint on `(student_id, effective_term_id)`. ORDER BY: `eff.start_date DESC, sp.started_at DESC, sp.ended_at DESC NULLS FIRST`. The third key handles any same-transaction correction chain: the final row always wins via NULLS FIRST (while current) or higher `ended_at` (after superseded). The service enforces one correction per HTTP request structurally (`correct_placement` performs one close + one insert per call). Full selection rule and tie-breaker analysis in §20. Historical lookup limitation: anchors at term start_date; mid-term corrections outside Phase 6 scope.

## §26 Implementation Milestones

M1 Dept Management + Notifications Infrastructure \~2 days

- Migration: add `is_active` + `assigned_by_user_id` to `instructor_departments`; add indexes
- **Update DepartmentScopeRepository.user_has_department_permission() — mandatory**
- New permissions: `instructor.view`, `instructor.manage` in PermissionCode + ROLE_PERMISSIONS
- Instructor dept CRUD endpoints; migration: create `notifications` table; new `notifications/` module
- Tests: dept CRUD, is_active scope enforcement, notifications CRUD

M2 Teaching Assignment Offer/Accept/Decline/Cancel \~3 days

- Migration: create `teaching_assignments` with all constraints including `lower(btrim(subject_name))` indexes
- New `teaching/` module; new permission `teaching_assignment.view`
- Offer creation (FOR SHARE term lock inside transaction, V1–V7, btrim normalization, notifications, audit)
- Accept (term lock via FOR SHARE, Case B/C concurrency); decline; normal cancel; cancel guard
- Emergency cancel endpoint (MAIN_ADMIN, TEACHING_OFFER_EMERGENCY_CANCELLED audit)
- Stranded-offers listing endpoint
- Student endpoint: `GET /students/me/section-instructors?term_id=` — placement selection from StudentPlacement history (see §20); ORDER BY `eff.start_date DESC, sp.started_at DESC, sp.ended_at DESC NULLS FIRST`; timezone-safe: `ended_at >= (req.start_date::timestamp AT TIME ZONE 'Asia/Karachi')`; third key handles any correction chain (final row always wins); supports current and historical terms; returns empty list if no placement found, section_id IS NULL, or no ACTIVE assignment
- Tests: state machine, V-rules, authorization matrix, term lock, emergency cancel

M3 Replacement Workflow + History + Admin Endpoints \~2 days

- Atomic replacement transaction with consistent lock order (Case D deadlock prevention)
- replaces_assignment_id chain; replacement notifications; history endpoints
- Admin-level listing; AUTH DEPT_STAFF authorization via DepartmentStaffPermission
- Audit event logging for all state transitions including emergency cancel
- Tests: atomic replacement, deadlock scenario (Case D), history chain, dept staff authorization

M4 Bulk CSV Import \~3 days

- Migration: create `bulk_teaching_sessions` + `bulk_teaching_row_results` tables
- Bulk upload: CSV parse with 7 columns (instructor_email_or_id, department, program, section, subject_name, subject_code, note — no semester column); term_id from session; V8 section resolution (dept+program+section); no silent skipping; btrim normalization on subject_name
- Bulk preview (M2 confirm); bulk processing (M3: create PENDING_OFFER per valid row, notifications)
- Tests: valid CSV, invalid rows (all FAILED with error codes — no SKIPPED), section not found, section ambiguous, dept name vs code match, partial failure

## §27 Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| DepartmentScopeRepository not updated in M1 | M1 makes the DependencyScope update mandatory with an integration test verifying deactivated instructor loses scope. |
| Race: two concurrent accept requests for same offer | SELECT FOR UPDATE serializes; ACTIVE partial unique index as final safety net → 422/409. |
| Term status change concurrent with acceptance | SELECT FOR SHARE on academic_terms row inside acceptance transaction (Case A). |
| Deadlock: cancel-ACTIVE vs accept-replacement | Consistent lock order (term → PENDING_OFFER → ACTIVE) for all slot operations (Case D). Deadlock caught → 409 with retry advice. |
| Stranded PENDING_OFFER rows in COMPLETED/ARCHIVED terms | Stranded-offers listing API; MAIN_ADMIN emergency cancel endpoint (PENDING_OFFERs only). No auto-cancellation. ACTIVE assignments in frozen terms are permanent historical records — no cancel path. |
| Section ambiguity in bulk import (same name, different semester levels) | V8 returns SECTION_AMBIGUOUS error — never silently chooses. HOD uses manual endpoint for such rows. |
| Subject name collisions across normalized/un-normalized representations | Service layer btrim()s all subject_name values before INSERT and before slot comparison. Indexes use lower(btrim(subject_name)). |
| Email delivery failure | In-portal Notification row is durable. Email is best-effort. Redis-backed queue is a future enhancement. |
| Content item gets wrong created_by_user_id if replacement service accidentally touches content tables | Replacement transaction scope is teaching_assignments + notifications only. Code review checkpoint. |

## §28 Decisions Log (All Questions Resolved)

Q1 — DepartmentScopeRepository Update Timing

When to update DepartmentScopeRepository after adding is_active?

**Mandatory in M1.** Update DependencyScope atomically with the migration. Integration test verifies it.

Q2 — COMPLETED Term Behavior

Can new assignment offers be created or accepted for COMPLETED terms?

**COMPLETED = Frozen.** No new offers, no acceptance, no replacement, no normal cancellation. MAIN_ADMIN emergency cancel available for stranded PENDING_OFFERs. ARCHIVED additionally triggers §13 content visibility rules.

Q3 — Instructor Account Deactivation

What happens to pending offers when an instructor is deactivated?

**No auto-cancellation.** PENDING_OFFER rows remain recorded. ACTIVE records remain. Department arranges replacement through normal workflow. Account inactive status is distinct from assignment status.

Q4 — Assignment History Access

Who can see REPLACED and DECLINED assignments?

MAIN_ADMIN: global. HOD: dept scope. INSTRUCTOR: own rows only (personal status history, not resource access). Replaced instructor does NOT retain teaching-management access.

Q5 — Notification Listing Scope

Return all or unread only?

**Return recent (read + unread).** Include `is_read` in response. Default: last 50. `?unread_only=true` available.

Q6 — MAIN_ADMIN Accept on Behalf of Instructor

Can MAIN_ADMIN accept or decline on behalf of an instructor?

**No.** Only the instructor receiving the offer can accept or decline. MAIN_ADMIN retains global oversight and emergency cancellation only.

---

Phase 6 Technical Design — v2.9 · 2026-12-12 · Design review only. No implementation until approval.