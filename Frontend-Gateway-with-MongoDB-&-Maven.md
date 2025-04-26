Here’s a **revised step-by-step guide** with **MongoDB** and **Maven** (Java) compatibility, ensuring seamless integration with your existing modules (SSR, API Composition, Client Adaptors):

---

# **Frontend Gateway with MongoDB & Maven**

## **Compatibility Overview**
| Module               | MongoDB Use Case                     | Maven Compatibility |
|----------------------|--------------------------------------|---------------------|
| **SSR (JSP)**        | Store fallback templates             | Yes (Java-based)    |
| **API Composition**  | Cache aggregated API responses       | Yes (Spring Boot)   |
| **Client Adaptors**  | Store device-specific profiles       | No (Node.js)        |

---

## **Step 1: Replace Redis with MongoDB**
### **1.1 Install MongoDB**
```bash
# Start MongoDB with Docker
docker run -d -p 27017:27017 --name mongo -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=pass mongo:latest

# Verify
docker exec -it mongo mongosh --username admin --password pass --eval "db.version()"
```

### **1.2 Update SSR Fallback Cache**
Modify `ssr-module/pom.xml` to include MongoDB:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

### **1.3 Configure MongoDB in `application.yml`**
```yaml
spring:
  data:
    mongodb:
      uri: mongodb://admin:pass@localhost:27017
      database: ssr_cache
```

---

## **Step 2: Adapt API Composition Layer**
### **2.1 Modify ACL for MongoDB**
Edit `acl-module/src/main/java/com/yourpackage/AclService.java`:
```java
@Document(collection = "api_responses")
public class CachedResponse {
  @Id private String id;
  private String apiKey;
  private String responseJson;
  private Instant expiry;
}

public interface CachedResponseRepository extends MongoRepository<CachedResponse, String> {}
```

### **2.2 Update Circuit Breaker to Use MongoDB**
```java
@Service
public class CircuitBreakerService {
  @Autowired
  private CachedResponseRepository repository;

  public String getFallback(String apiKey) {
    return repository.findByApiKey(apiKey)
      .filter(r -> r.getExpiry().isAfter(Instant.now()))
      .orElseThrow(() -> new FallbackNotAvailableException());
  }
}
```

---

## **Step 3: Client Adaptors (Node.js + MongoDB)**
### **3.1 Add MongoDB to Node.js**
```bash
cd client-adaptors
npm install mongodb
```

### **3.2 Configure Device Profiles**
Edit `client-adaptors/services/mongo-service.js`:
```javascript
const { MongoClient } = require('mongodb');
const uri = 'mongodb://admin:pass@localhost:27017';

async function getMobileProfile(userAgent) {
  const client = new MongoClient(uri);
  try {
    await client.connect();
    return client.db('client_adaptors').collection('profiles').findOne({ userAgent });
  } finally {
    await client.close();
  }
}
```

---

## **Step 4: Testing Compatibility**
### **4.1 Verify SSR Cache**
```bash
# Insert test template
docker exec -it mongo mongosh --username admin --password pass --eval '
  db.ssr_cache.templates.insertOne({
    route: "/home",
    html: "<div>Fallback Content</div>",
    expiry: new Date(Date.now() + 3600000)
  })'

# Query via API
curl http://localhost:8080/ssr-cache/home
```

### **4.2 Test API Composition Layer**
```java
// Unit Test Example
@SpringBootTest
public class AclServiceTest {
  @Autowired
  private CachedResponseRepository repository;

  @Test
  public void testCacheExpiry() {
    CachedResponse response = new CachedResponse("key1", "{}", Instant.now().minusSeconds(1));
    repository.save(response);
    assertThrows(FallbackNotAvailableException.class, () -> circuitBreakerService.getFallback("key1"));
  }
}
```

---

## **Step 5: Monitoring Adjustments**
### **5.1 Track MongoDB Metrics**
Add to `monitoring/prometheus/prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'mongodb'
    static_configs:
      - targets: ['mongo:27017']
    metrics_path: '/metrics'
```

### **5.2 Grafana Dashboard**
Import MongoDB dashboard (ID: **2583**) in Grafana:  
`http://localhost:3000/dashboard/import?json=&orgId=1`

---

## **Key Compatibility Checks**
| Module               | Action                                | Expected Outcome                  |
|----------------------|---------------------------------------|-----------------------------------|
| **SSR**              | Fallback loads from MongoDB           | No Redis dependency               |
| **API Composition**  | Cached responses expire correctly     | MongoDB TTL indexes work          |
| **Client Adaptors**  | Fetches device profiles               | Node.js ↔ MongoDB connection OK   |

---

## **Troubleshooting**
| Issue                          | Solution                                  |
|--------------------------------|-------------------------------------------|
| `ConnectionRefused` to MongoDB | Check credentials in `application.yml`    |
| Node.js driver errors          | Use `{ useNewUrlParser: true }` in connection options |
| Maven build fails              | Clean install: `mvn clean install -U`     |

---

## **Final Architecture**
```mermaid
graph TD
    SSR -->|Reads/Writes| MongoDB
    ACL -->|Caches| MongoDB
    ClientAdaptor -->|Reads| MongoDB
    Monitoring -->|Scrapes| MongoDB
```

**Benefits**:
- **Unified database** for all Java modules (SSR/ACL).
- **Node.js compatibility** via native MongoDB driver.
- **TTL indexes** replace Redis expiry logic.

Proceed with deployment after verifying all integration tests pass. For hybrid caching (MongoDB + Redis), see the [Advanced Caching Guide](https://example.com).