# Core Java: Generics

### Question 1

What are Generics and why are they used?

### Answer

Generics allow types (classes and interfaces) to be parameters when defining classes, interfaces, and methods. They provide **stronger type checks at compile time** and eliminate the need for casting.

### Explanation

- **Type Safety**: Prevents `ClassCastException` by catching errors during compilation.
- **Reusability**: One class/method can work with different types.
- **Clarity**: Using `List<String>` is much more descriptive than a raw `List`.

---

### Question 2

Explain "Type Erasure".

### Answer

Type erasure is the process where the compiler removes all generic type information during compilation to ensure backward compatibility with older Java versions.

### Explanation

- **How it works**:
  - Replaces formal type parameters with their bounds (or `Object` if no bounds).
  - Inserts type casts where necessary to maintain type safety.
  - Generates bridge methods to preserve polymorphism.
- **Consequence**: You cannot check the generic type at runtime (e.g., `list instanceof ArrayList<String>` is illegal).

---

### Question 3

Difference between `List<Object>` and `List<?>`.

### Answer

`List<Object>` can hold an object of any type, but you cannot pass a `List<String>` to a method expecting `List<Object>`. `List<?>` is a wildcard that can accept any list of any type, but it is effectively read-only.

### Explanation

- **Invariance**: Generics are invariant. Even though `String` is an `Object`, `List<String>` is NOT a `List<Object>`.
- **Unbounded Wildcard (?)**: Represents an unknown type.
  - You can read from it (as `Object`).
  - You CANNOT write to it (except `null`) because the compiler doesn't know what type it is.

---

### Question 4

Explain Bounded Wildcards: `PECS` (Producer Extends, Consumer Super).

### Answer

PECS is a guideline: Use `? extends T` when you want to get (produce) values from a collection, and `? super T` when you want to put (consume) values into a collection.

### Explanation

- **Upper Bound (? extends T)**:
  - Allows reading elements as type `T`.
  - Good for "producers".
  - `List<? extends Number>` can accept `List<Integer>`, `List<Double>`, etc.
- **Lower Bound (? super T)**:
  - Allows adding elements of type `T` (or its subclasses).
  - Good for "consumers".
  - `List<? super Integer>` can accept `List<Number>`, `List<Object>`.

---

### Question 5

Can we use primitive types as generic parameters?

### Answer

No, you must use their wrapper classes (e.g., `List<Integer>` instead of `List<int>`).

### Explanation

- **Reason**: Generics are implemented using Type Erasure, which replaces types with `Object`. Primitives do not extend `Object`.
- **Autoboxing**: Java handles this automatically, but it can impact performance due to object creation overhead.
- **Project Valhalla**: Upcoming Java project aims to introduce value types that might eventually allow more efficient generics with primitive-like performance.
