# Architecture Overview

InCarts uses a microservices architecture to provide a scalable, maintainable e-commerce platform that integrates with multiple retailers.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application<br/>Next.js]
        MOBILE[Mobile Apps<br/>iOS/Android]
        ADMIN[Admin Portal]
    end

    subgraph "API Gateway Layer"
        GATEWAY[API Gateway<br/>Kong/NGINX]
        AUTH[Authentication Service<br/>JWT/OAuth2]
    end

    subgraph "Core Services"
        USER[User Service<br/>User Management]
        PRODUCT[Product Service<br/>Catalog Management]
        ORDER[Order Service<br/>Order Processing]
        CART[Cart Service<br/>Shopping Cart]
    end

    subgraph "Integration Services"
        WALMART[Walmart Integration<br/>Product Search & Orders]
        TARGET[Target Integration<br/>Product Search & Orders]
        INSTACART[Instacart Integration<br/>Product Search & Orders]
    end

    subgraph "Support Services"
        NOTIFICATION[Notification Service<br/>Email/SMS/Push]
        ANALYTICS[Analytics Service<br/>Event Tracking]
        SEARCH[Search Service<br/>Elasticsearch]
    end

    subgraph "Data Layer"
        POSTGRES[(PostgreSQL<br/>Relational Data)]
        REDIS[(Redis<br/>Cache & Sessions)]
        MONGO[(MongoDB<br/>Document Store)]
        S3[(S3<br/>File Storage)]
    end

    subgraph "Message Queue"
        RABBITMQ[RabbitMQ<br/>Event Bus]
    end

    WEB --> GATEWAY
    MOBILE --> GATEWAY
    ADMIN --> GATEWAY

    GATEWAY --> AUTH
    GATEWAY --> USER
    GATEWAY --> PRODUCT
    GATEWAY --> ORDER
    GATEWAY --> CART

    PRODUCT --> WALMART
    PRODUCT --> TARGET
    PRODUCT --> INSTACART

    ORDER --> WALMART
    ORDER --> TARGET
    ORDER --> INSTACART

    USER --> POSTGRES
    PRODUCT --> POSTGRES
    ORDER --> POSTGRES
    CART --> REDIS

    WALMART --> POSTGRES
    TARGET --> POSTGRES
    INSTACART --> POSTGRES

    WALMART --> REDIS
    TARGET --> REDIS
    INSTACART --> REDIS

    NOTIFICATION --> RABBITMQ
    ANALYTICS --> RABBITMQ

    SEARCH --> MONGO

    style GATEWAY fill:#bbf,stroke:#333,stroke-width:2px
    style WALMART fill:#f9f,stroke:#333,stroke-width:2px
    style TARGET fill:#f9f,stroke:#333,stroke-width:2px
    style INSTACART fill:#f9f,stroke:#333,stroke-width:2px
```

## Design Principles

### 1. Microservices Architecture

Each service is:
- **Independent**: Can be deployed, scaled, and updated independently
- **Single Responsibility**: Focused on a specific business capability
- **Loosely Coupled**: Minimal dependencies on other services
- **Technology Agnostic**: Can use the best technology for its needs

### 2. API-First Design

- All services expose well-defined REST APIs
- OpenAPI/Swagger specifications for all endpoints
- Versioned APIs for backward compatibility
- Consistent error handling and response formats

### 3. Event-Driven Architecture

- Services communicate via events when appropriate
- RabbitMQ for asynchronous messaging
- Event sourcing for critical business events
- CQRS pattern for read/write separation where needed

### 4. Cloud-Native

- Containerized with Docker
- Orchestrated with Kubernetes
- Auto-scaling based on demand
- Multi-region deployment for high availability

## Service Categories

### Core Services

Business-critical services that handle core platform functionality:

- **User Service**: Authentication, authorization, user profiles
- **Product Service**: Product catalog, search, recommendations
- **Order Service**: Order placement, tracking, fulfillment
- **Cart Service**: Shopping cart management

### Integration Services

Services that connect to external e-commerce platforms:

- **Walmart Integration**: Walmart Partner API
- **Target Integration**: Target RedCard API
- **Instacart Integration**: Instacart Connect API

Each integration service provides a unified interface to InCarts core services, abstracting away differences in external APIs.

### Support Services

Services that provide supporting functionality:

- **Notification Service**: Email, SMS, push notifications
- **Analytics Service**: Event tracking, metrics, reporting
- **Search Service**: Full-text search powered by Elasticsearch

## Communication Patterns

### Synchronous Communication (REST)

Used for:
- Request-response interactions
- Real-time data retrieval
- Direct service-to-service calls

```mermaid
sequenceDiagram
    Client->>API Gateway: GET /products
    API Gateway->>Product Service: Forward request
    Product Service->>Walmart Service: Search products
    Walmart Service-->>Product Service: Product results
    Product Service-->>API Gateway: Aggregated results
    API Gateway-->>Client: JSON response
