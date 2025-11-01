# Walmart Integration Service

## Overview

The Walmart Integration Service handles all interactions with Walmart's external APIs, including product search, inventory management, order processing, and price synchronization. This service acts as a bridge between InCarts platform and Walmart's e-commerce systems.

**Status:** `Active`
**Version:** `1.2.0`
**Owner:** Integrations Team
**Repository:** [GitHub Link](https://github.com/incarts/walmart-integration)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Data Models](#data-models)
- [Authentication & Authorization](#authentication--authorization)
- [Dependencies](#dependencies)
- [Deployment](#deployment)
- [Monitoring & Logging](#monitoring--logging)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

---

## Architecture

### High-Level Overview

```mermaid
graph TB
    A[InCarts Platform] --> B[API Gateway]
    B --> C[Walmart Integration Service]
    C --> D[PostgreSQL]
    C --> E[Redis Cache]
    C --> F[Walmart API]
    C --> G[RabbitMQ]
    G --> H[Order Processing Worker]
    G --> I[Inventory Sync Worker]
```

### Key Components

- **API Layer**: Express.js REST API for internal consumption
- **Business Logic**: Product search, inventory sync, order management
- **Data Layer**: PostgreSQL for order history and sync state
- **Integration Layer**: Walmart API client with retry logic and rate limiting
- **Worker Processes**: Background jobs for inventory sync and order updates

### Technology Stack

- **Runtime**: Node.js 22.x
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: PostgreSQL 14.x
- **Cache**: Redis 7.x
- **Message Queue**: RabbitMQ 3.x

---

## Getting Started

### Prerequisites

- Node.js 22.x or higher
- pnpm (package manager)
- Docker & Docker Compose
- PostgreSQL 14.x
- Redis 7.x
- RabbitMQ 3.x
- Walmart API credentials

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/incarts/walmart-integration.git
   cd walmart-integration
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your Walmart API credentials
   ```

4. Start local dependencies:
   ```bash
   docker-compose up -d
   ```

5. Run database migrations:
   ```bash
   pnpm run migrate
   ```

6. Start the development server:
   ```bash
   pnpm run dev
   ```

The service will be available at `http://localhost:3001`

### Configuration

#### Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `PORT` | Server port | No | `3001` |
| `NODE_ENV` | Environment | Yes | - |
| `DATABASE_URL` | PostgreSQL connection string | Yes | - |
| `REDIS_URL` | Redis connection string | Yes | - |
| `WALMART_API_KEY` | Walmart API key | Yes | - |
| `WALMART_API_SECRET` | Walmart API secret | Yes | - |
| `WALMART_CLIENT_ID` | Walmart OAuth client ID | Yes | - |
| `RATE_LIMIT_PER_MINUTE` | API rate limit | No | `1000` |

---

## API Documentation

### Base URL

- **Development**: `http://localhost:3001`
- **Staging**: `https://staging-api.incarts.com/walmart`
- **Production**: `https://api.incarts.com/walmart`

### OpenAPI Specification

Full API documentation: [OpenAPI Spec](/schemas/openapi/walmart-integration.yaml)

### Key Endpoints

#### Search Products
```http
GET /api/v1/products/search?query=milk&page=1&limit=20
```

**Response:**
```json
{
  "data": [
    {
      "id": "walmart-12345",
      "name": "Organic Whole Milk",
      "price": 4.99,
      "currency": "USD",
      "inStock": true,
      "imageUrl": "https://...",
      "walmartSku": "12345"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

#### Get Product Details
```http
GET /api/v1/products/walmart-12345
```

#### Sync Inventory
```http
POST /api/v1/sync/inventory
```

Triggers background job to sync inventory from Walmart.

---

## Data Models

### Product Schema

See: [/schemas/json/walmart-integration.json](/schemas/json/walmart-integration.json)

### Database Schema

```mermaid
erDiagram
    WALMART_PRODUCT ||--o{ INVENTORY_SYNC : has
    WALMART_PRODUCT ||--o{ PRICE_HISTORY : has

    WALMART_PRODUCT {
        uuid id PK
        string walmart_sku UK
        string name
        decimal price
        string currency
        boolean in_stock
        jsonb metadata
        timestamp created_at
        timestamp updated_at
    }

    INVENTORY_SYNC {
        uuid id PK
        uuid product_id FK
        integer quantity
        timestamp synced_at
    }

    PRICE_HISTORY {
        uuid id PK
        uuid product_id FK
        decimal price
        timestamp recorded_at
    }
```

---

## Authentication & Authorization

### External API Authentication

Walmart API uses **OAuth 2.0 Client Credentials** flow:

1. Service obtains access token using `WALMART_CLIENT_ID` and `WALMART_API_SECRET`
2. Token cached in Redis with TTL
3. Token automatically refreshed before expiration

### Internal API Authentication

This service uses **JWT tokens** from InCarts Auth Service. Include in headers:

```http
Authorization: Bearer <jwt-token>
```

---

## Dependencies

### Internal Services

| Service | Purpose | Endpoint |
|---------|---------|----------|
| Auth Service | JWT validation | `https://api.incarts.com/auth` |
| Product Service | Product catalog sync | `https://api.incarts.com/products` |

### External APIs

| API | Purpose | Rate Limit |
|-----|---------|------------|
| Walmart Partner API | Product data, orders | 1000 req/min |

### Infrastructure

- **Database**: PostgreSQL 14.x (product cache, sync history)
- **Cache**: Redis 7.x (API tokens, response cache)
- **Message Queue**: RabbitMQ (background jobs)

---

## Deployment

### Docker

```bash
docker build -t incarts/walmart-integration:latest .
docker run -p 3001:3001 incarts/walmart-integration:latest
```

### Kubernetes

```bash
kubectl apply -f k8s/walmart-integration.yaml
```

---

## Monitoring & Logging

### Health Checks

- **Endpoint**: `/health`
- **Checks**: Database connection, Redis connection, Walmart API connectivity

### Key Metrics

- `walmart_api_requests_total` - Total requests to Walmart API
- `walmart_api_errors_total` - API error count
- `walmart_api_duration_seconds` - Request duration
- `inventory_sync_last_run` - Last successful sync timestamp

### Logging

All logs include:
- Request ID for tracing
- Walmart API correlation ID
- User context (if applicable)

---

## Testing

```bash
# Unit tests
pnpm run test

# Integration tests (requires Walmart sandbox credentials)
pnpm run test:integration

# Coverage
pnpm run test:coverage
```

---

## Troubleshooting

### Common Issues

#### Walmart API Rate Limiting

**Problem**: Getting 429 responses from Walmart API
**Solution**: Check rate limit configuration, implement exponential backoff

```bash
# Check current rate limit usage in logs
docker logs walmart-integration | grep "rate-limit"
```

#### OAuth Token Expiration

**Problem**: Getting 401 Unauthorized from Walmart
**Solution**: Clear Redis cache to force token refresh

```bash
redis-cli DEL walmart:oauth:token
```

#### Inventory Sync Delays

**Problem**: Inventory not updating in real-time
**Solution**: Check RabbitMQ queue depth and worker status

```bash
docker-compose logs rabbitmq
docker-compose logs walmart-worker
```

---

## Related Documentation

- [Architecture Diagram](/diagrams/architecture/walmart-integration.md)
- [Sequence Diagrams](/diagrams/sequence/walmart-product-search.md)
- [Service Manifest](/schemas/manifests/walmart-integration.json)
- [API Standards](/docs/standards/api-design.md)
