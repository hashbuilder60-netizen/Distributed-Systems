# Topics 9 & 10 — Query Processing, Optimisation & Indexing

**Status:** 🟢 Done | **Date:** Fill in when you study this

---

# PART A — Query Processing and Optimisation (Topic 9)

## Query Processing Steps ⭐

```
SQL Query
    ↓
Parser & Translator     ← check syntax, convert to relational algebra
    ↓
Relational Algebra Expression
    ↓
Query Optimiser         ← choose cheapest execution plan
    ↓
Execution Plan
    ↓
Evaluation Engine
    ↓
Query Result
```

---

## Relational Algebra Operations — Equivalence Rules ⭐⭐

The optimiser uses equivalence rules to rewrite queries into cheaper forms.

**Key rules:**

| Rule | Equivalence |
|------|------------|
| **Cascade σ** | σ(p1∧p2)(R) ≡ σp1(σp2(R)) |
| **Commutativity σ** | σp1(σp2(R)) ≡ σp2(σp1(R)) |
| **Cascade π** | πL1(πL2(R)) ≡ πL1(R) if L1⊆L2 |
| **Push σ through ⋈** | σp(R⋈S) ≡ σp(R)⋈S (if p only involves R) |
| **Commutativity ⋈** | R⋈S ≡ S⋈R |
| **Associativity ⋈** | (R⋈S)⋈T ≡ R⋈(S⋈T) |

---

## Cost Model ⭐

Cost is measured in **number of block (disk page) transfers**.

| Symbol | Meaning |
|--------|---------|
| n_r | Number of tuples in relation r |
| b_r | Number of blocks holding relation r |
| l_r | Size of each tuple in bytes |
| f_r | Blocking factor = floor(block_size / l_r) |
| V(A,r) | Number of distinct values of attribute A |

```
b_r = ceil(n_r / f_r)
```

---

## Selection Cost Estimation ⭐⭐

**Linear scan (no index):** Cost = b_r blocks

**Example:**
```
Student has n_r = 10,000 tuples, block size = 4096 bytes, tuple size = 40 bytes
f_r = floor(4096/40) = 102 tuples per block
b_r = ceil(10000/102) = 99 blocks

Linear scan cost = 99 block transfers
```

**With primary index on key:** Cost = h_i + 1 (h_i = height of index)

**With primary index on non-key:**
```
Cost = h_i + ceil(n_r / (V(A,r) × f_r))
```

**With secondary index:**
```
Cost = h_i + n_r/V(A,r)  (worst case — one block per tuple)
```

---

## Join Cost Estimation ⭐⭐

### Nested-Loop Join

For each tuple in outer relation, scan entire inner relation:

```
Cost = n_r × b_s + b_r

Where r = outer, s = inner
n_r = tuples in r, b_s = blocks in s, b_r = blocks in r
```

**Example:** Student (n=5000, b=100) join Enrols (n=10000, b=200)

```
Cost (Student outer) = 5000×200 + 100 = 1,000,100 transfers
Cost (Enrols outer) = 10000×100 + 200 = 1,000,200 transfers
→ Use Student as outer (cheaper)
```

### Block Nested-Loop Join ⭐⭐

More efficient — load blocks, not tuples:

```
Cost = b_r × b_s + b_r

(Read every block of s for each block of r)
```

**Example (same data):**
```
Cost = 100×200 + 100 = 20,100 transfers — much better!
```

### Sort-Merge Join ⭐

Sort both relations on join attribute, then merge:

```
Cost = b_r×log(b_r) + b_s×log(b_s) + b_r + b_s  (sort + merge)
```

Efficient when relations are already sorted or will be used sorted again.

### Hash Join ⭐⭐

```
Phase 1 (Build): Hash smaller relation into buckets
Phase 2 (Probe): For each tuple in larger, probe matching bucket

Cost = 3(b_r + b_s)   (typical estimate)
```

---

## Query Optimisation Heuristics ⭐

1. **Perform selections early** — reduce tuples before joins
2. **Perform projections early** — reduce attributes before joins
3. **Join smallest relations first** — minimise intermediate result sizes
4. **Use indices when available**
5. **Avoid Cartesian products**

