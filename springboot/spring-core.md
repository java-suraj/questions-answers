# Spring Framework: Core

### Question 1

Explain the concept of Inversion of Control (IoC) and Dependency Injection (DI).

### Answer

IoC is a design principle where the control of object creation and lifecycle is handed over to a container/framework. DI is a specific implementation of IoC where the container "injects" dependencies into an object at runtime.

### Explanation

- **IoC Container**: In Spring, the `ApplicationContext` is the IoC container. It is responsible for instantiating, configuring, and assembling beans.
- **Dependency Injection**: Promotes loose coupling.
  - **Constructor Injection**: Recommended. Ensures dependencies are not null and allows for immutable objects.
  - **Setter Injection**: Used for optional dependencies.
  - **Field Injection**: Discouraged (harder to unit test, use of `@Autowired` on private fields).
- **Production Tip**: Always prefer Constructor injection as it makes the class easier to test and leads to cleaner code.

---

### Question 2

What is the Bean Lifecycle in Spring?

### Answer

The lifecycle starts with **instantiation**, followed by **population of properties**, **initialization**, and finally **destruction**.

### Explanation

1. **Instantiation**: Spring finds the bean definition and creates the object.
2. **Populate Properties**: Dependencies are injected.
3. **Aware Interfaces**: If the bean implements `BeanNameAware`, `BeanFactoryAware`, etc., Spring calls the corresponding methods.
4. **BeanPostProcessor (Before Initialization)**: `postProcessBeforeInitialization` is called.
5. **Initialzation**:
   - Methods annotated with `@PostConstruct`.
   - `afterPropertiesSet()` from `InitializingBean`.
   - Custom `init-method`.
6. **BeanPostProcessor (After Initialization)**: `postProcessAfterInitialization` is called.
7. **Ready to Use**: Bean is available in the application context.
8. **Destruction**:
   - Methods annotated with `@PreDestroy`.
   - `destroy()` from `DisposableBean`.
   - Custom `destroy-method`.

---

### Question 3

Explain Different Bean Scopes in Spring.

### Answer

The most common scopes are **Singleton** (default) and **Prototype**. In web-aware applications, there are also **Request, Session, and Application** scopes.

### Explanation

- **Singleton**: Only one instance per Spring DI container. State should be immutable or thread-safe.
- **Prototype**: A new instance is created every time the bean is requested.
- **Request**: New instance per HTTP request.
- **Session**: New instance per HTTP session.
- **Application**: One instance per `ServletContext`.
- **Note**: A Singleton bean injecting a Prototype bean might not work as expected (the injected prototype will be the same instance for the life of the singleton). Use **ObjectProvider** or **Method Injection** to solve this.

---

### Question 4

What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?

### Answer

`@Component` is a generic stereotype for any Spring-managed component. The others are specializations of `@Component` used for specific roles.

### Explanation

- **@Service**: Used at the service layer. Currently just a semantic alias for `@Component`.
- **@Repository**: Used at the DAO layer. It adds the benefit of **Automatic Exception Translation** (converts low-level persistence exceptions into Spring's `DataAccessException`).
- **@Controller**: Used for Spring MVC controllers. `@RestController` is a combination of `@Controller` and `@ResponseBody`.
- **Best Practice**: Always use the specific stereotype to help with AOP targeting and readability.

---

### Question 5

How does `@Autowired` handle multiple beans of the same type?

### Answer

Spring will throw a `NoUniqueBeanDefinitionException`. You can resolve this using `@Primary` or `@Qualifier`.

### Explanation

- **@Primary**: Tells Spring to prioritize this bean when multiple candidates are available.
- **@Qualifier**: Used at the injection point to specify the exact bean name to inject.
- **Example**:

  ```java
  @Autowired
  @Qualifier("emailService")
  private MessageService messageService;
  ```

- **Self-Healing Insight**: Spring 4.3 introduced implicit constructor injection if there's only one constructor, making `@Autowired` optional in that case.
