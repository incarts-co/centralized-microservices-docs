# InCarts Microservices Documentation

Welcome to the comprehensive documentation for the InCarts microservices architecture.

## What's Inside

This documentation hub provides everything you need to understand, develop, and deploy InCarts microservices:

### For Developers

- **[Getting Started](guides/getting-started.md)**: Quick start guide for new developers
- **[Local Development](guides/local-development.md)**: Set up your development environment
- **[API Standards](standards/api-design.md)**: Best practices for API design
- **[Code Examples](examples/index.md)**: Common patterns and code samples

### For Integration Teams

- **[Service Directory](../services/index.md)**: All available microservices
- **[API Specifications](../schemas/openapi/index.md)**: OpenAPI/Swagger specs
- **[Data Models](../schemas/json/index.md)**: JSON schemas and validation

### For DevOps/SRE

- **[Deployment Guide](guides/deployment.md)**: How to deploy services
- **[Infrastructure](infrastructure/environments.md)**: Cloud infrastructure setup
- **[Monitoring](infrastructure/monitoring.md)**: Observability and alerting
- **[CI/CD](infrastructure/ci-cd.md)**: Continuous integration and deployment

### For Architects

- **[System Architecture](architecture/overview.md)**: High-level system design
- **[Data Flow](architecture/data-flow.md)**: How data moves through the system
- **[Service Communication](architecture/service-communication.md)**: Inter-service communication patterns
- **[Architecture Diagrams](../diagrams/architecture/README.md)**: Visual representations

## Featured Services

### Active Services

| Service | Description | Documentation |
|---------|-------------|---------------|
| **Walmart Integration** | Connects to Walmart's partner API for product search, inventory sync, and order management | [Docs](../services/walmart-integration/README.md) · [API](../schemas/openapi/walmart-integration.yaml) |
| **URL Shortener** | Smart links, QR redirects, campaign tracking with real-time Walmart/Target availability | [Docs](../services/url-shortener/README.md) · [API](../schemas/openapi/url-shortener.yaml) |
| **Target Integration** | Target API integration service | Coming Soon |
| **Instacart Integration** | Instacart API integration service | Coming Soon |
| **Pages API** | Pages API service | Coming Soon |

## Quick Links

- **[Contributing Guidelines](../CONTRIBUTING.md)**: How to contribute to this documentation
- **[Architecture Overview](architecture/overview.md)**: Understand the system design
- **[API Design Standards](standards/api-design.md)**: Follow our API conventions
- **[Troubleshooting](guides/debugging.md)**: Common issues and solutions

## Documentation Structure

```
├── Architecture         → System-wide design and patterns
├── Services            → Individual microservice docs
├── API Specifications  → OpenAPI, JSON Schemas, Manifests
├── Guides              → How-to tutorials
├── Standards           → Coding conventions
├── Infrastructure      → DevOps and deployment
└── Diagrams            → Visual documentation
```

## Getting Help

- **Slack**: [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
- **Issues**: [GitHub Issues](https://github.com/incarts/centralized-micro-services-docs/issues)
- **Email**: engineering@incarts.com

## Recent Updates

- **January 2025**: Initial documentation structure created
- **January 2025**: Walmart Integration service documentation added

---

**Maintained by**: InCarts Engineering Team
**Last Updated**: January 2025
