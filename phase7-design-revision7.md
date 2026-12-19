# Phase 7 Technical Design — Course Management and Prerequisites
## Revision 7

**Status**: Pending approval before implementation  
**Date**: 2026-12-19  
**Migration chain head**: `d3e4f5a6b7c8` (Phase 6 M4)  
**Base revision**: Revision 6

---

## Changes from Revision 6

| ID | Area | Change |
|----|------|--------|
| R7-01 | TA Replacement course identity | Strict course-identity validation for all 5 scenarios. Cross-category name-match check. 422 on identity mismatch. `replaces_assignment_id` state lifecycle documented across all transitions. Concurrency analysis for two simultaneous offers targeting same ACTIVE. |
| R7-02 | Prerequisite CTE depth limit | Corrected `depth_limit_reached` detection: TRUE only when a node at the depth limit has unexplored outgoing edges. Graph ending exactly at depth 50 is now correctly allowed. Final SQL and worked examples provided. |
| R7-03 | Cross-department prerequisite auth | Authorization scoped to course's own department only. Cross-department prerequisite allowed by default (IC-17). Dept B course deactivation behavior defined. |
| R7-04 | Student placement resolution | Uses §20 placement-resolution SQL (from `GET /students/me/section-instructors`). No duplicate logic. Exact source cited. Edge cases documented. |
| R7-05 | Offering visibility consistency | IC-09 resolved: instructors see offerings with PENDING/ACTIVE/CANCELLED TAs, not DECLINED/REPLACED. Student visibility filters COMPLETED/ARCHIVED terms. ACCOUNTS_STAFF 403 clarified. |
| R7-06 | Cancelled offering recreation | Explicitly allowed by design. Distinct IDs prevent ambiguity. Cancelled history remains accessible. DDL rationale documented. |
| R7-07 | Lock ordering | Complete per-operation lock-order table. `create_offer()` revised to T5→T6→T7 order. Inconsistencies in `_accept_inner()` acknowledged (non-ideal but preserved). Every deadlock scenario analyzed. |
| R7-08 | Institutional decisions | Consolidated register with 18 decisions. Each has: proposed default, M1/M2 blocker status, confirmation requirement. |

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
    credit_hours    SMALLINT NOT NULL CHECK (credit_hours > 0),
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
| `credit_hours` | Python `int` | Raise 422 if ≤ 0; upper limit is IC-14 |

**IC-14 (unresolved)**: Maximum credit hours per course. SMALLINT allows 1–32,767; institution must set a practical ceiling. Blocks M1 schema finalisation if a CHECK constraint is desired.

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

**Tier-7 sub-ordering** (when two rows must both be locked):
- `create_offer()` Phase 7 (with explicit target): target-ACTIVE (by explicit UUID from caller), then existing-PENDING check (by slot query).
- `_accept_inner()`: PENDING (by assignment_id from caller), then target-ACTIVE (by `pending.replaces_assignment_id`). Note: PENDING is locked BEFORE Tier 5–6, an acknowledged non-ideal order preserved from Phase 6 (see §3.1).
- `_cancel_inner()`: target-TA (by assignment_id from caller), then existing-PENDING (via `get_pending_for_slot()`). Note: does NOT lock term FOR SHARE; uses plain `get_term()` read.

### 3.1 Lock-Order Non-Conformance in `_accept_inner()`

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

Resulting sequence: T7:PENDING → T5 → T6 → T7:ACTIVE. The T7:PENDING → T5 non-conformance is preserved from Phase 6 to avoid rewriting the state machine.

### 3.2 `create_offer()` Phase 7 Lock Order

```
Term FOR SHARE (T5)             ← existing Phase 6 position (service.py line 167)
Offering FOR SHARE (T6)         ← new Phase 7 V4b
Target-ACTIVE FOR UPDATE (T7)   ← new Phase 7 (only if replaces_assignment_id supplied)
Existing-PENDING FOR UPDATE (T7) ← V5 check (unchanged from Phase 6)
INSERT PENDING
```

Resulting sequence: T5 → T6 → T7:target → T7:pending-check. This follows the ideal tier ordering. This is the corrected order from R6 (R6 incorrectly placed the target lock before T5/T6).

### 3.3 Per-Operation Lock-Order Table

| Operation | Step 1 | Step 2 | Step 3 | Step 4 | Step 5 |
|-----------|--------|--------|--------|--------|--------|
| `create_offer()` Phase 7 | term FOR SHARE (T5) | offering FOR SHARE (T6)* | target-ACTIVE FOR UPDATE (T7)* | existing-PENDING FOR UPDATE (T7)* | INSERT |
| `_accept_inner()` Phase 7 | PENDING FOR UPDATE (T7) | term FOR SHARE (T5) | offering FOR SHARE (T6)* | target-ACTIVE FOR UPDATE (T7) | — |
| `_cancel_inner()` on ACTIVE | ACTIVE FOR UPDATE (T7) | existing-PENDING FOR UPDATE (T7) | — | — | — |
| `cancel_offering()` | term FOR SHARE (T5) | offering FOR UPDATE (T6) | — | — | — |
| `create_offering()` | course FOR SHARE (T3) | program FOR SHARE (T4) | term FOR SHARE (T5) | INSERT | — |
| `deactivate_course()` | course FOR UPDATE (T3) | — | — | — | — |
| `deactivate_program()` | program FOR UPDATE (T4) | — | — | — | — |
| `add_prerequisite()` | advisory lock (T1) | course-A FOR UPDATE (T3)† | course-B FOR UPDATE (T3)† | CTE check | INSERT |
| `update_course()` | course FOR UPDATE (T3) | — | — | — | — |
| `add_eligible_program()` | course FOR UPDATE (T3) | program FOR SHARE (T4) | — | INSERT | — |

