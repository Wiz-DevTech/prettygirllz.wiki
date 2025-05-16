# Product Catalog Service - API Integration Guide

## API Overview

The Product Catalog Service provides REST APIs for product management with specialized endpoints for different product categories. All endpoints follow RESTful conventions and include comprehensive OpenAPI documentation.

## Base Configuration

### Base URLs
- **Main API**: `http://localhost:8080/api`
- **Swagger UI**: `http://localhost:8080/api/swagger-ui.html`
- **API Docs**: `http://localhost:8080/api/api-docs`

### Content Type
All requests and responses use `application/json` unless otherwise specified.

## Authentication & Authorization

**Note**: The current implementation does not include authentication. For production deployment, consider implementing:
- JWT token authentication
- Role-based access control (RBAC)
- API key authentication
- OAuth2 integration

## REST API Endpoints

### Product Management (General)

#### 1. Get All Products
- **URL**: `GET /api/products`
- **Description**: Retrieves all products in the catalog
- **Response** (200 OK):
```json
[
  {
    "id": 1,
    "name": "Chocolate Bar",
    "category": "CANDY",
    "price": 2.99,
    "active": true,
    "createdDate": "2025-01-01T10:00:00Z",
    "modifiedDate": "2025-01-01T10:00:00Z"
  }
]
```

#### 2. Get Product by ID
- **URL**: `GET /api/products/{id}`
- **Description**: Retrieves a specific product by ID
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (200 OK):
```json
{
  "id": 1,
  "name": "Chocolate Bar",
  "category": "CANDY",
  "price": 2.99,
  "active": true,
  "createdDate": "2025-01-01T10:00:00Z",
  "modifiedDate": "2025-01-01T10:00:00Z"
}
```
- **Error Responses**:
  - `404 Not Found`: Product not found

#### 3. Get Product with SKUs
- **URL**: `GET /api/products/with-skus/{id}`
- **Description**: Retrieves a product with all associated SKUs
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (200 OK):
```json
{
  "id": 1,
  "name": "Chocolate Bar",
  "category": "CANDY",
  "price": 2.99,
  "active": true,
  "skus": [
    {
      "id": 1,
      "skuCode": "CH123456",
      "availableQuantity": 100
    }
  ]
}
```

#### 4. Get Products by Category
- **URL**: `GET /api/products/category/{category}`
- **Description**: Retrieves products by category
- **Parameters**:
  - `category` (path): Product category (String)
- **Response** (200 OK): Array of products

#### 5. Search Products by Name
- **URL**: `GET /api/products/search`
- **Description**: Searches products by name (case-insensitive)
- **Parameters**:
  - `name` (query): Search term (String)
- **Example**: `/api/products/search?name=chocolate`
- **Response** (200 OK): Array of matching products

#### 6. Get Products with Available Inventory
- **URL**: `GET /api/products/available`
- **Description**: Retrieves products with available SKUs
- **Response** (200 OK): Array of products with available inventory

#### 7. Create Product
- **URL**: `POST /api/products`
- **Description**: Creates a new product
- **Request Body**:
```json
{
  "name": "New Product",
  "category": "CANDY",
  "price": 5.99
}
```
- **Response** (201 Created):
```json
{
  "id": 2,
  "name": "New Product",
  "category": "CANDY",
  "price": 5.99,
  "active": true,
  "createdDate": "2025-01-01T10:00:00Z",
  "modifiedDate": "2025-01-01T10:00:00Z"
}
```

#### 8. Update Product
- **URL**: `PUT /api/products/{id}`
- **Description**: Updates an existing product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Request Body**:
```json
{
  "name": "Updated Product",
  "category": "CANDY",
  "price": 6.99
}
```
- **Response** (200 OK): Updated product object

#### 9. Delete Product
- **URL**: `DELETE /api/products/{id}`
- **Description**: Permanently deletes a product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (204 No Content)

#### 10. Deactivate Product
- **URL**: `PATCH /api/products/{id}/deactivate`
- **Description**: Soft deletes a product (sets active=false)
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (204 No Content)

### Candy Products API

#### 11. Get All Candy Products
- **URL**: `GET /api/candy`
- **Description**: Retrieves all candy products
- **Response** (200 OK): Array of candy products

#### 12. Get Candy Product by ID
- **URL**: `GET /api/candy/{id}`
- **Description**: Retrieves a specific candy product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (200 OK): Candy product object
- **Error Responses**:
  - `404 Not Found`: Product not found or not a candy product

#### 13. Create Candy Product
- **URL**: `POST /api/candy`
- **Description**: Creates a new candy product
- **Request Body**:
```json
{
  "name": "Gummy Bears",
  "price": 3.99
}
```
- **Response** (201 Created): Created candy product (category automatically set to CANDY)

#### 14. Update Candy Product
- **URL**: `PUT /api/candy/{id}`
- **Description**: Updates an existing candy product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Request Body**:
```json
{
  "name": "Updated Gummy Bears",
  "price": 4.99
}
```
- **Response** (200 OK): Updated candy product

