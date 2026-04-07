# 🧪 Test Prep — CSC 407 Database Design and Management II

**All 15 topics. Cover the answer, attempt, then reveal.**

---

## Topics 1 & 2 — Relational Model and SQL

**Q1. Define: relation, tuple, attribute, degree, cardinality.**
> Relation = table. Tuple = row. Attribute = column. Degree = number of attributes. Cardinality = number of tuples.

**Q2. Given Student(SID, Email, Name, Phone, DeptID). Identify superkeys, candidate keys, primary key.**
> Superkeys: {SID}, {Email}, {SID,Email}, {SID,Name}, etc.
> Candidate keys: {SID}, {Email} (minimal superkeys).
> Primary key: {SID} (chosen). Alternate key: {Email}.

**Q3. What are the four integrity constraints? Explain referential integrity.**
> Domain, Key (uniqueness), Entity integrity (PK ≠ NULL), Referential integrity (FK must match existing PK or be NULL).

**Q4. Write relational algebra to find names of students enrolled in course 'CSC407'.**
```
π(Name)(σ(Title='CSC407')(Student ⋈ Enrols ⋈ Course))
```

**Q5. Write SQL for the same query.**
```sql
SELECT s.Name
FROM Student s
JOIN Enrols e ON s.SID = e.SID
JOIN Course c ON e.CID = c.CID
WHERE c.Title = 'CSC407';
```

**Q6. Find students who have NOT enrolled in any course (use NOT EXISTS).**
```sql
SELECT Name FROM Student s
WHERE NOT EXISTS (
    SELECT 1 FROM Enrols e WHERE e.SID = s.SID
);
```

**Q7. Find students with GPA above their department average (correlated subquery).**
```sql
SELECT Name, GPA, Dept
FROM Student s1
WHERE GPA > (
    SELECT AVG(GPA) FROM Student s2
    WHERE s2.Dept = s1.Dept
);
```

**Q8. What is the difference between WHERE and HAVING?**
> WHERE filters individual rows BEFORE grouping. HAVING filters groups AFTER grouping — used with GROUP BY.

**Q9. Create a view showing only CSC students' SID, Name, and GPA.**
```sql
CREATE VIEW CSC_Students AS
SELECT SID, Name, GPA
FROM Student
WHERE Dept = 'CSC';
```

**Q10. Write a trigger that prevents GPA below 0 or above 4.0 on insert.**
```sql
CREATE TRIGGER ValidateGPA
BEFORE INSERT ON Student
FOR EACH ROW
BEGIN
    IF NEW.GPA < 0 OR NEW.GPA > 4.0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'GPA out of valid range';
    END IF;
END;
```

---

## Topics 3 & 4 — Functional Dependencies and Normalisation

**Q11. Compute A⁺ given FDs: A→BC, C→DE, E→F. What is A⁺?**
```
Start: {A}
A→BC: {A,B,C}
C→DE: {A,B,C,D,E}
E→F:  {A,B,C,D,E,F}
A⁺ = {A,B,C,D,E,F} — A is a candidate key if schema has these attributes.
```

**Q12. Find (AB)⁺ given: AB→C, C→D, BD→E.**
```
Start: {A,B}
AB→C: {A,B,C}
C→D:  {A,B,C,D}
BD→E: B∈closure, D∈closure → {A,B,C,D,E}
(AB)⁺ = {A,B,C,D,E}
```

**Q13. Find all candidate keys of R(A,B,C,D,E) with FDs: AB→C, C→D, D→E.**
```
Attributes not on RHS: A, B (must be in every CK)
Try AB: (AB)⁺ = {A,B,C,D,E} ✓ → AB is a candidate key
No proper subset: A⁺={A}, B⁺={B} — neither is all attributes
Candidate key: {AB}
```

**Q14. Is this relation in 2NF? R(SID, CID, Grade, CourseName). PK={SID,CID}. FDs: {SID,CID}→Grade, CID→CourseName.**
> No — CID→CourseName is a partial dependency (CID alone determines CourseName, not the full PK).
> Fix: R1(SID,CID,Grade) and R2(CID,CourseName).

