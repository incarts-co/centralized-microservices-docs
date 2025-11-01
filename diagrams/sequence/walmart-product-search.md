# Walmart Product Search - Sequence Diagrams

## Product Search Flow (Cache Hit)

```mermaid
sequenceDiagram
    actor User
    participant App as Web/Mobile App
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Walmart as Walmart Integration
    participant Cache as Redis Cache

    User->>App: Search for "milk"
    App->>Gateway: GET /walmart/api/v1/products/search?query=milk

    Gateway->>Auth: Validate JWT Token
    Auth-->>Gateway: Token Valid ✓

    Gateway->>Walmart: Forward Request with User Context

    Walmart->>Cache: Check cache for "milk" query
    Cache-->>Walmart: Cache HIT - Return cached results

    Walmart-->>Gateway: Return Product Results (200 OK)
    Gateway-->>App: Product List with Pagination
    App-->>User: Display Search Results

    Note over Cache: Cache TTL: 1 minute<br/>Fast response ~10ms
```

## Product Search Flow (Cache Miss)

```mermaid
sequenceDiagram
    actor User
    participant App as Web/Mobile App
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Walmart as Walmart Integration
    participant Cache as Redis Cache
    participant DB as PostgreSQL
    participant WalmartAPI as Walmart Partner API

    User->>App: Search for "organic milk"
    App->>Gateway: GET /walmart/api/v1/products/search

    Gateway->>Auth: Validate JWT Token
    Auth-->>Gateway: Token Valid ✓

    Gateway->>Walmart: Forward Request

    Walmart->>Cache: Check cache for query
    Cache-->>Walmart: Cache MISS

    Walmart->>Cache: Get OAuth Token
    alt Token Exists and Valid
        Cache-->>Walmart: Return OAuth Token
    else Token Missing or Expired
        Walmart->>WalmartAPI: POST /auth/token (Client Credentials)
        WalmartAPI-->>Walmart: Access Token (expires in 1h)
        Walmart->>Cache: Store Token (TTL: 55min)
    end

    Walmart->>WalmartAPI: GET /products/search<br/>Authorization: Bearer {token}

    alt Success
        WalmartAPI-->>Walmart: Product Results (200 OK)

        Walmart->>Walmart: Transform Walmart Format to InCarts Format

        par Save to Database
            Walmart->>DB: Upsert Products
            DB-->>Walmart: Success
        and Update Cache
            Walmart->>Cache: Store Search Results (TTL: 1min)
            Cache-->>Walmart: Cached
        end

        Walmart-->>Gateway: Return Product Results (200 OK)
        Gateway-->>App: Product List
        App-->>User: Display Results

    else Walmart API Error
        WalmartAPI-->>Walmart: Error (4xx/5xx)
        Walmart->>Walmart: Log Error & Metrics

        opt Retry for 5xx errors
            Walmart->>Walmart: Exponential Backoff
            Walmart->>WalmartAPI: Retry Request
        end

        Walmart-->>Gateway: Error Response
        Gateway-->>App: Error Message
        App-->>User: Show Error "Unable to search products"
    end

    Note over Walmart,WalmartAPI: Rate Limit: 1000 req/min<br/>Response Time: ~200-500ms
```

## Product Details Flow

