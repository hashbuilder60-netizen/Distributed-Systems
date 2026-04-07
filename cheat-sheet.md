# CSC 407 — Quick Reference Cheat Sheet

> All key formulas, rules, and tables in one place.

---

## Armstrong's Axioms

```
A1 Reflexivity:    Y ⊆ X → X → Y
A2 Augmentation:   X → Y → XZ → YZ
A3 Transitivity:   X → Y, Y → Z → X → Z

Derived:
A4 Union:          X→Y, X→Z → X→YZ
A5 Decomposition:  X→YZ → X→Y and X→Z
A6 Pseudotransitivity: X→Y, WY→Z → WX→Z
```

---

## Attribute Closure Algorithm

```
X⁺ = X
repeat:
    for each FD A → B:
        if A ⊆ X⁺: X⁺ = X⁺ ∪ B
until no change

X is a candidate key if X⁺ = all attributes
AND no proper subset of X has closure = all attributes
```

---

## Normalisation Quick Reference

| Form | Condition | Fix |
|------|-----------|-----|
| 1NF | Atomic values | Split multi-valued attrs |
| 2NF | No partial deps (on composite PK) | Move partial deps to new table |
| 3NF | No transitive deps | Move transitive deps to new table |
| BCNF | Every determinant is a superkey | Decompose violating FD |
| 4NF | No non-trivial MVDs unless superkey | Separate MVDs into own tables |

---

## Lossless Decomposition Test

```
Decomposition {R1, R2} is LOSSLESS if:
  (R1 ∩ R2) → R1   OR   (R1 ∩ R2) → R2

i.e. common attributes must be a key in at least one of R1, R2.
```

---

## BCNF Decomposition Algorithm

```
while exists FD X→Y violating BCNF (X not superkey):
    decompose R into:
        R1 = X ∪ Y
        R2 = R - Y + X   (keep X as connecting attr)
```

---

## Transaction State Diagram

```
Active → Partially Committed → Committed
  ↓               ↓
Failed ←─────────
  ↓
Aborted
```

---

## ACID Properties

```
Atomicity:    All or nothing — no partial execution
Consistency:  Valid state to valid state
Isolation:    Concurrent txns don't interfere
Durability:   Committed changes survive crashes
```

---

## Conflict Serializability

```
Conflicting operations (different txns, same data, ≥1 write):
  R-W, W-R, W-W

Precedence graph:
  Ti → Tj if Ti has conflicting op that precedes Tj's

Schedule is conflict-serialisable ⟺ NO CYCLE in graph
```

---

## Two-Phase Locking (2PL)

```
Growing phase:  acquire locks, NO releases
Shrinking phase: release locks, NO new acquisitions

Lock compatibility:
        S-held  X-held
Request S:  ✓     ✗
Request X:  ✗     ✗
```

---

## Deadlock Detection

```
Wait-for graph: Ti → Tj if Ti waits for lock held by Tj
DEADLOCK ⟺ CYCLE in wait-for graph
Resolution: abort a victim transaction
```

---

## Log-Based Recovery

```
WAL: Log BEFORE database modification

After crash:
  REDO: transactions with <commit> in log
  UNDO: transactions with <start> but NO <commit>

REDO:  use NEW values (apply forward)
UNDO:  use OLD values (roll back)
```

---

## Block and Join Cost Formulas

```
Blocking factor:  f_r = floor(block_size / tuple_size)
Blocks:           b_r = ceil(n_r / f_r)

Nested-loop join:
  Cost = n_r × b_s + b_r   (r=outer, s=inner)

Block nested-loop join:
  Cost = b_r × b_s + b_r

Hash join:
  Cost ≈ 3(b_r + b_s)
```

---

## SQL Quick Reference

```sql
-- Joins
INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN, CROSS JOIN

-- Subquery types
WHERE x IN (SELECT ...)
WHERE EXISTS (SELECT 1 ...)
WHERE x > ALL (SELECT ...)
WHERE x > ANY (SELECT ...)

-- Correlated: references outer query alias

-- Group
GROUP BY attr HAVING condition

-- View
CREATE VIEW name AS SELECT ...

-- Privileges
GRANT SELECT, INSERT ON table TO user;
REVOKE privilege ON table FROM user CASCADE;

-- Role
CREATE ROLE name;
GRANT privilege TO role;
GRANT role TO user;
```

---

## CAP Theorem

```
Can guarantee at most 2 of:
  C = Consistency (latest data always returned)
  A = Availability (always responds)
  P = Partition tolerance (survives network splits)

CP: HBase, Zookeeper
AP: Cassandra, DynamoDB
CA: Traditional RDBMS (local only)
```

---

## NoSQL Types

| Type | Examples | Best For |
|------|---------|---------|
| Key-Value | Redis, DynamoDB | Caching, sessions |
| Document | MongoDB, Firestore | User profiles, content |
| Wide-Column | Cassandra, HBase | IoT, time-series |
| Graph | Neo4j, Neptune | Social networks, fraud |

---

## Fragmentation

```
Horizontal: σ(condition)(R) — split by rows, reconstruct with UNION
Vertical:   π(attributes)(R) — split by columns, reconstruct with JOIN
            (key attribute must appear in ALL vertical fragments)

Correctness: Completeness, Disjointness, Reconstruction
```

---

## Star Schema

```
Fact table: measures (sales, quantity, revenue)
Dimension tables: descriptive (time, product, customer, location)

OLTP: normalised, many small transactions, current data
OLAP: star/snowflake, complex queries, historical data, few users
```

---

## OLAP Operations

```
Roll-up:    day → month → quarter → year  (less detail)
Drill-down: year → quarter → month → day  (more detail)
Slice:      fix one dimension (Year=2024)
Dice:       fix multiple dimensions/ranges
Pivot:      rotate the cube
```

---

## SQL Injection Prevention

```
VULNERABLE:
    "SELECT * FROM users WHERE name='" + input + "'"

SAFE (parameterised):
    "SELECT * FROM users WHERE name = ?"
    cursor.execute(query, (input,))
```
