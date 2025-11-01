# Architect's Guide: Creating System Diagrams

> **For**: Architects, tech leads, and anyone documenting system design

## Why Create Diagrams?

- ✅ **Faster onboarding** - New team members understand the system visually
- ✅ **Better decisions** - See system-wide impact of changes
- ✅ **Clearer communication** - Pictures > 1000 words
- ✅ **Version controlled** - Track architecture evolution over time
- ✅ **No special tools needed** - Text-based diagrams using Mermaid

## What Diagrams to Create

| Diagram Type | Purpose | When to Use |
|--------------|---------|-------------|
| **Architecture** | Show system components and relationships | Every service |
| **Sequence** | Show API call flows and interactions | Complex flows, integrations |
| **Database/ER** | Show data models and relationships | Services with databases |
| **Infrastructure** | Show deployment topology | Production deployments |

---

## 1. Architecture Diagrams

### High-Level System Architecture

Shows how your service fits in the overall system:

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App]
        MOBILE[Mobile App]
    end

    subgraph "API Gateway"
        GATEWAY[Kong Gateway]
    end

    subgraph "Services"
        MY_SERVICE[My Service]
        OTHER_SERVICE[Other Service]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL)]
        CACHE[(Redis)]
    end

    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GATEWAY --> MY_SERVICE
    GATEWAY --> OTHER_SERVICE
    MY_SERVICE --> DB
    MY_SERVICE --> CACHE
    OTHER_SERVICE --> DB

    style MY_SERVICE fill:#bbf,stroke:#333,stroke-width:2px
```

**Code**:
````markdown
```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App]
        MOBILE[Mobile App]
    end

    subgraph "API Gateway"
        GATEWAY[Kong Gateway]
    end

    subgraph "Services"
        MY_SERVICE[My Service]
        OTHER_SERVICE[Other Service]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL)]
        CACHE[(Redis)]
    end

    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GATEWAY --> MY_SERVICE
    GATEWAY --> OTHER_SERVICE
    MY_SERVICE --> DB
    MY_SERVICE --> CACHE
    OTHER_SERVICE --> DB

    style MY_SERVICE fill:#bbf,stroke:#333,stroke-width:2px
```
````

### Component Architecture

Shows internal components of your service:

```mermaid
graph LR
    subgraph "My Service"
        API[API Layer<br/>Express Routes]
        LOGIC[Business Logic<br/>Service Layer]
        DATA[Data Access<br/>Repository Layer]
    end

    CLIENT[Client] --> API
    API --> LOGIC
    LOGIC --> DATA
    DATA --> DB[(Database)]

    LOGIC --> CACHE[(Cache)]
    LOGIC --> QUEUE[Message Queue]
```

---

## 2. Sequence Diagrams

### API Request Flow

Shows the step-by-step flow of an API call:

```mermaid
sequenceDiagram
    actor User
    participant App as Web App
    participant Gateway as API Gateway
    participant Service as My Service
    participant DB as Database

    User->>App: Click button
    App->>Gateway: POST /api/v1/items

    Gateway->>Gateway: Validate JWT

    Gateway->>Service: Forward request
    Service->>DB: INSERT item
    DB-->>Service: Return ID

    Service-->>Gateway: 201 Created
    Gateway-->>App: Response
    App-->>User: Show success
```

### Error Handling Flow

Shows what happens when things go wrong:

```mermaid
sequenceDiagram
    participant Client
    participant Service
    participant DB as Database
    participant Cache

    Client->>Service: GET /items/123

    Service->>Cache: Check cache
    Cache-->>Service: Cache miss

    Service->>DB: Query item
    DB-->>Service: Error: Connection timeout

    Service->>Service: Log error

    alt Retry Logic
        Service->>DB: Retry query (attempt 2)
        DB-->>Service: Success
        Service->>Cache: Store in cache
        Service-->>Client: 200 OK
    else Max Retries Exceeded
        Service-->>Client: 503 Service Unavailable
    end
```

### Integration Flow

Shows service-to-service communication:

```mermaid
sequenceDiagram
    participant Service A
    participant Service B
    participant External API

    Service A->>Service B: Request data
    Service B->>External API: Fetch external data

    alt Success
        External API-->>Service B: Data
        Service B->>Service B: Transform data
        Service B-->>Service A: Response
    else External API Error
        External API-->>Service B: 500 Error
        Service B->>Service B: Use cached data
        Service B-->>Service A: Cached response
    end
