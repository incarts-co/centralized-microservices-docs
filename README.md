# InCarts Microservices Documentation

> Centralized technical documentation for all InCarts microservices

This repository contains comprehensive documentation for the InCarts microservices architecture, including machine-readable API specifications, human-readable guides, architectural diagrams, and service metadata.

## Quick Links

- 🚀 **[Quick Start Guide](./QUICK_START.md)** - Document a service in 5 minutes
- 📖 **[Full Tutorial](./docs/guides/TUTORIAL.md)** - Step-by-step walkthrough
- 👨‍💻 **[Developer Guide](./docs/guides/DEVELOPER_GUIDE.md)** - API documentation in 10 minutes
- ⚙️ **[DevOps Guide](./docs/guides/DEVOPS_GUIDE.md)** - Infrastructure documentation
- 🏗️ **[Architect Guide](./docs/guides/ARCHITECT_GUIDE.md)** - Creating system diagrams
- **Documentation Site**: [Deployed MkDocs Site](#) (Coming soon)
- **API Specifications**: [OpenAPI Specs](./schemas/openapi/)
- **Architecture Diagrams**: [System Architecture](./diagrams/architecture/)

## Repository Structure

```
centralized-micro-services-docs/
├── docs/                           # Human-readable documentation
│   ├── architecture/               # System-wide architecture docs
│   ├── guides/                     # How-to guides and tutorials
│   ├── standards/                  # Coding standards and conventions
│   ├── infrastructure/             # DevOps and deployment docs
│   └── examples/                   # Code examples
│
├── services/                       # Individual service documentation
│   ├── walmart-integration/        # Walmart API integration
│   ├── target-integration/         # Target API integration
│   ├── instacart-integration/      # Instacart API integration
│   └── pages-api/                  # Pages API service
│
├── schemas/                        # Machine-readable specifications
│   ├── openapi/                    # OpenAPI/Swagger specs (REST APIs)
│   ├── json/                       # JSON Schema (data models)
│   └── manifests/                  # Service manifests (metadata)
│
├── diagrams/                       # Visual documentation
│   ├── architecture/               # System architecture diagrams
│   ├── sequence/                   # Sequence/flow diagrams
│   ├── database/                   # Database schemas & ER diagrams
│   └── infrastructure/             # Infrastructure & deployment diagrams
│
├── templates/                      # Templates for new services
│   ├── openapi-template.yaml      # OpenAPI spec template
│   ├── json-schema-template.json  # JSON Schema template
│   ├── service-manifest-template.json  # Service manifest template
│   └── service-README-template.md # Service documentation template
│
└── mkdocs.yml                      # MkDocs configuration
```

## Features

### 1. Machine-Readable API Documentation

Each service has comprehensive machine-readable documentation:

- **OpenAPI 3.0 Specifications**: Complete REST API documentation with endpoints, request/response schemas, and authentication
- **JSON Schemas**: Data model validation and contract definitions
- **Service Manifests**: Metadata including dependencies, deployment info, SLAs, and monitoring

### 2. Human-Readable Documentation

- **Service README**: Each service has detailed setup, usage, and troubleshooting guides
- **Architecture Docs**: High-level system design and data flow documentation
- **Guides**: Step-by-step tutorials for common tasks
- **Standards**: Coding conventions and best practices

### 3. Visual Diagrams

All diagrams are created with Mermaid (text-based, version controllable):

- **Architecture Diagrams**: System overview, component interactions, deployment topology
- **Sequence Diagrams**: API call flows, interaction patterns
- **Database Diagrams**: Entity relationships, schema documentation
- **Infrastructure Diagrams**: Cloud resources, networking, deployment

### 4. Static Documentation Site

Built with **MkDocs + Material Theme**:

- Beautiful, searchable documentation site
- Responsive design for mobile and desktop
- Integrated OpenAPI/Swagger UI for API specs
- Dark/light mode support
- Fast navigation with instant loading

## Getting Started

### Choose Your Path

**New to documentation?** Start here:
- 🚀 **[Quick Start Guide](./QUICK_START.md)** - Document any service in 5 minutes

**Want to learn by example?** Try this:
- 📖 **[Tutorial](./docs/guides/TUTORIAL.md)** - Real-world walkthrough using URL Shortener

**Need role-specific guidance?** Pick your guide:
- 👨‍💻 **Developers**: [API Documentation Guide](./docs/guides/DEVELOPER_GUIDE.md)
- ⚙️ **DevOps/SRE**: [Infrastructure Documentation Guide](./docs/guides/DEVOPS_GUIDE.md)
- 🏗️ **Architects**: [Diagram Creation Guide](./docs/guides/ARCHITECT_GUIDE.md)

**Want all the details?** Read the full guide:
- 📚 **[Contributing Guide](./CONTRIBUTING.md)** - Complete documentation standards

### Preview the Documentation Site

#### Prerequisites

- **Python** 3.8+ for MkDocs
- **Node.js** 18+ for validation tools (optional)
- **pnpm** package manager (optional)

#### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/incarts/centralized-micro-services-docs.git
   cd centralized-micro-services-docs
   ```

2. Install MkDocs and dependencies:
   ```bash
   pip install -r requirements.txt
   ```

   Or with pnpm (if using Node-based tooling):
   ```bash
   pnpm install
   ```

3. Serve the documentation locally:
   ```bash
   mkdocs serve
   ```

4. Open your browser to `http://localhost:8000`

### Building the Static Site

```bash
mkdocs build
```

The generated site will be in the `site/` directory, ready for deployment.

## Usage

### Adding a New Service

1. **Create service directory**:
   ```bash
   mkdir -p services/my-new-service
   ```

2. **Copy the template**:
   ```bash
   cp templates/service-README-template.md services/my-new-service/README.md
   ```

3. **Create API specs**:
   ```bash
   cp templates/openapi-template.yaml schemas/openapi/my-new-service.yaml
   cp templates/json-schema-template.json schemas/json/my-new-service.json
   cp templates/service-manifest-template.json schemas/manifests/my-new-service.json
   ```

4. **Fill in the templates** with your service details

5. **Update MkDocs navigation** in `mkdocs.yml`:
   ```yaml
   nav:
     - Microservices:
         - My New Service: services/my-new-service/README.md
   ```

6. **Commit and push**:
   ```bash
   git add .
   git commit -m "docs: add my-new-service documentation"
   git push
   ```

### Updating API Specifications

1. Edit the OpenAPI spec: `schemas/openapi/[service-name].yaml`
2. Validate the spec:
   ```bash
   npx @redocly/cli lint schemas/openapi/[service-name].yaml
   ```
3. Update the JSON schema if data models changed: `schemas/json/[service-name].json`
4. Commit your changes

### Creating Diagrams

We use **Mermaid** for diagrams, which allows text-based, version-controllable diagrams:

```mermaid
graph LR
    A[Client] --> B[API Gateway]
    B --> C[Service]
    C --> D[Database]
```

See the [Mermaid documentation](https://mermaid.js.org/) for syntax and examples.

## Documentation Standards

### OpenAPI Specifications

- Use OpenAPI 3.0.3
- Include complete request/response examples
- Document all error codes and responses
- Add security schemes (JWT, OAuth2, etc.)
- Keep specs in sync with actual implementation

### JSON Schemas

- Use JSON Schema Draft 7
- Include examples for all schemas
- Add descriptions for all properties
- Define required fields explicitly
- Use `additionalProperties: false` for strict validation

### Service Manifests

- Keep all metadata up to date (version, owner, status)
- Document all dependencies (services, databases, external APIs)
- Include deployment configuration
- Specify SLAs and monitoring details
- List contacts and escalation paths

### Documentation Writing

- Use clear, concise language
- Include code examples where helpful
- Add troubleshooting sections for common issues
- Keep documentation in sync with code changes
- Review and update quarterly

## Deployment

The documentation site can be deployed to:

- **GitHub Pages**: Automatic deployment on push to `main`
- **Netlify**: Connect your repository for automatic builds
- **AWS S3 + CloudFront**: Static site hosting with CDN
- **Vercel**: One-click deployment

### GitHub Pages Deployment

```bash
mkdocs gh-deploy
```

This builds the site and pushes to the `gh-pages` branch.

## Available Services

| Service | Description | Status | API Spec |
|---------|-------------|--------|----------|
| [Walmart Integration](./services/walmart-integration/) | Walmart API integration | Active | [OpenAPI](./schemas/openapi/walmart-integration.yaml) |
| [URL Shortener](./services/url-shortener/) | Smart links, QR redirects, campaign tracking | Active | [OpenAPI](./schemas/openapi/url-shortener.yaml) |
| [Target Integration](./services/target-integration/) | Target API integration | Development | - |
| [Instacart Integration](./services/instacart-integration/) | Instacart API integration | Development | - |
| [Pages API](./services/pages-api/) | Pages API service | Development | - |

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on contributing to this documentation.

## Tooling

### MkDocs Plugins

- **Material Theme**: Modern, responsive design
- **Mermaid2**: Diagram rendering
- **Swagger UI Tag**: Interactive API documentation
- **Search**: Full-text search across all docs
- **Git Revision Date**: Show last update timestamps

### Validation Tools

- **Redocly CLI**: OpenAPI spec validation and linting
- **AJV**: JSON Schema validation
- **markdownlint**: Markdown linting

## Maintenance

### Regular Tasks

- **Weekly**: Review and update service status
- **Monthly**: Validate all OpenAPI specs match implementations
- **Quarterly**: Review and update architecture diagrams
- **As needed**: Update when services are added/modified

### Automated Checks

- **CI/CD**: GitHub Actions validates all specs on PR
- **Link Checker**: Verifies all internal and external links
- **Spell Check**: Catches typos in documentation

## Support

- **Slack**: [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
- **Issues**: [GitHub Issues](https://github.com/incarts/centralized-micro-services-docs/issues)
- **Email**: engineering@incarts.com

## License

Proprietary - InCarts Internal Use Only

---

**Last Updated**: January 2025
**Maintained By**: InCarts Engineering Team
