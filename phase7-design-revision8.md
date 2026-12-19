# Phase 7 Technical Design — Course Management and Prerequisites
## Revision 8

**Status**: Pending approval before implementation
**Date**: 2026-12-19
**Migration chain head**: `d3e4f5a6b7c8` (Phase 6 M4)
**Base revision**: Revision 7

---

## Revision History

| Rev | Date | Key changes |
|-----|------|------------|
| R1–R4 | Earlier | Initial design, prerequisite basics, permission model |
| R5 | Earlier | TA replacement direction, downgrade safety, role visibility |
| R6 | Earlier | Cycle CTE direction fix, deactivation correction, offering cancellation, permission consistency |
| R7 | 2026-12-19 | Course identity in replacement, corrected depth-limit, cross-dept prereq auth, §20 placement SQL, offering visibility, cancelled offering recreation, full lock table |
| **R8** | **2026-12-19** | **Deadlock fix (V5 de-locked), eligible-program removal policy, course update mutability, CTE path guard, TAR split, IC register cleanup** |

---

## Changes from Revision 7

| ID | Area | R7 issue | R8 resolution |
|----|------|----------|--------------|
| R8-01 | Locking | `create_offer()` V5 check used `FOR UPDATE` on the existing-PENDING row, creating a deadlock cycle with `_accept_inner()` which holds PENDING FOR UPDATE and waits for target-ACTIVE | V5 check changed to a **non-locking read**. Unique indexes are the atomic concurrency gate. Full deadlock proof in §3.4. |
| R8-02 | Eligible programs | `remove_eligible_program()` did not define behavior when SCHEDULED offerings for the removed program already exist | Option B selected: removal is allowed; existing offerings are unaffected historical records; future `create_offering()` for the removed program fails at step 5. Rationale in §4.7. |
| R8-03 | Course mutability | `update_course()` did not specify which fields become immutable after offerings exist | Explicit mutability table in §4.2. `credit_hours` immutable after first offering. `name`/`code` mutable with snapshot preservation. |
| R8-04 | Prerequisite CTE | `depth_limit_reached` outgoing-edge check did not exclude already-visited nodes, creating a false positive when a depth-limit node's only outgoing edges are back-edges already in the traversal path | Added `AND NOT (cp.prerequisite_id = ANY(pb.path))` to the depth-limit sub-select. §5.1 updated with 4 boundary-condition examples. |
| R8-05 | TA replacement | TAR2 mixed slot identity (section/term) with course identity (subject/offering). Course-identity checks were not cleanly separated. Test descriptions could be misread. | TAR rules split: TAR1–TAR2 = slot identity; TAR3–TAR6 = course identity; TAR7 = uniqueness. Each has an independent test. §7 rewritten. |
| R8-06 | IC register | IC-12, IC-14, IC-17 described as proposed defaults; none explicitly marked as still pending confirmation | Register updated: all three are marked PENDING CONFIRMATION. IC-14 proposed default of 1–9 specified in CHECK constraint. |

---

## 1. Source Evidence Conventions

> **VERIFIED** — confirmed from current Phase 6 source, with file path, function name, and code excerpt.
> **PROPOSED** — design change not yet in source; implemented in Phase 7.

---

## 2. Schema and Migration Design

### 2.1 `courses` Table — PROPOSED (M1)

```sql
CREATE TABLE courses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    department_id   UUID NOT NULL REFERENCES departments(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50)  NOT NULL,
    description     VARCHAR(2000),
    -- IC-14: 1–9 is the proposed default; institution must confirm before this
    -- CHECK constraint is finalised (see §18 IC-14).
    credit_hours    SMALLINT NOT NULL
                        CHECK (credit_hours >= 1 AND credit_hours <= 9),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT ck_courses_name_nonempty CHECK (char_length(btrim(name)) >= 1),
    CONSTRAINT ck_courses_code_nonempty CHECK (char_length(btrim(code)) >= 1)
);

CREATE UNIQUE INDEX uq_courses_dept_name_lower
    ON courses(department_id, lower(btrim(name)));

CREATE UNIQUE INDEX uq_courses_code_lower
    ON courses(lower(btrim(code)));
```

**Input normalization** (service layer, applied before INSERT/UPDATE):

| Field | Normalization | Service validation |
|-------|--------------|-------------------|
| `name` | `name.strip()` | Raise 422 if blank after strip |
| `code` | `code.strip().upper()` | Raise 422 if blank after strip |
| `description` | `description.strip() if description else None` | None allowed; VARCHAR(2000) rejects >2000 chars at column level |
| `credit_hours` | Python `int` | Raise 422 if outside [1, 9] per IC-14 proposed default |

> **IC-14 (PENDING CONFIRMATION — see §18)**: The CHECK constraint `credit_hours >= 1 AND credit_hours <= 9` reflects the proposed institutional default. If the institution requires a different range (e.g. 1–18 for graduate courses), the CHECK constraint must be changed BEFORE the M1 migration is applied; it cannot be tightened without a new migration after data exists.

### 2.2 `course_prerequisites` — PROPOSED (M1)

```sql
CREATE TABLE course_prerequisites (
    course_id        UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    prerequisite_id  UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by_id    UUID REFERENCES users(id) ON DELETE SET NULL,

    PRIMARY KEY (course_id, prerequisite_id),
    CONSTRAINT ck_prereq_no_self CHECK (course_id != prerequisite_id)
);

CREATE INDEX idx_prereq_by_prerequisite ON course_prerequisites(prerequisite_id);
```

**Duplicate-edge handling**: `PRIMARY KEY (course_id, prerequisite_id)` raises PostgreSQL `UniqueViolation` (error code `23505`) on duplicate insert. The service catches this and returns HTTP 409 "Prerequisite already exists."

**Cascade on course deletion**: `ON DELETE CASCADE` removes prerequisite rows when a course is deleted. No hard-delete route is defined in Phase 7; this applies only to emergency administrative DB operations.

### 2.3 `course_eligible_programs` — PROPOSED (M1)

```sql
CREATE TABLE course_eligible_programs (
    course_id  UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    program_id UUID NOT NULL REFERENCES programs(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (course_id, program_id)
);
```

### 2.4 `course_offerings` — PROPOSED (M2)

```sql
CREATE TABLE course_offerings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id       UUID NOT NULL REFERENCES courses(id),
    section_id      UUID NOT NULL REFERENCES sections(id),
    term_id         UUID NOT NULL REFERENCES academic_terms(id),

    -- NULL = unlimited enrollment capacity (see §2.4a)
    max_students    SMALLINT NULL,
    CONSTRAINT ck_co_max_students_valid CHECK (max_students IS NULL OR max_students > 0),

    status          VARCHAR(20) NOT NULL DEFAULT 'SCHEDULED'
                        CHECK (status IN ('SCHEDULED', 'CANCELLED')),
    created_by_id   UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Snapshot fields: immutable after creation (§2.4b)
    course_name_snapshot  VARCHAR(255) NOT NULL,
    course_code_snapshot  VARCHAR(50)  NOT NULL,
    credit_hours_snapshot SMALLINT     NOT NULL
);

-- Only one SCHEDULED offering per course/section/term.
-- A CANCELLED offering does NOT occupy this index slot,
-- allowing re-creation after cancellation (§11).
CREATE UNIQUE INDEX uq_co_scheduled_course_section_term
    ON course_offerings(course_id, section_id, term_id)
    WHERE status = 'SCHEDULED';
```

#### 2.4a — `max_students` semantics

| Value | Meaning |
|-------|---------|
| NULL | Unlimited enrollment. Phase 8 enrollment check skips capacity gate. |
| > 0 | Maximum enrolled students. Phase 8 rejects enrollment when count equals max. |
| ≤ 0 | Rejected by CHECK constraint and service-layer 422. |

#### 2.4b — Snapshot immutability

`course_name_snapshot`, `course_code_snapshot`, and `credit_hours_snapshot` are set once at offering creation from the locked course row. The ORM service layer sets them in the INSERT and never updates them. `UPDATE courses SET name = ...` does not affect existing offering snapshots. Phase 13 grade records and transcript generation read from snapshot columns, not from the live `courses` table. IC-16 (open): whether a PostgreSQL trigger should enforce this at the database level.

### 2.5 Phase 6 `teaching_assignments` Modifications — PROPOSED (M2)

> **VERIFIED** — Phase 6 `TeachingAssignment` has no `course_offering_id` column.
> Source: `backend/app/modules/teaching/models.py`.

> **VERIFIED** — Phase 6 index names from `backend/migrations/versions/c2d3e4f5a6b7_phase6_m2_teaching_assignments.py`:
> `uq_ta_active_section_term_subject` (WHERE status='ACTIVE') and
> `uq_ta_pending_section_term_subject` (WHERE status='PENDING_OFFER').

```sql
ALTER TABLE teaching_assignments
    ADD COLUMN course_offering_id UUID REFERENCES course_offerings(id);

-- At most one ACTIVE catalogue assignment per offering
CREATE UNIQUE INDEX uq_ta_active_offering
    ON teaching_assignments(course_offering_id)
    WHERE status = 'ACTIVE' AND course_offering_id IS NOT NULL;

-- At most one PENDING_OFFER catalogue assignment per offering
CREATE UNIQUE INDEX uq_ta_pending_offering
    ON teaching_assignments(course_offering_id)
    WHERE status = 'PENDING_OFFER' AND course_offering_id IS NOT NULL;

-- At most one PENDING_OFFER may target the same ACTIVE assignment
CREATE UNIQUE INDEX uq_ta_pending_replaces_assignment
    ON teaching_assignments(replaces_assignment_id)
    WHERE status = 'PENDING_OFFER' AND replaces_assignment_id IS NOT NULL;

-- Narrow Phase 6 name-based indexes to IS NULL rows only
DROP INDEX uq_ta_active_section_term_subject;
DROP INDEX uq_ta_pending_section_term_subject;

CREATE UNIQUE INDEX uq_ta_active_section_term_subject
    ON teaching_assignments(section_id, term_id, lower(btrim(subject_name)))
    WHERE status = 'ACTIVE' AND course_offering_id IS NULL;

CREATE UNIQUE INDEX uq_ta_pending_section_term_subject
    ON teaching_assignments(section_id, term_id, lower(btrim(subject_name)))
    WHERE status = 'PENDING_OFFER' AND course_offering_id IS NULL;
```

