# URL Shortener

A URL shortener service with click analytics built with FastAPI, PostgreSQL, and Redis. Containerized with Docker, fronted by a Caddy reverse proxy for HTTPS, and deployed to AWS EC2 via GitHub Actions.

**Live demo:** https://18.142.136.63/docs

> ⚠️ The demo has no domain name, so Caddy serves a certificate signed by its own internal CA. Traffic is encrypted, but your browser will warn that the certificate is untrusted — this is expected. See [HTTPS](#https) below.

## Performance

Benchmarked against the live deployment (200 sequential requests, single client, measured from outside AWS — network RTT included):

| Metric | Value |
|--------|-------|
| p50 latency | 62 ms |
| p95 latency | 160 ms |
| p99 latency | 387 ms |
| Throughput | 12.4 req/s (single client) |

> Numbers reflect internet round-trip to `ap-southeast-1`. Server-side latency is significantly lower.

## Features

- Shorten any URL to an 8-character code
- 307 redirects with click tracking on every visit
- Per-URL stats (click count, creation time)
- Redis cache-aside for fast redirects
- HTTPS via a Caddy reverse proxy (TLS termination + HTTP→HTTPS redirect)
- Docker Compose stack for local development
- CI/CD pipeline that pushes to AWS ECR on every merge to main

## Quick Start

### Docker (recommended)

```bash
docker compose up --build
```

### Local (no Docker)

Requires PostgreSQL and Redis running locally.

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## API

### Shorten a URL

```bash
# -k skips certificate verification (the demo uses Caddy's internal CA)
curl -k -X POST https://18.142.136.63/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}'
```

```json
{
  "short_code": "aB3xYz9q",
  "original_url": "https://example.com/",
  "short_url": "https://18.142.136.63/aB3xYz9q",
  "clicks": 0,
  "created_at": "2026-06-16T00:00:00"
}
```

### Redirect

```
GET /{short_code}
```

Returns a `307 Temporary Redirect` to the original URL and increments the click counter.

### Stats

```bash
curl -k https://18.142.136.63/aB3xYz9q/stats
```

```json
{
  "short_code": "aB3xYz9q",
  "original_url": "https://example.com/",
  "clicks": 5,
  "created_at": "2026-06-16T00:00:00"
}
```

### Health check

```
GET /health  →  {"status": "healthy"}
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgresql://shortener:shortener@localhost:5432/shortener` | SQLAlchemy connection string |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL |
| `BASE_URL` | `https://18.142.136.63` | Prefix used in `short_url` responses |

In Docker Compose these are set automatically. For production, override them via your environment or a `.env` file.

## Running Tests

Tests use SQLite (in-memory) and require Redis on `localhost:6379`.

```bash
pytest tests/ -v
```

## HTTPS

A [Caddy](https://caddyserver.com/) reverse proxy sits in front of FastAPI and terminates TLS. It listens on 443, proxies to the app on 8000, and redirects plain HTTP (port 80) to HTTPS automatically. Uvicorn runs with `--proxy-headers` so the app trusts Caddy's `X-Forwarded-Proto`.

Because the deployment has no domain name, Caddy signs certificates with its **own internal CA** — Let's Encrypt cannot issue certificates for a raw IP address. Traffic is encrypted end-to-end, but clients don't trust the CA out of the box:

- **curl:** add `-k` to skip verification.
- **Browser:** you'll see a warning; proceed manually, or install Caddy's root CA to remove it. Extract the root with:
  ```bash
  docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt
  ```
  then trust `caddy-root.crt` in your OS/browser certificate store.

### Getting a trusted certificate

The moment you have a domain, HTTPS becomes fully trusted with no warning:

1. Point a DNS `A` record at the EC2 IP.
2. In `Caddyfile`, remove the `local_certs` line and replace `https://18.142.136.63` with your hostname (e.g. `short.example.com`).
3. Update `BASE_URL` in `docker-compose.yml` to match.
4. Open ports **80 and 443** in the EC2 security group and redeploy — Caddy fetches a Let's Encrypt certificate and renews it automatically.

## Deployment

The GitHub Actions workflow (`.github/workflows/deploy.yml`) runs on every push to `main`:

1. **test** — runs pytest with a live Redis service container
2. **build-and-push** — builds the Docker image and pushes to AWS ECR (tagged with commit SHA and `latest`)

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `AWS_ACCESS_KEY_ID` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |
| `AWS_REGION` | ECR region (e.g. `us-east-1`) |
| `ECR_REPOSITORY` | ECR repository name |

## Project Structure

```
app/
├── main.py          # App init, lifespan, health endpoint
├── database.py      # SQLAlchemy engine and session
├── models.py        # URL ORM model
├── schemas.py       # Pydantic request/response models
└── routes/
    └── urls.py      # /shorten, /{short_code}, /{short_code}/stats
tests/
└── test_api.py      # Integration tests
Dockerfile           # Multi-stage build, non-root user
docker-compose.yml   # Caddy + FastAPI + PostgreSQL + Redis
Caddyfile            # Reverse proxy / TLS termination config
```

## Tech Stack

- **API:** FastAPI 0.111, Uvicorn 0.30
- **Database:** PostgreSQL 16 (SQLAlchemy 2.0)
- **Cache:** Redis 7
- **Reverse proxy / TLS:** Caddy 2
- **Containerization:** Docker (multi-stage), Docker Compose
- **CI/CD:** GitHub Actions → AWS ECR
