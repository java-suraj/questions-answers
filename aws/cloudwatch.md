# AWS: CloudWatch

### Question 1

What is Amazon CloudWatch and what are its main functions?

### Answer

CloudWatch is a monitoring and observability service that collects data in the form of **Logs, Metrics, and Events**.

### Explanation

- **Metrics**: Time-series data about resource performance (CPU, Memory, Disk).
- **Logs**: Centralized storage and search for application and system logs.
- **Alarms**: Trigger actions (like notifications or scaling) based on metric thresholds.
- **Events (EventBridge)**: Responds to state changes in AWS resources.

---

### Question 2

Difference between "Standard" and "Detailed" Monitoring for EC2.

### Answer

Standard monitoring (free) provides metrics at **5-minute intervals**. Detailed monitoring (paid) provides metrics at **1-minute intervals**.

### Explanation

- **Detailed Monitoring**: Essential for applications that need fast auto-scaling or precise dashboards.

---

### Question 3

What are "Custom Metrics" in CloudWatch?

### Answer

Metrics that you define and publish to CloudWatch manually using the `PutMetricData` API.

### Explanation

- **Usage**: Monitoring application-specific data like "Orders per minute", "Number of failed logins", or "Active user sessions".
- **Resolution**: High-resolution custom metrics can have a frequency as high as 1 second.

---

### Question 4

Explain CloudWatch Logs and Log Groups.

### Answer

CloudWatch Logs allows you to centralize logs from all your services. A **Log Group** is a collection of log streams that share the same retention, monitoring, and access control settings.

### Explanation

- **Log Stream**: A sequence of log events from a specific source (like one EC2 instance).
- **Log Insights**: A powerful query language to search and analyze log data across log groups.

---

### Question 5

What are CloudWatch Alarms and what actions can they trigger?

### Answer

Alarms watch a single metric over a specified time period and perform one or more actions based on the value of the metric relative to a threshold.

### Explanation

- **Actions**:
  - **SNS Notification**: Send an email or SMS.
  - **EC2 Auto Scaling**: Scale out or scale in.
  - **EC2 Action**: Stop, Terminate, or Reboot the instance.

---

### Question 6

Explain "CloudWatch Events" (now part of Amazon EventBridge).

### Answer

It is a serverless event bus that makes it easy to connect your applications with data from a variety of sources.

### Explanation

- **How it works**: Rule matches an incoming event (e.g., "EC2 instance state changed to Stopped") and routes it to one or more target functions (e.g., a Lambda to notify IT).
- **Schedule**: Can also run tasks on a schedule (like a cron job).

---

### Question 7

What is "CloudWatch Logs Insights"?

### Answer

A fully managed, pay-as-you-go log analytics service that allows you to interactively search and analyze your log data.

### Explanation

- **Querying**: You can use commands like `filter`, `sort`, `stats`, and `limit`.
- **Visualization**: Supports creating line and stacked area charts from the query results.

---

### Question 8

What is the "CloudWatch Agent"?

### Answer

A software package that you install on EC2 instances (or on-premises servers) to collect more system-level metrics and logs.

### Explanation

- **Why it's needed**: By default, EC2 only provides external metrics (CPU, Disk I/O, Network). It cannot see "Inside" the OS to get **Memory Utilization** or **Disk Space**. The agent solves this.

---

### Question 9

How do you monitor API calls made in your AWS account?

### Answer

Using **AWS CloudTrail**, which records every API call made in your account and can deliver these logs to CloudWatch Logs or an S3 bucket.

### Explanation

- **Compliance**: Crucial for security auditing and governance.
- **Integration**: CloudWatch can trigger alarms based on specific CloudTrail events (e.g., "Someone used the Root account to log in").

---

### Question 10

What are "Metric Math" and "Metric Alarms" on multiple metrics?

### Answer

Metric Math allows you to query multiple CloudWatch metrics and use mathematical expressions to create new ones.

### Explanation

- **Example**: Calculating "Success Rate" by dividing `SuccessCount` by `TotalRequestCount`.
- **Composite Alarms**: An alarm that takes into account the state of multiple other alarms, reducing alarm noise.