```

---

## 3. Database/ER Diagrams

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"

    USER {
        uuid id PK
        string email UK
        string name
        timestamp created_at
    }

    ORDER {
        uuid id PK
        uuid user_id FK
        string status
        decimal total
        timestamp created_at
    }

    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        integer quantity
        decimal price
    }

    PRODUCT {
        uuid id PK
        string sku UK
        string name
        decimal price
        integer stock
    }
```

### With Cardinality

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : "places"
    ORDER ||--|{ LINE_ITEM : "contains"
    PRODUCT ||--o{ LINE_ITEM : "in"
    CATEGORY ||--o{ PRODUCT : "contains"
```

**Relationship symbols**:
- `||--||` : One to one
- `||--o{` : One to many
- `}o--o{` : Many to many

---

## 4. Infrastructure Diagrams

### Cloud Run Deployment

```mermaid
graph TB
    USERS[Users] --> DNS[Cloud DNS]
    DNS --> LB[Cloud Load Balancer]

    subgraph "Google Cloud Platform"
        LB --> CR[Cloud Run<br/>My Service]

        CR --> FIRESTORE[(Firestore)]
        CR --> SECRET[Secret Manager]
        CR --> LOGS[Cloud Logging]

        CR --> EXTERNAL[External API]
    end

    style CR fill:#bbf,stroke:#333,stroke-width:2px
```

### Kubernetes Deployment

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        INGRESS[Ingress Controller]

        subgraph "Namespace: my-service"
            SVC[Service<br/>ClusterIP]
            POD1[Pod 1]
            POD2[Pod 2]
            POD3[Pod 3]
        end

        INGRESS --> SVC
        SVC --> POD1
        SVC --> POD2
        SVC --> POD3
    end

    POD1 --> DB[(External Database)]
    POD2 --> DB
    POD3 --> DB
```

### Multi-Tier Architecture

```mermaid
graph TB
    subgraph "Load Balancer Tier"
        ALB[Application Load Balancer]
    end

    subgraph "Application Tier"
        APP1[App Server 1]
        APP2[App Server 2]
        APP3[App Server 3]
    end

    subgraph "Data Tier"
        DB_PRIMARY[(Primary DB)]
        DB_REPLICA[(Replica DB)]
        CACHE[(Redis Cluster)]
    end

    ALB --> APP1
    ALB --> APP2
    ALB --> APP3

    APP1 --> DB_PRIMARY
    APP2 --> DB_PRIMARY
    APP3 --> DB_PRIMARY

    DB_PRIMARY -.Replication.-> DB_REPLICA

    APP1 --> CACHE
    APP2 --> CACHE
    APP3 --> CACHE
```

---

## Quick Reference: Mermaid Syntax

### Graph Directions

```mermaid
graph TB    # Top to Bottom
graph BT    # Bottom to Top
graph LR    # Left to Right
graph RL    # Right to Left
```

### Node Shapes

```mermaid
graph LR
    A[Rectangle]
    B(Rounded)
    C([Stadium])
    D[[Subroutine]]
    E[(Database)]
    F((Circle))
    G>Flag]
    H{Diamond}
    I{{Hexagon}}
```

### Arrow Types

```mermaid
graph LR
    A --> B        # Solid arrow
    C -.-> D       # Dotted arrow
    E ==> F        # Thick arrow
    G -- text --> H  # Arrow with label
```

### Styling

```mermaid
graph LR
    A[Node] --> B[Highlighted]
    style B fill:#f9f,stroke:#333,stroke-width:4px
```

---

## Step-by-Step: Creating an Architecture Diagram

### Step 1: Identify Components

List all the pieces:
- **Client applications** (web, mobile)
- **Your service**
- **Other services** it depends on
- **Databases** (PostgreSQL, MongoDB, etc.)
- **Caches** (Redis, Memcached)
- **Message queues** (RabbitMQ, Kafka)
- **External APIs**

### Step 2: Group by Layer

Organize into logical layers:
- Client layer
- API gateway layer
- Service layer
- Data layer
- External services

### Step 3: Draw Connections

Show how data flows:
- Which clients call which services?
- Which services talk to which databases?
- Which services call external APIs?

### Step 4: Add Details

Enhance with:
- Technology names (PostgreSQL, Redis, etc.)
- Protocols (HTTP, gRPC, WebSocket)
- Highlighting (your service in different color)

### Step 5: Test and Refine

```bash
# Test in Mermaid Live Editor
open https://mermaid.live/

# Or test locally in MkDocs
mkdocs serve
```

---

## Templates

### Template 1: Microservice Architecture

```mermaid
graph TB
    subgraph "Clients"
        WEB[Web App]
        MOBILE[Mobile App]
    end

    subgraph "Gateway"
        API_GW[API Gateway]
    end

    subgraph "Your Service"
        SERVICE[Your Service Name]
    end

    subgraph "Dependencies"
        DB[(Database)]
        CACHE[(Cache)]
        QUEUE[Message Queue]
    end

    subgraph "External"
        EXT[External API]
    end

    WEB --> API_GW
    MOBILE --> API_GW
    API_GW --> SERVICE
    SERVICE --> DB
    SERVICE --> CACHE
    SERVICE --> QUEUE
    SERVICE --> EXT
```

### Template 2: Event-Driven Architecture

```mermaid
graph LR
    SERVICE_A[Service A] -->|Event| QUEUE[Message Queue]
    QUEUE -->|Subscribe| SERVICE_B[Service B]
    QUEUE -->|Subscribe| SERVICE_C[Service C]

    SERVICE_B --> DB_B[(Database B)]
    SERVICE_C --> DB_C[(Database C)]
```

### Template 3: CQRS Pattern

```mermaid
graph TB
    CLIENT[Client]

    subgraph "Command Side"
        CMD_API[Command API]
        CMD_SVC[Command Service]
        WRITE_DB[(Write Database)]
    end

    subgraph "Query Side"
        QUERY_API[Query API]
        QUERY_SVC[Query Service]
        READ_DB[(Read Database)]
    end

    EVENTS[Event Bus]

    CLIENT -->|Write| CMD_API
    CLIENT -->|Read| QUERY_API

    CMD_API --> CMD_SVC
    CMD_SVC --> WRITE_DB
    CMD_SVC --> EVENTS

    EVENTS --> QUERY_SVC
    QUERY_SVC --> READ_DB
    QUERY_API --> QUERY_SVC
```

---

## Best Practices

### ✅ Do's

- **Keep it simple** - Don't try to show everything in one diagram
- **Use consistent styling** - Same colors/shapes for same component types
- **Add legends** - Explain symbols and colors
- **Show data flow** - Use arrows to indicate direction
- **Highlight key components** - Use colors to draw attention
- **Add context** - Include subgraphs for logical grouping
- **Version control** - Store diagrams as code, not images

### ❌ Don'ts

- **Don't overcomplicate** - Break complex systems into multiple diagrams
- **Don't use too many colors** - Stick to 2-3 colors max
- **Don't forget labels** - Every component should have a name
- **Don't skip the README** - Explain the diagram in text too
- **Don't use proprietary tools** - Prefer text-based Mermaid diagrams

---

## Tools

### Mermaid Live Editor

Test your diagrams: https://mermaid.live/

Paste your Mermaid code, see it render instantly.

### VS Code Extensions

- **Mermaid Preview** - Preview diagrams in VS Code
- **Markdown Preview Mermaid Support** - Render in markdown preview

### Other Tools

- **draw.io** - For complex diagrams not possible in Mermaid
- **Cloudcraft** - For AWS architecture diagrams (export to PNG)
- **Lucidchart** - For team collaboration (export to PNG)

**Note**: Always prefer Mermaid for version control. If using external tools, export and commit the image.

---

## Examples in This Repo

### Architecture Diagrams
- [Walmart Integration Architecture](../../diagrams/architecture/walmart-integration.md)

### Sequence Diagrams
- [Walmart Product Search Flow](../../diagrams/sequence/walmart-product-search.md)

### Database Diagrams
- [Walmart Integration Database Schema](../../diagrams/database/walmart-integration-schema.md)

### Infrastructure Diagrams
- [Walmart Integration Deployment](../../diagrams/infrastructure/walmart-integration-deployment.md)

---

## Checklist

- [ ] Architecture diagram showing system components
- [ ] Sequence diagram for main API flow
- [ ] Database/ER diagram (if applicable)
- [ ] Infrastructure diagram showing deployment
- [ ] Diagrams tested in Mermaid Live Editor
- [ ] Diagrams render correctly in MkDocs (`mkdocs serve`)
- [ ] README text explains the diagrams
- [ ] Complex diagrams broken into multiple simple ones

---

## FAQ

**Q: Can I use images instead of Mermaid?**
A: Yes, but Mermaid is preferred because it's version-controlled and easier to update.

**Q: My diagram is too complex for Mermaid. What should I do?**
A: Use draw.io or Lucidchart, then export as SVG/PNG and commit the image.

**Q: How do I show asynchronous communication?**
A: Use dotted arrows (`-.->`) to indicate async communication.

**Q: Can I embed diagrams in the README?**
A: Yes! Just include the Mermaid code block in markdown.

**Q: How detailed should my diagrams be?**
A: Show enough to understand the system, but not so much it's overwhelming. 5-10 components max per diagram.

---

**Need help?** Ask in [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