\* Only when applicable (offering is catalogue; replacement target supplied; PENDING found).  
† In ascending UUID order.

### 3.4 Deadlock Analysis

| Op A | Op B | Shared resources | Deadlock? | Analysis |
|------|------|-----------------|-----------|---------|
| `create_offer()` (T5→T6→T7) | `cancel_offering()` (T5→T6) | T5 (SHARE compat.), T6 | No | Both follow T5→T6; T6 conflict resolved by one waiting |
| `_accept_inner()` (T7:P→T5→T6→T7:A) | `cancel_offering()` (T5→T6) | T5, T6 | No | accept holds T7:PENDING (no T6 conflict at that point); proceed to T5 (compatible); T6 conflict resolved by one waiting |
| `_accept_inner()` (T7:P→T5→T6→T7:A) | `create_offer()` (T5→T6→T7:target) | T5, T6, T7:ACTIVE | No | Both can hold T5 and T6 simultaneously (FOR SHARE compatible); T7:ACTIVE conflict: whoever holds it first wins; second waits → no cycle |
| `_cancel_inner()` on ACTIVE (T7:A→T7:P) | `_accept_inner()` (T7:P→T5→T6→T7:A) | T7:ACTIVE, T7:PENDING | **Yes** | cancel holds T7:ACTIVE, tries T7:PENDING; accept holds T7:PENDING, tries T7:ACTIVE → cycle → 40P01 |
| `create_offering()` (T3→T4→T5) | `deactivate_course()` (T3) | T3 | No | create_offering SHARE; deactivate FOR UPDATE; deactivate waits |
| `create_offering()` (T3→T4→T5) | `deactivate_program()` (T4) | T4 | No | create_offering SHARE; deactivate FOR UPDATE; deactivate waits |
| `add_prerequisite()` (T1→T3[A]→T3[B]) | `add_prerequisite()` (T1→T3[B]→T3[A]) | T1, T3 | No | T1 advisory lock is exclusive; only one graph-modification runs at a time |
| `create_offer()` (T5→T6→T7:target) | `deactivate_course()` (T3) | — | No | Different tiers; create_offer doesn't hold T3 |

> **VERIFIED** — The cancel/accept deadlock is documented at `backend/app/modules/teaching/service.py` lines 518–521: "Deadlock risk: cancel(ACTIVE) holds ACTIVE FOR UPDATE then locks PENDING FOR UPDATE; accept holds PENDING FOR UPDATE then locks ACTIVE FOR UPDATE — a cycle."

The cancel/accept deadlock is caught by the existing `OperationalError` handler (error code `40P01`) and surfaced as HTTP 409 "Concurrent operation conflict; please retry." This behavior is preserved in Phase 7.

### 3.5 `uq_ta_pending_replaces_assignment` Correctness Across All Transitions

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
3. INSERT; flush → UniqueViolation on uq_courses_dept_name_lower → 409
4. Audit COURSE_CREATED: {name, code, department_id, credit_hours, description}
5. Commit
```

> **VERIFIED** — 3-arg signature confirmed: `backend/app/modules/auth/department_scope.py`
> `def user_has_department_permission(self, user_id, department_id, permission_code) -> bool`

### 4.2 `update_course()`

```
1. Gate: COURSE_UPDATE + dept scope (3-arg)
2. course = repo.get_for_update(course_id)   ← T3 FOR UPDATE first
3. Build diff: {field: {"old": old_val, "new": new_val}} for changed fields only
4. Normalize + validate; apply changes; flush → IntegrityError → 409
5. Audit COURSE_UPDATED with diff payload
6. Commit
```

### 4.3 `deactivate_course()` (corrected from R5)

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

### 4.4 `add_prerequisite()` (corrected from R5; cross-dept policy in §8)

```
1. Gate: COURSE_UPDATE + dept scope for course_id's department only
2. pg_advisory_xact_lock(1)              ← T1 exclusive
3. Lock both courses in ascending UUID byte-order (T3 FOR UPDATE each):
   ids = sorted([course_id, prerequisite_id], key=lambda u: u.bytes)
   row_lo = course_repo.get_for_update(ids[0])
   row_hi = course_repo.get_for_update(ids[1])
   Validate: both exist and are active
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

### 4.7 `remove_eligible_program()`

```
1. Gate: COURSE_UPDATE + dept scope
2. course = course_repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. DELETE; 0 rows → 404
4. Audit COURSE_ELIGIBLE_PROGRAM_REMOVED
5. Commit
```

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

