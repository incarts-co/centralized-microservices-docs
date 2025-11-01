# Walmart Integration Infrastructure & Deployment

## AWS Cloud Infrastructure

```mermaid
graph TB
    subgraph "Internet"
        USERS[Users/Clients]
        WALMART_EXT[Walmart Partner API<br/>External Service]
    end

    subgraph "AWS Cloud - US-East-1"
        subgraph "Route 53"
            DNS[Route 53<br/>DNS & Health Checks]
        end

        subgraph "CloudFront CDN"
            CDN[CloudFront<br/>Static Assets]
        end

        subgraph "VPC - 10.0.0.0/16"
            subgraph "Public Subnets"
                subgraph "AZ-1a Public"
                    ALB1[Application Load Balancer<br/>AZ-1a]
                    NAT1[NAT Gateway<br/>AZ-1a]
                end

                subgraph "AZ-1b Public"
                    ALB2[Application Load Balancer<br/>AZ-1b]
                    NAT2[NAT Gateway<br/>AZ-1b]
                end
            end

            subgraph "Private Subnets - Application Tier"
                subgraph "AZ-1a Private App"
                    EKS1[EKS Worker Nodes<br/>API Pods x2]
                    WORKER1[Background Workers<br/>Sync Jobs]
                end

                subgraph "AZ-1b Private App"
                    EKS2[EKS Worker Nodes<br/>API Pods x2]
                    WORKER2[Background Workers<br/>Sync Jobs]
                end
            end

            subgraph "Private Subnets - Data Tier"
                subgraph "AZ-1a Private Data"
                    RDS_PRIMARY[(RDS PostgreSQL<br/>Primary)]
                    REDIS1[ElastiCache Redis<br/>Primary Node]
                    MQ1[Amazon MQ<br/>RabbitMQ Primary]
                end

                subgraph "AZ-1b Private Data"
                    RDS_REPLICA[(RDS PostgreSQL<br/>Read Replica)]
                    REDIS2[ElastiCache Redis<br/>Replica Node]
                    MQ2[Amazon MQ<br/>RabbitMQ Standby]
                end
            end
        end

        subgraph "Security & Secrets"
            WAF[AWS WAF<br/>Web Application Firewall]
            SECRETS[AWS Secrets Manager<br/>API Keys & Credentials]
            KMS[AWS KMS<br/>Encryption Keys]
            SG[Security Groups<br/>Network ACLs]
        end

        subgraph "Monitoring & Logging"
            CW[CloudWatch<br/>Logs & Metrics]
            XRAY[AWS X-Ray<br/>Distributed Tracing]
            SNS[SNS Topics<br/>Alerts]
        end

        subgraph "Storage"
            S3[S3 Buckets<br/>Logs, Backups, Archives]
        end

        subgraph "CI/CD"
            CODEPIPELINE[AWS CodePipeline<br/>Deployment Pipeline]
            ECR[ECR<br/>Container Registry]
        end
    end

    subgraph "Third-Party Monitoring"
        PAGERDUTY[PagerDuty<br/>On-Call Alerts]
        DATADOG[Datadog<br/>APM & Metrics]
    end

    %% External connections
    USERS --> DNS
    DNS --> WAF
    WAF --> ALB1
    WAF --> ALB2

    %% Load balancer to services
    ALB1 --> EKS1
    ALB2 --> EKS2

    %% Service to external API
    EKS1 --> NAT1
    EKS2 --> NAT2
    NAT1 --> WALMART_EXT
    NAT2 --> WALMART_EXT

    %% Services to data layer
    EKS1 --> RDS_PRIMARY
    EKS1 --> RDS_REPLICA
    EKS1 --> REDIS1
    EKS1 --> MQ1

    EKS2 --> RDS_PRIMARY
    EKS2 --> RDS_REPLICA
    EKS2 --> REDIS1
    EKS2 --> MQ1

    %% Workers to data layer
    WORKER1 --> RDS_PRIMARY
    WORKER1 --> REDIS1
    WORKER1 --> MQ1
    WORKER1 --> NAT1

    WORKER2 --> RDS_PRIMARY
    WORKER2 --> REDIS2
    WORKER2 --> MQ2
    WORKER2 --> NAT2

    %% Data replication
    RDS_PRIMARY -.->|Async Replication| RDS_REPLICA
    REDIS1 -.->|Replication| REDIS2
    MQ1 -.->|Mirroring| MQ2

    %% Secrets & Security
    EKS1 --> SECRETS
    EKS2 --> SECRETS
    WORKER1 --> SECRETS
    WORKER2 --> SECRETS
    SECRETS --> KMS

    %% Monitoring
    EKS1 --> CW
    EKS2 --> CW
    WORKER1 --> CW
    WORKER2 --> CW
    RDS_PRIMARY --> CW
    REDIS1 --> CW

    EKS1 --> XRAY
    EKS2 --> XRAY

    CW --> SNS
    SNS --> PAGERDUTY

    EKS1 --> DATADOG
    EKS2 --> DATADOG

    %% Storage
    CW --> S3
    RDS_PRIMARY -.->|Automated Backups| S3

    %% CI/CD
    CODEPIPELINE --> ECR
    ECR --> EKS1
    ECR --> EKS2

    style WALMART_EXT fill:#f9f,stroke:#333,stroke-width:4px
    style EKS1 fill:#bbf,stroke:#333,stroke-width:2px
    style EKS2 fill:#bbf,stroke:#333,stroke-width:2px
    style WORKER1 fill:#bfb,stroke:#333,stroke-width:2px
    style WORKER2 fill:#bfb,stroke:#333,stroke-width:2px
```

