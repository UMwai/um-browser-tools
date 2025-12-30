# um-browser-tools Data Model Specification

## Overview

This document defines the data structures and models used throughout the um-browser-tools platform, covering job definitions, scraping results, session management, and system metadata.

---

## Core Data Models

### Job Model

```python
from dataclasses import dataclass
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum

class JobType(Enum):
    SCRAPE = "scrape"
    SCRAPE_BATCH = "scrape_batch"
    SCRAPE_PAGINATED = "scrape_paginated"
    SCREENSHOT = "screenshot"
    PDF = "pdf"

class JobStatus(Enum):
    QUEUED = "queued"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"
    RETRYING = "retrying"

@dataclass
class Job:
    """Core job definition."""

    # Identity
    job_id: str
    type: JobType

    # Input
    url: Optional[str] = None
    urls: Optional[List[str]] = None
    template_id: Optional[str] = None
    selectors: Optional[Dict[str, 'Selector']] = None

    # Configuration
    options: 'ScrapeOptions' = None
    pagination: Optional['PaginationConfig'] = None

    # Output
    output_config: 'OutputConfig' = None
    callback_url: Optional[str] = None

    # Execution state
    status: JobStatus = JobStatus.QUEUED
    priority: int = 5  # 1-10, higher = more urgent

    # Progress tracking
    total_items: int = 0
    completed_items: int = 0
    failed_items: int = 0

    # Timing
    created_at: datetime = None
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None

    # Error handling
    retry_count: int = 0
    max_retries: int = 3
    last_error: Optional[str] = None

    # Metadata
    user_id: str = None
    tags: List[str] = None
```

### Selector Model

```python
class SelectorType(Enum):
    CSS = "css"
    XPATH = "xpath"
    TEXT = "text"
    JSON_PATH = "json_path"

class ExtractType(Enum):
    TEXT = "text"
    HTML = "html"
    ATTRIBUTE = "attribute"
    INNER_HTML = "inner_html"
    OUTER_HTML = "outer_html"

@dataclass
class Selector:
    """Data extraction selector definition."""

    type: SelectorType
    selector: str
    extract: ExtractType = ExtractType.TEXT

    # For attribute extraction
    attribute: Optional[str] = None

    # Multiple elements
    multiple: bool = False

    # Nested selectors for complex structures
    children: Optional[Dict[str, 'Selector']] = None

    # Validation
    required: bool = False
    default: Any = None

    # Transformation
    transform: Optional[str] = None  # trim, lowercase, price_to_float, etc.

    # Regex for text selector
    pattern: Optional[str] = None
    group: int = 0
```

### Scrape Options Model

```python
@dataclass
class ScrapeOptions:
    """Configuration for scraping behavior."""

    # Timing
    timeout_seconds: int = 30
    wait_for: Optional[str] = None  # Selector to wait for
    wait_timeout_ms: int = 10000
    delay_ms: int = 0  # Delay between requests

    # Navigation
    wait_until: str = "networkidle"  # load, domcontentloaded, networkidle

    # Scrolling
    scroll_to_bottom: bool = False
    scroll_delay_ms: int = 500
    max_scrolls: int = 50

    # Content loading
    load_images: bool = False
    load_fonts: bool = False
    block_resources: List[str] = None  # image, stylesheet, font, media

    # Screenshots
    screenshot: bool = False
    screenshot_full_page: bool = True

    # Browser
    headless: bool = True
    viewport_width: int = 1920
    viewport_height: int = 1080
    device_scale_factor: float = 1.0

    # Stealth
    stealth: bool = True
    user_agent: Optional[str] = None

    # Proxy
    proxy: Optional['ProxyConfig'] = None

    # Session
    session_id: Optional[str] = None

    # JavaScript
    execute_scripts: List[str] = None  # JS to run before extraction

    # Headers
    extra_headers: Dict[str, str] = None

    # Cookies
    cookies: List['Cookie'] = None
```

### Pagination Model

```python
class PaginationType(Enum):
    CLICK = "click"
    URL = "url"
    SCROLL = "scroll"
    API = "api"

class StopConditionType(Enum):
    EMPTY_RESULTS = "empty_results"
    MAX_PAGES = "max_pages"
    SELECTOR_MISSING = "selector_missing"
    DUPLICATE_CONTENT = "duplicate_content"
    CUSTOM = "custom"

@dataclass
class PaginationConfig:
    """Configuration for paginated scraping."""

    type: PaginationType

    # For click pagination
    next_selector: Optional[str] = None

    # For URL pagination
    url_pattern: Optional[str] = None  # https://example.com/page/{page}
    start_page: int = 1

    # For scroll pagination
    scroll_selector: Optional[str] = None
    load_more_selector: Optional[str] = None

    # Limits
    max_pages: int = 100
    max_items: int = 10000

    # Stop conditions
    stop_condition: StopConditionType = StopConditionType.EMPTY_RESULTS
    stop_selector: Optional[str] = None

    # Timing
    page_delay_ms: int = 1000
```

