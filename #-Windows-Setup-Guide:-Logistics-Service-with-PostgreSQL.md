# Windows Setup Guide: Logistics Service with PostgreSQL

This guide walks you through setting up the Logistics Service project on Windows using IntelliJ IDEA.

## Prerequisites
- Windows 10/11
- IntelliJ IDEA (Community or Ultimate)
- Java 17+ (already installed)
- Docker Desktop (already installed)
- Git for Windows

## 1. Setup Project in IntelliJ

### 1.1 Create New Project
1. Open IntelliJ IDEA
2. Click **New Project**
3. Select **Spring Initializr** from the left panel
4. Configure the project:
   - **Name**: `logistics-service`
   - **Location**: `C:\Projects\logistics-service` (or your preferred location)
   - **Language**: Java
   - **Build System**: Maven
   - **JDK**: 17
   - **Java**: 17
   - **Packaging**: Jar
   - **Spring Boot**: 3.1.0 (or latest stable)

5. Click **Next**

6. Add the following dependencies:
   - **Spring Web**
   - **Spring Data JPA**
   - **PostgreSQL Driver**
   - **Kafka**
   - **Spring Redis**
   - **Flyway Migration**
   - **Lombok**
   - **Spring Boot Actuator**

7. Click **Create**

### 1.2 Wait for Project Initialization
IntelliJ will download the dependencies and set up the project structure.

## 2. Create Project Structure

Create the following folder structure in your project:

```
src/
├── main/
│   ├── java/com/company/logistics/
│   │   ├── application/
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   └── response/
│   │   │   └── exception/
│   │   ├── core/
│   │   │   ├── model/
│   │   │   ├── service/
│   │   │   └── event/
│   │   ├── infrastructure/
│   │   │   ├── config/
│   │   │   ├── repository/
│   │   │   ├── kafka/
│   │   │   └── redis/
│   │   └── orchestration/
│   │       ├── hds/
│   │       ├── dzn/
│   │       │   ├── qr/
│   │       │   ├── location/
│   │       │   └── cache/
│   │       └── fraud/
│   └── resources/
│       ├── db/
│       │   └── migration/
│       └── kafka/
│           └── schemas/
└── test/
    ├── java/
    └── resources/
        └── fixtures/
```

To create this structure quickly:
1. Right-click on `src/main/java`
2. Select **New** → **Package**
3. Enter the full package path (e.g., `com.company.logistics.api.v1`)
4. Repeat for all packages

## 3. Configure Docker for PostgreSQL, Kafka, and Redis

### 3.1 Create Docker Compose File
1. In the project root, create a new file named `docker-compose.yml`
2. Open the file and add the following content:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:14
    container_name: postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: postgres
    volumes:
      - postgres-data:/var/lib/postgresql/data

  zookeeper:
    image: confluentinc/cp-zookeeper:7.0.1
    container_name: zookeeper
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    image: confluentinc/cp-kafka:7.0.1
    container_name: kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  redis:
    image: redis:6.2
    container_name: redis
    ports:
      - "6379:6379"

volumes:
  postgres-data:
