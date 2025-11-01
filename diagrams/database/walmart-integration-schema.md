# Walmart Integration Database Schema

## Entity Relationship Diagram

```mermaid
erDiagram
    WALMART_PRODUCT ||--o{ INVENTORY_SYNC_LOG : tracks
    WALMART_PRODUCT ||--o{ PRICE_HISTORY : records
    WALMART_PRODUCT }o--|| PRODUCT_CATEGORY : belongs_to
    WALMART_PRODUCT ||--o{ PRODUCT_REVIEW : has
    WALMART_PRODUCT ||--o{ STORE_AVAILABILITY : available_at

    SYNC_JOB ||--o{ SYNC_JOB_ERROR : logs
    SYNC_JOB ||--o{ INVENTORY_SYNC_LOG : generates

    WALMART_PRODUCT {
        uuid id PK "Primary key"
        string walmart_sku UK "Walmart SKU (unique)"
        string name "Product name"
        text description "Product description"
        decimal price "Current price"
        string currency "USD, CAD"
        boolean in_stock "Stock status"
        integer stock_quantity "Available quantity"
        string image_url "Primary image URL"
        jsonb image_urls "Additional images array"
        string brand "Product brand"
        string manufacturer "Manufacturer name"
        string upc "Universal Product Code"
        uuid category_id FK "Foreign key to category"
        jsonb specifications "Product specs (flexible)"
        jsonb metadata "Additional metadata"
        timestamp created_at "Record created"
        timestamp updated_at "Record updated"
        timestamp last_synced_at "Last sync from Walmart"
    }

    PRODUCT_CATEGORY {
        uuid id PK
        string name "Category name"
        string slug "URL-friendly name"
        string[] path "Category hierarchy array"
        uuid parent_id FK "Self-referential parent"
        integer display_order "Sort order"
        boolean active "Is active"
        timestamp created_at
        timestamp updated_at
    }

    INVENTORY_SYNC_LOG {
        uuid id PK
        uuid product_id FK "Product reference"
        uuid sync_job_id FK "Sync job reference"
        integer previous_quantity "Quantity before sync"
        integer new_quantity "Quantity after sync"
        boolean previous_stock_status "Stock status before"
        boolean new_stock_status "Stock status after"
        string sync_source "API, manual, scheduled"
        timestamp synced_at "Sync timestamp"
    }

    PRICE_HISTORY {
        uuid id PK
        uuid product_id FK "Product reference"
        decimal price "Historical price"
        decimal original_price "MSRP/original price"
        boolean on_sale "Sale indicator"
        decimal discount_percentage "Discount %"
        timestamp sale_start_date "Sale start"
        timestamp sale_end_date "Sale end"
        timestamp recorded_at "When recorded"
    }

    PRODUCT_REVIEW {
        uuid id PK
        uuid product_id FK "Product reference"
        string walmart_review_id UK "Walmart's review ID"
        integer rating "1-5 stars"
        string title "Review title"
        text content "Review text"
        string reviewer_name "Reviewer"
        boolean verified_purchase "Verified buyer"
        integer helpful_count "Helpful votes"
        timestamp review_date "Review timestamp"
        timestamp created_at
    }

    STORE_AVAILABILITY {
        uuid id PK
        uuid product_id FK "Product reference"
        string store_id "Walmart store ID"
        string store_name "Store name"
        string store_address "Store address"
        decimal distance_miles "Distance from user"
        boolean in_stock "Stock at store"
        integer quantity "Available quantity"
        timestamp last_checked_at "Last availability check"
        timestamp created_at
        timestamp updated_at
    }

    SYNC_JOB {
        uuid id PK
        string job_type "inventory, price, full_catalog"
        string status "queued, in_progress, completed, failed"
        integer progress_percentage "0-100"
        integer total_products "Total to process"
        integer products_processed "Completed count"
        integer products_updated "Successfully updated"
        integer products_failed "Failed count"
        jsonb job_config "Job configuration"
        string initiated_by "User ID or system"
        timestamp started_at
        timestamp completed_at
        integer duration_seconds "Job duration"
        timestamp created_at
        timestamp updated_at
    }

    SYNC_JOB_ERROR {
        uuid id PK
        uuid sync_job_id FK "Job reference"
        uuid product_id FK "Product that failed"
        string error_code "Error category"
        string error_message "Error description"
        jsonb error_details "Full error context"
        integer retry_count "Retry attempts"
        timestamp occurred_at
    }
```