**accept_inner race prevention** (PROPOSED Phase 7 addition to `_accept_inner()`):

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

### 5.1 Corrected SQL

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
    -- Cycle check
    EXISTS(
        SELECT 1 FROM prereqs_of_b
        WHERE node_id = :proposed_course_id
    ) AS cycle_found,

    -- Depth-limit check: TRUE only when a node at the limit
    -- has at least one unexplored outgoing prerequisite edge.
    -- A graph that ends exactly at the limit returns FALSE here.
    EXISTS(
        SELECT 1
        FROM prereqs_of_b pb
        JOIN course_prerequisites cp ON cp.course_id = pb.node_id
        WHERE pb.depth = :depth_limit
    ) AS depth_limit_reached;
```

### 5.2 Depth-Limit Detection Correction from R6

**R6 problem**: `EXISTS(WHERE pb.depth >= :depth_limit)` returns TRUE whenever any node reaches the depth limit, even if that node has no further edges (complete traversal).

**R7 fix**: The JOIN in the `depth_limit_reached` sub-select checks whether any node at the depth limit (`pb.depth = :depth_limit`) has outgoing edges in `course_prerequisites`. If the node at depth limit has no rows in `course_prerequisites` where `course_id = node_id`, the traversal was complete — no truncation occurred.

### 5.3 Worked Examples (depth_limit = 50)

**Case 1 — Graph ends exactly at depth 50**:  
Node N₅₀ is at depth 50. No rows in `course_prerequisites` have `course_id = N₅₀.node_id`.  
`depth_limit_reached`: JOIN finds no rows → `FALSE`.  
If A is not in prereqs_of_b: `cycle_found = FALSE`, `depth_limit_reached = FALSE` → allow. ✓

**Case 2 — Unexplored edge beyond depth 50**:  
Node N₅₀ is at depth 50. `course_prerequisites` has a row `(course_id=N₅₀, prerequisite_id=N₅₁)`.  
`depth_limit_reached`: JOIN finds N₅₁ → `TRUE`.  
Result: reject with 409 "depth limit reached". ✓

**Case 3 — Cycle found before depth 50**:  
Traversal finds A at depth 15.  
`cycle_found = TRUE` → reject with 409 "cycle". Regardless of `depth_limit_reached`. ✓

**Case 4 — Traversal truncated; cycle cannot be ruled out**:  
Node N₅₀ at depth 50 has unexplored edges. A was not found in prereqs_of_b.  
`cycle_found = FALSE`, `depth_limit_reached = TRUE` → reject with 409 "depth limit reached; cannot safely verify no cycle exists". ✓

### 5.4 Service Logic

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
# Safe to proceed
```

**An incomplete traversal is never interpreted as proof of no cycle.**

---

## 6. Cross-Department Prerequisite Authorization

### 6.1 Authorization Scope

Adding `A requires B` where A ∈ Dept A and B ∈ Dept B:

| Actor | Can add? | Rationale |
|-------|----------|-----------|
| MAIN_ADMIN | Yes, always | Global authority |
| HOD of Dept A | Yes (IC-17 default) | Modifying their own course's curriculum |
| HOD of Dept B | No | Not modifying their own course; B is only the prerequisite |
| DEPARTMENT_STAFF | Per COURSE_UPDATE delegation in Dept A | Same scope as HOD of Dept A |

**Authorization gate**: `COURSE_UPDATE + dept_scope check for course_id's department only`. No check on `prerequisite_id`'s department. This is the IC-17 default.

**IC-17 (unresolved)**: Whether HOD of Dept A may unilaterally declare a dependency on Dept B's course. Proposed default: allowed. If the institution requires bilateral approval, a separate workflow must be designed. Marked as an institutional decision (§15).

### 6.2 Removal Authorization

Removing `A requires B`:
- Authorization scoped to course_id's department (same as add).
- HOD of Dept A can remove; HOD of Dept B cannot.
- MAIN_ADMIN can remove any relationship.

### 6.3 Dept B Changes Its Course After the Relationship Exists

| Dept B action | Effect on `A requires B` relationship |
|--------------|-------------------------------------|
| `update_course()` on B (rename, new credit hours) | Relationship row unchanged. At enrollment time, Phase 8 checker uses `official_results` to verify B was completed; B's new name does not matter. |
| `deactivate_course()` on B | Relationship row unchanged. VP1 in `add_prerequisite()` would prevent ADDING B as a prereq if inactive. EXISTING relationships are not removed. At Phase 8 enrollment, the PrerequisiteChecker's VP1-equivalent must handle inactive prerequisites (IC-13: proposed behavior is to treat inactive prerequisite as uncompletable → enrollment rejected unless B was completed before deactivation). |
| Dept B HOD attempting to remove `A requires B` | Rejected: Dept B HOD does not have COURSE_UPDATE for Dept A's course. |

---

## 7. Teaching Assignment Replacement — Strengthened