### 2.6 Migration IDs

| ID | Contents | Prerequisite |
|----|----------|-------------|
| `e4f5a6b7c8d9` | M1: courses, prerequisites, eligible programs tables; indexes; CHECK constraints; `COURSE_VIEW_OFFERING` and `COURSE_CREATE_OFFERING` added to `PermissionCode` and seeded | `d3e4f5a6b7c8` |
| `f5a6b7c8d9e0` | M2: course_offerings table; teaching_assignments modifications (5 new indexes, narrowed Phase 6 indexes, `course_offering_id` FK); preflight-guarded downgrade | `e4f5a6b7c8d9` |

---

## 3. Lock Ordering

Lock tiers (always acquire lower-numbered tiers before higher-numbered tiers):

| Tier | Resource | Modes | Operations |
|------|----------|-------|-----------|
| 1 | Advisory lock `pg_advisory_xact_lock(1)` | Exclusive | Prerequisite graph modification only |
| 2 | `departments` row | FOR UPDATE | Dept activate/deactivate |
| 3 | `courses` row | FOR UPDATE or FOR SHARE | Course update/deactivate (UPDATE); offering creation, add_eligible_program (SHARE) |
| 4 | `programs` row | FOR UPDATE or FOR SHARE | Program deactivate (UPDATE); offering creation, add_eligible_program (SHARE) |
| 5 | `academic_terms` row | FOR SHARE | Any operation spanning term-status changes |
| 6 | `course_offerings` row | FOR UPDATE or FOR SHARE | Offering cancel (UPDATE); create_offer V4b (SHARE); accept_inner offering check (SHARE) |
| 7 | `teaching_assignments` rows | FOR UPDATE | Accept, decline, cancel, edit, replacement target |

**Tier-7 sub-ordering** (when two T7 rows must both be locked):
- `create_offer()` Phase 7 (with explicit target): target-ACTIVE only. No lock is acquired on any existing-PENDING row (see §3.1a).
- `_accept_inner()`: PENDING (by assignment_id from caller), then target-ACTIVE (by `pending.replaces_assignment_id`). Note: PENDING is locked BEFORE Tier 5–6, an acknowledged non-ideal order preserved from Phase 6 (see §3.1b).
- `_cancel_inner()`: target-TA (by assignment_id from caller), then existing-PENDING (via `get_pending_for_slot()`). Note: does NOT lock term FOR SHARE; uses plain `get_term()` read.

### 3.1a `create_offer()` V5 — Non-Locking Existence Check (R8 Correction)

> **VERIFIED** — `backend/app/modules/teaching/repository.py`, `get_pending_for_slot()` lines 70–83:
> returns PENDING row with `.with_for_update()`.

In Revision 7, the `create_offer()` V5 step called `get_pending_for_slot()` FOR UPDATE after acquiring the target-ACTIVE FOR UPDATE (T7). This created a deadlock cycle with `_accept_inner()`:

```
Txn A (_accept_inner):  holds T7:PENDING → waits for T7:ACTIVE
Txn B (create_offer):   holds T7:ACTIVE  → waits for T7:PENDING  ← CYCLE
```

**R8 fix**: The V5 step in `create_offer()` becomes a **non-locking scalar read**:

```python
# V5: non-locking — unique indexes are the atomic gate
existing_pending = db.scalar(
    select(TeachingAssignment.id)
    .where(
        TeachingAssignment.course_offering_id == course_offering_id,  # catalogue
        TeachingAssignment.status == "PENDING_OFFER",
    )
    .limit(1)
)
if existing_pending:
    raise TeachingConflictError("A pending offer already exists for this offering.")
```

The read is an optimistic early-exit (fast path: immediate 409 if a PENDING is already committed and visible). It is NOT a concurrency guarantee. The concurrency guarantee is provided entirely by the unique indexes:

| Scenario | Index that enforces it |
|----------|----------------------|
| Two simultaneous fresh catalogue offers | `uq_ta_pending_offering` on `course_offering_id` |
| Two simultaneous fresh legacy offers | `uq_ta_pending_section_term_subject` on `(section_id, term_id, name)` |
| Two simultaneous replacement offers for same ACTIVE | `uq_ta_pending_replaces_assignment` on `replaces_assignment_id` |

If the non-locking read returns "no pending" but a concurrent INSERT commits before the current INSERT, PostgreSQL's index enforcement raises `UniqueViolation` (code `23505`). The service translates this to HTTP 409.

**Deadlock proof after R8 fix**:

```
create_offer()    acquires: T5 → T6 → T7:target-ACTIVE → (non-locking read) → INSERT
_accept_inner()   acquires: T7:PENDING → T5 → T6 → T7:target-ACTIVE
```

For a deadlock a cycle must exist. The possible waits:
- `create_offer()` holds T7:ACTIVE, `_accept_inner()` wants T7:ACTIVE → `_accept_inner()` waits. `create_offer()` does NOT wait for any resource `_accept_inner()` holds. No cycle.
- `_accept_inner()` holds T7:PENDING. `create_offer()` does NOT acquire any lock on a PENDING row. No wait. No cycle.

**No deadlock.** ✓

### 3.1b Lock-Order Non-Conformance in `_accept_inner()` (Preserved)

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `_accept_inner()` lines 270–291:
> ```python
> pending = self.repository.get_for_update(assignment_id)   # Tier 7 — FIRST
> term    = self.repository.get_term_for_share(pending.term_id)  # Tier 5 — SECOND
> active  = self.repository.get_active_for_slot(...)   # Tier 7 — THIRD
> ```
> This is T7→T5→T7, violating the ideal T5→T7 order.

Phase 7 `_accept_inner()` acquires offering FOR SHARE (Tier 6) between the term lock and the target-ACTIVE lock:
1. PENDING FOR UPDATE (T7)
2. term FOR SHARE (T5)
3. offering FOR SHARE (T6) — PROPOSED Phase 7 addition
4. target ACTIVE FOR UPDATE (T7)

Resulting sequence: T7:PENDING → T5 → T6 → T7:ACTIVE. The T7:PENDING → T5 non-conformance is preserved from Phase 6 to avoid rewriting the Phase 6 state machine.

### 3.2 `create_offer()` Phase 7 Lock Order (R8 Corrected)

```
Term FOR SHARE (T5)              ← existing Phase 6 position (service.py line 167)
Offering FOR SHARE (T6)          ← new Phase 7 V4b
Target-ACTIVE FOR UPDATE (T7)    ← new Phase 7 (only if replacement target)
Non-locking V5 existence read    ← NOT a lock; unique indexes are the gate
INSERT PENDING
```

Resulting sequence: T5 → T6 → T7:target-ACTIVE → INSERT. No T7 lock on any PENDING row. This eliminates the deadlock identified in §3.1a.

### 3.3 Per-Operation Lock-Order Table

| Operation | Step 1 | Step 2 | Step 3 | Step 4 | Step 5 |
|-----------|--------|--------|--------|--------|--------|
| `create_offer()` Phase 7 | term FOR SHARE (T5) | offering FOR SHARE (T6)* | target-ACTIVE FOR UPDATE (T7)* | (non-locking read)* | INSERT |
| `_accept_inner()` Phase 7 | PENDING FOR UPDATE (T7) | term FOR SHARE (T5) | offering FOR SHARE (T6)* | target-ACTIVE FOR UPDATE (T7) | — |
| `_cancel_inner()` on ACTIVE | ACTIVE FOR UPDATE (T7) | existing-PENDING FOR UPDATE (T7) | — | — | — |
| `cancel_offering()` | term FOR SHARE (T5) | offering FOR UPDATE (T6) | — | — | — |
| `create_offering()` | course FOR SHARE (T3) | program FOR SHARE (T4) | term FOR SHARE (T5) | INSERT | — |
| `deactivate_course()` | course FOR UPDATE (T3) | — | — | — | — |
| `deactivate_program()` | program FOR UPDATE (T4) | — | — | — | — |
| `add_prerequisite()` | advisory lock (T1) | course-A FOR UPDATE (T3)† | course-B FOR UPDATE (T3)† | CTE check | INSERT |
| `update_course()` | course FOR UPDATE (T3) | — | — | — | — |
| `add_eligible_program()` | course FOR UPDATE (T3) | program FOR SHARE (T4) | — | INSERT | — |
| `remove_eligible_program()` | course FOR UPDATE (T3) | — | — | DELETE | — |

\* Only when applicable: catalogue offer (T6); replacement target supplied or auto-detected (T7:target); preliminary slot check (non-locking read).
† In ascending UUID byte-order.

### 3.4 Deadlock Analysis

| Op A | Op B | Shared resources | Deadlock? | Analysis |
|------|------|-----------------|-----------|---------|
| `create_offer()` (T5→T6→T7:target) | `_accept_inner()` (T7:P→T5→T6→T7:A) | T5, T6, T7:ACTIVE | **No** (R8 fix) | create_offer does NOT lock PENDING; _accept_inner holds PENDING, waits for ACTIVE; create_offer holds ACTIVE but does not wait for PENDING → no cycle |
| `create_offer()` (T5→T6→T7:target) | `cancel_offering()` (T5→T6) | T5 (SHARE compat.), T6 | No | Both follow T5→T6; T6 conflict resolved by one waiting |
| `_accept_inner()` (T7:P→T5→T6→T7:A) | `cancel_offering()` (T5→T6) | T5, T6 | No | accept holds T7:PENDING (no T6 conflict at that point); T5 and T6 FOR SHARE compatible; T6 FOR UPDATE in cancel waits |
| `_cancel_inner()` on ACTIVE (T7:A→T7:P) | `_accept_inner()` (T7:P→T5→T6→T7:A) | T7:ACTIVE, T7:PENDING | **Yes** | cancel holds T7:ACTIVE, tries T7:PENDING; accept holds T7:PENDING, tries T7:ACTIVE → cycle → 40P01 → 409 |
| `create_offering()` (T3→T4→T5) | `deactivate_course()` (T3) | T3 | No | create_offering SHARE; deactivate FOR UPDATE; deactivate waits |
| `create_offering()` (T3→T4→T5) | `deactivate_program()` (T4) | T4 | No | create_offering SHARE; deactivate FOR UPDATE; deactivate waits |
| `add_prerequisite()` (T1→T3[A]→T3[B]) | `add_prerequisite()` (T1→T3[B]→T3[A]) | T1, T3 | No | T1 advisory lock is exclusive; only one graph-modification runs at a time |
| `create_offer()` (T5→T6→T7:target) | `deactivate_course()` (T3) | — | No | Different tiers; create_offer does not hold T3 |