### Scrape Result Model

```python
@dataclass
class ScrapeResult:
    """Result from a single page scrape."""

    # Identity
    result_id: str
    job_id: str
    url: str

    # Status
    status: str  # success, failed, blocked, timeout

    # Extracted data
    data: Optional[Dict[str, Any]] = None

    # Raw content
    html: Optional[str] = None
    screenshot_url: Optional[str] = None

    # Validation
    validation_errors: List[str] = None

    # Metadata
    page_title: Optional[str] = None
    final_url: Optional[str] = None  # After redirects
    status_code: int = 200

    # Performance
    latency_ms: int = 0
    bytes_downloaded: int = 0

    # Execution details
    proxy_used: Optional[str] = None
    user_agent: Optional[str] = None
    retry_count: int = 0

    # Error
    error_message: Optional[str] = None
    error_type: Optional[str] = None  # timeout, blocked, captcha, etc.

    # Timing
    scraped_at: datetime = None
```

---

## Session & Authentication Models

### Session Model

```python
class SessionStatus(Enum):
    ACTIVE = "active"
    BLOCKED = "blocked"
    EXPIRED = "expired"
    INVALIDATED = "invalidated"

@dataclass
class Session:
    """Browser session with authentication state."""

    # Identity
    session_id: str
    name: str
    domain: str

    # Authentication state
    cookies: List['Cookie'] = None
    local_storage: Dict[str, str] = None
    session_storage: Dict[str, str] = None

    # Status
    status: SessionStatus = SessionStatus.ACTIVE

    # Health metrics
    last_used_at: Optional[datetime] = None
    request_count: int = 0
    success_count: int = 0
    failure_count: int = 0

    # Rotation
    proxy_rotation: bool = False
    user_agent_rotation: bool = False

    # Lifecycle
    created_at: datetime = None
    expires_at: Optional[datetime] = None
    invalidated_at: Optional[datetime] = None

    # Metadata
    user_id: str = None
    tags: List[str] = None

@dataclass
class Cookie:
    """Browser cookie."""

    name: str
    value: str
    domain: str
    path: str = "/"
    secure: bool = False
    http_only: bool = False
    same_site: str = "Lax"  # Strict, Lax, None
    expires: Optional[int] = None  # Unix timestamp
```

---

## Proxy Models

```python
class ProxyType(Enum):
    HTTP = "http"
    HTTPS = "https"
    SOCKS4 = "socks4"
    SOCKS5 = "socks5"

class ProxyProvider(Enum):
    STATIC = "static"
    BRIGHTDATA = "brightdata"
    OXYLABS = "oxylabs"
    SMARTPROXY = "smartproxy"
    CUSTOM = "custom"

@dataclass
class ProxyConfig:
    """Proxy configuration."""

    enabled: bool = True

    # Provider
    provider: ProxyProvider = ProxyProvider.STATIC

    # Direct proxy config
    host: Optional[str] = None
    port: Optional[int] = None
    username: Optional[str] = None
    password: Optional[str] = None
    type: ProxyType = ProxyType.HTTP

    # Provider-based selection
    country: Optional[str] = None  # ISO country code
    city: Optional[str] = None
    residential: bool = False
    sticky_session: bool = False
    session_duration_minutes: int = 10

@dataclass
class ProxyHealth:
    """Proxy health metrics."""

    proxy_id: str
    host: str
    port: int

    # Health status
    is_healthy: bool = True
    last_check_at: datetime = None

    # Performance
    success_rate: float = 1.0
    avg_latency_ms: int = 0

    # Blocking
    blocked_domains: List[str] = None
    block_count: int = 0
    last_blocked_at: Optional[datetime] = None

    # Usage
    request_count: int = 0
    bytes_transferred: int = 0
```

---

## Template Model

