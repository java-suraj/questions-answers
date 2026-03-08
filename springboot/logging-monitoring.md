# Spring Boot: Logging & Monitoring

### Question 1

What is SLF4J and how does it relate to Logback or Log4j2?

### Answer

SLF4J (Simple Logging Facade for Java) is an abstraction layer (API) that allows you to plug in different logging frameworks at runtime. Logback and Log4j2 are the actual implementations.

### Explanation

- **Spring Boot Default**: Uses SLF4J with Logback.
- **Benefit**: You write code against SLF4J interfaces (`Logger logger = LoggerFactory.getLogger(...)`), so you can switch implementations without changing code.
- **Performance**: Logback is faster and has a smaller footprint than the original Log4j. Log4j2 is also high-performance and supports asynchronous logging.

---

### Question 2

Explain Log Levels and their order of priority.

### Answer

Levels are: **TRACE < DEBUG < INFO < WARN < ERROR < FATAL/OFF**.

### Explanation

- **TRACE**: Fine-grained info, for development only.
- **DEBUG**: Useful for debugging, usually disabled in production.
- **INFO**: Standard informational messages for application milestones.
- **WARN**: Unexpected events that don't stop the app.
- **ERROR**: Critical failures. Usually triggers alerts.
- **Setting Level**: `logging.level.root=INFO` or `logging.level.com.myapp=DEBUG`.

---

### Question 3

What is "Structured Logging" and why is it important for Microservices?

### Answer

Structured logging means emitting logs in a machine-readable format like **JSON**, instead of plain text.

### Explanation

- **Searchability**: Log management systems (ELK, Splunk) can easily index JSON fields.
- **Fields**: You can include metadata like `correlation_id`, `service_name`, `user_id`, and `environment`.
- **Tool**: `logstash-logback-encoder` is a common choice in Spring Boot projects.

---

### Question 4

Explain the ELK (or EFK) Stack.

### Answer

It is a popular log management solution consisting of:

- **Elasticsearch**: The search and analytics engine.
- **Logstash (or Fluentd/Fluent Bit)**: The log ingestion and processing pipeline.
- **Kibana**: The visualization dashboard.

### Explanation

- **Flow**: App -> Logstash -> Elasticsearch -> Kibana.
- **Value**: Centralizes logs from hundreds of microservice instances into one searchable interface.

---

### Question 5

What is "Prometheus" and how does it work with Spring Boot?

### Answer

Prometheus is a metrics-based monitoring system. It works with Spring Boot via the **Micrometer** library and the `/actuator/prometheus` endpoint.

### Explanation

- **Pull Model**: Prometheus "scrapes" (pulls) metrics from your application at regular intervals.
- **Grafana**: Usually used together with Prometheus to create beautiful monitoring dashboards.
- **Micrometer**: A vendor-neutral facade for metrics (like SLF4J is for logs).

---

### Question 6

Explain "Golden Signals" of monitoring.

### Answer

Latency, Traffic, Errors, and Saturation.

### Explanation

- **Latency**: Time it takes to service a request.
- **Traffic**: Demand placed on the system (e.g., HTTP requests per second).
- **Errors**: Rate of requests that fail.
- **Saturation**: How "full" your service is (e.g., CPU %, Memory %, Thread pool usage).

---

### Question 7

What is a "Health Check" in Spring Boot?

### Answer

Provided by Actuator's `/health` endpoint, it indicates whether the application is "UP" or "DOWN".

### Explanation

- **Indicators**: Spring Boot auto-includes indicators for DB connectivity, Disk Space, Redis, Kafka, etc.
- **Custom Indicator**: Implement the `HealthIndicator` interface to add custom checks (e.g., checking a vital external API).
- **Liveness vs Readiness**: In Kubernetes, these are separate. Liveness = Is the app alive? Readiness = Is it ready to serve traffic?

---

### Question 8

Explain "MDC" (Mapped Diagnostic Context).

### Answer

MDC is a map provided by logging frameworks that stores contextual information on a per-thread basis to be included in every log line.

### Explanation

- **Usage**: Storing `requestId` or `userName`.
- **Pattern**: `%X{requestId}` in your log pattern will print the ID automatically.
- **Thread Safety**: Like ThreadLocal, you must clear it after the request finishes to avoid data leakage between requests.

---

### Question 9

What is "Centralized Logging" and what are its challenges?

### Answer

Collecting logs from all nodes/services into a single store.

### Explanation

- **Challenges**:
  - **Volume**: Logging too much can overwhelm the logging infrastructure and increase costs.
  - **Correlation**: Hard to follow a single request across multiple services without Distributed Tracing IDs.
  - **PII (Personally Identifiable Information)**: Must ensure sensitive data like passwords or credit card numbers are masked/scrubbed before logging.

---

### Question 10

Difference between Metrics and Logs.

### Answer

Logs are discrete events (something happened), while Metrics are aggregatable numbers over time (how many times something happened or how long it took).

### Explanation

- **Metrics**: Cheap to store, great for alerting and identifying trends.
- **Logs**: Expensive but high dimensionality. Essential for "Why" something failed after an alert triggered from metrics.
