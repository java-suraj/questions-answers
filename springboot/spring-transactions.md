# Spring: Transaction Management

### Question 1

What is the `@Transactional` annotation and how does it work?

### Answer

`@Transactional` is an annotation that declaratively manages database transactions. It ensures that a sequence of database operations is either all committed or all rolled back (ACID properties).

### Explanation

- **Mechanism**: Spring uses AOP to wrap the method in a transaction.
  - Before method: Start transaction.
  - Method success: Commit transaction.
  - Method exception: Roll back transaction (by default only for `RuntimeException`).
- **Rollback Rule**: To roll back for checked exceptions, use `@Transactional(rollbackFor = Exception.class)`.

---

### Question 2

Explain Transaction Propagation levels.

### Answer

Propagation defines how a transaction behaves when a transactional method is called by another transactional method.

### Explanation

- **REQUIRED (Default)**: Use the existing transaction if one exists; create a new one if not.
- **REQUIRES_NEW**: Always create a new transaction, suspending the existing one if any. The new transaction is independent.
- **MANDATORY**: Must have an existing transaction, otherwise throw an exception.
- **NESTED**: Executes within a nested transaction using savepoints (Database support required).
- **SUPPORTS**: Use existing transaction if present; run non-transactionally otherwise.
- **NEVER**: Throw exception if a transaction exists.

---

### Question 3

Difference between Transaction Isolation levels.

### Answer

Isolation defines how changes made by one transaction are visible to others, protecting against concurrency issues like Dirty Reads.

### Explanation

- **DEFAULT**: Uses the underlying database's default isolation level.
- **READ_UNCOMMITTED**: Lowest isolation. Allows "Dirty Reads" (reading uncommitted data).
- **READ_COMMITTED**: Prevents Dirty Reads but allows "Non-Repeatable Reads".
- **REPEATABLE_READ**: Prevents Dirty and Non-Repeatable reads, but allows "Phantom Reads".
- **SERIALIZABLE**: Highest isolation. Prevents all issues but significantly impacts performance due to heavy locking.

---

### Question 4

What are common pitfalls when using `@Transactional`?

### Answer

The most common issues are **Self-invocation**, **using it on private methods**, and **exception handling issues**.

### Explanation

- **Self-invocation**: Calling a transactional method from within the same class (`this.method()`) bypasses the proxy and thus the transaction.
- **Visibility**: `@Transactional` only works on `public` methods.
- **Checked Exceptions**: By default, Spring only rolls back for `RuntimeExceptions`. If you throw a checked exception, the transaction might still commit.
- **Read-Only**: Use `@Transactional(readOnly = true)` for pure SELECT queries to improve performance and prevent accidental writes.

---

### Question 5

How do you handle transactions across multiple Microservices? (Distributed Transactions)

### Answer

Distributed transactions (like 2-Phase Commit) are avoided in microservices due to scalability issues. Instead, patterns like **Saga (Choreography or Orchestration)** or **Transactional Outbox** are used.

### Explanation

- **Saga Pattern**: A sequence of local transactions. If one fails, "compensating transactions" are triggered to undo previous steps.
- **Transactional Outbox**: Save data and a corresponding "event" in the same database transaction, then a separate process sends the event to a message broker (Kafka). This ensures "at-least-once" delivery and eventual consistency.
