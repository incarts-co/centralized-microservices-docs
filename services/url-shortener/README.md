# URL Shortener Service

## Overview

The URL Shortener Service powers InCarts' smart links, QR redirects, and campaign tracking. Despite its name, the service provides comprehensive link management including real-time availability checking for Walmart and Target products, mobile app deep linking, and detailed analytics tracking.

**Status:** `Active`
**Version:** `1.4.5`
**Owner:** API Team
**Repository:** [GitHub Link](https://github.com/incarts-co/incarts-url-shortener)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Key Features](#key-features)
- [Data Models](#data-models)
- [Deployment](#deployment)
- [Monitoring & Logging](#monitoring--logging)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

---

## Architecture

### High-Level Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Browser]
        MOBILE[Mobile App]
        QR[QR Code Scanner]
    end

    subgraph "Firebase Hosting"
        HOSTING[Firebase Hosting<br/>incarts-us.web.app<br/>in2carts.com]
    end

    subgraph "URL Shortener Service"
        API[Express.js API<br/>Cloud Run]
        WALMART_INT[Walmart Integration<br/>Smart Link Handler]
        TARGET_INT[Target Integration<br/>Smart Link Handler]
    end

    subgraph "Data Layer"
        FIRESTORE[(Google Firestore<br/>links, urls, qrCodes<br/>clicks, analytics)]
    end

    subgraph "External Services"
        WALMART_API[Walmart Smart Select API<br/>Product Availability]
        TARGET_API[Target Smart Select API<br/>Product Availability]
    end

    WEB --> HOSTING
    MOBILE --> HOSTING
    QR --> HOSTING

    HOSTING --> API

    API --> FIRESTORE
    API --> WALMART_INT
    API --> TARGET_INT

    WALMART_INT --> WALMART_API
    WALMART_INT --> FIRESTORE
    TARGET_INT --> TARGET_API
    TARGET_INT --> FIRESTORE

    style API fill:#bbf,stroke:#333,stroke-width:2px
    style WALMART_API fill:#f9f,stroke:#333,stroke-width:2px
    style TARGET_API fill:#f9f,stroke:#333,stroke-width:2px
```

### Key Components

- **Express.js API**: REST API for URL management and redirection
- **Walmart Integration**: Smart link handler with product availability checking
- **Target Integration**: Smart link handler with product availability checking
- **Firebase Hosting**: Serves shortlinks (in2carts.com) and routes to Cloud Run
- **Firestore**: NoSQL database for link storage and analytics
- **Mobile Deep Linking**: iOS-specific deep linking for supported apps

### Technology Stack

- **Runtime**: Node.js 18+
- **Framework**: Express.js 5.x
- **Database**: Google Firestore (NoSQL)
- **Hosting**: Firebase Hosting + Google Cloud Run
- **Package Manager**: pnpm
- **Testing**: Mocha + Supertest

---

## Getting Started

### Prerequisites

- **Node.js** 18.17 or higher
- **pnpm** 9.x or higher
- **Firebase/GCP Project** with Firestore enabled
- **Google Cloud CLI** (for deployment)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/incarts-co/incarts-url-shortener.git
   cd incarts-url-shortener
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. Start the development server:
   ```bash
   pnpm start
   ```

The service will be available at `http://localhost:8080`

### Configuration

#### Required Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Express port | `8080` |
| `FIREBASE_PROJECT_ID` | Firestore project ID | `incarts` |
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to service account JSON | `/path/to/key.json` |
| `WALMART_API_BASE_URL` | Walmart smart-select API URL | `https://api.walmart.com/select` |
| `WALMART_API_KEY` | API key for Walmart backend | `your-api-key` |
| `TARGET_API_BASE_URL` | Target smart-select API URL | `https://api.target.com/select` |
| `SHORTENED_URL_DOMAIN` | Domain for short links | `https://in2carts.com` |

#### Optional Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NODE_ENV` | Environment mode | `production` |
| `SHORT_URL_DOMAIN` | Alternative domain config | Same as SHORTENED_URL_DOMAIN |

---

## API Documentation

### Base URL

- **Production**: `https://in2carts.com`
- **Development**: `https://incarts-us.web.app`
- **Local**: `http://localhost:8080`

### OpenAPI Specification

Full API documentation: [OpenAPI Spec](/schemas/openapi/url-shortener.yaml)

### Interactive API Docs

- **Swagger UI**: `https://in2carts.com/docs/api/`
- **Local**: `http://localhost:8080/docs/api/`

### Key Endpoints

#### Health Check
```http
GET /health
```

**Response:**
```json
{
  "status": "OK",
  "version": "1.4.5",
  "environment": "production",
  "timestamp": "2025-01-13T10:30:00.000Z"
}
```

#### Create Short URL
```http
POST /shorten
Content-Type: application/json

{
  "originalURL": "https://www.example.com/product",
  "projectId": "my-project",
  "linkType": "product",
  "customShortId": "summer-sale"
}
```

**Response:**
```json
{
  "shortURL": "https://in2carts.com/summer-sale",
  "shortId": "summer-sale"
}
```

#### Redirect Short URL
```http
GET /{shortId}?zip=10001&storeId=1771
```

Redirects to the original URL. Supports:
- ZIP code for Walmart/Target availability checking
- Store ID for preferred store selection
- Mobile app deep linking for iOS

#### QR Code Redirect
```http
GET /qr/{qrCodeId}
```

Handles QR code scans with attribution tracking.

#### Associate with Campaign
```http
POST /associate
Content-Type: application/json

{
  "shortId": "abc123",
  "campaignId": "summer-2025",
  "influencerId": "johndoe",
  "startDate": "2025-01-01",
  "endDate": "2025-01-31"
}
```

#### Generate Campaign URL
```http
POST /generateCampaignURL
Content-Type: application/json

{
  "shortURL": "https://in2carts.com/abc123",
  "campaignId": "summer-2025",
  "influencerId": "johndoe"
}
```

**Response:**
```json
{
  "campaignURL": "https://in2carts.com/cP4mN2"
}
```

---

## Key Features

### 1. URL Shortening

- **Auto-generated IDs**: Uses shortid for unique identifiers
- **Custom/Vanity URLs**: Support for branded short links
- **Project Grouping**: Organize links by project
- **Link Tags**: Categorize links with custom tags

### 2. Campaign & Influencer Tracking

- **Campaign Association**: Link URLs to marketing campaigns
- **Influencer Attribution**: Track which influencer generated clicks
- **Date Ranges**: Set campaign start and end dates
- **Analytics**: Detailed click tracking by campaign and influencer

### 3. Smart Links (Walmart & Target)

#### Walmart Smart Links

- Detects Walmart cart URLs (`walmart.com/sc/cart/addToCart`)
- Real-time availability checking via Walmart API
- Automatic backup product selection if original unavailable
- ZIP code and store-based availability
- 800ms timeout with fallback to original link
- Custom URL fallback option

#### Target Smart Links

- Detects Target product URLs (`target.com/p/-/A-{itemId}`)
- Real-time availability checking via Target API
- Backup product selection similar to Walmart
- 5-second timeout with graceful degradation
- Telemetry recorded in substitutions and targetSelections

### 4. QR Code Support

- Dedicated `/qr/{qrCodeId}` endpoint
- QR-specific analytics tracking
- Same smart link capabilities as regular URLs
- Mobile deep linking support

### 5. Mobile App Deep Linking

For iOS devices accessing supported app URLs:

- **Uber Eats**
- **DoorDash**
- **Instacart**
- **Walmart**
- **Amazon**

Returns HTML page with:
- App deep link (opens native app)
- Browser fallback link
- Automatic app detection

### 6. Analytics & Telemetry

Tracked data:
- Click timestamps
- IP addresses (with geolocation lookup)
- User agents and device types
- Referrer URLs
- Source type (link or QR)
- Campaign and influencer attribution
- Smart link substitutions
- Walmart/Target product selections

---

## Data Models

### Firestore Collections

#### `links`
Primary link storage with metadata.

```javascript
{
  shortId: string,           // Unique short identifier
  longLink: string,          // Original URL
  shortLink: string,         // Full short URL
  projectId: string,         // Project grouping
  linkType: string,          // Type: link, product, campaign
  linkDocId: string | null,  // Reference to external doc
  linkTags: string[],        // Categorization tags
  linkactiveflag: boolean,   // Active/inactive status
  customUrl: string,         // Fallback URL for inactive links
  useBackups: boolean,       // Enable backup product selection
  backupProducts: object[],  // Backup product list
  allowPdp: boolean,         // Allow product detail page fallback
  storeId: string,           // Preferred store ID
  cartUrlOptions: object,    // Walmart cart options
  analyticsMetadata: object, // Additional tracking data
  createdAt: timestamp,
  updatedAt: timestamp
}
```

#### `urls`
Alternative URL storage (legacy/compatibility).

#### `qrCodes`
QR code specific data.

```javascript
{
  qrCodeId: string,          // QR identifier
  shortId: string,           // Associated short link
  campaignId: string,
  influencerId: string,
  createdAt: timestamp
}
```

#### `clicks`
Click analytics records.

```javascript
{
  shortId: string,
  timestamp: timestamp,
  ipAddress: string,
  userAgent: string,
  deviceType: string,        // phone, tablet, desktop
  referrer: string,
  sourceType: string,        // 'link' or 'qr'
  qrCodeId: string,
  campaignId: string,
  influencerId: string,
  geoipData: {               // Added asynchronously
    country: string,
    region: string,
    city: string,
    postal: string,
    location: {
      latitude: number,
      longitude: number
    }
  }
}
```

#### `substitutions`
Product substitution tracking.

```javascript
{
  shortId: string,
  retailer: string,          // 'walmart' or 'target'
  originalProductId: string,
  selectedProductId: string,
  reason: string,            // 'unavailable', 'out_of_stock', etc.
  timestamp: timestamp,
  zipCode: string,
  storeId: string
}
```

#### `walmartSelections` / `targetSelections`
Smart-select API call telemetry.

```javascript
{
  shortId: string,
  requestPayload: object,
  responsePayload: object,
  selectedProducts: array,
  timestamp: timestamp,
  responseTime: number
}
```

---

## Deployment

### Google Cloud Run (Recommended)

#### Using Buildpacks

```bash
gcloud config set project incarts

# Production deployment
gcloud run deploy incarts-url-shortener \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated \
  --min-instances=1 \
  --max-instances=100

# Development deployment
gcloud run deploy incarts-url-shortener-dev \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated \
  --min-instances=0 \
  --max-instances=10
```

#### Using Docker

```bash
# Build image
docker build -t incarts-url-shortener:latest .

# Test locally
docker run -p 8080:8080 \
  -e GOOGLE_APPLICATION_CREDENTIALS=/app/key.json \
  -v /path/to/key.json:/app/key.json \
  incarts-url-shortener:latest

# Push to Google Container Registry
docker tag incarts-url-shortener:latest gcr.io/incarts/incarts-url-shortener:latest
docker push gcr.io/incarts/incarts-url-shortener:latest

# Deploy to Cloud Run
gcloud run deploy incarts-url-shortener \
  --image gcr.io/incarts/incarts-url-shortener:latest \
  --region=us-central1
```

### Firebase Hosting

The repository includes Firebase Hosting configuration for custom domain routing:

```bash
# Install Firebase CLI
pnpm add --global firebase-tools

# Login
firebase login

# Deploy hosting
firebase deploy --only hosting:development
firebase deploy --only hosting:production
```

Configuration in `firebase.json`:

```json
{
  "hosting": {
    "public": "public",
    "rewrites": [
      {
        "source": "**",
        "run": {
          "serviceId": "incarts-url-shortener",
          "region": "us-central1"
        }
      }
    ]
  }
}
```

### Environment-Specific Deployments

- **Production**: `in2carts.com` → Cloud Run service (min instances: 1)
- **Development**: `incarts-us.web.app` → Cloud Run dev service (min instances: 0)

---

## Monitoring & Logging

### Health Checks

- **Endpoint**: `/health`
- **Frequency**: Every 30 seconds (Cloud Run)
- **Metrics**: Service status, version, environment

### Logging

- **Platform**: Google Cloud Logging
- **Format**: JSON structured logs
- **Retention**: 30 days

Key log events:
- URL creation
- Redirect events
- Smart link decisions (substitutions)
- API errors
- Performance metrics

### Metrics

Available in Google Cloud Console:
- Request count and latency
- Error rates
- Smart link API response times
- Firestore operation latency
- Memory and CPU usage

### Alerts

Recommended alerts:
- Error rate > 5% for 5 minutes
- Smart link API failures > 10/min
- P95 latency > 2 seconds
- Firestore quota warnings

---

## Testing

### Running Tests

```bash
# Full test suite
pnpm test

# E2E tests only
pnpm test:e2e

# Quick smoke test
pnpm test:quick

# Scoped to Walmart tests
pnpm test -- --grep Walmart
```

### Test Configuration

Tests use Firestore emulator or real Firestore depending on configuration in `test/setup.js`.

### Test Coverage

Covered areas:
- URL shortening and retrieval
- Campaign association
- QR code redirects
- Walmart smart link logic
- Target smart link logic
- Mobile app detection
- Analytics recording

---

## Troubleshooting

### Common Issues

#### Service Won't Start

**Problem**: Port 8080 already in use
**Solution**:
```bash
lsof -ti:8080 | xargs kill
# Or set different port
PORT=3000 pnpm start
```

#### Firestore Connection Errors

**Problem**: Cannot connect to Firestore
**Solution**:
1. Verify `FIREBASE_PROJECT_ID` is correct
2. Check service account credentials
3. Ensure Firestore is enabled in GCP project

```bash
# Test Firebase connection
node test-firebase.js
```

#### Smart Link Timeouts

**Problem**: Walmart/Target API calls timing out
**Solution**:
- Check API endpoint URLs in environment variables
- Verify API keys are valid
- Check network connectivity to external APIs
- Review API rate limits

#### Missing Geolocation Data

**Problem**: Click analytics missing geolocation
**Solution**:
- Geolocation is added asynchronously, check logs for errors
- Verify IP address is public (not localhost)

### Development Tips

#### Testing with Development Server

Use the development domain for testing:
```bash
# Instead of:
https://in2carts.com/abc123

# Use:
https://incarts-us.web.app/abc123?zip=10001
```

#### Testing Walmart/Target Links

```bash
# Walmart cart URL
curl -L "http://localhost:8080/abc123?zip=10001"

# Target product URL
curl -L "http://localhost:8080/xyz789?zip=10001"
```

#### Viewing Logs

```bash
# Cloud Run logs
gcloud run services logs read incarts-url-shortener --region=us-central1

# Follow logs
gcloud run services logs tail incarts-url-shortener --region=us-central1
```

---

## Related Documentation

- [Architecture Diagram](/diagrams/architecture/url-shortener.md)
- [Sequence Diagrams](/diagrams/sequence/url-shortener-flows.md)
- [Database Schema](/diagrams/database/url-shortener-firestore.md)
- [Service Manifest](/schemas/manifests/url-shortener.json)
- [API Standards](/docs/standards/api-design.md)

---

## Additional Resources

- [Walmart API Integration Guide](https://github.com/incarts-co/incarts-url-shortener/blob/main/walmart-availability-api.md)
- [QR Implementation Report](https://github.com/incarts-co/incarts-url-shortener/blob/main/QR-IMPLEMENTATION-REPORT.md)
- [Cost Analysis](https://github.com/incarts-co/incarts-url-shortener/blob/main/cost-analysis.md)
- [Testing Guide](https://github.com/incarts-co/incarts-url-shortener/blob/main/docs/TESTING_GUIDE.md)
