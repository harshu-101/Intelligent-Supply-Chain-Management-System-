# Project: ISCCS – Intelligent Supply Chain Coordination System

## 1. Introduction

This document outlines the Low-Level Design (LLD) for ISCCS (Intelligent Supply Chain Coordination System), an intelligent supply chain coordination platform designed for manufacturers, distributors, suppliers, retailers, and logistics providers. The system digitizes order management, automates inventory tracking, optimizes supplier coordination, and provides analytics for demand forecasting and delivery performance.

**Technology Stack:**
- **Backend:** Java (Spring Boot 3.5.10) with Microservices Architecture
- **Frontend:** React 19.2.0 with Vite
- **Database:** MySQL 8.0
- **Service Discovery:** Netflix Eureka
- **API Gateway:** Spring Cloud Gateway
- **Authentication:** JWT-based security

---

## 2. Module Overview

### 2.1 User Management & Authentication Module
### 2.2 Supplier & Product Catalog Management Module
### 2.3 Order Placement & Purchase Order Management Module
### 2.4 Inventory Tracking & Replenishment Module
### 2.5 Shipment Scheduling & Delivery Tracking Module
### 2.6 Analytics & Dashboard Module

---

## 3. Architecture Overview

### 3.1 Architectural Style

**Microservices Architecture** with the following components:

- **Frontend:** React 19.2.0 with Vite for supplier, retailer, and admin portals
- **API Gateway:** Spring Cloud Gateway (Port 8080) for routing and JWT validation
- **Service Registry:** Netflix Eureka for service discovery
- **Backend Microservices:**
  - User Management Service (Port 8081)
  - Supplier & Catalog Management Service (Port 8082)
  - Order Management Service (Port 8083)
  - Inventory Service (Port 8084)
  - Shipment Service (Port 8085)
- **Database:** MySQL 8.0 for each microservice (separate databases)

### 3.2 Component Interaction

```
Frontend (React) 
    ↓
API Gateway (Port 8080)
    ↓
Service Registry (Eureka)
    ↓
Microservices (8081-8085)
    ↓
MySQL Databases
```

- Frontend communicates with backend via REST APIs through API Gateway
- API Gateway validates JWT tokens and routes requests to appropriate microservices
- Microservices register with Eureka for service discovery
- Inter-service communication via REST clients (WebClient/RestTemplate)

---

## 4. Module-Wise Design

### 4.1 User Management & Authentication Module

**Port:** 8081  
**Database:** isccs_user_db

#### 4.1.1 Features
- User registration with OTP verification (email + phone)
- JWT-based authentication and authorization
- Role-based access control (ADMIN, SUPPLIER, RETAILER)
- User profile management
- Password change functionality
- Admin approval workflow for new users

#### 4.1.2 Entities

**User**
- id (UUID, Primary Key)
- email (String, Unique, Not Null)
- password (String, BCrypt encrypted)
- firstName (String)
- lastName (String)
- phone (String)
- role (Enum: ADMIN, SUPPLIER, RETAILER)
- enabled (Boolean)
- createdAt (Timestamp)
- updatedAt (Timestamp)

**NewUser (Pending Users)**
- id (Long, Primary Key)
- email (String)
- password (String, encrypted)
- firstName (String)
- lastName (String)
- phone (String)
- role (String)
- verificationId (String)
- createdAt (Timestamp)

**ContactOtpVerification**
- id (UUID, Primary Key)
- verificationId (String, Unique)
- email (String)
- phone (String)
- otpHash (String, SHA-256)
- salt (String)
- expiryTime (Timestamp)
- verified (Boolean)
- attempts (Integer)
- createdAt (Timestamp)

#### 4.1.3 Key APIs

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | /api/auth/signup | User registration | Public |
| POST | /api/auth/signin | User login | Public |
| POST | /api/otp/send | Generate and send OTP | Public |
| POST | /api/otp/verify | Verify OTP | Public |
| GET | /api/user/profile | Get user profile | Authenticated |
| PUT | /api/user/profile | Update profile | Authenticated |
| POST | /api/user/change-password | Change password | Authenticated |
| POST | /api/auth/approve/{id} | Approve pending user | Admin |
| POST | /api/auth/reject/{id} | Reject pending user | Admin |

---

### 4.2 Supplier & Product Catalog Management Module