```

### 3.2 Start Docker Containers
1. Open Command Prompt as Administrator
2. Navigate to your project directory:
   ```
   cd C:\Projects\logistics-service
   ```
3. Start the containers:
   ```
   docker-compose up -d
   ```
4. Verify containers are running:
   ```
   docker ps
   ```

## 4. Configure PostgreSQL Database

### 4.1 Create Database and Tables
1. Open Command Prompt
2. Connect to PostgreSQL:
   ```
   docker exec -it postgres psql -U postgres
   ```
3. Create logistics database:
   ```sql
   CREATE DATABASE logistics;
   ```
4. Connect to the new database:
   ```sql
   \c logistics
   ```
5. Create necessary tables:
   ```sql
   CREATE TABLE deliveries (
     id SERIAL PRIMARY KEY,
     order_id VARCHAR(50) NOT NULL,
     destination_type VARCHAR(20) NOT NULL,
     status VARCHAR(20) NOT NULL,
     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
     updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );

   CREATE TABLE fraud_blacklist (
     id SERIAL PRIMARY KEY,
     phone VARCHAR(20) NOT NULL UNIQUE,
     reason VARCHAR(255),
     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```
6. Exit PostgreSQL:
   ```
   \q
   ```

### 4.2 Configure Flyway Migrations
1. In IntelliJ, navigate to `src/main/resources/db/migration`
2. Create a new file named `V1__Initial_Schema.sql`
3. Add the same SQL as above to create tables

## 5. Configure Application Properties

### 5.1 Update application.yml
1. Open `src/main/resources/application.yml` (create if it doesn't exist)
2. Add the following configuration:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/logistics
    username: postgres
    password: postgres
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: logistics-service
      auto-offset-reset: earliest
  redis:
    host: localhost
    port: 6379
    
server:
  port: 8080

logging:
  level:
    com.company.logistics: DEBUG
    org.springframework: INFO
```

### 5.2 Create Development Profile
1. Create a new file `src/main/resources/application-dev.yml`
2. Add development-specific configurations:

```yaml
spring:
  jpa:
    show-sql: true
    hibernate:
      ddl-auto: update
```

## 6. Create Core Domain Models

### 6.1 Create Delivery Entity
1. Create a new Java class in `com.company.logistics.core.model`
2. Name it `Delivery.java`
3. Add the following code:

```java
package com.company.logistics.core.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Delivery {
    private Long id;
    private String orderId;
    private DestinationType destinationType;
    private DeliveryStatus status;
    private Recipient recipient;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

### 6.2 Create Enums
1. Create `DestinationType.java`:

```java
package com.company.logistics.core.model;

public enum DestinationType {
    HOME, 
    DROPZONE
}
```

2. Create `DeliveryStatus.java`:

```java
package com.company.logistics.core.model;

public enum DeliveryStatus {
    CREATED,
    PROCESSING,
    IN_TRANSIT,
    DELIVERED,
    FAILED
}
```

### 6.3 Create Recipient Model
```java
package com.company.logistics.core.model;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Recipient {
    private String name;
    private String phone;
    private String email;
}
```

## 7. Create Database Entities

### 7.1 Create DeliveryEntity
1. Create a new Java class in `com.company.logistics.infrastructure.repository`
2. Name it `DeliveryEntity.java`
3. Add the following code:

```java
package com.company.logistics.infrastructure.repository;

import com.company.logistics.core.model.DeliveryStatus;
import com.company.logistics.core.model.DestinationType;
import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Entity
@Table(name = "deliveries")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class DeliveryEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "order_id", nullable = false)
    private String orderId;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "destination_type", nullable = false)
    private DestinationType destinationType;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private DeliveryStatus status;
    
    @Column(name = "recipient_name")
    private String recipientName;
    
    @Column(name = "recipient_phone")
    private String recipientPhone;
    
    @Column(name = "recipient_email")
    private String recipientEmail;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }
    
    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }
}
```

### 7.2 Create FraudBlacklistEntity
```java
package com.company.logistics.infrastructure.repository;

import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Entity
@Table(name = "fraud_blacklist")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class FraudBlacklistEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "phone", nullable = false, unique = true)
    private String phone;
    
    @Column(name = "reason")
    private String reason;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
    }
}
```

## 8. Create JPA Repositories

### 8.1 Create DeliveryRepository
```java
package com.company.logistics.infrastructure.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface DeliveryRepository extends JpaRepository<DeliveryEntity, Long> {
    Optional<DeliveryEntity> findByOrderId(String orderId);
    List<DeliveryEntity> findByStatus(String status);
}
```

### 8.2 Create FraudBlacklistRepository
```java
package com.company.logistics.infrastructure.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface FraudBlacklistRepository extends JpaRepository<FraudBlacklistEntity, Long> {
    Optional<FraudBlacklistEntity> findByPhone(String phone);
    boolean existsByPhone(String phone);
}
```

## 9. Create DTOs

### 9.1 Create Request DTOs
1. Create `CreateDeliveryRequest.java` in `com.company.logistics.api.dto.request`:

```java
package com.company.logistics.api.dto.request;

import com.company.logistics.core.model.DestinationType;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class CreateDeliveryRequest {
    private String orderId;
    private DestinationType destinationType;
    private RecipientDto recipient;
    
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    public static class RecipientDto {
        private String name;
        private String phone;
        private String email;
    }
}
```

### 9.2 Create Response DTOs
1. Create `DeliveryResponse.java` in `com.company.logistics.api.dto.response`:

```java
package com.company.logistics.api.dto.response;

import com.company.logistics.core.model.DeliveryStatus;
import com.company.logistics.core.model.DestinationType;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class DeliveryResponse {
    private Long id;
    private String orderId;
    private DestinationType destinationType;
    private DeliveryStatus status;
    private RecipientDto recipient;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class RecipientDto {
        private String name;
        private String phone;
        private String email;
    }
}
```

## 10. Create Services

### 10.1 Create DeliveryService
```java
package com.company.logistics.core.service;

