# Core Java: Garbage Collection

### Question 1

Explain the concept of Generational Garbage Collection.

### Answer

JVM divides the heap into generations based on the age of objects: **Young Generation, Old (Tenured) Generation, and Permanent/Metaspace**.

### Explanation

- **Weak Generational Hypothesis**: Most objects die young.
- **Young Generation**:
  - Further divided into **Eden Space** and two **Survivor Spaces (S0, S1)**.
  - New objects are created in Eden.
  - **Minor GC** occurs here. Surviving objects move to Survivor spaces and eventually to Old Gen.
- **Old Generation**:
  - Stores long-lived objects.
  - **Major GC (Full GC)** occurs here. It is more expensive and stops the world (STW) for longer.
- **Benefit**: Collecting the young generation frequently is fast because most objects are dead.

---

### Question 2

What is the G1 Garbage Collector?

### Answer

G1 (Garbage First) is a server-style collector that divides the heap into equal-sized regions and collects those with the most "garbage" first to meet pause-time goals.

### Explanation

- **Design Goals**: High throughput with predictable, low pause times.
- **How it works**:
  - Replaced CMS in Java 9 as default.
  - It maintains a "Remembered Set" to track cross-region references.
  - Performs mixed collections (both Young and Old regions).
- **Tuning**: Main parameter is `-XX:MaxGCPauseMillis=200` (default).

---

### Question 3

What are the different types of Garbage Collectors in Java?

### Answer

Main types are **Serial, Parallel, CMS (deprecated), G1, and ZGC/Shenandoah**.

### Explanation

- **Serial**: Single-threaded. Good for small CLI tools.
- **Parallel**: Uses multiple threads for minor GC. High throughput, but has STW pauses.
- **CMS (Concurrent Mark Sweep)**: Aimed for low latency but was complex and had fragmentation issues. Deprecated.
- **ZGC (Z Garbage Collector)**: Scalable, low-latency collector (pauses < 1ms) that can handle TBs of heap. Available in modern Java (11, 17, 21).

---

### Question 4

Difference between "Minor GC", "Major GC", and "Full GC".

### Answer

- **Minor GC**: Occurs in the Young Gen. Frequent and fast.
- **Major GC**: Occurs in the Old Gen.
- **Full GC**: Cleans the entire heap (Young + Old + Metaspace). Very disruptive.

### Explanation

- **Avoid Full GC**: Frequent Full GCs are a sign of memory leaks or poorly tuned heap size/GC.
- **STW (Stop-The-World)**: Most GC events pause application threads. Tuning's goal is to minimize these pauses.

---

### Question 5

How do you identify a memory leak in a Java application?

### Answer

Use profiling tools to analyze heap dumps and track objects that are not being garbage collected even though they are no longer used.

### Explanation

- **Tools**: VisualVM, JProfiler, Eclipse MAT (Memory Analyzer Tool), and command-line `jmap`.
- **Symptoms**:
  - Gradually increasing memory usage in Old Gen.
  - Frequent Full GCs.
  - Eventually, `java.lang.OutOfMemoryError: Java heap space`.
- **Common Causes**:
  - Static collections (e.g., a `HashMap` that is never cleared).
  - Unclosed resources (connections, streams).
  - `ThreadLocal` variables not cleared in web servers.
  - Improper `hashCode`/`equals` in keys of hash-based collections.
