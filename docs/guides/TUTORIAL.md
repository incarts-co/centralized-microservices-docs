# Tutorial: Documenting a Service from Scratch

> **Real-World Example**: How we documented the URL Shortener service

This tutorial walks you through the entire process of documenting a microservice, using the URL Shortener as a real example. Follow along to see how documentation is created from start to finish.

---

## Overview: What We'll Document

**Service**: URL Shortener
**Purpose**: Smart links, QR redirects, campaign tracking with Walmart/Target availability
**Technology**: Node.js, Express, Google Firestore, Cloud Run

**What we'll create**:
1. Service README (main documentation)
2. OpenAPI specification (API documentation)
3. JSON schema (data models)
4. Service manifest (metadata)

**Time required**: ~30-45 minutes

---

## Phase 1: Preparation (5 minutes)

### Step 1: Understand the Service

Before writing documentation, understand what the service does:

```bash
# Look at the code
cd incarts-url-shortener
cat README.md
cat package.json
cat openapi.yaml  # Already exists!
```

**Key findings**:
- Express.js service deployed to Google Cloud Run
- Main features: URL shortening, QR codes, campaign tracking, smart links
- Firestore for data storage
- Integrates with Walmart and Target APIs
- Version: 1.4.5

### Step 2: Set Up Your Workspace

```bash
cd centralized-micro-services-docs

# Create directories
mkdir -p services/url-shortener
mkdir -p diagrams/architecture
mkdir -p diagrams/sequence

# You're ready to start!
```

---

## Phase 2: Service README (15 minutes)

### Step 1: Copy the Template

```bash
cp templates/service-README-template.md services/url-shortener/README.md
```

### Step 2: Fill in the Header

Replace the placeholders at the top:

**Before**:
```markdown
# [Service Name]

## Overview

Brief description of what this service does...

**Status:** `Active | Development | Deprecated`
**Version:** `1.0.0`
```

**After**:
```markdown
# URL Shortener Service

## Overview

The URL Shortener Service powers InCarts' smart links, QR redirects, and campaign tracking. Despite its name, the service provides comprehensive link management including real-time availability checking for Walmart and Target products...

**Status:** `Active`
**Version:** `1.4.5`
**Owner:** API Team
**Repository:** [GitHub Link](https://github.com/incarts-co/incarts-url-shortener)
```

### Step 3: Add Architecture Diagram

Create a simple Mermaid diagram showing the system:

```markdown
```mermaid
graph TB
    WEB[Web Browser] --> HOSTING[Firebase Hosting]
    HOSTING --> API[Express.js API<br/>Cloud Run]
    API --> FIRESTORE[(Google Firestore)]
    API --> WALMART_API[Walmart Smart Select API]
    API --> TARGET_API[Target Smart Select API]

    style API fill:#bbf,stroke:#333,stroke-width:2px
\```
```

### Step 4: Document Key Features

List the main features with brief descriptions:

```markdown
## Key Features

### 1. URL Shortening
- Auto-generated IDs using shortid
- Custom/vanity URLs for branded links
- Project grouping and link tags

### 2. Campaign & Influencer Tracking
- Campaign association for attribution
- Influencer tracking
- Date ranges and analytics

### 3. Smart Links (Walmart & Target)
- Real-time product availability checking
- Automatic backup product selection
- ZIP code and store-based availability

... (continue for all features)
```

### Step 5: Add Configuration Section

Document environment variables:

```markdown
### Required Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Express port | `8080` |
| `FIREBASE_PROJECT_ID` | Firestore project ID | `incarts` |
| `WALMART_API_BASE_URL` | Walmart API URL | `https://api.walmart.com` |
...
```

### Step 6: Document API Endpoints

Add examples:

```markdown
#### Create Short URL
\```http
POST /shorten
Content-Type: application/json

{
  "originalURL": "https://www.example.com/product",
  "projectId": "my-project"
}
\```

**Response:**
\```json
{
  "shortURL": "https://in2carts.com/abc123",
  "shortId": "abc123"
}
\```
```

### Step 7: Add Deployment Instructions

```markdown
## Deployment

### Google Cloud Run

\```bash
gcloud run deploy incarts-url-shortener \
  --source . \
  --region=us-central1
\```
```

### Step 8: Add Troubleshooting

```markdown
## Troubleshooting

### Service Won't Start

**Problem**: Port 8080 already in use
**Solution**:
\```bash
lsof -ti:8080 | xargs kill
\```
```

**✅ Service README complete!**

---

## Phase 3: OpenAPI Specification (10 minutes)

### Step 1: Check if OpenAPI Exists

```bash
# URL Shortener already has openapi.yaml!
ls incarts-url-shortener/openapi.yaml
```

**Great news**: The service already has an OpenAPI spec! We just need to copy it.

### Step 2: Copy the Spec

