# System Design: Caching Strategies

### Question 1

Explain "Cache-Aside" (Lazy Loading) pattern.

### Answer

The application first checks the cache. If data is found (Cache Hit), it's returned. If not (Cache Miss), the app fetches from the DB, stores it in the cache, and then returns it.

### Explanation

- **Pros**: Only requested data is cached. Cache failures aren't fatal (app falls back to DB).
- **Cons**: First request to an item is always slow (miss). Potential for stale data if the DB is updated but the cache isn't.

---

### Question 2

What is "Read-Through" caching?

### Answer

Similar to Cache-Aside, but the library or framework handles the caching logic. The application treats the cache as the main data store.

### Explanation

- **Pros**: Cleaner application code (caching logic is abstracted).
- **Provider**: Requires a cache that supports this (e.g., standard in some Enterprise caches).

---

### Question 3

Explain "Write-Through" vs "Write-Around" vs "Write-Back".

### Answer

- **Write-Through**: Data is written to both cache and DB simultaneously. Ensures consistency. Slow writes.
- **Write-Around**: Data is written only to the DB. The cache is updated only on a read miss. Reduces cache pollution.
- **Write-Back (Write-Behind)**: Data is written only to the cache; the DB is updated asynchronously after some delay. Fast writes, but risk of data loss if the cache fails.

### Explanation

- **Write-Back Usage**: High-throughput write scenarios (e.g., incrementing a counter millions of times per second).

---

### Question 4

What is the "Cache Warming" or "Pre-heating" strategy?

### Answer

The process of filling the cache with data before the application starts receiving actual traffic.

### Explanation

- **Benefit**: Avoids the "Cold Start" problem where early users experience high latency due to cache misses.
- **Implementation**: Running a script or a background process that queries popular data into the cache during deployment.

---

### Question 5

Explain "Eviction Policies": LRU, LFU, FIFO, and Random.

### Answer

- **LRU (Least Recently Used)**: Discards the least recently accessed items first.
- **LFU (Least Frequently Used)**: Discards items used least often.
- **FIFO (First In First Out)**: Discards the oldest items first.
- **Random**: Discards a random item.

### Explanation

- **Choice**: LRU is the most popular for general-purpose caching. LFU is better for scenarios where access patterns are very stable over time.

---

### Question 6

What is a "Global Cache" vs "Distributed Cache" vs "Local Cache"?

### Answer

- **Local Cache**: Stored in the application's own memory (e.g., Caffeine). Fast but not shared.
- **Distributed Cache**: A network-accessible cache shared by all application nodes (e.g., Redis Cluster).
- **Global Cache**: A single separate cache instance used by all application nodes.

### Explanation

- **Microservices**: Usually require a **Distributed Cache** like Redis to ensure consistency as users hit different service instances.

---

### Question 7

Explain "Horizontal vs Vertical scaling of Redis".

### Answer

- **Vertical**: Adding more RAM or CPU to the Redis node.
- **Horizontal**: Using Redis Cluster to shard data across multiple master nodes.

### Explanation

- **Redis Cluster**: Provides high availability and can handle data sets far larger than the memory of a single server.

---

### Question 8

What is "Content Delivery Network" (CDN) caching?

### Answer

A geographically distributed group of servers which work together to provide fast delivery of internet content (images, videos, JS).

### Explanation

- **Edge Locations**: Caching happens at the edge of the network, closer to the user to reduce latency.
- **Tools**: AWS CloudFront, Akamai, Cloudflare.

---

### Question 9

How handles "Stale Data" in a cache?

### Answer

Using **TTL (Time to Live)** and **Active Invalidation**.

### Explanation

- **TTL**: Most common. Data automatically expires after a set duration.
- **Active Invalidation**: The application explicitly removes/updates a cache entry whenever the underlying record in the DB is modified.

---

### Question 10

What is "Double Delete" strategy?

### Answer

A strategy for maintaining consistency in distributed systems:

1. Delete cache entry.
2. Update DB.
3. Sleep for a few milliseconds (to allow DB replication).
4. Delete cache entry again.

### Explanation

- **Why**: Prevents a race condition where a read happening during the DB update could re-cache the old data.

---

### Question 11

What is a "Look-aside" cache vs an "Inline" cache?

### Answer

- **Look-aside**: The application code is responsible for checking the cache and updating it (Cache-Aside).
- **Inline**: The application interacts only with the cache/database as a single unit or via a proxy (Read/Write-Through).

### Explanation

- **Trade-off**: Inline simplifies code but introduces a single point of failure and more complex infrastructure setup.

---

### Question 12

When should you NOT use a cache?

### Answer

1. When data is rarely reused.
2. When data is extremely dynamic and changes on every access.
3. When the cost of keeping the cache consistent outweighs the performance benefits.

### Explanation

- **Anti-pattern**: Caching everything "just in case" increases complexity and memory costs without providing real value.
