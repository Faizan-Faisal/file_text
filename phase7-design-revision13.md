# Phase 7 Technical Design — Course Management and Prerequisites
## Revision 13

**Status**: Pending approval before implementation
**Date**: 2026-12-24
**Migration chain head**: `d3e4f5a6b7c8` (Phase 6 M4)
**Base revision**: Revision 12

---

## Revision History

| Rev | Date | Key changes |
|-----|------|------------|
| R1–R4 | Earlier | Initial design, prerequisite basics, permission model |
| R5 | Earlier | TA replacement direction, downgrade safety, role visibility |
| R6 | Earlier | Cycle CTE direction fix, deactivation correction, offering cancellation, permission consistency |
| R7 | 2026-12-19 | Course identity in replacement, corrected depth-limit, cross-dept prereq auth, §20 placement SQL, offering visibility, cancelled offering recreation, full lock table |
| R8 | 2026-12-19 | Deadlock fix (V5 de-locked), eligible-program removal policy, course update mutability, CTE path guard, TAR split, IC register cleanup |
| R9 | 2026-12-19 | Phase 6 legacy PENDING backward compatibility: M2 migration backfill + `_accept_inner()` fallback; ambiguity analysis; new test cases |
| R10 | 2026-12-20 | LC-04 fallback semantics corrected; backfill `LIMIT 1` removed (fail-safe scalar); upgrade preflight added; LC-03 corrected; downgrade step 2 clarified; §7.8 fallback semantics distinction added |
| R11 | 2026-12-24 | Preflight Check A: removed nonexistent `course_offering_id` column reference; §17.1 renamed to "Five Downgrade Preflight Checks"; upgrade vs downgrade preflight terminology clarified |
| R12 | 2026-12-24 | Index-name collision fix (§4.10 Steps 5/6 order corrected); FK constraint name defect removed from downgrade (§17.2); §2.5 rewritten as labeled schema specification; §2.6 description clarified; transaction safety note added |
| **R13** | **2026-12-24** | **§4.10 Transaction Safety corrected: (a) Alembic `transaction_per_migration` claim corrected — parameter absent from `env.py`; actual boundary is `context.begin_transaction()`; (b) `CREATE INDEX` lock type corrected from AccessExclusiveLock to ShareLock; per-operation lock table added** |

---

## Changes from Revision 12

| ID | Area | R12 issue | R13 resolution |
|----|------|-----------|---------------|
| R13-01 | §4.10 Transaction Safety: Alembic configuration inaccuracy | R12 stated "Alembic's default configuration (`transaction_per_migration = True` in `env.py`) wraps the entire migration file in a single transaction." This was wrong on two counts: (a) `transaction_per_migration` does not appear in `env.py` at all; (b) Alembic's default for this parameter is `False`, not `True`. R12 also stated the migration file must not "override this default with `transactional_ddl = False`" — `transactional_ddl` controls a different concern and the original claim was inaccurate. | VERIFIED: `backend/migrations/env.py` `context.configure()` contains no `transaction_per_migration` parameter. The actual transaction boundary is established by the explicit `with context.begin_transaction(): context.run_migrations()` block. With `transaction_per_migration=False` (Alembic default), all migrations in a single `alembic upgrade` run share the outer transaction. All six M2 steps are atomic within that transaction. §4.10 Transaction Safety rewritten to describe the verified configuration, with source citation. |
| R13-02 | §4.10 Transaction Safety: `CREATE INDEX` lock type | R12 stated "standard index creation acquires an `AccessExclusiveLock` on the table during index build." Ordinary `CREATE INDEX` acquires **ShareLock**, not AccessExclusiveLock. AccessExclusiveLock applies to `DROP INDEX` and `ALTER TABLE ADD COLUMN`. | §4.10 Transaction Safety rewritten. New per-operation lock table distinguishes: `ALTER TABLE ADD COLUMN` (nullable, no default) → AccessExclusiveLock briefly; `DROP INDEX` → AccessExclusiveLock; `CREATE INDEX` → ShareLock (reads allowed, writes blocked for index build duration). Maintenance window rationale updated: Steps 3 and 5 (ADD COLUMN, DROP INDEX) hold AccessExclusiveLock; Step 6 (CREATE INDEX × 5) holds ShareLock for duration of each build. |

**Confirmed: no existing approved business rule was silently changed.** IC-12, IC-14, and IC-17 retain their PENDING CONFIRMATION status. All R12 corrections (R12-01 through R12-07) are preserved exactly. LC-04, LC-04b, LC-03, Phase 6 fallback semantics, backfill without LIMIT 1, upgrade preflight checks A and B, five downgrade preflight checks, course snapshots, course/offering lifecycle, prerequisite cycle detection, role-bound authorization, and Phase 6 compatibility are all preserved exactly from R12.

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

> **IC-14 (PENDING CONFIRMATION — see §18)**: The CHECK constraint `credit_hours >= 1 AND credit_hours <= 9` reflects the proposed institutional default.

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
    max_students    SMALLINT NULL,
    CONSTRAINT ck_co_max_students_valid CHECK (max_students IS NULL OR max_students > 0),
    status          VARCHAR(20) NOT NULL DEFAULT 'SCHEDULED'
                        CHECK (status IN ('SCHEDULED', 'CANCELLED')),
    created_by_id   UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    course_name_snapshot  VARCHAR(255) NOT NULL,
    course_code_snapshot  VARCHAR(50)  NOT NULL,
    credit_hours_snapshot SMALLINT     NOT NULL
);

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

Snapshot fields are set once at offering creation from the locked course row; never updated. Phase 13 reads from snapshot columns, not the live `courses` table.

### 2.5 Phase 6 `teaching_assignments` Modifications — PROPOSED (M2)

> **Schema specification — not an executable migration sequence.** The DDL blocks below describe the Phase 7 schema state for `teaching_assignments` after M2 completes. Each block is labeled with its §4.10 execution step. The presentation order does NOT match the execution order: preflight checks run before any DDL (Step 1); the column is added before indexes (Step 3); the original Phase 6 indexes are dropped before the narrowed replacements are created (Steps 5 and 6). See §4.10 for the precise execution order. Do not execute these blocks sequentially — doing so would fail at the narrowed-index CREATE statements because the same-named Phase 6 indexes still exist.

> **VERIFIED** — Phase 6 `TeachingAssignment` has no `course_offering_id` column.
> Source: `backend/app/modules/teaching/models.py`.

> **VERIFIED** — `replaces_assignment_id` is `nullable=True` (line 54 of `teaching/models.py`).
> Phase 6 PENDING rows legally have `replaces_assignment_id = NULL`.

> **VERIFIED** — Phase 6 `create_offer()` (`service.py` lines 184–228) does NOT set `replaces_assignment_id` at PENDING creation. It is not in the `TeachingAssignment(...)` constructor call.

> **VERIFIED** — Phase 6 `_accept_inner()` (`service.py` line 307): sets `pending.replaces_assignment_id = active.id` DURING acceptance, not at creation.

> **VERIFIED** — Phase 6 `_accept_inner()` (`service.py` lines 290–293): uses `get_active_for_slot(section_id, term_id, subject_name)` to find the ACTIVE. No original-target ID is consulted. Whichever ACTIVE row occupies the slot at acceptance time is the one that gets REPLACED.

#### New column (§4.10 Step 3 — after CREATE TABLE course_offerings)

```sql
ALTER TABLE teaching_assignments
    ADD COLUMN course_offering_id UUID REFERENCES course_offerings(id);
```

#### New catalogue indexes (§4.10 Step 6 — after DROP of Phase 6 indexes at Step 5)

```sql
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
```

#### Narrowed Phase 6 slot-uniqueness indexes (§4.10 Steps 5 and 6 — drop then create)

> These two indexes keep the same names as the original Phase 6 indexes. The Phase 6 versions (without `IS NULL` predicate) must be dropped first (Step 5) to free the names. The Phase 7 narrowed versions (with `AND course_offering_id IS NULL` predicate) are then created under the same names (Step 6). Both operations occur within the same migration transaction. PostgreSQL does not permit two indexes with the same name to coexist, so drop must precede create. See §4.10 for the transaction-safety guarantee.

