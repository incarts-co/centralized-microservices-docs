# DevOps Guide: Infrastructure & Deployment Documentation

> **For**: DevOps engineers, SREs, and infrastructure teams documenting deployment configurations

## Why Document Infrastructure?

- ✅ **Faster incident response** - Quick reference during outages
- ✅ **Onboarding new team members** - Clear deployment processes
- ✅ **Disaster recovery** - Step-by-step rebuild instructions
- ✅ **Cost optimization** - Understand resource usage
- ✅ **Compliance** - Security and audit requirements

## What to Document

### 1. Service Manifest (Required)

The service manifest is your single source of truth for operational metadata.

**Location**: `schemas/manifests/your-service.json`

#### Essential Sections

```json
{
  "deployment": {
    "environments": {
      "production": {
        "url": "https://api.incarts.com/my-service",
        "region": "us-central1",
        "minInstances": 2,
        "maxInstances": 100
      }
    },
    "containerization": {
      "dockerImage": "gcr.io/incarts/my-service",
      "dockerfile": "./Dockerfile"
    },
    "orchestration": {
      "type": "kubernetes",
      "replicas": { "min": 2, "max": 100 },
      "autoscaling": {
        "enabled": true,
        "cpuThreshold": 70
      }
    }
  },

  "monitoring": {
    "healthCheck": "/health",
    "alerts": {
      "errorRate": {
        "threshold": "5%",
        "window": "5m",
        "severity": "critical"
      }
    }
  },

  "security": {
    "secrets": {
      "apiKey": {
        "location": "AWS Secrets Manager",
        "rotationPolicy": "90 days"
      }
    }
  }
}
```

### 2. Infrastructure Diagram (Recommended)

**Location**: `diagrams/infrastructure/your-service-deployment.md`

Document your deployment architecture visually:

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "VPC"
            ALB[Load Balancer]

            subgraph "EKS Cluster"
                POD1[Service Pod 1]
                POD2[Service Pod 2]
            end

            RDS[(RDS Database)]
            REDIS[(ElastiCache)]
        end
    end

    ALB --> POD1
    ALB --> POD2
    POD1 --> RDS
    POD2 --> RDS
    POD1 --> REDIS
    POD2 --> REDIS
```

See [Creating Infrastructure Diagrams](#creating-infrastructure-diagrams) below.

### 3. Deployment Instructions (README)

**Location**: `services/your-service/README.md` (Deployment section)

Include:
- Deployment commands
- Environment variables
- Pre-deployment checklist
- Rollback procedures

---

## Quick Start: Document Your Deployment

### Step 1: Fill in Service Manifest

```bash
# Copy template
cp templates/service-manifest-template.json schemas/manifests/my-service.json

# Edit these sections:
# - deployment.environments (dev, staging, prod URLs)
# - deployment.containerization (Docker image, registry)
# - deployment.orchestration (K8s/Cloud Run config)
# - monitoring.alerts (error thresholds, SLAs)
# - security.secrets (where secrets are stored)
```

### Step 2: Document Deployment Process

Add to `services/my-service/README.md`:

````markdown
## Deployment

### Google Cloud Run

```bash
# Production deployment
gcloud run deploy my-service \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated \
  --min-instances=2 \
  --max-instances=100 \
  --set-env-vars="NODE_ENV=production"
```

### Kubernetes

```bash
# Apply manifests
kubectl apply -f k8s/deployment.yaml

# Check rollout status
kubectl rollout status deployment/my-service
```

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `REDIS_URL` | Yes | Redis connection string |
| `API_KEY` | Yes | External API key |
````

### Step 3: Add Infrastructure Diagram

Create `diagrams/infrastructure/my-service-deployment.md` with Mermaid diagram showing your infrastructure.

---

## Creating Infrastructure Diagrams

### Cloud Run Deployment

```mermaid
graph TB
    USERS[Users] --> CDN[Cloud CDN]
    CDN --> LB[Load Balancer]
    LB --> CR1[Cloud Run Instance 1]
    LB --> CR2[Cloud Run Instance 2]

    CR1 --> FIRESTORE[(Firestore)]
    CR2 --> FIRESTORE

    CR1 --> SECRETS[Secret Manager]
    CR2 --> SECRETS

    style CR1 fill:#bbf
    style CR2 fill:#bbf
