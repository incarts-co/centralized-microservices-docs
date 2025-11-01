# Contributing to InCarts Microservices Documentation

Thank you for contributing to the InCarts microservices documentation! This guide will help you add and maintain high-quality documentation.

## Table of Contents

- [Quick Start](#quick-start)
- [Documentation Standards](#documentation-standards)
- [Adding a New Service](#adding-a-new-service)
- [Updating Existing Documentation](#updating-existing-documentation)
- [Creating Diagrams](#creating-diagrams)
- [Validation and Testing](#validation-and-testing)
- [Pull Request Process](#pull-request-process)
- [Style Guide](#style-guide)

## Quick Start

1. **Fork and clone** the repository
2. **Create a feature branch**: `git checkout -b docs/add-service-name`
3. **Make your changes** following the standards below
4. **Test locally**: `mkdocs serve`
5. **Submit a pull request**

## Documentation Standards

### General Principles

- **Accuracy**: Documentation must match the actual implementation
- **Completeness**: Include all necessary information for users to succeed
- **Clarity**: Use simple, clear language; avoid jargon when possible
- **Consistency**: Follow existing patterns and templates
- **Maintainability**: Make it easy for others to update

### File Naming Conventions

- Use **lowercase** with **hyphens** for file names: `my-service-name.md`
- Use descriptive names: `walmart-product-search.md` not `flow1.md`
- Match service names across all files:
  - Service: `services/walmart-integration/`
  - OpenAPI: `schemas/openapi/walmart-integration.yaml`
  - JSON Schema: `schemas/json/walmart-integration.json`
  - Manifest: `schemas/manifests/walmart-integration.json`

### Required Documentation Elements

Every service MUST have:

1. **Service README** (`services/[service-name]/README.md`)
   - Overview and purpose
   - Getting started guide
   - API documentation references
   - Dependencies and configuration
   - Troubleshooting section

2. **OpenAPI Specification** (`schemas/openapi/[service-name].yaml`)
   - Complete API endpoint definitions
   - Request/response schemas
   - Authentication and authorization
   - Error responses

3. **JSON Schema** (`schemas/json/[service-name].json`)
   - Data model definitions
   - Validation rules
   - Examples for each schema

4. **Service Manifest** (`schemas/manifests/[service-name].json`)
   - Service metadata (owner, version, status)
   - Dependencies (services, databases, external APIs)
   - Deployment configuration
   - Monitoring and SLA information

## Adding a New Service

### Step 1: Create Service Directory

```bash
mkdir -p services/my-service-name
```

### Step 2: Copy Templates

```bash
# Service README
cp templates/service-README-template.md services/my-service-name/README.md

# OpenAPI Spec
cp templates/openapi-template.yaml schemas/openapi/my-service-name.yaml

# JSON Schema
cp templates/json-schema-template.json schemas/json/my-service-name.json

# Service Manifest
cp templates/service-manifest-template.json schemas/manifests/my-service-name.json
```

### Step 3: Fill in the Templates

Replace all placeholder text marked with `[brackets]`:

- `[Service Name]` → Your service's display name
- `[service-name]` → Your service's slug/identifier
- `[Resource]` → Your primary resource type
- etc.

**Important**: Search for and replace ALL placeholders. Don't leave any `[brackets]` in the final documentation.

### Step 4: Add Diagrams (Optional but Recommended)

Create diagrams in the appropriate directory:

```bash
# Architecture diagram
touch diagrams/architecture/my-service-name.md

# Sequence diagram
touch diagrams/sequence/my-service-flow.md

# Database schema
touch diagrams/database/my-service-schema.md

# Infrastructure diagram
touch diagrams/infrastructure/my-service-deployment.md
```

Use Mermaid syntax for all diagrams (see [Creating Diagrams](#creating-diagrams)).

### Step 5: Update MkDocs Navigation

Edit `mkdocs.yml` and add your service to the navigation:

```yaml
nav:
  - Microservices:
      - Overview: services/index.md
      - My Service: services/my-service-name/README.md
  - API Specifications:
      - OpenAPI Specs:
          - My Service: schemas/openapi/my-service-name.yaml
```

### Step 6: Validate and Test

```bash
# Validate OpenAPI spec
npx @redocly/cli lint schemas/openapi/my-service-name.yaml

# Test MkDocs build
mkdocs build

# Serve locally to preview
mkdocs serve
```

### Step 7: Submit Pull Request

```bash
git add .
git commit -m "docs: add my-service-name documentation"
git push origin docs/add-my-service-name
```

Then create a pull request on GitHub.

## Updating Existing Documentation

### When to Update Documentation

- **Immediately** when API endpoints change
- **Before release** when adding new features
- **After deployment** to update deployment details
- **Quarterly** as part of documentation review

### Update Checklist

- [ ] Update service README if functionality changed
- [ ] Update OpenAPI spec if API changed
- [ ] Update JSON schema if data models changed
- [ ] Update service manifest if version/dependencies changed
- [ ] Update diagrams if architecture changed
- [ ] Add changelog entry
- [ ] Test documentation builds successfully

### Version Control

- Use semantic versioning for services: `1.2.3`
- Update version in:
  - Service manifest (`version` field)
  - OpenAPI spec (`info.version`)
  - Service README (header section)

## Creating Diagrams

We use **Mermaid** for all diagrams because:

- Text-based (version controllable)
- Renders beautifully in MkDocs
- Easy to update
- Consistent styling

### Architecture Diagrams

```markdown
## System Architecture

```mermaid
graph TB
    A[Client] --> B[API Gateway]
    B --> C[Service]
    C --> D[Database]
    C --> E[External API]
```
\```

### Sequence Diagrams

```markdown
## API Flow

```mermaid
sequenceDiagram
    Client->>API: GET /products
    API->>Database: Query products
    Database-->>API: Results
    API-->>Client: 200 OK
```
\```

### Database Schema

```markdown
## Database Schema

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        uuid id PK
        string email
        string name
    }
    ORDER {
        uuid id PK
        uuid user_id FK
        decimal total
    }
```
\```

### Infrastructure Diagrams

```markdown
## Deployment

```mermaid
graph TB
    subgraph "AWS Cloud"
        ALB[Load Balancer]
        EC2[EC2 Instances]
        RDS[(Database)]
    end

    Users --> ALB
    ALB --> EC2
    EC2 --> RDS
```
\```

See the [Mermaid documentation](https://mermaid.js.org/) for more examples.

## Validation and Testing

### OpenAPI Validation

```bash
# Lint OpenAPI spec
npx @redocly/cli lint schemas/openapi/my-service.yaml

# Bundle all specs (optional)
npx @redocly/cli bundle schemas/openapi/my-service.yaml -o bundle.yaml
```

### JSON Schema Validation

```bash
# Install AJV CLI
pnpm install -g ajv-cli

# Validate JSON Schema
ajv validate -s schemas/json/my-service.json -d example-data.json
```

### Markdown Linting

```bash
# Install markdownlint
pnpm install -g markdownlint-cli

# Lint markdown files
markdownlint '**/*.md' --ignore node_modules
```

### Local Preview

```bash
# Start local server
mkdocs serve

# Open http://localhost:8000 in browser
# Check all pages render correctly
# Verify navigation works
# Test search functionality
```

### Link Checking

```bash
# Install markdown-link-check
pnpm install -g markdown-link-check

# Check for broken links
find . -name "*.md" -exec markdown-link-check {} \;
```

## Pull Request Process

### Before Submitting

1. **Test locally**: Ensure `mkdocs serve` works without errors
2. **Validate specs**: Run linters on OpenAPI and JSON schemas
3. **Check links**: Verify all internal links work
4. **Review changes**: Read through your documentation as a user would
5. **Update changelog**: Add entry to service CHANGELOG.md if applicable

### PR Title Format

```
docs: brief description of changes

Examples:
docs: add walmart-integration service documentation
docs: update target-integration API endpoints
docs: fix broken links in architecture diagrams
docs: improve getting-started guide
```

### PR Description Template

```markdown
## Summary
Brief description of what this PR adds or changes

## Checklist
- [ ] Service README added/updated
- [ ] OpenAPI spec added/updated
- [ ] JSON schema added/updated
- [ ] Service manifest added/updated
- [ ] Diagrams added/updated (if applicable)
- [ ] MkDocs navigation updated
- [ ] All specs validated successfully
- [ ] Documentation builds without errors
- [ ] Tested locally with `mkdocs serve`

## Related Issues
Closes #123
```

### Review Process

1. **Automated checks** run on your PR
   - OpenAPI validation
   - Markdown linting
   - MkDocs build test
   - Link checking

2. **Peer review** by documentation maintainers
   - Accuracy of technical content
   - Completeness of documentation
   - Adherence to style guide
   - Clarity and readability

3. **Approval and merge**
   - At least one approval required
   - All checks must pass
   - Squash and merge preferred

## Style Guide

### Writing Style

- **Active voice**: "The service processes requests" not "Requests are processed"
- **Present tense**: "The API returns data" not "The API will return data"
- **Second person**: "You can configure..." not "One can configure..." or "We can configure..."
- **Concise**: Remove unnecessary words
- **Specific**: Use concrete examples

### Code Examples

- Use **syntax highlighting** with language tags:
  ```bash
  # Good
  npm install
  ```

- Include **comments** for complex code:
  ```javascript
  // Fetch user data with authentication
  const response = await fetch('/api/users', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
  ```

- Show **complete examples** when possible (not fragments)

### Formatting

- **Headers**: Use sentence case ("Getting started" not "Getting Started")
- **Lists**: Use `-` for unordered lists, `1.` for ordered lists
- **Emphasis**: Use `**bold**` for important terms, `*italic*` sparingly
- **Code**: Use `backticks` for inline code, file names, commands
- **Links**: Use descriptive link text: `[OpenAPI spec](./spec.yaml)` not `[click here](./spec.yaml)`

### Tables

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Value    | Value    | Value    |
```

### Admonitions (Callouts)

MkDocs Material supports admonitions for important notes:

```markdown
!!! note
    This is a note with important information.

!!! warning
    This is a warning about potential issues.

!!! tip
    This is a helpful tip for users.
```

## Best Practices

### Do's ✅

- Keep documentation in sync with code
- Use templates for consistency
- Include examples and code snippets
- Add troubleshooting sections
- Update version numbers
- Test all commands and code examples
- Link to related documentation
- Use diagrams to explain complex concepts

### Don'ts ❌

- Don't leave placeholder text (`[Service Name]`)
- Don't copy-paste without reviewing and customizing
- Don't add documentation for unreleased features
- Don't use screenshots (they become outdated quickly)
- Don't duplicate information (link to it instead)
- Don't assume prior knowledge (explain or link to explanations)

## Questions?

- **Slack**: [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
- **Issues**: [GitHub Issues](https://github.com/incarts/centralized-micro-services-docs/issues)
- **Email**: engineering@incarts.com

---

Thank you for helping maintain high-quality documentation for InCarts!
