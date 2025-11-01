# JSON Schemas

JSON Schema definitions for data models used across InCarts microservices.

## What is JSON Schema?

JSON Schema is a vocabulary for validating JSON documents. Our JSON schemas provide:

- Data structure definitions
- Validation rules (required fields, types, formats)
- Documentation of data models
- Contract definitions between services
- Input validation for APIs

## Available Schemas

| Service | Schema File | Purpose |
|---------|-------------|---------|
| **[Walmart Integration](walmart-integration.json)** | [JSON](walmart-integration.json) | Walmart product data model |
| **Target Integration** | Coming Soon | Target product data model |
| **Instacart Integration** | Coming Soon | Instacart product data model |

## Using JSON Schemas

### Validate Data

```javascript
const Ajv = require('ajv');
const schema = require('./schemas/json/walmart-integration.json');

const ajv = new Ajv();
const validate = ajv.compile(schema);

const data = {
  id: 'walmart-12345',
  name: 'Organic Milk',
  price: 4.99,
  // ... other fields
};

const valid = validate(data);
if (!valid) {
  console.error(validate.errors);
}
```

### TypeScript Type Generation

Generate TypeScript types from JSON schemas:

```bash
# Install json-schema-to-typescript
npm install -g json-schema-to-typescript

# Generate types
json2ts -i schemas/json/walmart-integration.json \
  -o src/types/walmart-product.ts
```

This generates:

```typescript
export interface WalmartProduct {
  id: string;
  walmartSku: string;
  name: string;
  price: number;
  currency?: string;
  inStock?: boolean;
  // ... other fields
}
```

### Form Validation

Use with libraries like `react-hook-form` or `formik`:

```typescript
import { zodResolver } from '@hookform/resolvers/zod';
import { useForm } from 'react-hook-form';
import { z } from 'zod';

// Convert JSON Schema to Zod schema (using json-schema-to-zod)
const productSchema = z.object({
  name: z.string().min(1).max(500),
  price: z.number().positive(),
  currency: z.enum(['USD', 'CAD']),
  // ... other fields
});

const { register, handleSubmit } = useForm({
  resolver: zodResolver(productSchema),
});
```

## JSON Schema Standards

### Required Elements

Every JSON schema must include:

1. **Schema Version**:
   ```json
   {
     "$schema": "http://json-schema.org/draft-07/schema#"
   }
   ```

2. **Schema ID**:
   ```json
   {
     "$id": "https://incarts.com/schemas/service-name/resource.json"
   }
   ```

3. **Title and Description**:
   ```json
   {
     "title": "Resource Schema",
     "description": "JSON Schema for resource data model"
   }
   ```

4. **Type Definition**:
   ```json
   {
     "type": "object"
   }
   ```

5. **Required Fields**:
   ```json
   {
     "required": ["id", "name"]
   }
   ```

6. **Properties**:
   ```json
   {
     "properties": {
       "id": {
         "type": "string",
         "description": "Unique identifier"
       }
     }
   }
   ```

7. **Examples**:
   ```json
   {
     "examples": [
       {
         "id": "123",
         "name": "Example"
       }
     ]
   }
   ```

### Best Practices

- **Use descriptive property names**: `createdAt` not `created`
- **Add descriptions**: Explain what each field represents
- **Specify formats**: Use `format` for dates, URIs, emails, etc.
- **Set constraints**: Min/max length, min/max values, patterns
- **Provide examples**: Show valid data structures
- **Use definitions**: Reuse common schemas
- **Disable additional properties**: `"additionalProperties": false` for strict validation

### Example Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://incarts.com/schemas/my-service/product.json",
  "title": "Product Schema",
  "description": "Schema for product data",
  "type": "object",
  "required": ["id", "name", "price"],
  "properties": {
    "id": {
      "type": "string",
      "format": "uuid",
      "description": "Unique product identifier"
    },
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 500,
      "description": "Product name"
    },
    "price": {
      "type": "number",
      "minimum": 0,
      "multipleOf": 0.01,
      "description": "Product price"
    },
    "status": {
      "type": "string",
      "enum": ["active", "inactive", "archived"],
      "default": "active"
    },
    "createdAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "additionalProperties": false,
  "examples": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "Example Product",
      "price": 19.99,
      "status": "active",
      "createdAt": "2025-01-01T00:00:00Z"
    }
  ]
}
```

## Validation Tools

### AJV (Another JSON Schema Validator)

```bash
# Install AJV
npm install ajv

# Validate data against schema
ajv validate -s schemas/json/walmart-integration.json \
  -d example-data.json
```

### Online Validators

- [JSONSchemaValidator.net](https://www.jsonschemavalidator.net/)
- [JSON Schema Lint](https://jsonschemalint.com/)

### IDE Extensions

- **VS Code**: [JSON Schema Validator](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
- **IntelliJ**: Built-in JSON Schema support

## Common Patterns

### Nested Objects

```json
{
  "address": {
    "type": "object",
    "required": ["street", "city"],
    "properties": {
      "street": { "type": "string" },
      "city": { "type": "string" },
      "zipCode": {
        "type": "string",
        "pattern": "^[0-9]{5}$"
      }
    }
  }
}
```

### Arrays

```json
{
  "tags": {
    "type": "array",
    "items": {
      "type": "string"
    },
    "uniqueItems": true,
    "minItems": 1,
    "maxItems": 10
  }
}
```

### Enums

```json
{
  "status": {
    "type": "string",
    "enum": ["pending", "active", "completed", "cancelled"]
  }
}
```

### Conditional Schemas

```json
{
  "if": {
    "properties": { "type": { "const": "product" } }
  },
  "then": {
    "required": ["sku", "price"]
  }
}
```

### Reusable Definitions

```json
{
  "definitions": {
    "Address": {
      "type": "object",
      "properties": {
        "street": { "type": "string" },
        "city": { "type": "string" }
      }
    }
  },
  "properties": {
    "billingAddress": {
      "$ref": "#/definitions/Address"
    },
    "shippingAddress": {
      "$ref": "#/definitions/Address"
    }
  }
}
```

## Schema Versioning

When updating schemas:

1. **Non-breaking changes** (add optional fields):
   - No version change needed
   - Update schema in place

2. **Breaking changes** (change required fields, remove fields):
   - Create new schema version
   - Keep old version for backward compatibility
   - Example: `product-v1.json`, `product-v2.json`

## Testing

### Unit Tests

```javascript
const Ajv = require('ajv');
const schema = require('./walmart-integration.json');

describe('Walmart Product Schema', () => {
  const ajv = new Ajv();
  const validate = ajv.compile(schema);

  it('should validate correct data', () => {
    const data = {
      id: 'walmart-123',
      walmartSku: '123',
      name: 'Product',
      price: 9.99,
      currency: 'USD'
    };
    expect(validate(data)).toBe(true);
  });

  it('should reject invalid data', () => {
    const data = {
      id: 'walmart-123',
      // Missing required field: name
      price: -1 // Invalid: negative price
    };
    expect(validate(data)).toBe(false);
  });
});
```

## Related Documentation

- [OpenAPI Specifications](../openapi/index.md) - REST API specs
- [Service Manifests](../manifests/index.md) - Service metadata
- [API Design Standards](../../docs/standards/api-design.md)

## Contributing

See the [Contributing Guide](../../CONTRIBUTING.md) for instructions on adding or updating JSON schemas.
