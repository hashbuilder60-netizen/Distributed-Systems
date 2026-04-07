# Topics 3 & 4 — Functional Dependencies & Normalisation

**Status:** 🟢 Done | **Date:** Fill in when you study this

---

# PART A — Functional Dependencies (Topic 3)

## What is a Functional Dependency?

A **functional dependency (FD)** X → Y means: if two tuples agree on the values of X, they must also agree on the values of Y.

"X **determines** Y" or "Y is **functionally dependent** on X"

```
StudentID → Name          (StudentID determines Name)
StudentID → GPA
{CourseID, StudentID} → Grade    (composite determinant)
```

**Trivial FD:** Y ⊆ X (Y is a subset of X). Example: {A,B} → A
**Non-trivial FD:** Y ⊄ X. Example: StudentID → Name

---

## Armstrong's Axioms ⭐⭐

A complete and sound set of inference rules for deriving all FDs.

| Rule | Name | Statement |
|------|------|-----------|
| **A1** | Reflexivity | If Y ⊆ X, then X → Y |
| **A2** | Augmentation | If X → Y, then XZ → YZ |
| **A3** | Transitivity | If X → Y and Y → Z, then X → Z |

**Derived rules (provable from axioms):**

| Rule | Name | Statement |
|------|------|-----------|
| **A4** | Union | If X→Y and X→Z, then X→YZ |
| **A5** | Decomposition | If X→YZ, then X→Y and X→Z |
| **A6** | Pseudotransitivity | If X→Y and WY→Z, then WX→Z |

---

## Attribute Closure ⭐⭐

The **closure of X** (written X⁺) is the set of all attributes functionally determined by X.

**Algorithm to compute X⁺:**
```
closure = X
repeat:
    for each FD A → B in F:
        if A ⊆ closure:
            closure = closure ∪ B
until no change
```

---

### Closure Example 1 ⭐⭐

**FDs:** A→B, B→C, C→D, A→E

**Find A⁺:**
```
Start:  closure = {A}
Step 1: A→B applies (A ⊆ {A}) → closure = {A,B}
Step 2: B→C applies (B ⊆ {A,B}) → closure = {A,B,C}
Step 3: C→D applies (C ⊆ {A,B,C}) → closure = {A,B,C,D}
Step 4: A→E applies (A ⊆ {A,B,C,D}) → closure = {A,B,C,D,E}
No more FDs apply.

A⁺ = {A, B, C, D, E}
```

Since A⁺ contains all attributes, **A is a candidate key**.

---

### Closure Example 2 ⭐⭐

**Relation:** R(A, B, C, D, E)
**FDs:** AB→C, C→D, D→E, E→A

**Find (AB)⁺:**
```
Start: closure = {A, B}
AB→C: AB ⊆ {A,B} → closure = {A,B,C}
C→D:  C ⊆ {A,B,C} → closure = {A,B,C,D}
D→E:  D ⊆ {A,B,C,D} → closure = {A,B,C,D,E}
E→A:  E ⊆ {A,B,C,D,E} → already has A

(AB)⁺ = {A,B,C,D,E} — AB is a candidate key!
```

**Find C⁺:**
```
Start: closure = {C}
C→D: → {C,D}
D→E: → {C,D,E}
E→A: → {A,C,D,E}
No more apply (AB→C needs B which we don't have)

C⁺ = {A,C,D,E}  — C is NOT a candidate key (missing B)
```

---

## Canonical Cover (Minimal Cover) ⭐⭐

A **canonical cover Fc** is a minimal set of FDs equivalent to F (derives all the same FDs).

**Steps to find canonical cover:**
1. **Right-hand side simplification:** Split all FDs so RHS has one attribute
2. **Left-hand side simplification:** Remove redundant attributes from LHS
3. **Remove redundant FDs:** Remove any FD that can be derived from others

---

### Canonical Cover Example ⭐

**FDs:** A→BC, B→C, AB→C

**Step 1 — Split RHS:**
- A→B, A→C, B→C, AB→C

**Step 2 — Simplify LHS of AB→C:**
- Can A alone derive C? A⁺ = {A,B,C} (using A→B, B→C) — yes! C ∈ A⁺
- So AB→C is redundant with A→C

**Step 3 — Remove redundant FDs:**
- Remove AB→C (redundant — A→C already covers it)
- Check if A→C is redundant given A→B, B→C:
  - Without A→C: A⁺ = {A}→B→C — C still derived! So A→C is redundant.

**Canonical cover: {A→B, B→C}**

---

## Finding Candidate Keys ⭐⭐

**Algorithm:**
1. Compute X⁺ for each possible set of attributes
2. X is a candidate key if: (a) X⁺ = all attributes, AND (b) no proper subset of X satisfies (a)

**Shortcut:**
- Attributes that never appear on RHS of any FD MUST be in every candidate key
- Attributes that never appear on LHS of any FD CANNOT be in any candidate key

---

# PART B — Normalisation (Topic 4)

## Why Normalise?

Poor schema design causes **anomalies:**
- **Insertion anomaly:** Can't insert data without other data
- **Deletion anomaly:** Deleting one fact deletes another unintended fact
- **Update anomaly:** Updating one fact requires updating many rows

**Normalisation** eliminates these by decomposing relations into smaller, well-structured ones.

---

## First Normal Form (1NF) ⭐⭐

**A relation is in 1NF if:**
- All attributes contain **atomic (indivisible)** values
- No repeating groups or arrays
- Each column has a unique name
- Order of rows/columns doesn't matter