```sql
-- Dropped at Step 5 (Phase 6 versions, no course_offering_id predicate):
--   DROP INDEX uq_ta_active_section_term_subject;
--   DROP INDEX uq_ta_pending_section_term_subject;

-- Created at Step 6 (Phase 7 narrowed versions, IS NULL rows only):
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
| `f5a6b7c8d9e0` | M2: `course_offerings` table; upgrade preflights A/B (§4.10 Step 1); ADD COLUMN `course_offering_id` (Step 3); legacy PENDING backfill (Step 4); DROP 2 Phase 6 slot-uniqueness indexes (Step 5); CREATE 3 new catalogue TA indexes + 2 narrowed Phase 6 slot-uniqueness indexes with same names (Step 6); preflight-guarded downgrade | `e4f5a6b7c8d9` |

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

### 3.1a `create_offer()` V5 — Non-Locking Existence Check (R8)

> **VERIFIED** — `backend/app/modules/teaching/repository.py`, `get_pending_for_slot()` lines 70–83:
> returns PENDING row with `.with_for_update()`.

In Revision 7, the V5 step called `get_pending_for_slot()` FOR UPDATE after acquiring T7:target-ACTIVE, creating a deadlock cycle with `_accept_inner()`. R8 changed V5 to a non-locking read. The concurrency guarantee is provided entirely by the unique indexes.

### 3.1b Lock-Order Non-Conformance in `_accept_inner()` (Preserved from Phase 6)

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `_accept_inner()` lines 270–291:
> ```python
> pending = self.repository.get_for_update(assignment_id)   # T7 — FIRST
> term    = self.repository.get_term_for_share(pending.term_id)  # T5 — SECOND
> active  = self.repository.get_active_for_slot(...)   # T7 — THIRD (Phase 6 slot-based)
> ```
> This is T7→T5→T7, violating the ideal T5→T7 order.

Phase 7 `_accept_inner()` acquires offering FOR SHARE (Tier 6) between the term lock and the target-ACTIVE lock:
1. PENDING FOR UPDATE (T7)
2. term FOR SHARE (T5)
3. offering FOR SHARE (T6) — PROPOSED Phase 7 addition (only for catalogue PENDINGs)
4. target ACTIVE FOR UPDATE (T7) — via `pending.replaces_assignment_id` (Phase 7) OR slot-based fallback (legacy)

The T7:PENDING → T5 non-conformance is preserved from Phase 6.

### 3.1c Legacy Fallback Deadlock Proof (R9; unchanged R10–R13)

The Option B fallback in Phase 7 `_accept_inner()` uses `get_active_for_slot()` FOR UPDATE (T7) when `pending.replaces_assignment_id IS NULL AND pending.course_offering_id IS NULL`. This is the same slot-based call as Phase 6.

**Potential cycle**: `_accept_inner()` with legacy fallback holds T7:PENDING and waits for T7:ACTIVE. Can `create_offer()` Phase 7 hold T7:ACTIVE and wait for T7:PENDING?

```
_accept_inner() fallback: T7:PENDING → T5 → (T6 N/A for legacy) → T7:ACTIVE (slot)
create_offer() Phase 7:   T5 → T6 → T7:ACTIVE (explicit) → non-locking V5 → INSERT
```

`create_offer()` holds T7:ACTIVE and then executes the non-locking V5 read. The V5 read is a plain SELECT — it acquires NO lock on the PENDING row. Therefore:
- `create_offer()` holds T7:ACTIVE but does NOT wait for T7:PENDING.
- `_accept_inner()` holds T7:PENDING and waits for T7:ACTIVE.
- No cycle. **No deadlock.**

What actually happens:
1. Txn B (`create_offer()`) holds T7:A1 FOR UPDATE; performs non-locking V5 read; sees existing legacy PENDING P1 on the same slot → early 409 → Txn B aborts; releases T7:A1.
2. Txn A (`_accept_inner()` for P1) acquires T7:A1; completes replacement; commits. ✓

The cancel/accept deadlock (T7:ACTIVE → T7:PENDING in `_cancel_inner()`) is unaffected by the fallback and remains caught by 40P01 → 409.

### 3.2 `create_offer()` Phase 7 Lock Order

```
Term FOR SHARE (T5)              ← existing Phase 6 position
Offering FOR SHARE (T6)          ← new Phase 7 V4b
Target-ACTIVE FOR UPDATE (T7)    ← new Phase 7 (only if replacement target)
Non-locking V5 existence read    ← NOT a lock; unique indexes are the gate
INSERT PENDING
```

No T7 lock on any PENDING row.

### 3.3 Per-Operation Lock-Order Table

| Operation | Step 1 | Step 2 | Step 3 | Step 4 | Step 5 |
|-----------|--------|--------|--------|--------|--------|
| `create_offer()` Phase 7 | term FOR SHARE (T5) | offering FOR SHARE (T6)* | target-ACTIVE FOR UPDATE (T7)* | (non-locking read)* | INSERT |
| `_accept_inner()` Phase 7 — catalogue or backfilled | PENDING FOR UPDATE (T7) | term FOR SHARE (T5) | offering FOR SHARE (T6)* | target-ACTIVE FOR UPDATE (T7) via `replaces_assignment_id` | — |
| `_accept_inner()` Phase 7 — legacy fallback | PENDING FOR UPDATE (T7) | term FOR SHARE (T5) | target-ACTIVE FOR UPDATE (T7) via slot | — | — |
| `_cancel_inner()` on ACTIVE | ACTIVE FOR UPDATE (T7) | existing-PENDING FOR UPDATE (T7) | — | — | — |
| `cancel_offering()` | term FOR SHARE (T5) | offering FOR UPDATE (T6) | — | — | — |
| `create_offering()` | course FOR SHARE (T3) | program FOR SHARE (T4) | term FOR SHARE (T5) | INSERT | — |
| `deactivate_course()` | course FOR UPDATE (T3) | — | — | — | — |
| `deactivate_program()` | program FOR UPDATE (T4) | — | — | — | — |
| `add_prerequisite()` | advisory lock (T1) | course-A FOR UPDATE (T3)† | course-B FOR UPDATE (T3)† | CTE check | INSERT |
| `update_course()` | course FOR UPDATE (T3) | — | — | — | — |
| `add_eligible_program()` | course FOR UPDATE (T3) | program FOR SHARE (T4) | — | INSERT | — |
| `remove_eligible_program()` | course FOR UPDATE (T3) | — | — | DELETE | — |

\* Only when applicable.
† In ascending UUID byte-order.

### 3.4 Deadlock Analysis

| Op A | Op B | Shared resources | Deadlock? | Analysis |
|------|------|-----------------|-----------|---------|
| `create_offer()` (T5→T6→T7:target) | `_accept_inner()` Phase 7 — catalogue (T7:P→T5→T6→T7:A) | T5, T6, T7:ACTIVE | **No** | create_offer does NOT lock PENDING; _accept_inner holds PENDING, waits for ACTIVE; create_offer holds ACTIVE but does NOT wait for PENDING → no cycle |
| `create_offer()` (T5→T6→T7:target) | `_accept_inner()` — legacy fallback (T7:P→T5→T7:A via slot) | T5, T7:ACTIVE | **No** | Same reasoning as above; create_offer's V5 is non-locking → no T7:PENDING lock → no cycle (§3.1c) |
| `create_offer()` (T5→T6→T7:target) | `cancel_offering()` (T5→T6) | T5 (SHARE compat.), T6 | No | Both follow T5→T6; T6 conflict resolved by one waiting |
| `_accept_inner()` (T7:P→T5→T6→T7:A) | `cancel_offering()` (T5→T6) | T5, T6 | No | accept holds T7:PENDING (no T6 conflict); T5/T6 FOR SHARE compatible; T6 FOR UPDATE in cancel waits |
| `_cancel_inner()` on ACTIVE (T7:A→T7:P) | `_accept_inner()` (T7:P→T5→T6→T7:A) | T7:ACTIVE, T7:PENDING | **Yes** | cancel holds T7:ACTIVE, tries T7:PENDING; accept holds T7:PENDING, tries T7:ACTIVE → cycle → 40P01 → 409 |
| `create_offering()` (T3→T4→T5) | `deactivate_course()` (T3) | T3 | No | create_offering SHARE; deactivate FOR UPDATE; deactivate waits |
| `create_offering()` (T3→T4→T5) | `deactivate_program()` (T4) | T4 | No | create_offering SHARE; deactivate FOR UPDATE; deactivate waits |
| `add_prerequisite()` (T1→T3[A]→T3[B]) | `add_prerequisite()` (T1→T3[B]→T3[A]) | T1, T3 | No | T1 advisory lock is exclusive |
| `create_offer()` (T5→T6→T7:target) | `deactivate_course()` (T3) | — | No | Different tiers |

> **VERIFIED** — The cancel/accept deadlock is documented at `backend/app/modules/teaching/service.py` lines 518–521.

### 3.5 Concurrent `create_offer()` vs `_accept_inner()` Race (Legacy Fallback Variant)

**Setup**: ACTIVE A1 at slot S in term T. Legacy Phase 6 PENDING P1 (`replaces_assignment_id = NULL`, `course_offering_id = NULL`) targeting same slot.

1. Txn A (`_accept_inner()` for P1): acquires T7:P1 FOR UPDATE, T5:term FOR SHARE.
2. Txn A: waits for T7:A1 (slot-based lookup).
3. Txn B (`create_offer()` Phase 7, `replaces_assignment_id = A1.id`): acquires T5 (compat.), T6 (N/A for legacy), T7:A1 FOR UPDATE.
4. Txn B: validates A1.status == 'ACTIVE' ✓; performs non-locking V5 read; finds P1 (PENDING_OFFER on same slot) → early 409.
5. Txn B aborts; releases T7:A1.
6. Txn A acquires T7:A1; executes legacy-fallback replacement; commits. ✓

No deadlock. ✓

### 3.6 UniqueViolation and Deadlock Handling at the Service Level

| PostgreSQL error | Code | Service response |
|-----------------|------|-----------------|
| `UniqueViolation` on any `uq_ta_*` index | 23505 | HTTP 409 "Conflict: teaching assignment slot or replacement target already occupied." |
| `UniqueViolation` on `uq_co_scheduled_course_section_term` | 23505 | HTTP 409 "A SCHEDULED offering already exists for this course/section/term." |
| `UniqueViolation` on `uq_courses_dept_name_lower` or `uq_courses_code_lower` | 23505 | HTTP 409 "Course name or code already exists." |
| Deadlock (`DeadlockDetected`) | 40P01 | HTTP 409 "Concurrent operation conflict; please retry." |

### 3.7 `uq_ta_pending_replaces_assignment` Correctness Across All Transitions

This index applies: `WHERE status = 'PENDING_OFFER' AND replaces_assignment_id IS NOT NULL`.

| TA transition | Index effect |
|---------------|-------------|
| INSERT PENDING with `replaces_assignment_id = X` | Index entry added; second INSERT for same X fails → 409 |
| PENDING → ACTIVE (accepted) | Row leaves PENDING_OFFER → index entry removed; `replaces_assignment_id` retained as historical record |
| PENDING → DECLINED | Index entry removed; a new PENDING targeting the same ACTIVE can be created |
| PENDING → CANCELLED | Same as DECLINED |
| ACTIVE → REPLACED (target TA) | ACTIVE row not in this index; unaffected |

---

## 4. Transaction Protocols

### 4.1 `create_course()`

```
1. Gate: COURSE_CREATE (router)
   dept_scope.user_has_department_permission(actor.id, dept_id,
       PermissionCode.COURSE_CREATE.value)   ← 3 args required
2. Normalize: name.strip(), code.strip().upper(); validate non-blank
3. Validate credit_hours in [1, 9] (IC-14 proposed default)
4. INSERT; flush → UniqueViolation → 409
5. Audit COURSE_CREATED
6. Commit
```

> **VERIFIED** — 3-arg signature: `backend/app/modules/auth/department_scope.py`

### 4.2 `update_course()` — With Mutability Rules

```
1. Gate: COURSE_UPDATE + dept scope (3-arg)
2. course = repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. Build diff; apply mutability rules (see table below)
4. Normalize + validate; apply changes; flush → IntegrityError → 409
5. Audit COURSE_UPDATED with diff payload
6. Commit
```

#### Course Field Mutability Rules

| Field | Mutable after offerings exist? | Rule |
|-------|-------------------------------|------|
| `name` | Yes | Snapshots on existing offerings unchanged. Future offerings use new name. |
| `code` | Yes | Same as name. |
| `credit_hours` | **No** | Immutable after the first offering of any status is created. Service raises 422. Check: `SELECT 1 FROM course_offerings WHERE course_id = :id LIMIT 1`. |
| `description` | Yes | Not in offering snapshot; freely mutable. |
| `is_active` | Via `deactivate_course()` only | Not a field in `update_course()`. |

**Snapshot preservation guarantee**: Neither `update_course()` nor any other route updates snapshot columns on existing offerings.

### 4.3 `deactivate_course()`

```
1. Gate: COURSE_UPDATE + dept scope
2. course = repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. if not course.is_active: raise 409 "already inactive"
4. course.is_active = False; flush
5. Audit COURSE_DEACTIVATED; Commit
```

**No SCHEDULED-offering gate.**

### 4.4 `add_prerequisite()`

```
1. Gate: COURSE_UPDATE + dept scope for course_id's department only
2. pg_advisory_xact_lock(1)              ← T1 exclusive
3. Lock both courses in ascending UUID byte-order (T3 FOR UPDATE each)
   Validate: both exist and are active (VP1)
