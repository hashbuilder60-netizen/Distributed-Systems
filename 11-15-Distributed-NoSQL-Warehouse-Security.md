# Topics 11–15 — Distributed Databases, NoSQL, Data Warehousing & Security

**Status:** 🟢 Done | **Date:** Fill in when you study this

---

# PART A — Distributed Databases (Topic 11)

## What is a Distributed Database?

A **distributed database (DDB)** is a collection of multiple, logically interrelated databases distributed over a computer network.

**Appears to users as a single database** — distribution is transparent.

---

## Advantages and Disadvantages ⭐

**Advantages:**
- Improved performance (local data access)
- Improved availability (site failure doesn't stop all)
- Scalability — add sites as data grows
- Reflects organisational structure (branches in different cities)

**Disadvantages:**
- More complex to design and manage
- Security concerns across sites
- Network failures — partial availability
- Consistency challenges

---

## Distribution Transparency ⭐⭐

Users don't need to know where data is stored:

| Transparency | Description |
|-------------|-------------|
| **Location transparency** | Query same way regardless of data location |
| **Replication transparency** | Unaware that data is replicated |
| **Fragmentation transparency** | Unaware that data is split across sites |

---

## Fragmentation ⭐⭐

Dividing a relation into fragments stored at different sites.

### Horizontal Fragmentation

Split by rows — each fragment is a subset of tuples.

```sql
-- Original: Employee(EmpID, Name, Dept, Salary, City)

-- Fragment 1 (Lagos site): Lagos employees
σ(City='Lagos')(Employee)

-- Fragment 2 (Abuja site): Abuja employees
σ(City='Abuja')(Employee)
```

**Reconstruction:** UNION of all fragments = original relation

**Correctness conditions:**
- **Completeness:** Every tuple in original appears in at least one fragment
- **Disjointness:** No tuple appears in more than one fragment
- **Reconstruction:** UNION gives back original

### Vertical Fragmentation

Split by columns — each fragment contains a subset of attributes.

```sql
-- Fragment 1: Personal info
π(EmpID, Name, City)(Employee)

-- Fragment 2: Work info
π(EmpID, Dept, Salary)(Employee)
```

**Key:** EmpID must appear in all vertical fragments for reconstruction.
**Reconstruction:** NATURAL JOIN of all fragments = original

### Mixed (Hybrid) Fragmentation

Combination of horizontal and vertical fragmentation.

---

## Replication ⭐⭐

Storing copies of data at multiple sites.

| Strategy | Description |
|----------|-------------|
| **Full replication** | Entire DB at every site — high read performance, difficult updates |
| **No replication** | Each fragment at exactly one site — simple, vulnerable |
| **Partial replication** | Some fragments replicated, others not — balance |

**Primary copy approach:** One copy is the "master" — updates go there first.

---

## Distributed Query Processing ⭐

**Semi-join** optimisation — reduces data transfer:
```
To compute R ⋈ S across sites:
1. Send π(join-attr)(R) to S's site
2. Compute SJ = S ⋈ π(join-attr)(R) at S's site
3. Send SJ back to R's site
4. Compute final join
Saves transferring all of S if SJ is much smaller
```

---

## Distributed Transactions and 2PC ⭐⭐

**Two-Phase Commit (2PC)** protocol ensures atomicity across sites:

**Phase 1 — Prepare:**
```
Coordinator → "PREPARE" → all participants
Participants vote YES (ready to commit) or NO (must abort)
```

**Phase 2 — Commit or Abort:**
```
If ALL voted YES:
    Coordinator → "COMMIT" → all participants
If ANY voted NO:
    Coordinator → "ABORT" → all participants
```

**Problem:** If coordinator crashes after Phase 1 — participants may wait indefinitely (blocking protocol).

---

# PART B — Object-Relational Databases (Topic 12)

## Object-Relational Features ⭐

SQL3 / SQL:1999 introduced object-relational features:

| Feature | Description |
|---------|-------------|
| **User-defined types (UDTs)** | Create custom data types |
| **Row types** | Structured types as column values |
| **Nested tables** | Table within a column |
| **Object identity (OID)** | Unique identifier for objects |
| **Inheritance** | Type hierarchies |
| **Methods** | Functions associated with types |

```sql
-- Create a user-defined type
CREATE TYPE Address AS (
    street VARCHAR(50),
    city VARCHAR(30),
    country VARCHAR(30)
);

-- Use in table
CREATE TABLE Employee (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    HomeAddress Address    -- column of type Address
);
```

---

# PART C — NoSQL Databases (Topic 13)

## What is NoSQL?

"Not Only SQL" — databases designed for flexibility, scalability, and performance beyond what relational databases offer.

**Key characteristics:**
- Schema-less or flexible schema
- Horizontal scalability (scale out)
- High availability
- Trade off some ACID guarantees for performance

---

## CAP Theorem ⭐⭐

A distributed system can guarantee at most **TWO of THREE** properties:

| Property | Description |
|----------|-------------|
| **Consistency (C)** | Every read receives the most recent write |
| **Availability (A)** | Every request receives a response (not necessarily most recent) |
| **Partition tolerance (P)** | System continues despite network partitions |

**Real-world:** Network partitions always happen, so choose C or A:
- **CP systems:** Consistent but may be unavailable (HBase, Zookeeper)
- **AP systems:** Always available but may return stale data (Cassandra, DynamoDB)
- **CA:** Only possible without partitions — traditional RDBMS (local only)

---

## NoSQL Types ⭐⭐

### 1. Key-Value Stores
Simplest model — key maps to a value (any data).

```
SET user:1001 '{"name":"Ali","age":25}'
GET user:1001
```

**Examples:** Redis, DynamoDB, Riak
**Use cases:** Caching, session management, shopping carts

### 2. Document Stores
Store semi-structured documents (JSON/XML).

```json
// MongoDB document
{
    "_id": "1001",
    "name": "Ali",
    "courses": ["CSC407", "CSC409"],
    "address": {
        "city": "Ilorin",
        "state": "Kwara"
    }
}
```

**Examples:** MongoDB, CouchDB, Firestore
**Use cases:** Content management, e-commerce, user profiles

### 3. Column-Family Stores (Wide-Column)
Data stored in column families — good for sparse data.

```
Row: user_1001
  personal: {name: "Ali", age: 25}
  academic: {gpa: 3.8, level: 400}
  courses: {csc407: "A", csc409: "B"}
```

**Examples:** Apache Cassandra, HBase, Google Bigtable
**Use cases:** IoT data, time-series, large-scale analytics

### 4. Graph Databases
Stores data as nodes and edges (relationships).

```
(Ali) -[ENROLLED_IN]-> (CSC407)
(Ali) -[FRIEND_OF]-> (Bello)
(CSC407) -[TAUGHT_BY]-> (Dr. Yusuf)
```

**Examples:** Neo4j, Amazon Neptune, ArangoDB
**Use cases:** Social networks, recommendation engines, fraud detection

---

## NoSQL vs Relational ⭐

| | Relational | NoSQL |
|-|-----------|-------|
| Schema | Fixed, rigid | Flexible, dynamic |
| Scaling | Vertical (bigger server) | Horizontal (more servers) |
| ACID | Full ACID | Often BASE |
| Query | SQL (powerful) | Limited (key-based) |
| Joins | Easy | Difficult/avoided |
| Use case | Structured, consistent data | Big data, high velocity |

**BASE (NoSQL alternative to ACID):**
- **B**asically Available
- **S**oft state
- **E**ventually consistent

---

# PART D — Data Warehousing and OLAP (Topic 14)

## OLTP vs OLAP ⭐⭐

| | OLTP | OLAP |
|-|------|------|
| Purpose | Day-to-day operations | Decision support, analytics |
| Queries | Simple, short, many | Complex, long, few |
| Data | Current | Historical (years) |
| Users | Thousands | Dozens of analysts |
| Update | Frequent | Rare (batch load) |
| Examples | Banking, e-commerce | Business intelligence |

---

## Data Warehouse ⭐

A **data warehouse** is a central repository of integrated data from multiple sources, optimised for analysis.

**ETL (Extract, Transform, Load):**
```
Source systems → [Extract] → [Transform] → [Load] → Data Warehouse
```

---

## Star Schema ⭐⭐

The most common data warehouse schema:
- **Fact table:** Central table with measures (sales amount, quantity)
- **Dimension tables:** Surrounding tables with descriptive attributes

```
          [Time Dim]
               |
[Product Dim]─[Sales Fact]─[Customer Dim]
               |
          [Location Dim]
```

**Example:**
```sql
-- Fact table
Sales(SaleID, TimeID, ProductID, CustomerID, LocationID, Amount, Quantity)

-- Dimension tables
Time(TimeID, Date, Month, Quarter, Year)
Product(ProductID, Name, Category, Brand)
Customer(CustomerID, Name, Age, Gender)
Location(LocationID, City, State, Country)
```

---

## Snowflake Schema ⭐

Extension of star schema where dimension tables are normalised.

```
Brand ─→ Product Dim ─→ Sales Fact ─→ Customer ─→ City ─→ Country
```

**Star vs Snowflake:**
- Star: denormalised dimensions — faster queries, more storage
- Snowflake: normalised dimensions — slower queries, less storage

---

## Data Cube and OLAP Operations ⭐⭐

A **data cube** allows multi-dimensional analysis.

| Operation | Description |
|-----------|-------------|
| **Roll-up** | Aggregate to higher level (day → month → year) |
| **Drill-down** | Go to more detail (year → quarter → month → day) |
| **Slice** | Select one value for one dimension (fix Year=2024) |
| **Dice** | Select range of values for multiple dimensions |
| **Pivot** | Rotate the cube — change viewing perspective |

---

# PART E — Database Security (Topic 15)

## Security Threats ⭐

| Threat | Description |
|--------|-------------|
| **Unauthorised access** | Users accessing data they shouldn't |
| **SQL injection** | Malicious SQL embedded in input |
| **Inference attack** | Deriving sensitive info from aggregate queries |
| **Data breaches** | Theft of data |
| **Privilege escalation** | Gaining higher access than authorised |

---

## Access Control ⭐⭐

### Discretionary Access Control (DAC)

Owner grants/revokes privileges to specific users.

```sql
-- Grant privileges
GRANT SELECT, INSERT ON Student TO user_ali;
GRANT ALL PRIVILEGES ON Student TO admin_user WITH GRANT OPTION;

-- Revoke privileges
REVOKE INSERT ON Student FROM user_ali;
```

**GRANT OPTION:** Allows user to grant the privilege to others.

**CASCADE:** Revoking privilege also revokes from those the user granted to.

### Mandatory Access Control (MAC)

Security levels assigned to data and users. User can only access data at their level or below.

**Levels:** Top Secret > Secret > Confidential > Unclassified

### Role-Based Access Control (RBAC) ⭐

Privileges assigned to **roles**, roles assigned to users.

```sql
CREATE ROLE lecturer;
GRANT SELECT ON Student TO lecturer;
GRANT lecturer TO user_yusuf;
```

---

## SQL Injection ⭐⭐

Attacker injects malicious SQL into application input.

**Vulnerable code:**
```python
query = "SELECT * FROM users WHERE name='" + username + "'"
```

**Attack:** username = `' OR '1'='1`

**Resulting query:**
```sql
SELECT * FROM users WHERE name='' OR '1'='1'
-- Returns ALL users!
```

**Prevention:**
- **Parameterised queries / prepared statements**
- Input validation
- Least privilege accounts

```python
# Safe version
cursor.execute("SELECT * FROM users WHERE name = ?", (username,))
```

---

## Views for Security ⭐

Views can hide sensitive columns from unauthorised users:

```sql
-- Create view hiding salary column
CREATE VIEW PublicEmployee AS
SELECT EmpID, Name, Dept FROM Employee;

-- Grant only view access to restricted users
GRANT SELECT ON PublicEmployee TO junior_staff;
```

---

## Encryption ⭐

**At rest:** Encrypt stored data (AES-256)
**In transit:** Encrypt network communication (TLS/SSL)
**Column encryption:** Encrypt specific sensitive columns

---

## Likely Exam Questions

- What is a distributed database? What are its advantages?
- Explain horizontal and vertical fragmentation with examples.
- What is 2PC? Describe its two phases.
- What is the CAP theorem? Give examples of CP and AP systems.
- List and describe four types of NoSQL databases with examples.
- Compare OLTP and OLAP in a table.
- What is a star schema? Draw one for a retail sales scenario.
- What is a data cube? Explain roll-up, drill-down, slice, and dice.
- What is SQL injection? Give an example and explain how to prevent it.
- What is RBAC? Compare with DAC.
- Explain GRANT and REVOKE with examples.
