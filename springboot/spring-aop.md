# Spring: Aspect Oriented Programming (AOP)

### Question 1

What is AOP and what are its main use cases in a Spring application?

### Answer

AOP (Aspect-Oriented Programming) is a programming paradigm that allows modularizing "cross-cutting concerns" (functionality that affects multiple layers) without polluting the core business logic.

### Explanation

- **Cross-cutting Concerns**: Concerns that span multiple parts of the application.
- **Common Use Cases**:
  - **Logging**: Logging method entry/exit and execution time.
  - **Transaction Management**: Automatically starting/committing transactions.
  - **Security**: Checking permissions before method execution.
  - **Caching**: Checking cache before executing a method.
  - **Performance Monitoring**: Measuring execution time of service methods.

---

### Question 2

Explain the key terms in AOP: Aspect, JoinPoint, Advice, and Pointcut.

### Answer

- **Aspect**: A module that encapsulates a cross-cutting concern (e.g., a Logging aspect).
- **JoinPoint**: A specific point during execution (e.g., method execution, exception handling).
- **Advice**: The action taken by an aspect at a particular JoinPoint (What to do).
- **Pointcut**: A predicate that matches JoinPoints (Where to do it).

### Explanation

- **How they fit**: A **Pointcut** selects certain **JoinPoints**, and an **Advice** is executed at those points. An **Aspect** combines both.

---

### Question 3

What are the different types of Advice?

### Answer

- **@Before**: Runs before the JoinPoint.
- **@AfterReturning**: Runs after a JoinPoint completes normally.
- **@AfterThrowing**: Runs if a method exits by throwing an exception.
- **@After**: Runs regardless of the outcome (like a `finally` block).
- **@Around**: The most powerful advice. It can perform custom behavior before and after the method execution, and even decide whether to proceed with the method call.

### Explanation

- **@Around** usage: It takes a `ProceedingJoinPoint` as a parameter. You must call `joinPoint.proceed()` to execute the actual target method.

---

### Question 4

How does Spring AOP work internally? (JDK Dynamic Proxy vs. CGLIB)

### Answer

Spring AOP uses Proxy patterns to implement aspects. By default, it uses **JDK Dynamic Proxies** if the target class implements an interface, otherwise, it uses **CGLIB**.

### Explanation

- **JDK Dynamic Proxy**: Creates a proxy that implements the same interfaces as the target.
- **CGLIB**: Creates a subclass of the target class at runtime. It cannot proxy `final` classes or `final` methods.
- **Proxy Limitation**: AOP only works for methods called from "outside" the bean. If a bean calls its own internal method (`this.method()`), the proxy is bypassed, and the aspect is not triggered.

---

### Question 5

What is the difference between Spring AOP and AspectJ?

### Answer

Spring AOP is a simpler Proxy-based AOP framework primarily focused on method execution within Spring beans. AspectJ is a full-blown AOP framework that uses bytecode weaving.

### Explanation

- **Spring AOP**:
  - Runtime weaver.
  - Only supports method execution JoinPoints.
  - Integrated with Spring IoC.
- **AspectJ**:
  - Compile-time, Post-compile, or Load-time weaving.
  - Supports many JoinPoints (field access, constructor calls, etc.).
  - Better performance but more complex to set up.
- **Relationship**: Spring integrates with AspectJ for many features (like using AspectJ pointcut expressions) but uses its own proxy-based runtime by default.