**Q15. Decompose to 2NF: Enrol(SID, CID, Grade, StudentName, CourseName). PK={SID,CID}. FDs: {SID,CID}→Grade, SID→StudentName, CID→CourseName.**
```
Partial deps: SID→StudentName, CID→CourseName

Decompose:
R1(SID, CID, Grade)      PK={SID,CID}
R2(SID, StudentName)     PK={SID}
R3(CID, CourseName)      PK={CID}
```

**Q16. Is this relation in 3NF? Emp(EmpID, DeptID, DeptName, Salary). PK={EmpID}. FDs: EmpID→DeptID, DeptID→DeptName, EmpID→Salary.**
> No — DeptID→DeptName is a transitive dependency (EmpID→DeptID→DeptName, and DeptID is not a key).
> Fix: Emp(EmpID, DeptID, Salary) and Dept(DeptID, DeptName).

**Q17. Is CourseTeacher(Student, Course, Teacher) in BCNF? FDs: {Student,Course}→Teacher, Teacher→Course.**
> PK: {Student,Course}. FD Teacher→Course: Teacher is NOT a superkey → VIOLATES BCNF.
> Decompose: TC(Teacher, Course) and ST(Student, Teacher).

**Q18. Full normalisation: Order(OID, CID, CName, CCity, PID, PName, Qty, Price). PK={OID,PID}. FDs: {OID,PID}→Qty, OID→CID, CID→{CName,CCity}, PID→{PName,Price}.**
```
1NF: Already in 1NF (atomic values).

2NF — partial deps: OID→CID, CID→{CName,CCity}, PID→{PName,Price}:
R1(OID, PID, Qty)           PK={OID,PID}
R2(OID, CID)                PK={OID}
R3(CID, CName, CCity)       PK={CID}
R4(PID, PName, Price)       PK={PID}

3NF — check R2 transitive: OID→CID is direct (CID is FK, no trans dep)
All relations are now in 3NF.
```

---

## Topic 5 — Advanced Normalisation

**Q19. Test if decomposition R1(A,B,C), R2(C,D) is lossless. FD: C→D.**
```
Common attributes: {C}
Does C → R2(C,D)? C→D and C is in R2, so yes — C is the key of R2.
LOSSLESS ✓
```

**Q20. Apply BCNF decomposition to R(A,B,C,D). FDs: A→B, B→C, C→D.**
```
Candidate key: A (A⁺={A,B,C,D})

Check BCNF:
B→C: B is not a superkey → VIOLATION. Decompose on B→C:
  R1(B,C), R2(A,B,D)

Check R2(A,B,D): FDs applicable: A→B, C→D (C not in R2, skip)
  A→B: A is superkey of R2 (A⁺={A,B,D}) ✓ R2 in BCNF.

Check R1(B,C): B→C: B is superkey of R1 ✓ R1 in BCNF.

Final: R1(B,C), R2(A,B,D)
```

---

## Topics 6, 7 & 8 — Transactions, Concurrency, Recovery

**Q21. What are the ACID properties? Give one example of each.**
> A: Bank transfer fails halfway — both debit and credit are reversed.
> C: Balance never goes negative (constraint always maintained).
> I: Two transfers happening simultaneously don't interfere.
> D: After confirmed transfer, power cut doesn't lose the change.

**Q22. Determine if this schedule is conflict-serialisable.**
```
T1: R(A)       W(A)
T2:      W(A)        R(A)
```
> Operations: T1:R(A), T2:W(A), T1:W(A), T2:R(A)
> Conflicts:
> - T1:R(A) before T2:W(A) → T1→T2
> - T2:W(A) before T1:W(A) → T2→T1
> Precedence graph: T1→T2 AND T2→T1 → CYCLE → NOT conflict-serialisable.

**Q23. Draw wait-for graph and detect deadlock. T1 waits for lock held by T2. T2 waits for lock held by T3. T3 waits for lock held by T1.**
> T1→T2→T3→T1 → CYCLE → DEADLOCK! Abort one (e.g., T3) to break cycle.

**Q24. What is 2PL? Name two variants.**
> Growing phase: acquire locks only. Shrinking phase: release locks only. Cannot acquire after releasing.
> Variants: Strict 2PL (hold X-locks until commit), Rigorous 2PL (hold all locks until commit).

