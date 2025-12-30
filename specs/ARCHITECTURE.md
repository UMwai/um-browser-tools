# um-browser-tools System Architecture

## Overview

um-browser-tools is a modular browser automation platform built on Playwright, designed for reliable web scraping, automated testing, and data extraction at scale. The architecture emphasizes anti-detection, session management, and distributed execution.

---

## High-Level Architecture

```
                                    +------------------+
                                    |    CLI / API     |
                                    +--------+---------+
                                             |
                              +--------------+--------------+
                              |                             |
                    +---------v---------+         +---------v---------+
                    |    Job Manager    |         |  Template Engine  |
                    +---------+---------+         +---------+---------+
                              |                             |
                    +---------v-----------------------------v---------+
                    |                  Job Queue (Redis)              |
                    +---------+-----------------------------+---------+
                              |                             |
              +---------------+---------------+             |
              |               |               |             |
      +-------v-------+ +-----v-----+ +-------v-------+     |
      |   Worker 1    | | Worker 2  | |   Worker N    |     |
      +-------+-------+ +-----+-----+ +-------+-------+     |
              |               |               |             |
              +---------------+---------------+             |
                              |                             |
                    +---------v---------+         +---------v---------+
                    |   Browser Pool    |         |  Stealth Engine   |
                    +---------+---------+         +---------+---------+
                              |                             |
                    +---------v-----------------------------v---------+
                    |                  Proxy Manager                  |
                    +---------+-----------------------------+---------+
                              |
                    +---------v---------+
                    |   Target Sites    |
                    +-------------------+
```

---

## Component Architecture

### 1. Browser Engine Layer

```
src/browser/
├── __init__.py
├── engine.py              # Core browser management
├── context.py             # Browser context handling
├── page.py                # Page wrapper with helpers
├── pool.py                # Browser instance pooling
├── stealth/
│   ├── __init__.py
│   ├── webdriver.py       # WebDriver property hiding
│   ├── fingerprint.py     # Canvas/WebGL spoofing
│   ├── navigator.py       # Navigator properties
│   └── timing.py          # Human-like timing
└── utils/
    ├── wait.py            # Smart wait strategies
    ├── scroll.py          # Scroll automation
    └── screenshot.py      # Screenshot utilities
```

#### Browser Pool Interface

```python
class BrowserPool:
    """Manages browser instances with pooling and recycling."""

    def __init__(
        self,
        max_instances: int = 10,
        browser_type: str = "chromium",
        headless: bool = True,
        stealth: bool = True
    ):
        pass

    async def acquire(
        self,
        proxy: Optional[ProxyConfig] = None,
        cookies: Optional[List[Cookie]] = None
    ) -> BrowserContext:
        """Acquire a browser context from the pool."""
        pass

    async def release(self, context: BrowserContext) -> None:
        """Release context back to pool or destroy if unhealthy."""
        pass

    async def health_check(self) -> PoolHealth:
        """Check pool health and recycle stale instances."""
        pass
```

### 2. Proxy Management Layer

```
src/proxy/
├── __init__.py
├── manager.py             # Proxy pool orchestration
├── providers/
│   ├── __init__.py
│   ├── base.py            # Provider interface
│   ├── brightdata.py      # Bright Data integration
│   ├── oxylabs.py         # Oxylabs integration
│   ├── static.py          # Static proxy list
│   └── rotating.py        # Self-rotating proxies
├── health.py              # Proxy health checking
├── selector.py            # Proxy selection strategies
└── geo.py                 # Geographic targeting
```

#### Proxy Manager Interface

```python
class ProxyManager:
    """Manages proxy rotation and health."""

    async def get_proxy(
        self,
        target_url: str,
        country: Optional[str] = None,
        sticky_session: bool = False
    ) -> ProxyConfig:
        """Get a healthy proxy for the target."""
        pass

    async def report_failure(
        self,
        proxy: ProxyConfig,
        error_type: str
    ) -> None:
        """Report proxy failure for health tracking."""
        pass

    async def report_success(
        self,
        proxy: ProxyConfig,
        latency_ms: int
    ) -> None:
        """Report successful request for scoring."""
        pass
```

### 3. Extraction Framework

```
src/extraction/
├── __init__.py
├── scraper.py             # Main scraper class
├── selectors/
│   ├── __init__.py
│   ├── css.py             # CSS selector engine
│   ├── xpath.py           # XPath selector engine
│   ├── text.py            # Text-based selection
│   └── ai.py              # AI-powered selection
├── extractors/
│   ├── __init__.py
│   ├── text.py            # Text extraction
│   ├── table.py           # Table extraction
│   ├── list.py            # List extraction
│   └── structured.py      # Structured data extraction
├── pagination/
│   ├── __init__.py
│   ├── click.py           # Click-based pagination
│   ├── url.py             # URL-based pagination
│   └── scroll.py          # Infinite scroll
└── templates/
    ├── __init__.py
    ├── base.py            # Template base class
    ├── ecommerce.py       # E-commerce templates
    └── social.py          # Social media templates
```

#### Scraper Interface

