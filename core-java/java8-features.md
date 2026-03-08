# Core Java: Java 8 Features

### Question 1

What are the main features introduced in Java 8?

### Answer

Key features include **Lambda Expressions, Streams API, Functional Interfaces, Default/Static methods in Interfaces, Optional Class, and Date/Time API**.

### Explanation

- **Functional Programming**: Java moved from pure Object-Oriented to incorporating functional concepts.
- **Efficiency**: Streams and Lambdas allow writing more concise and readable code, and support easy parallelism.

---

### Question 2

Explain the Stream API. Difference between `map()` and `flatMap()`.

### Answer

Streams allow functional-style operations on collections. `map()` transforms each element, while `flatMap()` flattens multiple streams into one.

### Explanation

- **map()**: `Stream<T> -> Stream<R>`. 1-to-1 mapping.
  - Example: Converting a list of strings to their lengths.
- **flatMap()**: `Stream<T> -> Stream<Stream<R>> -> Stream<R>`. 1-to-many mapping.
  - Example: Converting a list of objects, each containing a list, into a single flattened list of those sub-objects.
- **Note**: Streams are **lazy**. Intermediate operations (filter, map) are not executed until a terminal operation (collect, findFirst) is called.

---

### Question 3

What is the `Optional` class and why was it introduced?

### Answer

`Optional` is a container object used to represent the presence or absence of a value, helping to avoid `NullPointerException`.

### Explanation

- **Design Intent**: Not intended to replace every null, but to be used as a **return type** to explicitly signify a "no result" condition.
- **Best Practices**:
  - Avoid `optional.get()`; use `orElse()`, `orElseGet()`, or `orElseThrow()`.
  - Don't use `Optional` for fields or constructor parameters (not serializable).
- **Production-Note**: Use it to force the caller to think about the "not found" case.

---

### Question 4

How do Default and Static methods in interfaces work?

### Answer

Default methods allow adding new functionality to interfaces without breaking existing implementations. Static methods allow utility methods within the interface.

### Explanation

- **Default**: Defined with `default` keyword. Can be overridden.
- **Diamond Problem**: If a class implements two interfaces with the same default method signature, the class MUST override the method to resolve the ambiguity.
- **Static**: Cannot be overridden. Called using `InterfaceName.methodName()`.

---

### Question 5

Difference between `Intermediate` and `Terminal` operations in Streams.

### Answer

Intermediate operations return a new stream and are lazy. Terminal operations produce a result (or side-effect) and trigger the stream processing.

### Explanation

- **Intermediate**: `filter()`, `map()`, `sorted()`, `distinct()`, `limit()`.
- **Terminal**: `collect()`, `forEach()`, `count()`, `reduce()`, `anyMatch()`.
- **Example**:

  ```java
  List<String> names = list.stream()
      .filter(s -> s.startsWith("A")) // Intermediate
      .map(String::toUpperCase)     // Intermediate
      .collect(Collectors.toList());// Terminal - triggers execution
  ```

- **Performance**: Chaining intermediate operations doesn't mean iterating the collection multiple times; JVM optimizes it into a single pipeline.
