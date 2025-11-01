# Service Manifests

Machine-readable service metadata and configuration for all InCarts microservices.

## What is a Service Manifest?

A service manifest is a JSON document that contains comprehensive metadata about a microservice, including:

- Service identification (name, version, owner)
- Runtime and technology stack
- Dependencies (databases, APIs, other services)
- Deployment configuration
- Monitoring and observability settings
- Security and compliance information
- SLA and performance targets

## Purpose

Service manifests provide a **single source of truth** for:

- **Service Discovery**: Finding services and understanding their capabilities
- **Dependency Management**: Tracking inter-service dependencies
- **Deployment Automation**: Automated infrastructure provisioning
- **Monitoring Setup**: Automatic alert and dashboard configuration
- **Documentation**: Centralized service metadata
- **Compliance**: Tracking security and regulatory requirements

## Available Manifests

| Service | Version | Manifest File | Status |
|---------|---------|--------------|--------|
| **[Walmart Integration](walmart-integration.json)** | 1.2.0 | [JSON](walmart-integration.json) | ✅ Active |
| **Target Integration** | - | Coming Soon | 🚧 Development |
| **Instacart Integration** | - | Coming Soon | 🚧 Development |

## Using Service Manifests

### Query Service Information

```bash
# Get all active services
jq '.[] | select(.service.status == "active")' schemas/manifests/*.json

# Find services owned by a specific team
jq 'select(.service.owner.team == "Integrations Team")' \
  schemas/manifests/*.json

# List all services with their versions
jq '{name: .service.name, version: .service.version}' \
  schemas/manifests/*.json
```

### Generate Service Catalog

```javascript
const fs = require('fs');
const path = require('path');

const manifestDir = './schemas/manifests';
const manifests = fs.readdirSync(manifestDir)
  .filter(f => f.endsWith('.json'))
  .map(f => require(path.join(manifestDir, f)));

const serviceCatalog = manifests.map(m => ({
  name: m.service.name,
  version: m.service.version,
  status: m.service.status,
  owner: m.service.owner.team,
  apiUrl: m.api.baseUrl,
  repository: m.repository.url
}));

console.table(serviceCatalog);
```

### Automated Deployment

Use manifests to automate infrastructure provisioning:

```javascript
const manifest = require('./schemas/manifests/walmart-integration.json');

// Generate Kubernetes deployment
const k8sDeployment = {
  apiVersion: 'apps/v1',
  kind: 'Deployment',
  metadata: {
    name: manifest.service.name,
    labels: {
      app: manifest.service.name,
      version: manifest.service.version
    }
  },
  spec: {
    replicas: manifest.deployment.orchestration.replicas.min,
    template: {
      spec: {
        containers: [{
          name: manifest.service.name,
          image: `${manifest.deployment.containerization.dockerImage}:${manifest.service.version}`,
          ports: [{ containerPort: manifest.api.port }]
        }]
      }
    }
  }
};
```

## Manifest Schema

### Top-Level Sections

1. **service**: Basic service information
2. **repository**: Source code and CI/CD
3. **runtime**: Technology stack
4. **api**: API configuration
5. **dependencies**: External dependencies
6. **deployment**: Deployment configuration
7. **monitoring**: Observability settings
8. **security**: Security configuration
9. **sla**: Service level agreements
10. **documentation**: Links to docs
11. **contacts**: Team and on-call info
12. **metadata**: Additional metadata

### Required Fields

```json
{
  "service": {
    "name": "string (required)",
    "displayName": "string (required)",
    "description": "string (required)",
    "version": "string (required)",
    "status": "enum (required): active | development | deprecated"
  }
}
```

### Complete Example

See [walmart-integration.json](walmart-integration.json) for a complete, real-world example.

## Manifest Standards

### Naming Conventions

- **Service Name**: Lowercase with hyphens: `walmart-integration`
- **Display Name**: Title case: `Walmart Integration Service`
- **File Name**: Match service name: `walmart-integration.json`

### Version Format

Use semantic versioning: `MAJOR.MINOR.PATCH`

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

Examples: `1.0.0`, `1.2.5`, `2.0.0`

### Status Values

- `active`: Production-ready, actively maintained
- `development`: Under development, not yet in production
- `beta`: Feature-complete, testing in staging
- `deprecated`: Still running but no longer recommended
- `retired`: No longer in use

### Owner Information

```json
{
  "owner": {
    "team": "Team Name",
    "email": "team@incarts.com",
    "slack": "#team-channel"
  }
}
```

## Common Use Cases

### 1. Service Discovery