> **VERIFIED** — The cancel/accept deadlock is documented at `backend/app/modules/teaching/service.py` lines 518–521.

The cancel/accept deadlock is caught by the existing `OperationalError` handler (error code `40P01`) and surfaced as HTTP 409 "Concurrent operation conflict; please retry." This behavior is preserved in Phase 7.

### 3.5 Concurrent `create_offer()` vs `_accept_inner()` — Detailed Race Scenario

**Setup**: ACTIVE assignment A1 targeting slot S in term T. PENDING assignment P1 (`replaces_assignment_id = A1.id`) waiting for acceptance.

**Scenario**:
1. Txn A (`_accept_inner()` for P1): acquires T7:P1 FOR UPDATE, T5:term FOR SHARE, T6:offering FOR SHARE.
2. Txn A: waits for T7:A1 FOR UPDATE.
3. Txn B (`create_offer()` with explicit `replaces_assignment_id = A1.id`): acquires T5:term FOR SHARE (compatible with Txn A's T5), T6:offering FOR SHARE (compatible), T7:A1 FOR UPDATE.
4. Txn B: validates A1.status == 'ACTIVE' ✓; validates slot identity ✓; validates course identity ✓.
5. Txn B: non-locking read finds P1 as PENDING_OFFER → early 409 (fast path).
6. Txn B: rolls back; releases T7:A1.
7. Txn A: acquires T7:A1; completes acceptance (A1→REPLACED, P1→ACTIVE); commits.

**Result**: Txn B receives 409 "A pending offer already exists." Txn A succeeds. No deadlock.

**Alternative** (if the non-locking read in step 5 missed P1 — TOCTOU):
5'. Txn B non-locking read reads committed state; P1 is PENDING_OFFER and committed → read returns P1 → still early 409.

Actually Txn A has NOT committed P1's status change yet (P1 is still PENDING_OFFER committed in the DB — only Txn A's uncommitted transaction changes it). So the non-locking read in step 5 sees P1 as PENDING_OFFER → early 409. ✓

**Alternative** (if Txn A commits BEFORE Txn B acquires T7:A1):
3'. Txn A commits: A1 → REPLACED, P1 → ACTIVE. Txn A releases all locks.
4'. Txn B acquires T7:A1 FOR UPDATE; reads A1.status == 'REPLACED' → raises TeachingConflictError "Target assignment is no longer ACTIVE." → 422.

**Result**: Txn B receives 422; correct behavior.

### 3.6 UniqueViolation and Deadlock Handling at the Service Level

| PostgreSQL error | Code | Service response |
|-----------------|------|-----------------|
| `UniqueViolation` on any `uq_ta_*` index | 23505 | HTTP 409 "Conflict: teaching assignment slot or replacement target already occupied." |
| `UniqueViolation` on `uq_co_scheduled_course_section_term` | 23505 | HTTP 409 "A SCHEDULED offering already exists for this course/section/term." |
| `UniqueViolation` on `uq_courses_dept_name_lower` or `uq_courses_code_lower` | 23505 | HTTP 409 "Course name or code already exists." |
| Deadlock (`DeadlockDetected`) | 40P01 | HTTP 409 "Concurrent operation conflict; please retry." |

The existing Phase 6 service uses `OperationalError` with `pgcode == "40P01"` for deadlock detection.

> **VERIFIED** — `backend/app/modules/teaching/service.py` lines 518–521: deadlock handled as 409.

### 3.7 `uq_ta_pending_replaces_assignment` Correctness Across All Transitions

This index applies: `WHERE status = 'PENDING_OFFER' AND replaces_assignment_id IS NOT NULL`.

| TA transition | Index effect |
|---------------|-------------|
| INSERT PENDING with `replaces_assignment_id = X` | Index entry added; second INSERT for same X fails with UniqueViolation → 409 |
| PENDING → ACTIVE (accepted) | Row leaves `status = 'PENDING_OFFER'` → index entry removed; `replaces_assignment_id` remains set on the now-ACTIVE row (historical record) |
| PENDING → DECLINED | Row leaves `status = 'PENDING_OFFER'` → index entry removed; a new PENDING targeting the same ACTIVE can now be created |
| PENDING → CANCELLED | Same as DECLINED — index entry removed; re-offer is allowed |
| ACTIVE → REPLACED (target, by accept) | ACTIVE was the target of the PENDING; ACTIVE.status changes to 'REPLACED'; target's row is not in the index (index is on the PENDING, not the target) |

The index correctly allows re-offering after a PENDING is declined or cancelled, while preventing two simultaneous PENDINGs targeting the same ACTIVE.

---

## 4. Transaction Protocols

### 4.1 `create_course()`

```
1. Gate: COURSE_CREATE (router)
   dept_scope.user_has_department_permission(actor.id, dept_id,
       PermissionCode.COURSE_CREATE.value)   ← 3 args required
2. Normalize: name.strip(), code.strip().upper(); validate non-blank
3. Validate credit_hours in [1, 9] (IC-14 proposed default)
4. INSERT; flush → UniqueViolation on uq_courses_dept_name_lower or uq_courses_code_lower → 409
5. Audit COURSE_CREATED: {name, code, department_id, credit_hours, description}
6. Commit
```

> **VERIFIED** — 3-arg signature confirmed: `backend/app/modules/auth/department_scope.py`
> `def user_has_department_permission(self, user_id, department_id, permission_code) -> bool`

### 4.2 `update_course()` — With Mutability Rules (R8 Addition)

```
1. Gate: COURSE_UPDATE + dept scope (3-arg)
2. course = repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. Build diff: {field: {"old": old_val, "new": new_val}} for changed fields
4. Apply mutability rules (see table below)
5. Normalize + validate changed fields
6. Apply changes; flush → IntegrityError → 409
7. Audit COURSE_UPDATED with diff payload
8. Commit
```

#### Course Field Mutability Rules

| Field | Mutable after offerings exist? | Rule |
|-------|-------------------------------|------|
| `name` | Yes | May be updated at any time. Existing offering snapshots (`course_name_snapshot`) are NOT changed. Future offerings use the updated name. Uniqueness checked at flush time by `uq_courses_dept_name_lower`. |
| `code` | Yes | May be updated at any time. Existing offering snapshots (`course_code_snapshot`) are NOT changed. Future offerings use the updated code. Uniqueness checked at flush time by `uq_courses_code_lower`. |
| `credit_hours` | **No** | Immutable after the first offering of any status is created. Service raises 422 "Credit hours cannot be changed after offerings have been created." Check implementation: `SELECT 1 FROM course_offerings WHERE course_id = :id LIMIT 1` before applying the change. |
| `description` | Yes | May be updated at any time. Description is not part of the offering snapshot and is not stored on `course_offerings`. |
| `is_active` | Via `deactivate_course()` only | Not a field in `update_course()`. Use the dedicated route `POST /courses/{id}/deactivate`. |

**Credit-hours immutability enforcement** (service layer):

```python
if new_credit_hours is not None and new_credit_hours != course.credit_hours:
    has_offering = db.scalar(
        select(CourseOffering.id)
        .where(CourseOffering.course_id == course_id)
        .limit(1)
    )
    if has_offering:
        raise CourseUpdateError(
            "Credit hours cannot be changed after offerings have been created.",
            status_code=422,
        )
```

The check uses a plain `SELECT` (no lock) because the check is advisory: a concurrent `create_offering()` after this check would result in an offering with the new credit hours, which is correct (the update and offering creation are serialized at the course's `get_for_update()` lock — `create_offering()` acquires course FOR SHARE and would wait for the update's FOR UPDATE to release). The window where new_credit_hours takes effect and a concurrent offering creation reads it is acceptable.

**Snapshot preservation guarantee**: Neither `update_course()` nor any other route updates `course_name_snapshot`, `course_code_snapshot`, or `credit_hours_snapshot` on existing offerings. These fields are set only at `create_offering()` time and never again.

**Uniqueness validation during updates**: The service does NOT perform a pre-check SELECT for name/code uniqueness. The database index raises `IntegrityError` at flush time; the service translates this to HTTP 409. This avoids TOCTOU issues and simplifies the code.

### 4.3 `deactivate_course()`

```
1. Gate: COURSE_UPDATE + dept scope
2. course = repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. if not course.is_active: raise 409 "already inactive"
4. course.is_active = False; flush
5. Audit COURSE_DEACTIVATED
6. Commit
```

**No SCHEDULED-offering gate.** Existing SCHEDULED offerings, TAs, and enrollment plans are unaffected. New offerings for the deactivated course are blocked via the FOR SHARE / `is_active` check in `create_offering()`.

**Route naming**: `POST /courses/{id}/deactivate`. No `DELETE /courses/{id}` route is defined.

### 4.4 `add_prerequisite()`

```
1. Gate: COURSE_UPDATE + dept scope for course_id's department only
2. pg_advisory_xact_lock(1)              ← T1 exclusive
3. Lock both courses in ascending UUID byte-order (T3 FOR UPDATE each):
   ids = sorted([course_id, prerequisite_id], key=lambda u: u.bytes)
   row_lo = course_repo.get_for_update(ids[0])
   row_hi = course_repo.get_for_update(ids[1])
   Validate: both exist and are active (VP1)
4. Run corrected cycle-detection CTE (§5.1)
5. INSERT; UniqueViolation → 409 "already exists"
6. Audit COURSE_PREREQUISITE_ADDED: {course_id, prerequisite_id, added_by}
7. Commit (advisory lock auto-released on commit)
```

### 4.5 `remove_prerequisite()`

```
1. Gate: COURSE_UPDATE + dept scope for course_id's department only
2. pg_advisory_xact_lock(1)
3. Lock both courses in ascending UUID order (T3 FOR UPDATE)
4. DELETE WHERE (course_id=:c, prerequisite_id=:p); 0 rows → 404
5. Audit COURSE_PREREQUISITE_REMOVED
6. Commit
```

### 4.6 `add_eligible_program()`

```
1. Gate: COURSE_UPDATE + dept scope (course's dept)
2. course = course_repo.get_for_update(course_id)   ← T3 FOR UPDATE
   Validate: course.is_active
3. program = program_repo.get_for_share(program_id)   ← T4 FOR SHARE
   Validate: program exists and program.is_active
4. INSERT; UniqueViolation → 409
5. Audit COURSE_ELIGIBLE_PROGRAM_ADDED: {course_id, program_id}
6. Commit
```

