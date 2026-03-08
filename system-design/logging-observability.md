# System Design: Logging & Observability

### Question 1

What are the "Three Pillars of Observability"?

### Answer

**Metrics, Logs, and Traces**.

### Explanation

- **Metrics**: Aggregated numbers (CPU %, Requests count).
- **Logs**: Discrete events (Timestamp, message, severity).
- **Traces**: The request flow across multiple services.

---

### Question 2

Explain "Distributed Tracing" and the concept of "Span" and "Trace".

### Answer

Tracking a single request as it passes through various microservices. A **Trace** is the whole journey. A **Span** represents a single operation within one service.

### Explanation

- **Headers**: Traces work by passing a "Correlation ID" (or TraceID) in HTTP headers (`X-B3-TraceId`) to all downstream services.

---

### Question 3

What is the "ELK Stack"?

### Answer

**Elasticsearch, Logstash, and Kibana**. A complete platform for log collection, indexing, and visualization.

### Explanation

- **Elasticsearch**: NoSQL search engine.
- **Logstash**: Log processor.
- **Kibana**: Dashboard UI.

---

### Question 4

Explain "Sidecar Pattern" for logging.

### Answer

Running a small logging agent (like FluentBit or Filebeat) in a separate container next to your app container. It tail the log files and sends them to a central server.

### Explanation

- **Benefit**: Application doesn't need to know where logs go; it just writes to `stdout` or a file.

---

### Question 5

What is "Prometheus" and its "Pull Model"?

### Answer

Monitoring system that collects metrics from services by fetching ("pulling") them from HTTP endpoints.

### Explanation

- **Pull vs Push**: Pull simplifies service discovery and allows Prometheus to detect if a service is down.

---

### Question 6

Explain "Blackbox" vs "Whitebox" monitoring.

### Answer

- **Whitebox**: Monitoring internal metrics (CPU, Memory, JVM stats).
- **Blackbox**: Monitoring external behavior (Is the URL reachable? Is the page returning 200 OK?).

### Explanation

- **Usage**: Use Whitebox to find the *root cause*. Use Blackbox to find out if *users* are affected.

---

### Question 7

What is "Grafana"?

### Answer

An open-source visualization and analytics software that allows you to create dashboards for metrics from various sources (Prometheus, CloudWatch, Elasticsearch).

---

### Question 8

Explain "Alerting Fatigue" and how to prevent it.

### Answer

The phenomenon where engineers stop paying attention to alerts because they are too frequent and often non-actionable.

### Explanation

- **Prevention**:
  - Only alert on "Symptoms" (User-facing issues) not "Causes" (e.g., alert on high latency, not high CPU).
  - Use "Composite Alarms".
  - Periodically audit and remove redundant alerts.

---

### Question 9

What are "Structured Logs"?

### Answer

Logs formatted as machine-readable JSON rather than plain text.

### Explanation

- **Benefit**: Makes it easy to filter, sort, and aggregate logs by fields (e.g., "Find all ERROR logs for user_id = 123").

---

### Question 10

Explain "Sampling" in Distributed Tracing.

### Answer

The practice of only recording a percentage of traces (e.g., 10%) to save on storage and processing costs.

### Explanation

- **Probabilistic Sampling**: Randomly choose which requests to trace.
- **Tail-based Sampling**: Decision is made *after* the request finishes, allowing you to save all traces that resulted in an error.

---

### Question 11

What is "OpenTelemetry"?

### Answer

A set of APIs, SDKs, and tools for capturing metrics, logs, and traces. It provides a standardized, vendor-neutral way to collect observability data.

### Explanation

- **Importance**: Allows you to switch between backend providers (e.g., from Zipkin to Jaeger) without changing your application code.

---

### Question 12

Explain "Health Checks" vs "Heartbeats".

### Answer

- **Health Check**: An endpoint (`/health`) that the system calls to see if the app is functional.
- **Heartbeat**: A signal that the app periodically sends to a central server to say "I am alive".

### Explanation

- **Kubernetes**: Uses Liveness and Readiness probes (Health checks) to manage pod life cycles.
