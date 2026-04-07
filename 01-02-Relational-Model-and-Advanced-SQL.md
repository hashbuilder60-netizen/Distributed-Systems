# Topics 1 & 2 — Relational Model Review & Advanced SQL

**Status:** 🟢 Done | **Date:** Fill in when you study this

---

# PART A — Relational Model Review (Topic 1)

## Key Terminology ⭐

| Term | Definition |
|------|-----------|
| **Relation** | A table with rows and columns |
| **Tuple** | A row in a relation |
| **Attribute** | A column in a relation |
| **Domain** | Set of allowed values for an attribute |
| **Degree** | Number of attributes in a relation |
| **Cardinality** | Number of tuples in a relation |
| **Schema** | The structure/definition of a relation: R(A₁, A₂, ..., Aₙ) |
| **Instance** | The actual data in a relation at a point in time |

---

## Types of Keys ⭐⭐

| Key Type | Definition |
|----------|-----------|
| **Superkey** | Any set of attributes that uniquely identifies each tuple |
| **Candidate key** | Minimal superkey — no subset is also a superkey |
| **Primary key** | Chosen candidate key — cannot be NULL |
| **Foreign key** | Attribute(s) that reference the primary key of another relation |
| **Composite key** | Primary key made up of more than one attribute |
| **Alternate key** | Candidate key not chosen as primary key |

### Example:

```
Student(StudentID, Email, Name, Phone)

Superkeys: {StudentID}, {Email}, {StudentID, Email}, {StudentID, Name}, ...
Candidate keys: {StudentID}, {Email}    ← minimal superkeys
Primary key: {StudentID}                ← chosen
Alternate key: {Email}
```

---

## Integrity Constraints ⭐⭐

| Constraint | Description |
|------------|-------------|
| **Domain constraint** | Attribute values must be from its domain |
| **Key constraint** | Primary key must be unique |
| **Entity integrity** | Primary key cannot be NULL |
| **Referential integrity** | Foreign key must match an existing primary key (or be NULL) |

### Referential Integrity Actions:

When a referenced tuple is deleted/updated:
| Action | Description |
|--------|-------------|
| **RESTRICT** | Reject the delete/update |
| **CASCADE** | Delete/update all referencing tuples |
| **SET NULL** | Set foreign key to NULL |
| **SET DEFAULT** | Set foreign key to default value |

---

## Relational Algebra ⭐⭐

The formal query language for relational databases.

| Operation | Symbol | Description |
|-----------|--------|-------------|
| **Select** | σ | Filter tuples by condition |
| **Project** | π | Select specific attributes |
| **Union** | ∪ | All tuples from both relations |
| **Intersection** | ∩ | Tuples in both relations |
| **Difference** | − | Tuples in first but not second |
| **Cartesian product** | × | All combinations of tuples |
| **Join** | ⋈ | Combine related tuples |
| **Rename** | ρ | Rename relation or attributes |
| **Division** | ÷ | Find tuples related to all in another |

### Examples:

```
Student(SID, Name, Dept, GPA)
Course(CID, Title, Credits)
Enrols(SID, CID, Grade)

-- Select all students in CSC dept:
σ(Dept='CSC')(Student)

-- Project only Name and GPA:
π(Name, GPA)(Student)

-- Students in CSC with GPA > 3.5:
σ(Dept='CSC' ∧ GPA>3.5)(Student)

-- Natural join Student and Enrols:
Student ⋈ Enrols

-- Students who enrol in course C001:
π(Name)(σ(CID='C001')(Student ⋈ Enrols))
```

---

# PART B — Advanced SQL (Topic 2)

## SQL Joins ⭐⭐

### INNER JOIN
Returns only matching rows from both tables.
```sql
SELECT s.Name, e.CID, e.Grade
FROM Student s
INNER JOIN Enrols e ON s.SID = e.SID;
```

### LEFT (OUTER) JOIN
Returns all rows from left table, matched rows from right (NULL if no match).
```sql
SELECT s.Name, e.CID
FROM Student s
LEFT JOIN Enrols e ON s.SID = e.SID;
-- Students who haven't enrolled will show NULL for CID
```

### RIGHT (OUTER) JOIN
Returns all rows from right table, matched from left.
```sql
SELECT s.Name, e.CID
FROM Student s
RIGHT JOIN Enrols e ON s.SID = e.SID;
```

### FULL OUTER JOIN
Returns all rows from both tables.
```sql
SELECT s.Name, e.CID
FROM Student s
FULL OUTER JOIN Enrols e ON s.SID = e.SID;
```

### CROSS JOIN
Cartesian product — every combination.
```sql
SELECT s.Name, c.Title
FROM Student s CROSS JOIN Course c;
```

### SELF JOIN
Join a table with itself.
```sql
-- Find employees and their managers
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employee e
JOIN Employee m ON e.ManagerID = m.EmpID;
```

---

## Subqueries ⭐⭐