### 7.1 Source Evidence

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `create_offer()` lines 122–228:
> `replaces_assignment_id` is NOT set at PENDING creation. The field is not in the constructor call.

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `_accept_inner()` lines 262–382:
> ```python
> active = self.repository.get_active_for_slot(
>     pending.section_id, pending.term_id, pending.subject_name   # name-based scan
> )
> pending.replaces_assignment_id = active.id   # line 307: SET HERE, not in create_offer
> ```

> **VERIFIED** — `backend/app/modules/teaching/repository.py`, `get_active_for_slot()` lines 55–68:
> ```python
> .where(
>     TeachingAssignment.section_id == section_id,
>     TeachingAssignment.term_id == term_id,
>     func.lower(func.btrim(TeachingAssignment.subject_name)) == normalized,
>     TeachingAssignment.status == "ACTIVE",
> )
> .with_for_update()
> ```
> No `course_offering_id` filter. This is correct for Phase 6 (no offerings). Phase 7 adds `get_active_for_slot_legacy()` with IS NULL filter.

### 7.2 `replaces_assignment_id` State Lifecycle

> **VERIFIED** — Phase 6 sets `replaces_assignment_id` ONLY in `_accept_inner()` (line 307), not in any other method.

Phase 7 M2 changes this: `replaces_assignment_id` is set at PENDING creation in `create_offer()` (auto-detected or explicit). The field behavior per state transition:

| Transition | `replaces_assignment_id` on the row being transitioned |
|-----------|------------------------------------------------------|
| PENDING created (Phase 7) | Set to target-ACTIVE.id (or NULL if fresh offer) |
| PENDING → ACTIVE (accepted) | Retained as-is (historical record of what was replaced) |
| PENDING → DECLINED | Retained as-is; `uq_ta_pending_replaces_assignment` index entry removed (row leaves PENDING_OFFER status) → new PENDING may target the same ACTIVE |
| PENDING → CANCELLED | Same as DECLINED |
| ACTIVE → REPLACED (target TA, by another acceptance) | The target's `replaces_assignment_id` is irrelevant to this transition; the new PENDING's `replaces_assignment_id` points to this row |

**Re-offer after decline**: After PENDING P1 is declined, its `replaces_assignment_id = X` remains in the row, but X is no longer in the unique index (P1 is now DECLINED). A new PENDING P2 can be created with `replaces_assignment_id = X` (targeting the same ACTIVE X). This is correct — the decline freed the slot.

**Re-offer after cancel**: Same as decline.

### 7.3 Course Identity Validation Policy

#### Scenario 1: Catalogue → Catalogue (same offering)
Identity is established by shared `course_offering_id`.

Auto-detect: `get_active_for_offering(course_offering_id)` → returns ACTIVE WHERE `course_offering_id = X`. Both PENDING and ACTIVE share the same offering → same course. ✓

Explicit: target must have `target.course_offering_id == pending_offer.course_offering_id` (enforced at step 4 of `create_offer()` validation).

No ambiguity possible.

#### Scenario 2: Legacy → Legacy
Identity is established by normalized subject-name slot: `(section_id, term_id, lower(btrim(subject_name)))`.

Auto-detect: `get_active_for_slot_legacy()` finds ACTIVE WHERE IS NULL and name matches. Identity confirmed by exact name match. ✓

Explicit: target must pass name-slot validation (target's normalized subject_name must equal the new offer's subject_name). If names differ: service raises 422 "Cannot establish slot identity for legacy-to-legacy replacement."

#### Scenario 3: Legacy → Catalogue (ACTIVE is legacy; PENDING is catalogue)

The ACTIVE is legacy (`course_offering_id IS NULL`, identified by `subject_name`).  
The PENDING is catalogue (linked to `course_offering_id`; course identity from `offering.course_name_snapshot`).

Auto-detect: `get_active_for_offering()` returns None (ACTIVE is not catalogue). No auto-detection for cross-category.

Explicit (required): caller supplies `replaces_assignment_id`.

**Course identity check** (PROPOSED):
```python
# Normalize for comparison
active_name   = active.subject_name.strip().lower()
offering_name = offering.course_name_snapshot.strip().lower()

if active_name != offering_name:
    raise TeachingValidationError(
        f"Cross-category replacement rejected: the legacy subject name "
        f"'{active.subject_name}' does not match the offering's course name "
        f"'{offering.course_name_snapshot}'. Cannot establish course identity."
    )
# If names match: allow
```

If names match: proceed.  
If names do not match: HTTP 422. Never permit replacement of an unrelated course.

#### Scenario 4: Catalogue → Legacy (ACTIVE is catalogue; PENDING is legacy)

The ACTIVE is catalogue (`course_offering_id IS NOT NULL`; course identity from `active.course_offering_id.course_name_snapshot`).  
The PENDING is legacy (`course_offering_id IS NULL`, identified by `subject_name`).

Auto-detect: `get_active_for_slot_legacy()` only finds IS NULL rows, so it will NOT find the catalogue ACTIVE. No auto-detection for cross-category.

Explicit (required): caller supplies `replaces_assignment_id`.

