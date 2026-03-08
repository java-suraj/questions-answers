# Testing: Integration Testing

### Question 1

What is Integration Testing and how does it differ from Unit Testing?

### Answer

Integration testing verifies that different modules or services work together correctly. Unlike Unit tests, integration tests involve real databases, external APIs, or message brokers.

---

### Question 2

What is "Testcontainers"?

### Answer

A Java library that supports JUnit tests by providing lightweight, throwaway instances of common databases, Selenium web browsers, or anything else that can run in a Docker container.

### Explanation

- **Benefit**: No more "It works on my machine". Every developer and the CI pipeline run the exact same DB version, starting from a clean state.

---

### Question 3

Explain `@SpringBootTest` annotation.

### Answer

It's an annotation that tells Spring Boot to look for a main configuration class and use it to start an **ApplicationContext**.

### Explanation

- **Full Context**: By default, it starts the full context, which can be slow. Use "slices" like `@DataJpaTest` or `@WebMvcTest` for faster, more focused integration tests.

---

### Question 4

What is "WireMock" and why is it used?

### Answer

WireMock is a tool for mocking HTTP-based services. It allows you to simulate responses from external APIs that your service depends on.

### Explanation

- **Scenario**: Your service calls a 3rd party Payment Gateway. You use WireMock to simulate "Success", "Failure", and "Timeout" scenarios without actually hitting their live API.

---

### Question 5

Explain `@MockBean` vs `@SpyBean`.

### Answer

- **@MockBean**: Adds a mock of a bean to the Spring ApplicationContext, replacing any existing bean of the same type.
- **@SpyBean**: Similar to `@Spy`, but the spied instance is part of the Spring ApplicationContext.

---

### Question 6

How do you test REST APIs in Spring Boot?

### Answer

Using **MockMvc** for server-side testing (without starting a server) or **RestTemplate/TestRestTemplate/WebTestClient** for full end-to-end HTTP tests.

### Explanation

- **MockMvc**: Fast because it doesn't start the HTTP server.
- **WebTestClient**: Modern, non-blocking alternative.

---

### Question 7

What is "Contract Testing" (Pact)?

### Answer

A technique for testing integration between a "Provider" and a "Consumer". It ensures that the provider's API matches what the consumer expects.

### Explanation

- **Why**: Prevents breaking changes in microservices. If the provider changes a field name, the contract test will fail before the code is even deployed.

---

### Question 8

Explain "Dirty Context" in Spring tests.

### Answer

If a test modifies the state of a Spring bean (e.g., using a Mock), the context is considered "dirty". Spring will have to restart the context for the next test, which slows down the suite.

### Explanation

- **Annotation**: `@DirtiesContext` can be used to tell Spring to recreate the context, but it should be a last resort.

---

### Question 9

How do you test database migrations?

### Answer

By using tools like Flyway or Liquibase in your integration tests (with Testcontainers) and verifying the schema against expected results.

---

### Question 10

What are "Abridged" or "Slicing" tests in Spring Boot?

### Answer

Annotations that only load a subset of the ApplicationContext.

- **@DataJpaTest**: Only loads JPA-related beans.
- **@WebMvcTest**: Only loads Web-related beans (Controllers).

---

### Question 11

How do you handle "Asynchronous" operations in tests?

### Answer

By using libraries like **Awaitility**, which allow you to wait (with a timeout) until a certain condition is met (e.g., a record is finally inserted into the database by a background thread).

---

### Question 12

Explain "Test Double" and its types.

### Answer

A generic term for any object that stands in for a real object during a test.

- **Dummy**: Passed around but never used.
- **Fake**: Has a working implementation but not suitable for production (e.g., H2 DB).
- **Stub**: Provides canned answers.
- **Mock**: Objects pre-programmed with expectations.
- **Spy**: Wraps a real object to track its usage.
