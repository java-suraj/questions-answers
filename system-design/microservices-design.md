# System Design: Microservices Patterns

### Question 1

Explain the SAGA pattern for distributed transactions.

### Answer

The Saga pattern manages data consistency across microservices in distributed transaction scenarios. A saga is a sequence of local transactions where each local transaction updates data within a single service and publishes an event or message to trigger the next local transaction.

### Explanation

- **Problem**: 2-Phase Commit (2PC) is not scalable and blocks resources.
- **Solution**: Break a global transaction into multiple local transactions.
- **Failures**: If one local transaction fails, the saga executes a series of "compensating transactions" that undo the changes made by the preceding local transactions.

---

### Question 2

What is CQRS (Command Query Responsibility Segregation)?

### Answer

CQRS is a pattern that separates the data models for writing (Commands) and reading (Queries).

### Explanation

- **Why**: Many applications are read-heavy, and optimizing a single model for both can lead to performance issues and complexity.
- **Commands**: Perform actions (INSERT, UPDATE, DELETE). Do not return data.
- **Queries**: Retrieve data (SELECT). Should be fast and return DTOs optimized for the UI.
- **Sync**: Often used with "Event Sourcing" or a synchronization mechanism (like an event bus) to keep the read store updated.

---

### Question 3

Explain the "Database per Service" vs "Shared Database" patterns.

### Answer

"Database per Service" means each microservice owns its data and no other service can access it directly. "Shared Database" means multiple services access the same DB schema.

### Explanation

- **Database per Service**: Essential for loose coupling. Allows independent scaling and technology choice (Polyglot persistence).
- **Shared DB**: Usually considered an anti-pattern in microservices because it leads to tight coupling and migration nightmares.

---

### Question 4

What is the "API Composition" vs "CQRS" for cross-service queries?

### Answer

- **API Composition**: A "composer" service calls multiple downstream services' APIs and joins the results in memory.
- **CQRS**: Aggregates data into a separate "Read Model" database as events happen, so queries can hit a single store.

### Explanation

- **Composition**: Simple but can be slow (network overhead) and limited by the weakest downstream service.
- **CQRS**: Faster queries but significantly more complex to implement and maintain.

---

### Question 5

Explain "Event Sourcing".

### Answer

Event Sourcing is a pattern where state changes are stored as a sequence of immutable events rather than just the current state of an entity.

### Explanation

- **How it works**: Instead of updated `User(status='active')`, you store an event `UserAccountCreated`, then `UserEmailVerified`, then `UserActivated`.
- **Audit Trail**: Provides a perfect, 100% accurate history of the system.
- **Replay**: You can "replay" events to reconstruct the state at any point in time or to build new read models.

---

### Question 6

What is the "Outbox Pattern"?

### Answer

The Outbox pattern ensures that a database update and a message publication happen atomically.

### Explanation

- **Process**:
    1. The service updates its DB and inserts a record into an "Outbox" table in the same transaction.
    2. A separate "Message Relay" process polls the Outbox table and publishes messages to a broker (Kafka/Rabbit).
    3. Once published, the outbox record is marked as sent.
- **Guarantee**: Provides "At-Least-Once" delivery without needing distributed transactions.

---

### Question 7

Explain "Circuit Breaker" and "Retry" patterns. How do they interact?

### Answer

A Retry pattern attempts a failed operation again, assuming the failure might be transient. A Circuit Breaker prevents the operation from even starting if it has failed consistently recently.

### Explanation

- **Interaction**: Retries should only happen if the circuit is CLOSED. If many retries fail, the circuit should transition to OPEN.
- **Caution**: Retries can worsen the problem (the "Retry Storm") if not used with **Exponential Backoff** and **Jitter**.

---

### Question 8

What is "Service Mesh" and when is it overkill?

### Answer

A Service Mesh is an infrastructure layer for handling service-to-service communication. Overkill for small projects with few services.

### Explanation

- **Benefits**: mTLS, advanced traffic routing, observability without changing code.
- **Overkill**: If you have 2-5 services, the operational complexity (Istio control plane, sidecars) often outweighs the benefits. Use it when you have 10-20+ services.

---

### Question 9

Explain "Bulkhead" pattern.

### Answer

The Bulkhead pattern isolates elements of an application into pools so that if one fails, the others will continue to function.

### Explanation

- **Example**: Using separate thread pools for different downstream services. If Service A is slow, it might exhaust its own pool, but it won't block the threads needed to call Service B.

---

### Question 10

What is "Sidecar Pattern"?

### Answer

Attaching a helper service/container to your primary application to handle non-business logic.

### Explanation

- **Use cases**: Logging agents (FluentBit), Security proxies, Config watchers, or Service Mesh proxies (Envoy).
- **Benefit**: Keeps the application code clean and language-agnostic.

---

### Question 11

How do you handle "Service Versioning" in microservices?

### Answer

By using **API Versioning** (URL-based `/v1/`, Header-based, or Content-negotiation).

### Explanation

- **Backward Compatibility**: Crucial. You must support multiple versions until all clients have migrated.
- **Postel's Law**: "Be conservative in what you send, and liberal in what you accept."

---

### Question 12

Explain the "Strangler Fig" pattern.

### Answer

A pattern for migrating a monolithic application to microservices by incrementally replacing specific functionality with new services.

### Explanation

- **Process**: A proxy (usually an API Gateway) sits in front. New requests for a specific module are routed to the new microservice, while others still go to the monolith. Eventually, the monolith is "strangled" and removed.
