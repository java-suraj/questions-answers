# Core Java: JVM Memory Model

### Question 1

Explain the JVM Architecture and its main components.

### Answer

The JVM consists of three main subsystems: **Class Loader Subsystem, Runtime Data Areas (Memory), and Execution Engine**.

### Explanation

- **Class Loader**: Loads, links, and initializes `.class` files.
- **Runtime Data Areas**:
  - **Method Area**: Stores class structures, metadata, and static variables.
  - **Heap**: Stores objects and arrays (Shared across threads).
  - **Stack**: Stores local variables and partial results per thread.
  - **PC Register**: Stores address of current instruction.
  - **Native Method Stack**: For native code (C/C++).
- **Execution Engine**:
  - **Interpreter**: Reads bytecode and executes.
  - **JIT Compiler**: Compiles frequently used code to native machine code for better performance.
  - **Garbage Collector**: Reclaims memory.

---

### Question 2

Difference between Stack and Heap Memory.

### Answer

Stack is used for static memory allocation (local variables, method calls), while Heap is used for dynamic memory allocation (Objects).

### Explanation

- **Heap**:
  - Globally accessible by all threads.
  - Objects live here.
  - Garbage collection occurs here.
  - `OutOfMemoryError` occurs if heap is full.
- **Stack**:
  - Thread-private memory.
  - LIFO structure.
  - Contains primitive variables and references to objects on the heap.
  - `StackOverflowError` occurs if recursion is too deep.
- **Production Fact**: Stack memory size is typically small (e.g., 1MB per thread), while Heap is much larger.

---

### Question 3

What is Metaspace in Java 8? How is it different from PermGen?

### Answer

Metaspace is a memory area for class metadata that replaced PermGen in Java 8. It is allocated from **native memory**, not the JVM heap.

### Explanation

- **PermGen (Java 7 and below)**:
  - Fixed size, leading to frequent `java.lang.OutOfMemoryError: PermGen space`.
  - Removed in Java 8.
- **Metaspace (Java 8+)**:
  - Can grow dynamically by default.
  - Managed via `-XX:MaxMetaspaceSize`.
  - Reduces the chance of OOM errors as it can use all available system memory if needed.

---

### Question 4

Explain the "Just-In-Time" (JIT) Compiler.

### Answer

JIT compiler is a component of the Execution Engine that improves performance by compiling bytecode into native machine code at runtime.

### Explanation

- **Hotspots**: JIT identifies "hot" areas of code (loops, frequently called methods).
- **Optimization**: It performs aggressive optimizations like inlining, constant folding, and dead code elimination.
- **Code Cache**: Compiled native code is stored in the "Code Cache" area of memory.
- **Tuning**: `-XX:CompileThreshold` can control when a method is considered "hot" enough to be JIT compiled.

---

### Question 5

How does the JVM handle String constants? (String Pool)

### Answer

JVM stores string literals in a special memory area called the **String Constant Pool** (SCP) within the Heap to save memory.

### Explanation

- **Interning**: When you create a string literal like `String s = "Hello"`, JVM checks SCP. If found, it returns the reference. If not, it creates a new object in SCP.
- **Heap vs SCP**: `new String("Hello")` creates two objects (one in heap, one potentially in SCP if not present) and returns the heap reference.
- **Memory Optimization**: String pooling reduces memory footprint as many strings are reused in applications.
- **Explicit Interning**: `s.intern()` can be used to manually put a string into the SCP.
