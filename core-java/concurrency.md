# Core Java: Advanced Concurrency

### Question 1

What is the Java Memory Model (JMM)?

### Answer

The JMM defines how the Java runtime interacts with the computer's memory to ensure consistent behavior of shared variables across multiple threads.

### Explanation

- **Main Memory vs. Working Memory**: Each thread has its own cache (working memory). JMM governs when values are flushed/synchronized with main memory.
- **Happens-Before Relationship**: A guarantee that action A performed by one thread is visible to action B in another thread.
  - Example: Writing to a `volatile` variable happens-before reading from it.
  - Example: Releasing a lock happens-before acquiring that same lock.

---

### Question 2

What are "Atomics" in Java? (`AtomicInteger`, `AtomicReference`, etc.)

### Answer

Atomic classes use low-level **CAS (Compare-And-Swap)** CPU instructions to perform lock-free, thread-safe operations on single variables.

### Explanation

- **Performance**: Faster than synchronization because they don't suspend threads (non-blocking).
- **CAS Operation**: It checks if the current value is equal to the "expected" value. If yes, it updates to the "new" value. If not, it fails (usually retries in a loop).
- **ABA Problem**: A value changes from A to B and back to A. A thread might think nothing changed. `AtomicStampedReference` solves this by adding a version/stamp.

---

### Question 3

Explain Different types of Thread Pools in `Executors`.

### Answer

- **FixedThreadPool**: Fixed number of threads. Unbounded queue.
- **CachedThreadPool**: Creates new threads as needed, reuses idle ones.
- **SingleThreadExecutor**: Exactly one thread. Guaranteed sequential execution.
- **ScheduledThreadPool**: For delayed or periodic tasks.
- **WorkStealingPool** (Java 8): Uses `ForkJoinPool` with all available processors.

### Explanation

- **Avoid `Executors.newCachedThreadPool()`**: In production, it can spawn infinite threads and cause OOM.
- **Better Approach**: Use `ThreadPoolExecutor` directly with a `LinkedBlockingQueue` that has a capacity.
- **Tuning**: Determine core/max pool size based on whether tasks are CPU-bound or I/O-bound.

---

### Question 4

What is `CountDownLatch` vs `CyclicBarrier`?

### Answer

`CountDownLatch` is used to make one thread wait for multiple other threads to finish, while `CyclicBarrier` is used for multiple threads to wait for each other at a common point.

### Explanation

- **CountDownLatch**:
  - **One-time use**: Cannot be reset.
  - Main thread calls `await()`, worker threads call `countDown()`.
- **CyclicBarrier**:
  - **Reusable**: Can be reset after all threads have passed the barrier.
  - All threads call `await()`.
  - Useful in parallel algorithms (e.g., matrix processing).

---

### Question 5

What is the `CompletableFuture`?

### Answer

Introduced in Java 8, it is a powerful API for asynchronous, non-blocking programming. It provides callbacks for handling results and allows chaining multiple async tasks.

### Explanation

- **Chaining**: `thenApply()`, `thenAccept()`, `thenCompose()`.
- **Combination**: `allOf()`, `anyOf()` to wait for multiple futures.
- **Error Handling**: `exceptionally()`, `handle()`.
- **Difference from Future**: `Future` is just a placeholder; you'd have to block (`get`) to see if it's done. `CompletableFuture` is proactive and event-driven.
