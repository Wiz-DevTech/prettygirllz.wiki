<html>
<body>
<!--StartFragment--><html><head></head><body><h1><strong>Step-by-Step Guide: Logistics Service Implementation &amp; Testing</strong></h1>
<h2><strong>1. Environment Setup</strong> 🛠️</h2>
<h3><strong>1.1 Install Core Dependencies</strong></h3>
<pre><code class="language-bash"># Verify Java &amp; Maven
java -version  # Requires 17+
mvn -v        # Requires 3.9+

# Install Docker
sudo apt-get update &amp;&amp; sudo apt-get install docker.io docker-compose  # Linux
brew install docker docker-compose  # Mac
</code></pre>
<h3><strong>1.2 Clone Repository</strong></h3>
<pre><code class="language-bash">git clone https://github.com/your-org/logistics-service.git
cd logistics-service
</code></pre>
<h2><strong>2. Infrastructure Deployment</strong> 🐳</h2>
<h3><strong>2.1 Start Containers</strong></h3>
<pre><code class="language-bash">docker-compose up -d postgres kafka redis
</code></pre>
<h3><strong>2.2 Verify Services</strong></h3>
<pre><code class="language-bash"># Check PostgreSQL
docker exec -it postgres psql -U postgres -c "SELECT 1"

# Check Kafka
docker exec -it kafka kafka-topics --list --bootstrap-server localhost:9092

# Check Redis
docker exec -it redis redis-cli PING
</code></pre>
<h2><strong>3. Service Configuration</strong> ⚙️</h2>
<h3><strong>3.1 Create Environment File</strong></h3>
<pre><code class="language-bash">cat &lt;&lt;EOF &gt; .env
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/logistics
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=postgres
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
FRAUD_THRESHOLD=0.85
EOF
</code></pre>
<h3><strong>3.2 Initialize PostgreSQL</strong></h3>
<pre><code class="language-bash">docker exec -it postgres psql -U postgres -c "
  CREATE DATABASE logistics;
  \c logistics;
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
"
</code></pre>
<h2><strong>4. Build &amp; Run</strong> ▶️</h2>
<h3><strong>4.1 Build with Maven</strong></h3>
<pre><code class="language-bash">mvn clean install -DskipTests
</code></pre>
<h3><strong>4.2 Run Service</strong></h3>
<pre><code class="language-bash">mvn spring-boot:run -Dspring-boot.run.profiles=dev
</code></pre>
<p><strong>Verify Startup:</strong></p>
<pre><code>2024-02-20T10:00:00 INFO  o.s.b.w.e.tomcat.TomcatWebServer - Tomcat started on port 8080
</code></pre>
<h2><strong>5. Testing Procedures</strong> 🧪</h2>
<h3><strong>5.1 Unit Tests</strong></h3>
<pre><code class="language-bash">mvn test
</code></pre>
<p><strong>Key Test Classes:</strong></p>
<ul>
<li><code>DeliveryOrchestratorServiceUnitTest</code></li>
<li><code>FraudDetectionServiceTest</code></li>
</ul>
<h3><strong>5.2 Integration Tests</strong></h3>
<pre><code class="language-bash">mvn verify -Pintegration-test
</code></pre>
<p><strong>Test Coverage:</strong></p>
<ul>
<li>PostgreSQL repository operations</li>
<li>Kafka event publishing/consumption</li>
<li>Redis cache interactions</li>
</ul>
<h3><strong>5.3 Manual API Testing</strong></h3>
<p><strong>Create Test Delivery:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8080/api/v1/deliveries \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "test_ord_1",
    "destinationType": "HOME",
    "recipient": {
      "phone": "+15551234567"
    }
  }'
</code></pre>
<p><strong>Force Error Scenario:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8080/api/v1/deliveries \
  -H "X-TEST-MODE: FAIL_HDS" \
  -d '{"orderId": "fail_ord_1", "destinationType": "HOME"}'
</code></pre>
<h2><strong>6. Verification Steps</strong> ✔️</h2>
<h3><strong>6.1 Check PostgreSQL Data</strong></h3>
<pre><code class="language-bash">docker exec -it postgres psql -U postgres -d logistics -c "
  SELECT * FROM deliveries;
  SELECT * FROM fraud_blacklist;
