# AWS: Auto Scaling

### Question 1

What is an EC2 Auto Scaling Group (ASG)?

### Answer

An ASG is a collection of EC2 instances that are treated as a logical grouping for the purposes of automatic scaling and management.

### Explanation

- **Desired Capacity**: The number of instances the ASG attempts to maintain.
- **Minimum/Maximum Size**: The boundaries within which the ASG can scale.
- **Self-Healing**: If an instance fails a health check, the ASG automatically terminates it and launches a new one to maintain the desired capacity.

---

### Question 2

Explain the difference between "Scale-Out" and "Scale-In".

### Answer

**Scale-Out** means adding more instances to the group to handle increased demand. **Scale-In** means removing instances to save costs when demand decreases.

### Explanation

- **Trigger**: Usually triggered by CloudWatch Alarms based on metrics like Average CPU Utilization or Request Count per Target.

---

### Question 3

What are the different types of Scaling Policies in ASG?

### Answer

Key types include **Target Tracking, Step Scaling, Simple Scaling, and Scheduled Scaling**.

### Explanation

- **Target Tracking**: You specify a target value for a metric (e.g., "Keep average CPU at 50%"). ASG automatically adjusts as needed. (Easiest and recommended).
- **Step Scaling**: Define steps (e.g., "If CPU > 70%, add 2; if CPU > 85%, add 4").
- **Scheduled Scaling**: Scale based on known time patterns (e.g., "Scale up every Monday at 9 AM").

---

### Question 4

What is an ASG "Cooldown Period"?

### Answer

A configurable period after a scaling activity completes, during which the ASG does not launch or terminate additional instances, allowing the metrics to stabilize.

### Explanation

- **Why**: Prevents "flapping" or over-compensation where multiple instances are launched before the first one has finished its bootstrapping and reduced the CPU load.

---

### Question 5

How does Load Balancing (ELB) work with Auto Scaling?

### Answer

The ELB serves as the entry point and distributes traffic to the instances within the ASG. ASG automatically registers new instances with the ELB and deregisters terminated ones.

### Explanation

- **Health Checks**: ASG can use ELB health checks. If ELB reports an instance as unhealthy, ASG replaces it.

---

### Question 6

Explain "Launch Templates" vs "Launch Configurations".

### Answer

Both define how to launch an instance (AMI, Instance Type, Key Pair, etc.). **Launch Templates** are the modern version that supports versioning and advanced features like T2/T3 Unlimited.

### Explanation

- **Launch Configurations**: Immutable; you have to create a new one every time you want to change something. Legacy feature.
- **Launch Templates**: Recommended. Allows you to define multiple versions and easily roll back or update your ASG to use a new template version.

---

### Question 7

What is ASG "Instance Termination Policy"?

### Answer

A set of rules that determines which specific instance to terminate first during a Scale-In event.

### Explanation

- **Default Policy**: Designed to maintain balance across Availability Zones (AZs). It identifies the AZ with the most instances and selects the oldest instance or the one closest to the next billing hour.

---

### Question 8

What is Amazon EC2 Auto Scaling "Warm Pools"?

### Answer

A group of pre-initialized EC2 instances that are sitting stopped but ready to be quickly moved into the ASG.

### Explanation

- **Why**: Dramatically reduces the "Time to Service" for applications that have complex/long bootstrapping processes.

---

### Question 9

How do you scale an application across multiple AZs?

### Answer

By configuring the ASG to use subnets in multiple Availability Zones.

### Explanation

- **Zonal Balance**: ASG automatically attempts to keep the same number of instances in each AZ to ensure high availability. If one AZ goes down, the instances in other AZs continue to serve traffic.

---

### Question 10

What are "Predictive Scaling" policies?

### Answer

A feature that uses machine learning to analyze your historical traffic patterns and proactively schedule scaling actions before the actual demand spikes.

### Explanation

- **Advantage**: It's more proactive than reactive scaling. Great for daily/weekly traffic cycles.
