# Spring Security

### Question 1

Explain the fundamental concepts of Spring Security: Authentication vs Authorization.

### Answer

**Authentication** is the process of verifying WHO a user is. **Authorization** is the process of verifying WHAT a user is allowed to do.

### Explanation

- **Authentication**: Usually involves checking credentials (username/password, API keys, JWT). The result is an `Authentication` object stored in the `SecurityContext`.
- **Authorization (Access Control)**: Involves checking roles or permissions (e.g., "Only users with ROLE_ADMIN can access `/admin/**`").
- **SecurityContextHolder**: A ThreadLocal storage that holds the `SecurityContext`, which contains the current `Authentication` object.

---

### Question 2

Explain the Spring Security Filter Chain.

### Answer

Spring Security works as a series of Servlet Filters that intercept incoming requests to perform security checks.

### Explanation

- **DelegatingFilterProxy**: The bridge between the Servlet container and the Spring container.
- **FilterChainProxy**: Coordinates the execution of multiple `SecurityFilterChain` objects.
- **Common Filters**:
  - `UsernamePasswordAuthenticationFilter`: Handles form login.
  - `BasicAuthenticationFilter`: Handles Basic Auth headers.
  - `FilterSecurityInterceptor`: Performs authorization checks based on URL patterns.
  - `ExceptionTranslationFilter`: Catches security exceptions and triggers a "point of entry" (like redirecting to login).

---

### Question 3

What is CSRF and how does Spring Security protect against it?

### Answer

CSRF (Cross-Site Request Forgery) is an attack where an untrusted site trick a user's browser into sending a malicious request to a trusted site where the user is authenticated. Spring Security uses a **Synchronizer Token Pattern** to prevent this.

### Explanation

- **How it works**: For every "state-changing" request (POST, PUT, DELETE), Spring Security expects a randomly generated `_csrf` token in the request. If the token is missing or invalid, the request is rejected.
- **Stateless Apps**: For APIs using JWT or other stateless mechanisms (where cookies are not used for auth), CSRF protection is often disabled.
- **Logout**: Spring Security's logout is protected by CSRF by default, meaning it must be a POST request.

---

### Question 4

How do you implement JWT Authentication in Spring Boot?

### Answer

You implement a custom `OncePerRequestFilter` that extracts the JWT from the `Authorization` header, validates it, and sets the `Authentication` in the `SecurityContext`.

### Explanation

- **Steps**:
    1. **Login**: Authenticate user, generate a signed JWT (using libraries like `jjwt`), and return it.
    2. **Filter**: On subsequent requests, the filter parses the token, checks the signature and expiration.
    3. **Context**: If valid, create a `UsernamePasswordAuthenticationToken` and put it in `SecurityContextHolder`.
- **Stateless**: You must set `SessionCreationPolicy.STATELESS` in the security configuration so Spring doesn't create sessions.

---

### Question 5

What is Method-Level Security in Spring?

### Answer

Method security allows you to secure individual service methods using annotations like `@PreAuthorize`, `@PostAuthorize`, and `@Secured`.

### Explanation

- **Enabling**: Must add `@EnableMethodSecurity` (replaces older `@EnableGlobalMethodSecurity`).
- **@PreAuthorize**: Check authorization BEFORE the method executes. Supports **SpEL (Spring Expression Language)**.
  - Example: `@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")`.
- **@PostAuthorize**: Check authorization AFTER the method executes. Useful for checking the returned object.
- **Proxy Based**: Like Transactional, Method Security works via Spring AOP proxies. It only works for public methods called from outside the bean.
