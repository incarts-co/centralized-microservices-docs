# Developer's Guide: Documenting Your API in 10 Minutes

> **For**: Backend/Frontend developers who need to document their APIs quickly

## Why Document Your API?

- ✅ **Frontend knows what to call** - No more "what's the endpoint?" messages
- ✅ **QA knows what to test** - Clear expectations for each endpoint
- ✅ **Other teams can integrate** - Self-service API integration
- ✅ **Auto-generate client SDKs** - Use OpenAPI to generate code
- ✅ **Interactive testing** - Swagger UI for quick testing

## The 10-Minute Process

### Minute 1-2: Set Up

```bash
# Copy the OpenAPI template
SERVICE_NAME="your-service-name"
cp templates/openapi-template.yaml schemas/openapi/$SERVICE_NAME.yaml
```

### Minute 3-5: Document Endpoints

Open `schemas/openapi/$SERVICE_NAME.yaml` and add your endpoints:

```yaml
paths:
  /api/v1/users:
    get:
      summary: List all users
      operationId: listUsers
      tags:
        - Users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
```

### Minute 6-8: Define Data Models

```yaml
components:
  schemas:
    User:
      type: object
      required:
        - id
        - email
        - name
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        name:
          type: string
        createdAt:
          type: string
          format: date-time
```

### Minute 9: Add Authentication

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

# Then on endpoints:
paths:
  /api/v1/users:
    get:
      security:
        - bearerAuth: []
```

### Minute 10: Test It

```bash
# Validate your spec
npx @redocly/cli lint schemas/openapi/$SERVICE_NAME.yaml

# Preview in Swagger UI
# (If your service has Swagger UI set up)
curl http://localhost:8080/docs/api/
```

**Done!** You now have documented API endpoints.

---

## Pro Tips for Developers

### Tip 1: Start with What You Know

Don't try to document everything perfectly. Start with:

1. **Main endpoints** - The 3-5 most important endpoints
2. **Request formats** - What data do you expect?
3. **Response formats** - What data do you return?
4. **Error codes** - What errors can happen?

Add more details later!

### Tip 2: Copy from Similar Endpoints

If you have a CRUD API, document one endpoint fully, then copy-paste for others:

```yaml
# Document GET /users fully
/api/v1/users:
  get: { ... }

# Copy-paste for GET /products
/api/v1/products:
  get: { ... }  # Just change the schema reference
```

### Tip 3: Use Examples

Examples help everyone understand your API:

```yaml
responses:
  '200':
    description: Success
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/User'
        example:
          id: "550e8400-e29b-41d4-a716-446655440000"
          email: "john@example.com"
          name: "John Doe"
          createdAt: "2025-01-13T10:30:00Z"
```

### Tip 4: Document Errors

Don't forget error responses:

```yaml
responses:
  '400':
    description: Bad Request
    content:
      application/json:
        schema:
          type: object
          properties:
            error:
              type: string
            details:
              type: string
        example:
          error: "VALIDATION_ERROR"
          details: "Email is required"

  '401':
    description: Unauthorized

  '404':
    description: Not Found

  '500':
    description: Internal Server Error
```

---

## Common Patterns

### Pattern 1: Paginated List Endpoint

```yaml
/api/v1/items:
  get:
    summary: List items with pagination
    parameters:
      - name: page
        in: query
        schema:
          type: integer
          default: 1
      - name: limit
        in: query
        schema:
          type: integer
          default: 20
          maximum: 100
    responses:
      '200':
        content:
          application/json:
            schema:
              type: object
              properties:
                data:
                  type: array
                  items:
                    $ref: '#/components/schemas/Item'
                pagination:
                  type: object
                  properties:
                    page: { type: integer }
                    limit: { type: integer }
                    total: { type: integer }
                    totalPages: { type: integer }
```

### Pattern 2: Create Endpoint

```yaml
/api/v1/items:
  post:
    summary: Create new item
    requestBody:
      required: true
      content:
        application/json:
          schema:
            type: object
            required:
              - name
              - price
            properties:
              name: { type: string }
              price: { type: number }
    responses:
      '201':
        description: Created
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Item'
      '400':
        description: Validation error
```

### Pattern 3: Update Endpoint

```yaml
/api/v1/items/{id}:
  put:
    summary: Update item
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ItemUpdate'
    responses:
      '200':
        description: Updated
      '404':
        description: Not found
```

### Pattern 4: Delete Endpoint

```yaml
/api/v1/items/{id}:
  delete:
    summary: Delete item
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
    responses:
      '204':
        description: Deleted (no content)
      '404':
        description: Not found
```

---

## Auto-Generate from Code

If you use frameworks with decorators/annotations, you can auto-generate OpenAPI specs:

### NestJS (TypeScript)

```typescript
import { ApiProperty, ApiTags } from '@nestjs/swagger';

