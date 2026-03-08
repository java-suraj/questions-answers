# AWS: Relational Database Service (RDS)

### Question 1

What is AWS RDS and what database engines does it support?

### Answer

RDS (Relational Database Service) is a managed service that makes it easy to set up, operate, and scale relational databases. It supports **MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora**.

### Explanation

- **Managed Service**: AWS handles patching, backups, and infrastructure maintenance.
- **Aurora**: AWS's proprietary high-performance database engine, compatible with MySQL and PostgreSQL.

---

### Question 2

Explain Multi-AZ deployment in RDS.

### Answer

Multi-AZ creates a synchronous standby instance in a different Availability Zone for high availability and failover support.

### Explanation

- **Failover**: If the primary instance fails, RDS automatically switches to the standby.
- **Synchronous**: Data is written to both primary and standby simultaneously, ensuring no data loss.
- **Usage**: Used for production workloads where uptime is critical.

---

### Question 3

What are RDS Read Replicas?

### Answer

Read Replicas are asynchronous copies of your primary database used to offload read traffic and improve performance.

### Explanation

- **Scaling**: You can have up to 15 read replicas (Aurora).
- **Asynchronous**: There might be a slight lag between the primary and the replica.
- **Use Case**: Reporting applications, heavy read-only web traffic. Can be promoted to a standalone database if needed.

---

### Question 4

Multi-AZ vs Read Replicas: When to use which?

### Answer

Use Multi-AZ for **High Availability/Disaster Recovery**; use Read Replicas for **Performance/Scalability**.

### Explanation

- **Multi-AZ**: Synchronous, one standby, automatic failover, primary only for reads/writes.
- **Read Replicas**: Asynchronous, multiple replicas, no automatic failover (except Aurora), used for scaling reads.

---

### Question 5

What is Amazon Aurora and why is it special?

### Answer

Aurora is a global, cloud-native relational database that is up to 5x faster than standard MySQL and 3x faster than standard PostgreSQL.

### Explanation

- **Storage**: Decoupled from compute. Data is replicated 6 times across 3 AZs automatically.
- **Serverless**: Aurora Serverless can scale capacity up and down automatically based on demand.
- **Global Database**: Can provide low-latency reads globally by replicating data across multiple regions.

---

### Question 6

How do you handle backups in RDS?

### Answer

RDS provides two types of backups: **Automated Backups** and **Manual Snapshots**.

### Explanation

- **Automated**: Enabled by default. Backs up the entire DB and transaction logs to allow Point-In-Time recovery (PITR) to any second within the retention period (up to 35 days).
- **Manual**: User-triggered snapshots that are stored until you delete them.

---

### Question 7

What is a DB Parameter Group?

### Answer

A container for engine configuration values that can be applied to one or more DB instances.

### Explanation

- **Usage**: Instead of changing `my.cnf` or `postgresql.conf`, you modify values in the Parameter Group via the AWS Console or API.
- **Static vs Dynamic**: Some changes require a reboot; others take effect immediately.

---

### Question 8

What is the "Maintenance Window" in RDS?

### Answer

A user-defined weekly time period during which RDS performs service updates like OS patching or DB engine upgrades.

### Explanation

- **Downtime**: Some maintenance (like hardware scaling) might cause brief downtime. In Multi-AZ, the standby is patched first to minimize impact.

---

### Question 9

How do you secure an RDS instance?

### Answer

Security is managed via **VPC isolation, Security Groups, IAM for management, and Encryption**.

### Explanation

- **Private Subnet**: Keep RDS in a private subnet with no public IP.
- **Security Group**: Limit access to only the specific IP/Security Group of your application servers.
- **Encryption at Rest**: Uses KMS keys.
- **Encryption in Transit**: Supports SSL/TLS connections.

---

### Question 10

What is RDS Proxy?

### Answer

RDS Proxy is a fully managed, highly available database proxy that makes applications more scalable and resilient to database failures by pooling and sharing database connections.

### Explanation

- **Connection Pooling**: Essential for Serverless (Lambda) applications where many small functions would otherwise exhaust DB connections.
- **Failover Speed**: Reduces failover time by up to 66% as it keeps the application connected while the underlying DB switches.