#### 15. Delete Candy Product
- **URL**: `DELETE /api/candy/{id}`
- **Description**: Deletes a candy product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (204 No Content)

### Fashion Products API

#### 16. Get All Fashion Products
- **URL**: `GET /api/fashion`
- **Description**: Retrieves all fashion products
- **Response** (200 OK): Array of fashion products

#### 17. Get Fashion Product by ID
- **URL**: `GET /api/fashion/{id}`
- **Description**: Retrieves a specific fashion product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (200 OK): Fashion product object

#### 18. Create Fashion Product
- **URL**: `POST /api/fashion`
- **Description**: Creates a new fashion product
- **Request Body**:
```json
{
  "name": "Designer T-Shirt",
  "price": 29.99
}
```
- **Response** (201 Created): Created fashion product (category automatically set to FASHION)

#### 19. Update Fashion Product
- **URL**: `PUT /api/fashion/{id}`
- **Description**: Updates an existing fashion product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Request Body**:
```json
{
  "name": "Updated Designer T-Shirt",
  "price": 34.99
}
```
- **Response** (200 OK): Updated fashion product

#### 20. Delete Fashion Product
- **URL**: `DELETE /api/fashion/{id}`
- **Description**: Deletes a fashion product
- **Parameters**:
  - `id` (path): Product ID (Long)
- **Response** (204 No Content)

## Data Models

### Product Entity
```json
{
  "id": "Long (Primary Key)",
  "name": "String (Required)",
  "category": "String (CANDY, FASHION, etc.)",
  "price": "BigDecimal (Required, Positive)",
  "active": "Boolean (Default: true)",
  "createdDate": "LocalDateTime",
  "modifiedDate": "LocalDateTime"
}
```

### SKU Entity (Referenced)
```json
{
  "id": "Long (Primary Key)",
  "skuCode": "String (Unique, Format: [A-Z]{2}[0-9]{6})",
  "availableQuantity": "Integer",
  "productId": "Long (Foreign Key)"
}
```

## Error Handling

### Standardized Error Responses
The service uses Spring Boot's default error handling. Typical error responses include:

#### 400 Bad Request
```json
{
  "timestamp": "2025-01-01T10:00:00.000+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/products"
}
```

#### 404 Not Found
```json
{
  "timestamp": "2025-01-01T10:00:00.000+00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Product with ID 999 not found",
  "path": "/api/products/999"
}
```

#### 500 Internal Server Error
```json
{
  "timestamp": "2025-01-01T10:00:00.000+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "message": "An unexpected error occurred",
  "path": "/api/products"
}
```

### Validation Messages
Based on `messages.properties`:
- `validation.product.name.required`: Product name is required
- `validation.product.price.positive`: Product price must be positive
- `validation.sku.code.format`: SKU code must follow pattern [A-Z]{2}[0-9]{6}

## Data Validation

### Product Validation Rules
1. **Name**: Required, non-empty string
2. **Price**: Required, must be positive
3. **Category**: Should be a valid category string
4. **SKU Code**: Must match pattern `[A-Z]{2}[0-9]{6}` (e.g., "AB123456")

### Request Validation
- Bean Validation annotations are used in the model
- Invalid requests return 400 Bad Request with validation errors

## Performance Considerations

### Pagination
Currently not implemented but recommended for production:
```java
// Example pagination implementation
@GetMapping
public Page<Product> getAllProducts(Pageable pageable) {
    return productService.getAllProducts(pageable);
}
```

### Caching
Consider implementing caching for frequently accessed data:
```java
@Cacheable("products")
public List<Product> getAllProducts() {
    // Implementation
}
```

### Query Optimization
- Product with SKUs uses `@Query` with `JOIN FETCH` for efficiency
- Category-based filtering uses indexed queries
- Available inventory queries are optimized

## Integration Examples

### JavaScript/TypeScript
```typescript
// Product API client
class ProductService {
  private baseUrl = 'http://localhost:8080/api';

  async getAllProducts(): Promise<Product[]> {
    const response = await fetch(`${this.baseUrl}/products`);
    if (!response.ok) {
      throw new Error('Failed to fetch products');
    }
    return response.json();
  }

  async createProduct(product: Product): Promise<Product> {
    const response = await fetch(`${this.baseUrl}/products`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(product),
    });
    
    if (!response.ok) {
      throw new Error('Failed to create product');
    }
    return response.json();
  }

  async getProductById(id: number): Promise<Product> {
    const response = await fetch(`${this.baseUrl}/products/${id}`);
    if (!response.ok) {
      if (response.status === 404) {
        throw new Error('Product not found');
      }
      throw new Error('Failed to fetch product');
    }
    return response.json();
  }
}
```

