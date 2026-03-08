# AWS: Identity and Access Management (IAM)

### Question 1

What is AWS IAM and what are its core components?

### Answer

IAM is a web service that helps you securely control access to AWS resources. Its core components are **Users, Groups, Roles, and Policies**.

### Explanation

- **User**: Represents a person or application (Has credentials).
- **Group**: A collection of users with common permissions.
- **Role**: A set of permissions that can be assumed by anyone who needs it (No long-term credentials).
- **Policy**: A JSON document that defines permissions.

---

### Question 2

Explain the "Principle of Least Privilege".

### Answer

It is the security practice of granting users only the minimum permissions necessary to perform their jobs.

### Explanation

- **Implementation**: Start with zero permissions and add specific actions/resources as needed. Avoid using `*` (AdministratorAccess) in production.
- **Benefit**: Limits the blast radius in case of a credential leak or accidental misuse.

---

### Question 3

What is an IAM Role and when should you use it over an IAM User?

### Answer

An IAM Role is an identity that you can assume to gain temporary security credentials. Use Roles for **cross-account access**, **AWS services (like EC2 or Lambda)**, and **Identity Federation (SSO)**.

### Explanation

- **Security**: Roles are better than Users because they don't have permanent access keys. Credentials are automatically rotated by AWS.
- **EC2 Instance Profile**: Attaching a role to an EC2 instance allows applications running on it to call AWS services without hardcoding credentials in the code.

---

### Question 4

Difference between "Identity-based" and "Resource-based" policies.

### Answer

Identity-based policies are attached to IAM users/roles (Who can they access?). Resource-based policies are attached to the resource itself (e.g., S3 Bucket, Lambda function) and define who can access that resource.

### Explanation

- **IAM Policy**: Attached to Bob -> Bob can write to S3.
- **Bucket Policy**: Attached to Bucket-A -> Anyone in Account-X can read from this bucket.

---

### Question 5

What is the evaluation logic for IAM policies?

### Answer

The default is an **Implicit Deny**. Any **Explicit Deny** always overrides an Allow. An **Explicit Allow** is needed to grant permission.

### Explanation

1. Start with Deny.
2. Check all applicable policies.
3. If ANY policy has an Explicit Deny -> Deny.
4. If ANY policy has an Explicit Allow -> Allow.
5. If NO Allow found -> Deny (Implicit Deny).

---

### Question 6

What is MFA (Multi-Factor Authentication) in IAM?

### Answer

An extra layer of security that requires users to provide both something they know (password) and something they have (a code from a virtual or hardware device).

### Explanation

- **Enforcement**: Strong recommendation to enable MFA for the **Root user** and all IAM users with administrative privileges.

---

### Question 7

Explain "IAM Policy Variables".

### Answer

Variables allow you to create generic policies that adapt to different users or resources.

### Explanation

- **Example**: `arn:aws:s3:::my-bucket/${aws:username}/*` allows users to only access their own "folder" within a bucket based on their username.

---

### Question 8

What is the "Root User" and why should you avoid using it for daily tasks?

### Answer

The Root user is the identity you use to sign up for AWS. It has complete, unrestricted access to all resources and billing in the account.

### Explanation

- **Risk**: Cannot be restricted by any policy. If leaked, the entire account is compromised.
- **Best Practice**: Create an IAM user with Admin permissions for daily tasks and secure the Root user with MFA and a strong password.

---

### Question 9

What is IAM Federation?

### Answer

It allows you to use your existing corporate identities (from AD, Okta, etc.) to log into the AWS Management Console or access AWS APIs without creating individual IAM users for everyone.

### Explanation

- **SAML 2.0**: The industry standard used for most enterprise SSO integrations with AWS.
- **OIDC (OpenID Connect)**: Used for federating users from providers like Google or Facebook.

---

### Question 10

What is an "IAM Policy Simulator"?

### Answer

A tool provided by AWS to test and troubleshoot identity-based and resource-based policies.

### Explanation

- **Use Case**: Before applying a complex policy to production, you can simulate whether a user will have the intended access to specific API actions on specific resources.