**Violation — non-atomic values:**
```
Student(SID, Name, Courses)
1001, Ali, {Math, CSC, Physics}   ← VIOLATES 1NF (multi-valued)
```

**Fix:**
```
Student(SID, Name, Course)
1001, Ali, Math
1001, Ali, CSC
1001, Ali, Physics
```

---

## Second Normal Form (2NF) ⭐⭐

**A relation is in 2NF if:**
- It is in 1NF, AND
- Every non-key attribute is **fully functionally dependent** on the entire primary key (no partial dependencies)

**Partial dependency:** Non-key attribute depends on only part of a composite key.

**Only relevant when the primary key is composite.**

### 2NF Violation Example ⭐⭐

```
Enrolment(StudentID, CourseID, Grade, CourseName, StudentName)
Primary key: {StudentID, CourseID}

FDs:
{StudentID, CourseID} → Grade       ← full dependency ✓
CourseID → CourseName               ← PARTIAL (only part of PK) ✗
StudentID → StudentName             ← PARTIAL (only part of PK) ✗
```

**Fix — decompose into:**
```
Enrolment(StudentID, CourseID, Grade)        PK: {StudentID, CourseID}
Course(CourseID, CourseName)                 PK: {CourseID}
Student(StudentID, StudentName)              PK: {StudentID}
```

---

## Third Normal Form (3NF) ⭐⭐

**A relation is in 3NF if:**
- It is in 2NF, AND
- No **transitive dependencies** — non-key attribute does not depend on another non-key attribute

**Transitive dependency:** A → B → C (where B is non-key, A is key)

### 3NF Violation Example ⭐⭐

```
Student(StudentID, Name, DeptID, DeptName, DeptHead)
Primary key: {StudentID}

FDs:
StudentID → DeptID             ← direct ✓
DeptID → DeptName              ← TRANSITIVE via DeptID ✗
DeptID → DeptHead              ← TRANSITIVE via DeptID ✗
```

**Fix — decompose into:**
```
Student(StudentID, Name, DeptID)      PK: {StudentID}
Department(DeptID, DeptName, DeptHead) PK: {DeptID}
```

---

## Boyce-Codd Normal Form (BCNF) ⭐⭐

**A relation is in BCNF if:**
- For every non-trivial FD X → Y, X must be a **superkey**

BCNF is stricter than 3NF. Every relation in BCNF is automatically in 3NF, but not vice versa.

### 3NF but NOT BCNF Example ⭐⭐

```
CourseTeacher(Student, Course, Teacher)
PK: {Student, Course}

FDs:
{Student, Course} → Teacher    ← Teacher is determined by Student+Course
Teacher → Course               ← Teacher alone determines Course

Is it in 3NF? Yes — Teacher is not a non-key attribute causing transitive dependency.
Is it in BCNF? NO — Teacher → Course, but Teacher is NOT a superkey.
```

**Fix — decompose into:**
```
TeacherCourse(Teacher, Course)      PK: {Teacher}
StudentTeacher(Student, Teacher)    PK: {Student, Teacher}
```

**Note:** BCNF decomposition may lose some FDs. 3NF decomposition always preserves all FDs.

---

## Full Normalisation Worked Example ⭐⭐

**Original relation:**
```
OrderInfo(OrderID, CustomerID, CustomerName, CustomerCity,
          ProductID, ProductName, Qty, UnitPrice)

Primary key: {OrderID, ProductID}
FDs:
{OrderID, ProductID} → Qty
OrderID → CustomerID
CustomerID → CustomerName, CustomerCity
ProductID → ProductName, UnitPrice
```

**Check 1NF:** Atomic values — Yes ✓

**Check 2NF:**
- Qty: depends on {OrderID, ProductID} — fully dependent ✓
- CustomerID: depends on OrderID alone — **PARTIAL** ✗
- CustomerName, CustomerCity: depend on OrderID alone (via CustomerID) — **PARTIAL** ✗
- ProductName, UnitPrice: depend on ProductID alone — **PARTIAL** ✗

**Decompose to 2NF:**
```
OrderProduct(OrderID, ProductID, Qty)         PK: {OrderID, ProductID}
Order(OrderID, CustomerID)                    PK: {OrderID}
Product(ProductID, ProductName, UnitPrice)    PK: {ProductID}
Customer(CustomerID, CustomerName, CustomerCity) PK: {CustomerID}
```

**Check 3NF on each:**
- OrderProduct: no transitive deps ✓
- Order: OrderID→CustomerID, no transitive dep ✓
- Product: no transitive deps ✓
- Customer: CustomerID→CustomerName, CustomerID→CustomerCity — all direct from PK ✓

**All relations now in 3NF (and BCNF)!**

---

## Normalisation Summary ⭐

| Form | Requirement |
|------|-------------|
| **1NF** | Atomic values only |
| **2NF** | 1NF + No partial dependencies (on composite PK) |
| **3NF** | 2NF + No transitive dependencies |
| **BCNF** | Every determinant is a superkey |

---

## Likely Exam Questions

- What is a functional dependency? Give examples.
- State Armstrong's three axioms with examples.
- Compute A⁺ given a set of FDs. Is A a candidate key?
- Find all candidate keys for R(A,B,C,D,E) with given FDs.
- What is a partial dependency? Give an example.
- What is a transitive dependency? Give an example.
- Describe and give example of each normalisation level: 1NF, 2NF, 3NF, BCNF.
- Given a relation with FDs, decompose to 3NF step by step.
- Given a relation, determine if it is in BCNF. If not, decompose it.
- What anomalies does normalisation solve?
