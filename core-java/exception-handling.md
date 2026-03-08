# Core Java: Exception Handling

### Question 1

Explain the hierarchy of Exceptions in Java.

### Answer

All exception classes are subtypes of `java.lang.Throwable`. The two main branches are `Error` and `Exception`. `Exception` is further divided into checked exceptions and unchecked (Runtime) exceptions.

### Explanation

- **Throwable**: The root class.
- **Error**: Serious problems that a reasonable application should not try to catch (e.g., `OutOfMemoryError`, `StackOverflowError`).
- **Exception**:
  - **Checked Exceptions**: Subclasses of `Exception` but not `RuntimeException`. Must be handled or declared (e.g., `IOException`, `SQLException`).
  - **Unchecked (Runtime) Exceptions**: Subclasses of `RuntimeException`. Not caught at compile-time (e.g., `NullPointerException`, `ArrayIndexOutOfBoundsException`).
- **Philosophy**: Use checked exceptions for recoverable conditions and unchecked for programming errors.

---

### Question 2

What is the difference between `throw` and `throws`?

### Answer

`throw` is used to explicitly throw an exception from a method or block, while `throws` is used in a method signature to declare that the method might throw certain exceptions.

### Explanation

- **throw**: Followed by an instance (e.g., `throw new Exception("Error")`). Used to pause the execution and pass control to the catch block.
- **throws**: Followed by class names (e.g., `void method() throws IOException`). Informs the caller to handle these exceptions.
- **Best Practice**: Don't use `throws Exception` (too broad). Be specific.

---

### Question 3

Explain Try-with-Resources and its benefits.

### Answer

Introduced in Java 7, it's a `try` block that declares one or more resources. It ensures that each resource is closed at the end of the statement.

### Explanation

- **AutoCloseable**: Resources must implement the `AutoCloseable` interface.
- **Benefit**: Eliminates the need for verbose `finally` blocks to close streams, database connections, etc.
- **Suppressed Exceptions**: If an exception is thrown in the try block and another in `close()`, the one from the try block is thrown, and the `close()` exception is "suppressed".
- **Example**:

  ```java
  try (BufferedReader br = new BufferedReader(new FileReader(path))) {
      return br.readLine();
  } // Automatically closed here
  ```

---

### Question 4

Can we have a `try` block without a `catch` block?

### Answer

Yes, as long as there is either a `finally` block or it is a "try-with-resources" statement.

### Explanation

- **Try-Finally**: Used when you want to ensure resource cleanup but want the exception to propagate up.
- **Try-with-resources**: Can stand alone because the "cleanup" (closing) is implicit.
- **Practical Note**: Usually, you want either a `catch` for recovery/logging or a `finally` for cleanup.

---

### Question 5

What is "Exception Tunneling" or "Exception Wrapping"?

### Answer

It's the practice of catching a low-level exception and re-throwing it as a higher-level, more meaningful exception, often keeping the original as the "cause".

### Explanation

- **Reason**: To maintain abstraction levels. A service layer shouldn't expose `SQLException` from the DAO layer; it should throw a `ServiceException`.
- **Implementation**: `throw new CustomException("High level error", originalException)`.
- **Benefit**: Provides cleaner APIs while preserving the root cause stack trace for debugging.