```

### Kubernetes Deployment

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "VPC - 10.0.0.0/16"
            subgraph "Public Subnet"
                ALB[Application Load Balancer]
                NAT[NAT Gateway]
            end

            subgraph "Private Subnet - App"
                POD1[Service Pod 1]
                POD2[Service Pod 2]
                POD3[Service Pod 3]
            end

            subgraph "Private Subnet - Data"
                RDS[(RDS PostgreSQL<br/>Multi-AZ)]
                ELASTICACHE[ElastiCache Redis<br/>Cluster]
            end
        end

        SECRETS[AWS Secrets Manager]
        CW[CloudWatch Logs]
    end

    INTERNET[Internet] --> ALB
    ALB --> POD1
    ALB --> POD2
    ALB --> POD3

    POD1 --> RDS
    POD2 --> RDS
    POD3 --> RDS

    POD1 --> ELASTICACHE
    POD2 --> ELASTICACHE
    POD3 --> ELASTICACHE

    POD1 --> NAT --> EXTERNAL[External API]

    POD1 --> SECRETS
    POD2 --> SECRETS
    POD3 --> SECRETS

    POD1 --> CW
    POD2 --> CW
    POD3 --> CW

    style POD1 fill:#bbf
    style POD2 fill:#bbf
    style POD3 fill:#bbf
```

### Multi-Region Deployment

```mermaid
graph TB
    USERS[Global Users] --> DNS[Route 53<br/>Geo-Routing]

    DNS --> US[US Region]
    DNS --> EU[EU Region]
    DNS --> ASIA[Asia Region]

    subgraph "US - us-east-1"
        US --> US_LB[Load Balancer]
        US_LB --> US_APP[App Instances]
        US_APP --> US_DB[(Primary Database)]
    end

    subgraph "EU - eu-west-1"
        EU --> EU_LB[Load Balancer]
        EU_LB --> EU_APP[App Instances]
        EU_APP --> EU_DB[(Read Replica)]
    end

    subgraph "Asia - ap-southeast-1"
        ASIA --> ASIA_LB[Load Balancer]
        ASIA_LB --> ASIA_APP[App Instances]
        ASIA_APP --> ASIA_DB[(Read Replica)]
    end

    US_DB -.->|Replication| EU_DB
    US_DB -.->|Replication| ASIA_DB
```

---

## Monitoring & Alerting Documentation

### Health Checks

Document your health check endpoint:

```json
{
  "monitoring": {
    "healthCheck": "/health",
    "metrics": "/metrics",
    "logging": {
      "level": "info",
      "format": "json",
      "destination": "cloudwatch"
    }
  }
}
```

### Alert Thresholds

Be specific about when to alert:

```json
{
  "alerts": {
    "errorRate": {
      "threshold": "5%",
      "window": "5m",
      "severity": "critical",
      "description": "Error rate exceeds 5% over 5 minutes"
    },
    "latency": {
      "threshold": "2s",
      "percentile": "p95",
      "severity": "warning",
      "description": "P95 latency exceeds 2 seconds"
    },
    "memoryUsage": {
      "threshold": "90%",
      "window": "10m",
      "severity": "critical",
      "description": "Memory usage above 90% for 10 minutes"
    }
  }
}
```

### SLA Targets

Document your service level agreements:

```json
{
  "sla": {
    "availability": "99.9%",
    "responseTime": {
      "p50": "100ms",
      "p95": "500ms",
      "p99": "2000ms"
    },
    "errorRate": "< 1%"
  }
}
```

---

## Security Documentation

### Secrets Management

Document where secrets are stored and how they're rotated:

```json
{
  "security": {
    "secrets": {
      "databasePassword": {
        "location": "AWS Secrets Manager",
        "path": "/incarts/my-service/db-password",
        "rotationPolicy": "30 days",
        "rotationHandler": "lambda-rotate-secret"
      },
      "apiKey": {
        "location": "Google Secret Manager",
        "path": "projects/incarts/secrets/api-key",
        "rotationPolicy": "manual"
      }
    },
    "encryption": {
      "inTransit": "TLS 1.3",
      "atRest": "AES-256"
    }
  }
}
```

### Network Security

Document network configurations:

```markdown
## Network Security

### VPC Configuration
- **VPC CIDR**: 10.0.0.0/16
- **Public Subnets**: 10.0.1.0/24, 10.0.2.0/24
- **Private Subnets**: 10.0.10.0/24, 10.0.11.0/24

### Security Groups
- **ALB Security Group**: Allow 443 from 0.0.0.0/0
- **App Security Group**: Allow 8080 from ALB SG
- **Database Security Group**: Allow 5432 from App SG

### Network ACLs
- Default allow within VPC
- Deny all external traffic to private subnets
```

---

## Disaster Recovery

### Backup Documentation

```json
{
  "backup": {
    "database": {
      "frequency": "daily",
      "retention": "30 days",
      "location": "s3://incarts-backups/my-service/",
      "recoveryTimeObjective": "4 hours",
      "recoveryPointObjective": "24 hours"
    },
    "configuration": {
      "frequency": "on-change",
      "location": "git repository",
      "recoveryTime": "immediate"
    }
  }
}
```

### Rollback Procedures

Add to README:

````markdown
## Rollback Procedures

### Cloud Run Rollback

