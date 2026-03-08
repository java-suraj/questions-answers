# Spring Data JPA

### Question 1

What is Spring Data JPA and what are its main advantages?

### Answer

Spring Data JPA is a library that adds a layer of abstraction on top of JPA providers (like Hibernate). It reduces boilerplate code for data access layers by allowing you to define "Repositories" as interfaces.

### Explanation

- **Dynamic Query Generation**: Method names like `findByLastNameAndFirstName` are automatically converted into SQL queries.
- **Pagination and Sorting**: Easy support through `Pageable` and `Sort` interfaces.
- **Reduced Code**: You don't need to write implementation classes for your DAOs.

---

### Question 2

Explain the N+1 SELECT problem in Hibernate/JPA.

### Answer

The N+1 problem occurs when the application makes one query to fetch $N$ parent objects, and then $N$ additional queries to fetch the associated child objects for each parent.

### Explanation

- **Scenario**: Fetching multiple `Orders` each having a `Customer`. If `Customer` is Lazily loaded, Hibernate will query each Order's Customer separately as you access them.
- **Solutions**:
  - **Join Fetch**: Use `JOIN FETCH` in JPQL.
  - **Entity Graphs**: Define a FETCH graph with `@EntityGraph`.
  - **Batch Fetching**: Use `@BatchSize` to fetch children in chunks.

---

### Question 3

Difference between `L1 Cache` and `L2 Cache` in Hibernate.

### Answer

L1 Cache is session-scoped and mandatory, while L2 Cache is session-factory scoped (shared across the cluster) and optional.

### Explanation

- **L1 Cache**:
  - Tied to the `Session` (or `EntityManager`).
  - Works within a single transaction.
  - Prevents multiple database hits for the same object in the same session.
- **L2 Cache**:
  - Shared across multiple sessions.
  - Requires a provider like Ehcache, Infinispan, or Redis.
  - Useful for data that is "Read-frequent and Write-rare".

---

### Question 4

Difference between `save()`, `persist()`, and `merge()` in JPA.

### Answer

- **persist()**: Makes a transient instance persistent. Does not return the instance. Useful for new entities.
- **merge()**: Copies the state of a detached object to a persistent object. Returns the managed instance.
- **save()** (Spring Data): A wrapper that intelligently calls `persist()` for new entities and `merge()` for existing ones.

### Explanation

- **Managed vs Detached**: Once a transaction ends, entities become "detached". To make changes, they must be "merged" back into a new session.

---

### Question 5

What are `@Embeddable` and `@Embedded` in JPA?

### Answer

These annotations are used to implement the **Value Object** pattern. `@Embeddable` defines a class that is part of an entity, and `@Embedded` is used to include it in the entity class.

### Explanation

- **Database Mapping**: The fields of the `@Embeddable` class are mapped to columns in the parent entity's table.
- **Use Case**: An `Address` object containing `street`, `city`, `zip`. Instead of a separate table, you can embed the `Address` directly into the `User` table.
- **Benefit**: Cleaner object model while maintaining a flat database structure.
