# Getting Started

Welcome to InCarts! This guide will help you get up and running with the InCarts microservices platform.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 22.x or higher ([Download](https://nodejs.org/))
- **pnpm** package manager ([Install](https://pnpm.io/installation))
- **Docker** and **Docker Compose** ([Install](https://docs.docker.com/get-docker/))
- **Git** version control ([Install](https://git-scm.com/downloads))
- **PostgreSQL** 14.x (or use Docker)
- **Redis** 7.x (or use Docker)

Optional but recommended:
- **kubectl** for Kubernetes management
- **AWS CLI** for cloud deployment
- **Postman** or **Insomnia** for API testing

## Quick Start (5 Minutes)

### 1. Clone a Service Repository

Start with the Walmart Integration service as an example:

```bash
git clone https://github.com/incarts/walmart-integration.git
cd walmart-integration
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Set Up Environment Variables

```bash
cp .env.example .env
```

Edit `.env` and add your credentials:

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/walmart_dev

# Redis
REDIS_URL=redis://localhost:6379

# Walmart API (get from team)
WALMART_API_KEY=your-api-key
WALMART_API_SECRET=your-api-secret
WALMART_CLIENT_ID=your-client-id

# JWT Secret (for local dev)
JWT_SECRET=your-local-jwt-secret
```

### 4. Start Local Dependencies

```bash
docker-compose up -d
```

This starts PostgreSQL, Redis, and RabbitMQ.

### 5. Run Database Migrations

```bash
pnpm run migrate
```

### 6. Start the Development Server

```bash
pnpm run dev
```

The service will be available at `http://localhost:3001`

### 7. Test the API

```bash
# Health check
curl http://localhost:3001/health

# Expected response:
# {"status":"ok","timestamp":"2025-01-01T00:00:00Z","service":"walmart-integration"}
```

## Development Workflow

### Project Structure

```
service-name/
├── src/
│   ├── controllers/     # Request handlers
│   ├── services/        # Business logic
│   ├── models/          # Data models
│   ├── routes/          # API routes
│   ├── middleware/      # Express middleware
│   └── utils/           # Helper functions
├── tests/
│   ├── unit/            # Unit tests
│   ├── integration/     # Integration tests
│   └── e2e/             # End-to-end tests
├── migrations/          # Database migrations
├── config/              # Configuration files
├── docker-compose.yml   # Local development services
├── Dockerfile           # Container definition
└── package.json
```

### Common Commands

```bash
# Development
pnpm run dev              # Start dev server with hot reload
pnpm run build            # Build for production
pnpm run start            # Start production server

# Testing
pnpm run test             # Run all tests
pnpm run test:unit        # Run unit tests only
pnpm run test:integration # Run integration tests
pnpm run test:coverage    # Generate coverage report

# Database
pnpm run migrate          # Run migrations
pnpm run migrate:rollback # Rollback last migration
pnpm run seed             # Seed database with test data

# Linting and Formatting
pnpm run lint             # Run ESLint
pnpm run format           # Format code with Prettier

# Docker
docker-compose up -d      # Start services in background
docker-compose logs -f    # View logs
docker-compose down       # Stop all services
```

### Making Changes

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following our [coding standards](../standards/api-design.md)

3. **Write tests** for your changes

4. **Run tests and linting**:
   ```bash
   pnpm run test
   pnpm run lint
   ```

5. **Commit your changes**:
   ```bash
   git add .
   git commit -m "feat: add new feature"
   ```

6. **Push and create a pull request**:
   ```bash
   git push origin feature/your-feature-name
   ```

## Environment Setup

### Database Setup

#### Using Docker (Recommended)

```bash
docker-compose up -d postgres
```

#### Manual Installation

```bash
# macOS
brew install postgresql@14
brew services start postgresql@14

# Ubuntu
sudo apt-get install postgresql-14
sudo systemctl start postgresql

# Create database
createdb walmart_dev
```

### Redis Setup

#### Using Docker (Recommended)

```bash
docker-compose up -d redis
```

#### Manual Installation

```bash
# macOS
brew install redis
brew services start redis

# Ubuntu
sudo apt-get install redis-server
sudo systemctl start redis
```

## API Testing

### Using cURL

```bash
# Search products
curl -X GET "http://localhost:3001/api/v1/products/search?query=milk" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get product details
curl -X GET "http://localhost:3001/api/v1/products/walmart-12345" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Using Postman

1. Import the OpenAPI spec: `schemas/openapi/walmart-integration.yaml`
2. Set up environment variables for tokens and base URL
3. Test endpoints interactively

### Using the Swagger UI

Navigate to `http://localhost:3001/docs` to access the interactive API documentation.

## Debugging

### Visual Studio Code

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Dev Server",
      "runtimeExecutable": "pnpm",
      "runtimeArgs": ["run", "dev"],
      "skipFiles": ["<node_internals>/**"],
      "env": {
        "NODE_ENV": "development"
      }
    }
  ]
}
```

### Using React DevTools

For Next.js frontend services:

1. Install React DevTools browser extension
2. Open your browser's developer tools
3. Navigate to the "React" or "Components" tab
4. Inspect component tree and state

### Logging

Enable debug logging:

```bash
# Development mode (shows all logs)
NODE_ENV=development pnpm run dev

# Debug mode (verbose logging)
DEBUG=* pnpm run dev
```

## Troubleshooting

### Port Already in Use

```bash
# Find process using port 3001
lsof -ti:3001

# Kill the process
lsof -ti:3001 | xargs kill
```

### Database Connection Issues

```bash
# Check if PostgreSQL is running
docker-compose ps

# View PostgreSQL logs
docker-compose logs postgres

# Reset database
pnpm run migrate:rollback
pnpm run migrate
```

### Redis Connection Issues

```bash
# Test Redis connection
redis-cli ping
# Should return: PONG

# Check Redis logs
docker-compose logs redis
```

### Module Not Found Errors

```bash
# Clean install dependencies
rm -rf node_modules pnpm-lock.yaml
pnpm install
```

## Next Steps

- 📚 **Read the [Architecture Overview](../architecture/overview.md)** to understand the system design
- 🔧 **Review [API Design Standards](../standards/api-design.md)** before writing code
- 📝 **Check out [Code Examples](../examples/index.md)** for common patterns
- 🚀 **Learn about [Deployment](deployment.md)** for production releases
- 👥 **Join the team Slack channels** to ask questions

## Getting Help

- **Slack Channels**:
  - `#engineering-general` - General engineering discussions
  - `#engineering-docs` - Documentation questions
  - `#integrations-team` - Integration services help
- **Documentation**: Browse this documentation site
- **Code Reviews**: Ask questions in pull requests
- **Office Hours**: Tuesday/Thursday 2-3pm PT

## Useful Resources

- [Service Directory](../../services/index.md) - All microservices
- [API Specifications](../../schemas/openapi/index.md) - OpenAPI specs
- [Architecture Diagrams](../../diagrams/architecture/README.md) - Visual documentation
- [Contributing Guide](../../CONTRIBUTING.md) - How to contribute

---

**Welcome to the team! Happy coding! 🎉**