**Course identity check** (PROPOSED):
```python
# Load the offering snapshot for the ACTIVE's offering
active_offering = offering_repo.get(active.course_offering_id)
active_offering_name = active_offering.course_name_snapshot.strip().lower()
pending_subject_name = pending_offer_subject_name.strip().lower()   # from new offer params

if active_offering_name != pending_subject_name:
    raise TeachingValidationError(
        f"Cross-category replacement rejected: the offering's course name "
        f"'{active_offering.course_name_snapshot}' does not match the legacy "
        f"subject name '{pending_offer_subject_name}'."
    )
```

If names match: proceed.  
If names do not match: HTTP 422.

#### Scenario 5: Fresh offer (no ACTIVE exists)
No replacement. `replaces_assignment_id = None`. No identity check needed.

### 7.4 Modified `create_offer()` Phase 7 Summary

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
     Validate: target exists AND status == 'ACTIVE' (else 422)
     Validate: target.section_id == section_id AND target.term_id == term_id (else 422)
     Validate course identity per scenario (§7.3) (else 422)
     For catalogue→catalogue: require target.course_offering_id == course_offering_id
     new_replaces_id = target.id

   Else (auto-detect):
     For catalogue (course_offering_id supplied):
       active = get_active_for_offering(course_offering_id)  ← T7 FOR UPDATE
     For legacy:
       active = get_active_for_slot_legacy(section_id, term_id, subject_name)  ← T7 FOR UPDATE
     If active found: new_replaces_id = active.id
     Else: new_replaces_id = None

5. V5: check for existing PENDING (slot uniqueness)
   For catalogue: check_pending_for_offering(course_offering_id)
   For legacy: check_pending_for_slot_legacy(section_id, term_id, subject_name)
   If found: raise 409

6. INSERT PENDING with replaces_assignment_id = new_replaces_id
7. Flush → catch IntegrityError on uq_ta_pending_replaces_assignment → 409
8. Notify, Audit, Commit
```

### 7.5 Concurrency Analysis: Two Simultaneous Offers Targeting the Same ACTIVE

Scenario: T1 and T2 both call `create_offer()` with `replaces_assignment_id = ACTIVE.id`.

**Lock-based serialization**:
Both T1 and T2 try `get_for_update(ACTIVE.id)` (T7 FOR UPDATE). Only one succeeds; the other waits.

**Sequence**:
1. T1 acquires ACTIVE FOR UPDATE; T2 waits.
2. T1 validates target, proceeds to INSERT PENDING P1 with `replaces_assignment_id = ACTIVE.id`.
3. T1 commits; releases ACTIVE FOR UPDATE.
4. T2 acquires ACTIVE FOR UPDATE; validates target (`status == 'ACTIVE'` → still true; P1 did not change ACTIVE's status).
5. T2 proceeds to INSERT PENDING P2 with `replaces_assignment_id = ACTIVE.id`.
6. `uq_ta_pending_replaces_assignment` index sees P1 (PENDING_OFFER, `replaces_assignment_id = ACTIVE.id`) → UniqueViolation → T2 fails with 409.

**Result**: T1 succeeds; T2 receives 409. The database index is the definitive gate.

**Note**: The FOR UPDATE on the target does NOT by itself prevent T2 from inserting; the unique index is what prevents it. The lock only serializes the target-status check. The index prevents the duplicate PENDING.

**After P1 is declined**: T1's P1 → DECLINED. `uq_ta_pending_replaces_assignment` index entry for P1 is removed (P1 is no longer PENDING_OFFER). T2 may now successfully create P2 targeting the same ACTIVE.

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

### 8.2 How the §20 Logic Handles Edge Cases

| Case | Handling |
|------|---------|
| Effective academic term | Joins `effective_term_id` to `academic_terms`; compares `eff.start_date <= req.start_date` |
| Historical placement corrections | `ended_at IS NULL OR ended_at >= req.start_date AT TIME ZONE 'Asia/Karachi'` includes both current and recently-ended placements |
| Students without section | Query returns `NULL` for `section_id` → endpoint returns empty list |
| Multiple placement records | `ORDER BY eff.start_date DESC, started_at DESC, ended_at DESC NULLS FIRST LIMIT 1` picks most-recent applicable placement |

> **VERIFIED** — `backend/app/modules/students/models.py`, `uq_student_placements_one_current` partial unique index (line 208): `WHERE ended_at IS NULL`. This guarantees at most one current placement per student.

### 8.3 Application in Phase 7 Offering Visibility

The Phase 7 `GET /course-offerings` endpoint for STUDENT role:

```python
# PROPOSED — uses the §20 SQL verbatim (adapted for SQLAlchemy text())
term_id: uuid.UUID | None = query param  # optional

if term_id is None:
    # Default: use the most recent ACTIVE or UPCOMING term
    term_id = find_most_recent_active_term()

section_id = db.scalar(
    sa_text(§20_SQL),
    {"student_id": actor.id, "term_id": term_id}
)

if section_id is None:
    return []   # student has no section for this term

