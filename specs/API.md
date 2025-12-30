# um-browser-tools API Specification

## Overview

The um-browser-tools platform exposes REST APIs for managing browser automation jobs, scraping templates, and session management. All APIs follow OpenAPI 3.0 specification.

---

## Base Configuration

### Endpoints

| Environment | Base URL |
|-------------|----------|
| Development | `http://localhost:8080/api/v1` |
| Staging | `https://api.staging.browser-tools.io/v1` |
| Production | `https://api.browser-tools.io/v1` |

### Authentication

```http
Authorization: Bearer <api_key>
X-API-Key: <api_key>
```

### Rate Limiting

| Tier | Requests/min | Concurrent Jobs |
|------|--------------|-----------------|
| Free | 60 | 5 |
| Standard | 600 | 50 |
| Enterprise | 6000 | 500 |

---

## Jobs API

### Create Scrape Job

```http
POST /jobs
```

**Request Body:**

```json
{
  "type": "scrape",
  "url": "https://example.com/products",
  "selectors": {
    "title": {
      "type": "css",
      "selector": "h1.product-title",
      "extract": "text"
    },
    "price": {
      "type": "css",
      "selector": ".price-value",
      "extract": "text",
      "transform": "float"
    },
    "images": {
      "type": "css",
      "selector": ".product-image img",
      "extract": "attribute",
      "attribute": "src",
      "multiple": true
    }
  },
  "options": {
    "wait_for": ".product-title",
    "timeout_seconds": 30,
    "screenshot": true,
    "proxy": {
      "enabled": true,
      "country": "US"
    },
    "stealth": true
  },
  "output": {
    "format": "json",
    "destination": "s3://bucket/results/"
  },
  "callback_url": "https://my-app.com/webhook"
}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "job_id": "job-abc123",
    "status": "queued",
    "created_at": "2024-01-15T10:30:00Z",
    "estimated_completion": "2024-01-15T10:31:00Z"
  }
}
```

### Create Batch Scrape Job

```http
POST /jobs/batch
```

**Request Body:**

```json
{
  "type": "scrape_batch",
  "urls": [
    "https://example.com/product/1",
    "https://example.com/product/2",
    "https://example.com/product/3"
  ],
  "selectors": {
    "title": {"type": "css", "selector": "h1", "extract": "text"},
    "price": {"type": "css", "selector": ".price", "extract": "text"}
  },
  "options": {
    "concurrency": 5,
    "delay_ms": 1000,
    "retry_attempts": 3
  },
  "output": {
    "format": "parquet",
    "destination": "s3://bucket/batch-results/"
  }
}
```

### Create Pagination Job

```http
POST /jobs/paginate
```

**Request Body:**

```json
{
  "type": "scrape_paginated",
  "start_url": "https://example.com/products?page=1",
  "selectors": {
    "items": {
      "type": "css",
      "selector": ".product-card",
      "multiple": true,
      "children": {
        "name": {"selector": ".name", "extract": "text"},
        "price": {"selector": ".price", "extract": "text"}
      }
    }
  },
  "pagination": {
    "type": "click",
    "next_selector": ".next-page",
    "max_pages": 50,
    "stop_condition": {
      "type": "empty_results"
    }
  }
}
```

### Get Job Status

```http
GET /jobs/{job_id}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "job_id": "job-abc123",
    "type": "scrape_batch",
    "status": "running",
    "progress": {
      "total": 100,
      "completed": 45,
      "failed": 2,
      "pending": 53
    },
    "created_at": "2024-01-15T10:30:00Z",
    "started_at": "2024-01-15T10:30:05Z",
    "metrics": {
      "avg_latency_ms": 2500,
      "success_rate": 0.96,
      "proxy_rotations": 5
    }
  }
}
```

### Get Job Results

```http
GET /jobs/{job_id}/results
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| format | string | json, csv (default: json) |
| limit | int | Max results (default: 100) |
| offset | int | Pagination offset |

**Response:**

```json
{
  "status": "success",
  "data": {
    "job_id": "job-abc123",
    "results": [
      {
        "url": "https://example.com/product/1",
        "status": "success",
        "data": {
          "title": "Product Name",
          "price": 29.99,
          "images": ["https://..."]
        },
        "metadata": {
          "scraped_at": "2024-01-15T10:30:15Z",
          "latency_ms": 2100
        }
      }
    ],
    "pagination": {
      "total": 100,
      "limit": 100,
      "offset": 0
    }
  }
}
```

### Cancel Job

```http
DELETE /jobs/{job_id}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "job_id": "job-abc123",
    "status": "cancelled",
    "cancelled_at": "2024-01-15T10:35:00Z"
  }
}
```

### List Jobs

```http
GET /jobs
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Filter by status |
| type | string | Filter by job type |
| since | datetime | Created after |
| limit | int | Max results |

