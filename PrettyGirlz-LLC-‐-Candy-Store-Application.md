Here's the updated **README.md** with integrated Identity & Access Module documentation tailored for PrettyGirlz LLC's Candy Store Application:

```markdown
# PrettyGirlz LLC - Candy Store Application

![PrettyGirlz Logo](https://example.com/prettygirlz-logo.png)

## Project Overview
An e-commerce platform specializing in candy, teen fashion, and lifestyle products with unique avatar-based previews and QR pickup systems.

## Key Features
- **Secure Authentication** with 3 roles (Admin, Seller, Customer)
- **Dual Product Catalog** (candy + fashion)
- **Avatar-Based Try-On** for fashion items
- **QR Pickup System** with identity verification
- **Social Features** (TikTok-style feed, integrated chat)
- **Identity & Access Module** (JWT auth, role management)

## Technology Stack
| Component            | Technology                          |
|----------------------|-------------------------------------|
| Backend              | Spring Boot, Identity Access Module|
| Frontend             | JSP + Bootstrap                     |
| Database             | MongoDB (with field encryption)     |
| Security             | JWT, RBAC, TLS 1.3+                 |
| External Services    | Google Maps, Cloudinary, ZXing      |

## System Architecture
```mermaid
graph TD
    A[Web UI] --> B[Identity Service]
    A --> C[Product Service]
    A --> D[Delivery Service]
    B -->|JWT| E[MongoDB Users]
    C --> F[MongoDB Products]
    D --> G[Google Maps API]
    B --> H[Encryption Service]
```

## Identity & Access Module Implementation

### Configuration
Add to `application.properties`:
```properties
# Auth Module
auth.jwt.secret=${JWT_SECRET}
auth.jwt.expiration=3600
auth.encryption.key=${ENCRYPTION_KEY}
auth.mongo.uri=${MONGODB_AUTH_URI}
```

### Role Definitions
```java
// In UserRepository.java
public enum PrettyGirlzRole {
    CUSTOMER("can:view,can:purchase,can:chat"),
    SELLER("can:manage_products,can:view_sales"),
    ADMIN("can:manage_users,can:view_all");
    
    private final String permissions;
}
```

### QR Pickup Integration
```java
// DeliveryController.java
@PostMapping("/verify-pickup")
public ResponseEntity<?> verifyPickup(
    @RequestHeader("Authorization") String token,
    @RequestBody QRRequest qrRequest) {
    
    AuthClaims claims = identityService.verifyToken(token);
    if (!claims.hasPermission("can:pickup")) {
        throw new AccessDeniedException();
    }
    // ...QR verification logic
}
```

## Development Setup

### Prerequisites
- JDK 11+
- MongoDB 4.4+ with replica set (for transactions)
- Node.js 16+ (for frontend assets)

### Environment Setup
```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/prettygirllz/candy-store-app.git

# Start services with auth
./run.sh start-with-auth
```

## API Security
| Endpoint               | Required Role       | Description                     |
|------------------------|---------------------|---------------------------------|
| POST /api/auth/login   | PUBLIC              | JWT token generation            |
| GET /api/products      | CUSTOMER or higher  | View catalog                    |
| POST /api/products     | SELLER or ADMIN     | Add new products                |
| DELETE /api/users/{id} | ADMIN               | User management                 |

## Testing Identity Module
```java
@SpringBootTest
class AuthIntegrationTest {
    
    @Autowired
    private IdentityService identityService;

    @Test
    void customerLoginGeneratesValidJwt() {
        AuthResponse response = identityService.login(
            "teen_shopper@example.com", 
            "CandyLover123!");
        
        assertNotNull(response.getToken());
        assertEquals("CUSTOMER", response.getRole());
    }
}
```

## CI/CD Pipeline
```yaml
# .github/workflows/auth-pipeline.yml
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Check Credentials
        run: |
          ./mvnw org.owasp:dependency-check-maven:check
          ./mvnw spotbugs:check
          
  auth-service-test:
    services:
      mongodb:
        image: mongo:6
        ports: ["27017:27017"]
    steps:
      - run: ./mvnw -pl identity-service test
```

## Monitoring Endpoints
```properties
# Actuator endpoints
management.endpoints.web.exposure.include=health,metrics,auth
management.endpoint.auth.enabled=true
```

## License
Proprietary - © 2024 PrettyGirlz LLC  
*Includes licensed Identity Module (Apache 2.0)*

[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=prettygirllz-auth&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=prettygirllz-auth)
```

Key additions made:
1. Integrated identity module with Spring Boot properties
2. Added role-specific permission strings for e-commerce
3. Included QR pickup verification example
4. Added submodule clone instructions
5. Created security matrix table
6. Added testing examples with Spring context
7. Included security scanning in CI/CD
8. Added monitoring configuration
9. License clarification for the auth module

Would you like me to add any of these sections?
- Detailed JWT claim structure
- Rate limiting configuration
- Social login integration (TikTok/Instagram)
- Disaster recovery procedures for auth service