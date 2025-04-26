Here’s a **step-by-step implementation guide** for the Product Catalog Service, covering setup, testing, and deployment:

---

# **Product Catalog Service: Implementation Guide**

## **Step 1: Prerequisites Setup**
### **1.1 Install Dependencies**
```bash
# For Node.js (or choose Python/Java)
npm install -g typescript nodemon ts-node

# Databases & Tools
docker install
docker-compose install
```

### **1.2 Clone Repository**
```bash
git clone https://github.com/yourrepo/product-catalog.git
cd product-catalog
```

---

## **Step 2: Configure Environment**
### **2.1 Environment Variables**
```bash
cp .env.example .env
```
Edit `.env`:
```ini
# Database
POSTGRES_HOST=localhost
POSTGRES_USER=admin
POSTGRES_PASSWORD=secret

# Redis
REDIS_URL=redis://localhost:6379

# APIs
AVATAR_API_KEY=your_key
AR_CORE_ENDPOINT=https://ar.example.com
```

### **2.2 Start Databases**
```bash
docker-compose up -d postgres redis
```

---

## **Step 3: Implement Modules**
### **3.1 Candy Module (SKU/Inventory)**
Create `src/modules/candy/sku.service.ts`:
```typescript
// SKU Management (gRPC)
import { SKU } from './sku.proto'; // Protobuf definition

export class SKUService {
  async createSKU(sku: string) {
    // Validate SKU format
    if (!/^[A-Z]{3}-[0-9]{4}$/.test(sku)) {
      throw new Error("Invalid SKU format");
    }
    // Save to PostgreSQL
    await db.query('INSERT INTO skus VALUES ($1)', [sku]);
  }
}
```

### **3.2 Fashion Module (Size/Color)**
Create `src/modules/fashion/color.controller.ts`:
```typescript
// REST API for Color Variants
import { Router } from 'express';

const router = Router();
router.get('/colors/:productId', async (req, res) => {
  const colors = await redis.get(`colors:${req.params.productId}`); // Cache-first
  res.json(colors);
});
```

### **3.3 Virtual Try-On (WebSockets)**
Create `src/modules/virtual-tryon/socket.ts`:
```typescript
// WebSocket Server
import WebSocket from 'ws';

const wss = new WebSocket.Server({ port: 3001 });
wss.on('connection', (ws) => {
  ws.on('message', (data) => {
    const { userId } = JSON.parse(data);
    // Fallback to basic avatar if 3D API fails
    ws.send(getAvatar(userId).catch(() => getBasicAvatar(userId)));
  });
});
```

---

## **Step 4: Test Implementation**
### **4.1 Unit Tests**
```bash
npm install -D jest ts-jest @types/jest
```
Create `tests/sku.test.ts`:
```typescript
test('Rejects invalid SKU', async () => {
  await expect(SKUService.createSKU("INVALID")).rejects.toThrow();
});
```
Run:
```bash
npm test
```

### **4.2 Integration Tests**
Start test DBs:
```bash
docker-compose -f docker-compose.test.yml up
```
Run:
```bash
npm run test:integration
```

### **4.3 Postman Tests**
Import `postman_collection.json` and test:
1. `GET /colors/123` → 200 OK
2. `POST /skus` with invalid data → 400 Bad Request
3. WebSocket connection → Avatar data stream

---

## **Step 5: Deploy**
### **5.1 Docker Build**
```dockerfile
# Dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```
Build:
```bash
docker build -t product-catalog .
```

### **5.2 Kubernetes (Optional)**
```bash
kubectl apply -f k8s/
# Verify
kubectl get pods -n product-catalog
```

---

## **Step 6: Monitor & Debug**
### **6.1 Logs**
```bash
docker-compose logs -f service
```

### **6.2 Metrics**
Access Grafana at `http://localhost:3000/dashboards`

### **6.3 Error Recovery**
- **Circuit Breaker**: Auto-disable failing APIs  
  ```typescript
  import { CircuitBreaker } from 'opossum';
  const breaker = new CircuitBreaker(apiCall, { timeout: 5000 });
  ```

---

## **Troubleshooting**
| Issue                  | Solution                          |
|------------------------|-----------------------------------|
| Postgres connection refused | Check `docker ps` and `.env` credentials |
| WebSocket timeout      | Verify AR Core API key            |
| SKU validation fails   | Use format `ABC-1234`             |

---

## **Next Steps**
1. **Add CI/CD**: GitHub Actions workflow
2. **Load Testing**: `k6 run script.js`
3. **Security Scan**: `npm audit` or Snyk

---

This guide covers **end-to-end implementation**. Let me know if you'd like to dive deeper into any section! 🚀