```mermaid
sequenceDiagram
    actor User
    participant App as Web/Mobile App
    participant Gateway as API Gateway
    participant Walmart as Walmart Integration
    participant Cache as Redis Cache
    participant DB as PostgreSQL
    participant WalmartAPI as Walmart Partner API

    User->>App: Click on Product
    App->>Gateway: GET /walmart/api/v1/products/walmart-12345

    Gateway->>Walmart: Get Product Details

    Walmart->>Cache: Check cache for product ID

    alt Cache Hit - Recent Data
        Cache-->>Walmart: Return Product Details
        Walmart-->>Gateway: Product Details (200 OK)

    else Cache Miss or Stale
        Walmart->>DB: Query product by ID

        alt Found in DB and Fresh (< 5min)
            DB-->>Walmart: Product Details
            Walmart->>Cache: Update cache (TTL: 5min)
            Walmart-->>Gateway: Product Details (200 OK)

        else Not in DB or Stale
            Walmart->>WalmartAPI: GET /products/{sku}
            WalmartAPI-->>Walmart: Detailed Product Data

            Walmart->>Walmart: Enrich with Reviews, Availability

            par
                Walmart->>DB: Upsert Product
            and
                Walmart->>Cache: Store in cache (TTL: 5min)
            end

            Walmart-->>Gateway: Product Details (200 OK)
        end
    end

    Gateway-->>App: Product Details
    App-->>User: Display Product Page

    Note over Cache,DB: Product details cached for 5 minutes<br/>Database persists all product data
```

## Inventory Sync Flow (Background Job)

```mermaid
sequenceDiagram
    actor Admin
    participant AdminUI as Admin Portal
    participant Gateway as API Gateway
    participant Walmart as Walmart Integration API
    participant Queue as RabbitMQ
    participant Worker as Sync Worker
    participant DB as PostgreSQL
    participant WalmartAPI as Walmart Partner API
    participant Metrics as Prometheus

    Admin->>AdminUI: Trigger Inventory Sync
    AdminUI->>Gateway: POST /walmart/api/v1/sync/inventory

    Gateway->>Walmart: Create Sync Job
    Walmart->>DB: Create sync_job record (status: queued)
    DB-->>Walmart: Job ID: abc-123

    Walmart->>Queue: Publish sync job message
    Queue-->>Walmart: Message queued

    Walmart-->>Gateway: Job Created (202 Accepted)
    Gateway-->>AdminUI: {jobId: "abc-123", status: "queued"}
    AdminUI-->>Admin: Show "Sync Started" notification

    Note over Queue,Worker: Background processing begins

    Queue->>Worker: Consume sync job message
    Worker->>DB: Update job (status: in_progress)

    Worker->>DB: Get all product SKUs for sync
    DB-->>Worker: Product SKU list (500 items)

    loop For each product (batches of 50)
        Worker->>WalmartAPI: GET /inventory/batch<br/>(50 SKUs)

        alt Success
            WalmartAPI-->>Worker: Inventory data

            Worker->>Worker: Transform inventory data

            Worker->>DB: BEGIN TRANSACTION
            loop For each product
                Worker->>DB: UPDATE product SET stock_quantity=X, in_stock=Y
            end
            Worker->>DB: COMMIT TRANSACTION

            Worker->>Metrics: Increment products_synced counter

        else API Error
            WalmartAPI-->>Worker: Error (429 Rate Limit)
            Worker->>Worker: Wait 60 seconds
            Worker->>WalmartAPI: Retry request
        end

        Worker->>DB: Update job progress (45%)
    end

    Worker->>DB: Update job (status: completed, progress: 100%)
    Worker->>Metrics: Record sync_duration_seconds

    Note over Worker: Sync complete - 500 products updated

    opt Admin checks status
        Admin->>AdminUI: Refresh page
        AdminUI->>Gateway: GET /walmart/api/v1/sync/status/abc-123
        Gateway->>Walmart: Get job status
        Walmart->>DB: Query sync_job by ID
        DB-->>Walmart: Job details
        Walmart-->>Gateway: Job status (completed)
        Gateway-->>AdminUI: Display completion
        AdminUI-->>Admin: Show "Sync Complete - 500 products updated"
    end
```

## Error Handling Flow

