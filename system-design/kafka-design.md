# System Design: Apache Kafka

### Question 1

What is Apache Kafka and what are its core components?

### Answer

Kafka is a distributed event streaming platform. Core components include **Producers, Consumers, Brokers, Topics, Partitions, and Zookeeper (or KRaft)**.

### Explanation

- **Producer**: Sends messages to topics.
- **Broker**: A Kafka server that stores data.
- **Topic**: A category or feed name to which records are published.
- **Partition**: Topics are split into partitions for scalability and parallelism.
- **Consumer**: Reads data from topics.

---

### Question 2

How does Kafka achieve high throughput and scalability?

### Answer

Through **Partitioning, Sequential I/O, Zero-copy, and Batching**.

### Explanation

- **Partitioning**: Allows multiple brokers to serve a single topic and multiple consumers to read in parallel.
- **Sequential I/O**: Kafka writes to logs on disk sequentially, which is much faster than random access.
- **Zero-copy**: Data is transferred directly from page cache to network socket without being copied into application memory.

---

### Question 3

Explain "Consumer Groups" and how they work.

### Answer

A Consumer Group is a set of consumers that work together to consume data from a topic. Each partition is assigned to exactly one consumer in the group.

### Explanation

- **Scalability**: You can add more consumers to a group to increase processing power (up to the number of partitions).
- **Rebalancing**: If a consumer fails or a new one joins, Kafka reassigns partitions across the remaining members.

---

### Question 4

What is the role of the "Offset" in Kafka?

### Answer

An offset is a unique, incremental ID assigned to each message within a partition. It identifies the consumer's position in the log.

### Explanation

- **Commit**: Consumers "commit" their offsets to show how much they have processed.
- **Resumption**: If a consumer restarts, it starts reading from its last committed offset.

---

### Question 5

Explain Kafka's Replication and "In-Sync Replicas" (ISR).

### Answer

Kafka replicates partitions across multiple brokers for fault tolerance. The ISR is the set of replicas that are caught up with the leader.

### Explanation

- **Leader**: Handles all reads and writes for the partition.
- **Followers**: Replicate from the leader.
- **Acks**:
  - `acks=0`: No confirmation.
  - `acks=1`: Only leader acknowledges.
  - `acks=all`: All ISR must acknowledge (Highest durability).

---

### Question 6

What is a "Zookeeper" and "KRaft" in Kafka?

### Answer

Zookeeper was traditionally used for cluster management (leader election, metadata). **KRaft** is the new built-in consensus protocol that removes the dependency on Zookeeper.

### Explanation

- **KRaft Benefits**: Simpler architecture, faster recovery, and support for many more partitions.

---

### Question 7

How do you ensure "Exactly-Once" Processing in Kafka?

### Answer

By using **Idempotent Producers** and **Kafka Transactions**.

### Explanation

- **Idempotent Producer**: Ensures that a message is written exactly once even if the producer retries due to network errors.
- **Transactions**: Allows atomicity across multiple partitions (e.g., Read from A, Process, Write to B + Commit Offset).

---

### Question 8

What is "Log Compaction"?

### Answer

A feature where Kafka periodically removes older records for a key, keeping only the most recent value for that key.

### Explanation

- **Use Case**: Reading the final state of an entity (e.g., User profiles, DB snapshots) rather than their entire history.

---

### Question 9

Explain "Partition Keys" and why they matter.

### Answer

Producers can specify a "key" for a message. Messages with the same key are guaranteed to go to the same partition.

### Explanation

- **Ordering**: Kafka only guarantees ordering per partition. Using keys ensures that all events for a specific ID (e.g., `order_id`) are processed in the order they occurred.

---

### Question 10

What are "Tombstone" messages?

### Answer

In a log-compacted topic, a message with a non-null key and a null value. It signals that the key should be deleted during the next compaction run.

### Explanation

- **Usage**: Hard-deleting data in an event-driven system.

---

### Question 11

What is "Kafka Connect"?

### Answer

A framework for scalably and reliably streaming data between Kafka and other data systems (S3, JDBC, Elasticsearch, etc.).

### Explanation

- **Source Connector**: Pulls data from a system into Kafka.
- **Sink Connector**: Pushes data from Kafka into a system.

---

### Question 12

Explain "Backpressure" in the context of Kafka consumers.

### Answer

Backpressure occurs when the consumer is slower than the producer. Kafka handles this naturally because it is a **Pull-based** system.

### Explanation

- **Pull vs Push**: In push systems (like RabbitMQ), the broker might overwhelm the consumer. In Kafka, the consumer pulls only as much as it can process, allowing it to catch up at its own pace.
