# Spring Boot: Caching

### Question 1

Why do we need Caching in a backend system?

### Answer

Caching improves application performance and scalability by reducing the load on the database or expensive API calls, serving frequently accessed data from faster memory.

### Explanation

- **Latencies**: Memory (RAM) is orders of magnitude faster than Disks (DB) or Network (External APIs).
- **Cost**: Reduces compute costs by avoiding redundant processing.

---

### Question 2

What is the Spring Cache Abstraction?

### Answer

It's a mechanism that provides a transparent way to add caching to Spring beans. It separates the caching logic from the actual cache store (provider).

### Explanation

- **Annotations**: `@Cacheable`, `@CachePut`, `@CacheEvict`.
- **Transparency**: You annotate methods, and Spring handles the rest via AOP proxies.
- **Providers**: Ehcache, Redis, Caffeine, Hazelcast.

---

### Question 3

Difference between `@Cacheable`, `@CachePut`, and `@CacheEvict`.

### Answer

- **@Cacheable**: Checks cache first; if not found, runs method and stores result.
- **@CachePut**: Always runs method and updates the cache.
- **@CacheEvict**: Removes entry/entries from the cache.

### Explanation

- **Usage**:
  - `@Cacheable` for GET/Read operations.
  - `@CachePut` for PUT/Update operations.
  - `@CacheEvict` for DELETE or after an update that invalidates the cache.

---

### Question 4

What is the "Condition" and "Unless" in Spring Caching?

### Answer

`condition` controls whether the caching logic is applied *before* method execution, while `unless` controls whether the result is cached *after* method execution.

### Explanation

- **Example**: `@Cacheable(value="users", unless="#result == null")` - Don't cache null results.
- **Example**: `@Cacheable(value="users", condition="#id > 10")` - Only cache if ID is greater than 10.

---

### Question 5

Explain "Cache Pennyworth" or "Cache Consistency" problems.

### Answer

When data changes in the DB but the cache still holds old data (Stale data).

### Explanation

- **Strategies**:
  - **Write-Through**: Update cache and DB simultaneously.
  - **Write-Behind (Write-Back)**: Update cache immediately, update DB asynchronously.
  - **Eviction on Update**: Delete cache entry whenever DB is updated.
- **TTL (Time To Live)**: Set a duration after which the cache entry expires automatically.

---

### Question 6

What is the "Cache Stampede" (Thundering Herd) problem?

### Answer

Occurs when a popular cache entry expires and multiple concurrent requests try to regenerate it simultaneously, putting massive sudden load on the database.

### Explanation

- **Solution**:
  - **Locking**: Only allow one thread to update the cache while others wait (Spring's `sync=true`).
  - **Pre-emptive Refresh**: Background thread refreshes the cache before it expires.

---

### Question 7

How do you integrate Redis with Spring Boot for Caching?

### Answer

Add `spring-boot-starter-data-redis` to the classpath and configure the connection details in `application.yml`. Spring Boot auto-configures a `RedisCacheManager`.

### Explanation

- **Redis vs Local (Caffeine)**:
  - **Caffeine**: Very fast, but local to the JVM. Not suitable for multi-node deployments.
  - **Redis**: Distributed cache. Shared across all instances of your service. Essential for microservices.

---

### Question 8

What is a "Cache Key" and how is it generated?

### Answer

A cache key uniquely identifies a cached item. By default, Spring uses method parameters to generate the key.

### Explanation

- **DefaultKeyGenerator**: Uses `Arrays.deepHashCode()` on params.
- **Custom Key**: Use SpEL: `@Cacheable(value="users", key="#user.id")`.
- **Crucial**: Keys must be deterministic and include all variables that affect the method's output.

---

### Question 9

Explain "First Level Cache" vs "Second Level Cache" in the context of Spring/Hibernate.

### Answer

L1 is specific to a database session (Transaction), while L2/Global cache (like Spring Cache) is shared across sessions or even nodes.

### Explanation

- One should typically let Hibernate handle L1/L2 for entity management and use Spring Cache for higher-level service method results (DTOs, external API results).

---

### Question 10

What are Eviction Policies?

### Answer

Rules that determine which data to remove when the cache reaches its capacity.

### Explanation

- **LRU (Least Recently Used)**: Removes the item that hasn't been accessed for the longest time. (Most common).
- **LFU (Least Frequently Used)**: Removes the item with the lowest access count.
- **FIFO (First In First Out)**: Removes the oldest item.
- **TTL**: Removes items based on age.