**Port:** 8082  
**Database:** supplier_catalog_db

#### 4.2.1 Features
- Register and manage suppliers
- Product catalog management with image upload
- Define lead times, pricing, and availability
- Supplier dashboard with analytics
- Retailer management

#### 4.2.2 Entities

**Supplier**
- id (Long, Primary Key)
- supplierId (String, Unique)
- name (String, Not Null)
- leadTime (Integer)
- contactEmail (String)
- contactPhone (String)
- productListJson (Text)
- products (One-to-Many relationship)

**Product**
- id (Long, Primary Key)
- productId (String, Unique)
- name (String, Not Null)
- category (String)
- unitPrice (Double, Not Null)
- availabilityStatus (String: AVAILABLE, OUT_OF_STOCK, DISCONTINUED)
- image (Text, Base64 or URL)
- supplier (Many-to-One relationship)
- retailer (Many-to-One relationship)

**Retailer**
- id (Long, Primary Key)
- retailerId (String, Unique)
- name (String)
- contactEmail (String)
- contactPhone (String)
- products (One-to-Many relationship)

#### 4.2.3 Key APIs

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | /api/suppliers | Create supplier | Admin/Supplier |
| GET | /api/suppliers | Get all suppliers | Authenticated |
| GET | /api/suppliers/{id} | Get supplier by ID | Authenticated |
| PUT | /api/suppliers/{id} | Update supplier | Supplier |
| DELETE | /api/suppliers/{id} | Delete supplier | Admin |
| POST | /api/products | Create product | Supplier |
| GET | /api/products | Get all products | Public |
| GET | /api/products/{id} | Get product by ID | Public |
| PUT | /api/products/{id} | Update product | Supplier |
| DELETE | /api/products/{id} | Delete product | Supplier |
| POST | /api/upload | Upload product image | Supplier |

---

### 4.3 Order Placement & Purchase Order Management Module

**Port:** 8083  
**Database:** order_management_db

#### 4.3.1 Features
- Place purchase orders from retailers to suppliers
- Track order fulfillment status
- Manage partial shipments and backorders
- Order approval workflow
- Integration with inventory service

#### 4.3.2 Entities

**Order**
- id (Long, Primary Key)
- name (String, Product name)
- description (String)
- price (BigDecimal, Not Null)
- category (String, Not Null)
- supplierId (Long, Not Null)
- customerId (Long, Not Null)
- createdDate (LocalDateTime)
- updatedDate (LocalDateTime)

**PurchaseOrder**
- id (Long, Primary Key)
- productName (String, Not Null)
- productID (String)
- quantity (Integer, Not Null, Positive)
- supplierID (String, Not Null)
- retailerID (String, Not Null)
- status (Enum: REQUESTED, APPROVED, REJECTED, COMPLETED)
- requestedDeliveryDate (LocalDateTime)
- createdAt (LocalDateTime)
- updatedAt (LocalDateTime)

**HomePage**
- id (Long, Primary Key)
- productId (String)
- productName (String)
- category (String)
- price (BigDecimal)
- imageUrl (String)
- supplierId (String)
- supplierName (String)

#### 4.3.3 Key APIs

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | /api/orders | Create order | Retailer |
| GET | /api/orders | Get all orders | Authenticated |
| GET | /api/orders/{id} | Get order by ID | Authenticated |
| PUT | /api/orders/{id} | Update order | Retailer |
| DELETE | /api/orders/{id} | Delete order | Admin |
| POST | /api/purchase-orders | Create purchase order | Retailer |
| GET | /api/purchase-orders | Get all POs | Authenticated |
| GET | /api/purchase-orders/supplier/{id} | Get POs by supplier | Supplier |
| GET | /api/purchase-orders/retailer/{id} | Get POs by retailer | Retailer |
| PUT | /api/purchase-orders/{id}/status | Update PO status | Supplier |

---

### 4.4 Inventory Tracking & Replenishment Module

**Port:** 8084  
**Database:** inventory_db

#### 4.4.1 Features
- Monitor stock levels across warehouses
- Trigger automatic replenishment based on thresholds
- Real-time inventory updates
- Multi-warehouse support
- Integration with order and supplier services

#### 4.4.2 Entities