**Q25. Given this log, which transactions UNDO and which REDO after crash?**
```
<T1, start>
<T1, A, 10, 20>
<T2, start>
<T2, B, 30, 40>
<T1, commit>
<T3, start>
<T3, C, 50, 60>
[CRASH]
```
> REDO: T1 (committed).
> UNDO: T2 (no commit), T3 (no commit).
> Actions: REDO T1: A=20. UNDO T2: B=30. UNDO T3: C=50.

**Q26. What is Write-Ahead Logging?**
> Log record must be written to stable storage BEFORE the database modification. Ensures recovery is possible even if crash occurs mid-operation.

---

## Topics 9 & 10 — Query Processing and Indexing

**Q27. A relation has 15,000 tuples, block size 4096 bytes, tuple size 50 bytes. Calculate blocks.**
```
f_r = floor(4096/50) = 81 tuples per block
b_r = ceil(15000/81) = ceil(185.2) = 186 blocks
Linear scan cost = 186 block transfers
```

**Q28. Compute nested-loop join cost. R: b_r=100, n_r=5000. S: b_s=200, n_s=10000.**
```
R outer: 5000 × 200 + 100 = 1,000,100
S outer: 10000 × 100 + 200 = 1,000,200
Use R as outer (cheaper).
```

**Q29. Compute block nested-loop join cost (same data as Q28).**
```
R outer: 100 × 200 + 100 = 20,100
S outer: 200 × 100 + 200 = 20,200
Use R as outer: 20,100 — much cheaper than nested-loop!
```

**Q30. What optimisation is applied here? Explain why it is better.**
```
Original:  σ(Dept='CSC')(Student ⋈ Enrols)
Optimised: σ(Dept='CSC')(Student) ⋈ Enrols
```
> Push selection before join — filter Student first, reducing the number of tuples joining. Fewer tuples → smaller join result → less I/O.

**Q31. B+ tree of order 2 has internal nodes capacity 3 keys. What is the max number of keys in leaf nodes?**
> Order n=2 means leaves store 2 to 2n=4 keys. Max = 4 keys per leaf.

**Q32. When would you choose a hash index over a B+ tree index?**
> Hash index: equality queries only (WHERE id = 5). Hash gives O(1).
> B+ tree: range queries (WHERE salary > 50000), ORDER BY, or when data needs to be scanned in sorted order. Hash is useless for ranges.

---

## Topics 11–15 — Distributed, NoSQL, Warehouse, Security

**Q33. Horizontally fragment Employee(EmpID, Name, Salary, City) for Lagos and Abuja sites.**
```sql
F1 (Lagos site): σ(City='Lagos')(Employee)
F2 (Abuja site): σ(City='Abuja')(Employee)
Reconstruction:  F1 ∪ F2 = Employee
```

**Q34. Vertically fragment Employee(EmpID, Name, Dept, Salary, Phone).**
```sql
F1 (Personal): π(EmpID, Name, Phone)(Employee)
F2 (Work):     π(EmpID, Dept, Salary)(Employee)
Reconstruction: F1 ⋈ F2 = Employee  (on EmpID)
```

**Q35. Describe the two phases of 2PC.**
> Phase 1 (Prepare): Coordinator sends PREPARE to all participants. Each votes YES (ready) or NO.
> Phase 2 (Commit/Abort): If all YES → COMMIT. If any NO → ABORT. Coordinator sends decision to all.

**Q36. State the CAP theorem. Give one CP and one AP example.**
> At most 2 of: Consistency, Availability, Partition tolerance.
> CP: HBase, Zookeeper (consistent, may be unavailable during partition).
> AP: Cassandra, DynamoDB (always available, may return stale data).

**Q37. Compare key-value, document, wide-column, and graph databases.**
> Key-value: Redis — simple key→value, fastest, caching.
> Document: MongoDB — JSON documents, flexible schema, queries on fields.
> Wide-column: Cassandra — column families, good for time-series.
> Graph: Neo4j — nodes and edges, good for relationships/social networks.

**Q38. Compare OLTP and OLAP.**

