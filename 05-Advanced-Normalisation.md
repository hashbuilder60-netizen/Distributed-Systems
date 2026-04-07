# Topic 5 — Advanced Normalisation: 4NF, 5NF & Decomposition Properties

**Status:** 🟢 Done | **Date:** Fill in when you study this

---

## Lossless Decomposition ⭐⭐

A decomposition of R into R1 and R2 is **lossless** (lossless-join) if:

```
R1 ⋈ R2 = R     (natural join gives back the original)
```

**Test for lossless decomposition:**
The decomposition {R1, R2} is lossless if and only if at least one of the following FDs holds:
- R1 ∩ R2 → R1 (common attributes determine R1)
- R1 ∩ R2 → R2 (common attributes determine R2)

In other words, the **common attributes must form a candidate key** of at least one of R1 or R2.

---

### Lossless Decomposition Example ⭐⭐

**R(A, B, C, D)** with FDs: A→B, B→C, C→D

**Decomposition 1:** R1(A,B,C), R2(C,D)
- Common: {C}
- Does C → R1(A,B,C)? No (C doesn't determine A or B)
- Does C → R2(C,D)? Yes! C→D, so C is key of R2
- **LOSSLESS ✓**

**Decomposition 2:** R1(A,B), R2(C,D)
- Common: {} (no common attributes)
- Cannot reconstruct R — **LOSSY ✗**

**Decomposition 3:** R1(A,B,C), R2(A,C,D)
- Common: {A,C}
- Does AC → R1? A→B and A→C so AC⁺={A,B,C} — yes, AC determines R1 ✓
- **LOSSLESS ✓**

---

### Lossless Test — Worked Example ⭐

**R(Student, Course, Teacher)** with FD: Teacher→Course

**Decomposition:** R1(Teacher, Course), R2(Student, Teacher)
- Common: {Teacher}
- Teacher → Course → Teacher determines R1(Teacher,Course) ✓
- **LOSSLESS ✓**

---

## Dependency Preservation ⭐⭐

A decomposition **preserves dependencies** if the union of the FDs projected onto each relation is equivalent to the original set of FDs.

**Why it matters:** If FDs aren't preserved, we can't enforce them without joining tables — expensive.

**BCNF may sacrifice dependency preservation; 3NF always preserves dependencies.**

---

## Multi-Valued Dependencies ⭐⭐

A **multi-valued dependency (MVD)** X →→ Y means: for each value of X, the set of Y values is independent of the other attributes.

**Example:**
```
Employee(EmpID, Skill, Language)
```
If an employee with EmpID=E1 has skills {Python, Java} and languages {English, French}, then ALL combinations exist:
```
(E1, Python, English)
(E1, Python, French)
(E1, Java, English)
(E1, Java, French)
```

This means: EmpID →→ Skill and EmpID →→ Language

**MVDs cause redundancy even in BCNF relations.**

---

## Fourth Normal Form (4NF) ⭐⭐

**A relation is in 4NF if:**
- It is in BCNF, AND
- For every non-trivial MVD X →→ Y, X must be a superkey

### 4NF Violation Example:

```
EmpSkillLang(EmpID, Skill, Language)
PK: {EmpID, Skill, Language}

MVDs: EmpID →→ Skill, EmpID →→ Language
EmpID is NOT a superkey → VIOLATES 4NF
```

**Fix — decompose into:**
```
EmpSkill(EmpID, Skill)       PK: {EmpID, Skill}
EmpLang(EmpID, Language)     PK: {EmpID, Language}
```

---

## Fifth Normal Form (5NF) / Project-Join Normal Form ⭐

**A relation is in 5NF if:**
- It is in 4NF, AND
- Every join dependency is implied by the candidate keys

5NF eliminates **join dependencies** — cases where a relation can be decomposed into 3+ relations and reconstructed by joining them.

5NF is rarely needed in practice — most databases stop at 3NF or BCNF.

---

## 3NF Synthesis Algorithm ⭐⭐

Standard algorithm to decompose into 3NF while preserving all FDs and ensuring lossless join:

**Steps:**
1. Find the **canonical cover Fc** of the FDs
2. For each FD X→Y in Fc, create relation R(X, Y)
3. If no relation contains a candidate key of the original R, add a relation containing a candidate key
4. Eliminate any relation that is a subset of another

---

### 3NF Synthesis Example ⭐⭐

**R(A,B,C,D,E)** with FDs: AB→C, C→B, C→D, D→E

**Step 1 — Canonical cover:**
- AB→C: check if B is needed: A⁺ (without B) = {A} — C not derivable, so B is needed
- Keep all: AB→C, C→B, C→D, D→E

**Step 2 — Create relations:**
- R1(A,B,C)  from AB→C
- R2(B,C)    from C→B  [note: C is the determinant]
- R3(C,D)    from C→D
- R4(D,E)    from D→E

**Step 3 — Find candidate keys of R:**
- What attributes never appear on RHS? A (A is never determined by others)
- A must be in every candidate key
- Try AB: (AB)⁺ = {A,B,C,D,E} — all attributes ✓ → AB is a candidate key

**Step 4 — Check if any R1...R4 contains candidate key AB:**
- R1(A,B,C) contains AB ✓ — no need to add separate relation

**Final 3NF decomposition:**
- R1(A,B,C), R2(B,C), R3(C,D), R4(D,E)
- Note: R2(B,C) ⊆ R1(A,B,C)? No — R2 has different schema, keep it.

---

## BCNF Decomposition Algorithm ⭐⭐

```
result = {R}
while some Ri in result is not in BCNF:
    find FD X→Y that violates BCNF in Ri
        (X is not a superkey of Ri)
    decompose Ri into:
        R1 = X ∪ Y      (the FD relation)
        R2 = Ri - Y     (everything else)
    replace Ri with R1 and R2
```

### BCNF Decomposition Example ⭐⭐

**R(A,B,C,D)** with FDs: AB→C, C→D, D→B

**Step 1:** Find candidate keys.
- AB⁺: AB→C→D→B, so (AB)⁺={A,B,C,D} ✓ AB is a CK
- AD⁺: AD→? D→B, so AD⁺={A,D,B}→AB→C, so {A,B,C,D} ✓ AD is a CK

**Step 2:** Check BCNF.
- AB→C: AB is a superkey ✓
- C→D: Is C a superkey? C⁺={C,D,B} — not all attributes (missing A) ✗ VIOLATES BCNF
- D→B: Is D a superkey? D⁺={D,B} — not all ✗ VIOLATES BCNF

**Step 3:** Decompose on C→D:
- R1(C,D) — contains C→D ✓
- R2(A,B,C) — remaining (R minus D, keep C since it's the determinant)

**Step 4:** Check R2(A,B,C).
- FDs in R2: AB→C (AB is PK of R2)
- Check C→D: D not in R2, skip
- Check D→B: D not in R2, skip
- R2 is in BCNF ✓

**Step 5:** Check R1(C,D).
- FDs: C→D (C is superkey of R1) ✓
- R1 is in BCNF ✓

**Final BCNF: R1(C,D), R2(A,B,C)**

---

## Normalisation Hierarchy ⭐

```
1NF
 ↓ eliminate partial dependencies
2NF
 ↓ eliminate transitive dependencies
3NF
 ↓ every determinant is a superkey
BCNF
 ↓ eliminate multi-valued dependencies
4NF
 ↓ eliminate join dependencies
5NF
```

Each level is a subset of the previous.

---

## Likely Exam Questions

- What is a lossless decomposition? How do you test for it?
- Prove that a given decomposition is lossless (or lossy).
- What is dependency preservation? Why is it important?
- What is a multi-valued dependency? Give an example.
- What is 4NF? Give a violation example and decompose to 4NF.
- Apply the 3NF synthesis algorithm to a given relation with FDs.
- Apply the BCNF decomposition algorithm to a given relation. Show each step.
- What is the difference between 3NF and BCNF decomposition?