**InventoryItem**
- id (UUID, Primary Key)
- itemID (String, Unique, Not Null)
- productID (String, Not Null)
- productName (String, Not Null)
- supplierID (String)
- retailerID (String)
- warehouseID (String)
- category (String)
- quantityAvailable (Integer, Not Null, Default: 0)
- unitPrice (BigDecimal, Not Null)
- availabilityStatus (Enum: AVAILABLE, LOW_STOCK, OUT_OF_STOCK, DISCONTINUED)
- reorderLevel (Integer)
- lastUpdated (LocalDate)
- createdAt (Instant)
- updatedAt (Instant)
- version (Long, for optimistic locking)

#### 4.4.3 Key APIs

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | /api/inventory | Create inventory item | Supplier/Admin |
| GET | /api/inventory | Get all inventory | Authenticated |
| GET | /api/inventory/{id} | Get inventory by ID | Authenticated |
| PUT | /api/inventory/{id} | Update inventory | Supplier |
| DELETE | /api/inventory/{id} | Delete inventory | Admin |
| POST | /api/inventory/{id}/adjust | Adjust stock quantity | Supplier |
| GET | /api/inventory/low-stock | Get low stock items | Authenticated |
| GET | /api/inventory/supplier/{id} | Get inventory by supplier | Supplier |
| GET | /api/inventory/retailer/{id} | Get inventory by retailer | Retailer |

---

### 4.5 Shipment Scheduling & Delivery Tracking Module

**Port:** 8085  
**Database:** shipment_db

#### 4.5.1 Features
- Schedule shipments and assign carriers
- Track delivery status and estimated arrival
- Real-time shipment updates
- Delivery address management
- Special instructions handling

#### 4.5.2 Entities

**Shipment**
- id (Long, Primary Key)
- shipmentID (String, Unique, Not Null)
- orderID (String, Not Null)
- supplierID (String, Not Null)
- carrierName (String, Not Null)
- trackingNumber (String)
- dispatchDate (String, Not Null)
- estimatedArrival (String)
- actualDelivery (String)
- deliveryStatus (Enum: PENDING, DISPATCHED, IN_TRANSIT, DELIVERED, DELAYED, CANCELLED)
- buyerCompany (String, Not Null)
- contactPerson (String, Not Null)
- contactPhone (String, Not Null)
- deliveryAddress (String, Not Null, Max 500)
- specialInstructions (String, Max 1000)

#### 4.5.3 Key APIs

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | /api/shipments | Create shipment | Supplier |
| GET | /api/shipments | Get all shipments | Authenticated |
| GET | /api/shipments/{id} | Get shipment by ID | Authenticated |
| PUT | /api/shipments/{id} | Update shipment | Supplier |
| DELETE | /api/shipments/{id} | Delete shipment | Admin |
| PUT | /api/shipments/{id}/status | Update delivery status | Supplier/Carrier |
| GET | /api/shipments/order/{orderId} | Get shipments by order | Authenticated |
| GET | /api/shipments/supplier/{id} | Get shipments by supplier | Supplier |
| GET | /api/shipments/track/{trackingNumber} | Track shipment | Public |

---

### 4.6 Analytics & Dashboard Module

#### 4.6.1 Features
- Real-time analytics dashboards for Admin, Supplier, and Retailer
- Demand forecasting based on historical data
- Supplier performance metrics
- Order and shipment analytics
- Inventory trends and alerts

#### 4.6.2 Dashboard Components

**Admin Dashboard**
- Total users, suppliers, retailers
- Order statistics (pending, completed, cancelled)
- Revenue analytics
- Inventory overview
- Shipment status summary
- User management interface

**Supplier Dashboard**
- Product catalog management
- Purchase order tracking
- Inventory management
- Shipment scheduling
- Performance metrics
- Revenue analytics

**Retailer Dashboard**
- Product browsing and cart
- Purchase order placement
- Order tracking
- Inventory visibility
- Shipment tracking
- Analytics and reports

---

## 5. Deployment Strategy

### 5.1 Local Development Environment

**Prerequisites:**
- JDK 17
- Maven 3.6+
- MySQL 8.0
- Node.js 18+
- npm/yarn

**Startup Sequence:**
1. Start MySQL server
2. Start Service Registry (Eureka) - Port 8761
3. Start Config Server (if used) - Port 8888
4. Start Microservices (8081-8085)
5. Start API Gateway - Port 8080
6. Start Frontend - Port 5173 (Vite dev server)

