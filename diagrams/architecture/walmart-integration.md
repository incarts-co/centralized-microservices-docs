# Walmart Integration Architecture

## High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App]
        MOBILE[Mobile App]
        ADMIN[Admin Portal]
    end

    subgraph "API Gateway Layer"
        GATEWAY[API Gateway<br/>Kong/NGINX]
    end

    subgraph "InCarts Platform"
        AUTH[Auth Service]
        PRODUCT[Product Service]
        ORDER[Order Service]
        USER[User Service]
    end

    subgraph "Walmart Integration Service"
        API[API Server<br/>Express.js]
        WORKER[Background Workers<br/>Bull Queue]
        CACHE[Redis Cache<br/>Token & Response Cache]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL<br/>Product Cache & Sync State)]
        MQ[RabbitMQ<br/>Job Queue]
    end

    subgraph "External Services"
        WALMART[Walmart Partner API<br/>OAuth 2.0]
    end

    subgraph "Monitoring"
        METRICS[Prometheus<br/>Metrics]
        LOGS[CloudWatch<br/>Logs]
        ALERTS[PagerDuty<br/>Alerts]
    end

    WEB --> GATEWAY
    MOBILE --> GATEWAY
    ADMIN --> GATEWAY

    GATEWAY --> API
    API --> AUTH
    API --> PRODUCT
    API --> ORDER

    API --> CACHE
    API --> DB
    API --> MQ
    API --> WALMART

    WORKER --> MQ
    WORKER --> DB
    WORKER --> WALMART
    WORKER --> CACHE

    API --> METRICS
    API --> LOGS
    WORKER --> LOGS

    METRICS --> ALERTS
    LOGS --> ALERTS

    style WALMART fill:#f9f,stroke:#333,stroke-width:4px
    style API fill:#bbf,stroke:#333,stroke-width:2px
    style WORKER fill:#bbf,stroke:#333,stroke-width:2px
```

## Component Architecture

```mermaid
graph LR
    subgraph "Walmart Integration Service"
        subgraph "API Layer"
            ROUTES[Routes<br/>Product, Sync, Health]
            MIDDLEWARE[Middleware<br/>Auth, Rate Limit, Logging]
            CONTROLLERS[Controllers<br/>Business Logic]
        end

        subgraph "Service Layer"
            WALMART_CLIENT[Walmart API Client<br/>OAuth, Retry Logic]
            PRODUCT_SVC[Product Service<br/>Search, Details]
            SYNC_SVC[Sync Service<br/>Inventory, Price]
            CACHE_SVC[Cache Service<br/>Redis Operations]
        end

        subgraph "Data Access Layer"
            REPO[Repositories<br/>Product, Sync Jobs]
            MODELS[Data Models<br/>TypeORM Entities]
        end

        subgraph "Background Jobs"
            SYNC_WORKER[Inventory Sync Worker]
            PRICE_WORKER[Price Update Worker]
            ORDER_WORKER[Order Status Worker]
        end

        ROUTES --> MIDDLEWARE
        MIDDLEWARE --> CONTROLLERS
        CONTROLLERS --> PRODUCT_SVC
        CONTROLLERS --> SYNC_SVC
        PRODUCT_SVC --> WALMART_CLIENT
        SYNC_SVC --> WALMART_CLIENT
        PRODUCT_SVC --> CACHE_SVC
        PRODUCT_SVC --> REPO
        SYNC_SVC --> REPO
        REPO --> MODELS

        SYNC_WORKER --> SYNC_SVC
        PRICE_WORKER --> SYNC_SVC
        ORDER_WORKER --> WALMART_CLIENT
    end

    EXT_WALMART[Walmart API]
    DB[(PostgreSQL)]
    REDIS[(Redis)]
    QUEUE[RabbitMQ]

    WALMART_CLIENT --> EXT_WALMART
    CACHE_SVC --> REDIS
    MODELS --> DB
    SYNC_WORKER --> QUEUE
    PRICE_WORKER --> QUEUE
    ORDER_WORKER --> QUEUE