```python
@dataclass
class ScrapeTemplate:
    """Reusable scraping template."""

    # Identity
    template_id: str
    name: str
    description: Optional[str] = None

    # Scope
    domain_pattern: str  # Regex or glob pattern
    url_pattern: Optional[str] = None

    # Selectors
    selectors: Dict[str, Selector] = None

    # Options
    options: ScrapeOptions = None
    pagination: Optional[PaginationConfig] = None

    # Validation
    schema: Optional[Dict] = None  # JSON Schema for validation

    # Metadata
    version: int = 1
    created_at: datetime = None
    updated_at: Optional[datetime] = None
    created_by: str = None

    # Usage stats
    usage_count: int = 0
    success_rate: float = 1.0

    # Status
    is_active: bool = True
    is_public: bool = False

    # Tags
    tags: List[str] = None
```

---

## Database Schema

### Jobs Table

```sql
CREATE TABLE jobs (
    job_id VARCHAR(64) PRIMARY KEY,
    type VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'queued',
    priority INTEGER NOT NULL DEFAULT 5,

    -- Input
    url TEXT,
    urls JSONB,
    template_id VARCHAR(64) REFERENCES templates(template_id),
    selectors JSONB,
    options JSONB,
    pagination JSONB,

    -- Output
    output_config JSONB,
    callback_url TEXT,

    -- Progress
    total_items INTEGER DEFAULT 0,
    completed_items INTEGER DEFAULT 0,
    failed_items INTEGER DEFAULT 0,

    -- Retry
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    last_error TEXT,

    -- Timing
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,

    -- Ownership
    user_id VARCHAR(64) NOT NULL,
    tags TEXT[],

    -- Indexes
    CONSTRAINT valid_status CHECK (
        status IN ('queued', 'running', 'completed', 'failed', 'cancelled', 'retrying')
    )
);

CREATE INDEX idx_jobs_status ON jobs(status);
CREATE INDEX idx_jobs_user ON jobs(user_id);
CREATE INDEX idx_jobs_created ON jobs(created_at DESC);
CREATE INDEX idx_jobs_type_status ON jobs(type, status);
```

### Results Table

```sql
CREATE TABLE results (
    result_id VARCHAR(64) PRIMARY KEY,
    job_id VARCHAR(64) NOT NULL REFERENCES jobs(job_id),
    url TEXT NOT NULL,

    -- Status
    status VARCHAR(20) NOT NULL,

    -- Data
    data JSONB,
    html TEXT,
    screenshot_url TEXT,

    -- Validation
    validation_errors JSONB,

    -- Metadata
    page_title TEXT,
    final_url TEXT,
    status_code INTEGER,

    -- Performance
    latency_ms INTEGER,
    bytes_downloaded INTEGER,

    -- Execution
    proxy_used TEXT,
    user_agent TEXT,
    retry_count INTEGER DEFAULT 0,

    -- Error
    error_message TEXT,
    error_type VARCHAR(50),

    -- Timing
    scraped_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_results_job ON results(job_id);
CREATE INDEX idx_results_status ON results(status);
CREATE INDEX idx_results_scraped ON results(scraped_at DESC);
```

### Sessions Table

```sql
CREATE TABLE sessions (
    session_id VARCHAR(64) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    domain VARCHAR(255) NOT NULL,

    -- Auth state
    cookies JSONB,
    local_storage JSONB,
    session_storage JSONB,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active',

    -- Metrics
    last_used_at TIMESTAMPTZ,
    request_count INTEGER DEFAULT 0,
    success_count INTEGER DEFAULT 0,
    failure_count INTEGER DEFAULT 0,

    -- Config
    proxy_rotation BOOLEAN DEFAULT FALSE,
    user_agent_rotation BOOLEAN DEFAULT FALSE,

    -- Lifecycle
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ,
    invalidated_at TIMESTAMPTZ,

    -- Ownership
    user_id VARCHAR(64) NOT NULL,
    tags TEXT[]
);

CREATE INDEX idx_sessions_domain ON sessions(domain);
CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_status ON sessions(status);
```

### Templates Table

```sql
CREATE TABLE templates (
    template_id VARCHAR(64) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Scope
    domain_pattern TEXT NOT NULL,
    url_pattern TEXT,

    -- Config
    selectors JSONB NOT NULL,
    options JSONB,
    pagination JSONB,
    schema JSONB,

    -- Versioning
    version INTEGER NOT NULL DEFAULT 1,

    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    is_public BOOLEAN DEFAULT FALSE,

    -- Stats
    usage_count INTEGER DEFAULT 0,
    success_rate DECIMAL(5,4) DEFAULT 1.0,

    -- Timing
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ,

    -- Ownership
    created_by VARCHAR(64) NOT NULL,
    tags TEXT[]
);

CREATE INDEX idx_templates_domain ON templates(domain_pattern);
CREATE INDEX idx_templates_active ON templates(is_active);
CREATE UNIQUE INDEX idx_templates_name_user ON templates(name, created_by);
```

