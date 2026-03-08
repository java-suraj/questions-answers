# DevOps: CI/CD Pipelines

### Question 1

Explain the difference between Continuous Integration (CI), Continuous Delivery (CD), and Continuous Deployment.

### Answer

- **CI**: Developers frequently merge their changes to a shared repository, where automated builds and tests are run.
- **Continuous Delivery**: The code is always in a "deployable" state. Deployment to production requires manual approval.
- **Continuous Deployment**: Every change that passes all stages of the pipeline is automatically released to production.

---

### Question 2

What is a Jenkinsfile?

### Answer

A text file that contains the definition of a Jenkins Pipeline and is checked into source control.

### Explanation

- **Pipeline as Code**: Allows versioning, auditing, and easier management of the build process.

---

### Question 3

Explain "Blue-Green" vs "Canary" Deployment in a CI/CD context.

### Answer

- **Blue-Green**: Switching 100% of traffic from the old version (Blue) to the new version (Green).
- **Canary**: Gradually shifting a small percentage of traffic to the new version to monitor for errors before full rollout.

---

### Question 4

What is a "Build Artifact"?

### Answer

A file (like a JAR, WAR, or Docker Image) produced during the build process that is ready to be deployed.

---

### Question 5

Explain "Gated Commits" or "Pull Request Builds".

### Answer

A workflow where a developer's changes are only merged into the main branch *after* a CI pipeline has successfully built and tested those changes on a separate branch.

---

### Question 6

What is "Infrastructure as Code" (IaC) and how does it fit into CI/CD?

### Answer

Managing server infrastructure through code (Terraform, CloudFormation). In a CI/CD pipeline, IaC ensures that the environment is provisioned and configured automatically and consistently before the code is deployed.

---

### Question 7

Explain the role of a "Container Registry" (like ECR or Docker Hub).

### Answer

A central place to store and manage your Docker images. The CI pipeline pushes the image to the registry, and the CD pipeline pulls it during deployment.

---

### Question 8

What is "Static Code Analysis" (SonarQube) and where does it fit?

### Answer

Tools that examine the source code without executing it to find bugs, security vulnerabilities, or code smells. It usually runs during the **CI** phase.

---

### Question 9

How do you handle "Database Migrations" in an automated pipeline?

### Answer

Using tools like Flyway or Liquibase. The migration scripts are included in the source code, and the deployment tool runs them against the target database before starting the new version of the app.

---

### Question 10

What are "Environment Variables" and "Secrets" in CI/CD?

### Answer

Configurations that change between environments (Dev vs Prod). Secrets (like DB passwords) should be stored in a secure vault and injected into the pipeline at runtime.

---

### Question 11

Explain "GitHub Actions".

### Answer

A CI/CD tool integrated directly into GitHub that allows you to automate workflows based on events like pushes, pull requests, or releases.

---

### Question 12

What is the "Inner Loop" vs "Outer Loop" of development?

### Answer

- **Inner Loop**: The fast cycle of coding and local testing by a developer.
- **Outer Loop**: The slower, automated cycle that starts after a push (CI/CD, integration testing, staging, and finally production).
