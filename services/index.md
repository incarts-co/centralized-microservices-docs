# Microservices Directory

Complete directory of all InCarts microservices, their status, and documentation.

## Active Services

### Integration Services

Services that connect InCarts to external e-commerce platforms and APIs.

| Service | Version | Status | Description | Documentation |
|---------|---------|--------|-------------|---------------|
| **[Walmart Integration](walmart-integration/README.md)** | 1.2.0 | ✅ Active | Walmart Partner API integration for product search, inventory sync, and orders | [README](walmart-integration/README.md) · [API](../schemas/openapi/walmart-integration.yaml) · [Diagrams](../diagrams/architecture/walmart-integration.md) |
| **Target Integration** | - | 🚧 Development | Target API integration service | Coming Soon |
| **Instacart Integration** | - | 🚧 Development | Instacart API integration service | Coming Soon |

### API Services

Core API services for the InCarts platform.

| Service | Version | Status | Description | Documentation |
|---------|---------|--------|-------------|---------------|
| **[URL Shortener](url-shortener/README.md)** | 1.4.5 | ✅ Active | Smart links, QR redirects, campaign tracking with Walmart/Target availability checking | [README](url-shortener/README.md) · [API](../schemas/openapi/url-shortener.yaml) · [Manifest](../schemas/manifests/url-shortener.json) |
| **Pages API** | - | 🚧 Development | Pages API service | Coming Soon |

## Service Status Legend

- ✅ **Active**: Production-ready and actively maintained
- 🚧 **Development**: Under active development
- 🔄 **Beta**: Feature-complete, testing in staging
- ⚠️ **Deprecated**: No longer recommended for new projects
- 🚫 **Retired**: No longer in use

## Adding Your Service

To add a new service to this directory:

1. Create documentation following the [Contributing Guide](../CONTRIBUTING.md)
2. Include all required files:
   - Service README
   - OpenAPI specification
   - JSON schema
   - Service manifest
3. Update this index page with your service details
4. Submit a pull request

## Service Templates

Use these templates to create documentation for a new service:

- [Service README Template](../templates/service-README-template.md)
- [OpenAPI Template](../templates/openapi-template.yaml)
- [JSON Schema Template](../templates/json-schema-template.json)
- [Service Manifest Template](../templates/service-manifest-template.json)

## Quick Reference

### By Technology Stack

| Stack | Services |
|-------|----------|
| **Node.js + Express** | Walmart Integration, Target Integration |
| **Next.js** | Pages API |
| **Python + FastAPI** | - |

### By Team Ownership

| Team | Services |
|------|----------|
| **Integrations Team** | Walmart Integration, Target Integration, Instacart Integration |
| **API Team** | Pages API |

### By External Dependencies

| External Service | InCarts Services |
|-----------------|------------------|
| **Walmart Partner API** | Walmart Integration |
| **Target API** | Target Integration |
| **Instacart API** | Instacart Integration |

## Support

For questions about a specific service, refer to the service's README for contact information and on-call schedules.

For general documentation questions:
- **Slack**: [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
- **Email**: engineering@incarts.com
