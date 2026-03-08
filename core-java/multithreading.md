# Core Java: Multithreading

### Question 1

Explain the lifecycle of a Thread in Java.

### Answer

A thread can be in one of these states: **NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, or TERMINATED**.

### Explanation

- **NEW**: Thread object created but `start()` not called.
- **RUNNABLE**: Ready to run or currently running.
- **BLOCKED**: Waiting for a monitor lock to enter/re-enter a synchronized block.
- **WAITING**: Waiting indefinitely for another thread to perform a specific action (`Object.wait()`, `Thread.join()`).
- **TIMED_WAITING**: Waiting for a specified period (`Thread.sleep(ms)`, `wait(ms)`).
- **TERMINATED**: Execution finished.
- **Production-Note**: Use `jstack` or Actuator `/threaddump` to diagnose threads stuck in "BLOCKED" or "WAITING" states in production.

---

### Question 2

What is the difference between `Runnable` and `Callable`?

### Answer

`Runnable` doesn't return a result and cannot throw checked exceptions, while `Callable` returns a `Future` and can throw checked exceptions.

### Explanation

- **Runnable**: `void run()`. Best for fire-and-forget tasks.
- **Callable**: `V call() throws Exception`. Best for tasks where you need the result back.
- **Future**: Used to get the result of `Callable`. `future.get()` is a blocking call.
- **Modern Alternative**: Use `CompletableFuture` for non-blocking asynchronous programming.

### Example

```java
ExecutorService executor = Executors.newFixedThreadPool(1);
Future<String> future = executor.submit(() -> "Hello from Callable");
String result = future.get(); // Blocks until result is ready
```

---

### Question 3

Explain `ThreadLocal` and its use cases.

### Answer

`ThreadLocal` provides variables that are local to a specific thread. Each thread has its own independently initialized copy of the variable.

### Explanation

- **How it works**: Internal map in the `Thread` object stores these variables.
- **Use Cases**:
  - Storing User Context/IDs in web applications.
  - Transaction IDs for logging.
  - SimpleDateFormat (which is not thread-safe).
- **Memory Leak Warning**: Always call `threadLocal.remove()` in a `finally` block, especially when using thread pools. Threads are reused, so `ThreadLocal` values persist if not cleared, leading to memory leaks and cross-request data contamination.

---

### Question 4

What is `volatile` keyword and when should you use it?

### Answer

`volatile` ensures that a variable is always read from and written to "main memory," bypassing CPU caches. It provides **Visibility** but not **Atomicity**.

### Explanation

- **Visibility**: If Thread A updates a volatile variable, Thread B is guaranteed to see the latest value immediately.
- **Memory Barrier**: It prevents instruction reordering by the compiler/CPU around the volatile access.
- **Avoid when**: You need atomicity (e.g., `count++`). Use `AtomicInteger` instead. `volatile` is perfect for "flag" variables used to stop a thread.

---

### Question 5

Difference between `synchronized` block and `ReentrantLock`.

### Answer

`synchronized` is implicit and managed by JVM, while `ReentrantLock` is an explicit lock from `java.util.concurrent.locks` with more advanced features.

### Explanation

- **Synchronized**:
  - Simple syntax.
  - Automatically released.
  - Non-fair by default.
- **ReentrantLock**:
  - **Fairness**: Can be set to grant access to the longest-waiting thread.
  - **Interruptibility**: `lockInterruptibly()`.
  - **Try Lock**: `tryLock()` allows a thread to back off if the lock is held, avoiding deadlocks.
  - **Multiple Conditions**: Can have multiple `Condition` objects for finer-grained signaling.
- **Production Advice**: Prefer `synchronized` unless you specifically need `ReentrantLock`'s advanced features, as JVM optimizations (like biased locking and lock coarsening) favor `synchronized`.