## Network Architecture

### VPC Configuration

| Component | CIDR | Availability Zone | Purpose |
|-----------|------|------------------|---------|
| **VPC** | 10.0.0.0/16 | - | Main VPC |
| **Public Subnet 1a** | 10.0.1.0/24 | us-east-1a | Load balancers, NAT |
| **Public Subnet 1b** | 10.0.2.0/24 | us-east-1b | Load balancers, NAT |
| **Private App Subnet 1a** | 10.0.10.0/24 | us-east-1a | EKS nodes, workers |
| **Private App Subnet 1b** | 10.0.11.0/24 | us-east-1b | EKS nodes, workers |
| **Private Data Subnet 1a** | 10.0.20.0/24 | us-east-1a | RDS, Redis, MQ |
| **Private Data Subnet 1b** | 10.0.21.0/24 | us-east-1b | RDS, Redis, MQ |

### Security Groups

```hcl
# ALB Security Group
resource "aws_security_group" "alb" {
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# EKS Nodes Security Group
resource "aws_security_group" "eks_nodes" {
  ingress {
    from_port       = 3001
    to_port         = 3001
    protocol        = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# RDS Security Group
resource "aws_security_group" "rds" {
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.eks_nodes.id]
  }
}
```

## Kubernetes Deployment

### Namespace Configuration

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: incarts-integrations
  labels:
    name: integrations
    team: integrations-team
```

### API Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: walmart-integration-api
  namespace: incarts-integrations
spec:
  replicas: 4
  selector:
    matchLabels:
      app: walmart-integration-api
  template:
    metadata:
      labels:
        app: walmart-integration-api
        version: v1.2.0
    spec:
      containers:
      - name: api
        image: incarts/walmart-integration:1.2.0
        ports:
        - containerPort: 3001
          name: http
        env:
        - name: NODE_ENV
          value: "production"
        - name: PORT
          value: "3001"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: walmart-integration-secrets
              key: database-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: walmart-integration-secrets
              key: redis-url
        - name: WALMART_API_KEY
          valueFrom:
            secretKeyRef:
              name: walmart-api-credentials
              key: api-key
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Service Configuration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: walmart-integration-api
  namespace: incarts-integrations
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 3001
    protocol: TCP
    name: http
  selector:
    app: walmart-integration-api
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: walmart-integration-api-hpa
  namespace: incarts-integrations
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: walmart-integration-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Background Worker Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: walmart-sync-worker
  namespace: incarts-integrations
spec:
  replicas: 2
  selector:
    matchLabels:
      app: walmart-sync-worker
  template:
    metadata:
      labels:
        app: walmart-sync-worker
    spec:
      containers:
      - name: worker
        image: incarts/walmart-integration:1.2.0
        command: ["pnpm", "run", "worker:sync"]
        env:
        - name: WORKER_TYPE
          value: "inventory-sync"
        - name: RABBITMQ_URL
          valueFrom:
            secretKeyRef:
              name: walmart-integration-secrets
              key: rabbitmq-url
        resources:
          requests:
            memory: "256Mi"
            cpu: "200m"
          limits:
            memory: "512Mi"
            cpu: "400m"
```

## Database Infrastructure

### RDS Configuration

```hcl
resource "aws_db_instance" "walmart_integration" {
  identifier           = "walmart-integration-db"
  engine               = "postgres"
  engine_version       = "14.7"
  instance_class       = "db.t3.medium"
  allocated_storage    = 100
  storage_type         = "gp3"
  storage_encrypted    = true
  kms_key_id          = aws_kms_key.rds.arn

  db_name  = "walmart_prod"
  username = "walmart_admin"
  password = random_password.db_password.result

  multi_az               = true
  publicly_accessible    = false
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.private.name

  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "Mon:04:00-Mon:05:00"

  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]

  deletion_protection = true
  skip_final_snapshot = false
  final_snapshot_identifier = "walmart-integration-final-snapshot"

  tags = {
    Name        = "walmart-integration-db"
    Service     = "walmart-integration"
    Environment = "production"
  }
}

# Read Replica
resource "aws_db_instance" "walmart_integration_replica" {
  identifier          = "walmart-integration-db-replica"
  replicate_source_db = aws_db_instance.walmart_integration.identifier
  instance_class      = "db.t3.medium"

  publicly_accessible = false
  skip_final_snapshot = true

  tags = {
    Name    = "walmart-integration-db-replica"
    Role    = "read-replica"
  }
}
```

