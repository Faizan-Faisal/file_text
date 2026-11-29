Phase 6 Technical Design

Revised — Design Review Only\
2026-11-29 · v2.0

Overview

[§01 Executive Summary](#s01) [§02 Architecture Findings](#s02) [§03 Implementation Findings](#s03) [§04 Scope](#s04) [§05 Out of Scope](#s05)

Instructor Management

[§06 Instructor Management](#s06) [§07 Department Association](#s07) [§08 Cross-Department Workflow](#s08)

Assignment Lifecycle

[§09 Teaching Assignment Lifecycle](#s09) [§10 Replacement Workflow](#s10) [§11 Content Ownership](#s11) [§12 Semester Restrictions](#s12) [§13 Archival Visibility](#s13)

Import & Notifications

[§14 Bulk Import Design](#s14) [§15 Notification Design](#s15)

Authorization & API

[§16 Authorization Matrix](#s16) [§17 Permission Catalogue](#s17) [§18 Database Design](#s18) [§19 Constraints & Indexes](#s19) [§20 API Endpoints](#s20)

Implementation

[§21 Audit Events](#s21) [§22 Concurrency](#s22) [§23 Error Handling](#s23) [§24 Testing Strategy](#s24) [§25 Phase 7 Dependencies](#s25) [§26 Milestones](#s26) [§27 Risks & Mitigations](#s27) [§28 Open Questions](#s28)

Design Review Only · v2.0 Revised

# Phase 6 — Teaching Assignment Management

Technical Design Report · Revised after Codebase Audit

**Project:** NUML University Management System **Phase:** 6 of \~10 **Status:** Awaiting Implementation Approval **Date:** 2026-11-29

Safety Constraints — Absolute

- Do NOT run migrations against the development database (`numl_sums`).
- Do NOT drop, truncate, reset, or delete development database data.
- Do NOT run VALIDATE CONSTRAINT without explicit approval.
- Do NOT commit without explicit user approval.
- Keep `ck_bulk_sessions_terminal_invariant` as NOT VALID.
- Do NOT modify `frontend/package-lock.json`.

## §01 Executive Summary

Phase 6 delivers the teaching assignment management system, covering instructor department membership, offer-based teaching assignment lifecycle, replacement workflows, in-portal and email notifications, and bulk CSV import of assignment offers.

This design supersedes the original Phase 6 report. The key changes driven by requirements review and codebase audit are:

| Original Design | Revised Design | Reason |
| --- | --- | --- |
| HOD directly creates ACTIVE assignments | HOD creates PENDING_OFFER; instructor must accept | Explicit requirement: offer/acceptance lifecycle |
| Instructor must belong to target department (InstructorDepartment row required) | Instructor only needs INSTRUCTOR role; cross-department teaching allowed | Requirements explicitly allow cross-department teaching |
| Simple `is_active` bool on assignment | 5-state status enum: PENDING_OFFER \| ACTIVE \| DECLINED \| CANCELLED \| REPLACED | Lifecycle states require discrete tracking |
| No in-portal notifications | New `notifications` table + `Notification` model | No in-portal infrastructure exists; email alone is insufficient |
| Bulk import creates ACTIVE assignments directly | Bulk import creates PENDING_OFFER rows; instructors still accept normally | Explicit requirement |
| No content ownership rules | `created_by_user_id` on content items (Phases 9/10) must NEVER be updated when instructor is replaced | Attribution preservation requirement |

### New Deliverables

- New module: `backend/app/modules/teaching/` — TeachingAssignment CRUD, offer/accept/decline/cancel/replace
- New module: `backend/app/modules/notifications/` — Notification model, delivery helpers
- Migration: add `is_active` + `assigned_by_user_id` to `instructor_departments`
- Migration: create `teaching_assignments` table with partial unique indexes
- Migration: create `notifications` table
- Migration: create `bulk_teaching_sessions` + `bulk_teaching_row_results` tables (M4)
- New permissions: `instructor.view`, `instructor.manage`, `teaching_assignment.view`

## §02 Existing Architecture Findings

### Framework and DB Layer

- FastAPI modular monolith, SQLAlchemy 2.0 sync, `autoflush=False`, `expire_on_commit=False`
- PostgreSQL READ COMMITTED isolation with parent-first row locking convention across the codebase
- All models use `BaseModel` from `backend/app/core/base.py` (provides `id` UUID, `created_at`, `updated_at`)

### Auth and Permissions

- No `InstructorProfile` table. Instructor identity = `users` row + INSTRUCTOR role in `user_roles`.
- Two-layer authorization: `InstructorDepartment` = administrative scope; `TeachingAssignment` = teaching resource scope (new in Phase 6)
- `DepartmentScopeRepository.user_has_department_permission()` checks InstructorDepartment WITHOUT `is_active` filter — this is a correctness gap Phase 6 must fix when it adds `is_active` to that table
- `COURSE_ASSIGN_INSTRUCTOR` permission already exists and is seeded to HOD role

### Email Infrastructure

- `schedule_email(background_tasks, sender, message)` → at-most-once delivery via FastAPI BackgroundTasks
- No retry, no queue persistence; failures logged without body
- Redis client exists (`redis_client`) but no job workers (no RQ, no Celery)

### Notifications Gap

Gap: No In-Portal Notification Infrastructure

The existing codebase has only email notifications (email-only builders in students/, auth/, staff/ modules). Phase 6 requirements mandate in-portal notifications for assignment offers. A new `Notification` model and table must be added as a Phase 6 deliverable.

### Bulk Import Pattern (Phase 5 Reference)

- Phase 5 M1/M2/M3 pattern: `BulkUploadSession` + `BulkUploadRowResult` in `backend/app/modules/students/bulk_models.py`
- Phase 6 follows the same M1/M2/M3 pattern with separate `bulk_teaching_sessions` + `bulk_teaching_row_results` tables to avoid coupling
- Key difference: Phase 6 bulk import creates PENDING_OFFER rows, not direct ACTIVE assignments

## §03 Current Implementation Findings

### InstructorDepartment Table (Current State)

```
-- Current schema (from academics/models.py audit):
class InstructorDepartment(BaseModel):
    __tablename__ = "instructor_departments"
    user_id:        FK → users.id CASCADE
    department_id:  FK → departments.id RESTRICT
    # UniqueConstraint(user_id, department_id)
    # NO is_active field
    # NO assigned_by_user_id field
```

Phase 6 Addition Required

Must add `is_active: Boolean NOT NULL DEFAULT TRUE` and `assigned_by_user_id: UUID NULLABLE FK→users.id RESTRICT` to the existing table. After adding `is_active`, `DepartmentScopeRepository.user_has_department_permission()` must also be updated to filter `WHERE is_active = TRUE`.

### AcademicTerm Statuses

Four statuses via CHECK constraint: `UPCOMING → ACTIVE → COMPLETED → ARCHIVED`. Phase 6 allows offers only when term status is UPCOMING or ACTIVE. ARCHIVED blocks all new offers. COMPLETED is an open question (see §28-Q2).

### Section Model

Section has NO `term_id` — sections persist across terms. The (section_id, term_id, subject_name) triple on TeachingAssignment identifies the specific teaching context.

### Permission Catalogue (Gaps)

| Permission Code | Exists? | Action |
| --- | --- | --- |
| `course.assign_instructor` | YES — granted to HOD | Reuse for all HOD assignment operations |
| `instructor.view` | NO | Add in Phase 6 |
| `instructor.manage` | NO | Add in Phase 6 |
| `teaching_assignment.view` | NO | Add in Phase 6 |

### Audit Constants (Gaps)

The following must be added to `backend/app/modules/audit/constants.py`:

- AuditAction: `INSTRUCTOR_DEPARTMENT_ADDED`, `INSTRUCTOR_DEPARTMENT_DEACTIVATED`, `INSTRUCTOR_DEPARTMENT_REMOVED`, `TEACHING_ASSIGNMENT_CREATED`, `TEACHING_ASSIGNMENT_UPDATED`, `TEACHING_ASSIGNMENT_DEACTIVATED`, `TEACHING_BULK_UPLOADED`, `TEACHING_BULK_CONFIRMED`, `TEACHING_BULK_COMPLETED`, `TEACHING_BULK_RECONCILED`
- AuditEntityType: `INSTRUCTOR_DEPARTMENT`, `TEACHING_ASSIGNMENT`, `BULK_TEACHING_SESSION`

## §04 Phase 6 Scope

### In Scope

1. **Instructor department membership management** — HOD adds/deactivates instructors in their department; audit trail; `is_active` filter on scope checks
2. **Teaching assignment offer lifecycle** — HOD creates PENDING_OFFER; instructor accepts (→ ACTIVE) or declines (→ DECLINED); HOD can cancel before acceptance (→ CANCELLED)
3. **Replacement workflow** — HOD creates new offer to Teacher B while Teacher A remains ACTIVE; on Teacher B acceptance, atomic REPLACED/ACTIVE swap
4. **In-portal and email notifications** — new Notification model; instructor notified on offer creation and HOD notified on response
5. **Assignment history** — all terminal states (REPLACED, CANCELLED, DECLINED) preserved for audit; never deleted
6. **Bulk CSV import of offers** — M1/M2/M3 pattern; creates PENDING_OFFER rows, not direct ACTIVE
7. **Admin-level endpoints** — MAIN_ADMIN can view/manage all assignments across all departments
8. **Content ownership invariant** — enforcement rule that replacement must never update `created_by_user_id` on content items

### Validation Rules (V-Rules)

| Rule | Check | Enforced At |
| --- | --- | --- |
| V1 | Instructor user exists and `is_active = TRUE` | Service layer |
| V2 | User has INSTRUCTOR system role (cross-department allowed — NO InstructorDepartment check) | Service layer |
| V3 | Section exists and `is_active = TRUE` | Service layer |
| V4 | Term exists and status IN ('UPCOMING', 'ACTIVE') | Service layer (ARCHIVED blocks; COMPLETED = open question §28-Q2) |
| V5 | No duplicate PENDING_OFFER for (instructor_id, section_id, term_id, lower(subject_name)) | Partial unique index (DB) + service pre-check |
| V6 | At acceptance: if existing ACTIVE row for (section_id, term_id, lower(subject_name)) exists → replacement path, not conflict | Service layer, atomic transaction |
| V7 | `btrim(subject_name)` length ≥ 1 | DB CHECK + service layer |

## §05 Explicit Out-of-Scope Items

- **Course catalog / Course model** — subject_name is free text until Phase 7 provides a formal Course entity
- **Student-facing assignment views** — students see course/section info but not raw TeachingAssignment data
- **Instructor self-registration for departments** — only HOD/MAIN_ADMIN can add instructors to departments
- **Assignment editing after ACTIVE** — ACTIVE assignments are immutable; to change subject/section, cancel and create a new offer
- **Content item implementation (grades, attendance, assignments)** — Phases 9/10; Phase 6 only establishes the content ownership invariant as a rule
- **Redis-backed notification queue** — email remains at-most-once BackgroundTasks; Notification rows are written synchronously in the same transaction
- **Frontend implementation** — backend only
- **InstructorProfile extension** — no separate profile table; instructor = users row + INSTRUCTOR role

## §06 Instructor Management Design

Instructor identity in this system is defined by:

1. A `users` row with `is_active = TRUE`
2. A `user_roles` row with `role = 'INSTRUCTOR'`

There is no separate InstructorProfile table. Instructor-specific display data (first_name, last_name, email) comes from the `users` table directly.

### Instructor Activation/Deactivation

Activating or deactivating an instructor means setting `users.is_active`. When deactivated:

- All existing ACTIVE TeachingAssignments remain ACTIVE (they persist as historical record)
- New offers to a deactivated instructor are blocked (V1 validation)
- PENDING_OFFER rows for a deactivated instructor: open question on auto-cancellation (see §28-Q3)

### Instructor Listing for HOD

HOD can search all users with INSTRUCTOR role (global user search). InstructorDepartment membership is NOT required to create an offer — it is administrative tracking only.

### Module Location

Instructor CRUD endpoints live in the existing `backend/app/modules/auth/` module or a new thin `backend/app/modules/instructors/` router that delegates to auth services. Preference: extend `auth` rather than creating a new module, since instructor identity is auth-layer data.

## §07 Department Association Design

### InstructorDepartment Changes (Phase 6 Additions)

```
-- New columns on instructor_departments:
ALTER TABLE instructor_departments
  ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT TRUE,
  ADD COLUMN assigned_by_user_id UUID REFERENCES users(id) ON DELETE RESTRICT;

-- Add index for active membership lookups:
CREATE INDEX ix_instructor_depts_active
  ON instructor_departments(department_id, user_id)
  WHERE is_active = TRUE;
```

### Purpose of is_active

- Soft-deactivation: HOD can remove an instructor from their administrative department scope without deleting the history row
- After adding `is_active`, `DepartmentScopeRepository.user_has_department_permission()` MUST add `InstructorDepartment.is_active == True` to its INSTRUCTOR branch query
- ACTIVE TeachingAssignments are NOT affected by InstructorDepartment deactivation — the two are independent scopes

### Department Association Operations

| Operation | Who | Effect |
| --- | --- | --- |
| Add instructor to department | HOD (own dept), MAIN_ADMIN (any dept) | INSERT InstructorDepartment row with `is_active=TRUE` |
| Deactivate instructor from department | HOD (own dept), MAIN_ADMIN (any dept) | SET `is_active=FALSE` — does NOT cancel TeachingAssignments |
| Reactivate instructor in department | HOD (own dept), MAIN_ADMIN (any dept) | SET `is_active=TRUE` |
| View department instructors | HOD (own dept), MAIN_ADMIN (any), INSTRUCTOR (own) | Read-only list |

## §08 Cross-Department Workflow

Design Decision: Cross-Department Teaching Allowed

An instructor from Department A may be assigned to teach in Department B. The only requirements are that the instructor has the INSTRUCTOR role and is active. InstructorDepartment membership in the target department is NOT required and NOT checked during offer creation or acceptance.

### Two-Layer Authorization Model

| Layer | Table | Purpose | Scope |
| --- | --- | --- | --- |
| Administrative scope | `instructor_departments` | Which departments an instructor "belongs to" administratively | Determines what an instructor can SEE in the portal (their sections, students, grades) |
| Teaching resource scope | `teaching_assignments` | Which sections an instructor is actively teaching | Determines what an instructor can ACT ON (mark attendance, enter grades) |

### Cross-Department Offer Flow

1. HOD of Department B searches all instructors (global user search, filtered by INSTRUCTOR role)
2. HOD selects an instructor from Department A
3. HOD creates offer: `POST /api/v1/teaching/assignments` — creates PENDING_OFFER row
4. Instructor from Dept A receives notification (in-portal + email)
5. Instructor accepts or declines
6. If accepted: ACTIVE row in teaching_assignments grants the instructor visibility into Dept B sections they are teaching

### Visibility After Cross-Department Assignment

When an ACTIVE TeachingAssignment exists, the instructor gains visibility into:

- The specific section they are teaching (attendance, marks entry)
- The specific term's student roster for that section

They do NOT automatically gain full department-level administrative access (that requires InstructorDepartment membership in the target department).

## §09 Teaching Assignment Lifecycle

### Status Enum

| Status | Meaning | Terminal? |
| --- | --- | --- |
| PENDING_OFFER | HOD has created an offer; awaiting instructor response | No |
| ACTIVE | Instructor accepted; currently teaching | No (can transition to REPLACED or CANCELLED) |
| DECLINED | Instructor declined the offer | Yes |
| CANCELLED | HOD cancelled the offer before acceptance, or cancelled ACTIVE assignment with no replacement | Yes |
| REPLACED | ACTIVE assignment superseded by a new instructor accepting an offer | Yes |

### State Machine

HOD creates offer │ ▼ PENDING_OFFER ──────────────────── HOD cancels ──▶ CANCELLED │ (before instructor responds) ┌─────────────┴────────────────┐ │ │ Instructor accepts Instructor declines │ │ ▼ ▼ ACTIVE DECLINED (terminal) │ ┌───────┴───────────┐ │ │ HOD cancels HOD creates new offer to (no replacement) Teacher B (replacement) │ │ ▼ │ CANCELLED Teacher B accepts (terminal) │ ▼ OLD: ACTIVE → REPLACED (terminal) NEW: PENDING_OFFER → ACTIVE

### Allowed Transitions

| From | To | Actor | Condition |
| --- | --- | --- | --- |
| PENDING_OFFER | ACTIVE | Instructor (self) | Term status ∈ {UPCOMING, ACTIVE} |
| PENDING_OFFER | DECLINED | Instructor (self) | Always allowed |
| PENDING_OFFER | CANCELLED | HOD (dept match) or MAIN_ADMIN | `cancelled_reason` required |
| ACTIVE | REPLACED | System only (atomic swap on Teacher B accepting) | Only during replacement acceptance transaction |
| ACTIVE | CANCELLED | HOD (dept match) or MAIN_ADMIN | `cancelled_reason` required; no pending replacement exists |

Transition Guard: ACTIVE → CANCELLED

An ACTIVE assignment that has a PENDING_OFFER replacement in-flight (same section/term/subject to a different instructor) MUST NOT be directly cancelled. The HOD must cancel the pending replacement offer first, then cancel the ACTIVE assignment. This prevents orphaned PENDING_OFFER rows.

### Offer Creation Validation Sequence

1. V1: Instructor user exists and `is_active = TRUE`
2. V2: User has INSTRUCTOR role
3. V3: Section exists and `is_active = TRUE`
4. V4: Term exists and status ∈ {UPCOMING, ACTIVE}
5. V7: subject_name non-empty after btrim
6. V5: No existing PENDING_OFFER for (instructor_id, section_id, term_id, lower(subject_name)) — enforced by partial unique index; service pre-check for user-friendly error
7. Check: If existing ACTIVE row for (section_id, term_id, lower(subject_name)) exists, this is a replacement offer — record the relationship and notify the HOD of the in-progress replacement

## §10 Replacement Workflow

### Overview

Teacher A is ACTIVE for (section S, term T, subject X). HOD decides to replace them with Teacher B. The HOD creates a new offer to Teacher B — Teacher A continues teaching until Teacher B accepts.

### Atomic Replacement Transaction

```
BEGIN;

-- 1. Lock the PENDING_OFFER row being accepted (Teacher B's offer):
SELECT * FROM teaching_assignments
  WHERE id = :offer_id
    AND status = 'PENDING_OFFER'
  FOR UPDATE;

-- 2. Find and lock the existing ACTIVE row for same (section, term, subject):
SELECT * FROM teaching_assignments
  WHERE section_id = :section_id
    AND term_id = :term_id
    AND lower(subject_name) = lower(:subject_name)
    AND status = 'ACTIVE'
  FOR UPDATE;

-- 3. Set old ACTIVE → REPLACED:
UPDATE teaching_assignments
  SET status = 'REPLACED', updated_at = NOW()
  WHERE id = :old_active_id;

-- 4. Set PENDING_OFFER → ACTIVE:
UPDATE teaching_assignments
  SET status = 'ACTIVE',
      responded_at = NOW(),
      updated_at = NOW()
  WHERE id = :offer_id;

-- 5. The partial unique index on (section_id, term_id, lower(subject_name)) WHERE status='ACTIVE'
--    acts as the safety net — this transaction cannot commit if step 4 would create a second ACTIVE row.

COMMIT;
```

Safety Net: Partial Unique Index

The `uq_ta_active_section_term_subject` partial unique index enforces the invariant at the database level. Even if the application logic has a race condition, the DB will reject a second ACTIVE row for the same (section, term, subject). The service should handle this constraint violation and return a 409 Conflict.

### Simple Accept (No Existing ACTIVE)

If no ACTIVE row exists for (section, term, subject) when Teacher B accepts, the transaction is simpler: just set PENDING_OFFER → ACTIVE with `responded_at = NOW()`. No REPLACED transition needed.

### Replacement Notifications

- When Teacher B accepts: Teacher A receives in-portal + email notification: "Your assignment for \[subject\] in \[section\] has been replaced."
- HOD receives in-portal notification: "Teacher B has accepted the assignment for \[subject\] in \[section\]."

### Content Ownership on Replacement

Invariant: Never Update created_by_user_id

When an instructor is replaced, any content items (assignments, exam templates, attendance records) created by Teacher A retain Teacher A's `created_by_user_id` permanently. The replacement service MUST NOT issue any UPDATE on content tables during the replacement transaction. This invariant is enforced architecturally — the replacement transaction only touches `teaching_assignments` rows.

## §11 Content Ownership and Historical Attribution

Content ownership is a forward-looking design constraint for Phases 9 and 10. Phase 6 establishes the rule; Phases 9/10 implement the content models that must follow it.

### Rule

All content items (assignment templates, exam papers, graded submissions, attendance batches) created by an instructor carry a `created_by_user_id` FK to the `users` table. This field:

- Is set once at creation time
- Is NEVER updated when the instructor is replaced
- Is NEVER nulled out when an instructor is deactivated

### Historical Assignment Records

All TeachingAssignment rows in terminal states (REPLACED, CANCELLED, DECLINED) are retained permanently. They are never deleted. Historical records are accessible via admin-only history endpoints.

### Display Rule for Replaced Assignments

When showing content created during a past assignment period, the UI should display the original creator's name even if that instructor is no longer assigned to the section.

## §12 Semester Lifecycle Restrictions

### Term Status Rules for Offer Creation

| Term Status | Create New Offer? | Accept Offer? | Cancel Offer? | Decline Offer? |
| --- | --- | --- | --- | --- |
| UPCOMING | YES | YES | YES | YES |
| ACTIVE | YES | YES | YES | YES |
| COMPLETED | Open (§28-Q2) | Open (§28-Q2) | YES (admin only) | YES |
| ARCHIVED | NO (blocked) | NO (blocked) | YES (admin only) | YES |

ARCHIVED Blocking Rule

Once a term is ARCHIVED, no new teaching assignment offers may be created and no pending offers may be accepted for that term. Any PENDING_OFFER rows for an ARCHIVED term are effectively stranded — they can be cancelled by HOD/admin but cannot be accepted. The service must check term status at offer creation AND at offer acceptance time.

## §13 Archival Visibility Behavior

When a term is ARCHIVED, historical assignment data remains fully visible in read-only mode:

- REPLACED assignments are visible (with their replacement chain)
- ACTIVE assignments at the time of archiving remain visible (read-only)
- Content created by instructors during the term remains attributed to the original creator

### PENDING_OFFER Rows at Archive Time

If a term transitions to ARCHIVED while PENDING_OFFER rows exist, those rows are blocked from acceptance. The system does NOT auto-cancel them on archive. The HOD/admin must explicitly cancel them. The API should expose a list of "stranded offers" for archived terms to assist with cleanup.

## §14 Bulk Import Design

### Overview

Bulk CSV import follows the Phase 5 M1/M2/M3 pattern. It creates PENDING_OFFER rows — not direct ACTIVE assignments. After bulk import, each instructor still receives a notification and must accept or decline their offer individually.

### Separate Tables (not shared with student bulk import)

```
-- bulk_teaching_sessions (mirrors bulk_upload_sessions structure)
CREATE TABLE bulk_teaching_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    uploaded_by_user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    department_id UUID NOT NULL REFERENCES departments(id) ON DELETE RESTRICT,
    term_id UUID NOT NULL REFERENCES academic_terms(id) ON DELETE RESTRICT,
    status VARCHAR(30) NOT NULL,  -- PENDING | VALIDATED | CONFIRMING | COMPLETED | FAILED | EXPIRED
    file_name VARCHAR(500),
    file_size_bytes BIGINT,
    file_sha256 CHAR(64),
    total_rows INTEGER,
    valid_count INTEGER,
    invalid_count INTEGER,
    confirmed_rows JSONB,          -- validated row snapshots for confirmation
    imported_count INTEGER,
    failed_count INTEGER,
    expires_at TIMESTAMPTZ,
    confirmed_by_user_id UUID REFERENCES users(id) ON DELETE RESTRICT,
    confirmed_at TIMESTAMPTZ,
    processing_started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT ck_bts_status CHECK (
        status IN ('PENDING','VALIDATED','CONFIRMING','COMPLETED','FAILED','EXPIRED')
    )
);

-- bulk_teaching_row_results
CREATE TABLE bulk_teaching_row_results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    upload_session_id UUID NOT NULL REFERENCES bulk_teaching_sessions(id) ON DELETE CASCADE,
    csv_record_number INTEGER NOT NULL,
    status VARCHAR(30) NOT NULL,  -- PENDING | CREATED_OFFER | SKIPPED | FAILED
    teaching_assignment_id UUID REFERENCES teaching_assignments(id),
    was_attempted BOOLEAN NOT NULL DEFAULT FALSE,
    error_code VARCHAR(100),
    error_message TEXT,
    is_retryable BOOLEAN NOT NULL DEFAULT FALSE,
    -- display snapshots for UI:
    instructor_email VARCHAR(320),
    instructor_name VARCHAR(300),
    section_name VARCHAR(200),
    subject_name VARCHAR(200),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### CSV Format

| Column | Required | Description |
| --- | --- | --- |
| `instructor_email` | Yes | Must match an active user with INSTRUCTOR role |
| `section_name` | Yes | Section name within the specified program+semester |
| `subject_name` | Yes | Free text subject (until Phase 7 course catalog) |
| `subject_code` | No | Optional short code |
| `note` | No | Optional note for the offer |

### M1: Upload and Validate

- Parse CSV, validate each row against V1–V7 rules
- Store validation results in `confirmed_rows` JSONB
- Return summary: valid_count, invalid_count, per-row errors

### M2: Preview and Confirm

- HOD reviews the validated preview
- HOD confirms — triggers M3 processing
- Expired sessions (expires_at exceeded) cannot be confirmed

### M3: Create Offers

- For each valid row: INSERT into `teaching_assignments` with `status = 'PENDING_OFFER'`
- For each created offer: create a Notification row for the instructor
- Schedule email via `schedule_email()`
- Record result in `bulk_teaching_row_results`

## §15 Notification Design

### New Notification Model

```
class Notification(BaseModel):
    __tablename__ = "notifications"

    user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("users.id", ondelete="CASCADE"),
        nullable=False,
    )
    type: Mapped[str] = mapped_column(String(60), nullable=False)
    is_read: Mapped[bool] = mapped_column(
        Boolean, nullable=False, server_default=text("false")
    )
    payload: Mapped[dict] = mapped_column(JSONB, nullable=False)
    # payload schema: {title, message, entity_type, entity_id}

    __table_args__ = (
        Index("ix_notifications_user_id_is_read", "user_id", "is_read"),
        CheckConstraint(
            "type IN ('TEACHING_OFFER_RECEIVED','TEACHING_OFFER_CANCELLED',"
            "'TEACHING_OFFER_ACCEPTED','TEACHING_OFFER_DECLINED',"
            "'TEACHING_ASSIGNMENT_REPLACED','TEACHING_ASSIGNMENT_CANCELLED')",
            name="ck_notification_type",
        ),
    )
```

### Module: notifications/

```
backend/app/modules/notifications/
    __init__.py
    models.py          ← Notification model
    repository.py      ← NotificationRepository
    service.py         ← NotificationService (create, mark_read, list)
    router.py          ← GET /notifications, PATCH /notifications/{id}/read
    schemas.py
```

### Notification Types and Triggers

| Type | Trigger | Recipient | Also Email? |
| --- | --- | --- | --- |
| TEACHING_OFFER_RECEIVED | HOD creates PENDING_OFFER | Instructor | Yes |
| TEACHING_OFFER_CANCELLED | HOD cancels PENDING_OFFER | Instructor | Yes |
| TEACHING_OFFER_ACCEPTED | Instructor accepts offer | HOD + MAIN_ADMIN | Yes (to HOD) |
| TEACHING_OFFER_DECLINED | Instructor declines offer | HOD + MAIN_ADMIN | Yes (to HOD) |
| TEACHING_ASSIGNMENT_REPLACED | Atomic replacement completes | Old instructor (Teacher A) | Yes |
| TEACHING_ASSIGNMENT_CANCELLED | HOD cancels ACTIVE assignment | Instructor | Yes |

### Delivery Architecture

- Notification row is written synchronously in the same DB transaction as the state change
- Email is scheduled via `schedule_email(background_tasks, sender, message)` after the transaction commits (at-most-once)
- If the transaction rolls back, no email is sent (the BackgroundTask has not been registered yet)
- Email failures are logged; the in-portal Notification row is durable

### Notification API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | /api/v1/notifications | Current user's unread + recent notifications |
| PATCH | /api/v1/notifications/{id}/read | Mark a notification as read |
| POST | /api/v1/notifications/mark-all-read | Mark all as read for current user |

## §16 Authorization Matrix

| Operation | MAIN_ADMIN | HOD | INSTRUCTOR | DEPT_STAFF | STUDENT |
| --- | --- | --- | --- | --- | --- |
| List instructors (global) | YES | YES | NO | NO | NO |
| View instructor details | YES | YES (own dept) | YES (self only) | NO | NO |
| Add instructor to department | YES (any dept) | YES (own dept) | NO | NO | NO |
| Deactivate instructor from department | YES | YES (own dept) | NO | NO | NO |
| Create PENDING_OFFER | YES | YES (own dept sections) | NO | NO | NO |
| Cancel PENDING_OFFER | YES | YES (created the offer) | NO | NO | NO |
| Accept PENDING_OFFER | NO | NO | YES (own offer only) | NO | NO |
| Decline PENDING_OFFER | NO | NO | YES (own offer only) | NO | NO |
| Cancel ACTIVE assignment | YES | YES (own dept) | NO | NO | NO |
| View assignment history | YES | YES (own dept) | YES (own) | NO | NO |
| Bulk import offers | YES | YES (own dept) | NO | NO | NO |
| View notifications | YES | YES | YES | YES | YES |

### Department Scope Enforcement

HOD operations are scoped to sections that belong to programs in their department. The check is: HOD has an active HODAssignment for the department that owns the program that owns the section. This check must happen at the service layer using existing `DepartmentScopeRepository` patterns.

### Instructor Self-Scope

When an INSTRUCTOR accesses their own offers or assignments, the check is: `teaching_assignment.instructor_id == current_user.id`. No department scope check required for self-access.

## §17 Permission Catalogue Changes

### New Permissions to Add

```
# In backend/app/core/permissions.py:

class PermissionCode(str, Enum):
    # ... existing permissions ...

    # Phase 6 additions:
    INSTRUCTOR_VIEW   = "instructor.view"
    INSTRUCTOR_MANAGE = "instructor.manage"
    TEACHING_ASSIGNMENT_VIEW = "teaching_assignment.view"
```

### Role → Permission Grants (backend/app/modules/auth/constants.py)

| Role | New Permissions Added |
| --- | --- |
| MAIN_ADMIN | `instructor.view`, `instructor.manage`, `teaching_assignment.view` (all permissions, no change needed — MAIN_ADMIN gets all) |
| HOD | `instructor.view`, `instructor.manage`, `teaching_assignment.view` (in addition to existing `course.assign_instructor`) |
| INSTRUCTOR | `teaching_assignment.view` (read own assignments/offers) |
| DEPARTMENT_STAFF | None (empty set, same as before) |

Reuse course.assign_instructor

The existing `COURSE_ASSIGN_INSTRUCTOR = "course.assign_instructor"` permission is reused as the guard for all HOD-level write operations on teaching assignments (create offer, cancel offer, cancel active). No new permission is needed for the write path — only view/manage instructor profile operations need new permissions.

## §18 Database Entity Design

### teaching_assignments Table

```
class TeachingAssignment(BaseModel):
    __tablename__ = "teaching_assignments"

    instructor_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("users.id", ondelete="RESTRICT"),
        nullable=False,
    )
    section_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("sections.id", ondelete="RESTRICT"),
        nullable=False,
    )
    term_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("academic_terms.id", ondelete="RESTRICT"),
        nullable=False,
    )
    subject_name: Mapped[str] = mapped_column(String(200), nullable=False)
    subject_code: Mapped[str | None] = mapped_column(String(50), nullable=True)
    offered_by_user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("users.id", ondelete="RESTRICT"),
        nullable=False,
    )
    status: Mapped[str] = mapped_column(String(30), nullable=False)
    cancelled_reason: Mapped[str | None] = mapped_column(String(500), nullable=True)
    responded_at: Mapped[datetime | None] = mapped_column(
        DateTime(timezone=True), nullable=True
    )
    note: Mapped[str | None] = mapped_column(String(500), nullable=True)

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
        # Partial unique: one ACTIVE assignment per (section, term, subject):
        Index(
            "uq_ta_active_section_term_subject",
            "section_id", "term_id",
            text("lower(subject_name)"),
            unique=True,
            postgresql_where=text("status = 'ACTIVE'"),
        ),
        # Partial unique: no duplicate pending offers for same instructor+course:
        Index(
            "uq_ta_pending_instructor_section_term_subject",
            "instructor_id", "section_id", "term_id",
            text("lower(subject_name)"),
            unique=True,
            postgresql_where=text("status = 'PENDING_OFFER'"),
        ),
        Index("ix_ta_instructor_id", "instructor_id"),
        Index("ix_ta_section_term", "section_id", "term_id"),
        Index("ix_ta_status", "status"),
    )
