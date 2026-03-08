# AWS: Deployment Strategies

### Question 1

Explain "Blue-Green" Deployment.

### Answer

A strategy where two identical environments ("Blue" and "Green") are maintained. "Blue" is the current production; "Green" is the new version. Once tested, traffic is switched from Blue to Green.

### Explanation

- **Benefit**: Zero downtime and near-instant rollback (just switch traffic back to Blue).
- **Tool**: AWS Route 53 (Weighted routing) or Application Load Balancer (Target group shifting).

---

### Question 2

What is "Canary" Deployment?

### Answer

A strategy where a new version is rolled out to a small subset of users first. If no issues are found, it's gradually rolled out to 100% of the fleet.

### Explanation

- **Benefit**: Minimizes blast radius. If bugs occur, only a small percentage of users are affected.
- **Tool**: AWS CodeDeploy or App Mesh for fine-grained traffic control.

---

### Question 3

Explain "Rolling" (All-at-once vs One-at-a-time) Deployment.

### Answer

- **All-at-once**: All instances are updated simultaneously. Causes downtime.
- **Rolling (One-at-a-time)**: Instances are updated in small batches. No downtime, but the fleet runs two different versions simultaneously.

### Explanation

- **Rolling with Additional Batch**: Launches new instances first before terminating old ones to maintain 100% capacity during the entire deployment.

---

### Question 4

What is AWS Elastic Beanstalk?

### Answer

An easy-to-use PaaS (Platform as a Service) that allows you to deploy and scale web applications written in Java, .NET, PHP, Node.js, etc., without worrying about the underlying infrastructure.

### Explanation

- **Managed**: Handles provisioning (EC2, ASG, ELB, RDS) and health monitoring automatically.
- **Full Control**: You can still access the underlying EC2 instances if needed.

---

### Question 5

Explain AWS CodePipeline, CodeBuild, and CodeDeploy.

### Answer

Together they form a fully managed CI/CD pipeline:

- **CodePipeline**: Orchestrates the workflow (Source -> Build -> Deploy).
- **CodeBuild**: Compiles source code, runs tests, and produces artifacts.
- **CodeDeploy**: Automates the deployment of artifacts to EC2, Lambda, or ECS.

### Explanation

- **DevOps**: These tools allow for fully automated, low-risk software delivery cycles.

---

### Question 6

What is Infrastructure as Code (IaC) and what are the main AWS tools for it?

### Answer

IaC means managing and provisioning infrastructure through machine-readable definition files rather than manual configuration. Main tools involve **AWS CloudFormation** and **AWS CDK (Cloud Development Kit)**.

### Explanation

- **CloudFormation**: Uses YAML/JSON templates to declare resources.
- **AWS CDK**: Allows you to define infrastructure using familiar programming languages like Java, Python, or TypeScript. It compiles down to CloudFormation.

---

### Question 7

What is an AWS Lambda deployment?

### Answer

Deploying code to a serverless compute service where you only provide the code (as a ZIP or Container image) and AWS handles the execution environment.

### Explanation

- **Versions and Aliases**: You can create versions (e.g., Version 1, 2) and use Alarms to point to them (e.g., "prod" alias points to Version 2).
- **Traffic Shifting**: AWS CodeDeploy can perform linear or canary deployments for Lambda functions.

---

### Question 8

What is Amazon ECS (Elastic Container Service)?

### Answer

A highly scalable, high-performance container orchestration service that supports Docker containers.

### Explanation

- **Fargate**: A serverless compute engine for containers. You don't manage any EC2 instances.
- **EC2 Launch Type**: You manage the underlying EC2 instances that run your containers.

---

### Question 9

How do you roll back a failed deployment in AWS?

### Answer

- **CodeDeploy**: Can be configured to automatically roll back to the last known good version if an alarm is triggered.
- **Blue-Green**: Manually or automatically switch the Load Balancer/DNS back to the "Blue" environment.
- **CloudFormation**: Automatically rolls back the entire stack to the previous state if a resource failure occurs during creation/update.

---

### Question 10

What are "Deployment Groups" in AWS CodeDeploy?

### Answer

A set of individual instances or groups of instances (defined by tags or ASG names) to which a specific revision of your application will be deployed.

### Explanation

- **Configuration**: Defines whether to use Blue-Green or In-Place deployment, and the "Deployment Configuration" (e.g., `CodeDeployDefault.OneAtATime`).
