# Product Catalog Service - Run Book

## Application Overview

The Product Catalog Service is a Spring Boot microservice that manages product inventory with support for different product categories (Candy, Fashion, etc.). It provides REST APIs for product CRUD operations and integrates with PostgreSQL for data persistence.

## Prerequisites

### System Requirements
- Java 17 or higher
- PostgreSQL 12+ running
- Maven 3.6+ (for building from source)
- Minimum 1GB RAM
- Minimum 2GB disk space

### Environment Setup
1. **Database Setup**
   ```sql
   CREATE DATABASE productdb;
   CREATE USER productuser WITH PASSWORD 'productpass';
   GRANT ALL PRIVILEGES ON DATABASE productdb TO productuser;
   ```

2. **Environment Variables** (Optional)
   ```bash
   export DB_URL=jdbc:postgresql://localhost:5432/productdb
   export DB_USERNAME=productuser
   export DB_PASSWORD=productpass
   export SERVER_PORT=8080
   ```

## Configuration Files

### Application Configuration (`application.yml`)
```yaml
spring:
  application:
    name: product-service
  datasource:
    url: jdbc:postgresql://localhost:5432/productdb
    username: productuser
    password: productpass
    driver-class-name: org.postgresql.Driver
  jpa:
    database-platform: org.hibernate.dialect.PostgreSQLDialect
    hibernate:
      ddl-auto: validate
    show-sql: true
  flyway:
    enabled: true
    baseline-on-migrate: true
    locations: classpath:db/migration

server:
  port: 8080
  servlet:
    context-path: /api

logging:
  level:
    com.productcatalog: DEBUG
    org.hibernate.SQL: DEBUG
    org.springframework: INFO
```

### Bootstrap Configuration (`bootstrap.yml`)
- Used for Spring Cloud Config integration (currently disabled)
- Contains application name configuration
- Can be configured for external configuration servers

### Internationalization (`messages.properties`)
- Supports multi-language error messages
- Contains validation messages for product operations
- Includes standardized exception messages

## Database Schema

### Schema Management
- Uses Flyway for database migration management
- Migration scripts located in `classpath:db/migration`
- Baseline migration on startup if needed

### Key Tables
1. **Products Table**
   - id (Primary Key)
   - name (Product name)
   - category (Product category, e.g., CANDY, FASHION)
   - price (Product price)
   - active (Status flag)
   - created_date, modified_date (Audit fields)

2. **SKUs Table** (Referenced in queries)
   - id (Primary Key)
   - product_id (Foreign Key)
   - sku_code (Unique SKU identifier)
   - available_quantity (Stock quantity)

## Running the Application

### Development Mode
```bash
# Using Maven
./mvnw spring-boot:run

# Using Java with Maven-compiled JAR
./mvnw clean package
java -jar target/product-catalog-service.jar

# With specific profile (if defined)
java -jar -Dspring.profiles.active=dev target/product-catalog-service.jar
```

### Production Mode
```bash
# Set production environment variables
export SPRING_PROFILES_ACTIVE=prod
export DB_URL="jdbc:postgresql://prod-db:5432/productdb"
export DB_USERNAME="prod_user"
export DB_PASSWORD="secure_password"

# Run application
java -jar -server -Xmx2g -Xms1g target/product-catalog-service.jar
```

## Service Health & Monitoring

### Health Checks
- **Application Health**: Check if the service is running
  ```bash
  curl http://localhost:8080/api/products
  ```
- **Database Health**: Verify database connectivity
  ```sql
  SELECT 1;
  ```

### API Documentation
- **Swagger UI**: `http://localhost:8080/api/swagger-ui.html`
- **API Docs**: `http://localhost:8080/api/api-docs`

### Logging
- Console output with formatted SQL queries
- Debug level for application-specific classes
- Configurable log levels in `application.yml`

## Common Operations

### Database Migration
```bash
# Check migration status
./mvnw flyway:info

# Migrate to latest version
./mvnw flyway:migrate

# Clean database (development only)
./mvnw flyway:clean
```

### Testing Endpoints
```bash
# Get all products
curl http://localhost:8080/api/products

# Create a new product
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"New Product","category":"CANDY","price":9.99}'

# Get candy products only
curl http://localhost:8080/api/candy
```

## Troubleshooting

### Common Issues

1. **Port Already in Use**
   ```bash
   # Find process using port 8080
   lsof -i :8080
   # Kill the process
   kill -9 <PID>
   # Or change port
   export SERVER_PORT=8081
   ```

2. **Database Connection Errors**
   - Verify PostgreSQL is running
   - Check database credentials
   - Ensure database exists
   - Verify network connectivity

3. **Flyway Migration Errors**
   ```bash
   # Repair Flyway metadata
   ./mvnw flyway:repair
   # Manually resolve conflicts
   ./mvnw flyway:validate
   ```

4. **OutOfMemory Errors**
   ```bash
   # Increase heap size
   export JAVA_OPTS="-Xmx3g -Xms1g"
   java $JAVA_OPTS -jar app.jar
   ```

### Error Messages
- Check `messages.properties` for internationalized error messages
- Exception messages include:
  - `exception.product.notfound`: Product not found
  - `exception.sku.invalid`: Invalid SKU format
  - `validation.product.price.positive`: Price validation

## Performance Considerations

### Database Performance
```yaml
# Connection pool settings (add to application.yml)
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      idle-timeout: 30000
```

### JVM Tuning
```bash
# Garbage collection optimization
-XX:+UseG1GC -XX:MaxGCPauseMillis=200

# Memory settings
-Xmx2g -Xms1g -XX:NewRatio=1
```

## Security Considerations

### Database Security
- Use environment variables for credentials
- Implement connection encryption (SSL)
- Regular password rotation

### Application Security
- Input validation through Bean Validation
- SQL injection prevention via JPA/Hibernate
- Consider implementing authentication/authorization

## Backup & Recovery

### Database Backup
```bash
# Create backup
pg_dump -h localhost -U productuser productdb > backup.sql

# Restore from backup
psql -h localhost -U productuser productdb < backup.sql
```

### Application State
- Configuration files backup
- Application logs archival
- Docker images versioning

## Deployment Checklist

- [ ] Database server accessible
- [ ] Database credentials configured
- [ ] Flyway migrations ready
- [ ] Application properties configured
- [ ] JVM parameters set
- [ ] Log directory exists
- [ ] Network ports open
- [ ] Health checks functional
- [ ] API documentation accessible

## Multi-Environment Support

### Environment-Specific Configurations
```bash
# Development
spring.profiles.active=dev

# Testing
spring.profiles.active=test

# Production
spring.profiles.active=prod
```

### Configuration Management
- Use Spring profiles for environment-specific settings
- External configuration servers (Spring Cloud Config)
- Environment variable overrides

## Scaling Considerations

### Horizontal Scaling
- Stateless application design
- Database connection pooling
- Load balancer configuration

### Vertical Scaling
- Memory allocation optimization
- CPU utilization monitoring
- Garbage collection tuning

## Support Information

### Log Locations
- Application logs: Console output
- Database logs: PostgreSQL log directory
- Error logs: Application console/file output

### Contact Information
- **Development Team**: dev-team@company.com
- **Operations Team**: ops-team@company.com
- **Documentation**: wiki.company.com/product-catalog

### Key Commands Reference
```bash
# Start application
java -jar product-catalog-service.jar

# Check application status
curl http://localhost:8080/api/products

# View API documentation
open http://localhost:8080/api/swagger-ui.html

# Check database connection
psql -h localhost -U productuser productdb -c "SELECT version();"
```