# CSC 407 — Resources and Links

---

## Textbooks

| Title | Author | Notes |
|-------|--------|-------|
| *Database System Concepts* (7th ed) | Silberschatz, Korth & Sudarshan | The standard reference — covers everything |
| *Fundamentals of Database Systems* (7th ed) | Elmasri & Navathe | Very readable, good for normalisation |
| *Database Management Systems* (3rd ed) | Ramakrishnan & Gehrke | Excellent for query optimisation and transactions |
| *An Introduction to Database Systems* | C.J. Date | Deep theory, great for FDs and normalisation |

---

## YouTube Resources

| Resource | Topics |
|---------|--------|
| [CMU Database Group](https://www.youtube.com/@CMUDatabaseGroup) | Advanced DB — query opt, concurrency, recovery |
| [Neso Academy — DBMS](https://www.youtube.com/results?search_query=neso+academy+DBMS) | Normalisation, transactions, ER diagrams |
| [Database Star](https://www.youtube.com/results?search_query=database+star+normalisation) | Normalisation, SQL |
| [Caleb Curry — SQL](https://www.youtube.com/results?search_query=caleb+curry+SQL) | SQL queries, joins, subqueries |

---

## Online Tools

| Tool | Use |
|------|-----|
| [DB-Fiddle](https://www.db-fiddle.com) | Run SQL online (MySQL/PostgreSQL) |
| [SQLiteOnline](https://sqliteonline.com) | Quick SQL testing |
| [Vertabelo](https://vertabelo.com) | ER diagram and schema design |
| [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) | Free MongoDB playground |

---

## Key Formulas

```
f_r = floor(block_size / tuple_size)
b_r = ceil(n_r / f_r)

Nested-loop join: n_r × b_s + b_r
Block NL join:    b_r × b_s + b_r
Hash join:        ≈ 3(b_r + b_s)

Lossless: (R1∩R2) → R1 OR (R1∩R2) → R2
```

---

## Common SQL Patterns

```sql
-- Top-N per group
SELECT Name, Dept, GPA,
       RANK() OVER (PARTITION BY Dept ORDER BY GPA DESC) AS Rnk
FROM Student;

-- Running total
SELECT Date, Amount,
       SUM(Amount) OVER (ORDER BY Date) AS RunningTotal
FROM Sales;

-- Find duplicates
SELECT Name, COUNT(*) FROM Student GROUP BY Name HAVING COUNT(*) > 1;

-- Delete duplicates (keep one)
DELETE FROM Student WHERE SID NOT IN (
    SELECT MIN(SID) FROM Student GROUP BY Name
);
```