```bash
cp ../incarts-url-shortener/openapi.yaml schemas/openapi/url-shortener.yaml
```

### Step 3: Validate the Spec

```bash
npx @redocly/cli lint schemas/openapi/url-shortener.yaml
```

If there are no errors, you're done! If there are errors, fix them.

### Step 4: Review Key Sections

Make sure the spec includes:
- [x] All endpoints (`/health`, `/shorten`, `/{shortId}`, etc.)
- [x] Request/response schemas
- [x] Authentication (if any)
- [x] Error responses
- [x] Examples

**✅ OpenAPI spec complete!**

---

## Phase 4: JSON Schema (8 minutes)

### Step 1: Copy the Template

```bash
cp templates/json-schema-template.json schemas/json/url-shortener.json
```

### Step 2: Define the Main Data Model

For URL Shortener, the main model is a "Link". Replace the template schema:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://incarts.com/schemas/url-shortener/link.json",
  "title": "Short Link Schema",
  "type": "object",
  "required": ["shortId", "longLink", "shortLink"],
  "properties": {
    "shortId": {
      "type": "string",
      "description": "Unique short identifier",
      "pattern": "^[a-zA-Z0-9-_]+$"
    },
    "longLink": {
      "type": "string",
      "format": "uri",
      "description": "Original long URL"
    },
    "shortLink": {
      "type": "string",
      "format": "uri",
      "description": "Full short URL"
    },
    ...
  }
}
```

### Step 3: Add Nested Schemas

Add definitions for related data:

```json
{
  "definitions": {
    "ClickRecord": {
      "type": "object",
      "properties": {
        "shortId": {"type": "string"},
        "timestamp": {"type": "string", "format": "date-time"},
        "ipAddress": {"type": "string"},
        ...
      }
    }
  }
}
```

### Step 4: Add Examples

```json
{
  "examples": [
    {
      "shortId": "summer-sale",
      "longLink": "https://www.walmart.com/...",
      "shortLink": "https://in2carts.com/summer-sale",
      "useBackups": true
    }
  ]
}
```

**✅ JSON schema complete!**

---

## Phase 5: Service Manifest (10 minutes)

### Step 1: Copy the Template

```bash
cp templates/service-manifest-template.json schemas/manifests/url-shortener.json
```

### Step 2: Fill in Service Information

```json
{
  "service": {
    "name": "url-shortener",
    "displayName": "URL Shortener Service",
    "description": "Powers InCarts smart links...",
    "version": "1.4.5",
    "status": "active",
    "owner": {
      "team": "API Team",
      "email": "api-team@incarts.com",
      "slack": "#team-api"
    }
  }
}
```

### Step 3: Document Runtime & Technology

```json
{
  "runtime": {
    "language": "javascript",
    "framework": "express",
    "nodeVersion": "18.x",
    "packageManager": "pnpm"
  }
}
```

### Step 4: Document Dependencies

```json
{
  "dependencies": {
    "services": [
      {
        "name": "walmart-integration",
        "type": "internal",
        "required": false,
        "endpoint": "${WALMART_API_BASE_URL}"
      }
    ],
    "databases": [
      {
        "name": "firestore",
        "type": "Google Firestore",
        "collections": ["links", "urls", "qrCodes", "clicks"]
      }
    ]
  }
}
```

### Step 5: Document Deployment

```json
{
  "deployment": {
    "environments": {
      "production": {
        "url": "https://in2carts.com",
        "cloudRun": "incarts-url-shortener",
        "region": "us-central1",
        "minInstances": 1,
        "maxInstances": 100
      }
    }
  }
}
```

### Step 6: Document Monitoring

```json
{
  "monitoring": {
    "healthCheck": "/health",
    "alerts": {
      "errorRate": {
        "threshold": "5%",
        "window": "5m",
        "severity": "critical"
      }
    }
  }
}
```

### Step 7: Document SLA

```json
{
  "sla": {
    "availability": "99.5%",
    "responseTime": {
      "p95": "500ms",
      "p99": "2000ms"
    }
  }
}
```

**✅ Service manifest complete!**

---

## Phase 6: Update Navigation (2 minutes)

### Step 1: Update MkDocs Navigation

Edit `mkdocs.yml`:

```yaml
nav:
  - Microservices:
      - Overview: services/index.md
      - Walmart Integration: services/walmart-integration/README.md
      - URL Shortener: services/url-shortener/README.md  # ← ADD THIS
```

### Step 2: Update Services Index

Edit `services/index.md`:

```markdown
| Service | Version | Status | Description |
|---------|---------|--------|-------------|
| **[URL Shortener](url-shortener/README.md)** | 1.4.5 | ✅ Active | Smart links, QR redirects, campaign tracking | ← ADD THIS
```

### Step 3: Update Main README

Edit `README.md`:

```markdown
## Available Services

