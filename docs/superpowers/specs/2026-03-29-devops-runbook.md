# Kova -- DevOps & Deployment Runbook

## Document Version: 1.0 | Date: 2026-03-29

---

# Table of Contents

1. [Environments](#1-environments)
2. [Service Architecture](#2-service-architecture)
3. [CI/CD Pipeline](#3-cicd-pipeline)
4. [Database Operations](#4-database-operations)
5. [Secrets Management](#5-secrets-management)
6. [Monitoring & Alerting](#6-monitoring--alerting)
7. [Scaling](#7-scaling)
8. [Incident Response](#8-incident-response)
9. [Disaster Recovery](#9-disaster-recovery)
10. [Runbook Procedures](#10-runbook-procedures)

---

# 1. Environments

## 1.1 Local Development

Local development runs all services on a single machine using Docker Compose for infrastructure and local processes for application code.

**Start everything:**

```bash
git clone https://github.com/kova-sh/kova.git
cd kova

# Install TypeScript dependencies
pnpm install

# Install Python dependencies
uv sync

# Start infrastructure (Postgres, Redis, Typesense)
docker-compose up -d

# Run database migrations
uv run alembic upgrade head

# Seed sample data
uv run python scripts/seed.py

# Start all services (one-liner)
./dev.sh
```

**What `./dev.sh` starts:**

| Service | URL | Process |
|---------|-----|---------|
| apps/web (aggregated platform) | `localhost:3000` | `pnpm --filter web dev` |
| apps/board (OSS job board) | `localhost:3001` | `pnpm --filter board dev` |
| apps/cloud (company dashboard) | `localhost:3002` | `pnpm --filter cloud dev` |
| apps/admin (internal admin) | `localhost:3003` | `pnpm --filter admin dev` |
| apps/api (FastAPI) | `localhost:4000` | `uv run uvicorn apps.api.main:app --reload --port 4000` |
| Celery workers | -- | `uv run celery -A apps.workers.main worker --loglevel=info` |
| Celery Beat (scheduler) | -- | `uv run celery -A apps.workers.main beat --loglevel=info` |
| PostgreSQL | `localhost:5432` | Docker container |
| Redis | `localhost:6379` | Docker container |
| Typesense | `localhost:8108` | Docker container |

**`docker-compose.yml` for local dev:**

```yaml
services:
  postgres:
    image: postgres:16
    ports: ["5432:5432"]
    environment:
      POSTGRES_USER: kova
      POSTGRES_PASSWORD: kova
      POSTGRES_DB: kova_dev
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    command: redis-server --appendonly yes

  typesense:
    image: typesense/typesense:27.1
    ports: ["8108:8108"]
    environment:
      TYPESENSE_API_KEY: dev-key
      TYPESENSE_DATA_DIR: /data
    volumes:
      - tsdata:/data

  minio:
    image: minio/minio:latest
    ports: ["9000:9000", "9001:9001"]
    environment:
      MINIO_ROOT_USER: kova
      MINIO_ROOT_PASSWORD: kovadevpass
    command: server /data --console-address ":9001"
    volumes:
      - miniodata:/data

volumes:
  pgdata:
  tsdata:
  miniodata:
```

## 1.2 Staging

Staging mirrors production topology exactly. It is deployed automatically on every merge to `main`. E2E tests run against staging before any production deploy is approved.

| Component | Staging Target | URL |
|-----------|---------------|-----|
| apps/web | Vercel (preview branch) | `staging.kova.sh` |
| apps/board | Vercel (preview branch) | `staging-board.kova.sh` |
| apps/cloud | Vercel (preview branch) | `staging-cloud.kova.sh` |
| apps/admin | Vercel (preview branch) | `staging-admin.kova.sh` |
| apps/api | Railway (staging service) | `staging-api.kova.sh` |
| apps/workers | Railway (staging service) | -- (no public URL) |
| apps/scraper | Railway (staging service) | -- (no public URL) |
| apps/outreach | Railway (staging service) | -- (no public URL) |
| PostgreSQL | Neon (staging branch) | Neon connection string |
| Redis | Upstash (staging instance) | Upstash connection string |
| Typesense | Typesense Cloud (staging cluster) | Typesense Cloud URL |
| S3 storage | Cloudflare R2 (staging bucket) | R2 endpoint |

**Staging data policy:** Staging is seeded with anonymized production data on a weekly basis (Sunday 02:00 UTC). Candidate PII is replaced with faker-generated data. Company data is kept as-is since it is public business information.

```bash
# Weekly staging seed (runs as a GitHub Actions scheduled workflow)
uv run python scripts/anonymize_and_seed_staging.py \
  --source-db "$PRODUCTION_DATABASE_URL" \
  --target-db "$STAGING_DATABASE_URL" \
  --anonymize-candidates \
  --preserve-companies
```

## 1.3 Production

| Component | Production Target | URL |
|-----------|------------------|-----|
| apps/web | Vercel | `kova.sh` |
| apps/board | Vercel (template; companies deploy their own) | `board.kova.sh` (demo) |
| apps/cloud | Vercel | `cloud.kova.sh` |
| apps/admin | Vercel | `admin.kova.sh` |
| apps/api | Railway (production service, 2+ replicas) | `api.kova.sh` |
| apps/workers | Railway (production service, 2+ replicas) | -- |
| apps/scraper | Railway (production service) | -- |
| apps/outreach | Railway (production service) | -- |
| PostgreSQL | Neon (production branch) | Neon connection string |
| Redis | Upstash (production instance) | Upstash connection string |
| Typesense | Typesense Cloud (production cluster) | Typesense Cloud URL |
| S3 storage | Cloudflare R2 (production bucket) | R2 endpoint |
| DNS + CDN | Cloudflare | -- |
| Monitoring | Sentry + Axiom | -- |
| Uptime | Better Uptime | -- |

## 1.4 Environment Variable Matrix

Every variable that exists in the system, and where it is set.

| Variable | Local | Staging | Production | Used By |
|----------|-------|---------|------------|---------|
| `DATABASE_URL` | `postgres://kova:kova@localhost:5432/kova_dev` | Neon staging connection string | Neon production connection string | api, workers, scraper, outreach |
| `REDIS_URL` | `redis://localhost:6379` | Upstash staging URL | Upstash production URL | api, workers, scraper, outreach |
| `TYPESENSE_URL` | `http://localhost:8108` | Typesense Cloud staging URL | Typesense Cloud production URL | api, workers, web |
| `TYPESENSE_API_KEY` | `dev-key` | Typesense Cloud staging key | Typesense Cloud production key | api, workers, web |
| `ANTHROPIC_API_KEY` | Optional (`sk-ant-...`) | `sk-ant-staging-...` | `sk-ant-prod-...` | api, workers |
| `S3_ENDPOINT` | `http://localhost:9000` | R2 staging endpoint | R2 production endpoint | api, workers |
| `S3_BUCKET` | `kova-dev` | `kova-staging` | `kova-production` | api, workers |
| `S3_ACCESS_KEY` | `kova` | R2 staging access key | R2 production access key | api, workers |
| `S3_SECRET_KEY` | `kovadevpass` | R2 staging secret key | R2 production secret key | api, workers |
| `SMTP_HOST` | _(empty, console logging)_ | `smtp.resend.com` | `smtp.resend.com` | api, outreach |
| `SMTP_PORT` | _(empty)_ | `587` | `587` | api, outreach |
| `SMTP_USER` | _(empty)_ | `resend` | `resend` | api, outreach |
| `SMTP_PASS` | _(empty)_ | Resend staging API key | Resend production API key | api, outreach |
| `EMAIL_FROM` | `dev@localhost` | `staging@kova.sh` | `noreply@kova.sh` | api, outreach |
| `NEXT_PUBLIC_API_URL` | `http://localhost:4000` | `https://staging-api.kova.sh` | `https://api.kova.sh` | web, board, cloud, admin |
| `SENTRY_DSN` | _(empty)_ | Sentry staging DSN | Sentry production DSN | all services |
| `AXIOM_TOKEN` | _(empty)_ | Axiom staging token | Axiom production token | api, workers |
| `APP_ENV` | `development` | `staging` | `production` | all services |
| `LOG_LEVEL` | `DEBUG` | `INFO` | `WARNING` | api, workers, scraper, outreach |
| `CELERY_BROKER_URL` | `redis://localhost:6379/0` | Upstash staging URL `/0` | Upstash production URL `/0` | workers, scraper, outreach |
| `CELERY_RESULT_BACKEND` | `redis://localhost:6379/1` | Upstash staging URL `/1` | Upstash production URL `/1` | workers, scraper, outreach |
| `CORS_ORIGINS` | `http://localhost:3000,http://localhost:3001,http://localhost:3002,http://localhost:3003` | `https://staging.kova.sh,https://staging-cloud.kova.sh,https://staging-admin.kova.sh` | `https://kova.sh,https://cloud.kova.sh,https://admin.kova.sh` | api |
| `SESSION_SECRET` | `dev-secret-change-me` | Random 64-char hex | Random 64-char hex | api |
| `JWT_SECRET` | `dev-jwt-secret` | Random 64-char hex | Random 64-char hex | api |
| `WEBHOOK_SIGNING_SECRET` | `whsec_dev` | Random 32-char hex | Random 32-char hex | api |
| `HUNTER_API_KEY` | _(empty)_ | Hunter.io staging key | Hunter.io production key | scraper |
| `APOLLO_API_KEY` | _(empty)_ | Apollo.io staging key | Apollo.io production key | scraper |
| `PGBOUNCER_URL` | _(not used)_ | PgBouncer staging URL | PgBouncer production URL | api (production only) |
| `PROXY_POOL_URL` | _(not used)_ | Proxy pool staging endpoint | Proxy pool production endpoint | scraper |

---

# 2. Service Architecture

## 2.1 Service Map and Deployment Targets

```
                    +------------------+
                    |    Cloudflare    |
                    |   DNS + CDN     |
                    +--------+---------+
                             |
          +------------------+------------------+-------------------+
          v                  v                  v                   v
   +-----------+     +-----------+      +-----------+       +-----------+
   |  Vercel   |     |  Vercel   |      |  Vercel   |       |  Vercel   |
   | apps/web  |     | apps/cloud|      | apps/admin|       | apps/board|
   | Next.js   |     | Next.js   |      | Next.js   |       | Next.js   |
   | kova.sh   |     | cloud.    |      | admin.    |       | (template)|
   |           |     | kova.sh   |      | kova.sh   |       |           |
   +-----------+     +-----------+      +-----------+       +-----------+
          |                |                  |
          +----------------+------------------+
                           |
                           v
                  +------------------+
                  |    Railway       |
                  |    apps/api      |
                  |    FastAPI       |
                  |    api.kova.sh   |
                  |    (2+ replicas) |
                  +--------+---------+
                           |
          +----------------+----------------+
          |                |                |
   +------v------+  +-----v------+  +------v------+
   | PostgreSQL  |  |   Redis    |  | Typesense   |
   | Neon        |  |  Upstash   |  | Cloud       |
   +-------------+  +-----+------+  +-------------+
                          |
            +-------------+-------------+
            |             |             |
     +------v------+ +---v--------+ +--v-----------+
     |  Railway    | |  Railway   | |  Railway     |
     | apps/workers| | apps/      | | apps/        |
     | Celery      | | scraper    | | outreach     |
     | (2+ replicas| | (1 replica)| | (1 replica)  |
     +-------------+ +------------+ +--------------+

   +--------------+  +-----------+
   | Cloudflare   |  |  Resend   |
   | R2 (S3)      |  |  (email)  |
   +--------------+  +-----------+
```

## 2.2 Service Descriptions

### apps/web (Next.js) -- Aggregated Job Platform

- **Purpose:** Candidate-facing job search, company profiles, candidate dashboard.
- **Deploy target:** Vercel (production + preview deploys per PR).
- **Docker alternative:** `docker build -f apps/web/Dockerfile -t kova-web .`
- **Port:** 3000 (local), Vercel-managed (production).
- **Dependencies:** api (all data via API calls), Typesense (client-side search optional).
- **Health check:** `GET /api/health` returns `{"status":"ok"}`.

### apps/board (Next.js) -- Open-Source Job Board

- **Purpose:** Company-deployed careers page. Self-hosted by each company.
- **Deploy target:** Vercel (our demo), Docker, Railway, Netlify (by companies).
- **Docker alternative:** `docker build -f apps/board/Dockerfile -t kova-board .`
- **Port:** 3001 (local), varies by company deployment.
- **Dependencies:** Own PostgreSQL instance, Kova Cloud API (optional via license key).
- **Health check:** `GET /api/health` returns `{"status":"ok","synced":true,"last_sync":"..."}`.

### apps/cloud (Next.js) -- Company Dashboard

- **Purpose:** Workspace management, license keys, team management, analytics.
- **Deploy target:** Vercel.
- **Docker alternative:** `docker build -f apps/cloud/Dockerfile -t kova-cloud .`
- **Port:** 3002 (local).
- **Dependencies:** api.
- **Health check:** `GET /api/health`.

### apps/admin (Next.js) -- Internal Admin

- **Purpose:** Scraper management, outreach campaigns, job moderation, platform analytics.
- **Deploy target:** Vercel (restricted via Cloudflare Access or Vercel auth).
- **Docker alternative:** `docker build -f apps/admin/Dockerfile -t kova-admin .`
- **Port:** 3003 (local).
- **Dependencies:** api.
- **Health check:** `GET /api/health`.

### apps/api (FastAPI) -- REST API

- **Purpose:** All business logic. Every frontend, SDK, CLI, and webhook talks to this.
- **Deploy target:** Railway (production, 2+ replicas behind Railway load balancer).
- **Docker build:**
  ```bash
  docker build -f apps/api/Dockerfile -t kova-api .
  docker run -p 4000:4000 --env-file .env kova-api
  ```
- **Port:** 4000.
- **Startup command:** `uvicorn apps.api.main:app --host 0.0.0.0 --port 4000 --workers 4`
- **Dependencies:** PostgreSQL, Redis, Typesense, S3, Claude API, SMTP.
- **Health check:** `GET /health` returns `{"status":"ok","db":"connected","redis":"connected","typesense":"connected"}`.
- **Swagger docs:** `GET /docs` (local and staging only; disabled in production via `APP_ENV` check).

### apps/workers (Celery) -- Background Task Processors

- **Purpose:** AI matching, resume parsing, email sending, notification dispatch, scraper job orchestration.
- **Deploy target:** Railway (2+ replicas for production).
- **Startup command:** `celery -A apps.workers.main worker --loglevel=info --concurrency=4 -Q default,matching,email,ai`
- **Beat scheduler:** `celery -A apps.workers.main beat --loglevel=info` (single instance only).
- **Dependencies:** PostgreSQL, Redis (broker + result backend), Claude API, SMTP, S3.
- **Health check:** `celery -A apps.workers.main inspect ping` (returns worker list).
- **Priority queues:** `default`, `matching` (AI scoring), `email` (transactional + outreach), `ai` (resume parsing, interview analysis), `scraping`.

### apps/scraper (Python) -- Scraping & Discovery Engine

- **Purpose:** Company discovery (Crunchbase, YC, AngelList, LinkedIn, Product Hunt, GitHub, X), job scraping (career pages, Greenhouse, Lever, Ashby public APIs).
- **Deploy target:** Railway (1 replica; scales by adding more Celery workers consuming the `scraping` queue).
- **Startup command:** `celery -A apps.scraper.main worker --loglevel=info --concurrency=8 -Q scraping`
- **Dependencies:** PostgreSQL, Redis, Claude API (for AI extraction), proxy pool.
- **Health check:** Custom Celery health task that reports scraping queue depth and last successful run per source.

### apps/outreach (Python) -- Email Outreach Service

- **Purpose:** Automated email sequences to discovered company founders.
- **Deploy target:** Railway (1 replica).
- **Startup command:** `celery -A apps.outreach.main worker --loglevel=info --concurrency=2 -Q outreach`
- **Dependencies:** PostgreSQL, Redis, SMTP/Resend, Claude API (for email personalization).
- **Health check:** Custom Celery health task that reports outreach queue depth, sending domain health, and bounce rate.

## 2.3 Infrastructure Services

### PostgreSQL (Neon)

- **Version:** 16
- **Connection pooling:** Neon built-in pooling (connection string with `-pooler` suffix) for API and workers. Direct connection for migrations only.
- **Branching:** Neon branches used for staging (branched from production weekly).
- **Backups:** Neon handles point-in-time recovery (PITR). 7-day retention on Pro plan.

### Redis (Upstash)

- **Version:** 7-compatible (Upstash serverless Redis).
- **Database 0:** Celery broker (task queue).
- **Database 1:** Celery result backend.
- **Database 2:** Application cache (match score caches, rate limit counters, session data for fast lookup).
- **Max memory policy:** `allkeys-lru` (evict least recently used keys when memory is full).
- **Persistence:** Upstash handles durability automatically.

### Typesense (Typesense Cloud)

- **Version:** 27.1
- **Collections:** `jobs` (main search index), `companies` (company search), `candidates` (internal matching).
- **Cluster size:** 1 node for staging, 3-node HA cluster for production.
- **Reindexing:** Full reindex runs nightly at 03:00 UTC via Celery Beat scheduled task.

### Cloudflare R2 (S3-Compatible Storage)

- **Buckets:** `kova-production` (resumes, video interviews, company logos), `kova-staging`.
- **Access:** S3-compatible API. Public read for logos (via R2 custom domain). Signed URLs for resumes and videos.
- **Lifecycle rules:** Video interview files deleted after 90 days. Resumes retained until candidate deletes account or 24 months after last update.

---

# 3. CI/CD Pipeline

## 3.1 GitHub Actions Workflows

### PR Checks (`ci.yml`) -- Runs on every pull request

```yaml
name: CI
on:
  pull_request:
    branches: [main]

concurrency:
  group: ci-${{ github.head_ref }}
  cancel-in-progress: true

jobs:
  lint-and-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck

  lint-python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - run: uv run ruff check .
      - run: uv run mypy apps/api/

  unit-tests-ts:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm test -- --reporter=github-actions

  unit-tests-python:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: kova
          POSTGRES_PASSWORD: kova
          POSTGRES_DB: kova_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - run: uv run alembic upgrade head
        env:
          DATABASE_URL: postgres://kova:kova@localhost:5432/kova_test
      - run: uv run pytest --tb=short --junitxml=results.xml
        env:
          DATABASE_URL: postgres://kova:kova@localhost:5432/kova_test
          REDIS_URL: redis://localhost:6379
          APP_ENV: test

  integration-tests:
    runs-on: ubuntu-latest
    needs: [unit-tests-python]
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: kova
          POSTGRES_PASSWORD: kova
          POSTGRES_DB: kova_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
      typesense:
        image: typesense/typesense:27.1
        ports: ["8108:8108"]
        env:
          TYPESENSE_API_KEY: test-key
          TYPESENSE_DATA_DIR: /data
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - run: uv run alembic upgrade head
        env:
          DATABASE_URL: postgres://kova:kova@localhost:5432/kova_test
      - run: uv run pytest apps/api/tests/integration/ --tb=short
        env:
          DATABASE_URL: postgres://kova:kova@localhost:5432/kova_test
          REDIS_URL: redis://localhost:6379
          TYPESENSE_URL: http://localhost:8108
          TYPESENSE_API_KEY: test-key
          APP_ENV: test

  build:
    runs-on: ubuntu-latest
    needs: [lint-and-typecheck]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
        env:
          NEXT_PUBLIC_API_URL: https://staging-api.kova.sh

  bundle-size:
    runs-on: ubuntu-latest
    needs: [build]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
        env:
          NEXT_PUBLIC_API_URL: https://staging-api.kova.sh
      - name: Check bundle size
        run: |
          MAX_SIZE_KB=150
          BUNDLE_SIZE=$(du -sk apps/web/.next/static/chunks | cut -f1)
          echo "Bundle size: ${BUNDLE_SIZE}KB (max: ${MAX_SIZE_KB}KB)"
          if [ "$BUNDLE_SIZE" -gt "$MAX_SIZE_KB" ]; then
            echo "::error::Bundle size ${BUNDLE_SIZE}KB exceeds limit of ${MAX_SIZE_KB}KB"
            exit 1
          fi
```

### Staging Deploy (`deploy-staging.yml`) -- Auto on merge to main

```yaml
name: Deploy Staging
on:
  push:
    branches: [main]

jobs:
  deploy-api-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy API to Railway staging
        uses: railwayapp/github-action@v1
        with:
          service: kova-api-staging
          environment: staging
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  deploy-workers-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy workers to Railway staging
        uses: railwayapp/github-action@v1
        with:
          service: kova-workers-staging
          environment: staging
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  deploy-scraper-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy scraper to Railway staging
        uses: railwayapp/github-action@v1
        with:
          service: kova-scraper-staging
          environment: staging
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  deploy-outreach-staging:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy outreach to Railway staging
        uses: railwayapp/github-action@v1
        with:
          service: kova-outreach-staging
          environment: staging
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  run-migrations-staging:
    runs-on: ubuntu-latest
    needs: [deploy-api-staging]
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - run: uv run alembic upgrade head
        env:
          DATABASE_URL: ${{ secrets.STAGING_DATABASE_URL }}

  e2e-tests:
    runs-on: ubuntu-latest
    needs: [deploy-api-staging, deploy-workers-staging, run-migrations-staging]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: npx playwright install --with-deps chromium
      - run: pnpm --filter e2e test
        env:
          BASE_URL: https://staging.kova.sh
          API_URL: https://staging-api.kova.sh

  # Vercel deploys are automatic via Vercel GitHub integration for frontend apps
```

### Production Deploy (`deploy-production.yml`) -- Manual approval or tag-based

```yaml
name: Deploy Production
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      confirm:
        description: 'Type "deploy" to confirm production deployment'
        required: true

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Validate manual trigger
        if: github.event_name == 'workflow_dispatch'
        run: |
          if [ "${{ github.event.inputs.confirm }}" != "deploy" ]; then
            echo "::error::You must type 'deploy' to confirm"
            exit 1
          fi

  run-migrations-production:
    runs-on: ubuntu-latest
    needs: [validate]
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - name: Run migrations with safety check
        run: |
          # Show pending migrations before applying
          uv run alembic history --indicate-current
          echo "---"
          uv run alembic upgrade head --sql | head -100
          echo "--- Applying migrations ---"
          uv run alembic upgrade head
        env:
          DATABASE_URL: ${{ secrets.PRODUCTION_DATABASE_URL }}

  deploy-api-production:
    runs-on: ubuntu-latest
    needs: [run-migrations-production]
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Deploy API to Railway production
        uses: railwayapp/github-action@v1
        with:
          service: kova-api-production
          environment: production
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
      - name: Wait for health check
        run: |
          for i in $(seq 1 30); do
            STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://api.kova.sh/health)
            if [ "$STATUS" = "200" ]; then
              echo "API is healthy"
              exit 0
            fi
            echo "Waiting for API health check... (attempt $i/30)"
            sleep 10
          done
          echo "::error::API health check failed after 5 minutes"
          exit 1

  deploy-workers-production:
    runs-on: ubuntu-latest
    needs: [run-migrations-production]
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Deploy workers to Railway production
        uses: railwayapp/github-action@v1
        with:
          service: kova-workers-production
          environment: production
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  deploy-scraper-production:
    runs-on: ubuntu-latest
    needs: [run-migrations-production]
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Deploy scraper to Railway production
        uses: railwayapp/github-action@v1
        with:
          service: kova-scraper-production
          environment: production
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  deploy-outreach-production:
    runs-on: ubuntu-latest
    needs: [run-migrations-production]
    environment: production
    steps:
      - uses: actions/checkout@v4
      - name: Deploy outreach to Railway production
        uses: railwayapp/github-action@v1
        with:
          service: kova-outreach-production
          environment: production
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

  post-deploy-verification:
    runs-on: ubuntu-latest
    needs: [deploy-api-production, deploy-workers-production]
    steps:
      - uses: actions/checkout@v4
      - name: Verify critical endpoints
        run: |
          echo "Checking API health..."
          curl -sf https://api.kova.sh/health | jq .

          echo "Checking search..."
          curl -sf "https://api.kova.sh/v1/jobs?limit=1" | jq '.data | length'

          echo "Checking Celery workers..."
          curl -sf https://api.kova.sh/health/workers | jq .

      - name: Notify Slack
        uses: slackapi/slack-github-action@v2
        with:
          webhook: ${{ secrets.SLACK_DEPLOY_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            {
              "text": "Production deploy complete: ${{ github.ref_name }} by ${{ github.actor }}"
            }
```

## 3.2 Rollback Procedures

### Rollback API/Workers (Railway)

Railway keeps every deploy as an immutable snapshot. Rolling back is instant.

```bash
# List recent deploys
railway deployments list --service kova-api-production

# Rollback to previous deploy
railway rollback --service kova-api-production --to <deployment-id>

# Or via Railway dashboard: Services > kova-api-production > Deployments > click "Rollback" on the target deploy
```

### Rollback Frontend (Vercel)

Vercel also keeps immutable deploy snapshots.

```bash
# List recent deploys
vercel ls kova-web --prod

# Promote a previous deploy to production
vercel promote <deployment-url> --scope kova
```

### Rollback Database Migration

See Section 4.4 for emergency migration rollback.

---

# 4. Database Operations

## 4.1 Migration Deployment (Alembic)

All migrations live in `pypackages/kova-db/migrations/versions/`. Alembic is configured with a single migration chain for the cloud platform. The OSS board shares models but runs its own Alembic migration on startup.

**Creating a new migration:**

```bash
# 1. Edit models in pypackages/kova-db/models/
# 2. Auto-generate migration
uv run alembic revision --autogenerate -m "add messages table"

# 3. Review the generated file in pypackages/kova-db/migrations/versions/
# 4. Test migration against local DB
uv run alembic upgrade head

# 5. Test rollback (write a forward-fix migration if needed)
# 6. Commit migration file alongside model changes
```

**Applying migrations in CI/CD:**

```bash
# Staging (automatic on merge to main)
DATABASE_URL=$STAGING_DATABASE_URL uv run alembic upgrade head

# Production (during deploy workflow, after manual approval)
DATABASE_URL=$PRODUCTION_DATABASE_URL uv run alembic upgrade head
```

**Checking migration status:**

```bash
# Show current revision
uv run alembic current

# Show pending migrations
uv run alembic history --indicate-current

# Show migration SQL without applying
uv run alembic upgrade head --sql
```

## 4.2 Backup Strategy

### Automated Backups (Neon)

Neon provides continuous point-in-time recovery (PITR) with WAL archival.

| Aspect | Configuration |
|--------|--------------|
| **Frequency** | Continuous (every transaction is captured via WAL) |
| **Retention** | 7 days (Neon Pro plan) |
| **Granularity** | Point-in-time, any second within the retention window |
| **Location** | Neon-managed, multi-region |

### Manual Logical Backups (Belt and Suspenders)

In addition to Neon PITR, we take nightly logical backups.

```bash
# Nightly backup script (runs via GitHub Actions scheduled workflow at 04:00 UTC)
#!/bin/bash
set -euo pipefail

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="kova_production_${TIMESTAMP}.sql.gz"

# Dump the database
pg_dump "$PRODUCTION_DATABASE_URL" \
  --no-owner \
  --no-privileges \
  --format=plain \
  --compress=9 \
  > "$BACKUP_FILE"

# Upload to R2
aws s3 cp "$BACKUP_FILE" \
  "s3://kova-backups/nightly/${BACKUP_FILE}" \
  --endpoint-url "$R2_ENDPOINT"

# Verify upload
aws s3 ls "s3://kova-backups/nightly/${BACKUP_FILE}" \
  --endpoint-url "$R2_ENDPOINT"

echo "Backup complete: ${BACKUP_FILE}"
```

**Retention for logical backups:**
- Daily backups: retained 30 days.
- Weekly backups (Sunday): retained 90 days.
- Monthly backups (1st of month): retained 1 year.

**Backup verification (weekly, automated):**

```bash
# Restore latest backup to a temporary Neon branch and run a smoke test
#!/bin/bash
set -euo pipefail

LATEST_BACKUP=$(aws s3 ls s3://kova-backups/nightly/ --endpoint-url "$R2_ENDPOINT" \
  | sort | tail -1 | awk '{print $4}')

aws s3 cp "s3://kova-backups/nightly/${LATEST_BACKUP}" /tmp/restore.sql.gz \
  --endpoint-url "$R2_ENDPOINT"

gunzip /tmp/restore.sql.gz

# Create temporary Neon branch
neon branches create --name backup-verify-$(date +%Y%m%d) --project-id "$NEON_PROJECT_ID"
VERIFY_URL=$(neon branches get --name backup-verify-$(date +%Y%m%d) --project-id "$NEON_PROJECT_ID" --output json | jq -r '.connection_uri')

# Restore into it
psql "$VERIFY_URL" < /tmp/restore.sql

# Run smoke test
psql "$VERIFY_URL" -c "SELECT count(*) FROM jobs WHERE status = 'active';"
psql "$VERIFY_URL" -c "SELECT count(*) FROM candidates;"
psql "$VERIFY_URL" -c "SELECT count(*) FROM applications;"

# Delete the branch
neon branches delete --name backup-verify-$(date +%Y%m%d) --project-id "$NEON_PROJECT_ID" --force

echo "Backup verification passed"
```

## 4.3 Data Seeding for Staging

```bash
# Full anonymized seed from production
uv run python scripts/anonymize_and_seed_staging.py \
  --source-db "$PRODUCTION_DATABASE_URL" \
  --target-db "$STAGING_DATABASE_URL" \
  --anonymize-candidates \
  --preserve-companies

# Lightweight seed for local development
uv run python scripts/seed.py
# Creates: 50 companies, 200 jobs, 100 candidates, 500 applications, sample match scores
```

The `anonymize_and_seed_staging.py` script:
1. Dumps all tables from production.
2. Replaces candidate PII (name, email, phone, resume_url, linkedin_url) with faker-generated equivalents.
3. Preserves company data (public business information).
4. Preserves application relationships and match scores.
5. Truncates staging tables and loads anonymized data.
6. Reindexes Typesense staging collections.

## 4.4 Emergency: Rolling Back a Bad Migration

Kova uses forward-only migrations. If a migration causes problems, write a new migration to fix it rather than rolling back.

**Scenario: A migration added a NOT NULL column that breaks existing rows.**

```bash
# 1. Immediately identify the problem
uv run alembic current
# Shows: abc123 (head) -- the bad migration

# 2. Check what the migration did
uv run alembic history -v | head -20

# 3. Write a corrective migration
uv run alembic revision -m "fix_bad_not_null_constraint"
```

Edit the generated file:

```python
def upgrade():
    # Remove the NOT NULL constraint that was added in error
    op.alter_column('jobs', 'new_column',
                    existing_type=sa.Text(),
                    nullable=True)
    # Or drop the column entirely if it should not exist
    # op.drop_column('jobs', 'new_column')

def downgrade():
    pass  # Forward-only
```

```bash
# 4. Apply the fix
DATABASE_URL=$PRODUCTION_DATABASE_URL uv run alembic upgrade head

# 5. Verify
psql "$PRODUCTION_DATABASE_URL" -c "\d jobs" | grep new_column
```

**If the migration is so bad that the API cannot start (schema incompatibility):**

```bash
# 1. Roll back the API deploy first (Railway instant rollback)
railway rollback --service kova-api-production --to <previous-deployment-id>

# 2. Connect to the production database and fix manually
psql "$PRODUCTION_DATABASE_URL"

# 3. If the migration created a new column the old app does not know about, that is safe
#    (old app ignores unknown columns). No fix needed.

# 4. If the migration dropped or renamed a column the old app needs:
#    Manually recreate the column:
ALTER TABLE jobs ADD COLUMN old_column_name text;
#    Copy data back if needed:
UPDATE jobs SET old_column_name = new_column_name;

# 5. Stamp Alembic to the previous revision so the next deploy re-applies correctly
DATABASE_URL=$PRODUCTION_DATABASE_URL uv run alembic stamp <previous_revision_id>

# 6. Fix the migration file in code, commit, and redeploy
```

**Nuclear option (Neon PITR restore):**

```bash
# Restore the production database to a point before the bad migration ran
# 1. Note the exact timestamp before the migration (from deploy logs)
# 2. In Neon dashboard: Branches > production > "Restore to timestamp"
# 3. Enter the timestamp (e.g., 2026-03-29T14:30:00Z)
# 4. Neon creates a new branch at that point in time
# 5. Swap the production branch to the restored one
# 6. Rollback the API deploy to match the old schema
# WARNING: This loses all data written after the restore point.
# Only use as absolute last resort.
```

---

# 5. Secrets Management

## 5.1 Secret Inventory

| Secret | Purpose | Stored In | Services That Use It |
|--------|---------|-----------|---------------------|
| `DATABASE_URL` | PostgreSQL connection string (contains password) | Railway env vars, Vercel env vars | api, workers, scraper, outreach |
| `REDIS_URL` | Redis connection string (contains password for Upstash) | Railway env vars | api, workers, scraper, outreach |
| `ANTHROPIC_API_KEY` | Claude API access for AI features | Railway env vars | api, workers |
| `SMTP_PASS` | Resend API key for sending emails | Railway env vars | api, outreach |
| `S3_ACCESS_KEY` | Cloudflare R2 access key | Railway env vars | api, workers |
| `S3_SECRET_KEY` | Cloudflare R2 secret key | Railway env vars | api, workers |
| `SESSION_SECRET` | Signing key for session cookies | Railway env vars | api |
| `JWT_SECRET` | Signing key for JWT tokens | Railway env vars | api |
| `WEBHOOK_SIGNING_SECRET` | HMAC key for webhook payload signatures | Railway env vars | api |
| `TYPESENSE_API_KEY` | Typesense cluster admin key | Railway env vars | api, workers |
| `HUNTER_API_KEY` | Hunter.io API for email discovery | Railway env vars | scraper |
| `APOLLO_API_KEY` | Apollo.io API for email discovery | Railway env vars | scraper |
| `SENTRY_DSN` | Sentry error tracking ingest URL | Railway env vars, Vercel env vars | all services |
| `AXIOM_TOKEN` | Axiom log ingest token | Railway env vars | api, workers |
| `RAILWAY_TOKEN` | CI/CD deploy token for Railway | GitHub Actions secrets | CI/CD only |
| `NEON_API_KEY` | Neon API for branch management | GitHub Actions secrets | CI/CD only |
| `SLACK_DEPLOY_WEBHOOK` | Slack webhook for deploy notifications | GitHub Actions secrets | CI/CD only |
| `SLACK_ALERTS_WEBHOOK` | Slack webhook for incident alerts | Railway env vars | api, workers |

## 5.2 Where Secrets Are Stored

| Storage Location | What Goes Here | Access Control |
|-----------------|----------------|----------------|
| **Railway environment variables** | All runtime secrets for Python services (api, workers, scraper, outreach) | Railway team members with deploy access |
| **Vercel environment variables** | `NEXT_PUBLIC_API_URL`, `SENTRY_DSN` (frontend secrets are minimal; no database credentials in frontends) | Vercel team members |
| **GitHub Actions secrets** | CI/CD tokens (`RAILWAY_TOKEN`, `NEON_API_KEY`, `SLACK_DEPLOY_WEBHOOK`, `PRODUCTION_DATABASE_URL`, `STAGING_DATABASE_URL`) | Repository admins only |
| **Local `.env.local`** | Developer-local secrets (not committed, in `.gitignore`) | Individual developer machines |

**Rules:**
- Never commit secrets to git. `.env.local` and `.env` are in `.gitignore`.
- Frontend apps (web, board, cloud, admin) never hold database credentials or API secrets. They only talk to the API.
- `NEXT_PUBLIC_*` variables are safe to expose to the browser (they are the public API URL, not secrets).

## 5.3 Rotation Procedures

### Rotate Database Password

```bash
# 1. Generate new password
NEW_PASSWORD=$(openssl rand -base64 32 | tr -d '=/+')

# 2. Update password in Neon dashboard
#    Neon Console > Project > Connection Details > Reset Password

# 3. Construct new DATABASE_URL
NEW_DB_URL="postgres://kova:${NEW_PASSWORD}@<neon-host>/<database>?sslmode=require"

# 4. Update in Railway (all services that use it)
railway variables set DATABASE_URL="$NEW_DB_URL" --service kova-api-production
railway variables set DATABASE_URL="$NEW_DB_URL" --service kova-workers-production
railway variables set DATABASE_URL="$NEW_DB_URL" --service kova-scraper-production
railway variables set DATABASE_URL="$NEW_DB_URL" --service kova-outreach-production

# 5. Redeploy all services (Railway auto-redeploys on env var change)
# 6. Update GitHub Actions secret
gh secret set PRODUCTION_DATABASE_URL --body "$NEW_DB_URL"

# 7. Verify all services are healthy
curl -sf https://api.kova.sh/health | jq .
```

### Rotate Anthropic API Key

```bash
# 1. Generate new key in Anthropic Console (console.anthropic.com > API Keys > Create Key)
# 2. Update in Railway
railway variables set ANTHROPIC_API_KEY="sk-ant-new-key-..." --service kova-api-production
railway variables set ANTHROPIC_API_KEY="sk-ant-new-key-..." --service kova-workers-production

# 3. Services auto-redeploy
# 4. Verify AI features work
curl -sf https://api.kova.sh/health | jq '.ai_status'

# 5. Revoke the old key in Anthropic Console
```

### Rotate Session/JWT Secrets

```bash
# 1. Generate new secret
NEW_SECRET=$(openssl rand -hex 32)

# 2. Update in Railway
railway variables set JWT_SECRET="$NEW_SECRET" --service kova-api-production

# 3. Service auto-redeploys
# NOTE: This invalidates all existing sessions and JWTs. All users will need to re-login.
# Schedule this during low-traffic hours (Sunday 04:00 UTC).
```

### Rotate S3/R2 Keys

```bash
# 1. Create new key pair in Cloudflare dashboard > R2 > Manage API Tokens
# 2. Update in Railway
railway variables set S3_ACCESS_KEY="new-access-key" --service kova-api-production
railway variables set S3_SECRET_KEY="new-secret-key" --service kova-api-production
railway variables set S3_ACCESS_KEY="new-access-key" --service kova-workers-production
railway variables set S3_SECRET_KEY="new-secret-key" --service kova-workers-production

# 3. Services auto-redeploy
# 4. Verify file upload works (upload a test file via API)
# 5. Revoke old key pair in Cloudflare dashboard
```

## 5.4 Compromised Secret Response

If a secret is suspected to be compromised:

```
1. IMMEDIATELY rotate the secret using the procedures above
2. Check access logs:
   - Railway: railway logs --service <service> --since 24h | grep -i "unauthorized\|error\|suspicious"
   - Neon: Check Neon audit logs for unusual queries
   - Cloudflare: Check R2 access logs for unknown IPs
   - Anthropic: Check usage dashboard for unexpected API calls
3. Identify the breach vector:
   - Was the secret committed to git? -> Run: git log --all -p | grep "<secret-prefix>"
   - Was it exposed in logs? -> Search Axiom logs for the secret prefix
   - Was it in a CI artifact? -> Check GitHub Actions run logs
4. Revoke the old secret (not just rotate -- ensure the old value cannot be used)
5. Assess impact:
   - DATABASE_URL compromised: Audit for data exfiltration, check pg_stat_activity for unknown connections
   - ANTHROPIC_API_KEY compromised: Check billing for unexpected usage
   - S3 keys compromised: Check R2 access logs for unauthorized reads/writes on resume bucket
   - SESSION_SECRET compromised: All sessions are potentially forged. Force-expire all sessions.
6. If candidate PII may have been accessed: Trigger GDPR breach notification process (72-hour deadline)
7. Post-mortem: Document timeline, root cause, remediation, and prevention measures
```

---

# 6. Monitoring & Alerting

## 6.1 Health Check Endpoints

Every service exposes health check endpoints that monitoring services poll.

| Service | Endpoint | Method | Expected Response |
|---------|----------|--------|-------------------|
| apps/api | `GET /health` | HTTP | `{"status":"ok","db":"connected","redis":"connected","typesense":"connected","version":"1.2.3"}` |
| apps/api | `GET /health/workers` | HTTP | `{"status":"ok","active_workers":4,"queued_tasks":12}` |
| apps/web | `GET /api/health` | HTTP | `{"status":"ok"}` |
| apps/cloud | `GET /api/health` | HTTP | `{"status":"ok"}` |
| apps/admin | `GET /api/health` | HTTP | `{"status":"ok"}` |
| apps/board | `GET /api/health` | HTTP | `{"status":"ok","synced":true,"last_sync":"2026-03-29T12:00:00Z"}` |
| apps/workers | `celery inspect ping` | CLI | List of active workers |
| apps/scraper | `celery inspect ping` | CLI | List of active scraper workers |
| apps/outreach | `celery inspect ping` | CLI | List of active outreach workers |

**API `/health` endpoint implementation:**

```python
@app.get("/health")
async def health_check(db: AsyncSession = Depends(get_db)):
    checks = {}

    # Database
    try:
        await db.execute(text("SELECT 1"))
        checks["db"] = "connected"
    except Exception:
        checks["db"] = "disconnected"

    # Redis
    try:
        await redis.ping()
        checks["redis"] = "connected"
    except Exception:
        checks["redis"] = "disconnected"

    # Typesense
    try:
        ts_client.operations.is_healthy()
        checks["typesense"] = "connected"
    except Exception:
        checks["typesense"] = "disconnected"

    all_ok = all(v == "connected" for v in checks.values())
    status_code = 200 if all_ok else 503

    return JSONResponse(
        status_code=status_code,
        content={"status": "ok" if all_ok else "degraded", **checks, "version": APP_VERSION}
    )
```

## 6.2 Metrics to Monitor

### API Metrics

| Metric | Source | What It Tells You |
|--------|--------|-------------------|
| Request latency (P50, P95, P99) | Axiom / Sentry Performance | Overall API speed. P95 should be < 500ms for reads, < 2s for writes. |
| Error rate (5xx) | Sentry | Percentage of requests returning 500. Should be < 0.1%. |
| Error rate (4xx) | Axiom | Percentage of client errors. Spikes indicate API misuse or breaking changes. |
| Request throughput (req/s) | Axiom | Overall load. Used for capacity planning. |
| Active database connections | Neon dashboard | Should stay under 80% of max pool size. |
| Response size (bytes) | Axiom | Unusually large responses indicate N+1 queries or missing pagination. |

### Queue Metrics

| Metric | Source | What It Tells You |
|--------|--------|-------------------|
| Queue depth (pending tasks) | Celery Flower / custom metric to Axiom | How backed up the queue is. > 10,000 pending = alert. |
| Task processing time (P50, P95) | Celery Flower | How long individual tasks take. Sudden increases = performance regression. |
| Task failure rate | Celery Flower | Percentage of tasks failing. > 5% = alert. |
| Dead letter queue size | Custom metric to Axiom | Tasks that failed all retries. > 0 = investigate. |
| Queue depth per queue | Custom metric | Breakdown by queue (default, matching, email, ai, scraping, outreach). |

### Scraper Metrics

| Metric | Source | What It Tells You |
|--------|--------|-------------------|
| Success rate per source | Custom dashboard (admin.kova.sh) | Percentage of scraping jobs that complete. < 80% per source = alert. |
| Jobs scraped per run | Custom metric | Volume of new/updated jobs per scraper run. Sudden drops = site layout change. |
| Companies discovered per day | Custom metric | Pipeline health. Should be consistent. |
| Proxy health | Custom metric | Percentage of proxy pool that is healthy. < 50% = alert. |
| AI extraction confidence | Custom metric | Average confidence score from Claude for extracted job data. < 70% = alert. |

### Database Metrics

| Metric | Source | What It Tells You |
|--------|--------|-------------------|
| Active connections | Neon dashboard | Should be < 80% of pool max. |
| Query latency (P95) | Neon dashboard | Slow queries. > 500ms P95 = investigate. |
| Disk usage | Neon dashboard | Capacity planning. Alert at 80%. |
| Replication lag | Neon dashboard | How far behind read replicas are. > 10s = alert. |
| Transaction rate | Neon dashboard | Throughput. Correlate with API request rate. |

### Infrastructure Metrics

| Metric | Source | What It Tells You |
|--------|--------|-------------------|
| CPU utilization | Railway metrics | Per-service CPU. > 80% sustained = scale up. |
| Memory utilization | Railway metrics | Per-service memory. > 80% = scale up or investigate leak. |
| Redis memory usage | Upstash dashboard | Should stay under max memory. |
| R2 storage usage | Cloudflare dashboard | Capacity planning. |
| Outreach bounce rate | Custom metric | Per sending domain. > 5% = pause domain, investigate. |

## 6.3 Alert Thresholds and Routing

| Alert | Condition | Severity | Route To |
|-------|-----------|----------|----------|
| API error rate > 1% | 5xx responses exceed 1% of total for 5 minutes | P2 | Slack #alerts |
| API error rate > 5% | 5xx responses exceed 5% of total for 2 minutes | P1 | Slack #alerts + PagerDuty on-call |
| API latency P95 > 1s | 95th percentile response time exceeds 1 second for 10 minutes | P2 | Slack #alerts |
| API latency P95 > 3s | 95th percentile response time exceeds 3 seconds for 5 minutes | P1 | Slack #alerts + PagerDuty on-call |
| Queue depth > 10,000 | Total pending Celery tasks exceed 10,000 | P2 | Slack #alerts |
| Queue depth > 50,000 | Total pending Celery tasks exceed 50,000 | P1 | Slack #alerts + PagerDuty on-call |
| Dead letter queue > 0 | Any tasks in dead letter queue | P3 | Slack #alerts |
| Any service down > 2 min | Better Uptime detects health check failure for 2+ minutes | P1 | Slack #alerts + PagerDuty on-call |
| Database connections > 80% | Active connections exceed 80% of pool limit | P2 | Slack #alerts |
| Scraper source error rate > 20% | Any scraping source has > 20% failure rate for 1 hour | P3 | Slack #alerts |
| Outreach bounce rate > 5% | Any sending domain exceeds 5% bounce rate | P2 | Slack #alerts |
| AI service failure rate > 10% | Claude API calls failing > 10% in 5-minute window | P2 | Slack #alerts |
| AI service fully down | All Claude API calls failing for 5 minutes | P1 | Slack #alerts + PagerDuty on-call |
| Disk usage > 80% | Any Railway service or Neon database | P3 | Slack #alerts |
| Redis memory > 80% | Upstash memory usage exceeds 80% of plan limit | P2 | Slack #alerts |
| SSL certificate expiry < 14 days | Any domain's SSL cert expires within 14 days | P3 | Slack #alerts |

## 6.4 Dashboard Setup

### Ops Dashboard (Axiom + Grafana)

The primary ops dashboard displayed on the team's wall monitor and accessible at `ops.kova.sh` (proxied Grafana).

**Row 1: Real-Time Health (top of dashboard)**

- Service status tiles: green/yellow/red for each service (api, web, cloud, admin, workers, scraper, outreach).
- Current API request rate (req/s line chart, 5-minute window).
- Current API error rate (percentage, 5-minute window).

**Row 2: API Performance**

- API latency heatmap (P50/P95/P99 over last 24 hours).
- Top 10 slowest endpoints (table, last 1 hour).
- Error breakdown by endpoint (bar chart, last 1 hour).

**Row 3: Queue Health**

- Queue depth per queue (stacked area chart: default, matching, email, ai, scraping, outreach).
- Task processing rate (tasks/min line chart).
- Dead letter queue count (single stat, should be 0).
- Worker count by queue (table).

**Row 4: Business Metrics**

- New applications today (counter).
- New candidates today (counter).
- New jobs today (counter).
- Active boards (counter).
- Search queries per minute (line chart).

**Row 5: Infrastructure**

- Database connections (gauge).
- Redis memory usage (gauge).
- CPU/Memory per Railway service (multi-line chart).
- R2 storage usage (single stat).

---

# 7. Scaling

## 7.1 How Each Service Scales

| Service | Scaling Model | Mechanism | Trigger |
|---------|--------------|-----------|---------|
| apps/api | **Horizontal** | Add Railway replicas | CPU > 70% sustained or latency P95 > 500ms |
| apps/workers | **Horizontal** | Add Railway replicas (more Celery workers) | Queue depth > 5,000 sustained for 10 minutes |
| apps/scraper | **Horizontal** | Add Railway replicas (more scraper workers) | Scraping queue depth > 2,000 |
| apps/outreach | **Horizontal** | Add Railway replicas | Outreach queue depth > 1,000 |
| apps/web | **Automatic** | Vercel auto-scales serverless functions | Vercel handles this |
| apps/cloud | **Automatic** | Vercel auto-scales | Vercel handles this |
| apps/admin | **Not needed** | Internal use only, low traffic | -- |
| PostgreSQL | **Vertical** (primary) + **Horizontal** (read replicas) | Neon auto-scaling (compute) + read replicas | Query latency P95 > 200ms or connection count > 80% |
| Redis | **Vertical** | Upstash plan upgrade | Memory usage > 80% |
| Typesense | **Horizontal** | Add nodes to cluster | Search latency P95 > 100ms |

## 7.2 Auto-Scaling Configuration

### Railway API Service Auto-Scaling

```bash
# Railway does not have built-in auto-scaling; use GitHub Actions with a cron trigger
# to check metrics and scale accordingly.

# .github/workflows/autoscale.yml
name: Autoscale API
on:
  schedule:
    - cron: '*/5 * * * *'  # Every 5 minutes

jobs:
  check-and-scale:
    runs-on: ubuntu-latest
    steps:
      - name: Check API metrics and scale
        run: |
          # Query Axiom for API latency P95 over last 5 minutes
          P95=$(curl -s -H "Authorization: Bearer $AXIOM_TOKEN" \
            "https://api.axiom.co/v1/datasets/kova-api/query" \
            -d '{"apl":"kova-api | where _time > ago(5m) | summarize p95=percentile(duration_ms, 95)"}' \
            | jq '.tables[0].data[0].p95')

          CURRENT_REPLICAS=$(railway service info kova-api-production --json | jq '.replicas')

          if [ "$(echo "$P95 > 500" | bc)" -eq 1 ] && [ "$CURRENT_REPLICAS" -lt 8 ]; then
            NEW_COUNT=$((CURRENT_REPLICAS + 1))
            railway service update kova-api-production --replicas $NEW_COUNT
            echo "Scaled API to $NEW_COUNT replicas (P95: ${P95}ms)"
          elif [ "$(echo "$P95 < 200" | bc)" -eq 1 ] && [ "$CURRENT_REPLICAS" -gt 2 ]; then
            NEW_COUNT=$((CURRENT_REPLICAS - 1))
            railway service update kova-api-production --replicas $NEW_COUNT
            echo "Scaled API down to $NEW_COUNT replicas (P95: ${P95}ms)"
          fi
        env:
          AXIOM_TOKEN: ${{ secrets.AXIOM_TOKEN }}
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
```

### Celery Worker Auto-Scaling

```bash
# Check queue depth and scale workers
QUEUE_DEPTH=$(redis-cli -u "$REDIS_URL" llen celery)

if [ "$QUEUE_DEPTH" -gt 5000 ]; then
  railway service update kova-workers-production --replicas 4
elif [ "$QUEUE_DEPTH" -gt 2000 ]; then
  railway service update kova-workers-production --replicas 3
elif [ "$QUEUE_DEPTH" -lt 500 ]; then
  railway service update kova-workers-production --replicas 2
fi
```

## 7.3 Database Connection Pooling

### Neon Built-In Pooling

Neon provides a PgBouncer-compatible pooling endpoint. Use the `-pooler` connection string suffix for application connections.

```
# Direct connection (for migrations, admin queries)
postgres://kova:pass@ep-xyz.us-east-2.aws.neon.tech/kova_production?sslmode=require

# Pooled connection (for API and workers)
postgres://kova:pass@ep-xyz-pooler.us-east-2.aws.neon.tech/kova_production?sslmode=require
```

**SQLAlchemy pool configuration (apps/api):**

```python
engine = create_async_engine(
    DATABASE_URL,  # Use the pooler URL
    pool_size=20,           # Connections per API replica
    max_overflow=10,        # Burst connections
    pool_timeout=30,        # Wait max 30s for a connection
    pool_recycle=300,       # Recycle connections every 5 minutes
    pool_pre_ping=True,     # Verify connections before use
)
```

**Connection budget:**
- Neon Pro: 300 max connections per endpoint.
- API (4 replicas x 30 connections each): 120 connections.
- Workers (2 replicas x 20 connections each): 40 connections.
- Scraper (1 replica x 10 connections): 10 connections.
- Outreach (1 replica x 10 connections): 10 connections.
- Migrations/admin: 5 connections reserved.
- Total: 185 / 300 max (61% utilization at baseline).

## 7.4 Redis Memory Management

**Memory budget (Upstash Pro: 1 GB max):**

| Usage | Estimated Size | Eviction Priority |
|-------|---------------|-------------------|
| Celery task queue (DB 0) | ~50 MB | Not evicted (critical) |
| Celery results (DB 1) | ~100 MB | Evict after 1 hour |
| Rate limit counters (DB 2) | ~20 MB | Self-expiring (TTL) |
| Match score cache (DB 2) | ~200 MB | LRU eviction OK |
| Session cache (DB 2) | ~50 MB | LRU eviction OK (sessions backed by PostgreSQL) |
| Search cache (DB 2) | ~100 MB | LRU eviction OK |
| **Total** | **~520 MB** | Under 1 GB limit |

**Memory management commands:**

```bash
# Check current memory usage
redis-cli -u "$REDIS_URL" INFO memory | grep used_memory_human

# Check key count per database
redis-cli -u "$REDIS_URL" INFO keyspace

# Flush expired match score cache (if memory is high)
redis-cli -u "$REDIS_URL" -n 2 --scan --pattern "match_cache:*" | \
  while read key; do redis-cli -u "$REDIS_URL" -n 2 TTL "$key" | \
  grep -q "^-1$" && redis-cli -u "$REDIS_URL" -n 2 DEL "$key"; done

# Set TTL on all match cache keys (1 hour)
redis-cli -u "$REDIS_URL" -n 2 --scan --pattern "match_cache:*" | \
  xargs -I {} redis-cli -u "$REDIS_URL" -n 2 EXPIRE {} 3600

# Nuclear option: flush only the cache database (not the task queue)
redis-cli -u "$REDIS_URL" -n 2 FLUSHDB
```

---

# 8. Incident Response

## 8.1 Severity Levels

| Level | Name | Definition | Examples | Response Time | Update Cadence |
|-------|------|-----------|----------|---------------|----------------|
| **P1** | Critical | Complete service outage or data loss. Users cannot perform core actions (search, apply, post jobs). | API down, database unreachable, data breach, all workers dead | 15 minutes | Every 30 minutes |
| **P2** | Major | Significant degradation. Core features partially broken. Large percentage of users affected. | API error rate > 5%, search returning wrong results, email delivery completely broken, AI features fully unavailable | 1 hour | Every 2 hours |
| **P3** | Minor | Partial degradation. Non-core features broken. Small percentage of users affected. | One scraper source failing, outreach emails delayed, admin dashboard slow, one Celery queue backed up | 4 hours | Daily |
| **P4** | Low | Cosmetic or minor issue. Workaround exists. No user-facing impact. | Dashboard chart broken, staging environment issue, non-critical background job failing | Next business day | On resolution |

## 8.2 Response Procedures

### P1 -- Critical Incident

```
MINUTE 0-5: DETECT AND ACKNOWLEDGE
  1. Alert fires in Slack #alerts and PagerDuty pages on-call engineer
  2. On-call acknowledges in PagerDuty
  3. Post in Slack #incidents: "Investigating P1: [brief description]"

MINUTE 5-15: TRIAGE AND COMMUNICATE
  4. Identify affected services:
     curl -sf https://api.kova.sh/health | jq .
     curl -sf https://kova.sh/api/health
     curl -sf https://cloud.kova.sh/api/health
  5. Check Railway service logs:
     railway logs --service kova-api-production --since 15m
     railway logs --service kova-workers-production --since 15m
  6. Check database:
     psql "$PRODUCTION_DATABASE_URL" -c "SELECT 1;"
  7. Post status page update (Better Uptime):
     "We are investigating an issue affecting [service]. Updates to follow."

MINUTE 15-60: MITIGATE
  8. If API is down: check Railway for crash loops, rollback to last working deploy
     railway rollback --service kova-api-production --to <last-known-good>
  9. If database is unreachable: check Neon status page, try connecting directly
  10. If it is a bad deploy: rollback (see Section 3.2)
  11. If it is a bad migration: see Section 4.4
  12. If it is a DDoS: enable Cloudflare "Under Attack" mode
  13. Communicate mitigation in Slack #incidents every 30 minutes

AFTER RESOLUTION:
  14. Update status page: "Issue resolved at [time]. Root cause: [brief]."
  15. Post in Slack #incidents: "P1 resolved. Duration: [X minutes]. Root cause: [brief]."
  16. Schedule post-mortem within 48 hours
```

### P2 -- Major Incident

```
1. Alert fires in Slack #alerts
2. On-call investigates within 1 hour
3. Post in Slack #incidents if investigation takes > 30 minutes
4. Check relevant service logs and metrics
5. Apply fix or workaround
6. Update status page if user-facing impact
7. Post-mortem within 1 week for recurring P2s
```

### P3 -- Minor Incident

```
1. Alert fires in Slack #alerts
2. On-call triages within 4 hours
3. Create a GitHub issue with [P3] prefix
4. Fix in next business day or current sprint
5. No status page update needed
```

### P4 -- Low Priority

```
1. Create a GitHub issue
2. Fix in upcoming sprint
```

## 8.3 Communication Templates

### Status Page -- Investigating

```
Title: [Service] Performance Degradation
Body: We are currently investigating reports of [elevated error rates / slow response
times / unavailability] affecting [API / job search / application submission]. Our
engineering team is actively investigating. We will provide an update within 30 minutes.
```

### Status Page -- Identified

```
Title: [Service] Performance Degradation - Cause Identified
Body: We have identified the cause of [the issue]. [Brief, non-technical explanation].
We are implementing a fix and expect the service to return to normal within
[estimated time]. We apologize for the inconvenience.
```

### Status Page -- Resolved

```
Title: [Service] Performance Degradation - Resolved
Body: The issue affecting [service] has been resolved as of [time UTC]. The root cause
was [brief explanation]. Service is operating normally. We will conduct a post-mortem
to prevent recurrence.
```

### Slack #incidents -- Opening

```
:rotating_light: **P[1/2] Incident: [Title]**
**Impact:** [What users are experiencing]
**Detection:** [How we found out -- alert / user report / monitoring]
**Status:** Investigating
**On-call:** @[engineer]
**Thread:** Updates below :point_down:
```

### Slack #incidents -- Resolution

```
:white_check_mark: **P[1/2] Resolved: [Title]**
**Duration:** [X hours Y minutes]
**Root cause:** [1-2 sentence explanation]
**Fix:** [What we did]
**Post-mortem:** Scheduled for [date]
```

## 8.4 Post-Mortem Process

Every P1 and recurring P2 gets a post-mortem document within 48 hours (P1) or 1 week (P2).

**Post-mortem template:**

```markdown
# Post-Mortem: [Incident Title]
**Date:** YYYY-MM-DD
**Duration:** X hours Y minutes
**Severity:** P1/P2
**Author:** [engineer name]

## Summary
[2-3 sentence summary of what happened and the impact]

## Timeline (all times UTC)
- HH:MM - [Event: alert fired / deploy started / etc.]
- HH:MM - [Event]
- HH:MM - [Event]
- HH:MM - Resolved

## Root Cause
[Detailed technical explanation of what caused the incident]

## Impact
- Users affected: [count or percentage]
- Duration of impact: [time]
- Data loss: [yes/no, details]
- Revenue impact: [if applicable]

## What Went Well
- [Thing that worked during response]

## What Went Poorly
- [Thing that did not work or was slow]

## Action Items
| Action | Owner | Deadline | Status |
|--------|-------|----------|--------|
| [Specific action] | @[person] | YYYY-MM-DD | Open |

## Lessons Learned
[What we learned that changes how we operate going forward]
```

Post-mortems are blameless. They focus on systems and processes, not individuals.

---

# 9. Disaster Recovery

## 9.1 RPO and RTO Targets

| Metric | Target | Meaning |
|--------|--------|---------|
| **RPO (Recovery Point Objective)** | < 1 minute | Maximum data loss on database failure. Achieved via Neon PITR (continuous WAL archival). |
| **RTO (Recovery Time Objective)** | < 30 minutes (P1), < 4 hours (P2) | Maximum time to restore service. |

## 9.2 Database Failover Procedure

### Neon-Managed Failover (Primary Scenario)

Neon handles primary database failover automatically. If the primary compute instance fails, Neon provisions a replacement.

**If automatic failover does not recover:**

```bash
# 1. Check Neon status
curl -s https://neonstatus.com/api/v2/summary.json | jq '.status'

# 2. If Neon is experiencing a regional outage, restore from our logical backup to a new provider

# 3. Spin up a temporary Postgres instance on Railway
railway service create --name kova-db-emergency --type postgres

# 4. Get the temporary database URL
TEMP_DB_URL=$(railway service info kova-db-emergency --json | jq -r '.connection_uri')

# 5. Download latest backup from R2
LATEST_BACKUP=$(aws s3 ls s3://kova-backups/nightly/ --endpoint-url "$R2_ENDPOINT" \
  | sort | tail -1 | awk '{print $4}')
aws s3 cp "s3://kova-backups/nightly/${LATEST_BACKUP}" /tmp/restore.sql.gz --endpoint-url "$R2_ENDPOINT"
gunzip /tmp/restore.sql.gz

# 6. Restore into temporary database
psql "$TEMP_DB_URL" < /tmp/restore.sql

# 7. Run any migrations that occurred after the backup
DATABASE_URL="$TEMP_DB_URL" uv run alembic upgrade head

# 8. Point all services to the temporary database
railway variables set DATABASE_URL="$TEMP_DB_URL" --service kova-api-production
railway variables set DATABASE_URL="$TEMP_DB_URL" --service kova-workers-production
railway variables set DATABASE_URL="$TEMP_DB_URL" --service kova-scraper-production
railway variables set DATABASE_URL="$TEMP_DB_URL" --service kova-outreach-production

# 9. Services auto-redeploy. Verify health.
curl -sf https://api.kova.sh/health | jq .

# 10. After Neon recovers: migrate data back, update connection strings, decommission temporary DB.
```

### Neon Point-in-Time Recovery

```bash
# Restore to a specific timestamp (e.g., right before a data corruption event)
# 1. Go to Neon Console > Project > Branches
# 2. Click "Restore" on the production branch
# 3. Enter the target timestamp (UTC): e.g., 2026-03-29T14:00:00Z
# 4. Neon creates a restored branch
# 5. Promote the restored branch to be the new production
# 6. Update connection strings if the endpoint changed
# 7. Verify data integrity
psql "$RESTORED_DB_URL" -c "SELECT count(*) FROM jobs WHERE status = 'active';"
psql "$RESTORED_DB_URL" -c "SELECT max(created_at) FROM applications;"
```

## 9.3 Full System Restore from Backup

This procedure restores the entire Kova platform from scratch (e.g., after a catastrophic failure of all infrastructure).

```bash
# STEP 1: Provision infrastructure
# 1a. Create Neon project
neon projects create --name kova-production-restored --region aws-us-east-2

# 1b. Create Upstash Redis instance
# (Via Upstash console -- no CLI for creation)

# 1c. Create Typesense Cloud cluster
# (Via Typesense Cloud console)

# 1d. Create Railway services
railway project create --name kova-production-restored
railway service create --name kova-api
railway service create --name kova-workers
railway service create --name kova-scraper
railway service create --name kova-outreach

# STEP 2: Restore database
LATEST_BACKUP=$(aws s3 ls s3://kova-backups/nightly/ --endpoint-url "$R2_ENDPOINT" \
  | sort | tail -1 | awk '{print $4}')
aws s3 cp "s3://kova-backups/nightly/${LATEST_BACKUP}" /tmp/restore.sql.gz \
  --endpoint-url "$R2_ENDPOINT"
gunzip /tmp/restore.sql.gz
psql "$NEW_DB_URL" < /tmp/restore.sql
DATABASE_URL="$NEW_DB_URL" uv run alembic upgrade head

# STEP 3: Configure environment variables on all Railway services
# (Set all variables from the Environment Variable Matrix in Section 1.4
#  with new connection strings)

# STEP 4: Deploy code to Railway services
railway up --service kova-api --environment production
railway up --service kova-workers --environment production
railway up --service kova-scraper --environment production
railway up --service kova-outreach --environment production

# STEP 5: Rebuild Typesense search index
curl -sf https://NEW_API_URL/admin/reindex-search \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -X POST

# STEP 6: Deploy frontends to Vercel
# Push to main branch -- Vercel auto-deploys
# Update NEXT_PUBLIC_API_URL if the API URL changed

# STEP 7: Update DNS (Cloudflare)
# Point api.kova.sh to new Railway service URL
# Point kova.sh to new Vercel deployment

# STEP 8: Verify everything
curl -sf https://api.kova.sh/health | jq .
curl -sf https://kova.sh/api/health
curl -sf https://cloud.kova.sh/api/health

# STEP 9: Notify team and update status page
```

## 9.4 DNS Failover

DNS is managed through Cloudflare. If a backend goes down and cannot be quickly restored, DNS can be pointed to a maintenance page.

```bash
# Point api.kova.sh to a maintenance endpoint
# Cloudflare dashboard > DNS > api.kova.sh
# Change CNAME to point to a Cloudflare Worker that returns:
# {"error":{"code":"SERVICE_UNAVAILABLE","message":"Kova is currently undergoing maintenance. We will be back shortly."}}

# Or use Cloudflare Workers to return a maintenance response:
# wrangler deploy workers/maintenance.js --route "api.kova.sh/*"
```

**Cloudflare Worker for maintenance mode:**

```javascript
export default {
  async fetch(request) {
    return new Response(
      JSON.stringify({
        error: {
          code: "SERVICE_UNAVAILABLE",
          message: "Kova is currently undergoing maintenance. Please try again in a few minutes.",
          request_id: crypto.randomUUID(),
        },
      }),
      {
        status: 503,
        headers: {
          "Content-Type": "application/json",
          "Retry-After": "300",
        },
      }
    );
  },
};
```

**For frontend maintenance page:**

```bash
# Deploy a static maintenance page to Vercel
# vercel deploy --prod maintenance/
# Update Cloudflare DNS: kova.sh -> maintenance Vercel deployment
```

---

# 10. Runbook Procedures

Step-by-step instructions for common operations. Every procedure assumes you have the relevant CLI tools installed (`railway`, `vercel`, `uv`, `psql`, `redis-cli`, `aws`) and environment variables set.

## 10.1 Deploy a New Version of the API

```bash
# 1. Ensure all CI checks pass on main branch
gh run list --branch main --limit 5

# 2. Create a release tag
git tag -a v1.2.3 -m "Release 1.2.3: add messages table, fix match scoring bug"
git push origin v1.2.3
# This triggers the deploy-production.yml workflow

# 3. Monitor the deploy workflow
gh run watch $(gh run list --workflow deploy-production.yml --limit 1 --json databaseId -q '.[0].databaseId')

# 4. Verify the deploy
curl -sf https://api.kova.sh/health | jq .
# Expected: {"status":"ok","db":"connected","redis":"connected","typesense":"connected","version":"1.2.3"}

# 5. Check error rates in the first 15 minutes
# Open Sentry: https://sentry.io/organizations/kova/issues/?project=kova-api
# Open Axiom: check error rate dashboard

# 6. If something is wrong, rollback immediately
railway rollback --service kova-api-production --to <previous-deployment-id>
```

## 10.2 Roll Back a Bad Deploy

```bash
# 1. Identify the bad deploy
railway deployments list --service kova-api-production
# Note the deployment ID of the last known good version

# 2. Rollback the API
railway rollback --service kova-api-production --to <good-deployment-id>

# 3. Wait for the rollback to complete (usually < 30 seconds)
sleep 30

# 4. Verify health
curl -sf https://api.kova.sh/health | jq .

# 5. If workers also need rollback:
railway rollback --service kova-workers-production --to <good-deployment-id>

# 6. Post in Slack #incidents
echo "Rolled back API to deployment <id>. Investigating root cause."

# 7. If a database migration was part of the bad deploy, see Section 4.4

# For frontend (Vercel) rollback:
vercel ls kova-web --prod
vercel promote <previous-deployment-url> --scope kova
```

## 10.3 Add a New Environment Variable

```bash
# 1. Add to the environment variable matrix in this document (Section 1.4)

# 2. Add to .env.local.example (committed to git, shows developers what to set)
echo "NEW_VARIABLE=description-of-what-this-is" >> .env.local.example

# 3. Set in Railway for the relevant services
railway variables set NEW_VARIABLE="value" --service kova-api-production --environment production
railway variables set NEW_VARIABLE="value" --service kova-api-staging --environment staging
# Repeat for workers, scraper, outreach if they need it

# 4. Set in Vercel if frontend needs it
vercel env add NEW_VARIABLE production --scope kova
vercel env add NEW_VARIABLE preview --scope kova

# 5. Set in GitHub Actions secrets if CI needs it
gh secret set NEW_VARIABLE --body "value"

# 6. Update the code to read the new variable with a sensible default
#    so that existing environments do not break before the variable is set

# 7. Deploy the code change first (it handles missing variable gracefully),
#    then set the variable (services auto-redeploy on env var change in Railway)

# 8. Verify
railway logs --service kova-api-production --since 5m | grep NEW_VARIABLE
```

## 10.4 Scale Up Workers for Heavy Scraping

```bash
# 1. Check current scraping queue depth
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen scraping
# If output is > 2000, scaling is warranted

# 2. Check current worker count
railway service info kova-scraper-production --json | jq '.replicas'

# 3. Scale up scraper workers
railway service update kova-scraper-production --replicas 4

# 4. Optionally increase concurrency per worker (temporary)
railway variables set CELERY_CONCURRENCY="16" --service kova-scraper-production

# 5. Monitor queue draining
watch -n 10 "redis-cli -u '$PRODUCTION_REDIS_URL' -n 0 llen scraping"

# 6. Once queue is drained (< 100 pending), scale back down
railway service update kova-scraper-production --replicas 1
railway variables set CELERY_CONCURRENCY="8" --service kova-scraper-production

# 7. Check scraper success rate to make sure scaling did not trigger rate limits
railway logs --service kova-scraper-production --since 30m | grep -c "429\|rate.limit\|blocked"
```

## 10.5 Restart a Stuck Celery Worker

```bash
# 1. Check if workers are responding
railway run --service kova-workers-production -- celery -A apps.workers.main inspect ping
# If no response or timeout, workers are stuck

# 2. Check what tasks are running (may be stuck)
railway run --service kova-workers-production -- celery -A apps.workers.main inspect active

# 3. Check for memory issues
railway metrics --service kova-workers-production
# If memory > 90%, likely an OOM-killed worker

# 4. Restart the service (Railway restarts all replicas)
railway service restart kova-workers-production

# 5. Wait for workers to come back
sleep 30

# 6. Verify workers are healthy
railway run --service kova-workers-production -- celery -A apps.workers.main inspect ping

# 7. Check that queued tasks are being processed
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen celery
sleep 60
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen celery
# Second number should be smaller than the first

# 8. If the worker was stuck on a specific task, check the dead letter queue
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen dead_letter
# If > 0, inspect the failed tasks:
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 lrange dead_letter 0 5
```

## 10.6 Clear and Rebuild the Typesense Search Index

```bash
# 1. Check current index state
curl -s "https://$TYPESENSE_URL/collections/jobs" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" | jq '.num_documents'

# 2. Delete the existing collection
curl -X DELETE "https://$TYPESENSE_URL/collections/jobs" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY"

# 3. Recreate the collection schema
curl -X POST "https://$TYPESENSE_URL/collections" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "jobs",
    "fields": [
      {"name": "title", "type": "string"},
      {"name": "title_normalized", "type": "string"},
      {"name": "description", "type": "string"},
      {"name": "company_name", "type": "string", "facet": true},
      {"name": "company_id", "type": "string"},
      {"name": "department", "type": "string", "facet": true, "optional": true},
      {"name": "seniority", "type": "string", "facet": true, "optional": true},
      {"name": "employment_type", "type": "string", "facet": true, "optional": true},
      {"name": "salary_min", "type": "int32", "optional": true},
      {"name": "salary_max", "type": "int32", "optional": true},
      {"name": "location", "type": "string", "facet": true, "optional": true},
      {"name": "remote_type", "type": "string", "facet": true, "optional": true},
      {"name": "skills", "type": "string[]", "facet": true, "optional": true},
      {"name": "source", "type": "string", "facet": true},
      {"name": "is_verified", "type": "bool", "facet": true},
      {"name": "status", "type": "string", "facet": true},
      {"name": "created_at", "type": "int64"},
      {"name": "show_on_platform", "type": "bool"}
    ],
    "default_sorting_field": "created_at"
  }'

# 4. Trigger a full reindex via the API admin endpoint
curl -X POST "https://api.kova.sh/admin/reindex-search" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "jobs", "full": true}'

# 5. Monitor reindex progress
watch -n 5 'curl -s "https://'"$TYPESENSE_URL"'/collections/jobs" \
  -H "X-TYPESENSE-API-KEY: '"$TYPESENSE_API_KEY"'" | jq .num_documents'

# 6. Repeat for companies collection if needed
curl -X DELETE "https://$TYPESENSE_URL/collections/companies" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY"

curl -X POST "https://$TYPESENSE_URL/collections" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "companies",
    "fields": [
      {"name": "name", "type": "string"},
      {"name": "slug", "type": "string"},
      {"name": "description", "type": "string", "optional": true},
      {"name": "industry", "type": "string", "facet": true, "optional": true},
      {"name": "stage", "type": "string", "facet": true, "optional": true},
      {"name": "employee_count", "type": "int32", "optional": true},
      {"name": "location", "type": "string", "facet": true, "optional": true},
      {"name": "remote_policy", "type": "string", "facet": true, "optional": true},
      {"name": "tech_stack", "type": "string[]", "facet": true, "optional": true},
      {"name": "source", "type": "string", "facet": true},
      {"name": "job_count", "type": "int32"},
      {"name": "created_at", "type": "int64"}
    ],
    "default_sorting_field": "created_at"
  }'

curl -X POST "https://api.kova.sh/admin/reindex-search" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "companies", "full": true}'

# 7. Verify search works
curl -s "https://api.kova.sh/v1/jobs?q=backend+engineer&limit=3" | jq '.data | length'
```

## 10.7 Rotate a Compromised API Key

```bash
# Scenario: A user's API key (kova_live_sk_...) has been compromised

# 1. Immediately revoke the compromised key via the database
psql "$PRODUCTION_DATABASE_URL" -c "
  UPDATE api_keys
  SET revoked_at = NOW()
  WHERE key_prefix = 'kova_live_sk_abc'
  AND revoked_at IS NULL
  RETURNING id, key_prefix, user_id, company_id;
"

# 2. Flush the key from Redis cache (if API keys are cached)
redis-cli -u "$PRODUCTION_REDIS_URL" -n 2 DEL "api_key:kova_live_sk_abc"

# 3. Check audit log for what the compromised key was used for
psql "$PRODUCTION_DATABASE_URL" -c "
  SELECT action, resource_type, resource_id, created_at
  FROM audit_log
  WHERE actor_type = 'api'
  AND actor_id IN (
    SELECT id::text FROM api_keys WHERE key_prefix = 'kova_live_sk_abc'
  )
  ORDER BY created_at DESC
  LIMIT 50;
"

# 4. Notify the key owner
#    The API should return 401 for the old key immediately.
#    Contact the user and tell them to generate a new key.

# 5. If this is an internal key (our own), generate a new one:
curl -X POST "https://api.kova.sh/v1/api-keys" \
  -H "Authorization: Bearer $ADMIN_SESSION_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Production Board Sync (rotated 2026-03-29)",
    "scopes": ["board:sync", "jobs:read", "jobs:write"]
  }'
# Save the returned key securely

# 6. Update the key wherever it was used (Railway env vars, board configs, etc.)
```

## 10.8 Restore Database from Backup

```bash
# Scenario: Need to restore production database from a nightly backup

# 1. Identify which backup to restore
aws s3 ls s3://kova-backups/nightly/ --endpoint-url "$R2_ENDPOINT" | tail -10
# Pick the appropriate backup (usually the latest, or one before the incident)

# 2. Download the backup
BACKUP_FILE="kova_production_20260329_040000.sql.gz"
aws s3 cp "s3://kova-backups/nightly/${BACKUP_FILE}" /tmp/restore.sql.gz \
  --endpoint-url "$R2_ENDPOINT"
gunzip /tmp/restore.sql.gz

# 3. OPTION A: Restore to the existing Neon production branch (destructive)
#    WARNING: This replaces all current data with the backup data.
#    Any data created after the backup timestamp will be lost.
psql "$PRODUCTION_DATABASE_URL" -c "
  -- Terminate all other connections
  SELECT pg_terminate_backend(pid) FROM pg_stat_activity
  WHERE datname = current_database() AND pid <> pg_backend_pid();
"
# Drop and recreate (Neon does not support pg_restore --clean on all objects)
# Instead, use Neon PITR (preferred -- see Section 9.2)

# 3. OPTION B: Restore to a new Neon branch (non-destructive, preferred)
neon branches create \
  --name "restored-$(date +%Y%m%d)" \
  --project-id "$NEON_PROJECT_ID"

RESTORED_DB_URL=$(neon connection-string \
  --branch "restored-$(date +%Y%m%d)" \
  --project-id "$NEON_PROJECT_ID")

psql "$RESTORED_DB_URL" < /tmp/restore.sql

# 4. Run any pending migrations on the restored database
DATABASE_URL="$RESTORED_DB_URL" uv run alembic upgrade head

# 5. Verify data integrity
psql "$RESTORED_DB_URL" -c "SELECT count(*) as jobs FROM jobs WHERE status = 'active';"
psql "$RESTORED_DB_URL" -c "SELECT count(*) as candidates FROM candidates;"
psql "$RESTORED_DB_URL" -c "SELECT count(*) as applications FROM applications;"
psql "$RESTORED_DB_URL" -c "SELECT max(created_at) as latest_record FROM applications;"

# 6. If restoring to a new branch, swap production to the restored branch
#    Update DATABASE_URL on all Railway services to point to the restored branch
railway variables set DATABASE_URL="$RESTORED_DB_URL" --service kova-api-production
railway variables set DATABASE_URL="$RESTORED_DB_URL" --service kova-workers-production
railway variables set DATABASE_URL="$RESTORED_DB_URL" --service kova-scraper-production
railway variables set DATABASE_URL="$RESTORED_DB_URL" --service kova-outreach-production

# 7. Rebuild Typesense index from restored data
curl -X POST "https://api.kova.sh/admin/reindex-search" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "jobs", "full": true}'

# 8. Verify the platform is working end-to-end
curl -sf https://api.kova.sh/health | jq .
curl -sf "https://api.kova.sh/v1/jobs?limit=1" | jq '.data | length'
```

## 10.9 Investigate a Spike in API Errors

```bash
# 1. Confirm the spike is real (not a false alert)
#    Open Sentry: https://sentry.io/organizations/kova/issues/?project=kova-api
#    Open Axiom: check error rate over last 30 minutes

# 2. Identify the error pattern
# Check Railway logs for 5xx errors in the last 15 minutes
railway logs --service kova-api-production --since 15m 2>&1 | grep -E "500|ERROR|Traceback" | head -50

# 3. Check if errors are concentrated on specific endpoints
# Query Axiom for error breakdown
curl -s -H "Authorization: Bearer $AXIOM_TOKEN" \
  "https://api.axiom.co/v1/datasets/kova-api/query" \
  -d '{
    "apl": "kova-api | where _time > ago(15m) and status >= 500 | summarize count() by path | sort by count_ desc | limit 10"
  }' | jq '.tables[0].data'

# 4. Check if the database is the bottleneck
psql "$PRODUCTION_DATABASE_URL" -c "
  SELECT state, count(*)
  FROM pg_stat_activity
  WHERE datname = current_database()
  GROUP BY state;
"
# If many connections are in 'active' or 'idle in transaction', there may be a slow query

# 5. Check for long-running queries
psql "$PRODUCTION_DATABASE_URL" -c "
  SELECT pid, now() - pg_stat_activity.query_start AS duration, query, state
  FROM pg_stat_activity
  WHERE (now() - pg_stat_activity.query_start) > interval '30 seconds'
  AND state != 'idle'
  ORDER BY duration DESC
  LIMIT 10;
"

# 6. Check Redis health
redis-cli -u "$PRODUCTION_REDIS_URL" INFO server | grep -E "uptime|connected_clients"
redis-cli -u "$PRODUCTION_REDIS_URL" INFO memory | grep used_memory_human

# 7. Check Celery queue health (backed up queues can cause API timeouts)
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen celery
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen matching
redis-cli -u "$PRODUCTION_REDIS_URL" -n 0 llen email

# 8. Check if it is a code regression (recent deploy)
railway deployments list --service kova-api-production --limit 5
# If a deploy happened right before the spike, rollback:
railway rollback --service kova-api-production --to <previous-deployment-id>

# 9. Check if it is an external dependency issue
# Claude API
curl -sf https://status.anthropic.com/api/v2/summary.json | jq '.status'

# Typesense
curl -sf "https://$TYPESENSE_URL/health" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" | jq .

# Neon
curl -sf https://neonstatus.com/api/v2/summary.json | jq '.status'

# 10. If the root cause is identified, apply the fix.
#     If not, and errors are severe (> 5% error rate), consider:
#     a. Rolling back to last known good deploy
#     b. Enabling Cloudflare rate limiting to reduce load
#     c. Scaling up API replicas to handle the load
railway service update kova-api-production --replicas 6

# 11. Document findings in Slack #incidents and schedule post-mortem if P1/P2
```

---

# Appendix: Quick Reference Card

Commands you will reach for most often, on a single page.

```bash
# --- HEALTH CHECKS ---
curl -sf https://api.kova.sh/health | jq .                    # API health
curl -sf https://kova.sh/api/health | jq .                     # Web health
railway logs --service kova-api-production --since 15m          # API logs
railway logs --service kova-workers-production --since 15m      # Worker logs

# --- DEPLOYS ---
git tag -a v1.2.3 -m "Release 1.2.3" && git push origin v1.2.3  # Trigger prod deploy
gh run watch                                                       # Watch deploy progress
railway rollback --service kova-api-production --to <id>           # Rollback API

# --- DATABASE ---
uv run alembic current                                          # Current migration
uv run alembic upgrade head                                     # Apply migrations
psql "$PRODUCTION_DATABASE_URL" -c "SELECT 1;"                  # Test DB connection

# --- QUEUES ---
redis-cli -u "$REDIS_URL" -n 0 llen celery                     # Default queue depth
redis-cli -u "$REDIS_URL" -n 0 llen matching                   # Matching queue depth
redis-cli -u "$REDIS_URL" -n 0 llen scraping                   # Scraping queue depth
railway service restart kova-workers-production                  # Restart stuck workers

# --- SCALING ---
railway service update kova-api-production --replicas 4          # Scale API
railway service update kova-workers-production --replicas 4      # Scale workers
railway service update kova-scraper-production --replicas 2      # Scale scrapers

# --- SEARCH ---
curl -s "https://$TYPESENSE_URL/collections/jobs" \
  -H "X-TYPESENSE-API-KEY: $TYPESENSE_API_KEY" | jq .num_documents  # Index size

# --- SECRETS ---
railway variables set KEY="value" --service <svc> --environment production  # Set env var
```
