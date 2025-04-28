Here’s the **Java-centric implementation guide** for your Product Catalog Service using **MongoDB, Maven, and Spring Boot**, with clear compatibility for your tech stack:

---

# **Product Catalog Service (Java + MongoDB + Maven)**
## **Step-by-Step Implementation Guide**

---

## **1. Prerequisites Setup**
### **1.1 Install Tools**
```bash
# Java & Maven
sudo apt install openjdk-17-jdk maven

# MongoDB (Docker)
docker run -d -p 27017:27017 --name mongo mongo:6.0
```

### **1.2 Clone Repo**
```bash
git clone https://github.com/yourrepo/product-catalog-java.git
cd product-catalog-java
```

---

## **2. Project Structure (Maven)**
```
src/
├── main/
│   ├── java/
│   │   ├── com.productcatalog/
│   │   │   ├── CandyModule/       # SKU/Inventory
│   │   │   ├── FashionModule/     # Size/Color
│   │   │   ├── VirtualTryOn/      # Avatar/AR
│   │   │   └── ProductCatalogApplication.java
│   └── resources/
│       ├── application.yml        # Config
│       └── logback.xml
└── test/                         # JUnit tests
```

---

## **3. Configure Dependencies (`pom.xml`)**
```xml
<dependencies>
  <!-- Spring Boot -->
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
  </dependency>

  <!-- MongoDB Driver -->
  <dependency>
    <groupId>org.mongodb</groupId>
    <artifactId>mongodb-driver-sync</artifactId>
    <version>4.9.0</version>
  </dependency>

  <!-- Testing -->
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

---

## **4. MongoDB Integration**
### **4.1 Entity Classes**
```java
// CandyModule/SKU.java
@Document(collection = "skus")
public class SKU {
  @Id
  private String id;
  private String code;  // Format: "ABC-1234"
  private int inventory;
}
```

### **4.2 Repository Layer**
```java
public interface SKURepository extends MongoRepository<SKU, String> {
  Optional<SKU> findByCode(String code);
}
```

### **4.3 Service Layer**
```java
@Service
public class SKUService {
  @Autowired
  private SKURepository skuRepo;

  public void createSKU(SKU sku) {
    if (!sku.getCode().matches("^[A-Z]{3}-\\d{4}$")) {
      throw new IllegalArgumentException("Invalid SKU format");
    }
    skuRepo.save(sku);
  }
}
```

---

## **5. API Endpoints (Spring REST)**
```java
@RestController
@RequestMapping("/api/candy")
public class CandyController {
  @Autowired
  private SKUService skuService;

  @PostMapping("/skus")
  public ResponseEntity<String> addSKU(@RequestBody SKU sku) {
    skuService.createSKU(sku);
    return ResponseEntity.ok("SKU created");
  }
}
```

---

## **6. Error Handling**
### **6.1 Custom Exception**
```java
public class InvalidSKUException extends RuntimeException {
  public InvalidSKUException(String message) {
    super(message);
  }
}
```

### **6.2 Global Handler**
```java
@ControllerAdvice
public class GlobalExceptionHandler {
  @ExceptionHandler(InvalidSKUException.class)
  public ResponseEntity<String> handleSKUError(InvalidSKUException ex) {
    return ResponseEntity.badRequest().body(ex.getMessage());
  }
}
```

---

## **7. Testing**
### **7.1 Unit Tests (JUnit 5)**
```java
@Test
void testInvalidSKU() {
  SKUService service = new SKUService();
  SKU invalidSKU = new SKU("INVALID", 100);
  assertThrows(InvalidSKUException.class, () -> service.createSKU(invalidSKU));
}
```

### **7.2 Integration Test**
```java
@SpringBootTest
@AutoConfigureMockMvc
public class CandyControllerTest {
  @Autowired
  private MockMvc mockMvc;

  @Test
  void createSKU_InvalidFormat_Returns400() throws Exception {
    mockMvc.perform(post("/api/candy/skus")
        .contentType(MediaType.APPLICATION_JSON)
        .content("{ \"code\": \"BAD\", \"inventory\": 10 }"))
        .andExpect(status().isBadRequest());
  }
}
```

---

## **8. Run & Deploy**
### **8.1 Local Execution**
```bash
mvn spring-boot:run
# Access: http://localhost:8080/api/candy/skus
```

### **8.2 Dockerize**
```dockerfile
FROM eclipse-temurin:17-jdk
COPY target/product-catalog-0.0.1.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]
```
Build:
```bash
mvn package
docker build -t product-catalog .
docker run -p 8080:8080 --link mongo:mongo product-catalog
```

---

## **9. MongoDB-Specific Config**
### **9.1 `application.yml`**
```yaml
spring:
  data:
    mongodb:
      uri: mongodb://mongo:27017/productcatalog
      auto-index-creation: true
```

### **9.2 Indexes (For Performance)**
```java
@Document(collection = "skus")
@CompoundIndex(def = "{'code': 1}", unique = true)
public class SKU { ... }
```

---

## **10. Monitoring (Optional)**
### **10.1 Actuator Endpoints**
Add to `pom.xml`:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
Access:
```
http://localhost:8080/actuator/health
http://localhost:8080/actuator/metrics
```

---

## **Troubleshooting**
| Issue                     | Solution                          |
|---------------------------|-----------------------------------|
| MongoDB connection refused | Check `docker ps` and `application.yml` |
| Duplicate SKU code        | Add `@Indexed(unique=true)` to `code` field |
| Maven build fails         | Run `mvn clean install -U`       |

---

## **Key Features**
✅ **MongoDB Compatibility**:  
- Uses Spring Data MongoDB repositories  
- Optimized with indexes  

✅ **Maven Build System**:  
- Standardized dependency management  

✅ **Java 17**:  
- Records, sealed classes support  

✅ **Error Resilience**:  
- Circuit breakers (use `Resilience4j`)  

---

## **Next Steps**
1. Add **Swagger** for API docs  
2. Implement **JWT Auth** for admin/customer roles  
3. Set up **MongoDB Atlas** for cloud deployment  

Let me know if you'd like to expand any section! 🚀