Find all services that depend on a specific database:

```bash
jq 'select(.dependencies.databases[]?.name == "postgres")' \
  schemas/manifests/*.json
```

### 2. Dependency Mapping

Generate a dependency graph:

```javascript
const manifests = loadAllManifests();

const dependencies = manifests.map(m => ({
  service: m.service.name,
  dependsOn: m.dependencies.services.map(s => s.name)
}));

// Use with visualization libraries like D3.js or Cytoscape
```

### 3. Alert Configuration

Auto-configure monitoring alerts:

```javascript
const manifest = require('./walmart-integration.json');

// Generate PagerDuty alert rules
const alerts = Object.entries(manifest.monitoring.alerts).map(([name, config]) => ({
  name: `${manifest.service.name}-${name}`,
  condition: config.threshold,
  severity: config.severity,
  escalation: manifest.contacts.escalation
}));
```

### 4. Compliance Reporting

Generate compliance reports:

```javascript
const manifest = require('./walmart-integration.json');

const complianceReport = {
  service: manifest.service.name,
  gdpr: manifest.compliance?.gdpr || false,
  pci: manifest.compliance?.pci || false,
  encryption: {
    inTransit: manifest.security.encryption.inTransit,
    atRest: manifest.security.encryption.atRest
  },
  dataRetention: manifest.compliance?.dataRetention || {}
};
```

## Validation

### JSON Schema Validation

Validate manifests against a schema:

```bash
# Create a manifest schema (manifest-schema.json)
# Then validate:
ajv validate -s manifest-schema.json \
  -d schemas/manifests/walmart-integration.json
```

### Custom Validation

```javascript
const manifest = require('./walmart-integration.json');

// Validate required fields
function validateManifest(manifest) {
  const errors = [];

  if (!manifest.service.name) {
    errors.push('Missing service.name');
  }

  if (!manifest.service.version.match(/^\d+\.\d+\.\d+$/)) {
    errors.push('Invalid version format (must be semver)');
  }

  if (!manifest.service.owner.email) {
    errors.push('Missing owner email');
  }

  return errors;
}
```

## Updating Manifests

### When to Update

Update the manifest when:

- Service version changes
- Dependencies are added/removed
- Deployment configuration changes
- Team ownership changes
- SLA targets are updated
- Contact information changes

### Update Process

1. **Edit the manifest**: Update relevant fields
2. **Validate**: Run JSON validation
3. **Test**: Ensure no breaking changes
4. **Commit**: Include in version control
5. **Deploy**: Update service registry if using one

### Automated Updates

Use CI/CD to auto-update manifests:

```yaml
# .github/workflows/update-manifest.yml
name: Update Manifest

on:
  release:
    types: [published]

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Update version
        run: |
          jq '.service.version = "${{ github.event.release.tag_name }}"' \
            schemas/manifests/walmart-integration.json > temp.json
          mv temp.json schemas/manifests/walmart-integration.json
      - name: Commit changes
        run: |
          git config user.name "GitHub Actions"
          git commit -am "chore: update manifest version"
          git push
```

## Service Registry Integration

Manifests can be used with service registries like:

- **Consul**: Store manifests as service metadata
- **etcd**: Use as configuration source
- **AWS Service Catalog**: Auto-generate catalog entries
- **Internal Service Portal**: Display service information

## Best Practices

1. **Keep it updated**: Review and update quarterly
2. **Be specific**: Provide accurate dependency versions
3. **Include contacts**: Always have up-to-date on-call info
4. **Document SLAs**: Set realistic performance targets
5. **Link to docs**: Reference detailed documentation
6. **Version control**: Track manifest changes in git
7. **Validate regularly**: Use automated validation in CI/CD

## Tooling

### Visualization

Generate service dependency graphs from manifests using:

- [Mermaid](https://mermaid.js.org/)
- [D3.js](https://d3js.org/)
- [Cytoscape](https://js.cytoscape.org/)

### Analysis

Analyze manifests with:

- [jq](https://stedolan.github.io/jq/) - Command-line JSON processor
- Custom scripts in Python/Node.js
- SQL databases (import manifests for querying)

## Related Documentation

- [OpenAPI Specifications](../openapi/index.md) - REST API specs
- [JSON Schemas](../json/index.md) - Data model validation
- [Service Directory](../../services/index.md) - All services
- [Architecture Overview](../../docs/architecture/overview.md)

## Contributing

See the [Contributing Guide](../../CONTRIBUTING.md) for instructions on creating or updating service manifests.

---

**Questions?** Reach out in [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
