Phase 6 Technical Design

v2.1 · 2026-11-29 · Design Review Only

Overview

[§01 Executive Summary](#s01)[§02 Architecture Findings](#s02) [§03 Implementation Findings](#s03)[§04 Scope](#s04)[§05 Out of Scope](#s05)

Instructor Management

[§06 Instructor Management](#s06)[§07 Department Association](#s07)[§08 Cross-Dept Workflow](#s08)

Assignment Lifecycle

[§09 Assignment Lifecycle](#s09)[§10 Replacement Workflow](#s10) [§11 Content Ownership & Access](#s11)[§12 Semester Restrictions](#s12)[§13 Archival Visibility](#s13)

Import & Notifications

[§14 Bulk Import](#s14)[§15 Notifications](#s15)

Authorization & API

[§16 Authorization Matrix](#s16)[§17 Permissions](#s17) [§18 Database Design](#s18)[§19 Constraints & Indexes](#s19)[§20 API Endpoints](#s20)

Implementation

[§21 Audit Events](#s21)[§22 Concurrency](#s22) [§23 Error Handling](#s23)[§24 Testing](#s24) [§25 Phase 7 Deps](#s25)[§26 Milestones](#s26) [§27 Risks](#s27)[§28 Decisions Log](#s28)

v2.1 · Design Review Only

# Phase 6 — Teaching Assignment Management

Technical Design Report · v2.1 Corrections Applied

**Project:** NUML University Management System **Phase:** 6 of \~10 **Status:** Awaiting Implementation Approval **Date:** 2026-11-29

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

### v2.1 Corrections Summary

| # | Correction | Sections Affected |
| --- | --- | --- |
| C1 | Pending-offer unique index changed to `(section_id, term_id, lower(subject_name))` — no `instructor_id`. Only one pending offer per teaching slot at a time. | §04 V5, §09, §18, §19, §22, §23, §24 |
| C2 | Archival visibility rewritten: operational content hidden; published final results remain visible; records retained in DB. Documented as cross-phase architectural requirement. | §04, §13 |
| C3 | Bulk import CSV gets Department column; validation against section→program→department documented. | §14, §18, §19, §20 |
| C4 | Student-facing assigned-instructor view added (removed from out-of-scope). | §04, §05, §16, §20, §24 |
| C5 | Authorized department staff can manage assignments via existing DepartmentStaffPermission delegation. | §16, §17 |
| C6 | Content access after replacement clearly distinguished across four roles/concepts. | §11 |
| C7 | `replaces_assignment_id` self-referencing FK added to TeachingAssignment for explicit replacement history. | §10, §18, §19, §20 |
| C8 | Assignment detail field sources documented. | §09, §20 |
| C9 | Concurrency revised: three explicit cases (A/B/C) with correct lock-ordering and constraint fallback. | §22 |
| C10 | All six open questions resolved with stated decisions. | §28 |
| C11 | Instructor account deactivation made definitive — no longer an open question. | §06, §12 |
| C12 | Notification reliability language made precise: at-most-once email, durable in-portal rows. | §15 |
| C13 | COMPLETED term status defined as frozen (all assignment changes blocked). ARCHIVED additionally triggers content visibility rules. | §12, §13 |
| C14 | Internal inconsistencies fixed: audit action names aligned, error codes standardized, HOD cancel scope clarified. | §03, §09, §21, §23 |

### Key Architecture Decisions (Confirmed)

- HOD creates PENDING_OFFER; instructor accepts → ACTIVE or declines → DECLINED.
- Only **one pending offer per teaching slot** at any time (slot = section + term + subject).
- Cross-department teaching allowed: instructor only needs INSTRUCTOR role, not InstructorDepartment membership in target department.
- COMPLETED term = frozen (no new assignment operations). ARCHIVED = frozen + operational content hidden.
- In-portal Notification rows written synchronously in DB transaction; email at-most-once via BackgroundTasks.
- Bulk import creates PENDING_OFFER rows only — never direct ACTIVE assignments.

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
- DepartmentStaffPermission system exists for role-bound permission delegation to DEPARTMENT_STAFF. DepartmentScopeRepository.\_staff_assignment_grants() already checks this.
- Section model: has `program_id FK→programs`. Programs have `department_id FK→departments`. Section has NO term_id — sections persist across terms.

Gap: DepartmentScopeRepository Missing is_active Filter

`user_has_department_permission()` INSTRUCTOR branch checks InstructorDepartment WITHOUT `is_active` filter. After Phase 6 adds `is_active` to that table, this method must be updated in M1. If not updated, deactivated instructors retain department scope access — a security gap.

## §03 Current Implementation Findings

### InstructorDepartment Table (Current State)

```
-- Current: instructor_departments
-- Columns: id, user_id FK→users CASCADE, department_id FK→departments RESTRICT,
--          created_at, updated_at
-- Constraint: UniqueConstraint(user_id, department_id)
-- MISSING: is_active, assigned_by_user_id
```

### AcademicTerm Statuses

Four statuses with CHECK constraint: `UPCOMING → ACTIVE → COMPLETED → ARCHIVED`. Partial unique index ensures only one ACTIVE term at a time.

### Permission Catalogue Gaps

| Permission | Exists? | Action |
| --- | --- | --- |
| `course.assign_instructor` | YES — HOD | Reuse for all HOD/staff write operations |
| `instructor.view` | NO | Add Phase 6 |
| `instructor.manage` | NO | Add Phase 6 |
| `teaching_assignment.view` | NO | Add Phase 6 |

### Audit Constants Gaps Fixed v2.1

The following audit action names are used throughout this document. They must be added to `backend/app/modules/audit/constants.py`:

```
-- AuditAction additions (exact string values):
INSTRUCTOR_DEPT_ADDED        = "instructor_dept.added"
INSTRUCTOR_DEPT_DEACTIVATED  = "instructor_dept.deactivated"
INSTRUCTOR_DEPT_REACTIVATED  = "instructor_dept.reactivated"
TEACHING_OFFER_CREATED       = "teaching.offer_created"
TEACHING_OFFER_ACCEPTED      = "teaching.offer_accepted"
TEACHING_OFFER_DECLINED      = "teaching.offer_declined"
TEACHING_OFFER_CANCELLED     = "teaching.offer_cancelled"
TEACHING_ASSIGNMENT_CANCELLED= "teaching.assignment_cancelled"
TEACHING_ASSIGNMENT_REPLACED = "teaching.assignment_replaced"
TEACHING_BULK_UPLOADED       = "teaching.bulk_uploaded"
TEACHING_BULK_CONFIRMED      = "teaching.bulk_confirmed"
TEACHING_BULK_COMPLETED      = "teaching.bulk_completed"

-- AuditEntityType additions:
INSTRUCTOR_DEPARTMENT  = "instructor_department"
TEACHING_ASSIGNMENT    = "teaching_assignment"
BULK_TEACHING_SESSION  = "bulk_teaching_session"
```

## §04 Phase 6 Scope

1. **Instructor department membership management** — HOD adds/deactivates instructors; `is_active` filter on scope checks updated in M1.
2. **Teaching assignment offer lifecycle** — HOD creates one PENDING_OFFER per slot; instructor accepts (→ ACTIVE) or declines (→ DECLINED); HOD can cancel (→ CANCELLED).
3. **Replacement workflow** — HOD creates new offer to Teacher B; Teacher A remains ACTIVE until Teacher B accepts; atomic REPLACED/ACTIVE swap.
4. **In-portal and email notifications** — new Notification table; instructor notified on offer; HOD notified on response.
5. **Assignment history** — terminal states preserved permanently; `replaces_assignment_id` tracks explicit replacement chain.
6. **Bulk CSV import** — M1/M2/M3 pattern; creates PENDING_OFFER rows only.
7. **Student-facing assigned-instructor view** New v2.1 — students see the currently ACTIVE instructor for their own section and term; no assignment management access.
8. **Content ownership invariant** — `created_by_user_id` preserved through replacement; Teacher B gains access to existing resources; Teacher A loses active teaching access.

### Validation Rules (V-Rules)

| Rule | Check | Enforced At |
| --- | --- | --- |
| V1 | Instructor user exists and `users.is_active = TRUE` | Service layer |
| V2 | User has INSTRUCTOR system role (no InstructorDepartment check — cross-dept allowed) | Service layer |
| V3 | Section exists and `sections.is_active = TRUE` | Service layer |
| V4 | Term exists and status ∈ {UPCOMING, ACTIVE} (COMPLETED and ARCHIVED both blocked) | Service layer — checked at offer creation AND at offer acceptance |
| V5 Fixed | No existing PENDING_OFFER for **(section_id, term_id, lower(subject_name))** — only one pending offer per slot regardless of instructor | Partial unique index (DB) + service pre-check for user-friendly error |
| V6 | At acceptance: if existing ACTIVE row for (section_id, term_id, lower(subject_name)) exists → replacement path, not conflict | Service layer, atomic transaction (see §22) |
| V7 | `btrim(subject_name)` length ≥ 1 | DB CHECK + service layer |
| V8 New | Bulk import: CSV row's department matches section's actual department (section→program→department) | Bulk service layer during M1 validation |

## §05 Explicit Out-of-Scope Items

- **Course catalog / Course model** — subject_name is free text until Phase 7.
- **Assignment editing after ACTIVE** — ACTIVE assignments are immutable; cancel and re-offer to change subject/section.
- **Content item implementation** (grades, attendance, assignments) — Phases 9/10; Phase 6 establishes the content ownership and access invariant as an architectural rule only.
- **Redis-backed notification queue** — email remains at-most-once BackgroundTasks; a persistent queue is a future enhancement identified in §27.
- **Frontend implementation** — backend only.
- **InstructorProfile extension** — no separate profile table; instructor = users row + INSTRUCTOR role.
- **Instructor self-registration for departments** — only HOD/MAIN_ADMIN can add.

Removed from Out-of-Scope (v2.1)

"Student-facing assignment views" is no longer out of scope. Students must see the currently ACTIVE instructor for their own section. See §04 and §20 for the student endpoint specification.

## §06 Instructor Management Design

Instructor identity = `users` row (`is_active = TRUE`) + INSTRUCTOR in `user_roles`. No InstructorProfile table.

### Instructor Account Deactivation Definitive v2.1

Decision (Closed)

When `users.is_active` is set to FALSE:

- The instructor cannot log in and cannot accept or decline pending offers.
- Existing PENDING_OFFER rows remain recorded — not auto-cancelled, not silently deleted.
- Existing ACTIVE TeachingAssignment records remain recorded as historical fact.
- The department arranges replacement through the normal cancellation/replacement workflow.
- The account's inactive status is distinct from any assignment's status. Setting `users.is_active = FALSE` does NOT trigger any cascade on `teaching_assignments`.

### Instructor Listing for HOD

HOD searches all users with INSTRUCTOR role (global user search filtered by role). InstructorDepartment membership is NOT required to create an offer — it is administrative tracking only.

## §07 Department Association Design

### InstructorDepartment Changes (Phase 6 Additions)

```
-- New columns on instructor_departments:
ALTER TABLE instructor_departments
  ADD COLUMN is_active           BOOLEAN NOT NULL DEFAULT TRUE,
  ADD COLUMN assigned_by_user_id UUID REFERENCES users(id) ON DELETE RESTRICT;

-- Partial index for active-membership lookups:
CREATE INDEX ix_instructor_depts_dept_active
  ON instructor_departments(department_id, user_id) WHERE is_active = TRUE;

CREATE INDEX ix_instructor_depts_user_active
  ON instructor_departments(user_id) WHERE is_active = TRUE;
```

M1 Mandatory: Update DepartmentScopeRepository

After adding `is_active`, `DepartmentScopeRepository.user_has_department_permission()` MUST add `InstructorDepartment.is_active == True` to its INSTRUCTOR branch. This is mandatory in M1 — not optional. Failing to update it means deactivated instructors retain department scope access.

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
| Administrative scope | `instructor_departments` | Department-level visibility (sections, students, grades) for instructors who belong to that department administratively |
| Teaching resource scope | `teaching_assignments` (ACTIVE) | Specific section actions (attendance, grades, materials) for the assigned course — regardless of InstructorDepartment membership |

These two scopes are independent. An instructor with an ACTIVE TeachingAssignment in a foreign department gains access only to the specific section they are teaching — not full department-level access.

## §09 Teaching Assignment Lifecycle

### Status Enum

| Status | Meaning | Terminal? |
| --- | --- | --- |
| PENDING_OFFER | HOD created offer; awaiting instructor response | No |
| ACTIVE | Instructor accepted; currently teaching | No (→ REPLACED or CANCELLED) |
| DECLINED | Instructor declined | Yes |
| CANCELLED | HOD cancelled before acceptance, or cancelled an ACTIVE assignment | Yes |
| REPLACED | Superseded by new instructor accepting an offer | Yes |

### Allowed Transitions

| From | To | Actor | Condition |
| --- | --- | --- | --- |
| PENDING_OFFER | ACTIVE | Instructor (self only) | Term status ∈ {UPCOMING, ACTIVE}; no existing ACTIVE row → simple accept; existing ACTIVE row → replacement swap (§10) |
| PENDING_OFFER | DECLINED | Instructor (self only) | Always allowed regardless of term status |
| PENDING_OFFER | CANCELLED | HOD (dept scope) or MAIN_ADMIN | `cancelled_reason` required |
| ACTIVE | REPLACED | System only (§10 atomic swap) | Only during replacement acceptance transaction |
| ACTIVE | CANCELLED | HOD (dept scope) or MAIN_ADMIN | `cancelled_reason` required; blocked if a PENDING_OFFER exists for same slot (must cancel the offer first) |

HOD Dept Scope for Cancel Fixed v2.1

HOD can cancel any PENDING_OFFER or ACTIVE assignment that falls within their department scope (not just offers they personally created). The section must belong to a program in the HOD's department. MAIN_ADMIN can cancel any assignment globally.

### Assignment Detail Field Sources New v2.1

| Display Field | Source |
| --- | --- |
| Subject / course name | `teaching_assignments.subject_name` |
| Course code | `teaching_assignments.subject_code` (nullable) |
| Program | `sections.program_id → programs.name` |
| Section | `sections.name` |
| Semester | `academic_terms.name` (e.g. "Fall 2026") |
| Department offering the subject | `sections.program_id → programs.department_id → departments.name` (JOIN chain) |
| Assignment status | `teaching_assignments.status` |
| Assigned by | `teaching_assignments.offered_by_user_id → users.first_name + last_name` |
| Assignment date | `teaching_assignments.created_at` |
| Previous instructor (if replacement) | `teaching_assignments.replaces_assignment_id → teaching_assignments.instructor_id → users.first_name + last_name` |

## §10 Replacement Workflow

### Overview

Teacher A is ACTIVE for slot X (section S, term T, subject "CS-301"). HOD decides to replace them with Teacher B. HOD creates a new offer to Teacher B — this creates a PENDING_OFFER row for slot X. Teacher A continues teaching until Teacher B accepts. On Teacher B's acceptance, an atomic transaction sets Teacher A → REPLACED and Teacher B → ACTIVE.

One Pending Offer Per Slot (v2.1 Rule)

With the corrected V5 constraint — `(section_id, term_id, lower(subject_name)) WHERE status='PENDING_OFFER'` — only one pending offer may exist per teaching slot at any time. The HOD cannot create two simultaneous competing replacement offers to two different instructors for the same slot. If Teacher B declines, the PENDING_OFFER is DECLINED (terminal), and the HOD may then create a new offer to Teacher C.

### replaces_assignment_id New v2.1

When Teacher B accepts and Teacher A is REPLACED, Teacher B's new ACTIVE assignment row gets `replaces_assignment_id = Teacher A's assignment ID`. This is set during the acceptance transaction.

- Self-referencing FK: `teaching_assignments.replaces_assignment_id → teaching_assignments.id ON DELETE RESTRICT`
- NULL when this is the first assignment for the slot (no predecessor)
- For a chain of replacements: C.replaces_assignment_id → B.id, B.replaces_assignment_id → A.id
- The assignment detail view traverses this chain to show the previous instructor without relying on (section, term, subject) pattern-matching

### Atomic Replacement Transaction

```
BEGIN;

-- Step 1: Lock the PENDING_OFFER row being accepted (Teacher B):
SELECT id, instructor_id, section_id, term_id, subject_name, status
  FROM teaching_assignments
  WHERE id = :offer_id
    AND status = 'PENDING_OFFER'
  FOR UPDATE;
-- If status ≠ PENDING_OFFER after lock: raise 422 Invalid Transition.

-- Step 2: Find and lock the existing ACTIVE row for the same slot:
SELECT id, instructor_id
  FROM teaching_assignments
  WHERE section_id = :section_id
    AND term_id    = :term_id
    AND lower(subject_name) = lower(:subject_name)
    AND status = 'ACTIVE'
  FOR UPDATE;
-- If no ACTIVE row: skip to Step 4 (simple first-accept, no REPLACED transition).

-- Step 3 (replacement only): Set old ACTIVE → REPLACED:
UPDATE teaching_assignments
  SET status = 'REPLACED', updated_at = NOW()
  WHERE id = :old_active_id;

-- Step 4: Set PENDING_OFFER → ACTIVE, record predecessor:
UPDATE teaching_assignments
  SET status = 'ACTIVE',
      responded_at = NOW(),
      replaces_assignment_id = :old_active_id,  -- NULL for first-assign
      updated_at = NOW()
  WHERE id = :offer_id;

-- Step 5: Write Notification row for replaced instructor (if replacement):
INSERT INTO notifications (user_id, type, is_read, payload, created_at, updated_at)
  VALUES (:old_instructor_id, 'TEACHING_ASSIGNMENT_REPLACED', FALSE,
          :payload, NOW(), NOW());

-- Step 6: Write Notification row for HOD:
INSERT INTO notifications ...

-- Safety net: uq_ta_active_section_term_subject fires if two ACTIVE rows
--             would result — rolls back the transaction with IntegrityError.

COMMIT;
-- After commit: schedule email via BackgroundTasks (at-most-once).
```

### Content Ownership on Replacement

Invariant: Never Update created_by_user_id on Content

The replacement transaction touches ONLY `teaching_assignments` and `notifications` rows. It must NOT issue any UPDATE on content-item tables (Phases 9/10). Content created by Teacher A retains Teacher A's `created_by_user_id` permanently. This is an architectural invariant enforced by the transaction scope — not a runtime check.

## §11 Content Ownership and Resource Access

Four distinct concepts must not be conflated:

| Concept | Definition | After Replacement |
| --- | --- | --- |
| **1. Current teaching assignment owner** | Instructor with ACTIVE TeachingAssignment for the slot | Teacher B — gains full teaching-management access to the section (attendance, grades, materials upload) through the ACTIVE assignment |
| **2. Original content creator** | `created_by_user_id` on a content item (Phase 9/10) | Remains Teacher A for items Teacher A created. Never changed. UI shows Teacher A as uploader/creator of those items even after replacement. |
| **3. Historical assignment owner** | Instructor whose `teaching_assignments` row has status REPLACED or CANCELLED | Teacher A — historical record is permanent. No active teaching access is granted through a REPLACED row. |
| **4. Access to existing teaching resources** | Ability to view/use content (materials, quizzes) already in the section | Teacher B gains access to ALL existing course content in the section through the ACTIVE assignment — including content created by Teacher A. Access is scoped to the ACTIVE assignment, not department membership. |

### Teacher A After Replacement

- Teacher A's `teaching_assignments` row transitions to REPLACED — a terminal, read-only state.
- Teacher A loses teaching-management access to the replaced slot: cannot mark attendance, enter grades, or upload materials for that section/term.
- Teacher A does NOT retain read-only access to the replaced slot's teaching resources through the normal instructor portal. A REPLACED row does not grant resource access.
- If Teacher A has InstructorDepartment membership in the target department, that administrative scope does NOT re-grant access to the specific replaced teaching resources.
- Teacher A retains a view of their own personal assignment status history (their own REPLACED row) for informational purposes only.

### Teacher B After Acceptance

- ACTIVE assignment row grants access to: the specific section's attendance, marks entry, and existing course materials.
- New content created by Teacher B carries Teacher B's `created_by_user_id`.
- Teacher B views existing content in the section — including items attributed to Teacher A — but cannot edit Teacher A's attributions.

### Student Access

- Students retain uninterrupted access to all existing course content throughout and after a replacement.
- Existing content continues to show its original creator (Teacher A) for attribution purposes.

### Historical Attribution (Cross-Phase Invariant)

Phases 9 and 10 must implement `created_by_user_id` FK on all content models in accordance with this rule. The field is set once at creation and never updated by any replacement, cancellation, or deactivation operation.

## §12 Semester Lifecycle Restrictions

### Term Status Rules for Assignment Operations Fixed v2.1

| Term Status | Create Offer | Accept Offer | Decline Offer | Cancel Offer | Cancel Active |
| --- | --- | --- | --- | --- | --- |
| UPCOMING | YES | YES | YES | YES | YES |
| ACTIVE | YES | YES | YES | YES | YES |
| COMPLETED | NO (frozen) | NO (frozen) | YES | YES (admin only) | NO (frozen) |
| ARCHIVED | NO | NO | YES | YES (admin only) | NO |

### COMPLETED vs ARCHIVED New v2.1

| Status | Assignment Operations | Portal Content Visibility |
| --- | --- | --- |
| COMPLETED | Frozen: no new offers, no acceptance, no replacement, no cancellation through normal workflow. Admin-only emergency cancellation of stranded offers is allowed. | No change to portal visibility. Operational content (attendance, materials, grades) remains accessible during COMPLETED status. |
| ARCHIVED | Same as COMPLETED (all assignment changes blocked). | Operational content is hidden from normal portal access (see §13 for exact rules). |

Term Status Checked Twice

V4 is checked at **offer creation time** and again at **acceptance time**. A term may transition from ACTIVE to COMPLETED between when an offer is created and when the instructor responds. If the term is COMPLETED or ARCHIVED at acceptance time, the acceptance is blocked with error 400.

## §13 Archival Visibility Behavior Rewritten v2.1

Cross-Phase Architectural Requirement

The archival visibility rules apply to content implemented in Phases 9 and 10. Phase 6 establishes these rules as architectural requirements. Phases 9 and 10 must implement the visibility filters in accordance with them. Do NOT implement Phase 9 or Phase 10 content in Phase 6.

### Three Distinct Concerns

| Concern | Rule |
| --- | --- |
| **1. Operational content visibility** | When a term is ARCHIVED, operational semester content is **hidden** from normal portal access for all roles: students, instructors, HODs, and MAIN_ADMIN. Operational content includes: attendance records, uploaded materials, quizzes, internal marks, and other teaching records tied to that term. These records remain stored in PostgreSQL — no deletion is performed. The portal filter suppresses them from normal views. |
| **2. Published final academic results** | Published final marks and results from ARCHIVED semesters **remain visible to students**. Final results are distinct from operational marks. The visibility filter must NOT apply to published results. |
| **3. Historical database retention** | All records — assignments, attendance, marks, notifications, audit logs — remain stored in PostgreSQL regardless of term status. ARCHIVED does not trigger any deletion, truncation, or cascade. Records are available to system administrators via direct queries and future reporting tools. |

### Teaching Assignment Records for Archived Terms

- All TeachingAssignment rows for an ARCHIVED term are retained and visible to HOD/MAIN_ADMIN for administrative history.
- ACTIVE assignments at the time of archiving remain readable (read-only) for administrative purposes.
- PENDING_OFFER rows for an archived term are blocked from acceptance. They must be manually cancelled by HOD/admin. The API should expose a list of "stranded offers" for archived terms.
- These assignment records are NOT part of the "operational content" that is hidden from students and instructors — assignment metadata is administrative, not operational content.

### Implementation Note for Phases 9/10

When Phases 9 and 10 implement attendance, materials, and marks, every query that returns those records to portal users must include a filter: `JOIN academic_terms ON ... WHERE academic_terms.status != 'ARCHIVED'` — except queries for published final results, which must explicitly bypass this filter.

## §14 Bulk Import Design Updated v2.1

### Overview

Bulk CSV import follows the Phase 5 M1/M2/M3 pattern. It creates PENDING_OFFER rows — not direct ACTIVE assignments. After bulk import, each instructor receives a notification and must accept or decline their offer individually. The bulk session's `department_id` records which HOD initiated the import — it does not replace per-row department validation.

### CSV Column Specification

| Column | Required | Description |
| --- | --- | --- |
| `instructor_email_or_id` | Yes | Email or UUID of an active user with INSTRUCTOR role |
| `department` | Yes | Department name or code that the section belongs to. Validated against section→program→department. |
| `subject_name` | Yes | Free-text subject name (until Phase 7 course catalog) |
| `subject_code` | No | Optional short code |
| `section` | Yes | Section name within the department's program |
| `semester` | Yes | Term identifier (e.g. "Fall 2026" or term UUID) |
| `note` | No | Optional note for the offer |

### Department Column Validation (V8) New v2.1

The `department` column in each CSV row is validated as follows:

1. Resolve the section by name and term.
2. Look up `sections.program_id → programs.department_id → departments` to find the section's actual department.
3. Compare the CSV row's `department` value against the section's actual department (name or code match, case-insensitive).
4. If they do not match: row validation fails with error code `DEPT_SECTION_MISMATCH` and message: "Section '\[section\]' belongs to department '\[actual dept\]', not '\[csv dept\]'. Correct the department column."

Session-Level vs Row-Level Department

The bulk session's `department_id` is the HOD's own department — it scopes which HOD initiated the upload and is used for scope authorization checks. It does NOT replace per-row department validation. A HOD from Department A may import rows that assign instructors to Department A's sections only. Cross-department assignments via bulk import are allowed (instructor from Dept B assigned to Dept A section) — only the section must belong to the HOD's department.

### Cross-Department Instructor Handling in Bulk Import

- V2 applies: instructor only needs INSTRUCTOR role, not InstructorDepartment membership in the target department.
- The assignment detail will correctly show the section's owning department as "Department offering the subject".
- The instructor's home department (from InstructorDepartment) is NOT checked during bulk validation.

### Row Error Requirements

- Every invalid row must have an actionable error code and message. No silent skipping.
- A row's failure does not block other valid rows from proceeding in M3.
- If V5 is violated for a row (slot already has PENDING_OFFER): error code `SLOT_ALREADY_PENDING` — "A pending offer already exists for section '\[S\]', subject '\[X\]', term '\[T\]'. Cancel the existing offer before uploading a replacement."
- Rows in the bulk import NEVER automatically replace existing active instructors. The HOD must manage replacement through the normal workflow after the offer is accepted.

### Bulk Table Schema

```
CREATE TABLE bulk_teaching_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    uploaded_by_user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    department_id       UUID NOT NULL REFERENCES departments(id) ON DELETE RESTRICT,
    term_id             UUID NOT NULL REFERENCES academic_terms(id) ON DELETE RESTRICT,
    status VARCHAR(30) NOT NULL
      CHECK (status IN ('PENDING','VALIDATED','CONFIRMING','COMPLETED','FAILED','EXPIRED')),
    file_name           VARCHAR(500),
    file_size_bytes     BIGINT,
    file_sha256         CHAR(64),
    total_rows          INTEGER,
    valid_count         INTEGER,
    invalid_count       INTEGER,
    confirmed_rows      JSONB,  -- validated row snapshots for preview/confirm
    imported_count      INTEGER DEFAULT 0,
    failed_count        INTEGER DEFAULT 0,
    expires_at          TIMESTAMPTZ,
    confirmed_by_user_id UUID REFERENCES users(id) ON DELETE RESTRICT,
    confirmed_at        TIMESTAMPTZ,
    processing_started_at TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE bulk_teaching_row_results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    upload_session_id UUID NOT NULL
      REFERENCES bulk_teaching_sessions(id) ON DELETE CASCADE,
    csv_record_number  INTEGER NOT NULL,
    status VARCHAR(30) NOT NULL
      CHECK (status IN ('PENDING','CREATED_OFFER','SKIPPED','FAILED')),
    teaching_assignment_id UUID REFERENCES teaching_assignments(id),
    was_attempted      BOOLEAN NOT NULL DEFAULT FALSE,
    error_code         VARCHAR(100),
    error_message      TEXT,
    is_retryable       BOOLEAN NOT NULL DEFAULT FALSE,
    -- display snapshots:
    instructor_email   VARCHAR(320),
    instructor_name    VARCHAR(300),
    department_name    VARCHAR(200),
    section_name       VARCHAR(200),
    subject_name       VARCHAR(200),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### M1/M2/M3 Processing

- **M1 (Upload & Validate)**: Parse CSV; apply V1–V8 on each row; store snapshots in `confirmed_rows` JSONB; return summary (valid_count, invalid_count, per-row errors).
- **M2 (Preview & Confirm)**: HOD reviews validated preview; confirms — triggers M3; expired sessions cannot be confirmed.
- **M3 (Create Offers)**: For each valid row: INSERT PENDING_OFFER into teaching_assignments; create Notification row; schedule email via BackgroundTasks; record result in bulk_teaching_row_results. Each row in its own sub-transaction — partial failure does not roll back successfully created offers.

## §15 Notification Design Precise v2.1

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
    # payload: {title, message, entity_type, entity_id, extra...}

    __table_args__ = (
        Index("ix_notifications_user_id_is_read", "user_id", "is_read"),
        Index("ix_notifications_user_created", "user_id", text("created_at DESC")),
        CheckConstraint(
            "type IN ("
            "'TEACHING_OFFER_RECEIVED','TEACHING_OFFER_CANCELLED',"
            "'TEACHING_OFFER_ACCEPTED','TEACHING_OFFER_DECLINED',"
            "'TEACHING_ASSIGNMENT_REPLACED','TEACHING_ASSIGNMENT_CANCELLED')",
            name="ck_notification_type",
        ),
    )
```

### Delivery Architecture Precise v2.1

Delivery Guarantees — Exact Specification

- **In-portal Notification rows** are written synchronously inside the same database transaction as the state change. They are durable: if the transaction commits, the notification exists; if it rolls back, the notification does not exist.
- **Email is scheduled via `schedule_email(background_tasks, sender, message)`** AFTER the transaction commits — inside the FastAPI route handler, not inside the transaction block. It is therefore scheduled only on successful commit.
- **Email delivery is at-most-once and best-effort.** FastAPI BackgroundTasks provides no retry, no queue persistence, and no delivery confirmation. Email failures are logged without the message body.
- **Email failure does NOT roll back a committed assignment operation.** The DB transaction and the email send are independent.
- **No persistent retry infrastructure exists in Phase 6.** A Redis-backed email queue (RQ or Celery) is identified as a future enhancement in §27 — it is NOT introduced in Phase 6.

### Notification Types and Triggers

| Type | Trigger | Recipient(s) | Email? |
| --- | --- | --- | --- |
| TEACHING_OFFER_RECEIVED | PENDING_OFFER created | Instructor | Yes |
| TEACHING_OFFER_CANCELLED | HOD cancels PENDING_OFFER | Instructor | Yes |
| TEACHING_OFFER_ACCEPTED | Instructor accepts offer → ACTIVE | HOD + MAIN_ADMIN(s) | Yes (to HOD) |
| TEACHING_OFFER_DECLINED | Instructor declines offer | HOD + MAIN_ADMIN(s) | Yes (to HOD) |
| TEACHING_ASSIGNMENT_REPLACED | Atomic replacement completes | Old instructor (Teacher A) | Yes |
| TEACHING_ASSIGNMENT_CANCELLED | HOD cancels ACTIVE assignment | Instructor | Yes |

### Notification API

| Method | Path | Description |
| --- | --- | --- |
| GET | /api/v1/notifications | Recent notifications for current user (read + unread; `is_read` included). Default: last 50. Query param: ?unread_only=true |
| PATCH | /api/v1/notifications/{id}/read | Mark one notification read |
| POST | /api/v1/notifications/mark-all-read | Mark all as read for current user |

## §16 Authorization Matrix Updated v2.1

| Operation | MAIN_ADMIN | HOD | AUTH DEPT_STAFF | INSTRUCTOR | STUDENT |
| --- | --- | --- | --- | --- | --- |
| List/search instructors | YES | YES (global) | NO | NO | NO |
| View instructor details | YES | YES | NO | YES (self) | NO |
| Add instructor to department | YES (any) | YES (own dept) | NO | NO | NO |
| Deactivate/reactivate dept instructor | YES | YES (own dept) | NO | NO | NO |
| Create PENDING_OFFER | YES | YES (own dept) | YES (if delegated) | NO | NO |
| Cancel PENDING_OFFER | YES | YES (dept scope) | YES (if delegated) | NO | NO |
| Accept PENDING_OFFER | NO | NO | NO | YES (own offer only) | NO |
| Decline PENDING_OFFER | NO | NO | NO | YES (own offer only) | NO |
| Cancel ACTIVE assignment | YES | YES (dept scope) | YES (if delegated) | NO | NO |
| View assignment history | YES (all) | YES (dept scope) | YES (if delegated) | YES (own) | NO |
| Bulk import offers | YES | YES (own dept) | YES (if delegated) | NO | NO |
| View own section's assigned instructor | — | — | — | — | YES (own section) |
| View notifications | YES | YES | YES | YES | YES |

### AUTH DEPT_STAFF — Authorized Department Staff New v2.1

DEPARTMENT_STAFF members receive no teaching-assignment permissions by default (empty permission set). Authorization requires explicit delegation:

1. A HOD or MAIN_ADMIN must create a DepartmentStaffPermission record granting `course.assign_instructor` to that staff member for that specific department.
2. The existing `DepartmentScopeRepository._staff_assignment_grants()` already checks DepartmentStaffPermission — this mechanism requires no new infrastructure.
3. A delegated department staff member's scope is limited to the department for which the permission was granted. They cannot act in other departments even if they have DepartmentStaffAssignment records there.

Scope Isolation Rule

A permission from one role must never be combined with department scope from another role. A DEPARTMENT_STAFF member authorized via DepartmentStaffPermission operates within their staff assignment's department scope only — not within any InstructorDepartment scope, HOD scope, or other role's scope.

### MAIN_ADMIN Accept/Decline Decision Closed v2.1

MAIN_ADMIN cannot accept or decline an offer on behalf of an instructor. Only the instructor receiving the offer may accept or decline. MAIN_ADMIN retains global oversight and authorized cancellation capabilities.

## §17 Permission Catalogue Changes

```
# backend/app/core/permissions.py — Phase 6 additions:
class PermissionCode(str, Enum):
    # ... existing ...
    INSTRUCTOR_VIEW          = "instructor.view"
    INSTRUCTOR_MANAGE        = "instructor.manage"
    TEACHING_ASSIGNMENT_VIEW = "teaching_assignment.view"
```

### Role → Permission Grants (backend/app/modules/auth/constants.py)

| Role | Additions |
| --- | --- |
| MAIN_ADMIN | All permissions (no change — MAIN_ADMIN has all) |
| HOD | `instructor.view`, `instructor.manage`, `teaching_assignment.view` (in addition to existing `course.assign_instructor`) |
| INSTRUCTOR | `teaching_assignment.view` (read own assignments/offers) |
| DEPARTMENT_STAFF | No automatic additions. Access via DepartmentStaffPermission delegation only. |

## §18 Database Entity Design

### teaching_assignments Updated v2.1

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
    subject_code: Mapped[str | None] = mapped_column(String(50), nullable=True)
    offered_by_user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="RESTRICT"), nullable=False
    )
    status: Mapped[str] = mapped_column(String(30), nullable=False)
    cancelled_reason: Mapped[str | None] = mapped_column(String(500), nullable=True)
    responded_at: Mapped[datetime | None] = mapped_column(DateTime(timezone=True), nullable=True)
    note: Mapped[str | None] = mapped_column(String(500), nullable=True)
    # Explicit replacement chain (NEW v2.1):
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
            "(status = 'CANCELLED' AND cancelled_reason IS NOT NULL)"
            " OR (status != 'CANCELLED')",
            name="ck_ta_cancelled_reason_required",
        ),
        CheckConstraint(
            "char_length(btrim(subject_name)) >= 1",
            name="ck_ta_subject_name_nonempty",
        ),
        # One ACTIVE instructor per slot:
        Index(
            "uq_ta_active_section_term_subject",
            "section_id", "term_id", text("lower(subject_name)"),
            unique=True,
            postgresql_where=text("status = 'ACTIVE'"),
        ),
        # One PENDING_OFFER per slot (FIXED v2.1 — no instructor_id):
        Index(
            "uq_ta_pending_section_term_subject",
            "section_id", "term_id", text("lower(subject_name)"),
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
# Phase 6 additions to existing InstructorDepartment:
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
    ├── models.py          # Notification
    ├── repository.py
    ├── service.py
    ├── router.py          # /notifications endpoints
    └── schemas.py
```

## §19 Constraints and Indexes

### teaching_assignments Constraints Updated v2.1

| Name | Type | Definition |
| --- | --- | --- |
| `ck_ta_status` | CHECK | `status IN ('PENDING_OFFER','ACTIVE','DECLINED','CANCELLED','REPLACED')` |
| `ck_ta_cancelled_reason_required` | CHECK | `(status='CANCELLED' AND cancelled_reason IS NOT NULL) OR status!='CANCELLED'` |
| `ck_ta_subject_name_nonempty` | CHECK | `char_length(btrim(subject_name)) >= 1` |
| `uq_ta_active_section_term_subject` | UNIQUE PARTIAL INDEX | `(section_id, term_id, lower(subject_name)) WHERE status = 'ACTIVE'` |
| `uq_ta_pending_section_term_subject` | UNIQUE PARTIAL INDEX Fixed | `(section_id, term_id, lower(subject_name)) WHERE status = 'PENDING_OFFER'` |

Why instructor_id Was Removed from the Pending Index

The requirement is that only one pending offer may exist per teaching slot at any time, regardless of which instructor is being offered. The HOD must resolve an outstanding offer (wait for decline, or cancel it) before making a new offer to a different instructor. Removing `instructor_id` from the WHERE-false side enforces this cleanly. Terminal states (DECLINED, CANCELLED, REPLACED) are not covered by either partial index — many historical rows may share the same (section, term, subject) values.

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

GET/api/v1/departments/{dept_id}/instructors

List instructors associated with a department. Query: ?is_active=

instructor.view + dept scope

POST/api/v1/departments/{dept_id}/instructors

Add instructor to department. Body: `{"user_id": "uuid"}`

instructor.manage + dept scope

PATCH/api/v1/departments/{dept_id}/instructors/{user_id}

Activate or deactivate instructor in department. Body: `{"is_active": bool}`

instructor.manage + dept scope

### Teaching Assignment Lifecycle

GET/api/v1/teaching/assignments

List assignments. Query: ?status=, ?section_id=, ?term_id=, ?instructor_id=. Scoped by role. Response includes: subject, program, section, semester, department (via JOIN), status, assigned_by, created_at, previous instructor (from replaces_assignment_id chain).

teaching_assignment.view + role scope

GET/api/v1/teaching/assignments/{id}

Single assignment detail. All fields from §09 assignment detail table. Includes replacement chain navigation.

teaching_assignment.view + scope

POST/api/v1/teaching/assignments

Create PENDING_OFFER. Runs V1–V7. Returns 201 with new row. If a slot already has PENDING_OFFER → 409.

course.assign_instructor + dept scope

```
{"instructor_id":"uuid","section_id":"uuid","term_id":"uuid",
 "subject_name":"string","subject_code":"string|null","note":"string|null"}
```

POST/api/v1/teaching/assignments/{id}/accept

Instructor accepts own PENDING_OFFER. Atomic replacement if ACTIVE row exists. Returns updated assignment (ACTIVE). Term must be UPCOMING or ACTIVE at acceptance time.

INSTRUCTOR role; offer.instructor_id == current_user.id

POST/api/v1/teaching/assignments/{id}/decline

Instructor declines own PENDING_OFFER → DECLINED. Optional body: `{"reason":"..."}`

INSTRUCTOR role; offer.instructor_id == current_user.id

POST/api/v1/teaching/assignments/{id}/cancel

Cancel PENDING_OFFER or ACTIVE assignment. `cancelled_reason` required. For ACTIVE: blocked if a PENDING_OFFER exists for same slot.

course.assign_instructor + dept scope

```
{"cancelled_reason":"string (required)"}
```

GET/api/v1/teaching/my-assignments

Instructor's own assignments and pending offers. Query: ?status=, ?term_id=

INSTRUCTOR role (own records only)

### Student Teaching Information New v2.1

GET/api/v1/students/me/section-instructors

Returns the currently ACTIVE instructor(s) for the student's enrolled section(s) in the current/specified term. Returns only ACTIVE assignments — PENDING_OFFER, REPLACED, CANCELLED, and DECLINED are excluded. If the term is ARCHIVED, returns empty (consistent with §13 archival visibility). Scoped entirely to the requesting student's own enrollments — the student cannot query another section.

STUDENT role (own enrollment scope). No assignment management fields exposed.

```
Response per course:
{
  "subject_name": "...",
  "subject_code": "...|null",
  "instructor_name": "First Last",
  "section_name": "...",
  "term_name": "Fall 2026"
}
```

### Bulk Import

POST/api/v1/teaching/bulk/upload

Upload CSV. Creates BulkTeachingSession. Returns session ID + per-row validation results. Multipart/form-data: `file` + `term_id`. No silent skipping — every invalid row has an error code and message.

course.assign_instructor + dept scope

GET/api/v1/teaching/bulk/{session_id}

Get session status and per-row results.

course.assign_instructor + same HOD/staff who uploaded (dept scope)

POST/api/v1/teaching/bulk/{session_id}/confirm

Confirm and trigger M3. Creates PENDING_OFFER rows. Requires session in VALIDATED state and not expired. Must be called by a user with dept scope (same dept as session).

course.assign_instructor + dept scope (not restricted to same uploader)

## §21 Audit Events

| AuditAction Constant | Value | Trigger |
| --- | --- | --- |
| INSTRUCTOR_DEPT_ADDED | "instructor_dept.added" | HOD/admin adds instructor to dept |
| INSTRUCTOR_DEPT_DEACTIVATED | "instructor_dept.deactivated" | Deactivate from dept |
| INSTRUCTOR_DEPT_REACTIVATED | "instructor_dept.reactivated" | Reactivate in dept |
| TEACHING_OFFER_CREATED | "teaching.offer_created" | HOD creates PENDING_OFFER |
| TEACHING_OFFER_ACCEPTED | "teaching.offer_accepted" | Instructor accepts → ACTIVE |
| TEACHING_OFFER_DECLINED | "teaching.offer_declined" | Instructor declines |
| TEACHING_OFFER_CANCELLED | "teaching.offer_cancelled" | HOD cancels PENDING_OFFER |
| TEACHING_ASSIGNMENT_CANCELLED | "teaching.assignment_cancelled" | HOD cancels ACTIVE |
| TEACHING_ASSIGNMENT_REPLACED | "teaching.assignment_replaced" | Old assignment → REPLACED (logged on the old row) |
| TEACHING_BULK_UPLOADED | "teaching.bulk_uploaded" | Bulk session created and validated |
| TEACHING_BULK_CONFIRMED | "teaching.bulk_confirmed" | HOD confirms bulk session |
| TEACHING_BULK_COMPLETED | "teaching.bulk_completed" | M3 processing finished |

Replacement logs two audit rows in the same transaction: one for the old assignment (TEACHING_ASSIGNMENT_REPLACED, entity_id = old_id) and one for the new assignment (TEACHING_OFFER_ACCEPTED, entity_id = new_id). Both carry `changes = {status_before, status_after, instructor_id, section_id, term_id, subject_name}`.

## §22 Transaction and Concurrency Handling Rewritten v2.1

### Locking Convention

The codebase uses a parent-first locking convention. The lock ordering for acceptance is: PENDING_OFFER row first, then the existing ACTIVE row (if any). This consistent ordering prevents deadlocks when multiple transactions operate on the same slot.

### Case A: First Assignment (No Existing ACTIVE)

No ACTIVE row exists for slot X. A PENDING_OFFER exists for slot X. Instructor submits two simultaneous acceptance requests (e.g., network glitch / double-submit).

- Both requests issue `SELECT ... FOR UPDATE` on the PENDING_OFFER row.
- PostgreSQL serializes these: one acquires the row lock; the second waits.
- First transaction: sees status = PENDING_OFFER → updates to ACTIVE → commits. The `uq_ta_active_section_term_subject` partial unique index records one ACTIVE row.
- Second transaction: acquires lock after first commits → sees status = ACTIVE → raises 422 "Cannot accept an offer with status ACTIVE". The DB-level unique index acts as the safety net even if the application check is missed.

Two different instructors cannot race on the same slot because V5 / `uq_ta_pending_section_term_subject` prevents two simultaneous PENDING_OFFERs for the same slot.

### Case B: Replacement (Teacher A ACTIVE, Teacher B PENDING_OFFER)

Teacher A is ACTIVE. HOD creates an offer to Teacher B → one PENDING_OFFER exists for the slot. Teacher B accepts.

1. SELECT FOR UPDATE on Teacher B's PENDING_OFFER row. Confirm status = PENDING_OFFER.
2. SELECT FOR UPDATE on the ACTIVE row for same (section, term, subject). Confirm status = ACTIVE.
3. UPDATE old row: ACTIVE → REPLACED.
4. UPDATE new row: PENDING_OFFER → ACTIVE; set `replaces_assignment_id = old_id`, `responded_at = NOW()`.
5. Write Notification rows (in transaction).
6. COMMIT. `uq_ta_active_section_term_subject` fires if two ACTIVE rows would result — rolls back with IntegrityError → 409.
7. After commit: schedule emails via BackgroundTasks.

Teacher A remains teaching while Teacher B's offer is in PENDING_OFFER state. The transition is atomic — there is no window where the slot has zero ACTIVE instructors.

### Case C: Concurrent Acceptance — Two Requests for Same Offer

The only scenario where two transactions compete on the same PENDING_OFFER row is a duplicate HTTP request from the same instructor. Since V5 enforces only one PENDING_OFFER per slot, two different instructors can never both hold PENDING_OFFERs for the same slot simultaneously.

- Both requests: `SELECT ... FOR UPDATE` on the same PENDING_OFFER row.
- PostgreSQL serializes: first acquires lock, updates to ACTIVE, commits.
- Second: acquires lock → sees ACTIVE → 422 "Cannot accept an offer with status ACTIVE".
- The partial unique index on ACTIVE rows is the final safety net: even if the app-level status check were bypassed, the DB would reject the second INSERT/UPDATE with IntegrityError → 409.

Do Not Rely on Locking Two Different Pending Rows to Serialize

With the corrected V5 constraint, there can only be one PENDING_OFFER per slot at any time. The concurrency concern is therefore about duplicate requests for the same row, not about two different instructors competing. The SELECT FOR UPDATE on the single PENDING_OFFER row plus the ACTIVE partial unique index provides complete serialization for all cases above.

## §23 Error Handling Standardized v2.1

### HTTP Error Code Convention

| Code | When Used |
| --- | --- |
| 400 | Semantic validation failure (V1–V8): missing required field, term is ARCHIVED/COMPLETED, subject_name empty, dept/section mismatch in bulk |
| 403 | Authorization failure: wrong role, wrong department scope, trying to accept another instructor's offer |
| 404 | Assignment/session not found |
| 409 | DB-enforced conflict: slot already has PENDING_OFFER (V5 violation); two ACTIVE rows attempted; IntegrityError from unique indexes |
| 422 | Invalid status transition: accepting a DECLINED/ACTIVE/CANCELLED/REPLACED offer; cancelling an already-terminal assignment |
| 500 | Unexpected IntegrityError not matching a known constraint name; unhandled DB error |

### Specific Error Messages

| Scenario | Code | Message |
| --- | --- | --- |
| V5: slot already has PENDING_OFFER | 409 | "A pending offer already exists for section '\[S\]', subject '\[X\]', term '\[T\]'. Cancel the existing offer before creating a new one." |
| Accepting a non-PENDING_OFFER row | 422 | "Cannot accept an offer with status \[CURRENT_STATUS\]." |
| Term is COMPLETED at accept time | 400 | "Teaching assignment offers cannot be accepted for completed terms." |
| Term is ARCHIVED at create time | 400 | "Teaching assignment offers cannot be created for archived terms." |
| Cancelling ACTIVE with in-flight pending replacement | 409 | "A pending replacement offer exists for this slot. Cancel the replacement offer for \[instructor name\] before cancelling this assignment." |
| Concurrent second accept (race) | 422 | "This offer has already been accepted. Please refresh." |
| IntegrityError: uq_ta_active constraint | 409 | "An active assignment already exists for this section, subject, and term." |

### IntegrityError Handling

All service methods writing to `teaching_assignments` must catch `sqlalchemy.exc.IntegrityError`, inspect `constraint_name`, and return the appropriate 409 response. Unknown IntegrityError constraint names are re-raised as 500.

## §24 Testing Strategy

### Service Layer (Unit Tests)

- V1–V8 validation: positive and negative case per rule.
- State machine: each allowed and disallowed transition.
- Accept — simple (no existing ACTIVE): slot transitions to ACTIVE, replaces_assignment_id = NULL.
- Accept — replacement: old row → REPLACED, new row → ACTIVE, replaces_assignment_id set, Notification for Teacher A created.
- ACTIVE cancel guard: blocked when PENDING_OFFER exists for same slot.
- Content ownership: assert replacement transaction issues no UPDATE on content tables.
- Term status at acceptance: COMPLETED or ARCHIVED term blocks acceptance with 400.
- Instructor deactivation: deactivated instructor cannot accept (V1 fails).

### DB Integration Tests

- `uq_ta_active_section_term_subject`: second ACTIVE row for same slot → IntegrityError.
- `uq_ta_pending_section_term_subject`: second PENDING_OFFER for same slot (any instructor) → IntegrityError.
- Replacement transaction: concurrent duplicate accept requests → first succeeds, second gets 422.
- InstructorDepartment `is_active` filter: deactivated instructor loses department scope access after M1 fix.
- replaces_assignment_id chain: three-link replacement history navigable from C to A.
- V8 dept/section mismatch in bulk: row fails with DEPT_SECTION_MISMATCH, other valid rows succeed.

### Router Tests (HTTP Layer)

- Authorization matrix: each endpoint × each role (401/403 where matrix says NO).
- Accept own offer: instructor A cannot accept instructor B's offer (403).
- MAIN_ADMIN cannot accept on behalf of instructor (403).
- HOD cross-dept: HOD of Dept A cannot cancel assignment in Dept B (403).
- Authorized dept staff: staff with `course.assign_instructor` delegation can create offer; staff without cannot (403).
- Student endpoint: returns only ACTIVE assignments; excluded PENDING_OFFER, REPLACED, CANCELLED, DECLINED; excluded ARCHIVED term assignments.
- Bulk: valid CSV creates correct PENDING_OFFER count; invalid rows produce FAILED row results without blocking valid rows; no silent skipping.

### Notification Tests

- Notification row in transaction: rolls back with transaction rollback.
- Email scheduled after successful commit only.
- Email failure does not cause DB rollback.
- Mark-read: sets `is_read = TRUE`; GET returns both read and unread with `is_read` field.

## §25 Phase 7 Dependencies

- Phase 6 uses `subject_name` free text. Phase 7 adds a formal Course catalog.
- Migration in Phase 7: add nullable `course_id FK→courses.id` on `teaching_assignments`.
- Backfill `course_id` from course catalog by matching subject_name.
- `subject_name` column is kept as a display snapshot even after Phase 7 (for pre-catalog historical rows).
- Phase 7 may tighten the partial unique indexes to use `course_id` instead of `lower(subject_name)`.
- The "Department offering the subject" is currently derived via section→program→department JOIN. Phase 7's course catalog may add a direct course→department FK — this document does not pre-implement that.
- Phases 9/10 must implement `created_by_user_id` FK on content models (assignments, attendance batches, exam templates) per the content ownership invariant established in §11.
- Phases 9/10 must implement the archival visibility filter for operational content per §13.

## §26 Implementation Milestones

M1Dept Management + Notifications Infrastructure\~2 days

- Migration: add `is_active` + `assigned_by_user_id` to `instructor_departments`; add indexes
- **Update DepartmentScopeRepository.user_has_department_permission() — mandatory**
- New permissions: `instructor.view`, `instructor.manage` in PermissionCode + ROLE_PERMISSIONS
- Instructor dept CRUD endpoints (add, deactivate, reactivate, list)
- Migration: create `notifications` table with indexes
- New `notifications/` module (model, repository, service, router)
- Tests: dept CRUD, is_active scope enforcement, notifications CRUD

M2Teaching Assignment Offer/Accept/Decline/Cancel\~3 days

- Migration: create `teaching_assignments` table with all constraints and partial indexes
- New `teaching/` module (model, repository, service, router, schemas)
- New permission: `teaching_assignment.view` in PermissionCode + ROLE_PERMISSIONS
- Offer creation (V1–V7 validation, notifications)
- Simple accept flow (no existing ACTIVE); decline flow; cancel offer; cancel active (guard check)
- Student endpoint: `GET /students/me/section-instructors`
- Tests: state machine, V-rule validation, authorization matrix, student scope

M3Replacement Workflow + History + Admin Endpoints\~2 days

- Atomic replacement transaction with `replaces_assignment_id` chain
- Replacement notifications to Teacher A
- Assignment history endpoints (view REPLACED/CANCELLED chains via replaces_assignment_id)
- Admin-level listing endpoints (MAIN_ADMIN across all departments)
- Authorized dept staff authorization via DepartmentStaffPermission
- Audit event logging for all state transitions
- Tests: atomic replacement, concurrent acceptance race, history chain, dept staff authorization

M4Bulk CSV Import (Creates PENDING_OFFER rows)\~3 days

- Migration: create `bulk_teaching_sessions` + `bulk_teaching_row_results` tables
- Bulk upload: CSV parse with all columns including Department; V1–V8 per row; no silent skipping
- Bulk preview (M2 confirm flow); bulk processing (M3: create PENDING_OFFER per valid row, notifications)
- Bulk session status + per-row results endpoint
- Tests: valid CSV, invalid rows, dept mismatch, partial failure, duplicate slot detection

## §27 Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| DepartmentScopeRepository not updated in M1 → deactivated instructors retain scope | M1 makes the DependencyScope update mandatory, with an integration test verifying it. |
| Race: two concurrent accept requests for same offer | SELECT FOR UPDATE serializes; ACTIVE partial unique index as final safety net → 422/409. |
| Stranded PENDING_OFFER rows when term completes or is archived | Admin API exposes "stranded offers" listing for COMPLETED/ARCHIVED terms. No auto-cancellation. |
| Email delivery failure | In-portal Notification row is durable (DB transaction). Email is best-effort. Failures logged. No data loss. |
| Email at-most-once not sufficient for critical notifications | Future enhancement: Redis-backed RQ/Celery queue. The email.py docstring already documents this upgrade path. Not introduced in Phase 6. |
| Content item gets wrong created_by_user_id if replacement service accidentally touches content tables | Replacement transaction scope is `teaching_assignments` + `notifications` only. Architecture test asserts no other table is modified. Code review checkpoint. |
| Instructor deactivated with open PENDING_OFFERs — HOD unaware | HOD receives notification when instructor is deactivated (if the user deactivation endpoint triggers one). Stranded-offers API lists affected rows. |

## §28 Decisions Log (All Questions Resolved) Closed v2.1

Q1 — DepartmentScopeRepository Update Timing

When to update DepartmentScopeRepository after adding is_active?

**Decision: Mandatory in M1.** Update DepartmentScopeRepository.user_has_department_permission() in M1 atomically with the migration. This is mandatory, not optional. Deferral creates a security gap where deactivated instructors retain dept scope.

Q2 — COMPLETED Term Behavior

Can new assignment offers be created or accepted for COMPLETED terms?

**Decision: COMPLETED = Frozen.** No new offers, no acceptance, no replacement, no cancellation through normal workflow. COMPLETED freezes assignment changes. ARCHIVED additionally triggers §13 operational content visibility rules. Admin-only emergency cancellation of stranded offers is allowed in both COMPLETED and ARCHIVED.

Q3 — Instructor Account Deactivation and Pending Offers

What happens to pending offers when an instructor is deactivated?

**Decision: No auto-cancellation.** PENDING_OFFER rows remain recorded. ACTIVE assignment records remain recorded. The deactivated instructor cannot log in or accept. The department arranges replacement through the normal workflow. Account inactive status is distinct from assignment status — no cascade.

Q4 — Assignment History Access

Who can see REPLACED and DECLINED assignments?

**Decision:** MAIN_ADMIN: global history. HOD: history within authorized dept scope. INSTRUCTOR: own offer and assignment status history (including DECLINED). A replaced instructor does NOT retain teaching-management access or access to replaced teaching resources — only personal assignment-status history (their own rows).

Q5 — Notification Listing Scope

Should GET /notifications return all notifications or only unread?

**Decision: Return recent notifications, read and unread.** Include `is_read` in response. Default: last 50. Query param `?unread_only=true` available.

Q6 — MAIN_ADMIN Accept on Behalf of Instructor

Can MAIN_ADMIN accept or decline an offer on behalf of an instructor?

**Decision: No.** Only the instructor receiving the offer can accept or decline. MAIN_ADMIN retains global oversight and authorized cancellation capabilities only.

---

Phase 6 Technical Design — v2.1 · 2026-11-29 · Design review only. No implementation until approval.