```

### notifications Table

```
class Notification(BaseModel):
    __tablename__ = "notifications"

    user_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("users.id", ondelete="CASCADE"),
        nullable=False,
    )
    type: Mapped[str] = mapped_column(String(60), nullable=False)
    is_read: Mapped[bool] = mapped_column(
        Boolean, nullable=False, server_default=text("false")
    )
    payload: Mapped[dict] = mapped_column(JSONB, nullable=False)

    __table_args__ = (
        Index("ix_notifications_user_id_is_read", "user_id", "is_read"),
        CheckConstraint(
            "type IN ("
            "'TEACHING_OFFER_RECEIVED','TEACHING_OFFER_CANCELLED',"
            "'TEACHING_OFFER_ACCEPTED','TEACHING_OFFER_DECLINED',"
            "'TEACHING_ASSIGNMENT_REPLACED','TEACHING_ASSIGNMENT_CANCELLED')",
            name="ck_notification_type",
        ),
    )
```

### instructor_departments Additions

```
# Phase 6 additions to existing InstructorDepartment model:
is_active: Mapped[bool] = mapped_column(
    Boolean, nullable=False, server_default=text("true")
)
assigned_by_user_id: Mapped[uuid.UUID | None] = mapped_column(
    UUID(as_uuid=True),
    ForeignKey("users.id", ondelete="RESTRICT"),
    nullable=True,
)
```

### Module File Structure

```
backend/app/modules/
├── teaching/
│   ├── __init__.py
│   ├── models.py          ← TeachingAssignment
│   ├── repository.py      ← TeachingAssignmentRepository
│   ├── service.py         ← offer/accept/decline/cancel/replace logic
│   ├── router.py          ← HTTP endpoints
│   ├── schemas.py         ← Pydantic request/response models
│   ├── notifications.py   ← email message builders (teaching-specific)
│   ├── bulk_models.py     ← BulkTeachingSession, BulkTeachingRowResult
│   ├── bulk_service.py    ← M1/M2/M3 processing
│   └── bulk_router.py     ← /teaching/bulk/* endpoints
└── notifications/
    ├── __init__.py
    ├── models.py          ← Notification
    ├── repository.py
    ├── service.py
    ├── router.py          ← /notifications endpoints
    └── schemas.py
```

## §19 Constraints and Indexes

### teaching_assignments Constraints Summary

| Name | Type | Definition |
| --- | --- | --- |
| `ck_ta_status` | CHECK | `status IN ('PENDING_OFFER','ACTIVE','DECLINED','CANCELLED','REPLACED')` |
| `ck_ta_cancelled_reason_required` | CHECK | `(status = 'CANCELLED' AND cancelled_reason IS NOT NULL) OR (status != 'CANCELLED')` |
| `ck_ta_subject_name_nonempty` | CHECK | `char_length(btrim(subject_name)) >= 1` |
| `uq_ta_active_section_term_subject` | UNIQUE PARTIAL INDEX | `(section_id, term_id, lower(subject_name)) WHERE status = 'ACTIVE'` |
| `uq_ta_pending_instructor_section_term_subject` | UNIQUE PARTIAL INDEX | `(instructor_id, section_id, term_id, lower(subject_name)) WHERE status = 'PENDING_OFFER'` |

Partial Index Semantics

The two partial unique indexes enforce their constraints only on rows matching the WHERE predicate. Terminal states (DECLINED, CANCELLED, REPLACED) are not covered by either index — there can be many DECLINED or REPLACED rows for the same (instructor, section, term, subject). This is intentional: history rows are never cleaned up.

### instructor_departments New Indexes

```
-- Active membership lookups:
CREATE INDEX ix_instructor_depts_active
  ON instructor_departments(department_id, user_id)
  WHERE is_active = TRUE;

-- Dept scope query support:
CREATE INDEX ix_instructor_depts_user_active
  ON instructor_departments(user_id)
  WHERE is_active = TRUE;
```

### notifications Indexes

```
-- Primary read pattern: unread notifications for user:
CREATE INDEX ix_notifications_user_id_is_read
  ON notifications(user_id, is_read);

-- Ordered listing:
CREATE INDEX ix_notifications_user_created
  ON notifications(user_id, created_at DESC);
```

### bulk_teaching_sessions Indexes

```
CREATE INDEX ix_bts_uploaded_by ON bulk_teaching_sessions(uploaded_by_user_id);
CREATE INDEX ix_bts_term_dept ON bulk_teaching_sessions(term_id, department_id);
CREATE INDEX ix_bts_status ON bulk_teaching_sessions(status)
  WHERE status NOT IN ('COMPLETED', 'FAILED', 'EXPIRED');
```

## §20 API Endpoint Specifications

### Instructor Department Management

GET /api/v1/departments/{dept_id}/instructors

List instructors associated with a department. Supports ?is_active=true/false filter.

Requires: instructor.view + department scope (HOD/MAIN_ADMIN)

POST /api/v1/departments/{dept_id}/instructors

Add an instructor to a department. Body: `{"user_id": "uuid"}`

Requires: instructor.manage + department scope (HOD/MAIN_ADMIN)

PATCH /api/v1/departments/{dept_id}/instructors/{user_id}

Activate or deactivate an instructor in a department. Body: `{"is_active": bool}`

Requires: instructor.manage + department scope

### Teaching Assignment Lifecycle

GET /api/v1/teaching/assignments

List teaching assignments. Query params: ?status=, ?section_id=, ?term_id=, ?instructor_id=. For HOD: scoped to own department. For INSTRUCTOR: own assignments only. For MAIN_ADMIN: all.

Requires: teaching_assignment.view

GET /api/v1/teaching/assignments/{id}

Get a single teaching assignment by ID. Includes full history if replaced.

Requires: teaching_assignment.view + scope check

POST /api/v1/teaching/assignments

Create a new PENDING_OFFER. Runs V1–V7 validation. If existing ACTIVE row for (section, term, subject), this becomes a replacement offer. Returns 201 with the new assignment row.

Requires: course.assign_instructor + department scope (HOD/MAIN_ADMIN)

```
Body: {
  "instructor_id": "uuid",
  "section_id": "uuid",
  "term_id": "uuid",
  "subject_name": "string",
  "subject_code": "string | null",
  "note": "string | null"
}
```

POST /api/v1/teaching/assignments/{id}/accept

Instructor accepts their PENDING_OFFER. Runs atomic replacement if needed. Returns the updated assignment (now ACTIVE).

Requires: INSTRUCTOR role + offer.instructor_id == current_user.id. Term must be UPCOMING or ACTIVE.

POST /api/v1/teaching/assignments/{id}/decline

Instructor declines their PENDING_OFFER. Transitions to DECLINED. Optional body: `{"reason": "..."}`

Requires: INSTRUCTOR role + offer.instructor_id == current_user.id

POST /api/v1/teaching/assignments/{id}/cancel

HOD cancels a PENDING_OFFER or ACTIVE assignment. `cancelled_reason` required. For ACTIVE: blocked if a replacement PENDING_OFFER exists for same section/term/subject.

Requires: course.assign_instructor + department scope

```
Body: { "cancelled_reason": "string (required)" }
```

### Bulk Import

POST /api/v1/teaching/bulk/upload

Upload CSV. Creates BulkTeachingSession. Returns session ID + validation results.

Requires: course.assign_instructor + department scope. Multipart/form-data: file + term_id.

POST /api/v1/teaching/bulk/{session_id}/confirm

Confirm and trigger M3 processing. Creates PENDING_OFFER rows for all valid rows.

Requires: course.assign_instructor + same HOD who uploaded

GET /api/v1/teaching/bulk/{session_id}

Get session status and per-row results.

Requires: course.assign_instructor + scope

### Instructor Self-View

GET /api/v1/teaching/my-assignments

Instructor's own teaching assignments and pending offers. Query params: ?status=, ?term_id=

Requires: INSTRUCTOR role (own records only)

## §21 Audit Events

### New AuditAction Values

| Constant | Value | Trigger |
| --- | --- | --- |
| INSTRUCTOR_DEPARTMENT_ADDED | "instructor_department.added" | HOD/admin adds instructor to department |
| INSTRUCTOR_DEPARTMENT_DEACTIVATED | "instructor_department.deactivated" | HOD/admin deactivates from department |
| INSTRUCTOR_DEPARTMENT_REACTIVATED | "instructor_department.reactivated" | HOD/admin reactivates in department |
| TEACHING_ASSIGNMENT_OFFER_CREATED | "teaching_assignment.offer_created" | HOD creates PENDING_OFFER |
| TEACHING_ASSIGNMENT_OFFER_ACCEPTED | "teaching_assignment.offer_accepted" | Instructor accepts offer → ACTIVE |
| TEACHING_ASSIGNMENT_OFFER_DECLINED | "teaching_assignment.offer_declined" | Instructor declines offer → DECLINED |
| TEACHING_ASSIGNMENT_OFFER_CANCELLED | "teaching_assignment.offer_cancelled" | HOD cancels PENDING_OFFER → CANCELLED |
| TEACHING_ASSIGNMENT_CANCELLED | "teaching_assignment.cancelled" | HOD cancels ACTIVE assignment → CANCELLED |
| TEACHING_ASSIGNMENT_REPLACED | "teaching_assignment.replaced" | Atomic replacement completes; logged for OLD assignment |
| TEACHING_BULK_UPLOADED | "teaching_bulk.uploaded" | Bulk session created and validated |
| TEACHING_BULK_CONFIRMED | "teaching_bulk.confirmed" | HOD confirms bulk session |
| TEACHING_BULK_COMPLETED | "teaching_bulk.completed" | M3 processing finished |

### New AuditEntityType Values

```
INSTRUCTOR_DEPARTMENT = "instructor_department"
TEACHING_ASSIGNMENT = "teaching_assignment"
BULK_TEACHING_SESSION = "bulk_teaching_session"
```

### Audit Payload Guidance

- TEACHING_ASSIGNMENT audit rows: include `instructor_id`, `section_id`, `term_id`, `subject_name`, `status_before`, `status_after` in the `changes` JSONB
- Replacement audit: log two rows — one for the old assignment (ACTIVE → REPLACED) and one for the new assignment (PENDING_OFFER → ACTIVE) — in the same transaction

## §22 Transaction and Concurrency Handling

### Locking Convention

The codebase uses a parent-first locking convention. For the replacement transaction:

1. Lock the PENDING_OFFER row first (this is the "initiator" of the state change)
2. Lock the existing ACTIVE row second (the "target" of the REPLACED transition)

This ordering prevents deadlocks when two concurrent acceptance attempts operate on overlapping rows.

### Race Condition: Two Concurrent Acceptances

If two instructors both have PENDING_OFFER for the same (section, term, subject) — which should not happen due to V5, but could exist via a bug — and both try to accept simultaneously:

- Both transactions acquire SELECT FOR UPDATE on their own PENDING_OFFER row
- Both attempt SELECT FOR UPDATE on the existing ACTIVE row (or both attempt INSERT as ACTIVE)
- One succeeds and commits; the other gets a serialization failure or the partial unique index violation
- The second transaction is rolled back; the service returns 409 Conflict

### Notification Writes in Transaction

Notification rows are written inside the same transaction as the state change. If the transaction rolls back, the notification is not persisted. Email is scheduled via BackgroundTasks after the transaction commits — therefore email is only scheduled on successful commit.

### Bulk Import and Partial Failure

During M3 processing, each row is inserted in its own sub-transaction. A failure on row N does not roll back successfully created offers for rows 1..N-1. The row result status captures FAILED rows; the session's `failed_count` is updated accordingly.

## §23 Error Handling

### HTTP Error Codes

| HTTP | Scenario | Detail |
| --- | --- | --- |
| 400 | Validation failure (V1–V7) | Human-readable message per rule |
| 404 | Assignment/session not found | Standard not found |
| 409 | Duplicate PENDING_OFFER (V5) | "A pending offer already exists for this instructor for this course in this section and term" |
| 409 | Partial unique index violation at DB level | Catch IntegrityError, return 409 with meaningful message |
| 409 | Concurrent replacement race (second accept loses) | "This assignment has already been filled. Please refresh." |
| 422 | Invalid status transition (e.g., accepting a DECLINED offer) | "Cannot accept an offer with status DECLINED" |
| 403 | Scope violation (HOD attempting action outside their dept) | Standard 403 Forbidden |
| 400 | Cancelling ACTIVE with in-flight replacement | "Cancel the pending replacement offer for \[instructor\] before cancelling this assignment" |

### IntegrityError Handling

All service methods that write to `teaching_assignments` must catch `sqlalchemy.exc.IntegrityError` and inspect the constraint name to return the appropriate 409 response. Generic IntegrityError should be re-raised as 500.

### Term Status Errors

When offer creation is blocked by ARCHIVED term status, return 400 with message: "Teaching assignment offers cannot be created for archived terms."

## §24 Testing Strategy

### Unit Tests (Service Layer)

- V1–V7 validation: each rule tested with positive and negative cases
- State machine transitions: each allowed and disallowed transition tested
- Replacement logic: simple accept (no existing ACTIVE), replacement accept (existing ACTIVE → REPLACED)
- ACTIVE → CANCELLED guard: blocked when in-flight replacement exists
- Content ownership invariant: assert no UPDATE on content tables during replacement

### Integration Tests (DB Layer)

- Partial unique index enforcement: attempt to create second ACTIVE row for same (section, term, subject) — expect IntegrityError
- Partial unique index enforcement: attempt to create duplicate PENDING_OFFER — expect IntegrityError
- Atomic replacement transaction: concurrent test with two threads accepting competing offers
- InstructorDepartment `is_active` filter: deactivated instructor cannot see department scope
- ARCHIVED term blocks: offer creation on ARCHIVED term returns 400

### Router Tests (HTTP Layer)

- Authorization matrix: each endpoint tested with each role (expect 403 where matrix says NO)
- Accept own offer: instructor A cannot accept instructor B's offer (403)
- HOD cross-dept: HOD of dept A cannot cancel assignment in dept B (403)
- Bulk upload: valid CSV creates correct number of PENDING_OFFER rows
- Bulk upload: invalid rows produce FAILED row results without blocking valid rows

### Notification Tests

- Notification row created in same transaction as state change
- Notification row NOT created if transaction rolls back
- Email scheduled after successful commit (verify BackgroundTasks.add_task called)
- Mark-read endpoint sets is_read = True

### Target Coverage

Service and repository layers: ≥90% line coverage. Router layer: ≥85% line coverage. All critical paths (replacement, concurrent acceptance, ARCHIVED term block) have dedicated test cases.

## §25 Phase 7 Dependencies

Phase 6 uses `subject_name` as free text. Phase 7 is expected to introduce a formal Course catalog. When Phase 7 is implemented:

- Add nullable `course_id` FK on `teaching_assignments` (Phase 7 migration)
- Backfill `course_id` from course catalog by matching `subject_name` patterns
- The `subject_name` column is kept as a display snapshot even after Phase 7 (for historical rows pre-catalog)
- Partial unique index can be tightened to use `course_id` instead of `lower(subject_name)` in Phase 7

Phase 6 also establishes the content ownership invariant as an architectural rule. Phases 9 and 10 must implement the `created_by_user_id` FK on content models (assignments, exam templates, attendance batches) in accordance with this rule.

## §26 Implementation Milestones

M1 Instructor Department Management + Notifications Infrastructure \~2 days

- Migration: add `is_active` + `assigned_by_user_id` to `instructor_departments`
- Update `DepartmentScopeRepository.user_has_department_permission()` to filter `is_active = TRUE`
- New permissions: `instructor.view`, `instructor.manage` in PermissionCode enum + ROLE_PERMISSIONS
- Instructor department CRUD endpoints (add, deactivate, reactivate, list)
- Migration: create `notifications` table
- New `notifications/` module with model, repository, service, router
- Tests: department association CRUD + scope enforcement + notifications CRUD

M2 Teaching Assignment Offer/Accept/Decline/Cancel \~3 days

- Migration: create `teaching_assignments` table with all constraints and indexes
- New `teaching/` module: TeachingAssignment model, repository, service, router, schemas
- New permission: `teaching_assignment.view` in PermissionCode + ROLE_PERMISSIONS
- Offer creation (V1–V7 validation, notifications)
- Simple accept flow (no existing ACTIVE)
- Decline flow
- Cancel offer (PENDING_OFFER → CANCELLED)
- Cancel active assignment (ACTIVE → CANCELLED, with in-flight replacement guard)
- Tests: state machine, V-rule validation, authorization matrix, notification delivery

M3 Replacement Workflow + History + Admin Endpoints \~2 days

- Atomic replacement transaction (ACTIVE → REPLACED, PENDING_OFFER → ACTIVE)
- Replacement notifications to old instructor
- Assignment history endpoints (view REPLACED/CANCELLED chains)
- Admin-level listing endpoints (MAIN_ADMIN across all departments)
- Instructor self-view endpoint (`GET /teaching/my-assignments`)
- Audit event logging for all state transitions
- Tests: atomic replacement, concurrent acceptance race, history retrieval

M4 Bulk CSV Import (Creates PENDING_OFFER rows) \~3 days

- Migration: create `bulk_teaching_sessions` + `bulk_teaching_row_results` tables
- Bulk upload endpoint (CSV parse, M1 validation)
- Bulk preview endpoint (M2 confirmation flow)
- Bulk processing (M3: create PENDING_OFFER per valid row, notifications per row)
- Bulk session status + per-row results endpoint
- Tests: valid CSV, invalid rows, partial failure, duplicate detection, notification count

## §27 Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Race condition: two instructors accept offers for the same (section, term, subject) simultaneously | Low | High (data corruption) | Partial unique index + SELECT FOR UPDATE in replacement transaction; second transaction gets IntegrityError → 409 response |
| DepartmentScopeRepository not updated after adding is_active → stale INSTRUCTOR scope access | High (easy to miss) | Medium (security: deactivated instructors retain dept scope) | M1 must include the DepartmentScopeRepository fix as a mandatory step, not optional. Add integration test that verifies deactivated instructor loses scope. |
| Stranded PENDING_OFFER rows when term is ARCHIVED | Medium | Low (data quality, not corruption) | Admin API exposes "stranded offers" listing; HOD/admin must manually cancel them. No auto-cancellation to avoid unexpected side effects. |
| Email delivery failure for offer notifications | Medium | Low (instructor misses email but has in-portal notification) | In-portal Notification row is durable (written in DB transaction). Email is best-effort. Failures logged. |
| Bulk import creates offers without informing all instructors | Low | Medium | M3 creates one Notification row per offer created. Email scheduled per offer. Session result tracks delivery status. |
| Content items get wrong created_by_user_id if replacement service accidentally touches content tables | Low | High (data integrity) | Replacement transaction only touches teaching_assignments rows. Architecture test asserts no other table is modified. Code review checkpoint. |

## §28 Open Questions

§28-Q1

Should DepartmentScopeRepository be updated in M1 (as part of the is_active addition) or deferred to later?

- **Option A (Recommended):** Update in M1 atomically with the migration. If the column is added but the query not updated, deactivated instructors continue to have scope access — a security gap.
- **Option B:** Add the column but do NOT add the filter yet (keep existing behavior). Update the filter in a follow-up. Acceptable only if no deactivation operations will occur before the follow-up.

§28-Q2

What is the behavior for COMPLETED term status? Should new offers be allowed for COMPLETED terms?

- **Option A:** Block new offers (same as ARCHIVED). Rationale: COMPLETED means the academic term has ended; teaching assignments are finalized.
- **Option B (Recommended):** Allow new offers for COMPLETED terms (same as UPCOMING/ACTIVE). Rationale: administrative corrections may be needed after term completion but before archiving.
- **Option C:** Allow new offers for COMPLETED terms but block acceptance. Rationale: offers can be prepared for the next cycle but not activated retroactively.

§28-Q3

When an instructor is deactivated (users.is_active = FALSE), what happens to their PENDING_OFFER rows?

- **Option A (Recommended):** PENDING_OFFER rows remain as-is. The deactivated instructor simply cannot log in to accept them. HOD/admin must manually cancel. No auto-cancellation.
- **Option B:** Auto-cancel all PENDING_OFFER rows when instructor is deactivated. Sends notification. Simpler for HODs but may have unexpected side effects.

§28-Q4

Who can see REPLACED and DECLINED assignments in the assignment history?

- **Option A (Recommended):** MAIN_ADMIN sees all; HOD sees history for their department; INSTRUCTOR sees their own history (including DECLINED).
- **Option B:** MAIN_ADMIN and HOD only; instructors do not see declined or replaced history.

§28-Q5

Should the notification GET endpoint return ALL notifications (read + unread) or only unread?

- **Option A (Recommended):** Return last N notifications (default: unread + recent read, e.g., last 50). Include `is_read` in the response so the UI can distinguish.
- **Option B:** Return only unread. Simpler but loses history.

§28-Q6

Should MAIN_ADMIN be able to accept or decline an offer on behalf of an instructor?

- **Option A (Recommended):** No. Accept/decline is strictly an instructor self-action. MAIN_ADMIN can cancel offers but not accept them on behalf of instructors.
- **Option B:** Yes, with an audit note. Useful if instructor is unavailable for critical assignments.

---

Phase 6 Technical Design — Revised v2.0 · 2026-11-29 · Design review only. No implementation until approval.