"
</code></pre>
<h3><strong>6.2 Monitor Kafka Events</strong></h3>
<pre><code class="language-bash">docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic delivery-events \
  --from-beginning
</code></pre>
<h3><strong>6.3 Validate Redis Cache</strong></h3>
<pre><code class="language-bash">docker exec -it redis redis-cli KEYS "*delivery*"
</code></pre>
<h2><strong>7. Troubleshooting</strong> 🚨</h2>
<p><strong>Common Issues Table:</strong></p>

Symptom | Diagnostic Command | Solution
-- | -- | --
PostgreSQL connection refused | docker logs postgres | Check .env connection string
Kafka consumer lag | docker exec kafka kafka-consumer-groups --describe | Increase partitions
High API latency | curl -o /dev/null -s -w '%{time_total}' http://localhost:8080/actuator/health | Check Redis connection pool


<h2><strong>8. Cleanup</strong> 🧹</h2>
<pre><code class="language-bash"># Stop containers
docker-compose down

# Remove test data
docker exec -it postgres psql -U postgres -c "DROP DATABASE logistics"
</code></pre>
<h2><strong>Next Steps</strong> ➡️</h2>
<ul>
<li>[ ] Set up CI/CD pipeline</li>
<li>[ ] Configure Prometheus monitoring</li>
<li>[ ] Implement chaos engineering tests</li>
</ul>
<p><strong>Pro Tip:</strong> Use the included <code>test-data-generator.sh</code> for load testing:</p>
<pre><code class="language-bash">./scripts/test-data-generator.sh --orders 100 --threads 5
</code></pre>
<p>This guide ensures your Logistics Service is properly implemented and ready for integration with other microservices. For advanced scenarios, refer to the <a href="https://your-org.github.io/docs">Integration Handbook</a>.: Here's an optimized project structure for your Java/Maven/PostgreSQL Logistics Service with clear separation of concerns and enhanced testability:</p>
<pre><code>logistics-service/
├── .github/                          # CI/CD workflows
│   └── workflows/
│       ├── ci.yml                    # Test on PR
│       └── release.yml               # Deployment
│
├── src/
│   ├── main/
│   │   ├── java/com/company/logistics/
│   │   │   ├── application/          # Main app config
│   │   │   │   └── LogisticsApp.java
│   │   │   │
│   │   │   ├── api/                  # Presentation layer
│   │   │   │   ├── v1/               # Versioned APIs
│   │   │   │   │   ├── DeliveryApi.java
│   │   │   │   │   └── FraudApi.java
│   │   │   │   ├── dto/              # Data transfer objects
│   │   │   │   │   ├── request/
│   │   │   │   │   └── response/
│   │   │   │   └── exception/        # Exception handlers
│   │   │   │
│   │   │   ├── core/                 # Domain layer
│   │   │   │   ├── model/
│   │   │   │   ├── service/
│   │   │   │   └── event/
│   │   │   │
│   │   │   ├── infrastructure/       # Infrastructure layer
│   │   │   │   ├── config/
│   │   │   │   ├── repository/       # PostgreSQL repositories
│   │   │   │   ├── kafka/
│   │   │   │   └── redis/
│   │   │   │
│   │   │   └── orchestration/        # Specialized packages
│   │   │       ├── hds/              # Home Delivery System
│   │   │       ├── dzn/              # Drop Zone Network
│   │   │       │   ├── qr/
│   │   │       │   ├── location/
│   │   │       │   └── cache/
│   │   │       └── fraud/            # Fraud Detection
│   │   │
│   │   └── resources/
│   │       ├── config/
│   │       │   ├── application.yml
│   │       │   ├── application-dev.yml
│   │       │   └── application-prod.yml
│   │       ├── db/
│   │       │   └── migration/        # Flyway migrations
│   │       └── kafka/
│   │           └── schemas/          # Avro schemas
│   │
│   └── test/                         # Mirror main structure
│       ├── java/
│       └── resources/
│           ├── test-config.yml
│           └── fixtures/             # Test data
│
├── docker/                           # Containerization
│   ├── compose/
│   │   ├── local/
│   │   └── test/
│   └── scripts/
│
├── docs/
│   ├── api/                          # OpenAPI specs
│   ├── architecture/                 # Diagrams
│   └── adr/                          # Architecture decisions
│
├── libs/                             # Shared libraries
│   └── common-model/                 # Cross-service DTOs
│
├── .env.example                      # Env template
├── Dockerfile
├── pom.xml
├── Makefile                          # Build shortcuts
└── README.md
</code></pre>
<h3>Key Improvements:</h3>
<ol>
<li>
<p><strong>Clean Architecture</strong>:</p>
<ul>
<li>Clear separation between api/core/infrastructure</li>
<li>Domain logic isolated from delivery mechanisms</li>
</ul>
</li>
<li>
<p><strong>Enhanced Testability</strong>:</p>
<ul>
<li>Test packages mirror main structure</li>
<li>Dedicated test fixtures</li>
<li>Separate test configuration</li>
</ul>
</li>
<li>
<p><strong>Delivery System Specialization</strong>:</p>
<ul>
<li>Dedicated packages for HDS/DZN</li>
<li>Explicit fraud detection module</li>
</ul>
</li>
<li>
<p><strong>Infrastructure Ready</strong>:</p>
<ul>
<li>Versioned API endpoints</li>
<li>Containerization support</li>
<li>Database migrations with Flyway</li>
</ul>
</li>
<li>
<p><strong>Cross-Cutting Concerns</strong>:</p>
<ul>
<li>Centralized exception handling</li>
<li>Shared DTO definitions</li>
<li>Event schemas management</li>
</ul>
</li>
</ol>
<h3>Implementation Notes:</h3>
<ol>
<li>
<p><strong>For PostgreSQL Operations</strong>:</p>
<pre><code class="language-java">// infrastructure/repository/
@Entity
@Table(name = "deliveries")
public class DeliveryEntity {
    @Id 
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "order_id")
    private String orderId;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "status")
    private DeliveryStatus status;
    // JPA-specific fields
}
</code></pre>
</li>
<li>
<p><strong>Kafka Integration</strong>:</p>
<pre><code class="language-java">// infrastructure/kafka/
@Configuration
public class KafkaConfig {
    @Bean
    public ProducerFactory&lt;String, DeliveryEvent&gt; producerFactory() {
        // Avro serializer config
    }
}
</code></pre>
</li>
<li>
<p><strong>DZN Components</strong>:</p>
<pre><code class="language-java">// orchestration/dzn/qr/
@Service
public class QrService {
    public String generateQr(Delivery delivery) {
        // QR generation logic
    }
}
</code></pre>
</li>
</ol>
<p>This structure supports:</p>
<ul>
<li>Easy onboarding with clear package boundaries</li>
<li>Independent development of delivery systems</li>
<li>Straightforward test automation</li>
<li>Gradual migration from monolithic systems</li>
<li>Clear upgrade paths for components</li>
</ul>
<p>The <code>libs/common-model</code> folder is particularly important for ensuring compatibility with other services by sharing:</p>
<ul>
<li>Event schemas</li>
<li>Common DTOs</li>
<li>Enum definitions</li>
<li>Exception types</li>
</ul></body></html><!--EndFragment-->
</body>
</html># **Step-by-Step Guide: Logistics Service Implementation & Testing**