---

## Templates API

### Create Template

```http
POST /templates
```

**Request Body:**

```json
{
  "name": "ecommerce-product",
  "description": "Extract product details from e-commerce sites",
  "domain_pattern": "*.example.com",
  "selectors": {
    "name": {
      "type": "css",
      "selector": "h1.product-title",
      "extract": "text",
      "required": true
    },
    "price": {
      "type": "css",
      "selector": ".price",
      "extract": "text",
      "transform": "price_to_float",
      "required": true
    },
    "description": {
      "type": "css",
      "selector": ".description",
      "extract": "html"
    },
    "sku": {
      "type": "xpath",
      "selector": "//meta[@property='product:sku']/@content",
      "extract": "text"
    },
    "images": {
      "type": "css",
      "selector": ".gallery img",
      "extract": "attribute",
      "attribute": "src",
      "multiple": true,
      "transform": "absolute_url"
    },
    "variants": {
      "type": "css",
      "selector": ".variant-option",
      "multiple": true,
      "children": {
        "name": {"selector": ".variant-name"},
        "value": {"selector": ".variant-value"}
      }
    }
  },
  "options": {
    "wait_for": ".product-title",
    "scroll_to_bottom": true,
    "load_images": false
  },
  "schema": {
    "type": "object",
    "required": ["name", "price"],
    "properties": {
      "name": {"type": "string"},
      "price": {"type": "number", "minimum": 0},
      "description": {"type": "string"},
      "sku": {"type": "string"},
      "images": {"type": "array", "items": {"type": "string", "format": "uri"}}
    }
  }
}
```

### Get Template

```http
GET /templates/{template_id}
```

### Update Template

```http
PUT /templates/{template_id}
```

### Delete Template

```http
DELETE /templates/{template_id}
```

### Test Template

```http
POST /templates/{template_id}/test
```

**Request Body:**

```json
{
  "url": "https://example.com/product/123",
  "options": {
    "screenshot": true
  }
}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "url": "https://example.com/product/123",
    "extracted_data": {
      "name": "Example Product",
      "price": 29.99,
      "images": ["https://..."]
    },
    "validation": {
      "valid": true,
      "errors": []
    },
    "screenshot_url": "https://storage.../screenshot.png",
    "execution_time_ms": 2500
  }
}
```

---

## Sessions API

### Create Session

```http
POST /sessions
```

**Request Body:**

```json
{
  "name": "linkedin-session",
  "domain": "linkedin.com",
  "cookies": [
    {
      "name": "li_at",
      "value": "...",
      "domain": ".linkedin.com",
      "path": "/",
      "secure": true,
      "httpOnly": true,
      "expires": 1705312800
    }
  ],
  "local_storage": {
    "key1": "value1"
  },
  "options": {
    "persist": true,
    "rotate_proxy": true
  }
}
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "session_id": "sess-abc123",
    "name": "linkedin-session",
    "domain": "linkedin.com",
    "status": "active",
    "created_at": "2024-01-15T10:30:00Z",
    "expires_at": "2024-01-22T10:30:00Z"
  }
}
```

### Get Session Status

```http
GET /sessions/{session_id}
```

### Refresh Session

```http
POST /sessions/{session_id}/refresh
```

### Invalidate Session

```http
DELETE /sessions/{session_id}
```

---

## Proxy API

### Get Proxy Status

```http
GET /proxies/status
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "pools": [
      {
        "provider": "brightdata",
        "type": "residential",
        "total": 1000,
        "healthy": 950,
        "avg_latency_ms": 250
      },
      {
        "provider": "static",
        "type": "datacenter",
        "total": 100,
        "healthy": 95,
        "avg_latency_ms": 50
      }
    ],
    "usage": {
      "today": 50000,
      "limit": 100000
    }
  }
}
```

### Test Proxy

```http
POST /proxies/test
```

**Request Body:**

