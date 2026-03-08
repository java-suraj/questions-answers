# System Design: Database Scaling

### Question 1

Explain "Vertical Scaling" (Scaling Up) for databases.

### Answer

Increasing the hardware resources (CPU, RAM, Storage) of a single database server.

### Explanation

- **Pros**: Simple to implement, no changes to application code.
- **Cons**: Has a hard upper limit (the biggest server available), expensive, and results in a single point of failure if not paired with replication.

---

### Question 2

What is "Replication" and what are the different types?

### Answer

The process of copying data from one database server (Leader) to one or more other servers (Replicas). Types include **Synchronous vs Asynchronous**, and **Leader-Based vs Leaderless**.

### Explanation

- **Synchronous**: Data written to all nodes at once. High consistency, low performance.
- **Asynchronous**: Data eventually reaches followers. High performance, risk of data loss during failover.

---

### Question 3

Explain "Read Replicas" vs "Multi-Master" Replication.

### Answer

- **Read Replicas**: One server handles writes; others handle reads. Great for read-heavy workloads.
- **Multi-Master**: Every server can handle both reads and writes. Extremely complex to resolve conflicts.

### Explanation

- **Conflict Resolution**: Techniques like "Last Write Wins", "Operational Transformation", or "CRDTs".

---

### Question 4

What is "Database Sharding" (Horizontal Partitioning)?

### Answer

Splitting a large dataset across multiple independent database servers (Shards) based on a "Shard Key".

### Explanation

- **Pros**: Unlimited scalability, smaller datasets per server are faster to index and query.
- **Cons**: Extremely complex. Cross-shard joins are impossible, transactions across shards are difficult (require 2PC).

---

### Question 5

Explain "Vertical Partitioning".

### Answer

Splitting a table by columns. For example, moving large blobs or rarely used metadata columns into a separate table.

### Explanation

- **Benefit**: Reduces the width of the rows in the main table, allowing more rows to fit into the database's buffer pool (memory), improving scan performance.

---

### Question 6

What is a "Shard Key" and how to choose a good one?

### Answer

A partition key used to determine how data is distributed across shards.

### Explanation

- **Good Shard Key**:
    1. **High Cardinality**: Many unique values.
    2. **Even Distribution**: Prevents "Hot Shards" (one server getting all the traffic).
    3. **Commonly used in queries**: Allows the app to know which shard to hit immediately.

---

### Question 7

What are the challenges of Sharding?

### Answer

1. **Joins**: Joining data across two shards is very performant-heavy.
2. **Referential Integrity**: Most sharded DBs don't support foreign keys across shards.
3. **Re-sharding**: Moving data when a shard becomes too full is a complex migration.

---

### Question 8

What is the "CAP Theorem"?

### Answer

In a distributed system, you can only provide two out of three guarantees: **Consistency (C), Availability (A), and Partition Tolerance (P)**.

### Explanation

- **P** is non-negotiable in distributed systems (networks can fail). So the choice is between **CP** (Consistency/Partition Tolerance) and **AP** (Availability/Partition Tolerance).

---

### Question 9

Explain "Eventual Consistency".

### Answer

A consistency model where the system guarantees that, if no new updates are made, all replicas will eventually become consistent.

### Explanation

- **Base Model**: Basically Available, Soft state, Eventually consistent. Common in NoSQL databases like Cassandra or DynamoDB.

---

### Question 10

What is "Database Indexing" and how does it affect scaling?

### Answer

An index is a data structure (usually B-Tree) that improves query speed at the cost of slower writes and more storage.

### Explanation

- **Scaling**: Efficient indexing is the first step before considering Sharding. Poor indexing leads to full table scans, which kill DB performance under load.

---

### Question 11

What is a "Connection Pool" and why is it needed?

### Answer

A cache of database connections maintained so that they can be reused when future requests to the database are required.

### Explanation

- **Overhead**: Opening a new TCP connection and performing a handshake is expensive. Connection pools keep a set of "warm" connections ready.

---

### Question 12

Explain "NoSQL" vs "RDBMS" for scaling.

### Answer

NoSQL databases (like Cassandra, Mongo) are designed for horizontal scaling from the ground up. RDBMS (MySQL, Postgres) were originally designed for vertical scaling, though features like Sharding and Replication have made them more horizontal-friendly.

### Explanation

- **Trade-off**: NoSQL often sacrifices ACID properties or complex JOIN support for high scalability and availability.
