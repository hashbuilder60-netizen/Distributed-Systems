# Topics 6, 7 & 8 — Transactions, Concurrency Control & Recovery

**Status:** 🟢 Done | **Date:** Fill in when you study this

---

# PART A — Transaction Management (Topic 6)

## What is a Transaction?

A **transaction** is a logical unit of work — a sequence of operations that must be executed as a whole (all or nothing).

**Example:** Bank transfer — debit A, credit B. Both must succeed or neither happens.

---

## ACID Properties ⭐⭐

| Property | Description |
|----------|-------------|
| **Atomicity** | All operations complete or none do — no partial execution |
| **Consistency** | Transaction takes DB from one valid state to another |
| **Isolation** | Concurrent transactions do not interfere with each other |
| **Durability** | Once committed, changes are permanent even after crash |

---

## Transaction States ⭐⭐

```
                    BEGIN
                      ↓
                   [Active]
                 /          \
              READ/WRITE    FAILURE
                 ↓               ↓
          [Partially          [Failed]
           Committed]              ↓
              ↓                [Aborted/Rolled Back]
           COMMIT
              ↓
          [Committed]
```

| State | Description |
|-------|-------------|
| **Active** | Transaction is executing |
| **Partially committed** | Last operation executed, not yet written to disk |
| **Committed** | All changes permanently written |
| **Failed** | Cannot proceed normally |
| **Aborted** | Rolled back — database restored to state before transaction |

---

## Schedules ⭐⭐

A **schedule** is an ordering of operations from concurrent transactions.

**Serial schedule:** All operations of one transaction complete before another starts.
- Always correct but poor performance.

**Concurrent schedule:** Operations interleaved from multiple transactions.
- Better performance but may cause problems.

**Serialisable schedule:** A concurrent schedule whose result is equivalent to some serial schedule.
- Correct AND concurrent.

---

## Serializability ⭐⭐

### Conflict Serializability

Two operations **conflict** if:
- They belong to different transactions
- They access the same data item
- At least one is a WRITE

**Conflicting pairs:**
- Read-Write: T1 reads X, T2 writes X
- Write-Read: T1 writes X, T2 reads X
- Write-Write: T1 writes X, T2 writes X

**Non-conflicting:** Read-Read (both just read)

### Precedence Graph (Conflict Graph) ⭐⭐

Draw an edge Ti → Tj if Ti has an operation that **conflicts with and precedes** an operation of Tj.

**A schedule is conflict-serialisable if and only if its precedence graph has NO CYCLE.**

---

### Serialisability Example ⭐⭐

**Schedule S:**
```
T1: R(A)        W(A)
T2:      R(A)        W(A)
```

Operations in order:
1. T1: R(A)
2. T2: R(A)
3. T1: W(A)
4. T2: W(A)

**Find conflicts:**
- T1 R(A) and T2 W(A) at step 4: T1 reads A before T2 writes A → edge T1→T2
- T2 R(A) and T1 W(A) at step 3: T2 reads A before T1 writes A → edge T2→T1

**Precedence graph:** T1→T2 and T2→T1 → **CYCLE → NOT serialisable!**

---

### Serialisability Example 2 ⭐⭐

**Schedule S:**
```
T1: R(A)       W(A)
T2:      R(B)        W(B)
T3:                        R(A) R(B)
```

Operations:
1. T1: R(A)
2. T2: R(B)
3. T1: W(A)
4. T2: W(B)
5. T3: R(A)
6. T3: R(B)

**Conflicts:**
- T1 W(A) before T3 R(A): edge T1→T3
- T2 W(B) before T3 R(B): edge T2→T3

**Precedence graph:** T1→T3, T2→T3 — No cycle → **Conflict serialisable!**
Equivalent serial order: T1,T2,T3 or T2,T1,T3

---

# PART B — Concurrency Control (Topic 7)

## Problems Without Concurrency Control ⭐⭐

| Problem | Description |
|---------|-------------|
| **Lost update** | T2 overwrites T1's update — T1's work is lost |
| **Dirty read** | T2 reads data written by T1 that later rolled back — reads invalid data |
| **Unrepeatable read** | T1 reads X twice; T2 modifies X between reads — gets different values |
| **Phantom read** | T1 reads a set of rows; T2 inserts new rows matching T1's criteria |

---

## Lock-Based Protocols ⭐⭐

### Types of Locks:

| Lock | Symbol | Who can hold | Who can request |
|------|--------|-------------|----------------|
| **Shared (S)** | S-lock | Multiple readers | Any transaction wanting to read |
| **Exclusive (X)** | X-lock | Only one writer | Transaction wanting to write |

### Lock Compatibility Matrix:

| | S-lock held | X-lock held |
|-|------------|------------|
| **Request S** | ✓ Compatible | ✗ Wait |
| **Request X** | ✗ Wait | ✗ Wait |

---

## Two-Phase Locking (2PL) ⭐⭐

**The most widely used concurrency control protocol.**

**Two phases:**
1. **Growing phase:** Transaction acquires locks; cannot release any lock
2. **Shrinking phase:** Transaction releases locks; cannot acquire any new lock

```
Locks acquired
     ↗ (growing phase)
────────────────── Lock point (max locks held)
     ↘ (shrinking phase)
Locks released
```

