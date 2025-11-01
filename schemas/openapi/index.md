# OpenAPI Specifications

This directory contains OpenAPI 3.0 specifications for all InCarts microservices REST APIs.

## What is OpenAPI?

OpenAPI (formerly Swagger) is a specification for describing REST APIs. Our OpenAPI specs provide:

- Complete API endpoint documentation
- Request and response schemas
- Authentication requirements
- Example requests and responses
- Interactive API testing with Swagger UI

## Available API Specifications

| Service | Version | Spec File | Swagger UI |
|---------|---------|-----------|------------|
| **[Walmart Integration](walmart-integration.yaml)** | 1.2.0 | [YAML](walmart-integration.yaml) | [Try it](https://api.incarts.com/walmart/docs) |
| **Target Integration** | - | Coming Soon | - |
| **Instacart Integration** | - | Coming Soon | - |
| **Pages API** | - | Coming Soon | - |

## Using OpenAPI Specs

### View in Swagger UI

Each service exposes its API documentation at `/docs`:

- **Development**: `http://localhost:3001/docs`
- **Staging**: `https://staging-api.incarts.com/[service]/docs`
- **Production**: `https://api.incarts.com/[service]/docs`

### Import into Postman

1. Open Postman
2. Click **Import** → **File**
3. Select the `.yaml` file
4. Postman will create a collection with all endpoints

### Generate Client SDKs

Use OpenAPI Generator to create client libraries:

```bash
# Install OpenAPI Generator
npm install -g @openapitools/openapi-generator-cli

# Generate TypeScript client
openapi-generator-cli generate \
  -i schemas/openapi/walmart-integration.yaml \
  -g typescript-axios \
  -o clients/typescript/walmart

# Generate Python client
openapi-generator-cli generate \
  -i schemas/openapi/walmart-integration.yaml \
  -g python \
  -o clients/python/walmart
```

### Validate Specs

```bash
# Install Redocly CLI
npm install -g @redocly/cli

# Lint OpenAPI spec
redocly lint schemas/openapi/walmart-integration.yaml

# Bundle spec (resolve $ref)
redocly bundle schemas/openapi/walmart-integration.yaml \
  -o bundled.yaml
```

## OpenAPI Specification Standards

### Required Sections

Every OpenAPI spec must include:

1. **Info**:
   - Title and description
   - Version number
   - Contact information

2. **Servers**:
   - Development, staging, and production URLs

3. **Security Schemes**:
   - Authentication methods (JWT, OAuth2, API Key)

4. **Paths**:
   - All API endpoints
   - HTTP methods (GET, POST, PUT, DELETE, PATCH)
   - Parameters (path, query, header, body)
   - Responses (success and error cases)

5. **Components**:
   - Reusable schemas
   - Security definitions
   - Response templates
   - Parameter definitions

### Best Practices

- **Use semantic versioning**: `1.0.0`, `1.1.0`, `2.0.0`
- **Provide examples**: Include request and response examples
- **Document errors**: Define all possible error responses
- **Use $ref for reusability**: Reference common schemas
- **Add descriptions**: Explain what each endpoint does
- **Tag endpoints**: Group related endpoints with tags

### Example Structure

```yaml
openapi: 3.0.3
info:
  title: My Service API
  version: 1.0.0
  description: Description of my service

servers:
  - url: https://api.incarts.com/my-service
    description: Production

tags:
  - name: Products
    description: Product operations

paths:
  /api/v1/products:
    get:
      summary: List products
      operationId: listProducts
      tags: [Products]
      parameters:
        - name: page
          in: query
          schema:
            type: integer
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProductList'

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer

  schemas:
    ProductList:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/Product'
```

## Tooling

### Editors

- **[Swagger Editor](https://editor.swagger.io/)**: Online OpenAPI editor
- **VS Code Extensions**:
  - Swagger Viewer
  - OpenAPI (Swagger) Editor
- **[Stoplight Studio](https://stoplight.io/studio)**: Visual API design tool

### Validation & Linting

- **[Redocly CLI](https://redocly.com/docs/cli/)**: Lint and bundle OpenAPI specs
- **[Spectral](https://stoplight.io/open-source/spectral)**: Custom linting rules
- **[OpenAPI Validator](https://github.com/IBM/openapi-validator)**: IBM's validator

### Documentation Generators

- **[Redoc](https://redocly.github.io/redoc/)**: Beautiful API documentation
- **[Swagger UI](https://swagger.io/tools/swagger-ui/)**: Interactive API explorer
- **[Docusaurus OpenAPI](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs)**: Generate docs site

## Keeping Specs in Sync

### Manual Updates

When you modify an API:

1. Update the OpenAPI spec
2. Update the JSON schema (if data models changed)
3. Update the service README
4. Validate the spec: `redocly lint schemas/openapi/[service].yaml`
5. Test endpoints to ensure spec matches implementation
6. Commit changes with API version bump if breaking

### Automated Generation

For TypeScript/Node.js services, use decorators to auto-generate specs:

```typescript
import { Get, Post, Body, Query } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse } from '@nestjs/swagger';

@ApiTags('products')
export class ProductsController {
  @Get()
  @ApiOperation({ summary: 'List products' })
  @ApiResponse({ status: 200, description: 'Success', type: [Product] })
  async list(@Query('page') page: number) {
    // Implementation
  }
}
```

### CI/CD Validation

Our CI pipeline automatically:

- Validates all OpenAPI specs on every PR
- Checks for breaking changes
- Generates diff reports
- Fails build if specs are invalid

## Related Documentation

- [JSON Schemas](../json/index.md) - Data model validation
- [Service Manifests](../manifests/index.md) - Service metadata
- [API Design Standards](../../docs/standards/api-design.md) - API best practices
- [Service Documentation](../../services/index.md) - Individual service docs

## Contributing

See the [Contributing Guide](../../CONTRIBUTING.md) for instructions on adding or updating OpenAPI specifications.
