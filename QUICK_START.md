# Quick Start Guide

> **TL;DR**: Document your microservice in 3 simple steps: Copy templates → Fill in details → Submit PR

## 🚀 5-Minute Quick Start

### Prerequisites
```bash
# Install tools (one-time setup)
pip install -r requirements.txt
pnpm install
```

### Step 1: Copy Templates (30 seconds)

```bash
# Replace 'my-service' with your actual service name (e.g., 'payment-api')
SERVICE_NAME="my-service"

# Create directory and copy all templates
mkdir -p services/$SERVICE_NAME
cp templates/service-README-template.md services/$SERVICE_NAME/README.md
cp templates/openapi-template.yaml schemas/openapi/$SERVICE_NAME.yaml
cp templates/json-schema-template.json schemas/json/$SERVICE_NAME.json
cp templates/service-manifest-template.json schemas/manifests/$SERVICE_NAME.json

echo "✅ Templates copied! Now edit these 4 files."
```

### Step 2: Fill in Your Details (3 minutes)

Open these 4 files and replace **all `[brackets]`**:

| File | What to Replace | Example |
|------|----------------|---------|
| `services/$SERVICE_NAME/README.md` | `[Service Name]`, `[service-name]`, etc. | "Payment API", "payment-api" |
| `schemas/openapi/$SERVICE_NAME.yaml` | API endpoints, schemas | Your actual endpoints |
| `schemas/json/$SERVICE_NAME.json` | Data models | Your data structures |
| `schemas/manifests/$SERVICE_NAME.json` | Service metadata | Version, owner, dependencies |

**Pro tip**: Use Find & Replace in your editor to replace all placeholders at once!

### Step 3: Update Navigation (1 minute)

Edit **`mkdocs.yml`** and add your service:

```yaml
nav:
  - Microservices:
      - Overview: services/index.md
      - My Service: services/my-service/README.md  # ← Add this line
```

### Step 4: Test & Submit (1 minute)

```bash
# Preview locally
mkdocs serve
# Open http://localhost:8000 and check your service

# Validate (optional but recommended)
npx @redocly/cli lint schemas/openapi/$SERVICE_NAME.yaml

# Create PR
git checkout -b docs/add-$SERVICE_NAME
git add .
git commit -m "docs: add $SERVICE_NAME documentation"
git push origin docs/add-$SERVICE_NAME
gh pr create --title "docs: add $SERVICE_NAME documentation"
```

**Done! 🎉** Your service is documented!

---

## 📋 Checklist

Use this checklist when documenting a service:

- [ ] **Service README** created at `services/my-service/README.md`
- [ ] **OpenAPI spec** created at `schemas/openapi/my-service.yaml`
- [ ] **JSON schema** created at `schemas/json/my-service.json`
- [ ] **Service manifest** created at `schemas/manifests/my-service.json`
- [ ] All `[placeholders]` replaced with actual values
- [ ] Navigation updated in `mkdocs.yml`
- [ ] Service listed in `services/index.md`
- [ ] Tested locally with `mkdocs serve`
- [ ] OpenAPI spec validated (optional)
- [ ] Pull request created

---

## 🎯 What to Document

### Minimum Requirements

Every service needs these 4 essentials:

1. **README** - How to use the service
   - What it does
   - How to run it locally
   - API endpoints
   - Configuration

2. **OpenAPI Spec** - Machine-readable API definition
   - All endpoints
   - Request/response formats
   - Authentication

3. **JSON Schema** - Data model validation
   - Object structures
   - Field types and constraints
   - Examples

4. **Manifest** - Service metadata
   - Version, owner, status
   - Dependencies
   - Deployment info
   - SLAs

### Optional but Recommended

Add these for extra clarity:

- **Architecture diagram** - How the service fits in the system
- **Sequence diagrams** - Key API flows
- **Database schema** - If the service has a database
- **Deployment diagram** - Infrastructure setup

---