## Database Tables

### walmart_product

Main product catalog table storing product information from Walmart.

```sql
CREATE TABLE walmart_product (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    walmart_sku VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(500) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    in_stock BOOLEAN DEFAULT FALSE,
    stock_quantity INTEGER DEFAULT 0,
    image_url TEXT,
    image_urls JSONB DEFAULT '[]',
    brand VARCHAR(100),
    manufacturer VARCHAR(200),
    upc VARCHAR(12),
    category_id UUID REFERENCES product_category(id),
    specifications JSONB DEFAULT '{}',
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_synced_at TIMESTAMP
);

-- Indexes
CREATE INDEX idx_walmart_product_sku ON walmart_product(walmart_sku);
CREATE INDEX idx_walmart_product_brand ON walmart_product(brand);
CREATE INDEX idx_walmart_product_category ON walmart_product(category_id);
CREATE INDEX idx_walmart_product_in_stock ON walmart_product(in_stock);
CREATE INDEX idx_walmart_product_upc ON walmart_product(upc);
CREATE INDEX idx_walmart_product_updated ON walmart_product(updated_at DESC);
CREATE INDEX idx_walmart_product_last_synced ON walmart_product(last_synced_at);

-- Full-text search index
CREATE INDEX idx_walmart_product_search ON walmart_product
    USING GIN(to_tsvector('english', name || ' ' || COALESCE(description, '')));
```

### product_category

Product categorization and hierarchy.

```sql
CREATE TABLE product_category (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(200) UNIQUE NOT NULL,
    path TEXT[] NOT NULL,  -- e.g., ['Food', 'Dairy', 'Milk']
    parent_id UUID REFERENCES product_category(id),
    display_order INTEGER DEFAULT 0,
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_category_parent ON product_category(parent_id);
CREATE INDEX idx_category_path ON product_category USING GIN(path);
CREATE INDEX idx_category_slug ON product_category(slug);
```

### inventory_sync_log

Tracks all inventory synchronization events.

```sql
CREATE TABLE inventory_sync_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES walmart_product(id) ON DELETE CASCADE,
    sync_job_id UUID REFERENCES sync_job(id) ON DELETE SET NULL,
    previous_quantity INTEGER,
    new_quantity INTEGER,
    previous_stock_status BOOLEAN,
    new_stock_status BOOLEAN,
    sync_source VARCHAR(50) DEFAULT 'scheduled',
    synced_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sync_log_product ON inventory_sync_log(product_id);
CREATE INDEX idx_sync_log_job ON inventory_sync_log(sync_job_id);
CREATE INDEX idx_sync_log_time ON inventory_sync_log(synced_at DESC);
```

### price_history

Historical price tracking for trend analysis.

```sql
CREATE TABLE price_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID REFERENCES walmart_product(id) ON DELETE CASCADE,
    price DECIMAL(10, 2) NOT NULL,
    original_price DECIMAL(10, 2),
    on_sale BOOLEAN DEFAULT FALSE,
    discount_percentage DECIMAL(5, 2),
    sale_start_date TIMESTAMP,
    sale_end_date TIMESTAMP,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_price_history_product ON price_history(product_id);
CREATE INDEX idx_price_history_recorded ON price_history(recorded_at DESC);
CREATE INDEX idx_price_history_on_sale ON price_history(on_sale, recorded_at);
```