| Service | Description | Status |
|---------|-------------|--------|
| [URL Shortener](./services/url-shortener/) | Smart links | Active | ← ADD THIS
```

**✅ Navigation updated!**

---

## Phase 7: Test & Validate (5 minutes)

### Step 1: Validate OpenAPI Spec

```bash
npx @redocly/cli lint schemas/openapi/url-shortener.yaml
```

Expected output:
```
✨ Your OpenAPI definition is valid!
```

### Step 2: Test MkDocs Build

```bash
mkdocs build
```

Should complete without errors.

### Step 3: Preview Locally

```bash
mkdocs serve
```

Open http://localhost:8000 and check:
- [ ] URL Shortener appears in navigation
- [ ] README renders correctly
- [ ] Diagrams display properly
- [ ] Links work

**✅ Everything validated!**

---

## Phase 8: Commit & Push (2 minutes)

```bash
# Stage all changes
git add services/url-shortener/
git add schemas/openapi/url-shortener.yaml
git add schemas/json/url-shortener.json
git add schemas/manifests/url-shortener.json
git add mkdocs.yml services/index.md README.md

# Commit
git commit -m "docs: add URL Shortener service documentation

- Complete service README with API docs and examples
- OpenAPI 3.0 specification with all endpoints
- JSON schema for link data models
- Service manifest with deployment configuration
- Updated navigation and service index"

# Push
git push origin main
```

**✅ Documentation live on GitHub!**

---

## What We Created

### Files Created (4 files)
1. **`services/url-shortener/README.md`** - 340 lines of comprehensive documentation
2. **`schemas/openapi/url-shortener.yaml`** - Complete API specification
3. **`schemas/json/url-shortener.json`** - Data model definitions
4. **`schemas/manifests/url-shortener.json`** - Service metadata

### Files Updated (3 files)
1. **`mkdocs.yml`** - Added navigation entry
2. **`services/index.md`** - Listed URL Shortener
3. **`README.md`** - Added to available services

---

## Lessons Learned

### What Went Well ✅
- **Existing OpenAPI spec** - Service already had good API docs
- **Clear code structure** - Easy to understand the service
- **Good README** - Starting point for documentation

### Improvements We Made ✅
- **Added diagrams** - Visual architecture representation
- **Structured data models** - JSON schemas for validation
- **Comprehensive metadata** - Service manifest with all details
- **Better organization** - Centralized documentation

### Time Breakdown
- Preparation: 5 minutes
- README: 15 minutes
- OpenAPI: 10 minutes (mostly copying existing)
- JSON Schema: 8 minutes
- Service Manifest: 10 minutes
- Navigation: 2 minutes
- Testing: 5 minutes
- **Total: ~55 minutes**

---

## Tips for Your Service

### If You Have an Existing OpenAPI Spec
✅ Great! Just copy and validate it.

### If You Don't Have an OpenAPI Spec
Start simple:
1. Document your most important endpoints
2. Add request/response examples
3. Enhance over time

### If Your Service is Simple
- Focus on the README
- Minimal OpenAPI (just key endpoints)
- Skip complex diagrams

### If Your Service is Complex
- Create multiple sequence diagrams
- Document all integration points
- Add troubleshooting guide

---

## Next Steps

After documenting your service:

1. **Get feedback** - Ask team to review
2. **Keep it updated** - Update docs when code changes
3. **Add diagrams** - Visual documentation helps understanding
4. **Share knowledge** - Help others document their services

---

## Quick Reference

### Copy Templates
```bash
SERVICE_NAME="your-service"
mkdir -p services/$SERVICE_NAME
cp templates/service-README-template.md services/$SERVICE_NAME/README.md
cp templates/openapi-template.yaml schemas/openapi/$SERVICE_NAME.yaml
cp templates/json-schema-template.json schemas/json/$SERVICE_NAME.json
cp templates/service-manifest-template.json schemas/manifests/$SERVICE_NAME.json
```

### Validate
```bash
npx @redocly/cli lint schemas/openapi/$SERVICE_NAME.yaml
mkdocs build
```

### Test
```bash
mkdocs serve
# Open http://localhost:8000
```

### Commit
```bash
git add services/$SERVICE_NAME/ schemas/
git commit -m "docs: add $SERVICE_NAME documentation"
git push
```

---

## Resources

- **Quick Start**: [QUICK_START.md](../../QUICK_START.md)
- **Developer Guide**: [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md)
- **DevOps Guide**: [DEVOPS_GUIDE.md](DEVOPS_GUIDE.md)
- **Architect Guide**: [ARCHITECT_GUIDE.md](ARCHITECT_GUIDE.md)
- **Contributing**: [CONTRIBUTING.md](../../CONTRIBUTING.md)

---

**Congratulations!** You've learned how to document a microservice from scratch. Now go document your service! 🎉