return db.scalars(
    select(CourseOffering).where(
        CourseOffering.section_id == section_id,
        CourseOffering.status == 'SCHEDULED',
        # Only UPCOMING or ACTIVE terms (see §9 for COMPLETED/ARCHIVED filter)
        CourseOffering.term_id.in_(
            select(AcademicTerm.id).where(
                AcademicTerm.status.in_(['UPCOMING', 'ACTIVE'])
            )
        )
    )
).all()
```

**Do not duplicate this logic.** Extract it as a shared placement-resolution function (or call it via the StudentRepository) rather than copy-pasting the SQL into the offering service.

---

## 9. Offering Visibility

### 9.1 Permission Baseline

> **VERIFIED** — `backend/app/modules/auth/constants.py`:
> - INSTRUCTOR role has `TEACHING_ASSIGNMENT_VIEW` and `COURSE_VIEW` (lines 29, 19).
> - STUDENT role has `COURSE_VIEW` (line 77). No `COURSE_VIEW_OFFERING` yet.
> - ACCOUNTS_STAFF has no COURSE_VIEW (lines 68–74).
> - HOD has `COURSE_ASSIGN_INSTRUCTOR` (line 48).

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

### 9.3 Endpoint Gates (corrected from R5/R6)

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

**Teaching assignment detail is not exposed via course or offering endpoints.** TA information is accessible only through `GET /teaching/...` (guarded by `TEACHING_ASSIGNMENT_VIEW`).

### 9.4 Offering Visibility Per Role

#### MAIN_ADMIN
All offerings, all statuses.

#### HOD
Offerings where `course.department_id` IN departments for which actor holds HOD assignment.

```python
permitted_depts = dept_scope.get_permitted_department_ids(
    actor.id, PermissionCode.COURSE_VIEW_OFFERING.value
)
# JOIN course_offerings → courses; filter courses.department_id IN permitted_depts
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

**Resolved IC-09**: Instructors DO see offerings linked to PENDING_OFFER and CANCELLED assignments. They do NOT see offerings where their only TAs are DECLINED or REPLACED. Rationale: a PENDING offer means the instructor has an active decision to make; a CANCELLED assignment is relevant history. DECLINED and REPLACED indicate the instructor is no longer part of the offering.

#### STUDENT — scoped to current placement section and non-terminal terms

Uses §20 placement resolution (§8.3). Returns only SCHEDULED offerings for the student's current section. Additionally filters to UPCOMING and ACTIVE terms:

