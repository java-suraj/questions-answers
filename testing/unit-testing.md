# Testing: Unit Testing

### Question 1

What is Unit Testing and why is it important?

### Answer

Unit testing involves testing the smallest bits of code (usually individual methods) in isolation. It's important because it catches bugs early, documents the code's behavior, and enables safe refactoring.

### Explanation

- **Isolation**: Dependencies are mocked or stubbed.
- **Speed**: Should be extremely fast.
- **Reliability**: Provides a safety net for developers.

---

### Question 2

What's new in JUnit 5 compared to JUnit 4?

### Answer

JUnit 5 (Jupiter) is modular, supports Java 8+ features (Lambdas, Streams), and uses a more flexible architecture with `@Testable`.

### Explanation

- **Annotations**: `@BeforeEach`/`@AfterEach` instead of `@Before`/`@After`.
- **Lambda Support**: Better assertions and assumptions.
- **Extensions**: Replaces `@RunWith` and `@Rule` with the `@ExtendWith` extension model.
- **Dynamic Tests**: Allows creating tests at runtime.

---

### Question 3

Difference between `@Mock`, `@Spy`, and `@InjectMocks` in Mockito.

### Answer

- **@Mock**: Creates a complete mock of a class or interface where all methods return default values (null, 0).
- **@Spy**: Creates a partial mock. It calls real methods unless they are explicitly stubbed.
- **@InjectMocks**: Automatically injects mocks or spies into the fields of the object being tested.

### Explanation

- **Production Tip**: Use `@InjectMocks` for your service class under test, and `@Mock` for its DAOs or external service dependencies.

---

### Question 4

Explain the "Given-When-Then" pattern (BDD style).

### Answer

A template for writing tests:

- **Given**: The setup/pre-conditions.
- **When**: The action being tested.
- **Then**: The expected outcome/assertions.

---

### Question 5

How do you test a method that returns `void`?

### Answer

By verifying the side effects. Usually, this means verifying that a dependency's method was called with specific arguments using Mockito's `verify()`.

### Example

```java
verify(myDao, times(1)).save(any(User.class));
```

---

### Question 6

What is Test-Driven Development (TDD)?

### Answer

A development process where you write the test *before* the actual code.

### Explanation

- **Cycle**: Red (Write failing test) -> Green (Write code to pass) -> Refactor (Cleanup code).
- **Benefit**: Leads to better design, higher coverage, and fewer bugs.

---

### Question 7

What is code coverage? Is 100% coverage always better?

### Answer

Code coverage is a metric showing the percentage of code executed during tests. 100% is not always better if the quality of assertions is low (e.g., "Assertionless tests").

### Explanation

- **Targets**: Usually, 70-80% is a healthy target. Focus on business-critical paths rather than getter/setter methods.

---

### Question 8

Difference between `Stubging` and `Mocking`.

### Answer

- **Stubbing**: Providing predefined return values for calls made during the test.
- **Mocking**: Not only providing data but also verifying *how* the dependency was called (frequency, order, arguments).

---

### Question 9

How handles "Constructor Injection" in Mockito tests?

### Answer

You can either manually instantiate the class in a `@BeforeEach` method passing the mocks, or use `@InjectMocks` which Mockito will attempt to use on the constructor.

---

### Question 10

What are "Parameterized Tests"?

### Answer

Tests that run multiple times with different input values, preventing code duplication.

### Example

```java
@ParameterizedTest
@ValueSource(strings = {"apple", "banana"})
void testWithStrings(String val) { ... }
```

---

### Question 11

What is "Mutation Testing"?

### Answer

A technique where small changes ("mutations") are made to the code to see if the existing tests fail. If they don't, the tests are considered "weak".

### Explanation

- **Tool**: PITest is a popular tool for Java.

---

### Question 12

How do you test Private methods?

### Answer

Generally, you **should not** test private methods directly. You should test them via the public methods that use them.

### Explanation

- **Design Smell**: If a private method is complex enough to need its own tests, it probably belongs in a separate service or utility class where it can be public/package-private.