## 💡 Common Patterns

### Pattern 1: REST API Service

```bash
# Your service exposes REST endpoints
- Use openapi-template.yaml
- Document all endpoints
- Include authentication
- Add request/response examples
```

### Pattern 2: Integration Service

```bash
# Your service connects to external APIs (like Walmart Integration)
- Document external API dependencies in manifest
- Add smart link logic to README
- Include timeout and retry configurations
- Document backup/fallback strategies
```

### Pattern 3: Internal Service

```bash
# Your service is called by other InCarts services
- Document service-to-service authentication
- List dependent services in manifest
- Add troubleshooting section for common issues
```

---

## 🆘 Quick Troubleshooting

### "I don't know my OpenAPI spec"

**Solution**: Start simple, add details later:

```yaml
paths:
  /my-endpoint:
    get:
      summary: Brief description
      responses:
        '200':
          description: Success
```

You can enhance it over time!

### "I don't have time for diagrams"

**Solution**: Diagrams are optional! Start with just the 4 required files:
- README
- OpenAPI spec
- JSON schema
- Manifest

Add diagrams later when you have time.

### "My service doesn't have a database"

**Solution**: That's fine! In the manifest, just leave the databases array empty:

```json
{
  "dependencies": {
    "databases": []
  }
}
```

### "I'm not sure what to put in the manifest"

**Solution**: Look at existing examples:
- [Walmart Integration Manifest](schemas/manifests/walmart-integration.json)
- [URL Shortener Manifest](schemas/manifests/url-shortener.json)

Copy the structure and fill in what you know. Leave optional fields for later.

---

## 📚 Examples

### Real-World Examples in This Repo

Learn by example - check out these fully documented services:

1. **[Walmart Integration](services/walmart-integration/README.md)**
   - Complex integration service
   - External API dependencies
   - Smart link logic
   - Complete diagrams

2. **[URL Shortener](services/url-shortener/README.md)**
   - REST API service
   - Firestore database
   - Mobile deep linking
   - Campaign tracking

### Copy-Paste Example

Here's a minimal working example for a simple API:

**services/hello-api/README.md**:
```markdown
# Hello API

Simple greeting API service.

## Endpoints

- `GET /hello` - Returns a greeting
- `GET /health` - Health check

## Quick Start

\`\`\`bash
pnpm install
pnpm start
\`\`\`
```

**schemas/openapi/hello-api.yaml**:
```yaml
openapi: 3.0.3
info:
  title: Hello API
  version: 1.0.0
paths:
  /hello:
    get:
      summary: Get greeting
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
```

That's it! You can expand later.

---

## 🚀 Next Steps

After creating basic documentation:

1. **Get feedback** - Submit a PR and ask for review
2. **Add diagrams** - When you have time, add visual documentation
3. **Keep it updated** - Update docs when you change your service
4. **Share with team** - Help others document their services

---

## 📖 More Resources

- **Detailed Guide**: [CONTRIBUTING.md](CONTRIBUTING.md) - Full documentation standards
- **For Developers**: [docs/guides/DEVELOPER_GUIDE.md](docs/guides/DEVELOPER_GUIDE.md) - API documentation guide
- **For DevOps**: [docs/guides/DEVOPS_GUIDE.md](docs/guides/DEVOPS_GUIDE.md) - Infrastructure documentation
- **For Architects**: [docs/guides/ARCHITECT_GUIDE.md](docs/guides/ARCHITECT_GUIDE.md) - Diagram creation guide
- **Tutorial**: [docs/guides/TUTORIAL.md](docs/guides/TUTORIAL.md) - Step-by-step walkthrough

---

## ❓ Need Help?

- **Slack**: [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
- **Issues**: [GitHub Issues](https://github.com/incarts-co/centralized-microservices-docs/issues)
- **Email**: engineering@incarts.com

---

**Remember**: Perfect documentation later is better than no documentation now. Start simple and improve over time! 🎯
