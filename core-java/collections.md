# Core Java: Collections Framework

### Question 1

How does a `HashMap` work internally in Java 8+?

### Answer

`HashMap` works on the principle of hashing. It uses a `Node[]` array to store key-value pairs. Each node contains a hash, key, value, and a reference to the next node.

### Explanation

- **Hashing**: When `put(key, value)` is called, the key's `hashCode()` is used to calculate the bucket index.
- **Index Calculation**: `index = (n - 1) & hash`.
- **Collision Handling**: If two keys result in the same index, they are stored in a linked list (chaining).
- **Treeification**: In Java 8, if the number of elements in a bucket exceeds a threshold (TREEIFY_THRESHOLD = 8) and the total capacity is at least 64, the linked list is converted into a **Red-Black Tree**. This improves the worst-case time complexity from $O(n)$ to $O(\log n)$.
- **Load Factor**: Default is 0.75. If the map exceeds `capacity * loadFactor`, it doubles its size and rehashing occurs.

### Example

```java
HashMap<String, Integer> map = new HashMap<>();
map.put("Alice", 25);
```

---

### Question 2

What is the difference between `Fail-Fast` and `Fail-Safe` iterators?

### Answer

Fail-fast iterators throw `ConcurrentModificationException` if the collection is modified while iterating, whereas fail-safe iterators work on a clone and do not throw this exception.

### Explanation

- **Fail-Fast**: Found in standard collections like `ArrayList`, `HashSet`. They use an internal `modCount` variable. If it changes during iteration, it throws an exception immediately.
- **Fail-Safe (Non-Fail-Fast)**: Found in concurrent collections like `CopyOnWriteArrayList` or `ConcurrentHashMap`. They iterate over a snapshot of the collection or use specific data structures that allow safe concurrent access.
- **Production Tip**: Use `ConcurrentHashMap` when multiple threads need to read/write concurrently to avoid synchronization overhead of `Hashtable`.

---

### Question 3

Difference between `ArrayList` and `LinkedList`. When to use which?

### Answer

`ArrayList` is backed by a dynamic array, while `LinkedList` is a doubly linked list. Use `ArrayList` for frequent access and `LinkedList` for frequent insertions/deletions at the ends.

### Explanation

- **ArrayList**:
  - Random access is $O(1)$.
  - Insertion/Deletion is $O(n)$ in the worst case (due to shifting).
  - More memory-efficient for storing elements.
- **LinkedList**:
  - Implements `List` and `Deque`.
  - Access is $O(n)$.
  - Insertion/Deletion is $O(1)$ if you have the pointer/reference.
- **Practical Insight**: In modern hardware, `ArrayList` almost always performs better due to **CPU Cache Locality**, as elements are stored contiguously in memory. `LinkedList` nodes are scattered, leading to cache misses.

---

### Question 4

How does `ConcurrentHashMap` achieve high concurrency?

### Answer

`ConcurrentHashMap` uses a fine-grained locking mechanism (CAS and `synchronized` on bucket level) rather than locking the entire map.

### Explanation

- **Java 7**: Used "Segment-based locking" (ReentrantLock on chunks of the map).
- **Java 8+**:
  - Abandoned segments.
  - Uses **CAS (Compare-And-Swap)** for inserting the first node in a bucket.
  - Uses `synchronized` ONLY on the head of the bucket when handling collisions or treeification.
  - Allows multiple threads to read concurrently without any locking.
  - `size()` implementation is complex to avoid a global bottleneck.

---

### Question 5

What is the importance of `hashCode()` and `equals()` contract?

### Answer

If two objects are equal according to `equals(Object)`, they must return the same value from `hashCode()`.

### Explanation

- Failing to override `hashCode()` when `equals()` is overridden breaks collections like `HashMap` and `HashSet`.
- A "collision" in a `HashMap` occurs when distinct keys produce the same `hashCode()`.
- If two objects have different `hashCode()`, they don't have to be unequal, but it helps performance if they are.
- **Rule of Thumb**: Always use the same fields in both methods. Use IDE generators or Lombok's `@EqualsAndHashCode` to ensure correctness.