### 5.2 Staging and Production Environments

**Deployment Options:**
- **Containerization:** Docker containers for each microservice
- **Orchestration:** Kubernetes for container management
- **Cloud Deployment:** AWS/Azure/GCP
- **Load Balancing:** Nginx or cloud load balancers
- **Database:** Managed MySQL (RDS/Azure Database)
- **Monitoring:** Prometheus + Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)

---

## 6. Database Design

### 6.1 Database Strategy

Each microservice has its own database following the **Database per Service** pattern:

- **isccs_user_db** - User Management Service
- **supplier_catalog_db** - Supplier & Catalog Service
- **order_management_db** - Order Management Service
- **inventory_db** - Inventory Service
- **shipment_db** - Shipment Service

### 6.2 Relationships

```
User → (creates) → PurchaseOrder
Supplier → (has many) → Product
Product → (tracked in) → InventoryItem
PurchaseOrder → (generates) → Shipment
Retailer → (places) → PurchaseOrder
```

### 6.3 Data Consistency

- **Eventual Consistency** between microservices
- **Optimistic Locking** for inventory updates (version field)
- **Distributed Transactions** avoided; use Saga pattern if needed

---

## 7. User Interface Design

### 7.1 Frontend Structure

```
src/
├── components/
│   ├── LandingComponents/
│   │   ├── LandingPage.jsx
│   │   ├── Login.jsx
│   │   ├── Registration.jsx
│   │   ├── ForgotPassword.jsx
│   │   └── Header.jsx
│   ├── AdminDashboard/
│   │   ├── HomePage.jsx
│   │   ├── ManageUsers.jsx
│   │   ├── Suppliers.jsx
│   │   ├── Retailer.jsx
│   │   ├── OrdersPage.jsx
│   │   ├── InventoryPage.jsx
│   │   ├── ShipmentsPage.jsx
│   │   └── AnalyticsPage.jsx
│   ├── SupplierDashboard/
│   │   ├── Home.jsx
│   │   ├── Catalog.jsx
│   │   ├── Orders.jsx
│   │   ├── PurchaseOrders.jsx
│   │   ├── Inventory.jsx
│   │   ├── Shipments.jsx
│   │   └── Analytics.jsx
│   └── RetailerDashboard/
│       ├── Dashboard.jsx
│       ├── Cart.jsx
│       ├── Orders.jsx
│       ├── POOrders.jsx
│       ├── Inventory.jsx
│       ├── Shipment.jsx
│       └── Analytics.jsx
├── services/
│   ├── authService.js
│   ├── supplierService.js
│   ├── orderService.js
│   ├── inventoryService.js
│   └── shipmentService.js
└── utils/
    ├── axiosConfig.js
    └── constants.js
```

### 7.2 Key UI Features

**Landing Page:**
- Hero section with system overview
- Features showcase
- Contact form
- Login/Registration links

**Authentication:**
- Email/password login
- OTP-based registration
- Password strength validation
- Forgot password flow

**Admin Portal:**
- User approval dashboard
- Supplier and retailer management
- System-wide analytics
- Order and shipment monitoring

**Supplier Portal:**
- Product catalog CRUD
- Purchase order management
- Inventory tracking
- Shipment scheduling
- Performance analytics

**Retailer Portal:**
- Product browsing with filters
- Shopping cart functionality
- Purchase order placement
- Order tracking
- Inventory visibility

---

## 8. Non-Functional Requirements

### 8.1 Performance

- **Response Time:** < 2 seconds for 95% of API requests
- **Throughput:** Handle 10,000 order transactions per day
- **Concurrent Users:** Support 1,000+ concurrent users
- **Database Queries:** Optimized with indexes and caching

### 8.2 Usability

- **Responsive Design:** Mobile, tablet, and desktop support
- **Role-Based UI:** Customized dashboards per user role
- **Intuitive Navigation:** Clear menu structure and breadcrumbs
- **Inline Help:** Tooltips and help text for complex workflows
- **Accessibility:** WCAG 2.1 Level AA compliance

### 8.3 Security

