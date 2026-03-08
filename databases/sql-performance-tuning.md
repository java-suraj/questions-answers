# Databases: SQL Performance Tuning

### Question 1

What is an Execution Plan and why is it important?

### Answer

An execution plan (or query plan) shows the steps the database engine will take to execute a query. It's essential for identifying bottlenecks like full table scans or inefficient joins.

### Explanation

- **Command**: `EXPLAIN` or `EXPLAIN ANALYZE` (in PostgreSQL/MySQL).

---

### Question 2

Explain the difference between a "Clustered Index" and a "Non-Clustered Index".

### Answer

- **Clustered Index**: Determines the physical order of data in the table. Only one per table (usually the Primary Key).
- **Non-Clustered Index**: A separate structure from the data rows. Multiple allowed.

---

### Question 3

What is the "Selectivity" of an index?

### Answer

A measure of how unique the values in a column are. High selectivity (e.g., email) is better for indexing than low selectivity (e.g., gender).

---

### Question 4

Explain "Composite Indexes" and the "Leftmost Prefix Rule".

### Answer

A composite index is an index on multiple columns. For a query to use it, it must include the leftmost column of the index in its `WHERE` or `JOIN` clause.

---

### Question 5

What is a "Covering Index"?

### Answer

An index that contains all the columns needed for a specific query, allowing the DB to return the data without ever touching the actual table rows.

---

### Question 6

Difference between "Index Scan" and "Index Seek".

### Answer

- **Index Seek**: The DB goes directly to the relevant part of the index. (Fast).
- **Index Scan**: The DB reads the entire index. (Slow, but faster than a full table scan).

---

### Question 7

What are "Database Statistics" and why do they need to be updated?

### Answer

MetaData about the distribution of data in the tables. The query optimizer uses these statistics to choose the most efficient execution plan. If they are stale, the plan might be inefficient.

---

### Question 8

Explain "Query Parameterization" and how it helps performance.

### Answer

Using placeholders (?) instead of hardcoding values in SQL. It allows the database to reuse the compiled execution plan for different values, saving overhead (and preventing SQL injection).

---

### Question 9

What is "Database Normalization" vs "Denormalization"?

### Answer

- **Normalization**: Reducing redundancy by splitting data into multiple tables.
- **Denormalization**: Intentionally adding redundancy to improve read performance by avoiding complex joins.

---

### Question 10

What are "Deadlocks" and how do you prevent them?

### Answer

A situation where two transactions are waiting for each other to release locks.

- **Prevention**: Always access tables in the same order, keep transactions short, and use proper isolation levels.

---

### Question 11

How do you handle "Large Object" (LOB) data in a database?

### Answer

Generally, avoid storing large blobs (images/videos) in the DB. Store them in S3 and save the URL/Key in the DB. If necessary, use Vertical Partitioning to move LOBs to a separate table.

---

### Question 12

Explain "Partitioning" in SQL databases.

### Answer

Splitting a large table into smaller, more manageable pieces (partitions) based on a key (e.g., month), while still appearing as a single table to the application.
