# AWS: Elastic Compute Cloud (EC2)

### Question 1

What is an AWS EC2 instance and what are its main components?

### Answer

EC2 (Elastic Compute Cloud) provides resizable compute capacity in the cloud. Components include **Instance Types, AMI (Amazon Machine Image), EBS Volumes, Security Groups, and Key Pairs**.

### Explanation

- **AMI**: Pre-configured templates with OS and software.
- **Instance Types**: Optimized for CPU, Memory, Storage, or GPU.
- **Security Groups**: Virtual firewalls controlling traffic.
- **Key Pairs**: RSA keys for SSH access.

---

### Question 2

Explain the difference between EC2 Purchase Models: On-Demand, Reserved, and Spot.

### Answer

- **On-Demand**: Pay by the second with no long-term commitment. Expensive but flexible.
- **Reserved (RI)**: Commit for 1-3 years for significant discounts (up to 75%).
- **Spot**: Bid on unused capacity for huge savings (up to 90%). Can be terminated by AWS with 2-minute notice.

### Explanation

- **Use Cases**:
  - **On-Demand**: Unpredictable workloads, development.
  - **Reserved**: Steady-state, predictable workloads.
  - **Spot**: Stateless, fault-tolerant tasks (batch processing, data analysis).

---

### Question 3

What are the different types of EC2 Instance Families?

### Answer

Key families include **General Purpose (T, M), Compute Optimized (C), Memory Optimized (R, X), and Storage Optimized (I, D, H)**.

### Explanation

- **T-series**: Burstable performance. Good for low-traffic sites.
- **C-series**: High compute power. Good for high-perf web servers, batch processing.
- **R-series**: High RAM. Good for in-memory databases (Redis) and big data.

---

### Question 4

What is an EBS (Elastic Block Store) and how does it differ from Instance Store?

### Answer

EBS is persistent block-level storage that exists independently of the instance. Instance Store is ephemeral (temporary) storage physically attached to the host machine.

### Explanation

- **EBS**: Persistent (data survives stop/restart), can be detached/reattached, can be snapshotted to S3.
- **Instance Store**: Lost when instance is stopped or terminated. Extremely high IOPS/low latency. Good for temporary files and caches.

---

### Question 5

Explain EC2 Instance Metadata vs User Data.

### Answer

**Instance Metadata** is data about your instance (like public IP, ID) accessible from within the instance. **User Data** is a script or data used to configure the instance during its first boot (Bootstrapping).

### Explanation

- **Metadata URL**: `http://169.254.169.254/latest/meta-data/`.
- **User Data**: Used to install updates, packages, or download code during the "Launch" phase.

---

### Question 6

How do Security Groups differ from Network ACLs (NACLs)?

### Answer

Security Groups are stateful firewalls at the **instance level**, while NACLs are stateless firewalls at the **subnet level**.

### Explanation

- **Security Group (Stateful)**: If you allow inbound traffic, outbound return traffic is automatically allowed. No "Deny" rules.
- **NACL (Stateless)**: You must explicitly allow both inbound and outbound traffic. Supports "Deny" rules. NACLs are evaluated before SGs.

---

### Question 7

What is an Elastic IP (EIP) and when should you use it?

### Answer

An EIP is a static, public IPv4 address designed for dynamic cloud computing.

### Explanation

- **Benefit**: You can remap it to another instance in your account if the current one fails, masking the failure from your users.
- **Cost**: Free if attached to a running instance; otherwise, AWS charges a small hourly fee to discourage wasting IP addresses.

---

### Question 8

What is "Horizontal" vs "Vertical" scaling in EC2?

### Answer

Vertical scaling means increasing the capacity of an existing instance (e.g., changing from m5.large to m5.xlarge). Horizontal scaling means adding more instances to the pool.

### Explanation

- **Horizontal**: achieved via Auto Scaling Groups (ASG). Highly resilient and scalable.
- **Vertical**: Requires downtime (instance stop/start). Limited by the largest available instance size.

---

### Question 9

How do you achieve High Availability with EC2?

### Answer

By deploying instances across multiple **Availability Zones (AZs)** and using a **Load Balancer (ELB)** to distribute traffic.

### Explanation

- **Multi-AZ**: Ensures that if one data center fails, your application remains reachable from another.
- **ASG**: Automatically maintains the desired number of instances across these AZs.

---

### Question 10

What are EBS Snapshots?

### Answer

Snapshots are incremental backups of EBS volumes that are stored in Amazon S3.

### Explanation

- **Incremental**: Only the blocks that changed since the last snapshot are saved.
- **Utility**: Used to restore volumes, create new volumes in different AZs, or create custom AMIs.
- **Point-in-time**: Captures a snapshot of the volume at a specific moment.