### sync_job

Tracks background synchronization jobs.

```sql
CREATE TABLE sync_job (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_type VARCHAR(50) NOT NULL,  -- 'inventory', 'price', 'full_catalog'
    status VARCHAR(50) DEFAULT 'queued',  -- 'queued', 'in_progress', 'completed', 'failed'
    progress_percentage INTEGER DEFAULT 0,
    total_products INTEGER DEFAULT 0,
    products_processed INTEGER DEFAULT 0,
    products_updated INTEGER DEFAULT 0,
    products_failed INTEGER DEFAULT 0,
    job_config JSONB DEFAULT '{}',
    initiated_by VARCHAR(100),
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    duration_seconds INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sync_job_status ON sync_job(status);
CREATE INDEX idx_sync_job_type ON sync_job(job_type);
CREATE INDEX idx_sync_job_created ON sync_job(created_at DESC);
```

### sync_job_error

Logs errors during sync jobs.

```sql
CREATE TABLE sync_job_error (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sync_job_id UUID REFERENCES sync_job(id) ON DELETE CASCADE,
    product_id UUID REFERENCES walmart_product(id) ON DELETE SET NULL,
    error_code VARCHAR(100),
    error_message TEXT,
    error_details JSONB DEFAULT '{}',
    retry_count INTEGER DEFAULT 0,
    occurred_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sync_error_job ON sync_job_error(sync_job_id);
CREATE INDEX idx_sync_error_code ON sync_job_error(error_code);
```

## Common Queries

### Find Products by Search Term

```sql
SELECT id, walmart_sku, name, price, in_stock
FROM walmart_product
WHERE to_tsvector('english', name || ' ' || COALESCE(description, ''))
      @@ plainto_tsquery('english', 'organic milk')
  AND in_stock = TRUE
ORDER BY ts_rank(to_tsvector('english', name), plainto_tsquery('english', 'organic milk')) DESC
LIMIT 20;
```

### Get Price History for Product

```sql
SELECT
    price,
    on_sale,
    discount_percentage,
    recorded_at
FROM price_history
WHERE product_id = '123e4567-e89b-12d3-a456-426614174000'
ORDER BY recorded_at DESC
LIMIT 30;
```

### Latest Sync Job Status

```sql
SELECT
    job_type,
    status,
    progress_percentage,
    products_processed,
    total_products,
    started_at,
    duration_seconds
FROM sync_job
WHERE job_type = 'inventory'
ORDER BY created_at DESC
LIMIT 1;
```

### Products Not Synced in Last 24 Hours

```sql
SELECT id, walmart_sku, name, last_synced_at
FROM walmart_product
WHERE last_synced_at < NOW() - INTERVAL '24 hours'
   OR last_synced_at IS NULL
ORDER BY last_synced_at ASC NULLS FIRST
LIMIT 100;
```

## Data Retention Policy

| Table | Retention Period | Cleanup Strategy |
|-------|-----------------|------------------|
| **walmart_product** | Indefinite | Soft delete (archive inactive) |
| **inventory_sync_log** | 90 days | Automated job deletes old records |
| **price_history** | 1 year | Keep monthly snapshots beyond 1 year |
| **sync_job** | 30 days | Archive to S3, delete from DB |
| **sync_job_error** | 30 days | Delete with parent sync_job |

## Performance Considerations

### Partitioning

For high-volume tables, consider partitioning by date:

```sql
-- Partition inventory_sync_log by month
CREATE TABLE inventory_sync_log_2025_01 PARTITION OF inventory_sync_log
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

### Vacuum and Analyze

```sql
-- Schedule regular maintenance
VACUUM ANALYZE walmart_product;
VACUUM ANALYZE price_history;
```

### Connection Pooling

- **Min Connections**: 10
- **Max Connections**: 20
- **Idle Timeout**: 10 seconds
- **Max Lifetime**: 30 minutes