## **1. Environment Setup** 🛠️

### **1.1 Install Core Dependencies**
```bash
# Verify Java & Maven
java -version  # Requires 17+
mvn -v        # Requires 3.9+

# Install Docker
sudo apt-get update && sudo apt-get install docker.io docker-compose  # Linux
brew install docker docker-compose  # Mac
```

### **1.2 Clone Repository**
```bash
git clone https://github.com/your-org/logistics-service.git
cd logistics-service
```

## **2. Infrastructure Deployment** 🐳

### **2.1 Start Containers**
```bash
docker-compose up -d postgres kafka redis
```

### **2.2 Verify Services**
```bash
# Check PostgreSQL
docker exec -it postgres psql -U postgres -c "SELECT 1"

# Check Kafka
docker exec -it kafka kafka-topics --list --bootstrap-server localhost:9092

# Check Redis
docker exec -it redis redis-cli PING
```

## **3. Service Configuration** ⚙️

### **3.1 Create Environment File**
```bash
cat <<EOF > .env
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/logistics
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=postgres
KAFKA_BOOTSTRAP_SERVERS=localhost:9092
FRAUD_THRESHOLD=0.85
EOF
```

### **3.2 Initialize PostgreSQL**
```bash
docker exec -it postgres psql -U postgres -c "
  CREATE DATABASE logistics;
  \c logistics;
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
"
```