```python
class Scraper:
    """Main scraping interface."""

    def __init__(
        self,
        template: Optional[ScrapeTemplate] = None,
        browser_pool: Optional[BrowserPool] = None,
        proxy_manager: Optional[ProxyManager] = None
    ):
        pass

    async def scrape(
        self,
        url: str,
        selectors: Dict[str, Selector],
        options: ScrapeOptions = ScrapeOptions()
    ) -> ScrapeResult:
        """Scrape a single URL with given selectors."""
        pass

    async def scrape_batch(
        self,
        urls: List[str],
        selectors: Dict[str, Selector],
        concurrency: int = 5
    ) -> AsyncIterator[ScrapeResult]:
        """Scrape multiple URLs concurrently."""
        pass

    async def scrape_with_pagination(
        self,
        start_url: str,
        selectors: Dict[str, Selector],
        pagination: PaginationConfig,
        max_pages: int = 100
    ) -> AsyncIterator[ScrapeResult]:
        """Scrape paginated content."""
        pass
```

### 4. Job Queue System

```
src/jobs/
├── __init__.py
├── queue.py               # Redis queue wrapper
├── worker.py              # Worker process
├── scheduler.py           # Cron scheduling
├── job.py                 # Job definition
├── result.py              # Result handling
└── retry.py               # Retry strategies
```

#### Job Queue Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                         Job Queue (Redis)                       │
├────────────────┬────────────────┬────────────────┬─────────────┤
│   High Queue   │  Normal Queue  │   Low Queue    │  DLQ        │
│   (Priority 1) │  (Priority 2)  │  (Priority 3)  │  (Failed)   │
└───────┬────────┴───────┬────────┴───────┬────────┴──────┬──────┘
        │                │                │               │
        └────────────────┼────────────────┘               │
                         │                                │
              ┌──────────┴──────────┐                     │
              │    Worker Pool      │                     │
              │  ┌───┐ ┌───┐ ┌───┐  │                     │
              │  │ W │ │ W │ │ W │  │──── Retry ──────────┘
              │  └───┘ └───┘ └───┘  │
              └─────────────────────┘
```

### 5. CAPTCHA Handling

```
src/captcha/
├── __init__.py
├── detector.py            # CAPTCHA type detection
├── handler.py             # CAPTCHA flow management
├── solvers/
│   ├── __init__.py
│   ├── base.py            # Solver interface
│   ├── twocaptcha.py      # 2Captcha integration
│   ├── anticaptcha.py     # Anti-Captcha integration
│   └── hcaptcha.py        # hCaptcha solver
└── callback.py            # Solution callback handling
```

### 6. Data Output Layer

```
src/output/
├── __init__.py
├── formatters/
│   ├── __init__.py
│   ├── json.py            # JSON output
│   ├── csv.py             # CSV output
│   └── parquet.py         # Parquet output
├── storage/
│   ├── __init__.py
│   ├── local.py           # Local file storage
│   ├── s3.py              # S3 upload
│   └── database.py        # Database insertion
└── pipeline.py            # Output pipeline orchestration
```

---

## Data Flow

### Single Page Scrape

```
1. Job received from queue
2. Worker acquires browser context from pool
3. Proxy selected based on target domain
4. Stealth settings applied
5. Page navigation with smart waits
6. CAPTCHA detected? -> Solve and retry
7. Selectors executed
8. Data extracted and validated
9. Results stored (file/DB/S3)
10. Browser context released
11. Job marked complete
```

### Batch Scrape Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  URL List   │────>│ Job Queue   │────>│  Workers    │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                           ┌───────────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────v──────┐ ┌───v────┐ ┌─────v─────┐
       │  Browser 1  │ │ Br. 2  │ │ Browser N │
       └──────┬──────┘ └───┬────┘ └─────┬─────┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────v──────┐
                    │   Results   │
                    │  Collector  │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────v──────┐ ┌───v────┐ ┌─────v─────┐
       │    JSON     │ │   S3   │ │  Database │
       └─────────────┘ └────────┘ └───────────┘
```

---

## Stealth Architecture

### Anti-Detection Layers

```
Layer 1: Browser Launch
├── Disable automation flags
├── Set realistic window size
├── Configure viewport
└── Set language/timezone

Layer 2: Context Setup
├── Inject stealth scripts
├── Spoof navigator properties
├── Override WebDriver detection
└── Configure realistic headers

Layer 3: Page Interaction
├── Human-like mouse movements
├── Randomized typing speed
├── Natural scroll behavior
└── Random delays between actions

Layer 4: Request Handling
├── Rotate User-Agents
├── Manage cookies realistically
├── Handle fingerprinting
└── Proxy rotation per request
```

### Fingerprint Spoofing

```python
class FingerprintConfig:
    """Browser fingerprint configuration."""

    # Screen properties
    screen_width: int = 1920
    screen_height: int = 1080
    color_depth: int = 24
    pixel_ratio: float = 1.0

    # Navigator properties
    platform: str = "Win32"
    vendor: str = "Google Inc."
    languages: List[str] = ["en-US", "en"]
    hardware_concurrency: int = 8
    device_memory: int = 8

    # WebGL properties
    webgl_vendor: str = "Google Inc. (NVIDIA)"
    webgl_renderer: str = "ANGLE (NVIDIA, ...)"

    # Audio context
    audio_context_hash: str = "..."

    # Canvas fingerprint
    canvas_noise: float = 0.0001  # Noise injection level
```