### ElastiCache Redis Configuration

```hcl
resource "aws_elasticache_replication_group" "walmart_redis" {
  replication_group_id       = "walmart-integration-redis"
  replication_group_description = "Redis cluster for Walmart Integration"
  engine                     = "redis"
  engine_version             = "7.0"
  node_type                  = "cache.t3.medium"
  num_cache_clusters         = 2
  port                       = 6379
  parameter_group_name       = "default.redis7"

  subnet_group_name          = aws_elasticache_subnet_group.private.name
  security_group_ids         = [aws_security_group.redis.id]

  automatic_failover_enabled = true
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  auth_token_enabled         = true

  snapshot_retention_limit   = 5
  snapshot_window            = "03:00-05:00"

  tags = {
    Name    = "walmart-integration-redis"
    Service = "walmart-integration"
  }
}
```

## CI/CD Pipeline

```mermaid
graph LR
    A[Developer Push] --> B[GitHub]
    B --> C{Branch?}

    C -->|main| D[GitHub Actions<br/>Build & Test]
    C -->|feature| E[Run Tests Only]

    D --> F[Build Docker Image]
    F --> G[Push to ECR]
    G --> H[Update K8s Manifests]
    H --> I{Environment?}

    I -->|staging| J[Deploy to Staging EKS]
    I -->|production| K[Manual Approval]

    K --> L[Deploy to Production EKS]

    J --> M[Run Integration Tests]
    M --> N{Tests Pass?}

    N -->|Yes| O[Notify Slack - Success]
    N -->|No| P[Rollback & Alert]

    L --> Q[Run Smoke Tests]
    Q --> R{Tests Pass?}

    R -->|Yes| S[Update Service Mesh]
    R -->|No| T[Auto Rollback]

    S --> U[Monitor Metrics]
    T --> V[Alert PagerDuty]

    style K fill:#ff9,stroke:#333,stroke-width:2px
    style L fill:#f99,stroke:#333,stroke-width:2px
    style T fill:#f66,stroke:#333,stroke-width:2px
```

### GitHub Actions Workflow

```yaml
name: Deploy Walmart Integration

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and push Docker image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: walmart-integration
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Deploy to EKS
        run: |
          aws eks update-kubeconfig --name incarts-prod-cluster --region us-east-1
          kubectl set image deployment/walmart-integration-api \
            api=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -n incarts-integrations
          kubectl rollout status deployment/walmart-integration-api -n incarts-integrations
```

## Monitoring & Alerting

### CloudWatch Dashboards

- **API Performance**: Request rate, latency (p50, p95, p99), error rate
- **Walmart API**: External API calls, rate limit usage, error types
- **Database**: Connection pool, query performance, replication lag
- **Workers**: Queue depth, job processing time, failure rate
- **Infrastructure**: CPU, memory, network I/O

### PagerDuty Alerts

| Alert | Condition | Severity | On-Call |
|-------|-----------|----------|---------|
| **Service Down** | Health check fails 3x | Critical | Page immediately |
| **High Error Rate** | > 5% errors/5min | Critical | Page immediately |
| **Walmart API Errors** | > 10 errors/min | High | Notify + Page (5min) |
| **Database CPU High** | > 80% for 10min | High | Notify + Page (10min) |
| **Queue Backlog** | > 1000 messages | Medium | Notify only |

## Cost Optimization

### Resource Sizing

| Resource | Type | Monthly Cost | Notes |
|----------|------|--------------|-------|
| **EKS Cluster** | Control Plane | $72 | Fixed cost |
| **EC2 (EKS Nodes)** | 4x t3.medium | $120 | Auto-scaling 2-10 |
| **RDS Primary** | db.t3.medium | $75 | Multi-AZ enabled |
| **RDS Replica** | db.t3.medium | $75 | Read operations |
| **ElastiCache** | 2x cache.t3.medium | $100 | Redis cluster |
| **Amazon MQ** | mq.t3.micro | $35 | RabbitMQ |
| **NAT Gateway** | 2x NAT | $65 | High availability |
| **ALB** | 1x ALB | $23 | Load balancer |
| **Data Transfer** | - | $50 | Outbound traffic |
| **Backups & Storage** | S3, EBS snapshots | $30 | 7-day retention |

**Total Estimated Monthly Cost**: ~$645

### Cost Saving Strategies

- Use Spot instances for background workers
- Schedule non-critical environments (dev/staging) to shut down nights/weekends
- Optimize RDS instance size based on actual usage
- Use S3 Intelligent-Tiering for logs and backups