```mermaid
sequenceDiagram
    participant App as Client App
    participant Walmart as Walmart Integration
    participant Cache as Redis Cache
    participant WalmartAPI as Walmart Partner API
    participant Logger as CloudWatch Logs
    participant Alerts as PagerDuty

    App->>Walmart: GET /products/search?query=milk

    Walmart->>Cache: Get OAuth token
    Cache-->>Walmart: Token found

    Walmart->>WalmartAPI: Search products
    WalmartAPI-->>Walmart: 429 Rate Limit Exceeded

    Walmart->>Logger: Log warning (rate_limit_exceeded)

    alt Retry Logic
        Walmart->>Walmart: Wait 1 second (exponential backoff)
        Walmart->>WalmartAPI: Retry request (attempt 2)

        alt Success on retry
            WalmartAPI-->>Walmart: 200 OK - Products
            Walmart-->>App: Return results

        else Failed again
            WalmartAPI-->>Walmart: 429 Rate Limit
            Walmart->>Walmart: Wait 2 seconds
            Walmart->>WalmartAPI: Retry (attempt 3)

            alt Final retry success
                WalmartAPI-->>Walmart: 200 OK
                Walmart-->>App: Return results

            else All retries exhausted
                WalmartAPI-->>Walmart: 429 Rate Limit

                Walmart->>Logger: Log error (all_retries_failed)
                Walmart->>Alerts: Send alert (high_error_rate)

                Walmart-->>App: 503 Service Unavailable<br/>{error: "Walmart API temporarily unavailable"}

                Note over Alerts: Alert sent to on-call engineer<br/>if error rate > 5%
            end
        end
    end
```

## OAuth Token Refresh Flow

```mermaid
sequenceDiagram
    participant Walmart as Walmart Integration
    participant Cache as Redis Cache
    participant WalmartAPI as Walmart Partner API
    participant Secrets as AWS Secrets Manager

    Note over Walmart: Token check before API call

    Walmart->>Cache: GET walmart:oauth:token

    alt Token exists
        Cache-->>Walmart: {token: "abc123", expiresAt: "2025-01-01T12:00:00Z"}

        Walmart->>Walmart: Check if expires in < 5 minutes

        alt Token still valid (> 5 min remaining)
            Walmart->>Walmart: Use existing token

        else Token expiring soon (< 5 min)
            Note over Walmart: Proactive refresh

            Walmart->>Secrets: Get Walmart API credentials
            Secrets-->>Walmart: {clientId, clientSecret}

            Walmart->>WalmartAPI: POST /oauth/token<br/>grant_type=client_credentials
            WalmartAPI-->>Walmart: {access_token, expires_in: 3600}

            Walmart->>Cache: SET walmart:oauth:token<br/>TTL: 3300s (55 min)
            Cache-->>Walmart: OK

            Walmart->>Walmart: Use new token
        end

    else Token not found
        Note over Walmart: First time or cache cleared

        Walmart->>Secrets: Get Walmart API credentials
        Secrets-->>Walmart: {clientId, clientSecret}

        Walmart->>WalmartAPI: POST /oauth/token
        WalmartAPI-->>Walmart: {access_token, expires_in: 3600}

        Walmart->>Cache: SET walmart:oauth:token (TTL: 55min)
        Cache-->>Walmart: OK
    end

    Note over Walmart,Cache: Token cached for 55 minutes<br/>Actual expiry: 60 minutes<br/>5-minute buffer for safety
```

## Key Metrics & Timing

| Operation | Expected Time | Cache Strategy |
|-----------|--------------|----------------|
| **Product Search (Cache Hit)** | 10-50ms | 1-minute TTL |
| **Product Search (Cache Miss)** | 200-500ms | Fetch from Walmart API |
| **Product Details (Cached)** | 5-20ms | 5-minute TTL |
| **Product Details (Fresh)** | 150-300ms | API + DB update |
| **Inventory Sync Job** | 5-15 minutes | Background job |
| **OAuth Token Refresh** | 100-200ms | 55-minute cache |

## Error Codes

| Code | Meaning | Action |
|------|---------|--------|
| **429** | Rate limit exceeded | Exponential backoff, retry 3x |
| **401** | Invalid OAuth token | Refresh token, retry once |
| **503** | Walmart API down | Return cached data if available |
| **404** | Product not found | Return 404 to client |
| **500** | Walmart API error | Log, alert, return generic error |