## **4. Build & Run** ▶️

### **4.1 Build with Maven**
```bash
mvn clean install -DskipTests
```

### **4.2 Run Service**
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

**Verify Startup:**
```
2024-02-20T10:00:00 INFO  o.s.b.w.e.tomcat.TomcatWebServer - Tomcat started on port 8080
```

## **5. Testing Procedures** 🧪

### **5.1 Unit Tests**
```bash
mvn test
```

**Key Test Classes:**
- `DeliveryOrchestratorServiceUnitTest`
- `FraudDetectionServiceTest`

### **5.2 Integration Tests**
```bash
mvn verify -Pintegration-test
```

**Test Coverage:**
- PostgreSQL repository operations
- Kafka event publishing/consumption
- Redis cache interactions

### **5.3 Manual API Testing**

**Create Test Delivery:**
```bash
curl -X POST http://localhost:8080/api/v1/deliveries \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "test_ord_1",
    "destinationType": "HOME",
    "recipient": {
      "phone": "+15551234567"
    }
  }'
```

**Force Error Scenario:**
```bash
curl -X POST http://localhost:8080/api/v1/deliveries \
  -H "X-TEST-MODE: FAIL_HDS" \
  -d '{"orderId": "fail_ord_1", "destinationType": "HOME"}'
```

## **6. Verification Steps** ✔️

### **6.1 Check PostgreSQL Data**
```bash
docker exec -it postgres psql -U postgres -d logistics -c "
  SELECT * FROM deliveries;
  SELECT * FROM fraud_blacklist;
"
```

### **6.2 Monitor Kafka Events**
```bash
docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic delivery-events \
  --from-beginning
```

### **6.3 Validate Redis Cache**
```bash
docker exec -it redis redis-cli KEYS "*delivery*"
```

## **7. Troubleshooting** 🚨

**Common Issues Table:**

| Symptom | Diagnostic Command | Solution |
|---------|--------------------|----------|
| PostgreSQL connection refused | `docker logs postgres` | Check `.env` connection string |
| Kafka consumer lag | `docker exec kafka kafka-consumer-groups --describe` | Increase partitions |
| High API latency | `curl -o /dev/null -s -w '%{time_total}' http://localhost:8080/actuator/health` | Check Redis connection pool |

## **8. Cleanup** 🧹

```bash
# Stop containers
docker-compose down

# Remove test data
docker exec -it postgres psql -U postgres -c "DROP DATABASE logistics"
```

## **Next Steps** ➡️
- [ ] Set up CI/CD pipeline
- [ ] Configure Prometheus monitoring
- [ ] Implement chaos engineering tests

**Pro Tip:** Use the included `test-data-generator.sh` for load testing:
```bash
./scripts/test-data-generator.sh --orders 100 --threads 5
```

