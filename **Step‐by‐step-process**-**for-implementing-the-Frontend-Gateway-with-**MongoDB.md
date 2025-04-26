Here’s a **detailed step-by-step process** for implementing the Frontend Gateway with **MongoDB** and **Maven (Java)**, ensuring compatibility across all modules:

---

### **Step 1: Environment Setup**
#### **1.1 Install Prerequisites**
```bash
# Java & Maven
sudo apt install openjdk-11-jdk maven

# Node.js (for Client Adaptors)
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt install nodejs

# Docker (for MongoDB)
sudo apt install docker.io
sudo systemctl start docker
```

#### **1.2 Clone Repository**
```bash
git clone https://github.com/your-repo/frontend-gateway.git
cd frontend-gateway
```

---

### **Step 2: MongoDB Configuration**
#### **2.1 Start MongoDB Container**
```bash
docker run -d -p 27017:27017 --name mongo \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=pass \
  mongo:latest
```

#### **2.2 Verify MongoDB**
```bash
docker exec -it mongo mongosh --username admin --password pass --eval "db.version()"
```

#### **2.3 Initialize Collections**
```bash
# Create collections for SSR cache and API responses
docker exec -it mongo mongosh --username admin --password pass --eval "
  db.createCollection('ssr_cache');
  db.createCollection('api_responses');
  db.createCollection('client_profiles');
"
```

---

### **Step 3: Backend Setup (Maven + Spring Boot)**
#### **3.1 Configure Maven Dependencies**
Edit `pom.xml` in each Java module (`ssr-module`, `acl-module`):
```xml
<!-- Add MongoDB -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

#### **3.2 Update Application Properties**
Edit `src/main/resources/application.yml`:
```yaml
spring:
  data:
    mongodb:
      uri: mongodb://admin:pass@localhost:27017
      database: frontend_gateway
```

#### **3.3 Implement MongoDB Repositories**
```java
// Example: SSR Fallback Cache Repository
@Document(collection = "ssr_cache")
public class SSRCache {
  @Id private String id;
  private String route;
  private String html;
  private Instant expiry;
}

public interface SSRCacheRepository extends MongoRepository<SSRCache, String> {}
```

#### **3.4 Build and Run**
```bash
mvn clean install
mvn spring-boot:run -pl ssr-module
mvn spring-boot:run -pl acl-module
```

---

### **Step 4: Client Adaptors (Node.js + MongoDB)**
#### **4.1 Install MongoDB Driver**
```bash
cd client-adaptors
npm install mongodb
```

#### **4.2 Connect to MongoDB**
Edit `services/db.js`:
```javascript
const { MongoClient } = require('mongodb');
const uri = 'mongodb://admin:pass@localhost:27017';

async function getClient() {
  const client = new MongoClient(uri, { useNewUrlParser: true });
  await client.connect();
  return client;
}
```

#### **4.3 Fetch Device Profiles**
```javascript
// Example: Mobile Adaptor
async function getMobileProfile(userAgent) {
  const client = await getClient();
  const profile = await client.db('frontend_gateway')
    .collection('client_profiles')
    .findOne({ type: 'mobile' });
  client.close();
  return profile;
}
```

#### **4.4 Start Client Adaptors**
```bash
npm start
```

---

### **Step 5: Error Handling & Monitoring**
#### **5.1 Track MongoDB Metrics**
Add to `monitoring/prometheus/prometheus.yml`:
```yaml
scrape_configs:
  - job_name: 'mongodb'
    static_configs:
      - targets: ['mongo:27017']
```

#### **5.2 Start Monitoring Stack**
```bash
docker-compose -f monitoring/docker-compose.yml up -d
```
- Access Grafana: `http://localhost:3000` (Default: admin/admin)

---

### **Step 6: Testing**
#### **6.1 Insert Test Data**
```bash
# SSR Cache
docker exec -it mongo mongosh --username admin --password pass --eval "
  db.ssr_cache.insertOne({
    route: '/home',
    html: '<div>Fallback Content</div>',
    expiry: new Date(Date.now() + 3600000)
  })"
```

#### **6.2 Verify Endpoints**
```bash
# Test SSR Fallback
curl http://localhost:8080/home

# Test API Composition
curl http://localhost:8081/api/aggregate

# Test Mobile Adaptor
curl -H "User-Agent: iPhone" http://localhost:3000/mobile
```

---

### **Step 7: Deployment**
#### **7.1 Build Docker Images**
```bash
# Backend (Maven)
mvn spring-boot:build-image -Dspring-boot.build-image.imageName=your-repo/ssr-module

# Client Adaptors
docker build -t your-repo/client-adaptors ./client-adaptors
```

#### **7.2 Deploy to Kubernetes**
```yaml
# Example: MongoDB StatefulSet
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo
spec:
  serviceName: mongo
  replicas: 1
  template:
    spec:
      containers:
        - name: mongo
          image: mongo:latest
          env:
            - name: MONGO_INITDB_ROOT_USERNAME
              value: admin
            - name: MONGO_INITDB_ROOT_PASSWORD
              value: pass
```

---

### **Compatibility Verification**
| Module               | Test Case                              | Expected Result                  |
|----------------------|----------------------------------------|----------------------------------|
| **SSR**              | `GET /home` with DB down               | Serves static fallback           |
| **API Composition**  | `POST /api/aggregate` with timeout     | Returns cached response          |
| **Client Adaptors**  | `GET /mobile` with invalid User-Agent  | Returns 400 + error template     |

---

### **Troubleshooting**
| Issue                          | Command                                  | Solution                          |
|--------------------------------|------------------------------------------|-----------------------------------|
| MongoDB connection refused     | `docker logs mongo`                      | Check credentials in `application.yml` |
| Maven build fails              | `mvn clean install -U`                   | Update dependencies              |
| Node.js driver errors          | `npm list mongodb`                       | Reinstall driver (`npm install mongodb`) |

---

### **Final Architecture**
```mermaid
graph TD
    SSR -->|Reads/Writes| MongoDB
    ACL -->|Caches| MongoDB
    ClientAdaptor -->|Reads| MongoDB
    Monitoring -->|Scrapes| MongoDB
```

**Key Benefits**:
- **Consolidated database** for all Java modules.
- **TTL indexes** automate cache expiry.
- **Unified monitoring** via Prometheus/Grafana.

Proceed to production after validating all integration tests. For scaling MongoDB, refer to the [MongoDB Sharding Guide](https://docs.mongodb.com/manual/sharding/).