**Theorem:** If all transactions follow 2PL, the schedule is conflict-serialisable.

### Variants of 2PL:

| Variant | Description |
|---------|-------------|
| **Basic 2PL** | As above |
| **Strict 2PL** | Hold all X-locks until commit/abort — prevents dirty reads |
| **Rigorous 2PL** | Hold ALL locks until commit/abort — simplest recovery |
| **Conservative 2PL** | Acquire ALL locks before starting — no deadlock |

---

## Deadlock ⭐⭐

A **deadlock** occurs when two or more transactions are waiting for each other to release locks.

```
T1 holds X-lock on A, wants B
T2 holds X-lock on B, wants A
→ Both wait forever — DEADLOCK
```

### Deadlock Detection — Wait-For Graph ⭐

Draw edge Ti → Tj if Ti is waiting for a lock held by Tj.

**Deadlock exists if and only if the wait-for graph has a CYCLE.**

**Resolution:** Abort one transaction (the "victim") — typically the youngest or least work done.

---

### Deadlock Example ⭐⭐

```
T1: Lock(A), wants Lock(B) — waits for T2
T2: Lock(B), wants Lock(A) — waits for T1

Wait-for graph: T1→T2 and T2→T1 → CYCLE → DEADLOCK
```

### Deadlock Prevention:

| Method | Description |
|--------|-------------|
| **Wait-die** | Old transaction waits; young transaction dies (aborted) |
| **Wound-wait** | Old transaction wounds (aborts) young; young waits |
| **Timeout** | Abort transaction if it waits too long |
| **Lock ordering** | Always acquire locks in same order — no circular wait |

---

## Timestamp-Based Concurrency Control ⭐

Each transaction gets a unique **timestamp** TS(Ti) when it starts.

**Rules:**
- **Thomas' write rule:** If a write is obsolete (newer transaction already wrote), ignore it instead of aborting
- **Read rule:** If Ti tries to read item Q written by Tj where TS(Ti) < TS(Tj) — abort Ti

---

# PART C — Recovery and Logging (Topic 8)

## Failure Types ⭐

| Type | Cause | Solution |
|------|-------|---------|
| **Transaction failure** | Logic error, constraint violation | Rollback (UNDO) |
| **System crash** | Power failure, OS crash | Log-based recovery |
| **Disk failure** | Storage media damage | Archival backup |

---

## Log-Based Recovery ⭐⭐

A **log** (journal) records every database modification before it happens.

**Log records:**
```
<Ti, start>              — transaction Ti starts
<Ti, X, old_value, new_value>  — Ti writes X
<Ti, commit>             — Ti commits
<Ti, abort>              — Ti aborts
```

**Write-Ahead Logging (WAL) rule:**
1. Log record must be written to stable storage BEFORE the database is modified
2. All log records for a transaction must be written BEFORE commit

---

## UNDO and REDO ⭐⭐

| Operation | When | Effect |
|-----------|------|--------|
| **UNDO(Ti)** | Ti did NOT commit before crash | Restore all items to old values (restore from log) |
| **REDO(Ti)** | Ti committed but changes not yet on disk | Reapply all changes using new values from log |

---

## Recovery Algorithm ⭐⭐

After a crash, scan the log:

**Step 1 — Identify transactions:**
- **Undo list:** Transactions that started but did NOT commit
- **Redo list:** Transactions that committed

**Step 2:**
- REDO all transactions in redo list (forward, from oldest to newest)
- UNDO all transactions in undo list (backward, from newest to oldest)

---

### Recovery Example ⭐⭐

**Log before crash:**
```
<T1, start>
<T1, A, 100, 150>
<T2, start>
<T2, B, 200, 250>
<T1, commit>
<T3, start>
<T3, C, 300, 350>
[CRASH]
```

**Analysis:**
- T1: started AND committed → REDO T1
- T2: started but NO commit → UNDO T2
- T3: started but NO commit → UNDO T3

**Recovery actions:**
```
REDO T1: set A = 150 (apply new value)
UNDO T2: set B = 200 (restore old value)
UNDO T3: set C = 300 (restore old value)
```

---

## Checkpoints ⭐

A **checkpoint** reduces recovery time by periodically:
1. Writing all log records to stable storage
2. Writing all modified buffer blocks to disk
3. Writing a `<checkpoint>` record to the log

**After crash:** Only scan log from the last checkpoint — don't redo committed transactions before checkpoint (already on disk).

---

## Shadow Paging

An alternative to logging — maintain two page tables:
- **Current:** Active page table (being modified)
- **Shadow:** Unchanged copy

On commit: make current the new shadow.
On abort: discard current, restore shadow.

Rarely used in practice — logging is preferred.

---

## Likely Exam Questions

- What are the ACID properties? Explain each.
- Draw and explain the transaction state diagram.
- What is a serial schedule? A serialisable schedule?
- Identify conflicts in a given schedule. Draw the precedence graph. Is it serialisable?
- What are lost update, dirty read, and unrepeatable read problems?
- Explain two-phase locking. What are its two phases?
- What is deadlock? Draw a wait-for graph and identify deadlock.
- How is deadlock resolved? What is wait-die vs wound-wait?
- Explain log-based recovery. What does WAL mean?
- Given a log, identify which transactions to UNDO and which to REDO after a crash.
- What is a checkpoint? How does it improve recovery performance?