**Example transformation:**
```
Original:  σ(Dept='CSC')(Student ⋈ Enrols)
Optimised: (σ(Dept='CSC')(Student)) ⋈ Enrols  ← select before join
```

---

# PART B — Indexing and Hashing (Topic 10)

## What is an Index?

An **index** is a data structure that speeds up data retrieval. Like a book's index — find pages without reading whole book.

**Trade-off:** Faster reads, slower writes (index must be updated on inserts/updates).

---

## Types of Indices ⭐⭐

| Type | Description |
|------|-------------|
| **Primary index** | Built on the ordering key attribute of sorted file |
| **Clustering index** | Built on non-key ordering attribute |
| **Secondary index** | Built on non-ordering attribute |
| **Dense index** | Entry for every search-key value |
| **Sparse index** | Entry only for some search-key values (file must be sorted) |

---

## B+ Tree Index ⭐⭐

The most widely used index structure in databases (MySQL, PostgreSQL, Oracle).

**Properties:**
- All data records stored at **leaf level**
- Internal nodes contain only search keys (guide search)
- Leaf nodes are **linked** (doubly linked list) — efficient range queries
- Balanced — all paths from root to leaf same length
- Order n: internal nodes have n-1 to 2n keys; leaf nodes n to 2n key-pointer pairs

**Structure:**
```
              [30 | 70]
             /    |    \
          [10|20] [40|60] [80|90]
          ↓↓↓     ↓↓↓    ↓↓↓
     Data records (leaf level, linked)
```

---

### B+ Tree Search ⭐

To find key K:
1. Start at root
2. At each internal node, compare K with keys to choose child pointer
3. Follow path to leaf
4. Search leaf for K

**Cost:** O(log_n(N)) where N = number of records, n = order

---

### B+ Tree Insertion ⭐⭐

1. Find correct leaf L
2. If L has space: insert key in sorted order
3. If L is full (overflow):
   - Split L into L and L2
   - Middle key is **pushed up** to parent
   - If parent is full, split parent too (may propagate to root)

**Example — Insert 35 into B+ tree of order 2:**
```
Before:
[20 | 40]
[10|15|20] [25|30|40] [45|50]

Leaf [25|30|40] is full. Insert 35:
Sort: 25,30,35,40 — split at middle:
L1: [25|30], L2: [35|40], push up: 35

Parent [20|40] becomes [20|35|40] — if full, split again
```

---

### B+ Tree Deletion ⭐

1. Find and remove key from leaf
2. If leaf has too few keys (underflow):
   - Try to **borrow** from sibling
   - If can't borrow: **merge** with sibling, pull down key from parent
   - If parent underflows: repeat upward

---

## Hash Index ⭐⭐

Uses a **hash function** to map search key to a bucket.

```
bucket = h(search_key) mod B   (B = number of buckets)
```

**Static hashing:**
- Fixed number of buckets
- Problem: buckets fill up → overflow chains → degraded performance

**Dynamic hashing (Extendible Hashing):**
- Directory grows as needed — splits buckets when full
- Directory doubles when needed

### Hash Index Cost:

**Equality query:** O(1) average — just hash and look up
**Range query:** O(n) — hash index useless for ranges!

**B+ tree better for range queries; hash index better for equality.**

---

## Index Comparison ⭐

| | B+ Tree | Hash Index |
|-|---------|-----------|
| Equality search | O(log n) | O(1) |
| Range search | O(log n + k) | O(n) — bad! |
| Ordered scan | Good | Bad |
| Space | Moderate | Low |
| Used for | Most queries | Equality only |

---

## Likely Exam Questions

- Describe the query processing pipeline from SQL to result.
- What is a cost model in query optimisation? What does b_r represent?
- A relation has 8,000 tuples, block size 4096 bytes, tuple size 64 bytes. Calculate b_r.
- Calculate nested-loop join cost. Which relation should be outer?
- Calculate block nested-loop join cost. Compare with nested-loop.
- What are query optimisation heuristics? Give three examples.
- What is a B+ tree? What are its properties?
- Explain B+ tree insertion. What happens when a node overflows?
- What is the difference between dense and sparse index?
- Compare B+ tree and hash index. When would you use each?
