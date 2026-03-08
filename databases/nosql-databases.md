# Databases: NoSQL

### Question 1

What is NoSQL and what problem does it solve?

### Answer

NoSQL databases are non-relational, highly scalable databases designed for large-scale data storage and high-performance, often used where the strict schema and ACID properties of RDBMS are not a priority.

### Explanation

- **Problem**: RDBMS struggle with massive data volumes and horizontal scaling.
- **Solution**: NoSQL provides flexible schemas, eventual consistency, and native horizontal scaling (sharding).

---

### Question 2

Explain the four main types of NoSQL databases.

### Answer

1. **Document-oriented** (MongoDB, CouchDB): Stores data in JSON-like documents.
2. **Key-Value** (Redis, DynamoDB): Stores data as a collection of key-value pairs.
3. **Column-family** (Cassandra, HBase): Optimized for reading/writing large amounts of data across many servers.
4. **Graph** (Neo4j): Optimized for traversing relationships between entities.

---

### Question 3

What is the "CAP Theorem" in the context of NoSQL?

### Answer

In a distributed system, you can only have two of three guarantees: **Consistency, Availability, and Partition Tolerance**.

### Explanation

- **Cassandra**: Tunable, but typically **AP**.
- **MongoDB**: Typically **CP**.
- **DynamoDB**: Tunable, but commonly **AP**.

---

### Question 4

Explain "Eventual Consistency".

### Answer

A model where data will "eventually" be consistent across all nodes, but a read might return stale data in the short term.

---

### Question 5

What is "Quorum" in NoSQL (e.g., Cassandra)?

### Answer

A mechanism to ensure consistency by requiring a certain number of nodes to agree on a read or write operation.

### Explanation

- **Formula**: `(Nodes / 2) + 1`.

---

### Question 6

Explain "Sharding" in MongoDB.

### Answer

The process of distributing data across multiple machines. MongoDB use a shard key to determine which shard a document should reside in.

---

### Question 7

What is "TTL" in NoSQL databases?

### Answer

Time To Live. A feature where data is automatically deleted after a specified duration. Very common in Redis and DynamoDB.

---

### Question 8

What is a "B-Tree" vs "LSM Tree"?

### Answer

- **B-Tree** (Most RDBMS, MongoDB): Optimized for read performance.
- **LSM Tree** (Cassandra, LevelDB): Optimized for write performance by writing to an in-memory buffer before flushing to disk.

---

### Question 9

How do you handle "Joins" in NoSQL?

### Answer

You don't. You either **Denormalize** your data (duplicate it where needed), perform multiple queries in the application code, or use a Graph database if relationships are complex.

---

### Question 10

What are "Secondary Indexes" in NoSQL?

### Answer

Indexes on non-primary-key fields. They improve query flexibility but can impact performance and storage costs significant in distributed NoSQL.

---

### Question 11

What is "Vector Database"?

### Answer

A specialized type of NoSQL database optimized for storing and querying high-dimensional "vectors", commonly used in AI/ML for similarity search.

---

### Question 12

When to choose NoSQL over RDBMS?

### Answer

Choose NoSQL when you have: 1. Unstructured or rapidly changing data. 2. Need for massive horizontal scale. 3. High write volume. 4. No requirement for complex multi-table joins.