```json
{
  "proxy": "http://user:pass@proxy.example.com:8080",
  "target_url": "https://httpbin.org/ip"
}
```

---

## CAPTCHA API

### Get CAPTCHA Balance

```http
GET /captcha/balance
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "provider": "2captcha",
    "balance_usd": 25.50,
    "solved_today": 150,
    "avg_solve_time_seconds": 25
  }
}
```

---

## Webhooks

### Webhook Payload Format

```json
{
  "event": "job.completed",
  "timestamp": "2024-01-15T10:35:00Z",
  "data": {
    "job_id": "job-abc123",
    "status": "success",
    "results_count": 100,
    "failed_count": 2,
    "results_url": "/api/v1/jobs/job-abc123/results"
  },
  "signature": "sha256=..."
}
```

### Event Types

| Event | Description |
|-------|-------------|
| job.queued | Job added to queue |
| job.started | Job execution started |
| job.progress | Progress update (every 10%) |
| job.completed | Job finished successfully |
| job.failed | Job failed |
| session.expired | Session became invalid |

---

## Selector Specification

### CSS Selector

```json
{
  "type": "css",
  "selector": "div.product h1",
  "extract": "text|html|attribute",
  "attribute": "href",
  "multiple": false,
  "required": true,
  "transform": "trim|lowercase|price_to_float"
}
```

### XPath Selector

```json
{
  "type": "xpath",
  "selector": "//div[@class='product']//h1/text()",
  "extract": "text",
  "multiple": false
}
```

### Text Selector

```json
{
  "type": "text",
  "pattern": "Price: $([0-9.]+)",
  "group": 1,
  "transform": "float"
}
```

### Nested Selectors

```json
{
  "type": "css",
  "selector": ".product-card",
  "multiple": true,
  "children": {
    "name": {"selector": ".name", "extract": "text"},
    "price": {"selector": ".price", "extract": "text"},
    "link": {"selector": "a", "extract": "attribute", "attribute": "href"}
  }
}
```

---

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid API key |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource doesn't exist |
| 409 | Conflict - Resource already exists |
| 422 | Validation Error - Invalid selectors/options |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable - Workers busy |

### Error Response Format

```json
{
  "status": "error",
  "errors": [
    {
      "code": "INVALID_SELECTOR",
      "message": "CSS selector syntax error",
      "field": "selectors.title.selector",
      "details": "Unexpected token at position 15"
    }
  ],
  "meta": {
    "request_id": "req-abc123"
  }
}
```

---

## SDK Examples

### Python

```python
from um_browser_tools import Client

client = Client(api_key="your-api-key")

# Simple scrape
result = client.scrape(
    url="https://example.com/product/123",
    selectors={
        "title": {"type": "css", "selector": "h1"},
        "price": {"type": "css", "selector": ".price"}
    }
)
print(result.data)

# Batch scrape
job = client.scrape_batch(
    urls=["https://example.com/1", "https://example.com/2"],
    selectors={"title": {"type": "css", "selector": "h1"}},
    concurrency=5
)

# Wait for completion
job.wait()
for result in job.results():
    print(result.data)

# Use template
job = client.scrape_with_template(
    template="ecommerce-product",
    url="https://example.com/product/456"
)
```

### JavaScript

```javascript
import { BrowserToolsClient } from '@um/browser-tools-sdk';

const client = new BrowserToolsClient({ apiKey: 'your-api-key' });

// Simple scrape
const result = await client.scrape({
  url: 'https://example.com/product/123',
  selectors: {
    title: { type: 'css', selector: 'h1' },
    price: { type: 'css', selector: '.price' }
  }
});

console.log(result.data);

// Stream batch results
const stream = client.scrapeBatchStream({
  urls: ['https://example.com/1', 'https://example.com/2'],
  selectors: { title: { type: 'css', selector: 'h1' } }
});

for await (const result of stream) {
  console.log(result.data);
}
```

---

## CLI Usage

```bash
# Single URL scrape
um-browser scrape "https://example.com" \
  --selector "title:css:h1" \
  --selector "price:css:.price" \
  --output results.json

# Batch scrape from file
um-browser batch urls.txt \
  --template ecommerce-product \
  --concurrency 10 \
  --output results/

# Test template
um-browser template test my-template \
  --url "https://example.com/product/1"

# Session management
um-browser session create --name linkedin \
  --cookies cookies.json
```