import com.company.logistics.core.model.Delivery;
import com.company.logistics.core.model.DeliveryStatus;
import com.company.logistics.core.model.DestinationType;
import com.company.logistics.core.model.Recipient;
import com.company.logistics.infrastructure.repository.DeliveryEntity;
import com.company.logistics.infrastructure.repository.DeliveryRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
public class DeliveryService {
    
    private final DeliveryRepository deliveryRepository;
    
    @Transactional
    public Delivery createDelivery(String orderId, DestinationType destinationType, Recipient recipient) {
        DeliveryEntity entity = DeliveryEntity.builder()
                .orderId(orderId)
                .destinationType(destinationType)
                .status(DeliveryStatus.CREATED)
                .recipientName(recipient.getName())
                .recipientPhone(recipient.getPhone())
                .recipientEmail(recipient.getEmail())
                .build();
        
        DeliveryEntity saved = deliveryRepository.save(entity);
        return mapToModel(saved);
    }
    
    @Transactional(readOnly = true)
    public Optional<Delivery> findByOrderId(String orderId) {
        return deliveryRepository.findByOrderId(orderId)
                .map(this::mapToModel);
    }
    
    @Transactional(readOnly = true)
    public List<Delivery> findByStatus(DeliveryStatus status) {
        return deliveryRepository.findByStatus(status.name())
                .stream()
                .map(this::mapToModel)
                .collect(Collectors.toList());
    }
    
    @Transactional
    public Optional<Delivery> updateStatus(String orderId, DeliveryStatus status) {
        Optional<DeliveryEntity> entityOpt = deliveryRepository.findByOrderId(orderId);
        if (entityOpt.isPresent()) {
            DeliveryEntity entity = entityOpt.get();
            entity.setStatus(status);
            return Optional.of(mapToModel(deliveryRepository.save(entity)));
        }
        return Optional.empty();
    }
    
    private Delivery mapToModel(DeliveryEntity entity) {
        Recipient recipient = Recipient.builder()
                .name(entity.getRecipientName())
                .phone(entity.getRecipientPhone())
                .email(entity.getRecipientEmail())
                .build();
                
        return Delivery.builder()
                .id(entity.getId())
                .orderId(entity.getOrderId())
                .destinationType(entity.getDestinationType())
                .status(entity.getStatus())
                .recipient(recipient)
                .createdAt(entity.getCreatedAt())
                .updatedAt(entity.getUpdatedAt())
                .build();
    }
}
```

### 10.2 Create FraudDetectionService
```java
package com.company.logistics.orchestration.fraud;

import com.company.logistics.core.model.Recipient;
import com.company.logistics.infrastructure.repository.FraudBlacklistRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class FraudDetectionService {
    
    private final FraudBlacklistRepository fraudBlacklistRepository;
    
    @Value("${fraud.threshold:0.85}")
    private double fraudThreshold;
    
    public boolean isSuspiciousRecipient(Recipient recipient) {
        // Check if phone is in blacklist
        if (recipient.getPhone() != null) {
            boolean isBlacklisted = fraudBlacklistRepository.existsByPhone(recipient.getPhone());
            if (isBlacklisted) {
                return true;
            }
        }
        
        // Here you could add more sophisticated fraud detection logic
        // This is just a placeholder implementation
        return false;
    }
}
```

## 11. Create REST Controllers

### 11.1 Create DeliveryController
```java
package com.company.logistics.api.v1;

import com.company.logistics.api.dto.request.CreateDeliveryRequest;
import com.company.logistics.api.dto.response.DeliveryResponse;
import com.company.logistics.core.model.Delivery;
import com.company.logistics.core.model.DeliveryStatus;
import com.company.logistics.core.model.Recipient;
import com.company.logistics.core.service.DeliveryService;
import com.company.logistics.orchestration.fraud.FraudDetectionService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;
import java.util.stream.Collectors;

@RestController
@RequestMapping("/api/v1/deliveries")
@RequiredArgsConstructor
public class DeliveryController {
    
    private final DeliveryService deliveryService;
    private final FraudDetectionService fraudDetectionService;
    
    @PostMapping
    public ResponseEntity<DeliveryResponse> createDelivery(@RequestBody CreateDeliveryRequest request) {
        Recipient recipient = Recipient.builder()
                .name(request.getRecipient().getName())
                .phone(request.getRecipient().getPhone())
                .email(request.getRecipient().getEmail())
                .build();
        
        // Check for fraud
        if (fraudDetectionService.isSuspiciousRecipient(recipient)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Delivery request flagged for fraud");
        }
        
        Delivery delivery = deliveryService.createDelivery(
                request.getOrderId(), 
                request.getDestinationType(),
                recipient
        );
        
        return ResponseEntity.status(HttpStatus.CREATED).body(mapToResponse(delivery));
    }
    