```python
# Do not expose COMPLETED or ARCHIVED term offerings to students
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
   a. If checker NOT registered → 503 "Prerequisite verification unavailable.
      Enrollment cannot proceed for courses with prerequisites."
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

- Each offering has a UUID primary key. The cancelled offering and the new offering have distinct IDs.
- Historical queries filter by offering ID, not by the `(course, section, term)` combination. Any Phase 13 grade record or enrollment record references the specific offering ID.
- The cancelled offering row persists with `status = 'CANCELLED'` and remains accessible for audit/historical queries.
- Phase 8 enrollment checks `offering.status == 'SCHEDULED'` before enrolling; cancelled offerings are ineligible.

### 11.3 Cancelled History Access

Cancelled offerings are visible to MAIN_ADMIN and HOD (of the course's department) through the `GET /course-offerings` endpoint when no status filter is applied. INSTRUCTOR and STUDENT filters (§9.4) do not expose cancelled offerings by default; administrators see them.

### 11.4 Consistency with Terminal Cancellation

Cancellation is terminal: `cancel_offering()` only transitions SCHEDULED → CANCELLED; no reactivation route exists. Recreation is a NEW offering (new ID, new state machine) — not a reactivation of the cancelled one. This is consistent with the principle that cancelled offerings are immutable historical records.

---

## 12. Validation Rules

### 12.1 Course (VO)

| ID | Rule | Error |
|----|------|-------|
| VO1 | `name` non-blank after strip | 422 |
| VO2 | `code` non-blank after strip | 422 |
| VO3 | `name` unique within department (case-insensitive) | 409 |
| VO4 | `code` globally unique (case-insensitive) | 409 |
| VO5 | `credit_hours > 0` | 422 |
| VO8 | `description` ≤ 2000 chars | 422 (service) + VARCHAR column |

### 12.2 Prerequisite (VP)

| ID | Rule | Error |
|----|------|-------|
| VP1 | Prerequisite exists and is active at time of addition | 422 |
| VP2 | No self-prerequisite (`course_id != prerequisite_id`) | 422 + CHECK |
| VP3 | Cycle detected (`cycle_found = TRUE`) | 409 "cycle" |
| VP4 | Depth limit reached with unexplored edges | 409 "depth limit" |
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

### 12.4 Teaching Assignment Replacement (TA)

| ID | Rule | Error |
|----|------|-------|
| TAR1 | Explicit target must exist and status == 'ACTIVE' | 422 |
| TAR2 | Target must share same section_id and term_id | 422 |
| TAR3 | Catalogue→Catalogue: target.course_offering_id must equal new offer's course_offering_id | 422 |
| TAR4 | Legacy→Catalogue: normalized subject_name must match offering.course_name_snapshot | 422 |
| TAR5 | Catalogue→Legacy: normalized offering.course_name_snapshot must match new legacy subject_name | 422 |
| TAR6 | At most one PENDING_OFFER may target the same ACTIVE (`uq_ta_pending_replaces_assignment`) | 409 |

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
| Deactivate course with no offerings | 200 |
| Deactivate course with SCHEDULED offering | 200 (offering unchanged) |
| Add self-prerequisite | 422 |
| Add prerequisite that creates direct cycle (B→A, then A→B) | 409 |
| Add prerequisite that creates transitive cycle (B→C→A, then A→B) | 409 |
| Graph ending at exactly depth 50, no cycle | 200 |
| Graph with node at depth 50 having unexplored edges | 409 |
| Add duplicate prerequisite | 409 |
| Add prerequisite to inactive course | 422 (VP1) |
| Add inactive course as prerequisite | 422 (VP1) |
| Cross-department prerequisite (HOD of Dept A adds Dept B course as prereq) | 200 (IC-17 default) |
| Remove prerequisite | 200 |
| Remove non-existent prerequisite | 404 |
| Add eligible program, program is active | 201 |
| Add eligible program, program is inactive | 422 |
| Concurrent deactivate_program + add_eligible_program for same program | Exactly one succeeds |

### M2 Tests

| Scenario | Expected |
|----------|---------|
| Create offering for active course, program, term | 201 |
| Create offering for inactive course | 422 |
| Create offering for inactive program | 422 |
| Create offering, concurrent deactivate_course | Exactly one succeeds |
| Duplicate SCHEDULED offering same course/section/term | 409 |
| Create offering after cancellation (recreation) | 201 (new ID) |
| Cancel offering with no TAs | 200 |
| Cancel offering with ACTIVE TA | 409 |
| Cancel offering with PENDING_OFFER TA | 409 |
| Cancel offering for COMPLETED term | 409 |
| Cancel already-cancelled offering | 409 |
| Legacy→Legacy replacement, same subject name | 200 |
| Legacy→Legacy replacement, different subject name (explicit) | 422 (TAR2 name mismatch) |
| Catalogue→Catalogue replacement, same offering | 200 |
| Catalogue→Catalogue, different offering (explicit wrong target) | 422 (TAR3) |
| Legacy→Catalogue, names match (explicit) | 200 |
| Legacy→Catalogue, names do not match (explicit) | 422 (TAR4) |
| Catalogue→Legacy, names match (explicit) | 200 |
| Catalogue→Legacy, names do not match (explicit) | 422 (TAR5) |
| Two simultaneous offers targeting same ACTIVE | First succeeds; second gets 409 |
| Accept offer on cancelled offering | 409 (offering check in accept_inner) |
| Cancel offering race with accept (concurrent) | cancel sees PENDING → 409; or accept sees CANCELLED → 409 |
| Phase 6 name-based index still enforces IS NULL rows | Two legacy ACTIVE same slot → index violation |
| Catalogue ACTIVE rows with same name, different offerings | Both can coexist (ACTIVE) |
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
| `_cancel_inner()` lock order (T7:ACTIVE → T7:PENDING) | Unchanged; deadlock with accept detected via 40P01 and surfaced as 409 |
| `uq_ta_active_section_term_subject` and `uq_ta_pending_section_term_subject` | Narrowed to IS NULL in M2; Phase 6 behavior for IS NULL rows is identical |
| `COURSE_ASSIGN_INSTRUCTOR` permission for HOD TA management | Unchanged; `COURSE_CREATE_OFFERING` is a separate new permission |
| Phase 6 test suite (1,375 tests as of M4) | Must pass after Phase 7 M2 changes; a targeted regression suite for the name-based path is required |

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

### Phase 13 (Results/Transcripts)

| Dependency | Contract |
|-----------|---------|
| Snapshot fields | Grade records reference `course_offerings.id`; display `course_name_snapshot`, `course_code_snapshot`, `credit_hours_snapshot` |
| `OfficialResultsPrerequisiteChecker` | Implements `PrerequisiteChecker` protocol using `official_results` table; considers completion in terms with sequence < enrollment term |
| Prerequisite check | Registered in DI container at Phase 13 deployment, replacing 503 behavior |

---

## 17. M2 Migration Downgrade Safeguards

### 17.1 Four Required Preflight Checks

```sql
-- Check 1: offering records (data would be destroyed)
SELECT COUNT(*) FROM course_offerings;
-- > 0 → MigrationError

-- Check 2: TA-offering links (links would be destroyed)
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

### 17.2 Downgrade Sequence (all 4 must pass)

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