---

## Session Management

### Cookie Persistence

```
src/session/
├── __init__.py
├── manager.py             # Session orchestration
├── storage/
│   ├── __init__.py
│   ├── redis.py           # Redis session storage
│   ├── sqlite.py          # Local SQLite storage
│   └── encrypted.py       # Encrypted storage
└── rotation.py            # Session rotation logic
```

### Session State Machine

```
                    ┌─────────────┐
                    │    NEW      │
                    └──────┬──────┘
                           │ create
                    ┌──────v──────┐
               ┌────│   ACTIVE    │────┐
               │    └──────┬──────┘    │
        use    │           │           │  expired
               │           │ block     │
               │    ┌──────v──────┐    │
               │    │   BLOCKED   │────┼──────┐
               │    └──────┬──────┘    │      │
               │           │           │      │
               │    cooldown           │      │
               │           │           │      │
               └───────────┴───────────┘      │
                                              │
                                       ┌──────v──────┐
                                       │   EXPIRED   │
                                       └─────────────┘
```

---

## Distributed Architecture

### Kubernetes Deployment

```yaml
# Simplified K8s architecture
apiVersion: apps/v1
kind: Deployment
metadata:
  name: browser-workers
spec:
  replicas: 10
  selector:
    matchLabels:
      app: browser-worker
  template:
    spec:
      containers:
      - name: worker
        image: um-browser-tools:latest
        resources:
          limits:
            memory: "2Gi"
            cpu: "1"
        volumeMounts:
        - name: shm
          mountPath: /dev/shm
      volumes:
      - name: shm
        emptyDir:
          medium: Memory
          sizeLimit: 2Gi
```

### Scaling Strategy

```
┌────────────────────────────────────────────────────────────┐
│                   Horizontal Pod Autoscaler                │
├────────────────────────────────────────────────────────────┤
│  Scale Metric: Queue Depth / Worker Count                  │
│  Min Replicas: 2                                           │
│  Max Replicas: 50                                          │
│  Target: 10 jobs/worker                                    │
└────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
      ┌───────v───────┐ ┌─────v─────┐ ┌───────v───────┐
      │   Worker Pod  │ │Worker Pod │ │  Worker Pod   │
      │   (2 CPU)     │ │ (2 CPU)   │ │   (2 CPU)     │
      │   Browser x2  │ │Browser x2 │ │  Browser x2   │
      └───────────────┘ └───────────┘ └───────────────┘
```

---

## API Architecture

### REST API Endpoints

```
/api/v1/
├── jobs/
│   ├── POST   /              # Create job
│   ├── GET    /              # List jobs
│   ├── GET    /{id}          # Get job status
│   ├── DELETE /{id}          # Cancel job
│   └── GET    /{id}/results  # Get results
├── templates/
│   ├── POST   /              # Create template
│   ├── GET    /              # List templates
│   ├── GET    /{id}          # Get template
│   ├── PUT    /{id}          # Update template
│   └── DELETE /{id}          # Delete template
├── sessions/
│   ├── POST   /              # Create session
│   ├── GET    /              # List sessions
│   └── DELETE /{id}          # Invalidate session
└── health/
    └── GET    /              # Health check
```

---

## Monitoring Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Metrics Collection                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Workers    │  │   Proxies    │  │   Browsers   │       │
│  │  - success   │  │  - health    │  │  - pool size │       │
│  │  - failures  │  │  - latency   │  │  - memory    │       │
│  │  - latency   │  │  - blocks    │  │  - crashes   │       │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘       │
│         │                 │                 │                │
│         └─────────────────┼─────────────────┘                │
│                           │                                  │
│                    ┌──────v──────┐                           │
│                    │ Prometheus  │                           │
│                    └──────┬──────┘                           │
│                           │                                  │
│                    ┌──────v──────┐                           │
│                    │   Grafana   │                           │
│                    └──────┬──────┘                           │
│                           │                                  │
│                    ┌──────v──────┐                           │
│                    │  Alerting   │                           │
│                    └─────────────┘                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Security Considerations

### Credential Management

- Proxy credentials in secrets manager
- CAPTCHA API keys encrypted at rest
- Session cookies encrypted in storage
- No credentials in logs or metrics

### Rate Limiting

- Per-domain rate limits configurable
- Global rate limit as safety net
- Automatic backoff on 429 responses
- IP reputation tracking

### Data Privacy

- No PII in logs
- Configurable data retention
- Scrubbing of sensitive fields
- GDPR compliance options

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Browser Engine | Playwright (Python) |
| Queue | Redis + RQ |
| API Framework | FastAPI |
| Database | PostgreSQL |
| Object Storage | S3/MinIO |
| Container | Docker |
| Orchestration | Kubernetes |
| Monitoring | Prometheus + Grafana |
| CI/CD | GitHub Actions |
