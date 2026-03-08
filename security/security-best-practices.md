# Security: Best Practices

### Question 1

What is the "OWASP Top 10"?

### Answer

A standard awareness document for developers and web application security. It represents a broad consensus about the most critical security risks to web applications.

### Explanation

- **Top Risks**: Broken Access Control, Cryptographic Failures, Injection (SQL, XSS), Insecure Design, Security Misconfiguration, and more.

---

### Question 2

How do you prevent SQL Injection in Java?

### Answer

By using **PreparedStatements** or an ORM like Hibernate that uses them internally.

### Explanation

- **Mechanism**: PreparedStatements separate the SQL code from the data. The data is treated as a literal value and never executed as part of the SQL command.

---

### Question 3

What is Cross-Site Scripting (XSS) and how to prevent it?

### Answer

XSS is an attack where malicious scripts are injected into trusted websites. Prevention involves **Input Validation and Output Encoding**.

### Explanation

- **Encoding**: Convert special characters like `<` to `&lt;` before displaying them in the browser.
- **Content Security Policy (CSP)**: A browser-level security layer that restricts where scripts can be loaded from.

---

### Question 4

Explain "Cross-Site Request Forgery" (CSRF).

### Answer

An attack that trick a user's browser into sending a malicious request to a site where they are already authenticated. Prevention involves using unique, per-session **CSRF Tokens**.

---

### Question 5

What is "Salt" in the context of password hashing?

### Answer

A random string added to a password before hashing. It ensures that two users with the same password have different hashes and prevents "Rainbow Table" attacks.

### Explanation

- **Algorithm**: Use strong algorithms like **BCrypt** or **Argon2**, which have built-in salting and are slow to prevent brute-force attacks.

---

### Question 6

Explain "Authentication" vs "Authorization".

### Answer

- **Authentication**: Verifying who you are (e.g., login).
- **Authorization**: Verifying what you are allowed to do (e.g., roles/permissions).

---

### Question 7

What is OAuth2 and what are its main "Flows"?

### Answer

An industry-standard protocol for authorization.

- **Authorization Code Flow**: Used for server-sid apps (Most secure).
- **Client Credentials Flow**: Used for machine-to-machine communication.
- **Implicit Flow**: Deprecated; used for SPAs.

---

### Question 8

What is the difference between "Symmetric" and "Asymmetric" Encryption?

### Answer

- **Symmetric**: The same key is used for both encryption and decryption (e.g., AES). Fast, but key exchange is difficult.
- **Asymmetric**: Different keys (Public and Private) are used (e.g., RSA). The public key encrypts; only the private key can decrypt. Slower, but more secure for key exchange.

---

### Question 9

What is "mTLS" (Mutual TLS)?

### Answer

A security process in which both the client and the server verify each other's certificates before establishing a connection. Common in Service Mesh/Microservice environments.

---

### Question 10

Explain "JWT" (JSON Web Token) and its structure.

### Answer

A compact, URL-safe means of representing claims to be transferred between two parties.

- **Structure**: `Header.Payload.Signature`.
- **Stateless**: Once issued, the server doesn't need to store the session; it just validates the signature.

---

### Question 11

What is "Broken Access Control"?

### Answer

A vulnerability where users can act outside of their intended permissions (e.g., a user viewing another user's private data by changing the ID in the URL).

---

### Question 12

Explain "Least Privilege" in the context of a Microservice's database credentials.

### Answer

Each service should have its own database user with permissions limited ONLY to its own schema and ONLY for the actions it needs (e.g., no `DROP TABLE` permissions).

---

### Question 13

What is "Data Masking" and "Tokenization"?

### Answer

- **Masking**: Obscuring parts of sensitive data (e.g., `XXXX-XXXX-1234`).
- **Tokenization**: Replacing sensitive data with a non-sensitive equivalent (a "token") that has no extrinsic value.

---

### Question 14

How do you secure "Secrets" in a CI/CD pipeline?

### Answer

Never hardcode secrets. Use environment variables injected at runtime or integrated secret management tools like AWS Secrets Manager or HashiCorp Vault.

---

### Question 15

What is a "Security Audit" vs "Penetration Testing"?

### Answer

- **Audit**: A systematic evaluation of an organization's security policies and procedures.
- **Penetration Testing**: A simulated attack to find vulnerabilities that an attacker could exploit.

---

### Question 16

Explain "Defense in Depth".

### Answer

A security strategy that uses multiple layers of security controls throughout an IT system. If one layer fails, another is in place to block the attack.