```

### Asynchronous Communication (Events)

Used for:
- Background processing
- Event notifications
- Eventual consistency

```mermaid
sequenceDiagram
    Order Service->>RabbitMQ: OrderCreated event
    RabbitMQ->>Notification Service: Consume event
    RabbitMQ->>Analytics Service: Consume event
    Notification Service->>User: Send email
    Analytics Service->>Database: Record event
```

## Data Management

### Database Per Service

Each service owns its data:
- Services cannot directly access other services' databases
- Data sharing happens through APIs or events
- Ensures loose coupling and service independence

### Caching Strategy

- **Redis**: Session storage, API response caching
- **CDN**: Static asset caching (CloudFront)
- **In-Memory**: Hot data caching within services

### Data Consistency

- **Strong Consistency**: For critical operations (payments, orders)
- **Eventual Consistency**: For less critical data (analytics, recommendations)
- **Saga Pattern**: For distributed transactions

## Security Architecture

### Authentication & Authorization

```mermaid
graph LR
    A[Client] --> B[API Gateway]
    B --> C{JWT Valid?}
    C -->|Yes| D[Auth Service]
    C -->|No| E[401 Unauthorized]
    D --> F{Has Permission?}
    F -->|Yes| G[Forward to Service]
    F -->|No| H[403 Forbidden]
```

- **Authentication**: JWT tokens issued by Auth Service
- **Authorization**: Role-based access control (RBAC)
- **API Keys**: For machine-to-machine communication
- **OAuth 2.0**: For external service authentication

### Security Layers

1. **Network Security**: VPC, security groups, NACLs
2. **Transport Security**: TLS 1.3 for all communications
3. **Application Security**: Input validation, SQL injection prevention
4. **Data Security**: Encryption at rest (AES-256), encryption in transit
5. **Secrets Management**: AWS Secrets Manager, key rotation

## Deployment Architecture

### Infrastructure

- **Cloud Provider**: AWS
- **Regions**: US-East-1 (primary), US-West-2 (DR)
- **Container Orchestration**: Kubernetes (EKS)
- **Load Balancing**: Application Load Balancer (ALB)
- **CDN**: CloudFront

### Deployment Strategy

- **Blue-Green Deployments**: Zero-downtime deployments
- **Canary Releases**: Gradual rollout to production
- **Feature Flags**: Toggle features without redeployment
- **Rollback**: Automated rollback on failures

## Scalability

### Horizontal Scaling

- **Auto-scaling**: Based on CPU, memory, request rate
- **Service Replicas**: 2-10 pods per service
- **Database Read Replicas**: For read-heavy workloads

### Performance Optimization

- **Caching**: Multi-layer caching strategy
- **Connection Pooling**: Database connection reuse
- **Async Processing**: Background jobs for non-critical tasks
- **Rate Limiting**: Protect against abuse

## Monitoring & Observability

### Metrics

- **Prometheus**: Metrics collection
- **Grafana**: Visualization and dashboards
- **CloudWatch**: AWS service metrics

### Logging

- **Structured Logging**: JSON format for all logs
- **Centralized Logging**: CloudWatch Logs
- **Log Retention**: 30 days (errors), 7 days (info)

### Tracing

- **AWS X-Ray**: Distributed tracing
- **Request IDs**: Track requests across services
- **Performance Profiling**: Identify bottlenecks

### Alerting

- **PagerDuty**: On-call alerts
- **Slack**: Non-critical notifications
- **SNS**: AWS service alerts

## Technology Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | Next.js, React, TypeScript |
| **API Gateway** | Kong, NGINX |
| **Backend** | Node.js, Express, TypeScript |
| **Databases** | PostgreSQL, MongoDB, Redis |
| **Message Queue** | RabbitMQ |
| **Search** | Elasticsearch |
| **Monitoring** | Prometheus, Grafana, CloudWatch |
| **Container** | Docker, Kubernetes (EKS) |
| **Cloud** | AWS (EC2, RDS, ElastiCache, S3) |

## Best Practices

1. **API Versioning**: Always version your APIs (`/api/v1/...`)
2. **Circuit Breakers**: Prevent cascade failures
3. **Health Checks**: Implement `/health` endpoint for all services
4. **Graceful Degradation**: Fail gracefully when dependencies are down
5. **Idempotency**: Make operations idempotent where possible
6. **Rate Limiting**: Protect services from overload
7. **Documentation**: Keep OpenAPI specs in sync with code

## Related Documentation

- [Data Flow Architecture](data-flow.md)
- [Service Communication Patterns](service-communication.md)
- [Security Guidelines](../standards/security.md)
- [Deployment Guide](../guides/deployment.md)