This guide ensures your Logistics Service is properly implemented and ready for integration with other microservices. For advanced scenarios, refer to the [[Integration Handbook](https://your-org.github.io/docs)](https://your-org.github.io/docs).: Here's an optimized project structure for your Java/Maven/PostgreSQL Logistics Service with clear separation of concerns and enhanced testability:

```
logistics-service/
├── .github/                          # CI/CD workflows
│   └── workflows/
│       ├── ci.yml                    # Test on PR
│       └── release.yml               # Deployment
│
├── src/
│   ├── main/
│   │   ├── java/com/company/logistics/
│   │   │   ├── application/          # Main app config
│   │   │   │   └── LogisticsApp.java
│   │   │   │
│   │   │   ├── api/                  # Presentation layer
│   │   │   │   ├── v1/               # Versioned APIs
│   │   │   │   │   ├── DeliveryApi.java
│   │   │   │   │   └── FraudApi.java
│   │   │   │   ├── dto/              # Data transfer objects
│   │   │   │   │   ├── request/
│   │   │   │   │   └── response/
│   │   │   │   └── exception/        # Exception handlers
│   │   │   │
│   │   │   ├── core/                 # Domain layer
│   │   │   │   ├── model/
│   │   │   │   ├── service/
│   │   │   │   └── event/
│   │   │   │
│   │   │   ├── infrastructure/       # Infrastructure layer
│   │   │   │   ├── config/
│   │   │   │   ├── repository/       # PostgreSQL repositories
│   │   │   │   ├── kafka/
│   │   │   │   └── redis/
│   │   │   │
│   │   │   └── orchestration/        # Specialized packages
│   │   │       ├── hds/              # Home Delivery System
│   │   │       ├── dzn/              # Drop Zone Network
│   │   │       │   ├── qr/
│   │   │       │   ├── location/
│   │   │       │   └── cache/
│   │   │       └── fraud/            # Fraud Detection
│   │   │
│   │   └── resources/
│   │       ├── config/
│   │       │   ├── application.yml
│   │       │   ├── application-dev.yml
│   │       │   └── application-prod.yml
│   │       ├── db/
│   │       │   └── migration/        # Flyway migrations
│   │       └── kafka/
│   │           └── schemas/          # Avro schemas
│   │
│   └── test/                         # Mirror main structure
│       ├── java/
│       └── resources/
│           ├── test-config.yml
│           └── fixtures/             # Test data
│
├── docker/                           # Containerization
│   ├── compose/
│   │   ├── local/
│   │   └── test/
│   └── scripts/
│
├── docs/
│   ├── api/                          # OpenAPI specs
│   ├── architecture/                 # Diagrams
│   └── adr/                          # Architecture decisions
│
├── libs/                             # Shared libraries
│   └── common-model/                 # Cross-service DTOs
│
├── .env.example                      # Env template
├── Dockerfile
├── pom.xml
├── Makefile                          # Build shortcuts
└── README.md
```

### Key Improvements:

1. **Clean Architecture**:
   - Clear separation between api/core/infrastructure
   - Domain logic isolated from delivery mechanisms

2. **Enhanced Testability**:
   - Test packages mirror main structure
   - Dedicated test fixtures
   - Separate test configuration

3. **Delivery System Specialization**:
   - Dedicated packages for HDS/DZN
   - Explicit fraud detection module

4. **Infrastructure Ready**:
   - Versioned API endpoints
   - Containerization support
   - Database migrations with Flyway

5. **Cross-Cutting Concerns**:
   - Centralized exception handling
   - Shared DTO definitions
   - Event schemas management

### Implementation Notes:

1. **For PostgreSQL Operations**:
   ```java
   // infrastructure/repository/
   @Entity
   @Table(name = "deliveries")
   public class DeliveryEntity {
       @Id 
       @GeneratedValue(strategy = GenerationType.IDENTITY)
       private Long id;
       
       @Column(name = "order_id")
       private String orderId;
       
       @Enumerated(EnumType.STRING)
       @Column(name = "status")
       private DeliveryStatus status;
       // JPA-specific fields
   }
   ```

2. **Kafka Integration**:
   ```java
   // infrastructure/kafka/
   @Configuration
   public class KafkaConfig {
       @Bean
       public ProducerFactory<String, DeliveryEvent> producerFactory() {
           // Avro serializer config
       }
   }
   ```

3. **DZN Components**:
   ```java
   // orchestration/dzn/qr/
   @Service
   public class QrService {
       public String generateQr(Delivery delivery) {
           // QR generation logic
       }
   }
   ```

This structure supports:
- Easy onboarding with clear package boundaries
- Independent development of delivery systems
- Straightforward test automation
- Gradual migration from monolithic systems
- Clear upgrade paths for components

The `libs/common-model` folder is particularly important for ensuring compatibility with other services by sharing:
- Event schemas
- Common DTOs
- Enum definitions
- Exception types