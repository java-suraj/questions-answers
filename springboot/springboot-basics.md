# Spring Boot: Basics

### Question 1

What is Spring Boot and what problems does it solve?

### Answer

Spring Boot is an extension of the Spring framework that aims to simplify the development, configuration, and deployment of Spring-based applications through **Auto-configuration, Starters, and an embedded server**.

### Explanation

- **Auto-configuration**: Spring Boot automatically configures many beans based on the JAR dependencies you added (e.g., if `h2` is on the classpath, it configures an H2 DataSource).
- **Starters**: Opinionated dependency descriptors (e.g., `spring-boot-starter-web`) that bundle all necessary libraries for a specific task.
- **Opinionated**: It has sensible defaults so you don't have to write boilerplate XML or Java configuration.
- **Standalone**: Applications are bundled into a "fat JAR" with an embedded server (Tomcat/Jetty), making them easy to run (just `java -jar`).

---

### Question 2

What is `@SpringBootApplication` annotation?

### Answer

It is a convenience annotation that combines three other annotations: `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.

### Explanation

- **@Configuration**: Marks the class as a source of bean definitions.
- **@EnableAutoConfiguration**: Enables Spring Boot's auto-config mechanism.
- **@ComponentScan**: Scans the package (and sub-packages) of the annotated class for components (`@Service`, `@RestController`, etc.).
- **Production Fact**: It's usually placed on the main class in the root package of your project.

---

### Question 3

How to use `application.properties` or `application.yml` for configuration?

### Answer

Spring Boot automatically loads configuration from these files. You can access values using `@Value("${property.name}")` or by using `@ConfigurationProperties`.

### Explanation

- **@Value**: Inject a single property value into a field.
- **@ConfigurationProperties**: Better for "Type-safe" configuration. It maps a group of properties to a POJO.
- **Profiles**: You can have environment-specific files like `application-dev.yml`, `application-prod.yml`. Activate them using `spring.profiles.active=prod`.
- **Precedence**: Command-line arguments > Environment variables > Profile-specific properties > Default properties.

---

### Question 4

What are Spring Boot Actuator endpoints?

### Answer

Actuator provides production-ready features like monitoring, metrics, and health checks for your application.

### Explanation

- **Key Endpoints**:
  - `/health`: Shows application health status.
  - `/metrics`: Detailed metrics (CPU, Memory, HTTP requests).
  - `/env`: Shows current environment properties.
  - `/threaddump`: Dumps all threads.
  - `/loggers`: Allows viewing and changing log levels at runtime.
- **Security**: In production, Actuator endpoints should be secured, as they can leak sensitive system information.

---

### Question 5

How does Spring Boot's Auto-configuration work internally?

### Answer

It works using `@Conditional` annotations. Spring Boot checks for the presence of certain classes, beans, or properties before deciding to create a bean.

### Explanation

- **@ConditionalOnClass**: Create bean only if a class exists on the classpath.
- **@ConditionalOnBean**: Create bean only if another specific bean is already present.
- **@ConditionalOnProperty**: Create bean based on a configuration value.
- **spring.factories**: Spring Boot looks into `META-INF/spring.factories` (or `org.springframework.boot.autoconfigure.AutoConfiguration.imports` in newer versions) to find auto-configuration classes.
- **Transparency**: You can use `--debug` flag or Actuator `/conditions` to see why certain auto-configurations were applied or skipped.