| ID | Decision | Proposed default | Blocks M1? | Blocks M2? | Type |
|----|----------|-----------------|-----------|-----------|------|
| IC-07 | Must prerequisites be within same eligible-program scope? | No | No | No | Institutional |
| IC-08 | Can a cancelled offering be reinstated? | No (terminal) | No | No | Technical recommendation |
| IC-09 | Instructor offering visibility: include PENDING/CANCELLED TAs? | Yes | No | No | **Resolved in R7** |
| IC-10 | Maximum prerequisite graph depth (CTE depth_limit) | 50 | No | No | Technical recommendation |
| IC-11 | Student offering visibility beyond current section | Scope to current section only (Phase 8 may extend) | No | No | Technical recommendation |
| IC-12 | Is legacy↔catalogue TA replacement allowed? | Allowed; explicit `replaces_assignment_id` + name-match required | No | **Yes** | Requires confirmation |
| IC-13 | Inactive prerequisite at enrollment time | Treat as uncompletable → enrollment rejected unless completed before deactivation | No | No | Institutional |
| IC-14 | Maximum credit hours per course | Institution to define; DB allows 1–32,767 | Soft yes (if CHECK constraint desired) | No | Requires confirmation |
| IC-15 | Section-row locking during offering creation | Deferred | No | No | Technical |
| IC-16 | Snapshot immutability enforcement via DB trigger | Deferred; app-layer convention sufficient | No | No | Technical |
| IC-17 | Cross-department prerequisite: HOD of Dept A may add Dept B course as prereq | Allowed | No | No | Requires confirmation |
| IC-18 (new) | Cancelled offering recreation (new SCHEDULED offering after CANCELLED) | Allowed by design | No | No | Technical recommendation |

**Blocking analysis**:
- M1 hard blockers: none (IC-14 is a soft blocker if the institution wants a CHECK constraint)
- M2 hard blockers: **IC-12 confirmation required** before teaching service changes

---

## 19. Summary of Changes from Revision 6

1. **R7-01 (TA course identity)**: Added scenario-specific identity validation for all 5 replacement scenarios. Cross-category requires explicit `replaces_assignment_id` + name-match validation. Added `replaces_assignment_id` state lifecycle table. Concurrency analysis for two simultaneous offers added.

2. **R7-02 (CTE depth limit)**: Corrected `depth_limit_reached` from "any node at depth ≥ N" to "any node at depth N has an unexplored outgoing edge." Graphs ending exactly at the limit are now correctly allowed.

3. **R7-03 (Cross-dept prereq auth)**: Authorization based solely on course_id's department. Dept B course deactivation behavior documented. IC-17 added.

4. **R7-04 (Placement resolution)**: Uses §20 SQL from `GET /students/me/section-instructors` verbatim. All edge cases documented. No duplicated logic.

5. **R7-05 (Visibility consistency)**: IC-09 resolved — instructors see offerings with PENDING/ACTIVE/CANCELLED TAs, not DECLINED/REPLACED. Student filter adds COMPLETED/ARCHIVED term exclusion.

6. **R7-06 (Cancelled offering recreation)**: Explicitly allowed. Distinct IDs, cancelled history accessible. DDL rationale documented. IC-18 added.

7. **R7-07 (Lock ordering)**: `create_offer()` revised to T5→T6→T7 (ideal order). `_accept_inner()` non-ideal ordering preserved from Phase 6. Full per-operation table. All deadlock scenarios analyzed. `uq_ta_pending_replaces_assignment` correctness verified across all transitions.

8. **R7-08 (IC register)**: 18 decisions with blocking status and type for each.

---

## 20. Remaining Blockers

**Hard blockers (must be resolved before implementation)**:
1. **IC-12**: Institution must confirm whether legacy↔catalogue TA replacement is an intended workflow. Without confirmation, Phase 7 M2 teaching-service changes cannot be finalized.

**Soft blockers (should be resolved before M1 schema is finalised)**:
2. **IC-14**: Maximum credit hours. If a CHECK constraint is desired (e.g., `credit_hours <= 9`), it must be in the M1 migration. After M1 is deployed, adding a tighter CHECK constraint requires a new migration.

**Non-blocking open decisions**: IC-07, IC-08, IC-10, IC-11, IC-13, IC-15, IC-16, IC-17, IC-18.

---

## 21. M1 Readiness

**Phase 7 M1 is implementation-ready**, subject to:
- IC-14 confirmation (whether a credit-hour upper bound CHECK is needed)
- IC-17 confirmation (whether cross-department prerequisite is allowed by default)

If both are accepted as proposed, M1 can proceed immediately.

## 22. M2 Readiness

**Phase 7 M2 is blocked on IC-12.** Once confirmed:
1. Add `replaces_assignment_id` parameter and auto-detect logic to `create_offer()`
2. Add offering FOR SHARE check to `_accept_inner()`
3. Modify the Phase 7 M2 migration (index narrowing, `course_offering_id` FK)
4. Run Phase 6 regression suite (1,375 tests) + new Phase 7 replacement scenarios

---

## 23. Decisions Requiring Approval

1. **IC-12** (**hard blocker for M2**): Is legacy↔catalogue TA replacement an intended workflow?
2. **IC-14** (**soft blocker for M1**): Should there be a CHECK constraint on maximum credit hours? If yes, what is the upper bound?
3. **IC-17**: Should HOD of Dept A be allowed to unilaterally add a Dept B course as a prerequisite for their own course?

All other items in §18 have proposed defaults and are non-blocking.

---

*End of Revision 7. Waiting for explicit approval before implementation begins.*