### Scalar Subquery (returns one value)
```sql
-- Find students with GPA above average
SELECT Name, GPA
FROM Student
WHERE GPA > (SELECT AVG(GPA) FROM Student);
```

### IN Subquery
```sql
-- Students enrolled in 'Database' course
SELECT Name FROM Student
WHERE SID IN (
    SELECT SID FROM Enrols
    WHERE CID IN (
        SELECT CID FROM Course WHERE Title = 'Database'
    )
);
```

### EXISTS Subquery
```sql
-- Students who have enrolled in at least one course
SELECT Name FROM Student s
WHERE EXISTS (
    SELECT 1 FROM Enrols e WHERE e.SID = s.SID
);
```

### NOT EXISTS
```sql
-- Students who have NOT enrolled in any course
SELECT Name FROM Student s
WHERE NOT EXISTS (
    SELECT 1 FROM Enrols e WHERE e.SID = s.SID
);
```

### Correlated Subquery
```sql
-- Students with GPA higher than their department average
SELECT Name, GPA, Dept
FROM Student s1
WHERE GPA > (
    SELECT AVG(GPA) FROM Student s2
    WHERE s2.Dept = s1.Dept   -- correlated: references outer query
);
```

### ALL and ANY
```sql
-- Students with GPA higher than ALL students in CSC dept
SELECT Name FROM Student
WHERE GPA > ALL (SELECT GPA FROM Student WHERE Dept='CSC');

-- Students with GPA higher than ANY student in CSC dept
SELECT Name FROM Student
WHERE GPA > ANY (SELECT GPA FROM Student WHERE Dept='CSC');
```

---

## Views ⭐⭐

A **view** is a virtual table defined by a query — stored as a definition, not data.

```sql
-- Create a view
CREATE VIEW CSC_Students AS
SELECT SID, Name, GPA
FROM Student
WHERE Dept = 'CSC';

-- Use the view like a table
SELECT * FROM CSC_Students WHERE GPA > 3.0;

-- Drop the view
DROP VIEW CSC_Students;
```

**Updatable views:** Views can be updated only if:
- Based on a single table
- No aggregation, GROUP BY, DISTINCT
- No subqueries in SELECT

---

## Aggregate Functions and GROUP BY ⭐⭐

```sql
SELECT Dept,
       COUNT(*) AS NumStudents,
       AVG(GPA) AS AvgGPA,
       MAX(GPA) AS MaxGPA,
       MIN(GPA) AS MinGPA,
       SUM(Credits) AS TotalCredits
FROM Student
GROUP BY Dept
HAVING AVG(GPA) > 3.0   -- filter on groups (like WHERE but for aggregates)
ORDER BY AvgGPA DESC;
```

**WHERE vs HAVING:**
- **WHERE** filters individual rows BEFORE grouping
- **HAVING** filters groups AFTER grouping

---

## Stored Procedures ⭐

A named, reusable block of SQL stored in the database.

```sql
-- Create stored procedure
CREATE PROCEDURE GetStudentsByDept(IN dept_name VARCHAR(50))
BEGIN
    SELECT SID, Name, GPA
    FROM Student
    WHERE Dept = dept_name
    ORDER BY GPA DESC;
END;

-- Call the procedure
CALL GetStudentsByDept('CSC');
```

---

## Triggers ⭐

Automatically execute SQL in response to INSERT, UPDATE, or DELETE.

```sql
CREATE TRIGGER CheckGPA
BEFORE INSERT ON Student
FOR EACH ROW
BEGIN
    IF NEW.GPA < 0 OR NEW.GPA > 4.0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid GPA value';
    END IF;
END;
```

---

## Window Functions ⭐

Perform calculations across related rows without collapsing them.

```sql
-- Rank students within each department by GPA
SELECT Name, Dept, GPA,
       RANK() OVER (PARTITION BY Dept ORDER BY GPA DESC) AS DeptRank,
       ROW_NUMBER() OVER (ORDER BY GPA DESC) AS OverallRank
FROM Student;
```

---

## Common Table Expressions (CTEs) ⭐

```sql
WITH HighGPA AS (
    SELECT SID, Name, GPA
    FROM Student
    WHERE GPA > 3.5
)
SELECT h.Name, e.CID
FROM HighGPA h
JOIN Enrols e ON h.SID = e.SID;
```

---

## Likely Exam Questions

- Define: relation, tuple, attribute, domain, degree, cardinality.
- List and explain four types of keys with examples.
- What are the four integrity constraints? Explain referential integrity.
- Write relational algebra for: (a) select all students in CSC dept, (b) find names of students who took course C001.
- Write SQL for an inner join, left join, and self join.
- Write a correlated subquery to find students with GPA above their department average.
- What is a view? Create a view for active students. When can a view be updated?
- What is the difference between WHERE and HAVING?
- Write a stored procedure that takes a department name and returns all students.
- Write a trigger to validate data before insert.