```

## Data Flow Architecture

```mermaid
flowchart TD
    START[Client Request] --> GATEWAY[API Gateway]
    GATEWAY --> AUTH_CHECK{Authenticated?}

    AUTH_CHECK -->|No| REJECT[401 Unauthorized]
    AUTH_CHECK -->|Yes| RATE_LIMIT{Rate Limit OK?}

    RATE_LIMIT -->|No| TOO_MANY[429 Too Many Requests]
    RATE_LIMIT -->|Yes| CACHE_CHECK{In Cache?}

    CACHE_CHECK -->|Yes| CACHE_HIT[Return from Cache]
    CACHE_CHECK -->|No| WALMART_API[Call Walmart API]

    WALMART_API --> OAUTH{Valid Token?}
    OAUTH -->|No| REFRESH[Refresh OAuth Token]
    REFRESH --> WALMART_API
    OAUTH -->|Yes| API_CALL[Execute API Call]

    API_CALL --> RESPONSE_CHECK{Success?}
    RESPONSE_CHECK -->|No| ERROR_HANDLER[Error Handler]
    RESPONSE_CHECK -->|Yes| TRANSFORM[Transform Data]

    TRANSFORM --> SAVE_DB[Save to Database]
    SAVE_DB --> SAVE_CACHE[Update Cache]
    SAVE_CACHE --> RETURN[Return to Client]

    ERROR_HANDLER --> RETRY{Retryable?}
    RETRY -->|Yes| BACKOFF[Exponential Backoff]
    BACKOFF --> API_CALL
    RETRY -->|No| LOG_ERROR[Log Error]
    LOG_ERROR --> RETURN_ERROR[Return Error Response]

    CACHE_HIT --> RETURN
    RETURN_ERROR --> END[End]
    RETURN --> END
    REJECT --> END
    TOO_MANY --> END
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "VPC"
            subgraph "Public Subnet"
                ALB[Application Load Balancer]
            end

            subgraph "Private Subnet - App"
                API1[API Server Pod 1]
                API2[API Server Pod 2]
                API3[API Server Pod 3]
                WORKER1[Worker Pod 1]
                WORKER2[Worker Pod 2]
            end

            subgraph "Private Subnet - Data"
                RDS[(RDS PostgreSQL<br/>Multi-AZ)]
                ELASTICACHE[ElastiCache Redis<br/>Cluster Mode]
                MQ_CLUSTER[Amazon MQ<br/>RabbitMQ]
            end
        end

        subgraph "Monitoring & Logging"
            CW[CloudWatch Logs]
            PROM[Prometheus]
            GRAFANA[Grafana]
        end

        subgraph "Security"
            SECRETS[AWS Secrets Manager<br/>API Keys, DB Credentials]
            WAF[AWS WAF<br/>Rate Limiting, DDoS]
        end
    end

    subgraph "External"
        WALMART_EXT[Walmart API<br/>External]
    end

    INTERNET[Internet] --> WAF
    WAF --> ALB
    ALB --> API1
    ALB --> API2
    ALB --> API3

    API1 --> RDS
    API2 --> RDS
    API3 --> RDS

    API1 --> ELASTICACHE
    API2 --> ELASTICACHE
    API3 --> ELASTICACHE

    API1 --> MQ_CLUSTER
    API2 --> MQ_CLUSTER
    API3 --> MQ_CLUSTER

    WORKER1 --> MQ_CLUSTER
    WORKER2 --> MQ_CLUSTER
    WORKER1 --> RDS
    WORKER2 --> RDS

    API1 --> WALMART_EXT
    API2 --> WALMART_EXT
    API3 --> WALMART_EXT
    WORKER1 --> WALMART_EXT
    WORKER2 --> WALMART_EXT

    API1 --> CW
    API2 --> CW
    API3 --> CW
    WORKER1 --> CW
    WORKER2 --> CW

    API1 --> PROM
    API2 --> PROM
    API3 --> PROM

    PROM --> GRAFANA

    API1 --> SECRETS
    API2 --> SECRETS
    API3 --> SECRETS
    WORKER1 --> SECRETS
    WORKER2 --> SECRETS

    style WALMART_EXT fill:#f9f,stroke:#333,stroke-width:4px
    style API1 fill:#bbf,stroke:#333,stroke-width:2px
    style API2 fill:#bbf,stroke:#333,stroke-width:2px
    style API3 fill:#bbf,stroke:#333,stroke-width:2px
    style WORKER1 fill:#bfb,stroke:#333,stroke-width:2px
    style WORKER2 fill:#bfb,stroke:#333,stroke-width:2px
```

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Runtime** | Node.js 22.x | Application runtime |
| **Framework** | Express.js | Web framework |
| **Language** | TypeScript | Type-safe development |
| **Database** | PostgreSQL 14 | Persistent storage |
| **Cache** | Redis 7.x | Token & response caching |
| **Message Queue** | RabbitMQ 3.x | Background job processing |
| **API Client** | Axios | HTTP client for Walmart API |
| **ORM** | TypeORM | Database abstraction |
| **Job Queue** | Bull | Job queue management |
| **Monitoring** | Prometheus + Grafana | Metrics & visualization |
| **Logging** | Winston + CloudWatch | Structured logging |
| **Container** | Docker | Containerization |
| **Orchestration** | Kubernetes (EKS) | Container orchestration |

## Scalability Considerations

### Horizontal Scaling
- API servers: Scale based on CPU/memory (2-10 pods)
- Workers: Scale based on queue depth (1-5 workers per job type)

### Vertical Scaling
- Database: RDS instance size based on storage/IOPS needs
- Redis: ElastiCache cluster mode for high availability

### Caching Strategy
- **OAuth Tokens**: 1-hour TTL (refreshed 5 min before expiry)
- **Product Data**: 5-minute TTL (configurable per endpoint)
- **Search Results**: 1-minute TTL (due to frequent price changes)

### Rate Limiting
- **Walmart API**: 1000 req/min (enforced at client level)
- **Internal API**: 5000 req/min per client (enforced at gateway)
- **Background Jobs**: Throttled to respect Walmart API limits

## Security Architecture

```mermaid
graph TD
    CLIENT[Client] --> WAF[AWS WAF<br/>DDoS Protection]
    WAF --> TLS[TLS 1.3 Termination]
    TLS --> AUTH[JWT Validation]
    AUTH --> AUTHZ[RBAC Authorization]
    AUTHZ --> RATE[Rate Limiting]
    RATE --> API[API Logic]

    API --> SECRET[AWS Secrets Manager]
    API --> ENCRYPT[Encrypt Sensitive Data]
    API --> AUDIT[Audit Logging]

    SECRET --> WALMART[Walmart API<br/>OAuth 2.0]

    style SECRET fill:#fbb,stroke:#333,stroke-width:2px
    style ENCRYPT fill:#fbb,stroke:#333,stroke-width:2px
```

### Security Measures
- **In Transit**: TLS 1.3 for all connections
- **At Rest**: AES-256 encryption for database
- **Secrets**: AWS Secrets Manager with auto-rotation
- **Authentication**: JWT tokens from Auth Service
- **Authorization**: Role-based access control (RBAC)
- **Audit**: All API calls logged with user context
- **Walmart API**: OAuth 2.0 with token refresh
