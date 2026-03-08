# Spring Boot: Microservices

### Question 1

What is a Microservices Architecture and how does it differ from a Monolith?

### Answer

Microservices architecture is an approach where a large application is built as a suite of small, independent services, each running in its own process and communicating via lightweight protocols (Rest/gRPC). A monolith is a single unified unit where all business logic, UI, and database access are tightly coupled.

### Explanation

- **Advantages**: Scalability (scale specific services), Fault Isolation (one service crash doesn't take down the whole app), Independent Deployment.
- **Challenges**: Distributed complexity, Data consistency (Sagas), Network latency, Operational overhead.

---

### Question 2

Explain Service Discovery and why it's needed?

### Answer

Service Discovery is a mechanism where service instances register themselves (Self-registration) and clients find the network location of other services (Client-side or Server-side discovery).

### Explanation

- **Tools**: Netflix Eureka, Consul, Zookeeper.
- **Why**: In cloud environments, IP addresses change frequently. Hardcoding IPs is impossible. Service Discovery provides a dynamic registry.

---

### Question 3

What is a Circuit Breaker? How does Netflix Hystrix or Resilience4j work?

### Answer

A Circuit Breaker prevents a service from repeatedly trying to execute an operation that is likely to fail, allowing it to "fail fast" and return a fallback response.

### Explanation

- **States**:
  - **CLOSED**: Requests go through normally.
  - **OPEN**: Failure threshold reached; requests fail immediately for a "sleep window".
  - **HALF_OPEN**: After a timeout, a few requests are allowed to see if the service has recovered.
- **Resilience4j**: The modern alternative to Hystrix. It's built on Java 8 Functional programming and is more modular.

---

### Question 4

Explain the API Gateway pattern.

### Answer

An API Gateway is a single entry point for all clients. It handles request routing, composition, and protocol translation, along with cross-cutting concerns like authentication and rate limiting.

### Explanation

- **Features**: Authentication, SSL Termination, Load Balancing, Rate Limiting, Request Transformation.
- **Spring Cloud Gateway**: Built on Netty and Spring WebFlux (reactive). Handles high concurrency better than the older Zuul.

---

### Question 5

How do you achieve Data Consistency across Microservices?

### Answer

Instead of distributed transactions (XA), we use **Eventual Consistency** and the **Saga Pattern**.

### Explanation

- **Saga**: A sequence of local transactions where each service updates its own DB and publishes an event to trigger the next step.
- **Choreography**: Services exchange events without a central controller.
- **Orchestration**: A central "Saga Execution Coordinator" tells participants when to execute.
- **Compensating Transaction**: If a step fails, "undo" transactions are triggered for previous steps.

---

### Question 6

What is the difference between Orchestration and Choreography in Sagas?

### Answer

Orchestration uses a central component to coordinate steps, while Choreography relies on services listening to each other's events.

### Explanation

- **Orchestration**: Easier to understand the state, but creates a central bottleneck/dependency.
- **Choreography**: More decoupled and scalable, but harder to track the overall flow and debug.

---

### Question 7

Explain the "Config Server" pattern.

### Answer

The Config Server provides a centralized place to manage external properties for applications across all environments.

### Explanation

- **Spring Cloud Config**: Supports Git, HashiCorp Vault, or JDBC backends.
- **Benefits**: Change configurations without rebuilding or restarting services. Supports symmetric or asymmetric encryption for sensitive data.

---

### Question 8

What is Distributed Tracing and why is it essential?

### Answer

Distributed tracing tracks a single request as it flows through multiple microservices, helping to identify bottlenecks and failure points.

### Explanation

- **Concepts**:
  - **Trace ID**: Unique ID for a single request flow.
  - **Span ID**: ID for a specific operation within a service.
- **Tools**: Spring Cloud Sleuth (now Micrometer Tracing), Zipkin, Jaeger.

---

### Question 9

How handles Microservice communication: Synchronous vs Asynchronous?

### Answer

Synchronous (usually REST/gRPC) is blocking and easier to implement but creates temporal coupling. Asynchronous (Kafka/RabbitMQ) is non-blocking, improves throughput, and decouples services.

### Explanation

- **Trade-offs**: Async introduces complexity in handling errors and ensuring order, but it's essential for high-performance, resilient systems.

---

### Question 10

What are "Sidecar" and "Service Mesh"?

### Answer

A Sidecar is a separate process/container running alongside the service to handle infrastructural tasks. A Service Mesh (like Istio) is a dedicated infrastructure layer that manages service-to-service communication.

### Explanation

- **Service Mesh**: Handles Load Balancing, Service Discovery, Security (mTLS), and Observability at the platform level, making the application code simpler.
- **Envoy Proxy**: A common sidecar proxy used in Service Meshes.

---

### Question 11

Explain "Database per Service" pattern.

### Answer

Each microservice must have its own private database. No other service can access it directly; communication must happen via APIs.

### Explanation

- **Benefits**: Loose coupling, services can use the DB best suited for their needs (Polyglot Persistence), independent scaling.
- **Challenge**: Joins across services are impossible; must use API composition or CQRS.

---

### Question 12

How do you handle Distributed Authentication in Microservices?

### Answer

The standard approach is **OAuth2 with JWT (JSON Web Tokens)**.

### Explanation

- **Flow**:
    1. Gateway/Auth service authenticates user.
    2. Signed JWT is issued.
    3. JWT is passed in the `Authorization: Bearer` header to downstream services.
    4. Services can validate the JWT locally (using the public key) without calling the Auth service repeatedly.