    @GetMapping("/{orderId}")
    public ResponseEntity<DeliveryResponse> getDelivery(@PathVariable String orderId) {
        return deliveryService.findByOrderId(orderId)
                .map(delivery -> ResponseEntity.ok(mapToResponse(delivery)))
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Delivery not found"));
    }
    
    @GetMapping
    public ResponseEntity<List<DeliveryResponse>> getDeliveriesByStatus(
            @RequestParam(required = false) String status) {
        List<Delivery> deliveries;
        
        if (status != null) {
            try {
                DeliveryStatus deliveryStatus = DeliveryStatus.valueOf(status.toUpperCase());
                deliveries = deliveryService.findByStatus(deliveryStatus);
            } catch (IllegalArgumentException e) {
                throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid status value");
            }
        } else {
            deliveries = deliveryService.findByStatus(DeliveryStatus.CREATED);
        }
        
        List<DeliveryResponse> response = deliveries.stream()
                .map(this::mapToResponse)
                .collect(Collectors.toList());
                
        return ResponseEntity.ok(response);
    }
    
    @PatchMapping("/{orderId}/status")
    public ResponseEntity<DeliveryResponse> updateStatus(
            @PathVariable String orderId,
            @RequestParam String status) {
        try {
            DeliveryStatus deliveryStatus = DeliveryStatus.valueOf(status.toUpperCase());
            
            return deliveryService.updateStatus(orderId, deliveryStatus)
                    .map(delivery -> ResponseEntity.ok(mapToResponse(delivery)))
                    .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Delivery not found"));
        } catch (IllegalArgumentException e) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid status value");
        }
    }
    
    private DeliveryResponse mapToResponse(Delivery delivery) {
        DeliveryResponse.RecipientDto recipientDto = DeliveryResponse.RecipientDto.builder()
                .name(delivery.getRecipient().getName())
                .phone(delivery.getRecipient().getPhone())
                .email(delivery.getRecipient().getEmail())
                .build();
                
        return DeliveryResponse.builder()
                .id(delivery.getId())
                .orderId(delivery.getOrderId())
                .destinationType(delivery.getDestinationType())
                .status(delivery.getStatus())
                .recipient(recipientDto)
                .createdAt(delivery.getCreatedAt())
                .updatedAt(delivery.getUpdatedAt())
                .build();
    }
}
```

## 12. Create Main Application Class

```java
package com.company.logistics.application;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.domain.EntityScan;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

@SpringBootApplication(scanBasePackages = "com.company.logistics")
@EntityScan("com.company.logistics.infrastructure.repository")
@EnableJpaRepositories("com.company.logistics.infrastructure.repository")
public class LogisticsApp {
    public static void main(String[] args) {
        SpringApplication.run(LogisticsApp.class, args);
    }
}
```

## 13. Run the Application

### 13.1 Run in IntelliJ
1. Find the `LogisticsApp.java` file
2. Right-click and select **Run 'LogisticsApp.main()'**
3. Alternatively, add the following VM options to run with the dev profile:
   `-Dspring.profiles.active=dev`

### 13.2 Test the API
1. Open a Command Prompt
2. Test creating a delivery:
   ```
   curl -X POST http://localhost:8080/api/v1/deliveries -H "Content-Type: application/json" -d "{\"orderId\":\"test_ord_1\",\"destinationType\":\"HOME\",\"recipient\":{\"phone\":\"+15551234567\"}}"
   ```

3. Test retrieving a delivery:
   ```
   curl http://localhost:8080/api/v1/deliveries/test_ord_1
   ```

## 14. Troubleshooting Common Issues

### Database Connection Issues
- Ensure PostgreSQL container is running: `docker ps | findstr postgres`
- Check connection details in application.yml
- Verify network connectivity: `telnet localhost 5432`

### Application Startup Issues
- Look for error messages in the IntelliJ console
- Verify all dependencies are resolved in pom.xml
- Check Java version compatibility

### API Testing Issues
- Confirm application is running on port 8080
- Check for CORS issues if testing from a browser
- Verify request payload format matches DTO structures

## Next Steps
- Implement Kafka producers and consumers
- Set up Redis caching
- Add unit and integration tests
- Configure logging and monitoring

This guide covers the basic setup to get you started with the Logistics Service on Windows using IntelliJ. You can extend the functionality by adding more features based on the requirements.