### 4.7 `remove_eligible_program()` — Policy: Option B (R8 Addition)

```
1. Gate: COURSE_UPDATE + dept scope (course's dept)
2. course = course_repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. DELETE FROM course_eligible_programs WHERE course_id=:c AND program_id=:p
   0 rows → 404
4. Audit COURSE_ELIGIBLE_PROGRAM_REMOVED: {course_id, program_id}
5. Commit
```

**Policy: Option B — Allow removal; existing offerings are unaffected historical records.**

Rationale:
- Consistent with `deactivate_course()`, which does not block on existing offerings.
- Existing SCHEDULED offerings were authorized at creation time by passing the `create_offering()` eligibility check (step 5). That authorization is captured in the offering row's existence.
- Removing the eligible-program association prevents FUTURE `create_offering()` calls for sections of that program from succeeding (step 5 of `create_offering()` will fail).
- Phase 8 enrollment checks the offering's own `status == 'SCHEDULED'` and capacity, not the current program eligibility. Existing offerings remain available for enrollment.

**Future behavior after removal**:
- `GET /course-offerings` continues to return existing offerings (they retain their `section_id` and `course_id`).
- `create_offering()` for a section of the removed program → step 5 fails → 422 "Course is not eligible for this program."
- Reactivating eligibility (`add_eligible_program()`) restores future creation.

**Concurrency**: The `get_for_update()` on the course row (T3 FOR UPDATE) in step 2 blocks concurrent `add_eligible_program()` calls and concurrent `create_offering()` calls that acquire course FOR SHARE on the same course. This prevents a race where `create_offering()` reads the eligible-program association as still present while `remove_eligible_program()` is deleting it. After `remove_eligible_program()` commits, any concurrent `create_offering()` that is waiting will re-read and fail step 5.

### 4.8 `create_offering()`

```
1. Gate: COURSE_CREATE_OFFERING + dept_scope.user_has_department_permission(
       actor.id, course.department_id, PermissionCode.COURSE_CREATE_OFFERING.value)
2. course = course_repo.get_for_share(course_id)   ← T3 FOR SHARE
   Validate: course.is_active
3. section = section_repo.get(section_id); program_id = section.program_id
   program = program_repo.get_for_share(program_id)   ← T4 FOR SHARE
   Validate: program.is_active
4. term = term_repo.get_for_share(term_id)   ← T5 FOR SHARE
   Validate: term.status in {UPCOMING, ACTIVE}
5. Validate: (course_id, program_id) exists in course_eligible_programs
6. Build snapshot from locked course row (name, code, credit_hours)
7. INSERT course_offerings with status='SCHEDULED'
8. Flush → IntegrityError on uq_co_scheduled_course_section_term → 409
9. Audit OFFERING_CREATED
10. Commit
```

> **PROPOSED** — `ProgramRepository.get_for_share(program_id: uuid.UUID)`:
> ```python
> def get_for_share(self, program_id: uuid.UUID) -> Program | None:
>     return self.db.scalar(
>         select(Program).where(Program.id == program_id)
>         .with_for_update(read=True)
>         .execution_options(populate_existing=True)
>     )
> ```

### 4.9 `cancel_offering()`

```
1. Gate: COURSE_CREATE_OFFERING + dept scope
2. term = term_repo.get_for_share(term_id)   ← T5 FOR SHARE
   Validate: term.status NOT IN {COMPLETED, ARCHIVED}
3. offering = offering_repo.get_for_update(offering_id)   ← T6 FOR UPDATE
   Validate: offering.status == 'SCHEDULED' (else 409)
4. SELECT COUNT(*) FROM teaching_assignments
   WHERE course_offering_id = offering.id AND status = 'ACTIVE'
   → if > 0: raise 409 "Active teaching assignments must be cancelled first"
5. SELECT COUNT(*) FROM teaching_assignments
   WHERE course_offering_id = offering.id AND status = 'PENDING_OFFER'
   → if > 0: raise 409 "Pending teaching offers must be cancelled first"
6. offering.status = 'CANCELLED'; flush
7. Audit OFFERING_CANCELLED; Commit
```

**Race prevention**: While step 3 holds offering FOR UPDATE, concurrent `create_offer()` trying FOR SHARE on the offering (V4b) must wait. After commit, `create_offer()` sees `status = 'CANCELLED'` → 422.

**accept_inner offering race prevention** (PROPOSED Phase 7 addition to `_accept_inner()`):

```python
# After PENDING FOR UPDATE and term FOR SHARE:
if pending.course_offering_id is not None:
    offering = offering_repo.get_for_share(pending.course_offering_id)   # T6 FOR SHARE
    if offering is None or offering.status != 'SCHEDULED':
        raise TeachingConflictError(
            "The course offering associated with this assignment has been cancelled."
        )
```

> **VERIFIED** — Phase 6 `_accept_inner()` does NOT lock the offering row.
> Source: `backend/app/modules/teaching/service.py` lines 262–424.

**MAIN_ADMIN parity**: No override. MAIN_ADMIN must cancel individual TAs before cancelling the offering.

---

## 5. Prerequisite Cycle Detection — Corrected CTE

### 5.1 Corrected SQL (R8: Path Guard on Depth-Limit Check)

For proposed relationship: **A** (`course_id`) requires **B** (`prerequisite_id`).

Cycle check: does B's existing prerequisite chain already (transitively) require A? If B → … → A exists, adding A → B creates A → B → … → A.

```sql
WITH RECURSIVE prereqs_of_b(node_id, path, depth) AS (

    -- Seed: B's direct prerequisites
    SELECT
        cp.prerequisite_id,
        ARRAY[cp.prerequisite_id],
        1
    FROM course_prerequisites cp
    WHERE cp.course_id = :proposed_prereq_id   -- start from B

    UNION ALL

    -- Expand: for each node already in the set, follow its prerequisites one hop
    SELECT
        cp.prerequisite_id,
        pb.path || cp.prerequisite_id,
        pb.depth + 1
    FROM course_prerequisites cp
    JOIN prereqs_of_b pb ON pb.node_id = cp.course_id
    WHERE pb.depth < :depth_limit
      AND NOT (cp.prerequisite_id = ANY(pb.path))   -- path guard prevents revisits
)
SELECT
    -- Cycle check: is A reachable from B?
    EXISTS(
        SELECT 1 FROM prereqs_of_b
        WHERE node_id = :proposed_course_id
    ) AS cycle_found,

    -- Depth-limit check: TRUE only when a node at the limit has at least one
    -- genuinely unexplored outgoing edge (excluding edges already in this path).
    -- An edge back to a node already visited is NOT an unexplored edge.
    EXISTS(
        SELECT 1
        FROM prereqs_of_b pb
        JOIN course_prerequisites cp ON cp.course_id = pb.node_id
        WHERE pb.depth = :depth_limit
          AND NOT (cp.prerequisite_id = ANY(pb.path))   -- R8: path guard added
    ) AS depth_limit_reached;
```

### 5.2 Why the Path Guard Is Necessary on the Depth-Limit Check

Without `AND NOT (cp.prerequisite_id = ANY(pb.path))`, the depth-limit check fires when any node at depth 50 has an outgoing edge to a node already in the traversal path. That edge was already blocked by the path guard in the recursive step (preventing infinite loops), so it is not a genuinely unexplored prerequisite — the target is already in the traversal result. Flagging it as "unexplored" would falsely reject a valid prerequisite addition.

**Example**: N (at depth 50) has edges to M₁ (at depth 30) and M₂ (at depth 20), both already in `pb.path`. Without the path guard, `depth_limit_reached = TRUE`, triggering a false rejection. With the path guard, the JOIN finds no rows where `cp.prerequisite_id NOT IN pb.path` → `depth_limit_reached = FALSE` → allow. ✓

### 5.3 Service Logic

```python
cycle_found, depth_limit_reached = execute_cte(
    proposed_course_id=course_id,
    proposed_prereq_id=prerequisite_id,
    depth_limit=PREREQ_DEPTH_LIMIT,   # = 50
)

if cycle_found:
    raise PrerequisiteGraphError(
        "Adding this prerequisite would create a cycle.", status=409
    )
if depth_limit_reached:
    raise PrerequisiteGraphError(
        "Prerequisite chain depth limit reached. "
        "The traversal was truncated and a cycle cannot be ruled out. "
        "Operation rejected for safety.",
        status=409,
    )
```

**An incomplete traversal is never interpreted as proof of no cycle.**

### 5.4 Boundary-Condition Examples (depth_limit = 50)

**Case 1 — Graph ends exactly at depth 50, no outgoing edges from that node**:
Node N₅₀ at depth 50. No rows in `course_prerequisites` where `course_id = N₅₀.node_id`.
`depth_limit_reached`: JOIN finds no rows → `FALSE`.
`cycle_found = FALSE`, `depth_limit_reached = FALSE` → allow. ✓

**Case 2 — Node at depth 50 has only back-edges (all already in path)**:
Node N₅₀ at depth 50 has edges to N₁₅ and N₃₀ (both already in `pb.path`).
`depth_limit_reached`: JOIN finds edges from N₅₀, but `NOT (cp.prerequisite_id = ANY(pb.path))` excludes both → no rows → `FALSE`.
`cycle_found = FALSE`, `depth_limit_reached = FALSE` → allow. ✓

**Case 3 — Node at depth 50 has a genuinely unexplored edge**:
Node N₅₀ at depth 50 has an edge to N₅₁ (not in `pb.path`).
`depth_limit_reached`: JOIN finds N₅₁; `NOT (N₅₁ IN pb.path)` is TRUE → `TRUE`.
Reject with 409 "depth limit reached." ✓

**Case 4 — Cycle found before depth 50**:
Traversal finds A at depth 15. `cycle_found = TRUE` → reject with 409 "cycle." ✓

**Case 5 — Traversal truncated; cycle cannot be ruled out**:
Node N₅₀ at depth 50 has edge to N₅₁ (not in path). A not found in prereqs_of_b.
`cycle_found = FALSE`, `depth_limit_reached = TRUE` → reject with 409 "depth limit." ✓

---

## 6. Cross-Department Prerequisite Authorization

### 6.1 Authorization Scope