```bash
# List revisions
gcloud run revisions list --service=my-service

# Rollback to previous revision
gcloud run services update-traffic my-service \
  --to-revisions=my-service-abc123=100
```

### Kubernetes Rollback

```bash
# Rollback deployment
kubectl rollout undo deployment/my-service

# Rollback to specific revision
kubectl rollout undo deployment/my-service --to-revision=2
```

### Database Rollback

```bash
# Restore from backup
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier my-service-restored \
  --db-snapshot-identifier my-service-backup-20250113
```
````

---

## Cost Documentation

Track infrastructure costs:

````markdown
## Cost Breakdown

### Monthly Costs (Estimated)

| Resource | Type | Monthly Cost |
|----------|------|--------------|
| **Cloud Run** | Compute | $120 |
| **Firestore** | Database | $50 |
| **Cloud Storage** | Backups | $20 |
| **Load Balancer** | Networking | $18 |
| **Cloud Logging** | Logs | $30 |
| **Total** | | **$238** |

### Cost Optimization

- Auto-scale down to 0 instances in dev (saves $60/month)
- Use committed use discounts for predictable workloads
- Archive logs older than 30 days to cheaper storage
````

---

## CI/CD Documentation

### Pipeline Configuration

Document your deployment pipeline:

````markdown
## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build Docker image
        run: docker build -t my-service:${{ github.sha }} .

      - name: Push to GCR
        run: |
          docker tag my-service:${{ github.sha }} gcr.io/incarts/my-service:latest
          docker push gcr.io/incarts/my-service:latest

      - name: Deploy to Cloud Run
        run: |
          gcloud run deploy my-service \
            --image gcr.io/incarts/my-service:latest \
            --region us-central1
```

### Pre-Deployment Checklist

- [ ] All tests passing
- [ ] Database migrations applied
- [ ] Environment variables configured
- [ ] Secrets rotated if needed
- [ ] Monitoring alerts configured
- [ ] Rollback plan ready
- [ ] Team notified via Slack
````

---

## Scaling Documentation

### Auto-Scaling Configuration

```json
{
  "deployment": {
    "orchestration": {
      "autoscaling": {
        "enabled": true,
        "minReplicas": 2,
        "maxReplicas": 100,
        "targetCPUUtilization": 70,
        "targetMemoryUtilization": 80,
        "scaleUpPolicy": {
          "stabilizationWindow": "60s",
          "maxScaleUp": 10
        },
        "scaleDownPolicy": {
          "stabilizationWindow": "300s",
          "maxScaleDown": 2
        }
      }
    }
  }
}
```

### Load Testing Results

Document performance under load:

````markdown
## Load Testing Results

### Test Configuration
- **Tool**: k6
- **Duration**: 10 minutes
- **Target RPS**: 10,000

### Results
- **Avg Response Time**: 95ms
- **P95 Response Time**: 450ms
- **P99 Response Time**: 1.2s
- **Error Rate**: 0.1%
- **Max Instances**: 45 (scaled to 45% of max capacity)

### Recommendations
- Current configuration can handle 10,000 RPS
- Consider increasing max instances for Black Friday traffic
````

---

## Checklist for Infrastructure Documentation

- [ ] Service manifest created with deployment config
- [ ] Environment URLs documented (dev, staging, prod)
- [ ] Container image and registry specified
- [ ] Auto-scaling configuration documented
- [ ] Health check endpoint specified
- [ ] Alert thresholds defined
- [ ] SLA targets documented
- [ ] Secrets management documented
- [ ] Backup and disaster recovery procedures
- [ ] Rollback procedures documented
- [ ] Cost breakdown provided
- [ ] CI/CD pipeline documented
- [ ] Infrastructure diagram created

---

## Examples

### Real-World Examples

- **[Walmart Integration Infrastructure](../../diagrams/infrastructure/walmart-integration-deployment.md)** - Full AWS deployment with EKS, RDS, ElastiCache
- **[URL Shortener Manifest](../../schemas/manifests/url-shortener.json)** - Cloud Run deployment configuration

---

## Tools & Resources

### Diagram Tools
- **[Mermaid Live Editor](https://mermaid.live/)** - Test your diagrams
- **[Cloudcraft](https://cloudcraft.co/)** - AWS architecture diagrams
- **[draw.io](https://draw.io/)** - General diagrams

### Infrastructure as Code
- **Terraform**: Document your `.tf` files in the manifest
- **Kubernetes**: Reference your `k8s/*.yaml` manifests
- **CloudFormation**: Link to your templates

### Monitoring
- **Prometheus**: Export metrics format
- **Grafana**: Link to dashboards
- **Datadog**: Link to monitors

---

**Need help?** Ask in [#devops](https://incarts.slack.com/archives/devops) or [#engineering-docs](https://incarts.slack.com/archives/engineering-docs)