4. Run corrected cycle-detection CTE (§5.1)
5. INSERT; UniqueViolation → 409 "already exists"
6. Audit COURSE_PREREQUISITE_ADDED
7. Commit
```

### 4.5 `remove_prerequisite()`

```
1. Gate: COURSE_UPDATE + dept scope for course_id's department only
2. pg_advisory_xact_lock(1)
3. Lock both courses in ascending UUID order (T3 FOR UPDATE)
4. DELETE; 0 rows → 404
5. Audit COURSE_PREREQUISITE_REMOVED; Commit
```

### 4.6 `add_eligible_program()`

```
1. Gate: COURSE_UPDATE + dept scope (course's dept)
2. course = course_repo.get_for_update(course_id)   ← T3 FOR UPDATE; Validate: active
3. program = program_repo.get_for_share(program_id)   ← T4 FOR SHARE; Validate: active
4. INSERT; UniqueViolation → 409
5. Audit COURSE_ELIGIBLE_PROGRAM_ADDED; Commit
```

### 4.7 `remove_eligible_program()` — Policy: Option B

```
1. Gate: COURSE_UPDATE + dept scope (course's dept)
2. course = course_repo.get_for_update(course_id)   ← T3 FOR UPDATE
3. DELETE; 0 rows → 404
4. Audit COURSE_ELIGIBLE_PROGRAM_REMOVED; Commit
```

**Policy: Removal allowed; existing offerings are unaffected historical records. Future `create_offering()` for the removed program fails at step 5.**

### 4.8 `create_offering()`

```
1. Gate: COURSE_CREATE_OFFERING + dept_scope (3-arg for course's dept)
2. course = course_repo.get_for_share(course_id)   ← T3 FOR SHARE; Validate: active
3. program = program_repo.get_for_share(program_id)   ← T4 FOR SHARE; Validate: active
4. term = term_repo.get_for_share(term_id)   ← T5 FOR SHARE; Validate: UPCOMING or ACTIVE
5. Validate: (course_id, program_id) exists in course_eligible_programs
6. Build snapshot from locked course row
7. INSERT course_offerings with status='SCHEDULED'
8. Flush → IntegrityError on uq_co_scheduled_course_section_term → 409
9. Audit OFFERING_CREATED; Commit
```

### 4.9 `cancel_offering()`

```
1. Gate: COURSE_CREATE_OFFERING + dept scope
2. term = term_repo.get_for_share(term_id)   ← T5 FOR SHARE
   Validate: term.status NOT IN {COMPLETED, ARCHIVED}
3. offering = offering_repo.get_for_update(offering_id)   ← T6 FOR UPDATE
   Validate: offering.status == 'SCHEDULED' (else 409)
4. SELECT COUNT(*) active TAs for offering → if > 0: raise 409
5. SELECT COUNT(*) pending TAs for offering → if > 0: raise 409
6. offering.status = 'CANCELLED'; flush
7. Audit OFFERING_CANCELLED; Commit
```

**accept_inner offering race prevention** (PROPOSED Phase 7 addition to `_accept_inner()`):
```python
if pending.course_offering_id is not None:
    offering = offering_repo.get_for_share(pending.course_offering_id)   # T6 FOR SHARE
    if offering is None or offering.status != 'SCHEDULED':
        raise TeachingConflictError("offering has been cancelled")
```

### 4.10 M2 Migration: Upgrade Preflights and Legacy PENDING Backfill (R13 Update)

> **ROOT CAUSE** — Phase 6 `create_offer()` (`service.py` lines 184–193) does not set `replaces_assignment_id` at PENDING creation. The field is set only in `_accept_inner()` line 307 upon acceptance. All Phase 6 PENDING offers will have `replaces_assignment_id = NULL` when the Phase 7 M2 migration is applied.

**Combined approach (Option A primary + Option B safety net):**

#### M2 Migration Execution Order (R12: Steps 5 and 6 corrected; R13: Unchanged)

```
Step 1: Upgrade preflight checks A and B  ← BEFORE any DDL; uses only Phase 6 columns
Step 2: CREATE TABLE course_offerings
Step 3: ALTER TABLE teaching_assignments ADD COLUMN course_offering_id  ← column now exists
Step 4: Legacy PENDING backfill UPDATE  ← AFTER ADD COLUMN; course_offering_id IS NULL is valid here
Step 5: DROP original Phase 6 name-based indexes
         DROP INDEX uq_ta_active_section_term_subject;   ← frees the name for Step 6
         DROP INDEX uq_ta_pending_section_term_subject;  ← frees the name for Step 6
Step 6: CREATE all new Phase 7 TA indexes
         CREATE UNIQUE INDEX uq_ta_active_offering ...
         CREATE UNIQUE INDEX uq_ta_pending_offering ...
         CREATE UNIQUE INDEX uq_ta_pending_replaces_assignment ...
         CREATE UNIQUE INDEX uq_ta_active_section_term_subject ... (narrowed, WHERE IS NULL)
         CREATE UNIQUE INDEX uq_ta_pending_section_term_subject ... (narrowed, WHERE IS NULL)
```

**Why Steps 5 and 6 must be in this order**: PostgreSQL does not allow two indexes with the same name in the same schema. At Step 6, `uq_ta_active_section_term_subject` and `uq_ta_pending_section_term_subject` are created with their Phase 7 narrowed predicates. These names already belong to the original Phase 6 indexes. Attempting to CREATE before DROP raises `ERROR: relation "uq_ta_active_section_term_subject" already exists` and aborts the migration. Dropping first (Step 5) frees both names before Step 6 creates the new versions.

**Backfill precedes index drop**: The backfill (Step 4) runs before the Phase 6 indexes are dropped (Step 5). The Phase 6 `uq_ta_active_section_term_subject` index is therefore still in place when the backfill runs, maintaining its uniqueness guarantee during the backfill UPDATE.

#### Transaction Safety (R12: Added; R13: Corrected)

All six steps execute within a single Alembic migration transaction.

**PostgreSQL transactional DDL**: PostgreSQL fully supports transactional DDL. `CREATE TABLE`, `ALTER TABLE ADD COLUMN`, `DROP INDEX`, `CREATE INDEX`, and `UPDATE` (DML) are all transactional — they can be rolled back if the transaction is aborted. This is a PostgreSQL-specific guarantee; it does not apply to all databases.

**Alembic transaction wrapping (R13: Corrected)**:

> **VERIFIED** — `backend/migrations/env.py`, `run_migrations_online()` lines 69–77:
> ```python
> context.configure(
>     connection=connection,
>     target_metadata=target_metadata,
>     compare_type=True,
> )
> with context.begin_transaction():
>     context.run_migrations()
> ```
> `context.configure()` does NOT include `transaction_per_migration`. Alembic's default for this parameter is `False`.

The project does NOT set `transaction_per_migration`. R12's claim that "Alembic's default configuration (`transaction_per_migration = True` in `env.py`)" was wrong on two counts: the parameter does not appear in `env.py`, and Alembic's default is `False` not `True`.

The actual transaction boundary is established by the explicit `with context.begin_transaction(): context.run_migrations()` block in `env.py`. With `transaction_per_migration=False` (the default), all migrations that run within a single `alembic upgrade` command share this outer transaction. When M2 runs alone (after M1 has already been applied to the database), all six M2 steps execute inside that one transaction — atomicity holds. When M2 runs alongside M1 in the same `alembic upgrade` command (e.g., on a fresh deployment), both M1 and M2 share the same transaction; a failure in M2 also rolls back M1.

**Implementation requirement**: The M2 migration file (`f5a6b7c8d9e0`) must not contain any operation that bypasses the outer transaction boundary — specifically, no explicit `COMMIT`, `BEGIN`, or `ROLLBACK` SQL, and no CONCURRENTLY index operations (see constraint below).

**Atomicity guarantees**:
- If Step 1 (preflight) raises `MigrationError` → transaction aborted → no DDL executed → database unchanged.
- If Step 6 (CREATE new indexes) fails (e.g., a uniqueness violation during index build) → transaction rolled back → Phase 6 indexes dropped at Step 5 are restored → database returned to original state.
- The window between Step 5 (DROP Phase 6 indexes) and Step 6 (CREATE Phase 7 indexes) is entirely within the transaction. No other connection can observe a state where both old indexes are absent and new ones are absent, because other connections cannot see uncommitted changes.

**Constraint — no CONCURRENTLY index operations**: `CREATE INDEX CONCURRENTLY` and `DROP INDEX CONCURRENTLY` **cannot** run inside a PostgreSQL transaction block (PostgreSQL raises `ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block`). The M2 migration must use standard (non-concurrent) `CREATE INDEX` and `DROP INDEX` to maintain the transactional safety guarantee.

**Table lock behavior during M2 migration (R13: Corrected)**:

> R12 incorrectly stated "standard index creation acquires an `AccessExclusiveLock` on the table during index build." The correct lock mode for ordinary `CREATE INDEX` is **ShareLock**. `AccessExclusiveLock` applies to `DROP INDEX` and `ALTER TABLE ADD COLUMN`.

Standard DDL and DML operations in this migration acquire the following locks on `teaching_assignments`:

| Step | Operation | PostgreSQL lock mode | Concurrent reads | Concurrent writes |
|------|-----------|---------------------|-----------------|------------------|
| 3 | `ALTER TABLE ADD COLUMN` (nullable, no default) | AccessExclusiveLock (brief — metadata-only change, O(1) in PostgreSQL 11+) | Blocked briefly | Blocked briefly |
| 4 | `UPDATE` backfill (DML) | RowExclusiveLock on matching rows | Allowed | Allowed on non-matching rows |
| 5 | `DROP INDEX` (×2) | AccessExclusiveLock | Blocked | Blocked |
| 6 | `CREATE INDEX` (×5) | ShareLock per index build | **Allowed** | Blocked for duration of each build |

**Lock mode reference**:
- **AccessExclusiveLock**: blocks all concurrent reads and writes. Held for the full duration of the operation.
- **ShareLock**: blocks concurrent writes but allows concurrent reads. Held for the full duration of `CREATE INDEX` builds.
- **RowExclusiveLock**: held by DML (`UPDATE`) on matched rows only; non-matching rows are unaffected.

**Maintenance window**: The migration requires a deployment window for tables with active write traffic:
- Step 3 (ADD COLUMN) holds AccessExclusiveLock but is a metadata-only change (O(1)) — the AccessExclusive window is very brief in PostgreSQL 11+.
- Step 5 (DROP INDEX × 2) holds AccessExclusiveLock for each drop — all connections are blocked while each Phase 6 index is removed.
- Step 6 (CREATE INDEX × 5) holds ShareLock per index build — reads proceed but writes are blocked for the entire duration of each index build on a large `teaching_assignments` table.
- Because all steps run inside one transaction, locks held at Steps 3 and 5 are released only when the transaction commits or rolls back (not mid-migration). Plan accordingly.

#### Upgrade Preflight Checks (R10: Added; R11: Check A corrected; R12–R13: Unchanged)

> These two checks run at **Step 1**, before any DDL is executed. At this point `course_offering_id` does NOT exist on `teaching_assignments`. Only columns present in the Phase 6 schema are referenced.

```sql
-- Preflight Check A: No duplicate ACTIVE slot identities.
-- Before ADD COLUMN, every row in teaching_assignments is a legacy row —
-- course_offering_id does not exist yet. The WHERE clause must reference only
-- Phase 6 schema columns: status, section_id, term_id, subject_name.
-- Phase 6's uq_ta_active_section_term_subject should prevent duplicates, but
-- we verify explicitly because the backfill scalar subquery (no LIMIT 1) will
-- raise "ERROR: more than one row returned by a subquery used as an expression"
-- if this invariant is violated. The preflight catches the violation first so
-- the migration fails with a clear MigrationError before any DDL is executed.
SELECT section_id, term_id, lower(btrim(subject_name)) AS slot, COUNT(*) AS n
FROM teaching_assignments
WHERE status = 'ACTIVE'
GROUP BY section_id, term_id, lower(btrim(subject_name))
HAVING COUNT(*) > 1;
-- rows exist → MigrationError("Duplicate ACTIVE slot identities found; ...")

-- Preflight Check B: No duplicate PENDING_OFFER slot identities.
-- Verifies uq_ta_pending_section_term_subject invariant before narrowing it.
-- References only Phase 6 schema columns.
SELECT section_id, term_id, lower(btrim(subject_name)) AS slot, COUNT(*) AS n
FROM teaching_assignments
WHERE status = 'PENDING_OFFER'
GROUP BY section_id, term_id, lower(btrim(subject_name))
HAVING COUNT(*) > 1;
-- rows exist → MigrationError("Duplicate PENDING_OFFER slot identities found; ...")
```

> **Column validity note**: Neither Check A nor Check B references `course_offering_id`. Both are valid at Step 1 of the execution order above.
>
> These upgrade preflight checks (A, B) are distinct from the downgrade preflight checks (1–5) in §17.1. See §17.1 for the downgrade checks.

#### Option A: Migration Backfill (Primary)

The backfill runs at **Step 4** — AFTER `ADD COLUMN course_offering_id` (all existing rows now have `course_offering_id = NULL`) and BEFORE dropping the Phase 6 indexes at Step 5. The `course_offering_id IS NULL` filters in the backfill SQL are valid at this point because the column exists and all legacy rows carry NULL. The Phase 6 `uq_ta_active_section_term_subject` index remains in place during the backfill.

```sql
-- BACKFILL: Populate replaces_assignment_id for existing Phase 6 PENDING offers
-- that have a matching ACTIVE assignment on the same slot.
--
-- Execution point: Step 4 (after ADD COLUMN, before DROP Phase 6 indexes).
-- course_offering_id IS NULL is valid here — the column was just added with
-- NULL as the default for all existing rows.
--
-- Safety invariants (all VERIFIED from Phase 6 schema; also checked by upgrade
-- preflights A and B above):
-- • uq_ta_active_section_term_subject: at most one ACTIVE per slot.
--   The correlated scalar subquery has no LIMIT — if more than one ACTIVE row
--   matched, PostgreSQL raises "ERROR: more than one row returned by a subquery
--   used as an expression", aborting the transaction. Preflight Check A catches
--   this case first so the migration fails with a clear MigrationError.
-- • uq_ta_pending_section_term_subject: at most one PENDING per slot.
--   Each PENDING maps to at most one ACTIVE → no duplicate replaces_assignment_id
--   values → uq_ta_pending_replaces_assignment can be created cleanly after.
-- • edit_offer() (service.py line 865) allows editing PENDING.subject_name only
--   if the target slot has no ACTIVE → backfill subject_name match is reliable.
-- • ACTIVE assignments cannot have their subject_name changed (edit_offer
--   rejects status != 'PENDING_OFFER').
--
UPDATE teaching_assignments pa
SET replaces_assignment_id = (
    SELECT aa.id
    FROM teaching_assignments aa
    WHERE aa.section_id      = pa.section_id
      AND aa.term_id         = pa.term_id
      AND lower(btrim(aa.subject_name)) = lower(btrim(pa.subject_name))
      AND aa.status          = 'ACTIVE'
      AND aa.course_offering_id IS NULL
    -- No LIMIT 1: intentional. The scalar subquery must return exactly 0 or 1
    -- rows. If the Phase 6 unique index was violated and 2+ ACTIVEs exist on
    -- the same slot, PostgreSQL raises an error and the migration fails safely.
    -- Preflight Check A catches this before the backfill runs.
)
WHERE pa.status               = 'PENDING_OFFER'
  AND pa.course_offering_id   IS NULL
  AND pa.replaces_assignment_id IS NULL
  AND EXISTS (
    SELECT 1
    FROM teaching_assignments aa
    WHERE aa.section_id      = pa.section_id
      AND aa.term_id         = pa.term_id
      AND lower(btrim(aa.subject_name)) = lower(btrim(pa.subject_name))
      AND aa.status          = 'ACTIVE'
      AND aa.course_offering_id IS NULL
  );
```

**After the backfill runs:**
- Legacy PENDING offers that ARE replacements → `replaces_assignment_id` set to the target ACTIVE's id.
- Legacy PENDING offers that are FRESH (no matching ACTIVE) → `replaces_assignment_id` remains NULL.
- Phase 7 `_accept_inner()` works correctly for both cases.

#### Option B: `_accept_inner()` Fallback (Safety Net)

The Phase 7 `_accept_inner()` includes a defensive fallback for legacy records that survive without a backfilled `replaces_assignment_id`. The fallback replicates Phase 6 behavior — it replaces whatever ACTIVE assignment is currently on the slot (see §7.8).

```python
if pending.replaces_assignment_id is not None:
    # Phase 7 path: target was recorded at PENDING creation
    active = repository.get_for_update(pending.replaces_assignment_id)   # T7
    if active is None or active.status != 'ACTIVE':
        raise TeachingConflictError(
            "The target assignment is no longer ACTIVE."
        )
elif pending.course_offering_id is None:
    # Legacy Phase 6 fallback: slot-based lookup
    active = repository.get_active_for_slot(
        pending.section_id, pending.term_id, pending.subject_name
    )   # T7 FOR UPDATE; returns None if no ACTIVE on slot → simple accept
else:
    active = None
```

The fallback is deadlock-free (§3.1c). It never fires for catalogue offers.

**Deployment ordering note**: The M2 migration MUST be applied before the Phase 7 service binary is started.

---

## 5. Prerequisite Cycle Detection — Corrected CTE

### 5.1 Corrected SQL (R8: Path Guard; R9–R13: Unchanged)

For proposed relationship: **A** (`course_id`) requires **B** (`prerequisite_id`). Cycle check: does B's existing prerequisite chain already (transitively) require A?

```sql
WITH RECURSIVE prereqs_of_b(node_id, path, depth) AS (
    SELECT
        cp.prerequisite_id,
        ARRAY[cp.prerequisite_id],
        1
    FROM course_prerequisites cp
    WHERE cp.course_id = :proposed_prereq_id   -- start from B

    UNION ALL

    SELECT
        cp.prerequisite_id,
        pb.path || cp.prerequisite_id,
        pb.depth + 1
    FROM course_prerequisites cp
    JOIN prereqs_of_b pb ON pb.node_id = cp.course_id
    WHERE pb.depth < :depth_limit
      AND NOT (cp.prerequisite_id = ANY(pb.path))
)
SELECT
    EXISTS(
        SELECT 1 FROM prereqs_of_b
        WHERE node_id = :proposed_course_id
    ) AS cycle_found,

    EXISTS(
        SELECT 1
        FROM prereqs_of_b pb
        JOIN course_prerequisites cp ON cp.course_id = pb.node_id
        WHERE pb.depth = :depth_limit
          AND NOT (cp.prerequisite_id = ANY(pb.path))
    ) AS depth_limit_reached;
```

### 5.2 Path Guard Rationale

Without `AND NOT (cp.prerequisite_id = ANY(pb.path))` on the depth-limit check, a node at depth 50 whose only outgoing edges point back to already-visited nodes would falsely trigger `depth_limit_reached = TRUE`. With the guard, only genuinely unexplored edges count.

### 5.3 Service Logic

```python
if cycle_found:
    raise PrerequisiteGraphError("cycle detected", status=409)
if depth_limit_reached:
    raise PrerequisiteGraphError("depth limit reached; cycle cannot be ruled out", status=409)
```

**An incomplete traversal is never interpreted as proof of no cycle.**

### 5.4 Boundary-Condition Examples (depth_limit = 50)

| Case | Conditions | `cycle_found` | `depth_limit_reached` | Decision |
|------|-----------|--------------|----------------------|---------|
| Graph ends exactly at depth 50, N₅₀ has no outgoing edges | No edges from N₅₀ | FALSE | FALSE | Allow ✓ |
| N₅₀ has only back-edges (N₁₅, N₃₀ already in path) | Edges N₅₀→N₁₅, N₅₀→N₃₀ | FALSE | FALSE (path guard excludes) | Allow ✓ |
| N₅₀ has a genuinely unexplored edge to N₅₁ | Edge N₅₀→N₅₁, N₅₁ not in path | FALSE | TRUE | Reject ✓ |
| Cycle found before depth 50 | A reached at depth 15 | TRUE | — | Reject ✓ |
| Truncated; cycle unknown | N₅₀→N₅₁ (not in path); A not found | FALSE | TRUE | Reject ✓ |

---

## 6. Cross-Department Prerequisite Authorization

### 6.1 Authorization Scope

| Actor | Can add `A requires B` (B ∈ Dept B)? | Rationale |
|-------|-------------------------------------|-----------|
| MAIN_ADMIN | Yes | Global authority |
| HOD of Dept A | Yes (IC-17 proposed — PENDING CONFIRMATION) | Modifying their own course's curriculum |
| HOD of Dept B | No | Not modifying their own course |
| DEPARTMENT_STAFF | Per COURSE_UPDATE delegation in Dept A | Same scope as HOD of Dept A |

**Authorization gate**: `COURSE_UPDATE + dept_scope check for course_id's department only`.

### 6.2 Removal Authorization

Scoped to `course_id`'s department. HOD of Dept A can remove; HOD of Dept B cannot. MAIN_ADMIN can remove any.

### 6.3 Dept B Changes Its Course After the Relationship Exists

| Dept B action | Effect |
|--------------|--------|
| `update_course()` on B | Relationship unchanged; Phase 8 checker uses `official_results` |
| `deactivate_course()` on B | Relationship unchanged; IC-13: inactive prereq → enrollment rejected unless B was completed before deactivation |
| Dept B HOD attempting to remove `A requires B` | Rejected: no COURSE_UPDATE authority for Dept A's course |

---

## 7. Teaching Assignment Replacement — Validation Rules

### 7.1 Source Evidence

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `create_offer()` lines 184–228:
> `replaces_assignment_id` is NOT set at PENDING creation in Phase 6.

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `_accept_inner()` line 307:
> `pending.replaces_assignment_id = active.id` — set DURING acceptance in Phase 6.

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `_accept_inner()` lines 290–293:
> ```python
> active = self.repository.get_active_for_slot(
>     pending.section_id, pending.term_id, pending.subject_name
> )
> ```
> Phase 6 replacement target is whatever ACTIVE row occupies the slot at acceptance time. No original target ID is recorded or consulted.

> **VERIFIED** — `backend/app/modules/teaching/service.py`, `edit_offer()` lines 864–865:
> Only PENDING_OFFER assignments may be edited. ACTIVE assignments cannot have their `subject_name` changed.

> **VERIFIED** — `backend/app/modules/teaching/repository.py`, `get_active_for_slot()` lines 55–68:
> No `course_offering_id` filter. Correct for Phase 6.

> **VERIFIED** — `backend/app/modules/teaching/models.py` line 54:
> `replaces_assignment_id: Mapped[uuid.UUID | None]` — `nullable=True`.

### 7.2 `replaces_assignment_id` State Lifecycle (Phase 7)

| Transition | `replaces_assignment_id` on the transitioning row |
|-----------|--------------------------------------------------|
| PENDING created by Phase 7 `create_offer()` | Set to target-ACTIVE.id (or NULL if fresh offer) |
| PENDING created by Phase 6 `create_offer()` (pre-M2) | NULL at creation; backfill populates it; fallback handles residuals |
| PENDING → ACTIVE (accepted via Phase 7 path or legacy fallback) | Retained as-is; for the legacy fallback, set to the ACTIVE's id before commit |
| PENDING → DECLINED | Retained; `uq_ta_pending_replaces_assignment` index entry removed |
| PENDING → CANCELLED | Same as DECLINED |
| ACTIVE → REPLACED (target TA) | ACTIVE row unmodified; irrelevant to this transition |

### 7.3 Validation Rule Structure

Replacement validation proceeds in three layers:

**Layer 1 — Slot Identity** (all replacement scenarios):
- **TAR1**: Target must exist and status == 'ACTIVE'. If not: 422.
- **TAR2a**: `target.section_id == new_offer.section_id`. If not: 422.
- **TAR2b**: `target.term_id == new_offer.term_id`. If not: 422.

**Layer 2 — Course Identity** (depends on category):
- **TAR3** (L→L): `lower(btrim(target.subject_name)) == lower(btrim(new_offer.subject_name))`. If not: 422.
- **TAR4** (C→C): `target.course_offering_id == new_offer.course_offering_id`. If not: 422.
- **TAR5** (L→C): `lower(btrim(target.subject_name)) == lower(btrim(offering.course_name_snapshot))`. If not: 422.
- **TAR6** (C→L): `lower(btrim(active_offering.course_name_snapshot)) == lower(btrim(new_offer.subject_name))`. If not: 422.

**Layer 3 — Replacement Uniqueness**:
- **TAR7**: `uq_ta_pending_replaces_assignment` — at most one PENDING per ACTIVE target → 409.

### 7.4 Course Identity by Scenario

(Unchanged from R8 — see §7.3 for TAR5/TAR6 requiring IC-12 confirmation.)

### 7.5 Modified `create_offer()` Phase 7 Summary

```
New optional parameter: replaces_assignment_id: uuid.UUID | None

1. Validate instructor, section  (Phase 6 V1–V3)
2. term = get_term_for_share(term_id)   ← T5 FOR SHARE
3. If course_offering_id supplied:
   offering = get_offering_for_share(...)  ← T6 FOR SHARE; Validate SCHEDULED (V4b)
4. Determine replacement target:
   If replaces_assignment_id supplied: get_for_update(target_id)  ← T7; Validate TAR1–TAR6
   Else auto-detect: get_active_for_offering() or get_active_for_slot_legacy()  ← T7
5. V5 — NON-LOCKING existence check; unique indexes are the final gate
6. INSERT PENDING with replaces_assignment_id = new_replaces_id
7. Flush → catch IntegrityError → 409; Notify, Audit, Commit
```

### 7.6 Modified `_accept_inner()` Phase 7 Summary (R9; R10–R13: unchanged)

```
1. pending = get_for_update(assignment_id)   ← T7 FOR UPDATE
   Validate: status == 'PENDING_OFFER', actor == pending.instructor_id

2. term = get_term_for_share(pending.term_id)   ← T5 FOR SHARE
   Validate: term.status in {UPCOMING, ACTIVE}

3. If pending.course_offering_id is not None:   ← T6 FOR SHARE
   offering = offering_repo.get_for_share(pending.course_offering_id)
   Validate: offering exists and status == 'SCHEDULED'

4. Determine target ACTIVE:
   If pending.replaces_assignment_id is not None:
     ← Phase 7 path: use pre-recorded target (exact ID lookup)
     active = get_for_update(pending.replaces_assignment_id)   ← T7
     if active is None or active.status != 'ACTIVE':
       raise TeachingConflictError("target no longer ACTIVE")
   Elif pending.course_offering_id is None:
     ← Legacy Phase 6 fallback: slot-based lookup (Phase 6 semantics)
     active = get_active_for_slot(section_id, term_id, subject_name)   ← T7 FOR UPDATE
     ← Returns whatever ACTIVE is currently on the slot; this may differ from
     ← the ACTIVE that was present when the PENDING was originally created.
     ← Returns None if no ACTIVE is on the slot (simple accept path).
     ← See §7.8 for the Phase 7 vs fallback distinction.
   Else:
     ← Catalogue fresh offer; no prior ACTIVE
     active = None

5. If active is not None:
   ← Replacement path
   active.status = 'REPLACED'; flush
   pending.status = 'ACTIVE'; pending.responded_at = now
   pending.replaces_assignment_id = active.id   ← set for legacy fallback case
   flush
   Notify old instructor, Notify HOD, Audit REPLACED + ACCEPTED; Commit

6. If active is None:
   ← Simple accept
   pending.status = 'ACTIVE'; pending.responded_at = now
   flush; Notify HOD, Audit ACCEPTED; Commit
```

**Key invariant preserved**: `pending.replaces_assignment_id` is always set to `active.id` before commit, whether via the Phase 7 pre-recorded path or the legacy fallback path.

### 7.7 Concurrency: Two Simultaneous Offers Targeting the Same ACTIVE

**Lock-based serialization**: Both T1 and T2 try `get_for_update(ACTIVE.id)` (T7 FOR UPDATE). Only one succeeds; the other waits.

**After T1 commits with P1**: T2 acquires T7:ACTIVE, finds status == 'ACTIVE'. Proceeds to INSERT P2. `uq_ta_pending_replaces_assignment` sees P1 (PENDING_OFFER) → UniqueViolation → T2 fails with 409.

### 7.8 Phase 7 Recorded Target vs Legacy Slot-Based Fallback (R10; unchanged R11–R13)

| Characteristic | Phase 7 recorded target | Legacy Phase 6 fallback |
|----------------|------------------------|------------------------|
| Target recorded | At PENDING creation (`create_offer()`) | Never (Phase 6 design) |
| Acceptance lookup | By `replaces_assignment_id` (exact UUID) | By `(section_id, term_id, subject_name)` slot |
| If original target no longer ACTIVE (was itself replaced) | 409 "target no longer ACTIVE" | Finds the NEW ACTIVE on the slot; replaces it. Or simple accept if none. |
| If original target was cancelled | 409 "target no longer ACTIVE" | Returns None → simple accept (no ACTIVE on slot) |
| Determinism at acceptance | The specific ACTIVE that was locked at PENDING creation | The current ACTIVE on the slot at acceptance time |
| Phase 6 parity | No | Yes — identical semantics |
| Applies to | All Phase 7 TAs where `replaces_assignment_id IS NOT NULL` | Residual legacy PENDINGs where both `replaces_assignment_id IS NULL` and `course_offering_id IS NULL` |

**Practical implication of the fallback**: When a legacy PENDING P was created to replace ACTIVE A1, and A1 was subsequently replaced by A2 before P is accepted, the Phase 6 fallback returns A2. The acceptance replaces A2 with P. This is the documented Phase 6 behavior.

**The unique-index argument**: After the fallback returns A4 and the replacement path runs (`A4.status = 'REPLACED'`; `pending.status = 'ACTIVE'`), the `uq_ta_active_section_term_subject` index sees no conflict because A4 is no longer ACTIVE. The index is never violated by this transition.

---

## 8. Student Placement Resolution

### 8.1 Authoritative Source

> **VERIFIED** — `backend/app/modules/students/router.py`, `get_section_instructors()` lines 661–737.

The existing §20 placement-resolution SQL:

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

### 8.2 Application in Phase 7 Offering Visibility

The Phase 7 `GET /course-offerings` endpoint for STUDENT role uses the §20 SQL verbatim (adapted for SQLAlchemy `text()`). When a `term_id` query parameter is provided, it is used directly. If not, the system finds the most recently ACTIVE or UPCOMING term. If no applicable section is found, the endpoint returns an empty list.

**Do not duplicate this logic.** Extract it as a shared placement-resolution function.

---

## 9. Offering Visibility

### 9.1 New Permissions (PROPOSED — M1)

```python
class PermissionCode(StrEnum):
    COURSE_VIEW_OFFERING   = "course.view_offering"
    COURSE_CREATE_OFFERING = "course.create_offering"
```

Role grants: HOD and INSTRUCTOR get `COURSE_VIEW_OFFERING`. HOD also gets `COURSE_CREATE_OFFERING`. STUDENT gets `COURSE_VIEW_OFFERING` (scoped). ACCOUNTS_STAFF gets neither.

### 9.2 Endpoint Gates

| Endpoint | Gate |
|----------|------|
| `GET /courses` / `GET /courses/{id}` | `COURSE_VIEW` |
| `POST /courses` | `COURSE_CREATE` |
| `PATCH /courses/{id}` / `POST /courses/{id}/deactivate` | `COURSE_UPDATE` |
| `POST/DELETE /courses/{id}/prerequisites/{pid}` | `COURSE_UPDATE` |
| `POST/DELETE /courses/{id}/eligible-programs/{pid}` | `COURSE_UPDATE` |
| `GET /course-offerings` / `GET /course-offerings/{id}` | `COURSE_VIEW_OFFERING` |
| `POST /course-offerings` | `COURSE_CREATE_OFFERING` |
| `POST /course-offerings/{id}/cancel` | `COURSE_CREATE_OFFERING` |

### 9.3 Offering Visibility Per Role

- **MAIN_ADMIN**: All offerings, all statuses.
- **HOD**: Offerings where `course.department_id` IN departments for which actor holds HOD assignment.
- **DEPARTMENT_STAFF** (with delegation): Same filter as HOD.
- **INSTRUCTOR**: Offerings linked to their own TAs where status IN {PENDING_OFFER, ACTIVE, CANCELLED}. DECLINED and REPLACED excluded.
- **STUDENT**: SCHEDULED offerings for their §20-resolved current section, in UPCOMING or ACTIVE terms only.
- **ACCOUNTS_STAFF**: 403.

---

## 10. Prerequisite Checker Protocol

### 10.1 Phase 7: Protocol Definition Only

```python
class PrerequisiteChecker(Protocol):
    def check_prerequisites_met(
        self, course_id: uuid.UUID, student_id: uuid.UUID, *, as_of_term_id: uuid.UUID,
    ) -> "PrerequisiteCheckResult": ...

@dataclass
class PrerequisiteCheckResult:
    met: bool
    missing_prerequisites: list[uuid.UUID] = field(default_factory=list)
```

No production implementation in Phase 7. No always-true stub.

### 10.2 Phase 8 Integration Contract

If prerequisites exist and checker is unregistered → 503. No MAIN_ADMIN override.

### 10.3 Phase 13 Integration Contract

`OfficialResultsPrerequisiteChecker` backed by `official_results` table. Registered at Phase 13 deployment, replacing the 503. A prerequisite is "met" if completed in any term with sequence number strictly less than the enrollment term.

---

## 11. Cancelled Offering Recreation

**Policy: Allowed by design.** The partial unique index `uq_co_scheduled_course_section_term` applies only to SCHEDULED offerings. Recreation creates a new offering with a distinct UUID. Cancelled offerings persist as immutable historical records. Cancellation is terminal; recreation is not reactivation.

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
| VP1 | Prerequisite exists and is active | 422 |
| VP2 | No self-prerequisite | 422 + CHECK |
| VP3 | Cycle detected | 409 |
| VP4 | Depth limit reached with genuinely unexplored edges | 409 |
| VP5 | Duplicate edge | 409 |

### 12.3 Offering (OC)

| ID | Rule | Error |
|----|------|-------|
| OC1–OC4 | Course active; program active; term UPCOMING/ACTIVE; eligible programs | 422 |
| OC5 | One SCHEDULED offering per course/section/term | 409 |
| OC6–OC7 | Cannot cancel CANCELLED offering; cannot cancel for COMPLETED/ARCHIVED term | 409 |
| OC8–OC9 | No ACTIVE / PENDING_OFFER TAs at cancellation | 409 |
| OC10 | `max_students` > 0 when present | CHECK + 422 |

### 12.4 Teaching Assignment Replacement (TAR)

| ID | Layer | Rule | Error |
|----|-------|------|-------|
| TAR1 | Slot identity | Explicit target must exist and status == 'ACTIVE' | 422 |
| TAR2a | Slot identity | `target.section_id == new_offer.section_id` | 422 |
| TAR2b | Slot identity | `target.term_id == new_offer.term_id` | 422 |
| TAR3 | Course identity (L→L) | Normalized subject names must match | 422 |
| TAR4 | Course identity (C→C) | Same `course_offering_id` | 422 |
| TAR5 | Course identity (L→C) | legacy name matches offering snapshot | 422 |
| TAR6 | Course identity (C→L) | offering snapshot matches legacy name | 422 |
| TAR7 | Uniqueness | At most one PENDING per ACTIVE target | 409 |

---

## 13. Audit Events

| Action | Trigger |
|--------|---------|
| `COURSE_CREATED` | `create_course()` |
| `COURSE_UPDATED` | `update_course()` |
| `COURSE_DEACTIVATED` | `deactivate_course()` |
| `COURSE_PREREQUISITE_ADDED` / `_REMOVED` | `add/remove_prerequisite()` |
| `COURSE_ELIGIBLE_PROGRAM_ADDED` / `_REMOVED` | `add/remove_eligible_program()` |
| `OFFERING_CREATED` / `OFFERING_CANCELLED` | `create/cancel_offering()` |

---

## 14. Test Scenarios

### M1 Tests

| Scenario | Expected |
|----------|---------|
| Create course in own dept | 201 |
| Create course in another dept (HOD of wrong dept) | 403 |
| Duplicate name in same dept (case-insensitive) | 409 |
| Duplicate code globally | 409 |
| Blank name | 422 |
| credit_hours = 0 | 422 (VO5) |
| credit_hours = 10 (> IC-14 upper) | 422 (VO5) |
| Update name after offerings exist | 200; existing snapshots unchanged |
| Update code after offerings exist | 200; existing snapshots unchanged |
| Update credit_hours before any offering | 200 |
| Update credit_hours after offering created | 422 (VO7) |
| Update description at any time | 200 |
| Deactivate course with SCHEDULED offering | 200 (offering unchanged) |
| Add self-prerequisite | 422 |
| Prerequisite creates direct cycle | 409 |
| Prerequisite creates transitive cycle | 409 |
| Graph ends exactly at depth 50, no outgoing edges from N₅₀ | 200 |
| N₅₀ has only back-edges (already in path) | 200 |
| N₅₀ has genuinely unexplored outgoing edge | 409 |
| Duplicate prerequisite | 409 |
| Inactive course as prerequisite | 422 (VP1) |
| Cross-department prerequisite (HOD of Dept A adds Dept B course) | 200 (IC-17 proposed) |
| Remove eligible program with SCHEDULED offerings for that program | 200 (Option B) |
| create_offering() after remove_eligible_program() | 422 (OC4) |

### M2 Tests

| Scenario | Expected |
|----------|---------|
| Create offering for active course/program/term | 201 |
| Create offering, concurrent deactivate_course | Exactly one succeeds |
| Duplicate SCHEDULED offering | 409 |
| Create offering after cancellation | 201 (new ID) |
| Cancel offering with ACTIVE TA | 409 |
| Cancel offering with PENDING_OFFER TA | 409 |
| Cancel offering for COMPLETED term | 409 |
| **TAR1**: Explicit target not found | 422 |
| **TAR1**: Explicit target status ≠ 'ACTIVE' | 422 |
| **TAR2a**: Target section_id mismatch | 422 |
| **TAR2b**: Target term_id mismatch | 422 |
| **TAR3**: L→L, same subject name | 200 |
| **TAR3**: L→L, different subject name (explicit) | 422 |
| **TAR4**: C→C, same offering | 200 |
| **TAR4**: C→C, different offering (wrong explicit target) | 422 |
| **TAR5**: L→C, names match (explicit) | 200 |
| **TAR5**: L→C, names do not match (explicit) | 422 |
| **TAR6**: C→L, names match (explicit) | 200 |
| **TAR6**: C→L, names do not match (explicit) | 422 |
| **TAR7**: Two simultaneous offers targeting same ACTIVE | First succeeds; second gets 409 |
| Accept offer on cancelled offering | 409 |
| create_offer vs _accept_inner race (§3.5) | 409 (no deadlock) |
| Snapshot: update course name, verify offering snapshot unchanged | Snapshot preserved |
| credit_hours change with offering existing | 422 (VO7) |
| M2 downgrade with no offerings | Succeeds |
| M2 downgrade with existing offerings | Blocked (MigrationError) |

### Legacy Phase 6 PENDING Backward-Compatibility Tests (R10; unchanged R11–R13)

| ID | Scenario | Expected |
|----|----------|---------|
| **LC-01** | Phase 6 PENDING P1 (`replaces_assignment_id = NULL`) with matching ACTIVE A1 on same slot. M2 migration runs. P1 is accepted. | Upgrade preflight check passes. Backfill sets `P1.replaces_assignment_id = A1.id`. `_accept_inner()` uses Phase 7 path. A1→REPLACED, P1→ACTIVE. ✓ |
| **LC-02** | Phase 6 PENDING P2 (`replaces_assignment_id = NULL`) with NO matching ACTIVE on its slot. M2 migration runs. P2 is accepted. | Upgrade preflight check passes. Backfill leaves `P2.replaces_assignment_id = NULL`. `_accept_inner()` falls back to slot-based lookup; finds no ACTIVE → simple accept. P2→ACTIVE. ✓ |
| **LC-03** | Source data violates `uq_ta_active_section_term_subject`: two ACTIVE rows exist on the same slot when M2 migration runs. | Upgrade preflight check A (§4.10 Step 1) detects the duplicate ACTIVE slot identity and raises MigrationError. No DDL is executed. The data integrity problem must be resolved manually before the migration can proceed. ✓ |
| **LC-04** | Phase 6 PENDING P3 (`replaces_assignment_id = NULL`). The original ACTIVE A3 was CANCELLED before M2. A different ACTIVE A4 is on the same slot when P3 is accepted. | Backfill finds no ACTIVE on the slot (A3.status = 'CANCELLED') → `P3.replaces_assignment_id = NULL`. At acceptance, legacy fallback returns A4. **Replacement path**: A4→REPLACED, P3→ACTIVE, `P3.replaces_assignment_id = A4.id`. Unique index not violated. ✓ Consistent with Phase 6 semantics (§7.8). |
| **LC-04b** | Same as LC-04, but no ACTIVE is on the slot at acceptance time. | Fallback returns None → simple accept. P3→ACTIVE. ✓ |
| **LC-05** | Phase 6 PENDING P4 (`replaces_assignment_id = NULL`) where ACTIVE A4 was REPLACED before acceptance. | **Case A — A4 was REPLACED before M2**: Backfill finds no ACTIVE → `replaces_assignment_id = NULL`. Fallback at acceptance replaces current ACTIVE on slot, or simple accept if none. ✓ **Case B — A4 was REPLACED after M2 backfill set `P4.replaces_assignment_id = A4.id`**: Phase 7 path finds `A4.status = 'REPLACED'` → 409 "target no longer ACTIVE." ✓ |
| **LC-06** | Two concurrent `accept()` calls for the same legacy PENDING P1. | Both try `get_for_update(P1.id)`. Only one acquires T7:P1 FOR UPDATE; the second waits. After the first commits (P1→ACTIVE), the second reads `P1.status = 'ACTIVE'` → 409. ✓ |

### Migration Test Requirements (R10; R11: Check A test updated; R12: Three new tests added; R13: Unchanged)

| Requirement | Verification |
|------------|-------------|
| Upgrade preflight check A aborts migration when duplicate ACTIVE slot identities exist | Inject duplicate ACTIVE rows in test DB; run M2 upgrade; assert MigrationError before any DDL; verify preflight SQL references no undefined column |
| After M2 backfill: every legacy PENDING row that has a corresponding ACTIVE on the same slot has `replaces_assignment_id` set | SELECT COUNT(*) = 0 from residual query (WHERE PENDING, course_offering_id IS NULL, replaces_assignment_id IS NULL, EXISTS matching ACTIVE) |
| After M2 backfill: every legacy PENDING row with no corresponding ACTIVE has `replaces_assignment_id = NULL` | SELECT COUNT(*) = 0 from counterexample query (WHERE PENDING, course_offering_id IS NULL, replaces_assignment_id IS NOT NULL, NOT EXISTS matching ACTIVE on same slot) |
| After M2 backfill: `uq_ta_pending_replaces_assignment` can be created without violation | No duplicate `(PENDING, replaces_assignment_id)` pairs |
| Phase 6 test suite (1,375 tests) passes after M2 schema changes | Test suite green |
| M2 upgrade executes DROP Phase 6 indexes (Step 5) before CREATE Phase 7 narrowed indexes (Step 6) | Inspect migration file DDL sequence; assert no `CREATE INDEX uq_ta_active_section_term_subject` or `uq_ta_pending_section_term_subject` before the corresponding DROP; assert no `CREATE INDEX CONCURRENTLY` or `DROP INDEX CONCURRENTLY` in migration file |
| M2 upgrade rolls back fully if Step 6 fails | Inject a uniqueness violation that causes Step 6 to fail (e.g., duplicate slot identity hidden from preflight); verify Phase 6 indexes are restored and `course_offering_id` column is absent; verify table is in original Phase 6 state |
| M2 downgrade DROP COLUMN auto-drops FK constraint | Run M2 upgrade on test DB (clean, no offerings); run downgrade; verify no "constraint does not exist" error; verify `teaching_assignments_course_offering_id_fkey` is absent after downgrade |

---

## 15. Phase 6 Compatibility

All Phase 6 behavior is preserved:

| Phase 6 behavior | Phase 7 treatment |
|-----------------|------------------|
| `create_offer()` without `replaces_assignment_id` | Parameter is optional; omitting triggers auto-detect (Phase 6 path) |
| `_accept_inner()` name-based ACTIVE lookup | Phase 7: uses pre-recorded `replaces_assignment_id` (R9 fallback for NULL cases). Legacy PENDINGs: M2 backfill populates the field; fallback covers residuals. |
| **Phase 6 replacement semantics: replace whoever is currently ACTIVE on the slot** | **Phase 7 preserves this for legacy PENDINGs via the slot-based fallback. If the original target was replaced by another ACTIVE before acceptance, the fallback replaces that new ACTIVE — identical to Phase 6 behavior. Phase 7 catalogue and backfilled PENDINGs use the pre-recorded target and reject if the recorded target is no longer ACTIVE.** |
| `_accept_inner()` sets `replaces_assignment_id` on the PENDING at acceptance | Phase 7 preserves this for legacy fallback path: `pending.replaces_assignment_id = active.id` before commit |
| Phase 6 V5 check: `get_pending_for_slot()` FOR UPDATE | Changed to non-locking read (R8 fix). Equivalent result for single-offer cases. |
| `_cancel_inner()` lock order (T7:ACTIVE → T7:PENDING) | Unchanged; deadlock with accept caught via 40P01 → 409 |
| Phase 6 name-based unique indexes (`IS NULL` rows after M2 narrowing) | Identical enforcement for `course_offering_id IS NULL` rows |
| Phase 6 test suite (1,375 tests) | Must pass after Phase 7 M2 changes |
| `edit_offer()` only modifies PENDING_OFFER; ACTIVE subject_name is immutable | Unchanged; backfill subject_name matching is reliable because ACTIVE.subject_name never changes |

---

## 16. Phase 8 and Phase 13 Integration Contracts

### Phase 8 (Enrollment)

| Dependency | Contract |
|-----------|---------|
| Course offerings | Enrollment creates records referencing `course_offerings.id` |
| Capacity check | `max_students IS NULL OR current_enrollment < max_students` |
| Offering status | Only SCHEDULED offerings accept enrollment |
| Prerequisite check | Protocol; 503 if unregistered and prerequisites exist |
| Student visibility | §20 placement resolution |
| Eligible program | Phase 8 checks offering existence, not current eligible-program relationship |

### Phase 13 (Results/Transcripts)

| Dependency | Contract |
|-----------|---------|
| Snapshot fields | Grade records read from snapshot columns |
| `OfficialResultsPrerequisiteChecker` | Implements `PrerequisiteChecker` protocol; registered at Phase 13 deployment |

---

## 17. M2 Migration Downgrade Safeguards

### 17.1 Five Downgrade Preflight Checks (R9: Added Check 5 informational count)

> **Scope**: These five checks run at downgrade time, before any rollback DDL is executed. They are distinct from the upgrade preflight checks (A and B) in §4.10, which run before the upgrade DDL. Upgrade preflights reference only Phase 6 schema columns (before `ADD COLUMN`); downgrade preflights reference Phase 7 schema columns (before `DROP COLUMN`).

```sql
-- Check 1: offering records
SELECT COUNT(*) FROM course_offerings;
-- > 0 → MigrationError

-- Check 2: TA-offering links
SELECT COUNT(*) FROM teaching_assignments WHERE course_offering_id IS NOT NULL;
-- > 0 → MigrationError

-- Check 3: ACTIVE slot name conflicts (IS NULL rows)
SELECT section_id, term_id, lower(btrim(subject_name)) slot, COUNT(*) n
FROM teaching_assignments WHERE status = 'ACTIVE' AND course_offering_id IS NULL
GROUP BY 1, 2, 3 HAVING COUNT(*) > 1;
-- rows exist → MigrationError

-- Check 4: PENDING_OFFER slot name conflicts (IS NULL rows)
SELECT section_id, term_id, lower(btrim(subject_name)) slot, COUNT(*) n
FROM teaching_assignments WHERE status = 'PENDING_OFFER' AND course_offering_id IS NULL
GROUP BY 1, 2, 3 HAVING COUNT(*) > 1;
-- rows exist → MigrationError

-- Check 5 (informational only): count legacy PENDING rows that will have
-- replaces_assignment_id cleared by step 2.
SELECT COUNT(*) FROM teaching_assignments
WHERE course_offering_id IS NULL
  AND replaces_assignment_id IS NOT NULL
  AND status IN ('PENDING_OFFER');
-- Log count for audit trail; not an error.
```

> Checks 3 and 4 mirror upgrade preflights A and B (§4.10), but they run at downgrade time and reference `course_offering_id IS NULL` (valid here because the column still exists before `DROP COLUMN`).

### 17.2 Downgrade Sequence (R12: Step 8 removed; steps renumbered from 11 to 10; R13: Unchanged)

```
1. Run checks 1–4. Any failure → MigrationError; no DDL executed.

2. Restore Phase 6 pending-record semantics: set replaces_assignment_id = NULL
   for all legacy PENDING offers (course_offering_id IS NULL).

   In Phase 6, ALL PENDING rows have replaces_assignment_id = NULL because
   create_offer() never sets it. After the M2 upgrade, some PENDING rows have
   a non-NULL value — either from the M2 backfill or from Phase 7 service calls
   that created legacy-type offers before the downgrade. This step reverts ALL
   such rows unconditionally, restoring Phase 6 semantics in full.

   After downgrade, Phase 6 _accept_inner() will set replaces_assignment_id at
   acceptance time (via the slot-based lookup), as was the original behavior.

   UPDATE teaching_assignments SET replaces_assignment_id = NULL
   WHERE status = 'PENDING_OFFER'
     AND course_offering_id IS NULL
     AND replaces_assignment_id IS NOT NULL;

3. DROP INDEX uq_ta_active_offering;
4. DROP INDEX uq_ta_pending_offering;
5. DROP INDEX uq_ta_pending_replaces_assignment;
6. DROP INDEX uq_ta_active_section_term_subject;    (narrowed Phase 7 version)
7. DROP INDEX uq_ta_pending_section_term_subject;   (narrowed Phase 7 version)
8. ALTER TABLE teaching_assignments DROP COLUMN course_offering_id;
   -- The FK constraint (teaching_assignments_course_offering_id_fkey) is
   -- automatically dropped when the column is dropped. No separate
   -- DROP CONSTRAINT step is needed or valid — the auto-generated constraint
   -- name is not referenced in the upgrade migration, and PostgreSQL drops
   -- all column-dependent constraints when DROP COLUMN executes.
9. RECREATE original Phase 6 indexes (no IS NULL qualifier):
    CREATE UNIQUE INDEX uq_ta_active_section_term_subject
        ON teaching_assignments(section_id, term_id, lower(btrim(subject_name)))
        WHERE status = 'ACTIVE';
    CREATE UNIQUE INDEX uq_ta_pending_section_term_subject
        ON teaching_assignments(section_id, term_id, lower(btrim(subject_name)))
        WHERE status = 'PENDING_OFFER';
10. DROP TABLE course_offerings;
    -- teaching_assignments no longer holds a FK to course_offerings
    -- (column dropped at step 8). course_offerings has no other dependents.
```

---

## 18. Consolidated Institutional Decision Register

| ID | Decision | Proposed default | Blocks M1? | Blocks M2? | Status |
|----|----------|-----------------|-----------|-----------|--------|
| IC-07 | Prerequisites within same eligible-program scope? | No | No | No | Open |
| IC-08 | Cancelled offering reactivation? | No (terminal) | No | No | Open |
| IC-09 | Instructor offering visibility: PENDING/CANCELLED TAs? | Yes | No | No | **Resolved R7** |
| IC-10 | Maximum prerequisite graph depth | 50 | No | No | Open |
| IC-11 | Student offering visibility beyond current section | Scope to current section only | No | No | Open |
| **IC-12** | **Legacy/Catalogue TA replacement compatibility** | **Explicit `replaces_assignment_id` + name-match required** | **No** | **Yes** | **PENDING CONFIRMATION** |
| IC-13 | Inactive prerequisite at enrollment time | Treat as uncompletable | No | No | Open |
| **IC-14** | **Maximum credit hours per course** | **1–9 (CHECK in M1)** | **Soft yes** | **No** | **PENDING CONFIRMATION** |
| IC-15 | Section-row locking during offering creation | Deferred | No | No | Open |
| IC-16 | Snapshot immutability via DB trigger | Deferred | No | No | Open |
| **IC-17** | **Cross-department prerequisite authority** | **HOD of Dept A may add Dept B course as prereq; Dept B HOD cannot modify or remove** | **No** | **No** | **PENDING CONFIRMATION** |
| IC-18 | Cancelled offering recreation | Allowed by design | No | No | Open |

### IC-12 Detail

Legacy-to-catalogue and catalogue-to-legacy replacement allowed when: (1) explicit `replaces_assignment_id` provided; (2) slot identity matches; (3) normalized names match. Without confirmation, Phase 7 M2 teaching-service changes cannot be finalized.

### IC-14 Detail

`CHECK (credit_hours >= 1 AND credit_hours <= 9)` must be in the M1 migration. Changing after deployment requires a new migration. **Confirmation required before M1.**

### IC-17 Detail

HOD of Dept A has full authority over their own course's prerequisites. Dept B's HOD has no authority over `A requires B`. **Confirmation recommended before first cross-department prerequisite.**

---

## 19. Summary of Changes from Revision 6

(Traceability — preserved from R7)

1. R7-01: TA course identity — scenario-specific identity validation.
2. R7-02: CTE depth limit — corrected to "node at depth N has unexplored edge."
3. R7-03: Cross-dept prereq auth — course_id's department only.
4. R7-04: Placement resolution — §20 SQL from `GET /students/me/section-instructors`.
5. R7-05: Visibility consistency — instructors see PENDING/ACTIVE/CANCELLED.
6. R7-06: Cancelled offering recreation — explicitly allowed.
7. R7-07: Lock ordering — `create_offer()` revised to T5→T6→T7 (ideal).
8. R7-08: IC register — 18 decisions with blocking status.

---

## 20. Summary of Changes from Revision 7

(Traceability — preserved from R8)

| ID | Area | R7→R8 resolution |
|----|------|-----------------|
| R8-01 | Locking | V5 de-locked; unique indexes as atomic gate |
| R8-02 | Eligible programs | Option B: allow removal, existing offerings unaffected |
| R8-03 | Course mutability | `credit_hours` immutable after first offering |
| R8-04 | Prerequisite CTE | Path guard on depth-limit sub-select |
| R8-05 | TA replacement | TAR split into slot/course/uniqueness layers |
| R8-06 | IC register | IC-12/14/17 explicitly marked PENDING CONFIRMATION |

---

## 21. Summary of Changes from Revision 8

(Traceability — preserved from R9)

| ID | Area | R8→R9 resolution |
|----|------|-----------------|
| R9-01 | Phase 6 backward compatibility | Identified root cause: Phase 6 PENDINGs have `replaces_assignment_id = NULL`. Combined fix: M2 backfill (Option A, primary) + `_accept_inner()` fallback (Option B, safety net). |
| R9-02 | `_accept_inner()` fallback lock order | Deadlock proof in §3.1c. |
| R9-03 | M2 migration backfill | Added to §4.10; downgrade extended with backfill reversal. |
| R9-04 | Test matrix | Six new legacy compatibility test cases (LC-01 to LC-06) and four migration test requirements. |

---

## 22. Summary of Changes from Revision 9

(Traceability — preserved from R10)

| ID | Area | R9→R10 resolution |
|----|------|-----------------|
| R10-01 | LC-04 fallback semantics | LC-04 corrected: fallback returns A4; replacement path runs; unique index not violated. §7.8 added. §15 updated. |
| R10-02 | Backfill `LIMIT 1` — silent arbitrary selection | `LIMIT 1` removed. Upgrade preflight checks A and B added to §4.10. |
| R10-03 | LC-03 — LIMIT 1 "safe" claim | LC-03 corrected: upgrade preflight check A is the safety mechanism. |
| R10-04 | Downgrade step 2 — unclear intent | §17.2 step 2 rewritten: clarified as restoration of Phase 6 pending-record semantics. |

---

## 23. Summary of Changes from Revision 10

(Traceability — preserved from R11)

| ID | Area | R10→R11 resolution |
|----|------|-------------------|
| R11-01 | §4.10 Upgrade Preflight Check A — invalid column reference | Removed `AND course_offering_id IS NULL` from Check A. Added "Column validity note" and "M2 Migration Execution Order" table to §4.10 to make the execution sequence unambiguous. Migration test requirement for Check A updated to include column validity. |
| R11-02 | §17.1 heading and annotation — wrong count and attribution | §17.1 renamed to "Five Downgrade Preflight Checks". Annotation corrected to "(R9: Added Check 5 informational count)". Note added distinguishing §17.1 downgrade checks (1–5) from §4.10 upgrade preflights (A and B). |

---

## 24. Summary of Changes from Revision 11

(Traceability — preserved from R12)

| ID | Area | R11→R12 resolution |
|----|------|-------------------|
| R12-01 | §4.10 Step order: index-name collision | Steps 5 and 6 were inverted in R11. Step 5 tried to CREATE new indexes — including `uq_ta_active_section_term_subject` and `uq_ta_pending_section_term_subject` — while the original Phase 6 indexes with those same names still existed. PostgreSQL raises `ERROR: relation "uq_ta_active_section_term_subject" already exists`. Corrected order: Step 5 DROPs the two original Phase 6 indexes, freeing the names. Step 6 CREATEs all five new Phase 7 indexes, including narrowed replacements under the original names. Added PostgreSQL rationale, transaction safety subsection, and no-CONCURRENTLY constraint. |
| R12-02 | §17.2 Step 8: invalid FK constraint name | Step 8 "DROP CONSTRAINT fk_ta_course_offering_id" referenced a non-existent constraint name. The PostgreSQL auto-generated FK name is `teaching_assignments_course_offering_id_fkey`. The step is also unnecessary: `ALTER TABLE teaching_assignments DROP COLUMN course_offering_id` automatically drops any FK constraint on the column. Step 8 removed entirely. Note added to new step 8 (formerly step 9). Steps renumbered from 11 to 10. |
| R12-03 | §2.5: contradictory SQL ordering | The single SQL block presented operations in this implied order: ADD COLUMN → CREATE three new indexes → DROP two Phase 6 indexes → CREATE two narrowed indexes. This (a) implied ADD COLUMN before preflights (a comment contradicted it), and (b) placed CREATE narrowed indexes before DROP of same-named Phase 6 indexes — the same Step 5/6 collision from R12-01. §2.5 rewritten as a labeled schema specification with four sub-groups keyed to §4.10 step numbers. A warning at the top states this is a schema specification, not an executable sequence. |
| R12-04 | §2.6 migration M2 description | "5 new TA indexes; narrowed Phase 6 TA indexes" implied two separate groups. Rewritten: "3 new catalogue TA indexes; 2 narrowed Phase 6 slot-uniqueness indexes (Phase 6 versions dropped at Step 5; Phase 7 narrowed versions created at Step 6 with same names)". |
| R12-05 | §4.10 missing transaction safety | No explicit statement on Alembic transaction wrapping, PostgreSQL transactional DDL guarantees, or prohibition on CONCURRENTLY index operations. Added "Transaction Safety" subsection specifying all requirements and guarantees. |
| R12-06 | §17.2 downgrade: no FK auto-drop note | After removing the invalid step 8, no explanation existed for why no FK constraint drop is needed. Added explicit note to new step 8 (DROP COLUMN). |
| R12-07 | §14 migration test requirements | Three new migration test requirements added: (a) Step 5 precedes Step 6 and no CONCURRENTLY variants; (b) rollback on Step 6 failure restores Phase 6 indexes; (c) downgrade DROP COLUMN auto-drops FK. |

---

## 25. Summary of Changes from Revision 12

| ID | Area | R12→R13 resolution |
|----|------|-------------------|
| R13-01 | §4.10 Transaction Safety: Alembic configuration | R12 stated "Alembic's default configuration (`transaction_per_migration = True` in `env.py`) wraps the entire migration file in a single transaction." Wrong on two counts: (a) `transaction_per_migration` does not appear in `backend/migrations/env.py` at all; (b) Alembic's default is `False`, not `True`. R12 also required the migration file not to "override this default with `transactional_ddl = False`", which conflated two separate parameters. VERIFIED from source: the transaction boundary is established by the explicit `with context.begin_transaction(): context.run_migrations()` block. With `transaction_per_migration=False` (default), all migrations in one `alembic upgrade` run share the outer transaction. Atomicity guarantee holds via this mechanism, not via a non-existent `transaction_per_migration=True` setting. |
| R13-02 | §4.10 Transaction Safety: `CREATE INDEX` lock type | R12 stated "standard index creation acquires an `AccessExclusiveLock` on the table during index build." Ordinary `CREATE INDEX` acquires **ShareLock** (blocks writes, allows reads). `AccessExclusiveLock` applies to `DROP INDEX` and `ALTER TABLE ADD COLUMN`. Per-operation lock table added to §4.10 distinguishing: Step 3 `ALTER TABLE ADD COLUMN` → AccessExclusiveLock (brief, metadata-only in PG11+); Step 4 `UPDATE` → RowExclusiveLock on matching rows; Step 5 `DROP INDEX` × 2 → AccessExclusiveLock; Step 6 `CREATE INDEX` × 5 → ShareLock per build. Maintenance window rationale updated accordingly. |

**Confirmed: no existing approved business rule was silently changed.** IC-12, IC-14, and IC-17 retain their PENDING CONFIRMATION status. All R12 corrections (R12-01 through R12-07) are preserved exactly from R12. LC-04, LC-04b, LC-03, Phase 6 fallback semantics, backfill without LIMIT 1, upgrade preflight checks A and B, five downgrade preflight checks, course snapshots, course/offering lifecycle, prerequisite cycle detection, role-bound authorization, and Phase 6 compatibility are all preserved exactly from R12.

---

## 26. Remaining Blockers

**Hard blockers (must be resolved before implementation)**:
1. **IC-12** (**hard blocker for M2**): Institution must confirm whether legacy↔catalogue TA replacement is an intended workflow.
2. **IC-14** (**hard blocker for M1 schema**): Confirm credit-hours range 1–9 before M1 migration.

**Non-blocking open decisions**: IC-07, IC-08, IC-10, IC-11, IC-13, IC-15, IC-16, IC-18.

---

## 27. M1 Readiness

**Phase 7 M1 is blocked on IC-14 confirmation.** Once confirmed, M1 can proceed.

## 28. M2 Readiness

**Phase 7 M2 is blocked on IC-12 and IC-14 (through M1 dependency).** Once both are confirmed, M2 can proceed. The M2 migration includes upgrade preflight checks A and B and the backfill (§4.10), which must run before the Phase 7 service binary is started. The migration must execute within the project's `context.begin_transaction()` transaction boundary (see §4.10 — VERIFIED in `backend/migrations/env.py`) and must not use CONCURRENTLY index operations or issue explicit COMMIT/BEGIN SQL that would break the outer transaction.

---

## 29. Decisions Requiring Approval

1. **IC-14** (**hard blocker for M1**): Confirm credit-hours range 1–9, or specify the correct range.
2. **IC-12** (**hard blocker for M2**): Confirm legacy↔catalogue TA replacement workflow.
3. **IC-17** (**recommended before first cross-department prerequisite**): Confirm HOD of Dept A may unilaterally add Dept B courses as prerequisites.

---

## 30. Implementation Readiness Checklist

| Item | Status |
|------|--------|
| IC-14 (credit-hours range) confirmed | PENDING |
| IC-12 (legacy↔catalogue replacement) confirmed | PENDING |
| Revision 13 explicitly approved by user | PENDING |
| Phase 6 test suite (1,375 tests) is clean on current branch | Assumed clean per M4 status |
| M1 migration ID `e4f5a6b7c8d9` assigned | PENDING |
| M2 migration ID `f5a6b7c8d9e0` assigned | PENDING |
| M2 backfill SQL reviewed and tested against real Phase 6 data | PENDING |
| M2 upgrade preflights A/B reviewed (no reference to nonexistent columns) | PENDING |
| M2 migration Step 5 (DROP Phase 6 indexes) precedes Step 6 (CREATE Phase 7 indexes) | PENDING |
| M2 migration uses no CONCURRENTLY index operations | PENDING |
| M2 migration contains no explicit COMMIT/BEGIN SQL | PENDING |
| M2 rollback behavior verified on test DB (Step 6 failure restores Phase 6 state) | PENDING |
| M2 downgrade DROP COLUMN auto-drop behavior verified on test DB | PENDING |
| No frontend changes until Phase 7 backend is complete | In effect |
| No dev DB migration until test suite is clean | In effect |
| M2 deployment order confirmed: migration before service restart | PENDING |

---

*End of Revision 13. Pending explicit approval before implementation begins.*
