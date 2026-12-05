# Spring Boot Cognitive Skills Assessment

**GitHub Repository:** https://github.com/IMRAN-8/OPEN-BOOK-LONG-CT

---

## Q1. Framework Basics (Main Class)

### What is wrong?

The main class is missing the `@SpringBootApplication` annotation. This annotation tells Spring Boot to use its usual setup, including auto-configuration and component scanning. Without it, the application will not be configured as a normal Spring Boot application.

The code also needs to import `SpringApplication`. Otherwise, Java will not recognize that class. Passing `args` to `run` is the usual approach so that command-line arguments are passed to Spring Boot. The original one-argument call can still compile because the method accepts variable arguments, but passing `args` is clearer and preserves them.

### Corrected code

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## Q2. Annotation: Stereotypes

### What is wrong?

`OrderService` contains the application logic, so it should use `@Service`, not `@Repository`.

The `OrderRepository` class has no Spring annotation. Because of that, Spring does not create it as a bean, so it is not available to inject into `OrderService`. This can cause an `UnsatisfiedDependencyException` when the application starts.

### Corrected code

Put these classes in separate files because each one is declared `public`.

**OrderService.java**

```java
import java.util.List;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

**OrderRepository.java**

```java
import java.util.ArrayList;
import java.util.List;
import org.springframework.stereotype.Repository;

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

Now Spring can create both classes and provide the repository to the service. I used constructor injection to make the dependency clear.

## Q3. Dependency Injection

### What is wrong?

The service calls `gateway.init()` inside its constructor, but `gateway` is injected into a field. Spring sets that field after the constructor has finished. So, when the constructor runs, `gateway` is still `null`.

Calling `init()` at that point causes a `NullPointerException`.

### Fix 1: Use constructor injection

With constructor injection, Spring provides the gateway when it creates the service. The gateway is available inside the constructor.

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

### Fix 2: Use `@PostConstruct`

Another option is to keep field injection and move the initialization code to a method marked with `@PostConstruct`. Spring calls this method after it has injected the dependencies.

```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void initialize() {
        gateway.init();
    }
}
```

For Spring Boot 2, the import may be `javax.annotation.PostConstruct`. Spring Boot 3 uses `jakarta.annotation.PostConstruct`.

## Q4. Dependency Injection: Ambiguity

### What is wrong?

There are two beans that implement `Notifier`: `EmailNotifier` and `SmsNotifier`. When Spring creates `AlertService`, it finds both beans, but the constructor does not say which one should be used.

Spring cannot choose between them. Startup can fail with a `NoUniqueBeanDefinitionException` (often shown as the cause of an `UnsatisfiedDependencyException`).

### Fix 1: Use `@Primary`

Use `@Primary` on the implementation that should be selected by default.

```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Primary
@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) {
        // Send an email
    }
}
```

### Fix 2: Use `@Qualifier`

Use `@Qualifier` when you want to choose a particular implementation at the injection point.

```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

Either approach tells Spring which notifier to use. The default bean name for `SmsNotifier` is `smsNotifier`.

## Q5. IoC: Bean Configuration

### What is wrong?

`ReportService` creates `AppConfig` itself by calling `new AppConfig()`. This means the object is created outside Spring's IoC container.

As a result, Spring cannot manage that `AppConfig` object in the normal way. Calling the `@Bean` method on this manually created object can also create another `DataSource` instead of using the bean managed by Spring. It bypasses the container's bean management and can lead to multiple instances.

### Corrected code

Keep the configuration class and service class in separate files.

**AppConfig.java**

```java
import javax.sql.DataSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.zaxxer.hikari.HikariDataSource;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

**ReportService.java**

```java
import javax.sql.DataSource;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // Use the injected dataSource here
    }
}
```

Here, Spring creates and manages the `DataSource` bean. `ReportService` receives that bean through constructor injection instead of creating it manually.

## Q6. JPA: Entity Mapping

### What is wrong?

There are two clear problems in the given code:

1. The `id` field has no `@Id` annotation. JPA needs to know which field is the entity's primary key.
2. The `email` field is missing a semicolon, so the code will not compile.

The code also needs the JPA imports. If the database should create the ID automatically, we can add `@GeneratedValue`. This annotation is optional when the application assigns IDs itself.

### Corrected code

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }
}
```

`@Id` marks the primary key, and `@GeneratedValue` lets the database generate its value. The semicolon fixes the syntax error. The no-argument constructor is already included in the corrected class and is suitable for JPA.

## Q7. JPA: Repository

### What is wrong?

The repository is written as a class, but Spring Data JPA repositories should normally be declared as interfaces. Also, `JpaRepository` needs two type arguments: the entity type and the type of its ID. For `Student`, these are `Student` and `Long`.

The method name includes both `Name` and `Age`, but the method only has one parameter. It needs a parameter for each property. The `Student` entity must also have an `age` field or property for this query method to work.

### Corrected code

```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

Spring Data JPA creates the implementation of this interface, so we do not need to write the implementation ourselves. Adding `@Repository` is usually not necessary for a Spring Data repository interface.

## Q8. JDBC

### What is wrong?

I found two main problems in this method:

1. **SQL injection:** The `city` value is joined directly into the SQL string. Someone could enter specially written text to change the query.
2. **Resources are not closed:** The connection, statement, and result set are left open. If this happens repeatedly, the application can run out of database resources.

### Corrected code using `PreparedStatement`

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement stmt = conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
```

The `?` is a placeholder for the city value. `setString` passes the value safely instead of joining it into the SQL command. Try-with-resources closes the connection, statement, and result set automatically, even if an error occurs.

## Q9. REST API: Controller

### What is wrong?

There are three issues in this controller:

1. `@Controller` is mainly used for controllers that return views. For a REST API that returns data, `@RestController` is more suitable because it writes returned objects to the response body.
2. The `id` parameter is missing `@PathVariable`. Without it, Spring does not bind the `{id}` part of the URL to that parameter as intended.
3. The `user` parameter is missing `@RequestBody`. Because the request sends JSON, this annotation is needed to convert the JSON body into a `User` object.

### Corrected code

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

Now, a request to `GET /api/users/5` passes `5` to the `id` parameter. For `POST /api/users`, Spring reads the JSON request body and converts it into a `User` object.

## Q10. REST API: HTTP Semantics and Error Handling

### What is wrong?

There are three problems with the original controller:

1. **Calling `get()` on an `Optional`:** If the product ID does not exist, `repo.findById(id).get()` throws a `NoSuchElementException`. The controller should return `404 Not Found` instead.
2. **Using POST to delete:** Deleting a product should use the `DELETE` HTTP method. A more standard endpoint is `DELETE /api/products/{id}`.
3. **Response status is not clear:** Returning the text `"deleted"` normally gives a `200 OK` response. For a successful deletion with no response body, `204 No Content` is a better choice. If the product does not exist, the API should return `404 Not Found`.

### Corrected code

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }

        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

The GET method returns `200 OK` when the product is found and `404 Not Found` when it is not. The DELETE method returns `204 No Content` after deleting an existing product. It returns `404 Not Found` if that product ID does not exist.
---

## Student Information

| Field | Details |
|---|---|
| **Name** | Md. Imran Hosen |
| **Student ID** | IT-24060 |
| **University** | Mawlana Bhashani Science and Technology University (MBSTU) |
| **Department** | Information and Communication Technology (ICT) |
| **Course Title** | Software Engineering Project Management |
| **Course Code** | ICT_3107 |
| **Topic** | Software Design |