- **Authentication:** JWT tokens with configurable expiry (24 hours default)
- **Password Encryption:** BCrypt with auto-generated salt
- **OTP Security:** SHA-256 hashing with random salt
- **API Security:** CORS configuration, rate limiting
- **Data Encryption:** HTTPS/TLS for all communications
- **Authorization:** Role-based access control (@PreAuthorize)
- **Compliance:** ISO 28000, GDPR, data protection standards

### 8.4 Scalability

- **Horizontal Scaling:** Microservices can scale independently
- **Load Balancing:** Distribute traffic across service instances
- **Database Scaling:** Read replicas, connection pooling
- **Caching:** Redis for frequently accessed data
- **Multi-Region:** Support for distributed deployments

### 8.5 Reliability

- **High Availability:** 99.9% uptime SLA
- **Fault Tolerance:** Circuit breakers (Resilience4j)
- **Data Backup:** Daily automated backups
- **Disaster Recovery:** RTO < 4 hours, RPO < 1 hour
- **Health Checks:** Actuator endpoints for monitoring

### 8.6 Maintainability

- **Code Quality:** SonarQube analysis
- **Documentation:** Swagger/OpenAPI for APIs
- **Logging:** Centralized logging with correlation IDs
- **Monitoring:** Application metrics and alerts
- **Version Control:** Git with feature branch workflow

---

## 9. Security Implementation

### 9.1 Authentication Flow

1. User submits credentials to `/api/auth/signin`
2. User Management Service validates credentials
3. JWT token generated with user details and role
4. Token returned to client (valid for 24 hours)
5. Client includes token in Authorization header for subsequent requests
6. API Gateway validates token before routing

### 9.2 Authorization Matrix

| Role | User Mgmt | Suppliers | Products | Orders | Inventory | Shipments |
|------|-----------|-----------|----------|--------|-----------|-----------|
| ADMIN | Full | Full | Full | Full | Full | Full |
| SUPPLIER | Profile | Own | Own | View | Own | Own |
| RETAILER | Profile | View | View | Own | View | View |

### 9.3 OTP Verification Flow

1. User requests OTP via `/api/otp/send`
2. System generates 6-digit OTP
3. OTP hashed with SHA-256 and random salt
4. OTP displayed in console (dev) or sent via email/SMS (prod)
5. User submits OTP via `/api/otp/verify`
6. System validates OTP (timing-safe comparison)
7. Verification ID returned for registration

---

## 10. API Gateway Configuration

