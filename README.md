# Spring Chassis Microservices — Repository Scaffold

**Purpose:**
A runnable, production-minded scaffold for a Spring Boot microservices system that uses a *Chassis* (shared foundation) module, Keycloak (OpenID Connect) for auth, centralized logging (MDC + Logback), Eureka service discovery, Spring Cloud Gateway, and local development via Docker Compose.

This README contains:

* Project layout
* Minimal `pom.xml` and `Dockerfile` examples
* Key Java files (Chassis: Security, Logging, Exception handling)
* Docker Compose for local Keycloak + Postgres + Prometheus optional
* Run & test instructions

---

## Repository layout

```
spring-chassis-microservices/
├── chassis-core/                # shared library (code + configs)
│   ├── src/main/java/com/org/chassis
│   │   ├── config/SecurityConfig.java
│   │   ├── logging/LoggingFilter.java
│   │   └── errors/GlobalExceptionHandler.java
│   ├── src/main/resources/logback-spring.xml
│   └── pom.xml
├── service-discovery/          # Eureka server
│   ├── src/main/java/com/org/discovery/DiscoveryApplication.java
│   └── pom.xml
├── service-gateway/            # Spring Cloud Gateway
│   ├── src/main/java/com/org/gateway/GatewayApplication.java
│   ├── src/main/java/com/org/gateway/GatewayConfig.java
│   └── pom.xml
├── service-user/               # Example microservice
│   ├── src/main/java/com/org/user/UserApplication.java
│   ├── src/main/java/com/org/user/controller/UserController.java
│   └── pom.xml
├── service-order/              # Example microservice
│   └── pom.xml
├── docker-compose.yml
├── README.md                    # (this file)
└── pom.xml                      # parent aggregator
```

---

## Top-level `pom.xml` (maven aggregator)

```xml
<!-- parent pom (modules omitted for brevity) -->
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>spring-chassis-parent</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>pom</packaging>
  <modules>
    <module>chassis-core</module>
    <module>service-discovery</module>
    <module>service-gateway</module>
    <module>service-user</module>
    <module>service-order</module>
  </modules>
  <properties>
    <java.version>21</java.version>
    <spring.boot.version>3.2.0</spring.boot.version>
    <spring.cloud.version>2023.0.6</spring.cloud.version>
  </properties>
  <dependencyManagement>
    <!-- spring boot and cloud BOMs -->
  </dependencyManagement>
</project>
```

---

## `chassis-core` — Shared foundation

### Key dependencies (pom)

* `spring-boot-starter-web`
* `spring-boot-starter-actuator`
* `spring-boot-starter-oauth2-resource-server`
* `spring-boot-starter-logging`

### `SecurityConfig.java` (resource-server — validates JWTs)

```java
package com.org.chassis.config;

import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.config.Customizer;

@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .build();
    }
}
```

### `LoggingFilter.java` (MDC trace id)

```java
package com.org.chassis.logging;

import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.util.UUID;

@Component
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        String traceId = UUID.randomUUID().toString();
        MDC.put("traceId", traceId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

### `GlobalExceptionHandler.java`

```java
package com.org.chassis.errors;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, String>> handleAll(Exception ex) {
        return ResponseEntity.status(500).body(Map.of("error", ex.getMessage()));
    }
}
```

### `logback-spring.xml` (snippet) — include traceId

```xml
<configuration>
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - [trace=%X{traceId}] %msg%n</pattern>
    </encoder>
  </appender>
  <root level="INFO">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```

---

## `service-discovery` (Eureka)

Minimal Spring Boot application that runs Eureka server. Configure `application.yml` to run at port `8761` and disable registration for itself.

---

## `service-gateway` (Spring Cloud Gateway)

`GatewayConfig.java` example using logical `lb://` URIs for discovery

```java
package com.org.gateway;

import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class GatewayConfig {

    @Bean
    public RouteLocator routes(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("user", r -> r.path("/users/**").uri("lb://service-user"))
            .route("order", r -> r.path("/orders/**").uri("lb://service-order"))
            .build();
    }
}
```

Configure the gateway to forward the `Authorization` header.

---

## `service-user` (example service)

`UserController.java`

```java
package com.org.user.controller;

import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/me")
    public Map<String, Object> me(Jwt jwt) {
        return Map.of(
            "username", jwt.getClaimAsString("preferred_username"),
            "email", jwt.getClaimAsString("email")
        );
    }
}
```

---

## Docker & Docker Compose (local dev)

`docker-compose.yml` — Keycloak + Postgres (+ optional Prometheus)

```yaml
version: '3.8'
services:
  keycloak:
    image: quay.io/keycloak/keycloak:24.0.1
    command: ["start-dev"]
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: demo
      POSTGRES_USER: demo
      POSTGRES_PASSWORD: demo
    ports:
      - "5432:5432"

  # optional: prometheus (scrape actuator/prometheus endpoints)
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

networks:
  default:
    driver: bridge
```

### Quick Keycloak steps

1. `docker-compose up -d keycloak`
2. Open `http://localhost:8080` ➜ login `admin/admin`
3. Create realm `demo`, client `spring-client` (public), note the `issuer-uri` (e.g. `http://host:8080/realms/demo`)
4. Create a user and set a password

---

## Application configuration examples

### `application.yml` (service-user)

```yaml
spring:
  application:
    name: service-user
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/demo

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

### `application.yml` (gateway)

```yaml
spring:
  application:
    name: service-gateway
  cloud:
    gateway:
      routes:
        - id: user
          uri: lb://service-user
          predicates:
            - Path=/users/**

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

---

## Build & Run (local dev)

1. Build all modules:

   ```bash
   mvn clean install
   ```
2. Start infra:

   ```bash
   docker-compose up -d
   ```
3. Start discovery + gateway + services (locally via IDE or `mvn spring-boot:run`):

   ```bash
   mvn -pl service-discovery spring-boot:run
   mvn -pl service-gateway spring-boot:run
   mvn -pl service-user spring-boot:run
   ```
4. Get token from Keycloak (password grant / OpenID flows via the admin UI or `curl`).
5. Call gateway with `Authorization: Bearer <token>`:

   ```bash
   curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/users/me
   ```

---

## CI / GitHub Actions (suggestion)

* Build modules and run `mvn test` for each module
* Build Docker images and push to registry for CD

---

## Next steps / Enhancements

* Add OpenTelemetry + Jaeger integration for distributed tracing
* Use Helm charts and Kubernetes manifests for production
* Integrate centralized logging (ELK/EFK) with JSON logs
* Add contract testing (Pact) or consumer-driven tests
* Harden security: use client certs/service mesh or mTLS for service-to-service calls

---

## License & Attribution

Use this scaffold as a starting point — adapt to your org standards.

---

*If you want, I can now:*

1. Generate the actual files (pom.xml, Java files, Dockerfiles) and create a runnable ZIP; or
2. Create a GitHub-ready repo with ready-to-run `mvn` scripts and CI workflow.

Tell me which one you want and I will create it next.