### Python (requests)
```python
import requests
from typing import List, Dict, Optional

class ProductService:
    def __init__(self, base_url: str = "http://localhost:8080/api"):
        self.base_url = base_url

    def get_all_products(self) -> List[Dict]:
        response = requests.get(f"{self.base_url}/products")
        response.raise_for_status()
        return response.json()

    def create_product(self, product: Dict) -> Dict:
        response = requests.post(
            f"{self.base_url}/products",
            json=product
        )
        response.raise_for_status()
        return response.json()

    def get_product_by_id(self, product_id: int) -> Optional[Dict]:
        response = requests.get(f"{self.base_url}/products/{product_id}")
        if response.status_code == 404:
            return None
        response.raise_for_status()
        return response.json()
```

### Java (Spring RestTemplate)
```java
@Service
public class ProductServiceClient {
    private final RestTemplate restTemplate;
    private final String baseUrl = "http://localhost:8080/api";

    public ProductServiceClient(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    public List<Product> getAllProducts() {
        ResponseEntity<Product[]> response = restTemplate.getForEntity(
            baseUrl + "/products", 
            Product[].class
        );
        return Arrays.asList(response.getBody());
    }

    public Product createProduct(Product product) {
        return restTemplate.postForObject(
            baseUrl + "/products", 
            product, 
            Product.class
        );
    }

    public Optional<Product> getProductById(Long id) {
        try {
            Product product = restTemplate.getForObject(
                baseUrl + "/products/" + id, 
                Product.class
            );
            return Optional.ofNullable(product);
        } catch (HttpClientErrorException.NotFound e) {
            return Optional.empty();
        }
    }
}
```

## Testing

### API Testing
Use the Swagger UI at `http://localhost:8080/api/swagger-ui.html` for interactive testing.

### Unit Tests
```java
@Test
public void testGetAllProducts() {
    // Mock service response
    when(productService.getAllProducts())
        .thenReturn(Arrays.asList(new Product()));
    
    // Test controller
    ResponseEntity<List<Product>> response = productController.getAllProducts();
    
    assertEquals(HttpStatus.OK, response.getStatusCode());
    assertFalse(response.getBody().isEmpty());
}
```

### Integration Tests
```java
@SpringBootTest
@AutoConfigureTestDatabase
class ProductControllerIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    public void testCreateAndRetrieveProduct() {
        Product product = new Product("Test Product", "CANDY", new BigDecimal("9.99"));
        
        ResponseEntity<Product> createResponse = restTemplate.postForEntity(
            "/api/products", product, Product.class);
        assertEquals(HttpStatus.CREATED, createResponse.getStatusCode());
        
        Long id = createResponse.getBody().getId();
        ResponseEntity<Product> getResponse = restTemplate.getForEntity(
            "/api/products/" + id, Product.class);
        assertEquals(HttpStatus.OK, getResponse.getStatusCode());
    }
}
```

## Security Recommendations

### Implement Authentication
```java
@RestController
@RequestMapping("/api/products")
@PreAuthorize("hasRole('ADMIN')")
public class ProductController {
    // Implementation
}
```

### Add Input Validation
```java
@PostMapping
public ResponseEntity<Product> createProduct(@Valid @RequestBody Product product) {
    // Validation automatically applied
}
```

### Configure CORS
```java
@CrossOrigin(origins = {"http://localhost:3000", "https://frontend.example.com"})
@RestController
public class ProductController {
    // Implementation
}
```

## Monitoring & Observability

### Health Checks
Add Spring Boot Actuator:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

### Metrics Collection
Consider adding:
- Response time metrics
- Error rate monitoring
- Database connection pool metrics
- Custom business metrics

## API Versioning Strategy

### Header-Based Versioning
```java
@RequestMapping(value = "/api/products", headers = "API-Version=1")
public class ProductControllerV1 {
    // Version 1 implementation
}
```

### URL-Based Versioning
```java
@RequestMapping("/api/v1/products")
public class ProductControllerV1 {
    // Version 1 implementation
}
```

## Documentation

### OpenAPI/Swagger
- Interactive documentation available at `/api/swagger-ui.html`
- JSON API documentation at `/api/api-docs`
- Customizable with annotations

### API Documentation Examples
```java
@Operation(summary = "Get product by ID", 
           description = "Retrieves a product by its unique identifier")
@ApiResponses(value = {
    @ApiResponse(responseCode = "200", description = "Product found"),
    @ApiResponse(responseCode = "404", description = "Product not found")
})
public ResponseEntity<Product> getProductById(@PathVariable Long id) {
    // Implementation
}
```

## Best Practices

### API Design
1. Use appropriate HTTP methods (GET, POST, PUT, DELETE, PATCH)
2. Include proper HTTP status codes
3. Implement consistent error handling
4. Use JSON for request/response bodies
5. Include API versioning

### Performance
1. Implement pagination for large datasets
2. Use HTTP caching headers
3. Optimize database queries
4. Consider response compression

### Security
1. Validate all inputs
2. Implement authentication/authorization
3. Use HTTPS in production
4. Configure CORS properly
5. Sanitize outputs

### Maintainability
1. Use clear, descriptive endpoint names
2. Document all endpoints thoroughly
3. Implement proper error handling
4. Use consistent data models
5. Maintain backward compatibility