### 10.1 Routes

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://USER-SERVICE
          predicates:
            - Path=/api/auth/**, /api/user/**, /api/otp/**
        
        - id: supplier-service
          uri: lb://SUPPLIER-SERVICE
          predicates:
            - Path=/api/suppliers/**, /api/products/**
        
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/orders/**, /api/purchase-orders/**
        
        - id: inventory-service
          uri: lb://INVENTORY-SERVICE
          predicates:
            - Path=/api/inventory/**
        
        - id: shipment-service
          uri: lb://SHIPMENT-SERVICE
          predicates:
            - Path=/api/shipments/**
```

### 10.2 JWT Validation

- API Gateway intercepts all requests
- Extracts JWT from Authorization header
- Validates token signature and expiry
- Extracts user role and adds to request headers
- Routes to appropriate microservice

---

## 11. Inter-Service Communication

### 11.1 Communication Pattern

**Synchronous REST calls** using:
- **WebClient** (reactive, non-blocking)
- **RestTemplate** (traditional, blocking)

### 11.2 Service Dependencies

```
Order Service → Inventory Service (check stock)
Order Service → Supplier Service (get product details)
Shipment Service → Order Service (get order details)
Shipment Service → Supplier Service (get supplier info)
Inventory Service → Supplier Service (get product catalog)
```

### 11.3 Resilience Patterns

- **Circuit Breaker:** Prevent cascading failures
- **Retry:** Automatic retry with exponential backoff
- **Timeout:** Request timeout configuration
- **Fallback:** Default responses when service unavailable

---

## 12. Assumptions and Constraints

### 12.1 Assumptions

- Suppliers will update product availability via portal or API
- Retailers will sync order data in real-time
- OTP delivery via console in development (email/SMS in production)
- Users have stable internet connection
- MySQL database is properly configured and accessible
- Service Registry (Eureka) is always available

### 12.2 Constraints

- Initial rollout for domestic supply chain operations only
- Single currency support (USD/INR)
- English language only (internationalization future scope)
- Maximum file upload size: 10MB for product images
- OTP validity: 10 minutes
- JWT token validity: 24 hours
- Maximum concurrent API requests per user: 100/minute

### 12.3 Technical Constraints

- Java 17 required
- MySQL 8.0+ required
- Minimum 8GB RAM for local development
- Node.js 18+ for frontend development
- Browser support: Chrome, Firefox, Safari, Edge (latest 2 versions)

---

## 13. Future Enhancements

### 13.1 Planned Features

- **Email/SMS Integration:** Real OTP delivery via email and SMS
- **Demand Forecasting:** ML-based demand prediction
- **Multi-Currency Support:** International transactions
- **Multi-Language Support:** i18n implementation
- **Mobile Apps:** Native iOS and Android applications
- **Blockchain Integration:** Supply chain transparency
- **IoT Integration:** Real-time warehouse sensors
- **Advanced Analytics:** Predictive analytics and AI insights

### 13.2 Technical Improvements

- **Event-Driven Architecture:** Kafka/RabbitMQ for async communication
- **GraphQL API:** Alternative to REST for flexible queries
- **Caching Layer:** Redis for performance optimization
- **API Rate Limiting:** Advanced throttling mechanisms
- **Audit Logging:** Complete audit trail for compliance
- **Two-Factor Authentication:** Enhanced security
- **Refresh Tokens:** Improved token management
- **Docker Compose:** Simplified local deployment
- **CI/CD Pipeline:** Automated testing and deployment

---

## 14. Testing Strategy

### 14.1 Unit Testing

- JUnit 5 for Java backend
- Jest for React frontend
- Minimum 80% code coverage

### 14.2 Integration Testing

- Spring Boot Test for API testing
- TestContainers for database testing
- Postman/Newman for API automation

### 14.3 End-to-End Testing

- Selenium/Cypress for UI testing
- Complete user journey validation

### 14.4 Performance Testing

- JMeter for load testing
- Gatling for stress testing
- Target: 10,000 requests/day

---

## 15. Monitoring and Logging

### 15.1 Application Monitoring

- **Spring Boot Actuator:** Health checks, metrics
- **Prometheus:** Metrics collection
- **Grafana:** Visualization dashboards

### 15.2 Logging Strategy

- **SLF4J + Logback:** Application logging
- **Correlation IDs:** Request tracing across services
- **Log Levels:** DEBUG (dev), INFO (prod)
- **Centralized Logging:** ELK Stack (future)

### 15.3 Key Metrics

- Request count and latency
- Error rates by service
- Database connection pool usage
- JVM memory and CPU usage
- Active user sessions

---

## 16. Appendix

### 16.1 Technology Versions

| Technology | Version |
|------------|---------|
| Java | 17 |
| Spring Boot | 3.5.10 |
| Spring Cloud | 2025.0.1 |
| React | 19.2.0 |
| Vite | 7.2.2 |
| MySQL | 8.0 |
| Maven | 3.6+ |
| Node.js | 18+ |

### 16.2 Port Configuration

| Service | Port |
|---------|------|
| Service Registry (Eureka) | 8761 |
| Config Server | 8888 |
| API Gateway | 8080 |
| User Management Service | 8081 |
| Supplier & Catalog Service | 8082 |
| Order Management Service | 8083 |
| Inventory Service | 8084 |
| Shipment Service | 8085 |
| Frontend (Dev) | 5173 |

### 16.3 Database Naming Convention

- **Tables:** snake_case (e.g., inventory_item, purchase_orders)
- **Columns:** snake_case (e.g., product_id, created_at)
- **Indexes:** idx_tablename_columnname
- **Foreign Keys:** fk_tablename_columnname

### 16.4 API Naming Convention

- **Base URL:** http://localhost:8080/api
- **Resource Names:** Plural nouns (e.g., /suppliers, /products)
- **HTTP Methods:** GET (read), POST (create), PUT (update), DELETE (delete)
- **Response Format:** JSON
- **Error Format:** { "message": "error description", "status": 400 }

---

**Document Version:** 1.0  
**Last Updated:** January 2025  
**Prepared By:** ISCCS Development Team  
**Status:** Active Development