Adding `A requires B` where A ∈ Dept A and B ∈ Dept B:

| Actor | Can add? | Rationale |
|-------|----------|-----------|
| MAIN_ADMIN | Yes, always | Global authority |
| HOD of Dept A | Yes (IC-17 proposed default — PENDING CONFIRMATION) | Modifying their own course's curriculum |
| HOD of Dept B | No | Not modifying their own course; B is only the prerequisite, not modified |
| DEPARTMENT_STAFF | Per COURSE_UPDATE delegation in Dept A | Same scope as HOD of Dept A |

**Authorization gate**: `COURSE_UPDATE + dept_scope check for course_id's department only`. No check on `prerequisite_id`'s department.

> **IC-17 (PENDING CONFIRMATION — see §18)**: Whether HOD of Dept A may unilaterally declare a dependency on Dept B's course. Proposed default: allowed.

### 6.2 Removal Authorization

Removing `A requires B`:
- Authorization scoped to course_id's department (same as add).
- HOD of Dept A can remove; HOD of Dept B cannot.
- MAIN_ADMIN can remove any relationship.

### 6.3 Dept B Changes Its Course After the Relationship Exists

| Dept B action | Effect on `A requires B` relationship |
|--------------|-------------------------------------|
| `update_course()` on B | Relationship row unchanged. At enrollment, Phase 8 checker uses `official_results` to verify B was completed. |
| `deactivate_course()` on B | Relationship row unchanged. IC-13: inactive prerequisite at enrollment treated as uncompletable → enrollment rejected unless B was completed before deactivation. |
| Dept B HOD attempting to remove `A requires B` | Rejected: Dept B HOD does not have COURSE_UPDATE for Dept A's course. |

---

## 7. Teaching Assignment Replacement — Validation Rules

### 7.1 Source Evidence

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `create_offer()` lines 122–228:
> `replaces_assignment_id` is NOT set at PENDING creation in Phase 6.

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `_accept_inner()` lines 262–382:
> ```python
> active = self.repository.get_active_for_slot(
>     pending.section_id, pending.term_id, pending.subject_name
> )
> pending.replaces_assignment_id = active.id   # line 307: set HERE in Phase 6
> ```

> **VERIFIED** — `backend/app/modules/teaching/repository.py`, `get_active_for_slot()` lines 55–68:
> No `course_offering_id` filter. Correct for Phase 6.

### 7.2 `replaces_assignment_id` State Lifecycle

Phase 7 M2: `replaces_assignment_id` is set at PENDING creation in `create_offer()` (auto-detected or explicit). The field behavior per state transition:

| Transition | `replaces_assignment_id` on the transitioning row |
|-----------|--------------------------------------------------|
| PENDING created (Phase 7) | Set to target-ACTIVE.id (or NULL if fresh offer) |
| PENDING → ACTIVE (accepted) | Retained as-is (historical record) |
| PENDING → DECLINED | Retained as-is; `uq_ta_pending_replaces_assignment` index entry removed → new PENDING may target same ACTIVE |
| PENDING → CANCELLED | Same as DECLINED |
| ACTIVE → REPLACED (target TA) | ACTIVE row unmodified for `replaces_assignment_id`; irrelevant to this transition |

### 7.3 Validation Rule Structure (R8 Clarification)

Replacement validation proceeds in three layers:

**Layer 1 — Slot Identity** (applies to all replacement scenarios):
- **TAR1**: Target must exist and status == 'ACTIVE'. If not found or status ≠ 'ACTIVE': 422.
- **TAR2a**: `target.section_id == new_offer.section_id`. If not: 422.
- **TAR2b**: `target.term_id == new_offer.term_id`. If not: 422.

**Layer 2 — Course Identity** (depends on category combination):
- **TAR3** (Legacy → Legacy): `lower(btrim(target.subject_name)) == lower(btrim(new_offer.subject_name))`. If not: 422 "Subject name mismatch for legacy-to-legacy replacement."
- **TAR4** (Catalogue → Catalogue): `target.course_offering_id == new_offer.course_offering_id`. If not: 422 "Offering ID mismatch for catalogue-to-catalogue replacement."
- **TAR5** (Legacy → Catalogue; target is legacy, new offer is catalogue): `lower(btrim(target.subject_name)) == lower(btrim(offering.course_name_snapshot))`. If not: 422 with message.
- **TAR6** (Catalogue → Legacy; target is catalogue, new offer is legacy): `lower(btrim(active_offering.course_name_snapshot)) == lower(btrim(new_offer.subject_name))`. If not: 422 with message.

**Layer 3 — Replacement Uniqueness**:
- **TAR7**: `uq_ta_pending_replaces_assignment` — at most one PENDING_OFFER may target the same ACTIVE. Enforced atomically by the database index (UniqueViolation → 409).

### 7.4 Course Identity by Scenario

#### Scenario 1: Catalogue → Catalogue (same offering)
Both ACTIVE and new PENDING are catalogue (`course_offering_id IS NOT NULL`).

Auto-detect: `get_active_for_offering(course_offering_id)` → returns ACTIVE WHERE `course_offering_id = X`. Both share the same offering → same course. ✓

Explicit: TAR4 check: `target.course_offering_id == new_offer.course_offering_id`.

#### Scenario 2: Legacy → Legacy
Both ACTIVE and new PENDING are legacy (`course_offering_id IS NULL`).

Auto-detect: `get_active_for_slot_legacy()` finds ACTIVE WHERE IS NULL and name matches. ✓

Explicit: TAR3 check: normalized subject names must match.

#### Scenario 3: Legacy → Catalogue (ACTIVE is legacy; new offer is catalogue)

Auto-detect: `get_active_for_offering()` returns None (ACTIVE is not catalogue). No auto-detection; explicit `replaces_assignment_id` required.

Explicit: TAR5 check:
```python
active_name   = active.subject_name.strip().lower()
offering_name = offering.course_name_snapshot.strip().lower()
if active_name != offering_name:
    raise TeachingValidationError(
        f"Cross-category replacement rejected: legacy subject name "
        f"'{active.subject_name}' does not match offering course name "
        f"'{offering.course_name_snapshot}'."
    )
```

If names match: proceed. If not: HTTP 422. Never permit replacement of an unrelated course.

**Requires IC-12 confirmation (PENDING — see §18).**

#### Scenario 4: Catalogue → Legacy (ACTIVE is catalogue; new offer is legacy)

Auto-detect: `get_active_for_slot_legacy()` only finds IS NULL rows → will NOT find catalogue ACTIVE. Explicit `replaces_assignment_id` required.

Explicit: TAR6 check:
```python
active_offering = offering_repo.get(active.course_offering_id)
active_offering_name = active_offering.course_name_snapshot.strip().lower()
new_offer_name       = new_offer_subject_name.strip().lower()
if active_offering_name != new_offer_name:
    raise TeachingValidationError(
        f"Cross-category replacement rejected: offering course name "
        f"'{active_offering.course_name_snapshot}' does not match "
        f"legacy subject name '{new_offer_subject_name}'."
    )
```

**Requires IC-12 confirmation (PENDING — see §18).**

#### Scenario 5: Fresh offer (no ACTIVE exists)
No replacement. `replaces_assignment_id = None`. TAR1–TAR6 do not apply.

Fresh offers cannot silently replace: the slot uniqueness indexes (`uq_ta_active_offering`, `uq_ta_active_section_term_subject`) prevent two simultaneous ACTIVE assignments on the same slot. A fresh offer targets an empty slot (no existing ACTIVE); if an ACTIVE appears concurrently, the subsequent acceptance will find the slot occupied → 409.

### 7.5 Modified `create_offer()` Phase 7 Summary

```
New optional parameter: replaces_assignment_id: uuid.UUID | None

1. Validate instructor, section  (Phase 6 V1–V3)
2. term = get_term_for_share(term_id)   ← T5 FOR SHARE
   Validate term.status in {UPCOMING, ACTIVE}
3. If course_offering_id supplied:
   offering = get_offering_for_share(course_offering_id)  ← T6 FOR SHARE
   Validate offering.status == 'SCHEDULED'  (V4b)

4. Determine replacement target:
   If replaces_assignment_id supplied (explicit):
     target = get_for_update(replaces_assignment_id)   ← T7 FOR UPDATE
     Validate TAR1 (exists AND status == 'ACTIVE')
     Validate TAR2a (target.section_id == section_id)
     Validate TAR2b (target.term_id == term_id)
     Validate course identity per Layer 2 (TAR3–TAR6)
     new_replaces_id = target.id

   Else (auto-detect):
     For catalogue:
       active = get_active_for_offering(course_offering_id)  ← T7 FOR UPDATE
     For legacy:
       active = get_active_for_slot_legacy(section_id, term_id, subject_name)  ← T7 FOR UPDATE
     If active found: new_replaces_id = active.id
     Else: new_replaces_id = None

5. V5 — non-locking existence check (early 409 fast path; unique indexes are the gate):
   For catalogue: SELECT 1 WHERE course_offering_id=:x AND status='PENDING_OFFER' LIMIT 1
   For legacy: SELECT 1 WHERE section_id=:s AND term_id=:t AND lower(btrim(subject_name))=:n
               AND status='PENDING_OFFER' AND course_offering_id IS NULL LIMIT 1
   If found: raise 409 "pending offer already exists"

6. INSERT PENDING with replaces_assignment_id = new_replaces_id
7. Flush → catch IntegrityError on uq_ta_pending_replaces_assignment
         or uq_ta_pending_offering or uq_ta_pending_section_term_subject → 409
8. Notify, Audit, Commit
```

### 7.6 Concurrency: Two Simultaneous Offers Targeting the Same ACTIVE

**Lock-based serialization**: Both T1 and T2 try `get_for_update(ACTIVE.id)` (T7 FOR UPDATE). Only one succeeds; the other waits.