@ApiTags('users')
export class UsersController {
  @Get()
  @ApiOperation({ summary: 'List users' })
  @ApiResponse({ status: 200, type: [User] })
  async list() {
    // ...
  }
}

export class User {
  @ApiProperty({ example: '550e8400-e29b-41d4-a716-446655440000' })
  id: string;

  @ApiProperty({ example: 'john@example.com' })
  email: string;
}
```

Then generate spec:
```bash
npm run build
# Swagger UI available at /api/docs
```

### FastAPI (Python)

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    id: str
    email: str
    name: str

@app.get("/users", response_model=list[User])
async def list_users():
    return []
```

FastAPI auto-generates OpenAPI at `/docs`.

### Express (Node.js)

Use `swagger-jsdoc`:

```javascript
/**
 * @swagger
 * /users:
 *   get:
 *     summary: List users
 *     responses:
 *       200:
 *         description: Success
 */
app.get('/users', (req, res) => {
  // ...
});
```

---

## Quick Reference: HTTP Methods

| Method | Purpose | Request Body | Response |
|--------|---------|--------------|----------|
| `GET` | Retrieve data | ❌ No | Data object/array |
| `POST` | Create new resource | ✅ Yes | Created resource (201) |
| `PUT` | Update entire resource | ✅ Yes | Updated resource |
| `PATCH` | Partial update | ✅ Yes | Updated resource |
| `DELETE` | Remove resource | ❌ No | No content (204) |

---

## Quick Reference: Response Codes

| Code | Meaning | When to Use |
|------|---------|-------------|
| `200` | OK | Successful GET, PUT, PATCH |
| `201` | Created | Successful POST |
| `204` | No Content | Successful DELETE |
| `400` | Bad Request | Invalid input data |
| `401` | Unauthorized | Missing/invalid auth |
| `403` | Forbidden | Not allowed (even with auth) |
| `404` | Not Found | Resource doesn't exist |
| `409` | Conflict | Resource already exists |
| `422` | Unprocessable Entity | Validation error |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Server-side error |
| `503` | Service Unavailable | Service down/maintenance |

---

## Checklist for API Documentation

- [ ] All endpoints listed in OpenAPI spec
- [ ] Request parameters documented (path, query, header, body)
- [ ] Response schemas defined for success cases
- [ ] Error responses documented (400, 401, 404, 500)
- [ ] Authentication method specified
- [ ] Examples provided for complex requests/responses
- [ ] Data models defined in `components/schemas`
- [ ] Spec validated with `redocly lint`
- [ ] Tested with Swagger UI or Postman

---

## Next Steps

After documenting your API:

1. **Create JSON Schema** - Define data validation rules
   - See: [schemas/json/url-shortener.json](../../schemas/json/url-shortener.json)

2. **Write README** - Add usage examples
   - See: [services/url-shortener/README.md](../../services/url-shortener/README.md)

3. **Create Manifest** - Add service metadata
   - See: [schemas/manifests/url-shortener.json](../../schemas/manifests/url-shortener.json)

4. **Add Sequence Diagram** - Document key API flows (optional)
   - See: [diagrams/sequence/walmart-product-search.md](../../diagrams/sequence/walmart-product-search.md)

---

## Tools & Resources

### Editors
- **[Swagger Editor](https://editor.swagger.io/)** - Online OpenAPI editor
- **VS Code**: Install "OpenAPI (Swagger) Editor" extension
- **IntelliJ/WebStorm**: Built-in OpenAPI support

### Validation
```bash
# Install Redocly CLI
npm install -g @redocly/cli

# Lint your spec
redocly lint schemas/openapi/my-service.yaml

# Bundle (resolve all $ref)
redocly bundle schemas/openapi/my-service.yaml -o bundled.yaml
```

### Testing
- **Postman**: Import OpenAPI spec to create collection
- **Insomnia**: Import and test endpoints
- **Swagger UI**: Interactive API testing (built into most services)

### Code Generation
```bash
# Install OpenAPI Generator
npm install -g @openapitools/openapi-generator-cli

# Generate TypeScript client
openapi-generator-cli generate \
  -i schemas/openapi/my-service.yaml \
  -g typescript-axios \
  -o clients/typescript

# Generate Python client
openapi-generator-cli generate \
  -i schemas/openapi/my-service.yaml \
  -g python \
  -o clients/python
```

---

## FAQ

**Q: Do I need to document every endpoint?**
A: Start with the public/important ones. Internal/admin endpoints can come later.

**Q: How detailed should my descriptions be?**
A: Enough for someone unfamiliar with your service to use it. Include examples!

**Q: What if my API changes frequently?**
A: Update the docs when you change the API. Automate with code annotations if possible.

**Q: Can I auto-generate docs from my code?**
A: Yes! Use framework-specific tools (NestJS, FastAPI, swagger-jsdoc).

**Q: How do I handle versioning?**
A: Use URL versioning (`/api/v1/`, `/api/v2/`) and create separate specs if needed.

---

**Need help?** Ask in [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