### Proxy Health Table

```sql
CREATE TABLE proxy_health (
    proxy_id VARCHAR(64) PRIMARY KEY,
    host VARCHAR(255) NOT NULL,
    port INTEGER NOT NULL,
    provider VARCHAR(50),

    -- Health
    is_healthy BOOLEAN DEFAULT TRUE,
    last_check_at TIMESTAMPTZ,

    -- Performance
    success_rate DECIMAL(5,4) DEFAULT 1.0,
    avg_latency_ms INTEGER DEFAULT 0,

    -- Blocking
    blocked_domains TEXT[],
    block_count INTEGER DEFAULT 0,
    last_blocked_at TIMESTAMPTZ,

    -- Usage
    request_count INTEGER DEFAULT 0,
    bytes_transferred BIGINT DEFAULT 0,

    -- Timing
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ
);

CREATE INDEX idx_proxy_health_healthy ON proxy_health(is_healthy);
CREATE INDEX idx_proxy_health_provider ON proxy_health(provider);
```

---

## Redis Data Structures

### Job Queue

```
# Priority queues
jobs:queue:high    -> List[job_id]
jobs:queue:normal  -> List[job_id]
jobs:queue:low     -> List[job_id]

# Job data
jobs:data:{job_id} -> Hash {
    type, status, priority, url, urls, selectors, options,
    created_at, started_at, total, completed, failed
}

# Job results (temporary)
jobs:results:{job_id} -> List[result_json]

# Processing status
jobs:processing      -> Set[job_id]
jobs:worker:{worker_id} -> job_id  # Current job
```

### Session Cache

```
# Session data
sessions:{session_id} -> Hash {
    domain, status, cookies, local_storage,
    last_used, request_count, success_count
}

# Domain index
sessions:domain:{domain} -> Set[session_id]

# Active sessions
sessions:active -> SortedSet[session_id, last_used_ts]
```

### Proxy Pool

```
# Available proxies by provider
proxies:pool:{provider} -> SortedSet[proxy_id, score]

# Proxy data
proxies:data:{proxy_id} -> Hash {
    host, port, provider, is_healthy,
    success_rate, avg_latency, block_count
}

# Blocked proxies per domain
proxies:blocked:{domain} -> Set[proxy_id]

# Rate limiting
proxies:rate:{proxy_id}:{domain} -> Counter (with TTL)
```

### Metrics

```
# Request counts
metrics:requests:{date} -> Counter
metrics:requests:{date}:{domain} -> Counter

# Success/failure
metrics:success:{date} -> Counter
metrics:failure:{date}:{error_type} -> Counter

# Latency histogram
metrics:latency:{date} -> SortedSet[latency, timestamp]
```

---

## Event Models

### Webhook Events

```python
@dataclass
class WebhookEvent:
    """Webhook payload structure."""

    event: str  # job.completed, job.failed, session.expired
    timestamp: datetime
    data: Dict[str, Any]
    signature: str  # HMAC-SHA256

# Event types
class JobEvent:
    QUEUED = "job.queued"
    STARTED = "job.started"
    PROGRESS = "job.progress"
    COMPLETED = "job.completed"
    FAILED = "job.failed"
    CANCELLED = "job.cancelled"

class SessionEvent:
    CREATED = "session.created"
    BLOCKED = "session.blocked"
    EXPIRED = "session.expired"
    INVALIDATED = "session.invalidated"
```

---

## Data Validation

### JSON Schema for Extracted Data

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["name", "price"],
  "properties": {
    "name": {
      "type": "string",
      "minLength": 1,
      "maxLength": 500
    },
    "price": {
      "type": "number",
      "minimum": 0
    },
    "description": {
      "type": "string",
      "maxLength": 10000
    },
    "images": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      },
      "maxItems": 50
    },
    "sku": {
      "type": "string",
      "pattern": "^[A-Z0-9-]+$"
    }
  },
  "additionalProperties": true
}
```

---

## Data Retention

| Data Type | Retention | Storage |
|-----------|-----------|---------|
| Job metadata | 90 days | PostgreSQL |
| Scrape results | 30 days | PostgreSQL |
| HTML content | 7 days | S3 |
| Screenshots | 7 days | S3 |
| Session data | Until expiry | Redis + PostgreSQL |
| Proxy metrics | 30 days | PostgreSQL |
| Access logs | 90 days | CloudWatch |