**After T1 commits with P1**: T2 acquires T7:ACTIVE, finds status == 'ACTIVE' (P1 did not change ACTIVE's status), proceeds to INSERT P2. `uq_ta_pending_replaces_assignment` sees P1 (PENDING_OFFER, `replaces_assignment_id = ACTIVE.id`) → UniqueViolation → T2 fails with 409.

The database index is the definitive gate. The FOR UPDATE serializes the status check; the unique index prevents the duplicate INSERT.

---

## 8. Student Placement Resolution

### 8.1 Authoritative Source

> **VERIFIED** — `backend/app/modules/students/router.py`, `get_section_instructors()` lines 661–737:

The existing §20 placement-resolution SQL used in `GET /students/me/section-instructors`:

```sql
SELECT sp.section_id
FROM student_placements sp
JOIN academic_terms eff ON eff.id = sp.effective_term_id
JOIN academic_terms req ON req.id = :term_id
WHERE sp.student_id = :student_id
  AND eff.start_date <= req.start_date
  AND (
        sp.ended_at IS NULL
     OR sp.ended_at >= req.start_date::timestamp AT TIME ZONE 'Asia/Karachi'
  )
ORDER BY eff.start_date DESC, sp.started_at DESC,
         sp.ended_at DESC NULLS FIRST
LIMIT 1
```

This query is the **authoritative placement-resolution logic** for Phase 7. The offering visibility service must use this same SQL (not duplicate or simplify it).

### 8.2 Edge Cases Handled

| Case | Handling |
|------|---------|
| Effective academic term | Joins `effective_term_id` to `academic_terms`; compares `eff.start_date <= req.start_date` |
| Historical placement corrections | `ended_at IS NULL OR ended_at >= req.start_date AT TIME ZONE 'Asia/Karachi'` includes both current and recently-ended placements |
| Students without section | Query returns `NULL` for `section_id` → endpoint returns empty list |
| Multiple placement records | `ORDER BY eff.start_date DESC, started_at DESC, ended_at DESC NULLS FIRST LIMIT 1` picks most-recent applicable placement |

> **VERIFIED** — `backend/app/modules/students/models.py`, `uq_student_placements_one_current` partial unique index (line ~208): `WHERE ended_at IS NULL`. Guarantees at most one current placement per student.

### 8.3 Application in Phase 7 Offering Visibility

The Phase 7 `GET /course-offerings` endpoint for STUDENT role uses the §20 SQL verbatim (adapted for SQLAlchemy `text()`). When a `term_id` query parameter is provided, it is used directly. When not provided, the system finds the most recently ACTIVE or UPCOMING term. If no applicable section is found, the endpoint returns an empty list.

**Do not duplicate this logic.** Extract it as a shared placement-resolution function (or call it via the StudentRepository) rather than copy-pasting the SQL into the offering service.

---

## 9. Offering Visibility

### 9.1 Permission Baseline

> **VERIFIED** — `backend/app/modules/auth/constants.py`:
> - INSTRUCTOR: `TEACHING_ASSIGNMENT_VIEW` and `COURSE_VIEW`.
> - STUDENT: `COURSE_VIEW` (line 77). No `COURSE_VIEW_OFFERING` yet.
> - ACCOUNTS_STAFF: no COURSE_VIEW (lines 68–74).
> - HOD: `COURSE_ASSIGN_INSTRUCTOR` (line 48).

> **VERIFIED** — `backend/app/core/permissions.py`: no `COURSE_VIEW_OFFERING` or `COURSE_CREATE_OFFERING` currently exist. These are Phase 7 M1 additions.

### 9.2 New Permissions (PROPOSED — M1)

```python
class PermissionCode(StrEnum):
    # ... existing ...
    COURSE_VIEW_OFFERING   = "course.view_offering"
    COURSE_CREATE_OFFERING = "course.create_offering"
```

Role grants (PROPOSED updates to `ROLE_PERMISSIONS`):

| Role | `COURSE_VIEW_OFFERING` | `COURSE_CREATE_OFFERING` |
|------|----------------------|------------------------|
| MAIN_ADMIN | Via `set(PermissionCode)` | Via `set(PermissionCode)` |
| HOD | ✓ | ✓ |
| INSTRUCTOR | ✓ | — |
| STUDENT | ✓ (scoped, see §9.4) | — |
| DEPARTMENT_STAFF | Delegable only | — |
| ACCOUNTS_STAFF | — | — |

`COURSE_CREATE_OFFERING` is NOT delegable. `COURSE_VIEW_OFFERING` is added to `DELEGABLE_STAFF_PERMISSIONS`.

### 9.3 Endpoint Gates

| Endpoint | Gate |
|----------|------|
| `GET /courses` | `COURSE_VIEW` |
| `GET /courses/{id}` | `COURSE_VIEW` |
| `POST /courses` | `COURSE_CREATE` |
| `PATCH /courses/{id}` | `COURSE_UPDATE` |
| `POST /courses/{id}/deactivate` | `COURSE_UPDATE` |
| `POST /courses/{id}/prerequisites` | `COURSE_UPDATE` |
| `DELETE /courses/{id}/prerequisites/{pid}` | `COURSE_UPDATE` |
| `POST /courses/{id}/eligible-programs` | `COURSE_UPDATE` |
| `DELETE /courses/{id}/eligible-programs/{pid}` | `COURSE_UPDATE` |
| `GET /course-offerings` | `COURSE_VIEW_OFFERING` |
| `GET /course-offerings/{id}` | `COURSE_VIEW_OFFERING` |
| `POST /course-offerings` | `COURSE_CREATE_OFFERING` |
| `POST /course-offerings/{id}/cancel` | `COURSE_CREATE_OFFERING` |

### 9.4 Offering Visibility Per Role

#### MAIN_ADMIN
All offerings, all statuses.

#### HOD
Offerings where `course.department_id` IN departments for which actor holds HOD assignment.

```python
permitted_depts = dept_scope.get_permitted_department_ids(
    actor.id, PermissionCode.COURSE_VIEW_OFFERING.value
)
```

#### DEPARTMENT_STAFF (with delegated `COURSE_VIEW_OFFERING`)
Same filter as HOD but via staff permission grants.

#### INSTRUCTOR
Offerings associated with their own teaching assignments where status is PENDING_OFFER, ACTIVE, or CANCELLED:

```python
offering_ids = db.scalars(
    select(TeachingAssignment.course_offering_id)
    .where(
        TeachingAssignment.instructor_id == actor.id,
        TeachingAssignment.course_offering_id.is_not(None),
        TeachingAssignment.status.in_(["PENDING_OFFER", "ACTIVE", "CANCELLED"]),
    )
    .distinct()
)
```

Instructors do NOT see offerings linked only to DECLINED or REPLACED assignments. A PENDING offer means the instructor has an active decision to make; a CANCELLED assignment is relevant history.

#### STUDENT — scoped to current placement section and non-terminal terms

Uses §20 placement resolution (§8.3). Returns only SCHEDULED offerings for the student's current section. Additionally filters to UPCOMING and ACTIVE terms:

```python
WHERE CourseOffering.status = 'SCHEDULED'
  AND CourseOffering.term.status IN ('UPCOMING', 'ACTIVE')
  AND CourseOffering.section_id = student_section_id
```

Students do not see global university offering data. Students without a section receive an empty list.

#### ACCOUNTS_STAFF
403. No `COURSE_VIEW_OFFERING` permission.

---

## 10. Prerequisite Checker Protocol

### 10.1 Phase 7: Protocol Definition Only

```python
# app/modules/courses/prerequisite_checker.py  — PROPOSED

from typing import Protocol
import uuid
from dataclasses import dataclass, field

class PrerequisiteChecker(Protocol):
    def check_prerequisites_met(
        self,
        course_id: uuid.UUID,
        student_id: uuid.UUID,
        *,
        as_of_term_id: uuid.UUID,
    ) -> "PrerequisiteCheckResult": ...

@dataclass
class PrerequisiteCheckResult:
    met: bool
    missing_prerequisites: list[uuid.UUID] = field(default_factory=list)

class PrerequisiteCheckerUnavailableError(Exception):
    """Raised when a checker is required but not registered."""
```

No production implementation ships in Phase 7. No always-true stub.

### 10.2 Phase 8 Integration Contract

```
On enrollment for Course X by Student S in Term T:

1. Load prerequisite list for X from course_prerequisites.
2. If empty: proceed (no checker invoked).
3. If not empty:
   a. If checker NOT registered → 503 "Prerequisite verification unavailable."
   b. If checker registered:
      result = checker.check_prerequisites_met(X, S, as_of_term_id=T)
      if not result.met → 422 with result.missing_prerequisites
      else → proceed
```

No bypass. No MAIN_ADMIN override.

### 10.3 Phase 13 Integration Contract

Phase 13 provides `OfficialResultsPrerequisiteChecker` backed by the `official_results` table. Registered in the DI container at Phase 13 deployment, replacing the 503 response.

**Contract**:
- `as_of_term_id` resolves to a term sequence number; a prerequisite is "met" if completed in any term with sequence number strictly less than the enrollment term.
- Uses official results only (not in-progress enrollment).
- Returns `met=True, missing_prerequisites=[]` when no prerequisites exist.
- Never raises; always returns `PrerequisiteCheckResult`.

---

## 11. Cancelled Offering Recreation

### 11.1 Policy: Allowed by Design

The partial unique index `uq_co_scheduled_course_section_term` applies only to SCHEDULED offerings. A CANCELLED offering does not occupy a slot in this index. Creating a new SCHEDULED offering for the same `(course_id, section_id, term_id)` after a previous one is CANCELLED is **explicitly allowed**.

### 11.2 Why This Does Not Create Ambiguity

- Each offering has a UUID primary key. Cancelled and new offerings have distinct IDs.
- Historical queries filter by offering ID. Any Phase 13 record or enrollment references the specific offering ID.
- Cancelled offerings persist with `status = 'CANCELLED'` and remain accessible for audit.
- Phase 8 enrollment checks `offering.status == 'SCHEDULED'`.

### 11.3 Consistency with Terminal Cancellation

Cancellation is terminal. Recreation creates a NEW offering (new ID, new state machine) — not a reactivation of the cancelled one.

---

## 12. Validation Rules

### 12.1 Course (VO)

| ID | Rule | Error |
|----|------|-------|
| VO1 | `name` non-blank after strip | 422 |
| VO2 | `code` non-blank after strip | 422 |
| VO3 | `name` unique within department (case-insensitive) | 409 |
| VO4 | `code` globally unique (case-insensitive) | 409 |
| VO5 | `credit_hours` in [1, 9] (IC-14) | 422 |
| VO6 | `description` ≤ 2000 chars | 422 |
| VO7 | `credit_hours` immutable after first offering | 422 |

### 12.2 Prerequisite (VP)

| ID | Rule | Error |
|----|------|-------|
| VP1 | Prerequisite exists and is active at time of addition | 422 |
| VP2 | No self-prerequisite (`course_id != prerequisite_id`) | 422 + CHECK |
| VP3 | Cycle detected (`cycle_found = TRUE`) | 409 "cycle" |
| VP4 | Depth limit reached with genuinely unexplored edges | 409 "depth limit" |
| VP5 | Duplicate edge | 409 "already exists" |

### 12.3 Offering (OC)

| ID | Rule | Error |
|----|------|-------|
| OC1 | Course must be active | 422 |
| OC2 | Program must be active (FOR SHARE guard) | 422 |
| OC3 | Term UPCOMING or ACTIVE | 422 |
| OC4 | Section in course's eligible programs | 422 |
| OC5 | One SCHEDULED offering per course/section/term | 409 |
| OC6 | Cannot cancel a CANCELLED offering | 409 |
| OC7 | Cannot cancel offering for COMPLETED or ARCHIVED term | 409 |
| OC8 | No ACTIVE TAs on offering at cancellation | 409 |
| OC9 | No PENDING_OFFER TAs on offering at cancellation | 409 |
| OC10 | `max_students`, when present, must be > 0 | CHECK + 422 |

### 12.4 Teaching Assignment Replacement (TAR)

| ID | Layer | Rule | Error |
|----|-------|------|-------|
| TAR1 | Slot identity | Explicit target must exist and status == 'ACTIVE' | 422 |
| TAR2a | Slot identity | `target.section_id == new_offer.section_id` | 422 |
| TAR2b | Slot identity | `target.term_id == new_offer.term_id` | 422 |
| TAR3 | Course identity (L→L) | Normalized `target.subject_name == new_offer.subject_name` | 422 |
| TAR4 | Course identity (C→C) | `target.course_offering_id == new_offer.course_offering_id` | 422 |
| TAR5 | Course identity (L→C) | Normalized `target.subject_name == offering.course_name_snapshot` | 422 |
| TAR6 | Course identity (C→L) | Normalized `active_offering.course_name_snapshot == new_offer.subject_name` | 422 |
| TAR7 | Uniqueness | At most one PENDING_OFFER per ACTIVE target (`uq_ta_pending_replaces_assignment`) | 409 |

---

## 13. Audit Events

New audit actions needed (PROPOSED — add to `AuditAction` enum in Phase 7 M1):

| Action | Trigger | Key payload fields |
|--------|---------|------------------|
| `COURSE_CREATED` | `create_course()` | name, code, department_id, credit_hours |
| `COURSE_UPDATED` | `update_course()` | changed_fields: {field: {old, new}} |
| `COURSE_DEACTIVATED` | `deactivate_course()` | course_id, name, code |
| `COURSE_PREREQUISITE_ADDED` | `add_prerequisite()` | course_id, prerequisite_id, added_by |
| `COURSE_PREREQUISITE_REMOVED` | `remove_prerequisite()` | course_id, prerequisite_id, removed_by |
| `COURSE_ELIGIBLE_PROGRAM_ADDED` | `add_eligible_program()` | course_id, program_id |
| `COURSE_ELIGIBLE_PROGRAM_REMOVED` | `remove_eligible_program()` | course_id, program_id |
| `OFFERING_CREATED` | `create_offering()` | offering_id, course_id, section_id, term_id, snapshots |
| `OFFERING_CANCELLED` | `cancel_offering()` | offering_id, course_id, section_id, term_id, reason |

---

## 14. Test Scenarios

### M1 Tests

| Scenario | Expected |
|----------|---------|
| Create course in own dept | 201 |
| Create course in another dept (HOD of wrong dept) | 403 |
| Create course with duplicate name in same dept (case-insensitive) | 409 |
| Create course with duplicate code globally | 409 |
| Create course with blank name | 422 |
| Create course with credit_hours = 0 | 422 (VO5) |
| Create course with credit_hours = 10 (> IC-14 upper) | 422 (VO5) |
| Update course name after offerings exist | 200; existing snapshots unchanged |
| Update course code after offerings exist | 200; existing snapshots unchanged |
| Update credit_hours before any offering | 200 |
| Update credit_hours after offering created | 422 (VO7) |
| Update description at any time | 200 |
| Deactivate course with no offerings | 200 |
| Deactivate course with SCHEDULED offering | 200 (offering unchanged) |
| Add self-prerequisite | 422 |
| Add prerequisite that creates direct cycle (B→A, then A→B) | 409 |
| Add prerequisite that creates transitive cycle (B→C→A, then A→B) | 409 |
| Graph ending at exactly depth 50, no outgoing edges from depth-50 node | 200 |
| Graph with depth-50 node having only back-edges (already in path) | 200 |
| Graph with depth-50 node having genuinely unexplored outgoing edge | 409 |
| Add duplicate prerequisite | 409 |
| Add prerequisite to inactive course | 422 (VP1) |
| Add inactive course as prerequisite | 422 (VP1) |
| Cross-department prerequisite (HOD of Dept A adds Dept B course as prereq) | 200 (IC-17 proposed) |
| Remove prerequisite | 200 |
| Remove non-existent prerequisite | 404 |
| Add eligible program, program is active | 201 |
| Add eligible program, program is inactive | 422 |
| Remove eligible program with no SCHEDULED offerings for that program | 200 |
| Remove eligible program with SCHEDULED offerings for that program | 200 (Option B: allowed) |
| create_offering() after remove_eligible_program() | 422 (OC4) |
| Concurrent deactivate_program + add_eligible_program for same program | Exactly one succeeds |

### M2 Tests

| Scenario | Expected |
|----------|---------|
| Create offering for active course, program, term | 201 |
| Create offering for inactive course | 422 |
| Create offering for inactive program | 422 |
| Create offering after remove_eligible_program | 422 |
| Create offering, concurrent deactivate_course | Exactly one succeeds |
| Duplicate SCHEDULED offering same course/section/term | 409 |
| Create offering after cancellation (recreation) | 201 (new ID) |
| Cancel offering with no TAs | 200 |
| Cancel offering with ACTIVE TA | 409 |
| Cancel offering with PENDING_OFFER TA | 409 |
| Cancel offering for COMPLETED term | 409 |
| Cancel already-cancelled offering | 409 |
| **TAR1**: Explicit target not found | 422 |
| **TAR1**: Explicit target status ≠ 'ACTIVE' | 422 |
| **TAR2a**: Target section_id mismatch | 422 |
| **TAR2b**: Target term_id mismatch | 422 |
| **TAR3**: Legacy→Legacy, same subject name | 200 |
| **TAR3**: Legacy→Legacy, different subject name (explicit) | 422 |
| **TAR4**: Catalogue→Catalogue, same offering | 200 |
| **TAR4**: Catalogue→Catalogue, different offering (wrong explicit target) | 422 |
| **TAR5**: Legacy→Catalogue, names match (explicit) | 200 |
| **TAR5**: Legacy→Catalogue, names do not match (explicit) | 422 |
| **TAR6**: Catalogue→Legacy, names match (explicit) | 200 |
| **TAR6**: Catalogue→Legacy, names do not match (explicit) | 422 |
| **TAR7**: Two simultaneous offers targeting same ACTIVE | First succeeds; second gets 409 |
| Accept offer on cancelled offering | 409 |
| **create_offer vs _accept_inner race** (§3.5): B holds T7:ACTIVE, non-locking read finds P1 as PENDING → early 409 for B | 409 (no deadlock) |
| `create_offer()` after `cancel_offering()` completes | 422 (offering CANCELLED) |
| Phase 6 name-based index still enforces IS NULL rows | Two legacy ACTIVE same slot → index violation |
| Catalogue ACTIVE rows with same name, different offerings | Both can coexist (ACTIVE) |
| `update_course()` name change, verify offering snapshot unchanged | Snapshot preserved |
| `update_course()` code change, verify offering snapshot unchanged | Snapshot preserved |
| `update_course()` credit_hours change, no offerings | 200 |
| `update_course()` credit_hours change, offering exists | 422 (VO7) |
| M2 downgrade with no offerings | Succeeds |
| M2 downgrade with existing offerings | Blocked (MigrationError) |
| M2 downgrade with TA-offering links | Blocked (MigrationError) |

---

## 15. Phase 6 Compatibility

All Phase 6 behavior is preserved:

| Phase 6 behavior | Phase 7 treatment |
|-----------------|------------------|
| `create_offer()` without `replaces_assignment_id` parameter | Parameter is optional; omitting it triggers auto-detect (Phase 6 path) |
| `_accept_inner()` name-based ACTIVE lookup | Replaced by `pending.replaces_assignment_id` lookup (auto-detected at creation). Legacy-to-legacy case finds the same ACTIVE as before because auto-detection uses same name matching. |
| `_cancel_inner()` lock order (T7:ACTIVE → T7:PENDING) | Unchanged |
| cancel/accept deadlock → 40P01 → 409 | Unchanged |
| Phase 6 V5 check using `get_pending_for_slot()` FOR UPDATE | Phase 7 replaces this with a non-locking read. For pure Phase 6 legacy paths (no `course_offering_id`), behavior is functionally equivalent: UniqueViolation at INSERT if two creates race (no deadlock possible since there's no T7:target lock). |
| `uq_ta_active_section_term_subject` and `uq_ta_pending_section_term_subject` | Narrowed to IS NULL in M2; Phase 6 behavior for IS NULL rows is identical |
| `COURSE_ASSIGN_INSTRUCTOR` permission for HOD TA management | Unchanged |
| Phase 6 test suite (1,375 tests as of M4) | Must pass after Phase 7 M2 changes |

---

## 16. Phase 8 and Phase 13 Integration Contracts

### Phase 8 (Enrollment)

| Dependency | Contract |
|-----------|---------|
| Course offerings | Enrollment creates records referencing `course_offerings.id` |
| Capacity check | `max_students IS NULL OR current_enrollment < max_students` |
| Offering status | Only SCHEDULED offerings accept new enrollment |
| Prerequisite check | Uses `PrerequisiteChecker` protocol; fails with 503 if unavailable and prerequisites exist |
| Student offering visibility | Uses §20 placement resolution; student sees their section's offerings |
| Eligible program | Phase 8 checks offering existence, not current eligible-program relationship |

### Phase 13 (Results/Transcripts)

| Dependency | Contract |
|-----------|---------|
| Snapshot fields | Grade records reference `course_offerings.id`; display snapshot columns |
| `OfficialResultsPrerequisiteChecker` | Implements `PrerequisiteChecker` protocol using `official_results` table |
| Prerequisite check | Registered in DI container at Phase 13 deployment, replacing 503 behavior |

---

## 17. M2 Migration Downgrade Safeguards

### 17.1 Four Required Preflight Checks

```sql
-- Check 1: offering records
SELECT COUNT(*) FROM course_offerings;
-- > 0 → MigrationError

-- Check 2: TA-offering links
SELECT COUNT(*) FROM teaching_assignments WHERE course_offering_id IS NOT NULL;
-- > 0 → MigrationError

-- Check 3: ACTIVE slot name conflicts
SELECT section_id, term_id, lower(btrim(subject_name)) slot, COUNT(*) n
FROM teaching_assignments WHERE status = 'ACTIVE'
GROUP BY 1, 2, 3 HAVING COUNT(*) > 1;
-- rows exist → MigrationError

-- Check 4: PENDING_OFFER slot name conflicts
SELECT section_id, term_id, lower(btrim(subject_name)) slot, COUNT(*) n
FROM teaching_assignments WHERE status = 'PENDING_OFFER'
GROUP BY 1, 2, 3 HAVING COUNT(*) > 1;
-- rows exist → MigrationError
```

### 17.2 Downgrade Sequence

All 4 checks must pass before any DDL:

```
1. Run all 4 checks. Any failure → raise MigrationError. No DDL executed.
2. DROP INDEX uq_ta_active_offering;
3. DROP INDEX uq_ta_pending_offering;
4. DROP INDEX uq_ta_pending_replaces_assignment;
5. DROP INDEX uq_ta_active_section_term_subject;    (narrowed)
6. DROP INDEX uq_ta_pending_section_term_subject;   (narrowed)
7. DROP CONSTRAINT fk_ta_course_offering_id;
8. ALTER TABLE teaching_assignments DROP COLUMN course_offering_id;
9. RECREATE original Phase 6 indexes (no IS NULL):
   uq_ta_active_section_term_subject  WHERE status='ACTIVE'
   uq_ta_pending_section_term_subject WHERE status='PENDING_OFFER'
10. DROP TABLE course_offerings;
```

The M2 downgrade is a data-destructive operation. Checks 1 and 2 always block it once Phase 7 is in production use.

---

## 18. Consolidated Institutional Decision Register

| ID | Decision | Proposed default | Blocks M1? | Blocks M2? | Status |
|----|----------|-----------------|-----------|-----------|--------|
| IC-07 | Must prerequisites be within same eligible-program scope? | No | No | No | Open |
| IC-08 | Can a cancelled offering be reinstated? | No (terminal) | No | No | Open |
| IC-09 | Instructor offering visibility: include PENDING/CANCELLED TAs? | Yes | No | No | **Resolved R7** |
| IC-10 | Maximum prerequisite graph depth (CTE depth_limit) | 50 | No | No | Open |
| IC-11 | Student offering visibility beyond current section | Scope to current section only (Phase 8 may extend) | No | No | Open |
| **IC-12** | **Legacy/Catalogue TA replacement compatibility** | **Allow only with explicit `replaces_assignment_id` + name-match** | **No** | **Yes** | **PENDING CONFIRMATION** |
| IC-13 | Inactive prerequisite at enrollment time | Treat as uncompletable → reject unless completed before deactivation | No | No | Open |
| **IC-14** | **Maximum credit hours per course** | **1–9 (CHECK constraint in M1)** | **Soft yes** | **No** | **PENDING CONFIRMATION** |
| IC-15 | Section-row locking during offering creation | Deferred | No | No | Open |
| IC-16 | Snapshot immutability enforcement via DB trigger | Deferred; app-layer convention sufficient | No | No | Open |
| **IC-17** | **Cross-department prerequisite authority** | **HOD of Dept A may add Dept B course as prereq to Dept A course; Dept B HOD cannot modify or remove it** | **No** | **No** | **PENDING CONFIRMATION** |
| IC-18 | Cancelled offering recreation (new SCHEDULED after CANCELLED) | Allowed by design | No | No | Open (design decision documented) |

### IC-12 Detail

**Proposed default**: Legacy-to-catalogue and catalogue-to-legacy replacement is allowed when:
1. An explicit `replaces_assignment_id` is provided.
2. Section and term match (TAR2a, TAR2b).
3. Normalized legacy subject name matches the catalogue course-name snapshot (TAR5 / TAR6).

Cross-category replacement is NOT permitted silently. A missing match is a hard 422.

**Confirmation required** because cross-category replacement implies the institution is comfortable with the same teaching slot migrating from a free-text subject name to a formal catalogue entry. Without confirmation, Phase 7 M2 teaching-service changes cannot be finalized.

### IC-14 Detail

**Proposed default**: `CHECK (credit_hours >= 1 AND credit_hours <= 9)`.

This constraint must be set in the M1 migration. After M1 is applied, changing the upper bound requires a new migration. If the institution has graduate courses with higher credit loads, the constraint must reflect that before M1 ships.

**Confirmation required** before M1 is applied.

### IC-17 Detail

**Proposed default**: The HOD of Department A has full authority over their own course's prerequisites, including adding courses owned by Department B. Department B's HOD has no authority over `A requires B`. MAIN_ADMIN can add or remove any relationship.

**This is distinct from cross-department offering authority.** `COURSE_CREATE_OFFERING` for a course in Department A always requires Department A authorization. No cross-department offering creation is ever permitted.

**Confirmation recommended** before first cross-department prerequisite is created.

---

## 19. Summary of Changes from Revision 6

(Preserved from R7 for traceability)

1. **R7-01 (TA course identity)**: Added scenario-specific identity validation.
2. **R7-02 (CTE depth limit)**: Corrected `depth_limit_reached` from "any node at depth ≥ N" to "node at depth N has unexplored outgoing edge."
3. **R7-03 (Cross-dept prereq auth)**: Authorization based solely on course_id's department.
4. **R7-04 (Placement resolution)**: Uses §20 SQL from `GET /students/me/section-instructors`.
5. **R7-05 (Visibility consistency)**: IC-09 resolved — instructors see PENDING/ACTIVE/CANCELLED.
6. **R7-06 (Cancelled offering recreation)**: Explicitly allowed; IC-18 added.
7. **R7-07 (Lock ordering)**: `create_offer()` revised to T5→T6→T7 (ideal). Full deadlock table.
8. **R7-08 (IC register)**: 18 decisions with blocking status.

---

## 20. Summary of Changes from Revision 7

| ID | Area | R7 issue | R8 resolution |
|----|------|----------|--------------|
| R8-01 | Locking | V5 check used `FOR UPDATE` on PENDING → deadlock cycle with `_accept_inner()` | V5 changed to non-locking read; unique indexes are the atomic gate; full proof in §3.1a |
| R8-02 | Eligible programs | No policy for removal when SCHEDULED offerings exist | Option B documented: allow removal; existing offerings unaffected; future creation blocked (§4.7) |
| R8-03 | Course mutability | `update_course()` did not specify post-offering immutability | `credit_hours` immutable after first offering; `name`/`code`/`description` always mutable; snapshot preservation guaranteed (§4.2) |
| R8-04 | Prerequisite CTE | Depth-limit check did not exclude back-edges already in path | Added `AND NOT (cp.prerequisite_id = ANY(pb.path))` to depth-limit sub-select; 5 boundary-condition examples in §5.4 |
| R8-05 | TA replacement | TAR2 mixed slot and course identity; test descriptions could be misread | Split into TAR1/TAR2a/TAR2b (slot) and TAR3–TAR6 (course) and TAR7 (uniqueness); each has an independent test (§12.4, §14) |
| R8-06 | IC register | IC-12/14/17 described as proposed but not explicitly marked pending | All three explicitly marked PENDING CONFIRMATION; IC-14 proposed constraint (1–9) added to DDL |

---

## 21. Remaining Blockers

**Hard blockers (must be resolved before implementation)**:
1. **IC-12** (**hard blocker for M2**): Institution must confirm whether legacy↔catalogue TA replacement is an intended workflow. Without confirmation, Phase 7 M2 teaching-service changes cannot be finalized.
2. **IC-14** (**hard blocker for M1 schema**): The CHECK constraint `credit_hours >= 1 AND credit_hours <= 9` is in the M1 migration. This must be confirmed before M1 is applied.

**Non-blocking open decisions**: IC-07, IC-08, IC-10, IC-11, IC-13, IC-15, IC-16, IC-18.

---

## 22. M1 Readiness

**Phase 7 M1 is blocked on IC-14 confirmation.** The proposed `CHECK (credit_hours >= 1 AND credit_hours <= 9)` is in the M1 DDL. If this range is confirmed, M1 can proceed.

IC-17 is non-blocking for M1 (no DDL is required; it affects service-level authorization only).

## 23. M2 Readiness

**Phase 7 M2 is blocked on both IC-12 and IC-14 (through M1 dependency).** Once IC-14 is confirmed (enabling M1) and IC-12 is confirmed (enabling cross-category replacement logic in M2 teaching service), implementation can proceed.

---

## 24. Decisions Requiring Approval

1. **IC-14** (**hard blocker for M1**): Confirm credit-hours range 1–9, or specify a different range.
2. **IC-12** (**hard blocker for M2**): Confirm that legacy↔catalogue TA replacement is an intended workflow (with explicit `replaces_assignment_id` + name-match required).
3. **IC-17** (**recommended before first cross-department prerequisite**): Confirm that HOD of Dept A may unilaterally add Dept B courses as prerequisites.

All other items in §18 have proposed defaults and are non-blocking.

---

## 25. Implementation Readiness Checklist

The following must all be true before implementation begins:

| Item | Status |
|------|--------|
| IC-14 (credit-hours range) confirmed | PENDING |
| IC-12 (legacy↔catalogue replacement) confirmed | PENDING |
| Revision 8 explicitly approved by user | PENDING |
| Phase 6 test suite (1,375 tests) is clean on current branch | Assumed clean per M4 status |
| M1 migration ID `e4f5a6b7c8d9` assigned | PENDING |
| M2 migration ID `f5a6b7c8d9e0` assigned | PENDING |
| No frontend changes until Phase 7 backend is complete | In effect |
| No dev DB migration until test suite is clean | In effect |

---

*End of Revision 8. Pending explicit approval before implementation begins.*