| | OLTP | OLAP |
|-|------|------|
| Purpose | Operations | Analytics |
| Queries | Simple, many | Complex, few |
| Data | Current | Historical |
| Schema | Normalised | Star/Snowflake |
| Example | Banking system | Sales dashboard |

**Q39. Draw a star schema for a retail sales data warehouse.**
```
Facts: Sales(SaleID, DateID, ProductID, StoreID, CustomerID, Amount, Units)
Dims:
  Date(DateID, Day, Month, Quarter, Year)
  Product(ProductID, Name, Category, Brand)
  Store(StoreID, Name, City, State)
  Customer(CustomerID, Name, Age, Gender)
```

**Q40. What is SQL injection? Give example and prevention.**
> Attack: malicious SQL in user input changes query logic.
> Example: username = `' OR '1'='1` in `WHERE name='...'` returns all rows.
> Prevention: parameterised queries/prepared statements; input validation; least privilege DB accounts.

**Q41. GRANT and REVOKE. Give examples.**
```sql
GRANT SELECT, INSERT ON Student TO ali;
GRANT ALL ON Student TO admin WITH GRANT OPTION;
REVOKE INSERT ON Student FROM ali;
REVOKE ALL ON Student FROM admin CASCADE;
```

**Q42. What is RBAC? Why is it better than individual privilege assignment?**
> Roles group privileges. Users assigned to roles. When job changes, just change role — not individual privileges. Easier to manage, auditable, principle of least privilege.

---

## ✅ Master Revision Checklist

- [ ] Define: relation, tuple, attribute, domain, degree, cardinality
- [ ] Identify superkeys, candidate keys, primary key from a schema
- [ ] List four integrity constraints; explain referential integrity and its actions
- [ ] Write relational algebra: σ, π, ⋈, ∪, −
- [ ] Write all SQL join types (INNER, LEFT, RIGHT, SELF, CROSS)
- [ ] Write IN, EXISTS, NOT EXISTS, correlated subqueries
- [ ] Create and use views; explain updatable view conditions
- [ ] Use GROUP BY with HAVING; distinguish WHERE vs HAVING
- [ ] Write stored procedures and triggers
- [ ] Apply Armstrong's axioms to derive new FDs
- [ ] Compute attribute closure X⁺ step by step
- [ ] Find all candidate keys of a relation
- [ ] Identify partial dependencies → decompose to 2NF
- [ ] Identify transitive dependencies → decompose to 3NF
- [ ] Check BCNF; decompose to BCNF step by step
- [ ] Test lossless decomposition (common attributes → key of one relation)
- [ ] Apply BCNF decomposition algorithm
- [ ] Explain 4NF violation and decomposition
- [ ] State ACID properties with examples
- [ ] Identify conflicts in a schedule; draw precedence graph; test serializability
- [ ] Explain 2PL (growing phase, shrinking phase)
- [ ] Draw wait-for graph; detect and resolve deadlock
- [ ] Given a log after crash: identify UNDO/REDO transactions, state actions
- [ ] Explain WAL (Write-Ahead Logging)
- [ ] Calculate b_r (number of blocks) for a relation
- [ ] Calculate nested-loop join cost (n_r × b_s + b_r)
- [ ] Calculate block nested-loop join cost (b_r × b_s + b_r)
- [ ] Explain query optimisation heuristics (push selections early)
- [ ] Describe B+ tree structure (internal nodes, leaf nodes, linked list)
- [ ] Explain B+ tree search, insertion (overflow → split → push up)
- [ ] Compare B+ tree and hash index: when to use each
- [ ] Explain horizontal and vertical fragmentation with SQL
- [ ] Describe 2PC protocol (two phases, what if coordinator crashes)
- [ ] State CAP theorem; classify CP vs AP systems
- [ ] Describe four NoSQL types with examples and use cases
- [ ] Compare OLTP and OLAP in a table
- [ ] Design a star schema for a given scenario
- [ ] Explain roll-up, drill-down, slice, dice
- [ ] Explain SQL injection attack and prevention
- [ ] Write GRANT/REVOKE statements; explain WITH GRANT OPTION and CASCADE
- [ ] Explain RBAC; compare with DAC
