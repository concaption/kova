# Kova -- Implementation Plan

## Document Version: 1.0 | Date: 2026-03-29

---

# Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Dependency Graph](#2-dependency-graph)
3. [Phase 0: Foundation (Week 1--2)](#3-phase-0-foundation-week-12)
4. [Phase 1: Core Platform (Week 3--6)](#4-phase-1-core-platform-week-36)
5. [Phase 2: Aggregated Platform (Week 7--10)](#5-phase-2-aggregated-platform-week-710)
6. [Phase 3: Growth Engine (Week 11--14)](#6-phase-3-growth-engine-week-1114)
7. [Phase 4: Engagement (Week 15--18)](#7-phase-4-engagement-week-1518)
8. [Phase 5: Intelligence (Week 19--22)](#8-phase-5-intelligence-week-1922)
9. [Phase 6: Polish & Launch (Week 23--26)](#9-phase-6-polish--launch-week-2326)
10. [Cross-Cutting Concerns](#10-cross-cutting-concerns)
11. [Milestone Summary](#11-milestone-summary)

---

# 1. Executive Summary

This plan covers the full build-out of Kova -- from empty monorepo to beta launch -- across 26 weeks (6 months). The architecture follows the product spec (2026-03-28-kova-wedge-product-design.md) and uses the design system (2026-03-29-kova-ui-ux-design-system.md) for all frontend work.

**Key architecture decisions (from spec):**
- **Backend**: FastAPI (Python 3.12) -- all AI, scraping, and API logic in one runtime
- **Frontend**: Next.js 15 + Tailwind CSS 4 + shadcn/ui -- four apps sharing one component library
- **Database**: PostgreSQL 16 + SQLAlchemy + Alembic
- **Search**: Typesense
- **Queue**: Celery + Redis
- **AI**: Claude API (Anthropic)
- **Monorepo**: Turborepo (TypeScript) + uv (Python)

**Build order rationale:** Each phase produces a usable product increment. Phase 0 is infrastructure that everything else depends on. Phase 1 delivers the employer-side wedge (OSS board). Phase 2 delivers the candidate side (aggregated search). Phase 3 adds the automated supply engine. Phases 4-5 add depth. Phase 6 polishes for launch.

---

# 2. Dependency Graph

```
Phase 0: Foundation
  |
  +-- Monorepo scaffold (turbo.json, pyproject.toml, docker-compose.yml, docker-compose.production.yml)
  |     |
  |     +-- packages/ui (shadcn + design tokens)
  |     +-- packages/config (ESLint, TS config)
  |     +-- packages/types (shared TS types)
  |     +-- pypackages/kova-db (SQLAlchemy models, Alembic)
  |     +-- pypackages/kova-core (shared Python utils)
  |
  +-- Database schema + migrations (kova-db)
  |     |
  |     +-- Phase 1 needs: companies, jobs, users, boards, license_keys,
  |     |   applications, company_memberships, sessions, api_keys
  |     +-- Phase 2 adds: candidates, candidate_skills, candidate_experiences,
  |     |   candidate_education, matches, job_analytics
  |     +-- Phase 3 adds: founders, scraping_jobs, outreach_sequences,
  |     |   outreach_contacts, email_events
  |     +-- Phase 4 adds: messages, activity_log, notes, notifications,
  |     |   notification_preferences
  |     +-- Phase 5 adds: interviews, webhook_subscriptions, audit_log
  |
  +-- Auth system (apps/api auth module)
        |
        +-- Phase 1: magic link + OAuth + sessions + RBAC
        +-- Phase 4: multi-workspace session switching

Phase 1: Core Platform
  |
  +-- FastAPI API (apps/api) ---- depends on: Phase 0 (DB, auth)
  |     |
  |     +-- /jobs CRUD
  |     +-- /companies CRUD
  |     +-- /applications CRUD
  |     +-- /licenses/validate
  |     +-- /boards/register
  |     +-- /sync/* endpoints
  |
  +-- OSS Job Board (apps/board) ---- depends on: API, packages/ui
  |     |
  |     +-- Public careers page
  |     +-- Admin panel (jobs, applicants, settings, team)
  |     +-- License key connection + sync
  |
  +-- Cloud Dashboard (apps/cloud) ---- depends on: API, packages/ui
        |
        +-- Signup/onboarding
        +-- Workspace management
        +-- License key generation
        +-- Basic job/application views

Phase 2: Aggregated Platform
  |
  +-- Typesense integration ---- depends on: Phase 1 (jobs in DB)
  |
  +-- Aggregated Platform (apps/web) ---- depends on: API, Typesense, packages/ui
  |     |
  |     +-- Homepage + search + job detail
  |     +-- Company profiles
  |     +-- Candidate signup + profile
  |
  +-- AI Matching Engine ---- depends on: candidates + jobs in DB
  |
  +-- Candidate Dashboard ---- depends on: apps/web + matches

Phase 3: Growth Engine
  |
  +-- Scraping Engine (apps/scraper) ---- depends on: Phase 1 (companies, jobs tables)
  |     |
  |     +-- Company discovery (Crunchbase, YC, etc.)
  |     +-- Job scraping (careers pages, Greenhouse/Lever APIs)
  |     +-- AI extraction (Claude)
  |
  +-- Outreach Service (apps/outreach) ---- depends on: scraped companies + founders
        |
        +-- Email sequences
        +-- Deliverability management
        +-- Reply handling

Phase 4: Engagement
  |
  +-- Pipeline Kanban ---- depends on: Phase 1 (applications), packages/ui kanban
  +-- Messaging/Inbox ---- depends on: Phase 1 (applications), email infra
  +-- Activity Feeds ---- depends on: activity_log table, all prior event sources
  +-- Notifications ---- depends on: Celery workers, email, push

Phase 5: Intelligence
  |
  +-- AI Screening ---- depends on: Phase 2 (candidate profiles), Phase 4 (pipeline)
  +-- Async Video Interviews ---- depends on: S3/R2, transcription, Claude
  +-- Analytics Dashboards ---- depends on: job_analytics, all prior event data
  +-- Admin Dashboard (apps/admin) ---- depends on: all systems

Phase 6: Polish & Launch
  |
  +-- Dark mode ---- depends on: packages/ui (all components done)
  +-- PWA / mobile ---- depends on: apps/web feature-complete
  +-- SEO ---- depends on: apps/web, apps/board pages
  +-- Performance ---- depends on: all apps built
  +-- Beta program ---- depends on: everything above
```

**Critical path:** Phase 0 -> Phase 1 -> Phase 2 -> Phase 4 (engagement depends on both employer and candidate sides existing). Phases 3 and 5 can partially overlap with adjacent phases because the scraper and AI intelligence are backend-only services.

---

# 3. Phase 0: Foundation (Week 1--2)

## 3.1 What Gets Built

The skeleton of the entire codebase. Every future phase builds on this foundation: the monorepo structure, shared packages, database schema, auth system, local development environment, and production deployment infrastructure (Hetzner VPS with Docker, Caddy reverse proxy, GitHub Actions CI/CD).

## 3.2 Dependencies

None. This is the starting point.

## 3.3 Technical Tasks

### 3.3.1 Monorepo Scaffold

**Files to create:**

```
kova/
  package.json                    # pnpm workspace root
  pnpm-workspace.yaml             # workspace config: apps/*, packages/*
  turbo.json                      # Turborepo pipeline: build, dev, lint, test, typecheck
  pyproject.toml                  # Python workspace root (uv)
  docker-compose.yml              # Postgres 16, Redis 7, Typesense 27.1 (local dev)
  docker-compose.production.yml   # Production config for Hetzner VPS
  Dockerfile                      # Multi-stage build for FastAPI + Celery workers
  Caddyfile                       # Caddy reverse proxy config (TLS, routing)
  .env.example                    # Template with all env vars
  .gitignore
  dev.sh                          # Convenience script: starts all services
  Makefile                        # Common commands: make dev, make test, make migrate, make deploy
```

**`turbo.json`** pipeline configuration:

```json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": { "dependsOn": ["^build"] },
    "test": { "dependsOn": ["^build"] },
    "typecheck": { "dependsOn": ["^build"] }
  }
}
```

**`docker-compose.yml`** (local dev, per spec Section 29.4):
- `postgres:16` on port 5432 (user: kova, password: kova, db: kova_dev)
- `redis:7-alpine` on port 6379
- `typesense/typesense:27.1` on port 8108 (api key: dev-key)
- Named volumes: `pgdata`, `tsdata`

**`docker-compose.production.yml`** (Hetzner VPS):
- `postgres:16` with persistent volume, secure credentials from `.env`
- `redis:7-alpine` with password, AOF persistence
- `typesense/typesense:27.1` with persistent volume, production API key
- `kova-api` -- FastAPI app (built from `Dockerfile`)
- `kova-worker` -- Celery worker (same image, different entrypoint)
- `kova-scraper` -- Scraper service (same image, scraper entrypoint)
- `kova-outreach` -- Outreach service (same image, outreach entrypoint)
- `caddy` -- Caddy reverse proxy (auto-TLS, routes `api.kova.sh` to FastAPI)
- Named volumes: `pgdata`, `tsdata`, `redis-data`, `caddy-data`, `caddy-config`
- Internal Docker network for service-to-service communication

**`Dockerfile`** (multi-stage):
- Stage 1: Python dependencies via `uv` (cached layer)
- Stage 2: Copy app code, run as non-root user
- Entrypoints: `uvicorn` (API), `celery worker` (workers), `python -m apps.scraper` (scraper), `python -m apps.outreach` (outreach)

**`Caddyfile`:**
- `api.kova.sh` -> reverse proxy to `kova-api:4000`
- Automatic HTTPS via Let's Encrypt
- CORS headers, rate limiting, security headers

### 3.3.2 Shared Packages (TypeScript)

**`packages/config/`:**
- `eslint.js` -- shared ESLint config (extends `@typescript-eslint`, `prettier`)
- `tsconfig.base.json` -- shared TypeScript config (strict, ESNext, paths)
- `tsconfig.nextjs.json` -- extends base for Next.js apps
- `tailwind.config.ts` -- shared Tailwind config with design tokens from spec (Section 15.2 of design system)
- `package.json` -- exports all configs

**`packages/types/`:**
- `src/index.ts` -- re-exports all types
- `src/job.ts` -- `Job`, `JobStatus`, `JobSource`, `RemoteType`, `Seniority`, `EmploymentType`
- `src/company.ts` -- `Company`, `CompanyStage`, `CompanySource`, `CompanyStatus`
- `src/user.ts` -- `User`, `UserRole`, `Session`
- `src/application.ts` -- `Application`, `ApplicationStage`, `ApplicationSource`
- `src/candidate.ts` -- `Candidate`, `CandidateSkill`, `CandidateExperience`, `CandidateEducation`
- `src/board.ts` -- `Board`, `BoardStatus`, `PlatformVisibility`, `LicenseKey`
- `src/api.ts` -- `PaginatedResponse<T>`, `ApiError`, `CursorParams`
- Types are generated from the FastAPI OpenAPI spec post-Phase 1, but hand-written for Phase 0 to unblock frontend work.

**`packages/ui/`:**
- `package.json` -- dependencies: `react`, `@radix-ui/*`, `tailwindcss`, `class-variance-authority`, `clsx`, `tailwind-merge`, `lucide-react`, `framer-motion`, `sonner`
- `lib/utils.ts` -- `cn()` helper (clsx + tailwind-merge)
- `styles/globals.css` -- all base design tokens (Section 3.2 of design system: --primary, --background, --foreground, --border, --muted, spacing, semantic colors)
- `styles/candidate.css` -- candidate mode overrides (Section 3.3: larger radius, comfortable padding, 720px max-width)
- `styles/company.css` -- company mode overrides (Section 3.4: tight radius, compact padding, fluid width, sidebar)
- `styles/dark.css` -- dark mode token overrides (Section 12.2)
- `components/button.tsx` -- shadcn Button with size/variant variants per design system Section 7.1
- `components/card.tsx` -- shadcn Card
- `components/input.tsx` -- shadcn Input with mode-aware sizing
- `components/badge.tsx` -- Match score, verified, stage, skill, remote badges per Section 7.3
- `components/select.tsx` -- shadcn Select
- `components/dialog.tsx` -- shadcn Dialog
- `components/sheet.tsx` -- shadcn Sheet (side drawer)
- `components/sonner.tsx` -- Toast notifications per Section 7.7
- `components/dropdown-menu.tsx` -- shadcn DropdownMenu
- `components/avatar.tsx` -- shadcn Avatar
- `components/table.tsx` -- Company-mode table per Section 7.6
- `components/tabs.tsx` -- shadcn Tabs
- `components/tooltip.tsx` -- shadcn Tooltip
- `components/skeleton.tsx` -- Skeleton loaders (shimmer animation per Section 11.2)

Initialize with: `npx shadcn@latest init` then add components per Section 15.1 of the design system.

### 3.3.3 Shared Packages (Python)

**`pypackages/kova-db/`:**
- `pyproject.toml` -- deps: `sqlalchemy[asyncio]>=2.0`, `alembic`, `asyncpg`, `pydantic>=2.0`
- `kova_db/__init__.py`
- `kova_db/engine.py` -- async engine factory, session factory, `get_db()` dependency
- `kova_db/base.py` -- declarative base with `id` (UUID), `created_at`, `updated_at` mixins
- `kova_db/models/__init__.py` -- re-exports all models
- `kova_db/models/company.py` -- `Company` model (per spec Section 10.2: id, name, slug, website, description, industry, stage, employee_count, funding_total, last_round_date, logo_url, tech_stack, location, remote_policy, source, claimed_by_board_id, status, timestamps)
- `kova_db/models/user.py` -- `User` model (id, email, name, avatar_url, role, password_hash, email_verified, last_login_at, timestamps)
- `kova_db/models/session.py` -- `Session` model (id, user_id, token_hash, ip_address, user_agent, expires_at, created_at)
- `kova_db/models/oauth_account.py` -- `OAuthAccount` model (id, user_id, provider, provider_id, access_token, refresh_token, expires_at)
- `kova_db/models/company_membership.py` -- `CompanyMembership` model (id, user_id, company_id, role, invited_by, accepted_at, timestamps)
- `kova_db/models/license_key.py` -- `LicenseKey` model (id, workspace_id, key_hash, key_prefix, name, activated_at, revoked_at, created_by, created_at)
- `kova_db/models/board.py` -- `Board` model (id, company_id, license_key_id, board_url, custom_domain, theme, platform_visibility, accept_platform_applications, status, last_sync_at, created_at)
- `kova_db/models/job.py` -- `Job` model (per spec Section 10.2: all fields including title_normalized, skills[], show_on_platform, source, is_verified, status, timestamps)
- `kova_db/models/application.py` -- `Application` model (id, job_id, candidate_id, board_id, match_score, stage, cover_letter, custom_answers, source, applied_at, updated_at)
- `kova_db/models/candidate.py` -- `Candidate` model (per spec Section 10.2: all fields including preferences jsonb, profile_completeness, data_consent_at)
- `kova_db/models/candidate_experience.py` -- `CandidateExperience`
- `kova_db/models/candidate_education.py` -- `CandidateEducation`
- `kova_db/models/candidate_skill.py` -- `CandidateSkill`
- `kova_db/models/api_key.py` -- `ApiKey` model (id, user_id, company_id, key_hash, key_prefix, name, scopes, last_used_at, expires_at, revoked_at, created_at)
- `kova_db/models/match.py` -- `Match` model (id, job_id, candidate_id, score, breakdown, computed_at)
- `kova_db/models/notification.py` -- `Notification`, `NotificationPreference`
- `kova_db/models/message.py` -- `Message` model (per spec Section 10.2)
- `kova_db/models/activity_log.py` -- `ActivityLog` model (per spec Section 10.2)
- `kova_db/models/note.py` -- `Note` model
- `kova_db/models/interview.py` -- `Interview` model
- `kova_db/models/outreach.py` -- `OutreachSequence`, `OutreachContact`, `EmailEvent`
- `kova_db/models/scraping.py` -- `ScrapingJob` model
- `kova_db/models/founder.py` -- `Founder` model
- `kova_db/models/analytics.py` -- `JobAnalytics` model
- `kova_db/models/webhook.py` -- `WebhookSubscription` model
- `kova_db/models/audit.py` -- `AuditLog` model
- `kova_db/migrations/env.py` -- Alembic env with async support
- `kova_db/migrations/versions/001_initial_schema.py` -- initial migration with all Phase 0-1 tables (companies, users, sessions, oauth_accounts, company_memberships, license_keys, boards, jobs, applications, api_keys) plus indexes

Note: Models for Phase 2+ tables (candidates, matches, etc.) are defined in Phase 0 as SQLAlchemy models but the actual migration for those tables lands in their respective phases. This way the model definitions are central but table creation is staged.

**`pypackages/kova-core/`:**
- `pyproject.toml` -- deps: `pydantic>=2.0`, `httpx`, `python-jose[cryptography]`, `passlib[bcrypt]`, `anthropic`
- `kova_core/__init__.py`
- `kova_core/config.py` -- Pydantic Settings class loading from env vars (DATABASE_URL, REDIS_URL, TYPESENSE_URL, ANTHROPIC_API_KEY, SMTP_*, S3_*, JWT_SECRET, etc.)
- `kova_core/security.py` -- password hashing (passlib bcrypt), JWT creation/validation (jose), API key generation/hashing, license key generation (KOVA-XXXXX-XXXXX-XXXXX-XXXXX format per spec Section 11.4)
- `kova_core/pagination.py` -- cursor-based pagination helpers (encode_cursor, decode_cursor, paginate_query)
- `kova_core/errors.py` -- custom exception classes: `KovaError`, `NotFoundError`, `ValidationError`, `AuthError`, `ForbiddenError`, `RateLimitError`, `ConflictError` -- each maps to the error format in spec Section 30.1
- `kova_core/rate_limit.py` -- Redis sliding window rate limiter (per spec Section 30.2)
- `kova_core/ai.py` -- Claude API wrapper with timeout (30s), circuit breaker (50% fail in 5min -> degrade for 10min), retry queue, fallback support (per spec Section 20.1)
- `kova_core/email.py` -- email sending abstraction (SMTP or Resend, console fallback in dev)
- `kova_core/storage.py` -- S3-compatible storage abstraction (upload, download, signed URL generation, local filesystem fallback in dev)

### 3.3.4 Auth System

Built inside `apps/api/` as the auth module. Implemented in Phase 0 so all Phase 1 endpoints can use it.

**Files:**
- `apps/api/auth/__init__.py`
- `apps/api/auth/magic_link.py` -- generate magic link token (signed, 15min expiry), send via email, validate on click, create session
- `apps/api/auth/oauth.py` -- Google, GitHub, LinkedIn OAuth flows using `authlib` or `httpx-oauth`. Callback creates or links `OAuthAccount` to `User`.
- `apps/api/auth/sessions.py` -- create session (JWT access token 15min + refresh token 30 days, per spec Section 11.5), refresh rotation, revoke session, revoke all sessions for user
- `apps/api/auth/dependencies.py` -- FastAPI dependencies: `get_current_user()`, `get_current_company()`, `require_role(role)`, `require_company_role(company_id, min_role)` -- these enforce the RBAC matrix from spec Section 11.6
- `apps/api/auth/api_keys.py` -- API key creation, validation, scope checking. Key format: `kova_live_sk_` + 32 random chars (per spec Section 11.4).
- `apps/api/auth/middleware.py` -- auth middleware: extract Bearer token from Authorization header, determine if JWT session token or API key, resolve to user + permissions

**Auth endpoints (spec Section 11.3):**
- `POST /auth/magic-link` -- send magic link to email
- `GET /auth/magic-link/verify?token=xxx` -- verify magic link, return session tokens
- `GET /auth/oauth/{provider}/authorize` -- redirect to OAuth provider
- `GET /auth/oauth/{provider}/callback` -- handle OAuth callback
- `POST /auth/refresh` -- refresh access token using refresh token
- `POST /auth/logout` -- revoke current session
- `POST /auth/logout-all` -- revoke all sessions for user

### 3.3.5 Next.js App Scaffolds

Create the four Next.js apps as empty shells with correct configuration:

**`apps/web/`** (aggregated platform -- candidate mode):
- `package.json` -- deps: `next`, `react`, `@kova/ui`, `@kova/types`, `@kova/config`
- `next.config.js` -- transpilePackages for shared packages
- `tailwind.config.ts` -- extends `@kova/config/tailwind`, includes ui package content paths
- `app/layout.tsx` -- root layout: `<html className="kova-candidate">`, Inter + Geist Mono fonts, global CSS import
- `app/page.tsx` -- placeholder homepage
- `app/globals.css` -- imports `@kova/ui/styles/globals.css` + `@kova/ui/styles/candidate.css`

**`apps/board/`** (OSS job board -- company mode):
- Same structure as web, but `<html className="kova-company">`
- `app/globals.css` imports `company.css` instead of `candidate.css`
- Two route groups: `app/(public)/` for public careers page, `app/(admin)/` for admin panel

**`apps/cloud/`** (cloud dashboard -- company mode):
- Same structure, company mode
- Will host workspace management, license keys, settings

**`apps/admin/`** (internal admin -- company mode):
- Same structure, company mode
- Internal only, no public routes

All four apps run on different ports in dev: web=3000, board=3001, cloud=3002, admin=3003 (per spec Section 29.2).

### 3.3.6 FastAPI App Scaffold

**`apps/api/`:**
- `pyproject.toml` -- deps: `fastapi`, `uvicorn[standard]`, `kova-db`, `kova-core`, `python-multipart`, `celery[redis]`
- `main.py` -- FastAPI app creation, lifespan (DB init, run migrations), CORS middleware, error handlers (map `KovaError` subclasses to JSON responses per spec Section 30.1), rate limiting middleware, request_id middleware
- `routers/__init__.py` -- aggregate all routers
- `routers/health.py` -- `GET /health` returns DB, Redis, Typesense status
- `schemas/__init__.py` -- Pydantic v2 schemas for all request/response models (these are the source of truth for OpenAPI spec generation)

### 3.3.7 CI Pipeline

**`.github/workflows/ci.yml`:**
- Trigger: PR to main, push to main
- Jobs (parallel where possible):
  1. `lint-ts`: pnpm lint
  2. `lint-py`: uv run ruff check .
  3. `typecheck-ts`: pnpm typecheck
  4. `typecheck-py`: uv run mypy apps/api/
  5. `test-ts`: pnpm test (Vitest)
  6. `test-py`: uv run pytest (with Postgres + Redis services)
  7. `build`: pnpm build (all apps)

**`.github/workflows/deploy-staging.yml`:**
- Trigger: push to main
- Backend deploy: build Docker image -> push to GitHub Container Registry (ghcr.io) -> SSH into Hetzner VPS -> `docker compose -f docker-compose.production.yml pull && docker compose -f docker-compose.production.yml up -d` -> run Alembic migrations -> health check
- Frontend deploy: Vercel auto-deploys apps/web, apps/cloud, apps/admin on push to main (preview on PR)
- OSS board (apps/board): company-deployed (Vercel/Netlify/Docker -- not part of our CI/CD)

### 3.3.8 Production Infrastructure (Hetzner VPS)

**Server setup:**
- Provision Hetzner VPS (CX31 or higher: 4 vCPU, 8GB RAM, 80GB SSD)
- Install Docker Engine + Docker Compose plugin
- Configure UFW firewall: allow 80, 443, 22 only
- Set up SSH key access, disable password auth
- Create `deploy` user with Docker group access

**`docker-compose.production.yml`:**
- All backend services (API, Celery workers, scraper, outreach) run as Docker containers
- Infrastructure services (PostgreSQL, Redis, Typesense) run alongside on the same VPS
- Caddy handles TLS termination and reverse proxying
- All services on internal Docker network; only Caddy exposes ports 80/443
- Persistent volumes for database data, search indexes, Redis AOF, Caddy certificates

**`Caddyfile` configuration:**
- `api.kova.sh` -> `kova-api:4000` (FastAPI)
- Automatic HTTPS via Let's Encrypt
- Security headers: HSTS, X-Frame-Options, X-Content-Type-Options
- CORS configured for Vercel frontend domains

**GitHub Actions deploy workflow (`.github/workflows/deploy.yml`):**
1. Build multi-platform Docker image
2. Push to GitHub Container Registry (`ghcr.io/kova-sh/kova-api`)
3. SSH into Hetzner VPS via deploy key
4. Pull latest images: `docker compose -f docker-compose.production.yml pull`
5. Rolling restart: `docker compose -f docker-compose.production.yml up -d`
6. Run Alembic migrations: `docker compose exec kova-api alembic upgrade head`
7. Health check: `curl -f https://api.kova.sh/health`

**Vercel frontend configuration:**
- apps/web, apps/cloud, apps/admin connected to Vercel projects
- Auto-deploy on push to main; preview deploys on PRs
- Environment variables configured per project (API URL, public keys)

## 3.4 Exit Criteria

- [ ] `docker-compose up -d` starts Postgres, Redis, and Typesense
- [ ] `uv run alembic upgrade head` creates all Phase 0-1 database tables without errors
- [ ] `pnpm dev` starts all four Next.js apps on their respective ports, each showing a placeholder page styled with the correct design tokens (candidate mode for web, company mode for board/cloud/admin)
- [ ] `uv run uvicorn apps.api.main:app --reload --port 4000` starts the API with Swagger docs at `/docs`
- [ ] `GET /health` returns 200 with all dependencies healthy
- [ ] Auth flow works end-to-end: magic link send -> verify -> session created -> `GET /auth/me` returns user
- [ ] OAuth flow works for Google (at minimum)
- [ ] CI pipeline passes: lint, typecheck, test, build all green
- [ ] `docker-compose.production.yml` brings up all services on Hetzner VPS (API, workers, Postgres, Redis, Typesense, Caddy)
- [ ] Caddy serves `api.kova.sh` with valid TLS certificate
- [ ] GitHub Actions deploy workflow successfully builds, pushes, and deploys to Hetzner VPS
- [ ] Vercel projects configured and auto-deploying for apps/web, apps/cloud, apps/admin
- [ ] A developer can clone the repo, run `./dev.sh`, and have everything running in under 5 minutes

## 3.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Monorepo tooling complexity** (Turborepo + uv managing TS + Python) | Slow builds, dependency confusion | Test the build pipeline early. Pin all tool versions. Write a `Makefile` with common commands so developers never need to remember which tool runs what. |
| **Schema design mistakes discovered later** | Painful migrations, backward-compatibility issues | All Phase 0-1 tables have been designed in the spec. Review the Alembic migration carefully before finalizing. Use `alembic revision --autogenerate` but always review the output. |
| **OAuth provider setup delays** (Google Cloud Console, GitHub App, LinkedIn) | Auth blocked | Set up OAuth apps in all three providers on day 1. Magic link works without OAuth and is the primary auth method, so OAuth can ship a few days later without blocking. |
| **Design token misalignment** between spec and implementation | Visual inconsistency | Copy token values directly from the design system spec into `globals.css`. Build a Storybook-like demo page in `packages/ui` that renders every token visually for verification. |

---

# 4. Phase 1: Core Platform (Week 3--6)

## 4.1 What Gets Built

The employer-side wedge: companies can deploy the open-source job board, connect it to Kova Cloud via license key, manage jobs and applications, and invite team members. The cloud dashboard lets companies sign up, create workspaces, and manage license keys. The API serves both.

## 4.2 Dependencies

- Phase 0 complete (monorepo, DB schema, auth, shared packages)

## 4.3 Technical Tasks

### 4.3.1 FastAPI API -- Core Endpoints

**`apps/api/routers/companies.py`:**
- `POST /companies` -- create company (used by cloud signup onboarding). Creates company + first membership (owner role).
- `GET /companies/:id` -- get company by ID (public fields for aggregated platform, full fields for company members)
- `PATCH /companies/:id` -- update company profile (requires company admin+)
- `GET /companies` -- list companies (public, with cursor pagination, filters: stage, industry, location)

**`apps/api/routers/jobs.py`:**
- `POST /jobs` -- create job (requires company member+). Validates all fields against Pydantic schema. Sets `source=connected` and `is_verified=true` for board-created jobs.
- `GET /jobs` -- list jobs with filters: company_id, department, seniority, employment_type, remote_type, salary range, status, location. Cursor pagination. Public endpoint.
- `GET /jobs/:id` -- get single job with full details
- `PATCH /jobs/:id` -- update job (requires company hiring_manager+ for that company)
- `DELETE /jobs/:id` -- archive job (soft delete: sets status=archived)
- `GET /jobs/:id/stats` -- view/apply/conversion stats from job_analytics

**`apps/api/routers/applications.py`:**
- `POST /applications` -- submit application (candidate auth required). Validates: job is active, candidate hasn't already applied (UNIQUE constraint on job_id + candidate_id per spec Section 10.2), cover_letter, custom_answers.
- `GET /applications` -- list applications. Scoped: company members see their company's applications, candidates see their own.
- `GET /applications/:id` -- get application detail
- `PATCH /applications/:id` -- update application stage (requires company hiring_manager+). Validates stage transitions.
- `GET /applications/:id/timeline` -- activity log entries for this application

**`apps/api/routers/licenses.py`:**
- `POST /licenses` -- generate new license key for a workspace (requires company owner/admin). Generates KOVA-XXXXX-XXXXX-XXXXX-XXXXX format, stores hash.
- `POST /licenses/validate` -- board calls this on boot (per spec Section 3.2). Validates key, returns workspace info, sync endpoint, feature flags.
- `GET /licenses` -- list license keys for a workspace
- `DELETE /licenses/:id` -- revoke a license key

**`apps/api/routers/boards.py`:**
- `POST /boards/register` -- board registers itself after license key validation. Creates board record. Triggers company claiming flow (per spec Section 22.2: domain matching, auto-claim or queue for review).
- `GET /boards/:id` -- get board info
- `PATCH /boards/:id/config` -- update board config (theme, platform_visibility, accept_platform_applications per spec Section 21.2)

**`apps/api/routers/sync.py`:**
- `POST /sync/jobs` -- board pushes job changes (created, updated, archived). Idempotent via idempotency_key.
- `POST /sync/heartbeat` -- board heartbeat every 5 minutes (per spec Section 13.2). Updates last_sync_at.
- `GET /sync/pull` -- board pulls missed updates (fallback per spec Section 13.1). Returns pending applications from aggregated platform.
- `POST /sync/webhook` -- cloud pushes new applications to board webhook URL.

**`apps/api/routers/team.py`:**
- `POST /companies/:id/members` -- invite team member (sends email with invite link)
- `GET /companies/:id/members` -- list team members
- `PATCH /companies/:id/members/:user_id` -- change member role
- `DELETE /companies/:id/members/:user_id` -- remove member
- `POST /companies/:id/members/accept` -- accept invite (validate invite token, create membership)

**`apps/api/schemas/`:**
- `job.py` -- `JobCreate`, `JobUpdate`, `JobResponse`, `JobListResponse` (Pydantic v2 models)
- `company.py` -- `CompanyCreate`, `CompanyUpdate`, `CompanyResponse`
- `application.py` -- `ApplicationCreate`, `ApplicationUpdate`, `ApplicationResponse`
- `license.py` -- `LicenseCreate`, `LicenseValidateRequest`, `LicenseValidateResponse`
- `board.py` -- `BoardRegisterRequest`, `BoardConfigUpdate`, `BoardResponse`
- `sync.py` -- `SyncJobsPayload`, `SyncHeartbeat`, `SyncPullResponse`
- `team.py` -- `InviteMemberRequest`, `MemberResponse`
- `auth.py` -- `MagicLinkRequest`, `TokenResponse`, `UserResponse`

### 4.3.2 OSS Job Board (apps/board)

**Public Routes -- `app/(public)/`:**
- `page.tsx` -- careers homepage: company hero (logo, name, tagline from theme), department-grouped job list (per spec Section 8.4 "Open-Source Board" screen)
- `jobs/[slug]/page.tsx` -- job detail page: full description, requirements, apply button, company info. Server-rendered with JSON-LD `JobPosting` structured data (per spec Section 24.1).
- `jobs/[slug]/apply/page.tsx` -- application form: resume upload, cover letter (optional), custom questions (configured per job), "Apply with Kova" or "Apply" depending on connection status
- `sitemap.xml/route.ts` -- dynamic sitemap of all active jobs (per spec Section 24.5)
- `robots.txt/route.ts` -- allow all crawling

**Admin Routes -- `app/(admin)/`:**
- `layout.tsx` -- admin layout with company sidebar navigation (per design system Section 8.3: Pipeline, Jobs, Inbox, Activity, Team, Settings). Auth guard: redirect to login if not authenticated.
- `dashboard/page.tsx` -- admin home: quick stats (open jobs, total applications, this week's activity), recent applications
- `jobs/page.tsx` -- jobs table view (per design system Section 10.4): title, department, location, remote, salary, applications count, views, status, posted date. Sortable, filterable. Create/edit/archive actions.
- `jobs/new/page.tsx` -- create job form: title, department, description (rich text), seniority, employment type, salary range, location, remote type, skills, custom application questions, show_on_platform toggle
- `jobs/[id]/edit/page.tsx` -- edit job form
- `applicants/page.tsx` -- all applicants table (for now; becomes kanban in Phase 4): name, job, match score, stage, applied date. Click to view detail.
- `applicants/[id]/page.tsx` -- applicant detail: profile info, resume download, cover letter, custom answers, stage selector, notes (basic)
- `team/page.tsx` -- team management: list members, invite new, change roles, remove members (per spec Section 11.3 board team management)
- `settings/page.tsx` -- settings tabs:
  - Company Profile: name, website, description, logo, industry, size
  - Board Theme: logo, colors, custom CSS (per spec Section 3.1)
  - Distribution: platform_visibility toggle (all_jobs / selected_jobs / none), accept_platform_applications toggle (per spec Section 21.2)
  - License Key: show current key (masked), sync status, last synced time
  - Notifications: basic toggles (Phase 4 expands this)
- `login/page.tsx` -- admin login (magic link + OAuth)

**Board Sync Client -- `lib/sync.ts`:**
- On board boot: validate license key via `POST /licenses/validate`
- On job create/edit/archive: push change via `POST /sync/jobs` with idempotency key
- Every 5 minutes: send heartbeat via `POST /sync/heartbeat`
- Every 5 minutes: pull missed updates via `GET /sync/pull`, apply pending applications
- Outbox pattern: write changes to local `sync_outbox` table, retry until acknowledged (per spec Section 13.4)

**Board Local Database:**
- Board uses its own Postgres instance (per spec Section 23.1). Connection via DATABASE_URL env var.
- Same SQLAlchemy models from `kova-db`, filtered to board-relevant tables.
- Migrations run automatically on boot via Alembic (per spec Section 31.4).

### 4.3.3 Cloud Dashboard (apps/cloud)

**Routes:**
- `app/page.tsx` -- landing page: "Manage your Kova hiring from one place. Sign up free."
- `app/signup/page.tsx` -- signup flow: email -> magic link -> onboarding wizard (per spec Section 11.3):
  1. Company profile (name, website, industry, size)
  2. Generate license key (displayed once, copy-to-clipboard)
  3. "Deploy your board" instructions (link to GitHub repo, "Deploy to Vercel" button)
- `app/login/page.tsx` -- login (magic link + OAuth)
- `app/(dashboard)/layout.tsx` -- dashboard layout with sidebar (per design system Section 8.3). Workspace switcher in sidebar header (per spec Section 11.2).
- `app/(dashboard)/page.tsx` -- dashboard home: open jobs, applications this week, top matches, board sync status
- `app/(dashboard)/jobs/page.tsx` -- jobs list (synced from connected board)
- `app/(dashboard)/applicants/page.tsx` -- applicants list (basic table for now)
- `app/(dashboard)/settings/page.tsx` -- workspace settings: company profile, team management, license keys, distribution controls
- `app/(dashboard)/settings/license-keys/page.tsx` -- manage license keys: create new, view existing (masked), revoke

**Workspace Switching:**
- Workspace switcher dropdown in sidebar (per spec Section 11.2): shows all workspaces user belongs to, role per workspace, "Create new workspace" option
- Switching workspaces updates `active_workspace_id` on the session (per spec Section 11.5)
- All data fetches are scoped to the active workspace

### 4.3.4 Shared UI Components for Phase 1

New components added to `packages/ui/`:
- `components/job-card.tsx` -- job card for lists (company logo, title, company, location, salary, skills, remote badge per design system Section 7.2)
- `components/stage-badge.tsx` -- pipeline stage badge with correct colors per design system Section 5.4
- `components/match-score.tsx` -- mono font match score display per design system Section 7.3
- `components/sidebar.tsx` -- company sidebar navigation per design system Section 8.3
- `components/top-nav.tsx` -- candidate top nav per design system Section 8.1
- `components/workspace-switcher.tsx` -- workspace dropdown per spec Section 11.2
- `components/data-table.tsx` -- sortable, filterable table built on shadcn Table per design system Section 7.6
- `components/empty-state.tsx` -- empty state with illustration + description + CTA per design system Section 11.3
- `components/form-field.tsx` -- form field wrapper with label, error, description (React Hook Form + Zod integration per design system Section 1.3)

### 4.3.5 Email Templates (packages/email)

**`packages/email/`:**
- Built with React Email
- `templates/magic-link.tsx` -- clean magic link email with "Sign In" button per spec Section 15.3
- `templates/team-invite.tsx` -- "{Name} invited you to join {Company} on Kova" per spec Section 15.3
- `templates/board-deployed.tsx` -- welcome email after board connects per spec Section 15.3
- `templates/application-received.tsx` -- confirmation to candidate that application was received
- `lib/send.ts` -- email sending function using the kova-core email abstraction

### 4.3.6 Database Migrations for Phase 1

- `kova_db/migrations/versions/001_initial_schema.py` -- (from Phase 0) creates: companies, users, sessions, oauth_accounts, company_memberships, license_keys, boards, jobs, applications, api_keys
- Indexes: `idx_jobs_company` on jobs(company_id), `idx_jobs_status` on jobs(status), `idx_applications_job` on applications(job_id), `idx_applications_candidate` on applications(candidate_id), unique constraints per spec Section 10.2

## 4.4 Exit Criteria

- [ ] A company can sign up on cloud.kova.sh, create a workspace, generate a license key, and see the dashboard
- [ ] The OSS board can be deployed via `docker-compose up`, connected to cloud via license key, and shows the company's careers page
- [ ] A company admin can create, edit, and archive jobs from the board admin panel
- [ ] Jobs created on the board sync to Kova Cloud within seconds
- [ ] A visitor can browse jobs on the board and submit an application (name, email, resume)
- [ ] Applications submitted on the board appear in the admin panel with stage management
- [ ] A company admin can invite team members, and those members can log in and view jobs/applicants based on their role
- [ ] The board works in standalone mode (no license key) with all local features functional
- [ ] Platform visibility controls work: toggling to "none" removes jobs from cloud, toggling back restores them
- [ ] All API endpoints return proper error format per spec Section 30.1 and are documented in Swagger at `/docs`
- [ ] Board sync protocol handles offline gracefully: board queues changes, drains outbox on reconnect

## 4.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Board-cloud sync complexity** (bidirectional, conflict resolution, offline recovery) | Data inconsistency, lost applications | Implement the outbox pattern from day one. Write integration tests for every sync scenario in spec Section 13 (conflict resolution, offline recovery, dedup). Test with simulated network failures. |
| **Board Postgres requirement raises deployment friction** | Users expecting SQLite simplicity may balk | Provide a one-command Docker setup (`docker-compose up`). Document Neon (free tier) as the zero-ops Postgres option for Vercel deploys. The spec explicitly chose Postgres over SQLite for concurrency reasons (Section 23.1). |
| **Rich text editor for job descriptions** | Complex, buggy, large bundle | Use Tiptap (ProseMirror-based, works with React). Keep it simple: headings, bold, italic, lists, links. No images in v1. |
| **Multi-workspace session management** | Confusing UX, scoping bugs | Store `active_workspace_id` in session. Every API call scoped to this workspace. Write middleware tests proving cross-workspace data isolation. |

---

# 5. Phase 2: Aggregated Platform (Week 7--10)

## 5.1 What Gets Built

The candidate-facing side: a fast, searchable job aggregation platform at kova.sh. Candidates can search jobs, view company profiles, create accounts, upload resumes, get AI-matched, and apply. This is the demand side of the flywheel.

## 5.2 Dependencies

- Phase 1 complete (API, jobs in database, board sync working, companies exist)
- Typesense running (from Phase 0 docker-compose)

## 5.3 Technical Tasks

### 5.3.1 Typesense Search Integration

**`apps/api/search/__init__.py`:**
- Typesense client initialization

**`apps/api/search/indexer.py`:**
- `index_job(job)` -- index a single job into Typesense. Fields: id, title, title_normalized, company_name, company_slug, company_logo_url, company_stage, description (text), department, seniority, employment_type, salary_min, salary_max, location, remote_type, skills, source, is_verified, show_on_platform, status, created_at, company_employee_count
- `remove_job(job_id)` -- remove from index
- `reindex_all_jobs()` -- bulk reindex (admin command)
- `on_job_change(event)` -- Celery task triggered on job create/update/archive. Updates Typesense index. Respects `show_on_platform` and `platform_visibility` settings (per spec Section 21.3).

**`apps/api/search/schema.py`:**
- Typesense collection schema for `jobs` collection:
  - `title`: string, sort
  - `company_name`: string, facet
  - `department`: string, facet
  - `seniority`: string, facet
  - `remote_type`: string, facet
  - `salary_min`: int32, sort
  - `salary_max`: int32
  - `location`: string, facet
  - `skills`: string[], facet
  - `source`: string, facet
  - `is_verified`: bool, facet
  - `company_stage`: string, facet
  - `created_at`: int64, sort (unix timestamp)

**`apps/api/routers/search.py`:**
- `GET /search/jobs` -- full-text search with Typesense. Query params: `q` (search text), `department`, `seniority`, `remote_type`, `salary_min`, `salary_max`, `location`, `company_stage`, `skills`, `source`, `sort_by`, `page`, `per_page`. Returns < 200ms (per spec Section 4.3).
- `GET /search/jobs/ai` -- AI-powered natural language search (per spec Section 4.2): "backend engineer at Series A startups in NYC paying over $150k". Claude parses the intent into structured filters, then Typesense executes.

### 5.3.2 Candidate System

**`apps/api/routers/candidates.py`:**
- `POST /candidates` -- create candidate profile. Can be triggered by: resume upload (AI extracts), LinkedIn OAuth (pull profile), or manual form entry (per spec Section 7.2).
- `GET /candidates/me` -- get current candidate profile
- `PATCH /candidates/me` -- update profile fields
- `POST /candidates/me/resume` -- upload resume (PDF/DOCX). Stored in S3/R2. Triggers AI extraction Celery task.
- `GET /candidates/me/matches` -- get top job matches for this candidate
- `GET /candidates/me/applications` -- get all applications (for tracker)

**`apps/api/services/resume_parser.py`:**
- Celery task: `parse_resume(candidate_id, resume_url)`
- Downloads resume from S3/R2
- Extracts text (PyPDF2 for PDF, python-docx for DOCX)
- Sends text to Claude API with structured extraction prompt
- Claude returns: name, headline, experiences[], education[], skills[], preferences (inferred)
- Updates candidate profile with extracted data
- Sets `profile_completeness` based on filled fields
- Fallback if Claude unavailable: candidate fills in form manually (per spec Section 20.1)

**Database migration:**
- `kova_db/migrations/versions/002_candidates_and_matches.py` -- creates: candidates, candidate_experiences, candidate_education, candidate_skills, matches, job_analytics tables plus all indexes

### 5.3.3 AI Matching Engine

**`apps/api/services/matching.py`:**

Implements the three-step strategy from spec Section 14.2:

- `compute_matches_for_job(job_id)` -- Celery task triggered on new job:
  1. **Coarse filter (SQL)**: query candidates matching job preferences (role type, remote, salary floor). Reduces by ~95%.
  2. **Skill overlap filter (Python)**: compute skill intersection. Require >= 30% overlap. Fuzzy matching: "React" = "React.js" = "ReactJS" (maintain a synonym map). Reduces remaining by ~70%.
  3. **AI scoring (Claude Haiku)**: for top 500 candidates passing filters, call Claude with the 5-factor model (per spec Section 7.2): skills (40%), experience (25%), seniority (15%), logistics (10%), salary (10%). Store score + breakdown in `matches` table.
  - Cache top matches in Redis sorted set: `matches:job:{job_id}` (per spec Section 14.4).

- `compute_matches_for_candidate(candidate_id)` -- Celery task triggered on new candidate / profile update:
  1. Same three steps but reversed: filter jobs matching candidate preferences
  2. AI score top 100 jobs
  3. Cache in Redis: `matches:candidate:{candidate_id}`

- `nightly_recompute()` -- Celery Beat scheduled task: re-score matches older than 7 days where either party updated (per spec Section 14.3).

**`apps/api/services/matching_fallback.py`:**
- SQL-only scoring when Claude is unavailable: skill overlap percentage * weight + experience years delta * weight. Crude but functional (per spec Section 20.1).

### 5.3.4 Aggregated Platform Frontend (apps/web)

**Public Routes:**

`app/page.tsx` -- Homepage (per design system Section 9.1):
- Frosted top nav: logo ("kova" extrabold tracking-tight), [Jobs] [Companies] [Salaries], [Sign in], [Get Started] CTA
- Hero: stat pill above heading ("12,847 jobs from 2,341 startups" in mono font), `text-5xl font-extrabold tracking-tight` heading, subtitle, description
- Search bar: bordered container with Search icon + input + button, `rounded-xl`, subtle shadow
- Filter tags row: bordered pills for top categories (Remote, Engineering, Design, Product, AI, Fintech, Climate)
- Job feed: stacked job cards, 720px max-width centered
- Footer: "Powered by open source" + platform stats

`app/jobs/page.tsx` -- Search results page:
- Persistent search bar at top
- Filter sidebar (desktop) / filter sheet (mobile): department, seniority, remote type, salary range, company stage, skills, source (verified/scraped/all)
- Job card list with infinite scroll
- Sort: relevance, newest, salary high-to-low

`app/jobs/[slug]/page.tsx` -- Job detail (per design system Section 9.2):
- Server-rendered with JSON-LD `JobPosting` structured data
- Header: company logo (large), title, company name (linked), location, salary, remote badge, posted date, match score (if logged in)
- Apply bar: "Apply with Kova" primary button + "Save" secondary. Sticky bottom on mobile.
- Description: rich text (markdown rendered)
- Requirements: bulleted list, matched skills highlighted in indigo (if logged in)
- About company card: description, funding, size, tech stack
- Similar jobs: 3 related cards at bottom
- Open Graph / Twitter card meta tags for sharing (per spec Section 24.1)

`app/companies/page.tsx` -- Company directory:
- Search/filter companies by name, stage, industry, location
- Company cards: logo, name, stage badge, employee count, open role count

`app/companies/[slug]/page.tsx` -- Company profile (per spec Section 24.2):
- Company description, funding, stage, tech stack, employee count, location
- Open roles list
- "Verified" badge if connected board

**Authenticated Routes:**

`app/(auth)/dashboard/page.tsx` -- Candidate dashboard (per design system Section 9.3):
- Greeting: "Good morning, {name}. {N} new matches."
- Application tracker: horizontal scroll kanban (basic version; full kanban in Phase 4). Columns: Applied, In Review, Interview, Offer. Cards: company logo, job title, stage time, match score.
- Top matches: vertical list of match cards with score
- Saved jobs: compact list
- Profile completeness: progress bar + CTA

`app/(auth)/profile/page.tsx` -- Candidate profile editor:
- All fields from spec Section 7.2: name, headline, experience, education, skills, preferences
- Resume upload/manage
- Preference controls: job type, seniority, salary range, locations, remote, company stages, industries (per spec Section 34.4)
- Profile visibility toggle

`app/(auth)/saved/page.tsx` -- Saved jobs list

`app/(auth)/login/page.tsx` -- Candidate login/signup (magic link + OAuth per spec Section 11.3 candidate signup flow)

### 5.3.5 Job Alert Subscriptions

**`apps/api/routers/alerts.py`:**
- `POST /alerts` -- subscribe to search query alerts. Stores filters + frequency (instant/daily/weekly) per spec Section 4.2.
- `GET /alerts` -- list user's active alerts
- `DELETE /alerts/:id` -- unsubscribe

**`apps/api/services/alerts.py`:**
- Celery Beat task: runs daily/weekly aggregation of new jobs matching each alert's filters
- Sends digest email via `packages/email` template

**`packages/email/templates/job-alert.tsx`:**
- "N new jobs matching your alert" with top 5 job cards and "View all" link

### 5.3.6 New UI Components

**`packages/ui/components/search-bar.tsx`:**
- Large search input with icon + button per design system Section 9.1

**`packages/ui/components/filter-bar.tsx`:**
- Horizontal filter pills per design system Section 9.1

**`packages/ui/components/company-card.tsx`:**
- Company card for directory (logo, name, stage, size, role count)

**`packages/ui/components/match-breakdown.tsx`:**
- Visual breakdown of 5-factor match score per spec Section 7.2

**`packages/ui/components/profile-completeness.tsx`:**
- Progress bar with checklist of missing fields

## 5.4 Exit Criteria

- [ ] kova.sh homepage renders with hero, search bar, and job feed populated from the database
- [ ] Search returns results in < 200ms with all filters working (department, seniority, remote, salary range, location, company stage, skills)
- [ ] AI-powered natural language search parses "backend engineer at Series A startups in NYC over $150k" into correct filters and returns relevant results
- [ ] Job detail pages are server-rendered with valid JSON-LD `JobPosting` structured data
- [ ] Company profile pages show description, funding, tech stack, and open roles
- [ ] A candidate can sign up (magic link or OAuth), upload a resume, and see their profile auto-populated by AI extraction within 30 seconds
- [ ] AI match scores appear on job cards for logged-in candidates, with accurate 5-factor breakdowns
- [ ] Match computation completes for a new job (500 candidate scores) within 5 minutes
- [ ] Candidate dashboard shows applications, top matches, saved jobs, and profile completeness
- [ ] Job alert subscriptions send digest emails at configured frequency with relevant new matches
- [ ] Jobs from connected boards appear with "Verified" badge; scraped jobs appear without it
- [ ] Source badges display correctly: Verified (connected), Scraped, Partner per spec Section 4.2

## 5.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Typesense schema changes** as we add new facets/fields | Reindex required, potential downtime | Version the collection name (`jobs_v1`). Create new collection, reindex, then swap alias. Zero-downtime reindexing. |
| **AI matching cost at scale** | Budget overrun if candidate/job volume grows faster than expected | Use Claude Haiku (cheapest model) for scoring. Monitor cost per match batch. Implement the coarse + skill filters aggressively to minimize AI calls. Budget from spec Section 14.5: ~$0.50 per new job, ~$0.10 per new candidate. |
| **Resume parsing accuracy** | Bad extractions degrade match quality | Test against 50+ real resumes across formats. Log extraction confidence scores. Flag low-confidence extractions for manual review. Provide "Edit extracted profile" UI for candidates to correct errors. |
| **Search relevance tuning** | Results feel wrong, users bounce | Set up search analytics from day one (top queries, zero-result queries, search-to-apply conversion per spec Section 12.2 admin analytics). Weekly relevance review during Phase 2. |

---

# 6. Phase 3: Growth Engine (Week 11--14)

## 6.1 What Gets Built

The automated supply-side engine: scrapers discover companies and jobs, AI normalizes data, outreach emails convert founders into board deployers. This is what bootstraps the flywheel before organic growth kicks in.

## 6.2 Dependencies

- Phase 1 complete (companies and jobs tables, board deployment flow)
- Phase 2 complete (Typesense indexing so scraped jobs appear in search)
- Celery workers running (from Phase 0)

## 6.3 Technical Tasks

### 6.3.1 Scraping Engine (apps/scraper)

**`apps/scraper/pyproject.toml`:**
- deps: `scrapy`, `playwright`, `kova-db`, `kova-core`, `celery[redis]`, `beautifulsoup4`, `lxml`

**`apps/scraper/config.py`:**
- Source configuration: per-source settings (frequency, rate limit, proxy config, enabled/disabled)
- Default rate limit: 1 req/sec per domain per spec Section 5.4

**`apps/scraper/sources/__init__.py`:**
- Base scraper class with: rate limiting, robots.txt checking, caching (ETag/Last-Modified), custom User-Agent (`KovaBot/1.0` per spec Section 5.4), retry with exponential backoff, proxy rotation

**`apps/scraper/sources/greenhouse.py`:**
- Scrape Greenhouse public boards: `boards.greenhouse.io/{company}/jobs` returns JSON
- Extract: job title, location, department, description
- Normalize into Job schema (per spec Section 5.2)
- Priority source: structured data, reliable, no JS rendering needed

**`apps/scraper/sources/lever.py`:**
- Scrape Lever public boards: `jobs.lever.co/{company}` returns HTML or `api.lever.co/v0/postings/{company}` returns JSON
- Same normalization pipeline

**`apps/scraper/sources/ashby.py`:**
- Scrape Ashby job boards: `jobs.ashbyhq.com/{company}` or `api.ashbyhq.com/posting-api/job-board/{company}`

**`apps/scraper/sources/careers_page.py`:**
- Generic careers page scraper using Playwright (headless browser for JS-heavy sites)
- Extracts HTML content, sends to Claude for AI extraction (per spec Section 5.3)
- Handles arbitrary career page layouts

**`apps/scraper/sources/crunchbase.py`:**
- Company discovery: newly funded companies (Seed, A, B), founders, funding amounts, industry
- Frequency: daily (per spec Section 5.1)
- Outputs: Company records with founders

**`apps/scraper/sources/yc.py`:**
- Y Combinator directory scraper: batch companies, Demo Day listings
- Frequency: weekly + batch events

**`apps/scraper/sources/producthunt.py`:**
- Newly launched products -> map to company
- Frequency: daily

**`apps/scraper/sources/github_hiring.py`:**
- Trending orgs with "we're hiring" in README
- Frequency: weekly

**`apps/scraper/ai_extraction.py`:**
- `extract_jobs_from_html(html, company_id)` -- Claude API call: given raw HTML of a careers page, extract structured job objects (per spec Section 5.2: title, description, salary, location, remote_type, department, seniority, employment_type, skills)
- `normalize_job_title(title)` -- Claude API call: normalize titles ("Sr. Backend Eng" -> "Senior Backend Engineer")
- `extract_skills_from_description(description)` -- extract skill tags from job descriptions
- `extract_salary_from_text(text)` -- extract salary ranges from unstructured text
- Fallback: if Claude unavailable, store raw HTML and queue for processing when available (per spec Section 20.1)

**`apps/scraper/dedup.py`:**
- `deduplicate_job(job)` -- check for existing job with same company + similar title + similar location (fuzzy matching, Levenshtein distance < 3 per spec Section 16.2)
- If duplicate: merge (keep freshest, update last_seen_at)
- If new: insert

**`apps/scraper/freshness.py`:**
- Celery Beat task: weekly stale check (per spec Section 4.4)
- Re-check scraped URLs: 404 or "position filled" -> mark as closed
- Jobs not re-confirmed in 14 days: lose ranking weight
- Jobs not re-confirmed in 30 days: removed from search index

**`apps/scraper/scheduler.py`:**
- Celery Beat schedule configuration:
  - Company discovery: daily for Crunchbase, weekly for YC, daily for Product Hunt
  - Job scraping: every 6 hours per company (per spec Section 5.2)
  - Stale check: weekly
  - Email discovery: triggered on new company found

**`apps/scraper/email_discovery.py`:**
- Given a company, discover founder emails:
  - Check if company has founder records with emails already
  - Try common patterns: first@domain, first.last@domain, f.last@domain
  - Use Hunter.io or Apollo.io API for verification (per spec Section 5.1)
  - Store verified emails on Founder records

**Database migration:**
- `kova_db/migrations/versions/003_scraping_and_outreach.py` -- creates: founders, scraping_jobs tables. (outreach tables created in same migration since they're closely related)

### 6.3.2 Outreach Automation (apps/outreach)

**`apps/outreach/pyproject.toml`:**
- deps: `kova-db`, `kova-core`, `celery[redis]`

**`apps/outreach/sequences.py`:**
- Sequence state machine per contact (per spec Section 6.1):
  - States: active, paused, replied, converted, unsubscribed, bounced
  - Transitions triggered by: timer (next step delay), reply detected, unsubscribe, bounce
- Built-in sequences from spec Section 6.2:
  - Sequence 1: New Startup (just raised funding) -- 4 emails over 14 days
  - Sequence 2: Growing company (many open roles) -- 3 emails over 10 days
  - Sequence 3: Digest for existing platform companies -- weekly stats

**`apps/outreach/composer.py`:**
- Template engine with merge fields: `{founder_name}`, `{company_name}`, `{funding_stage}`, `{open_role_count}`, `{open_roles_list}`, `{similar_company_example}`, `{candidate_view_count}`, `{top_match_score}` (per spec Section 6.3)
- AI personalization: Claude writes a genuinely personalized opening line using company description + recent news (per spec Section 6.3)
- Fallback: template-only personalization if Claude unavailable (per spec Section 20.1)

**`apps/outreach/sender.py`:**
- Email delivery via Resend or custom SMTP (per spec Section 6.4)
- Multiple sending domains with rotation (per spec Section 6.5)
- Warm-up schedule: start 20/day per domain, ramp over 4 weeks
- Rate limiting: max 100 emails/day per domain (per spec Section 6.5)
- Send during recipient's business hours

**`apps/outreach/tracking.py`:**
- Open tracking (pixel)
- Click tracking (redirect URL)
- Store events in `email_events` table
- Bounce handling: hard bounce -> remove, soft bounce -> retry 2x then pause (per spec Section 6.5)

**`apps/outreach/reply_handler.py`:**
- Inbound email parsing (webhook from email provider)
- AI categorization of replies: interested, not interested, OOO, unsubscribe (per spec Section 6.5)
- Auto-actions: unsubscribe -> mark contact, OOO -> pause sequence, interested -> alert team
- Store in `email_events`

**`apps/outreach/compliance.py`:**
- CAN-SPAM compliance: unsubscribe link in every email (per spec Section 6.5)
- GDPR: business addresses only, opt-out honored within 24h
- Blacklist checking before every send
- Bounce rate monitoring: alert if > 5% on any domain

**Database migration:**
- Uses tables from migration 003: outreach_sequences, outreach_contacts, email_events

### 6.3.3 Admin Dashboard -- Scraper & Outreach Modules

These are the first screens built in `apps/admin/`:

**`apps/admin/app/(dashboard)/scraper/page.tsx`:**
- Source status table: source name, last run time, success rate, error count, green/yellow/red health indicator (per spec Section 12.2 admin scraper management)
- Job queue: pending, running, failed scraping jobs. Retry and pause buttons.
- Stats: companies discovered per source per day chart

**`apps/admin/app/(dashboard)/companies/page.tsx`:**
- Company pipeline kanban: New -> Contacted -> Replied -> Deployed -> Active -> Churned (per spec Section 12.2 admin company management)
- Company detail drawer: profile, founder contacts, outreach history, board status
- Manual add: form to add company + founders
- Bulk actions: enroll in sequence, tag, update status

**`apps/admin/app/(dashboard)/outreach/page.tsx`:**
- Sequence list: name, trigger, status, performance stats (sent, opened, clicked, replied, converted per spec Section 12.2 admin outreach management)
- Sequence builder: multi-step email flow editor
- Campaign analytics charts
- Sending health: domain reputation, bounce rates per domain
- Reply inbox: AI-categorized replies with quick actions

## 6.4 Exit Criteria

- [ ] Scrapers successfully discover companies from at least 3 sources (Greenhouse, Lever, Crunchbase) and store structured company + job data
- [ ] AI extraction correctly normalizes raw careers page HTML into structured job objects with > 80% accuracy on a test set of 50 pages
- [ ] Deduplication correctly merges same jobs from multiple sources (fuzzy matching on title + company + location)
- [ ] Freshness checker marks stale jobs (not re-confirmed in 14 days) and removes expired jobs (30 days)
- [ ] Scraped jobs appear in Typesense search with "Scraped" source badge
- [ ] Outreach sequences send emails on schedule with correct merge field personalization
- [ ] AI-generated opening lines are relevant and not generic (manual review of 20 samples)
- [ ] Email tracking works: opens, clicks, and replies correctly recorded in email_events
- [ ] Reply handler correctly categorizes at least 90% of replies (interested/not interested/OOO/unsubscribe)
- [ ] Bounce handling removes hard bounces and pauses soft bounces automatically
- [ ] Admin dashboard shows scraper health, company pipeline, and outreach analytics
- [ ] When a scraped company deploys a Kova board, claiming flow works: domain match -> auto-claim -> scraped jobs superseded -> outreach paused (per spec Section 22.2)
- [ ] Scraper respects robots.txt and rate limits (1 req/sec per domain)

## 6.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Scraping targets block us** (403/429) | No supply from that source | Proxy rotation from day one. Multiple fallback sources per data type. Prioritize API-based sources (Greenhouse/Lever JSON) over scraping. Graceful degradation: if a source goes down, other sources still work. |
| **AI extraction quality varies by site** | Bad job data in search results | Log extraction confidence. Jobs with quality score < 30 auto-rejected (per spec Section 16.1). Manual review queue for borderline cases. Train extraction prompts iteratively. |
| **Email deliverability issues** | Outreach emails land in spam | Domain warming schedule (4 weeks per spec Section 6.5). Multiple domains. Start with warm introduction emails (not cold-sales language). Monitor deliverability metrics daily in admin dashboard. |
| **Legal risk from scraping** | C&D letters, TOS violations | Respect robots.txt. Use public APIs where available. Opt-out mechanism prominently documented (per spec Section 5.4). Only scrape public business information. Legal review of scraping practices before launch. |
| **Founder email accuracy** | Low conversion if emails bounce | Verify emails before sending (Hunter.io verification step). Start with small batches per company. Track per-source email accuracy and disable unreliable discovery methods. |

---

# 7. Phase 4: Engagement (Week 15--18)

## 7.1 What Gets Built

The features that make users come back: pipeline kanban for employers, messaging/inbox for both sides, activity feeds, and the full notification system. This transforms Kova from a listing site into a daily-use hiring tool.

## 7.2 Dependencies

- Phase 1 complete (applications, companies, jobs exist)
- Phase 2 complete (candidates exist, match scores computed)
- Phase 3 partially complete (scraped jobs populating the platform adds volume; outreach is independent)

## 7.3 Technical Tasks

### 7.3.1 Pipeline Kanban (Employer Side)

**`packages/ui/components/kanban/board.tsx`:**
- Full kanban board using `dnd-kit` (per design system Section 7.8)
- Horizontal scrolling columns with snap
- Column header: stage name (uppercase, xs, tracking-wider per design system) + count badge
- Column background: `bg-muted/30`, company-mode radius (`rounded-lg`)
- Column gap: 8px, card gap: 4px (company mode per design system)
- Empty column: dashed border + "Drag candidates here"

**`packages/ui/components/kanban/column.tsx`:**
- Droppable column with SortableContext from dnd-kit
- Drop indicator: `border-2 border-dashed border-primary/30 rounded-lg`
- "+N more" overflow link when > 10 cards

**`packages/ui/components/kanban/card.tsx`:**
- Company pipeline card per design system Section 7.2: name, match score (mono), headline, skills, time in stage
- Compact: `rounded-md`, padding 10px 12px, hover border-indigo-200 (no shadow)
- Drag overlay: 95% opacity, `shadow-xl`, 1deg rotation
- Unread messages indicator (indigo dot)

**`apps/board/app/(admin)/pipeline/page.tsx`:**
- Full pipeline screen per spec Section 33.1:
  - Top bar: "Pipeline" title, job selector dropdown (switch between jobs), candidate count, filter button, sort dropdown
  - Kanban columns: Applied, Screening, Interview, Offer, Hired (default stages)
  - Custom stages: companies can add/remove/rename/reorder (stored in company settings)
  - Drag-and-drop between columns triggers: `PATCH /applications/:id` (stage change) + activity log entry + candidate notification
  - Bulk actions: select multiple -> advance, reject, email
  - Filters: match score range, time in stage, source, skills, has unread messages
  - Sort per column: match score, newest, time in stage
  - Rejected column: hidden by default, toggle to show
  - Pipeline overview: all-jobs aggregate view

**`apps/board/app/(admin)/pipeline/[applicationId]/page.tsx`:**
- Candidate detail side sheet (per spec Section 33.2):
  - Tabs: Profile, Messages, Activity, Notes, Scorecard, Interview
  - Profile tab: experience, education, skills, match breakdown, resume download, LinkedIn link
  - Quick actions: Advance (dropdown to select target stage), Reject, Message

**`apps/api/routers/applications.py` (additions):**
- `PATCH /applications/:id/stage` -- move to new stage. Validates transition. Creates activity_log entry. Fires notification to candidate. Returns updated application.
- `POST /applications/bulk-action` -- bulk advance/reject/email. Body: `{application_ids: [], action: "advance" | "reject", target_stage?: string, message?: string}`

**`apps/api/routers/stages.py`:**
- `GET /companies/:id/stages` -- get custom stages for company (default if none set)
- `PUT /companies/:id/stages` -- set custom stage order/names

### 7.3.2 Messaging / Inbox

**`apps/api/routers/messages.py`:**
- `POST /applications/:id/messages` -- send message in context of an application. Sender determined from auth (company user or candidate). Body stored in `messages` table. Triggers email delivery to recipient. Creates activity_log entry.
- `GET /applications/:id/messages` -- get message thread for an application. Ordered by created_at ASC. Includes system events (stage changes, applications) as inline events.
- `PATCH /messages/:id/read` -- mark message as read (sets read_at timestamp)
- `GET /inbox` -- get all message threads for current user. Scoped: company users see threads for their company's applications, candidates see threads for their applications. Ordered by latest message. Includes unread count per thread.
- `GET /inbox/unread-count` -- returns total unread count (for badge)

**Email Bridge (per spec Section 33.3):**
- Messages sent from Kova delivered to recipient's email
- Reply-to address: `reply+{thread_id}@mail.kova.sh`
- Inbound email webhook: parse incoming email, match thread_id, create message in DB
- Email message_id stored for threading in email clients

**`packages/ui/components/inbox/thread-list.tsx`:**
- Thread list per design system Section 7.9:
  - Company name (employer inbox) or candidate name (candidate inbox), job title, preview text, unread indicator (indigo dot), timestamp
  - Filters: All, Unread, By Job, By Stage

**`packages/ui/components/inbox/conversation.tsx`:**
- Conversation view per design system Section 7.9:
  - Header: counterpart name + job title + match score + stage badge
  - Message bubbles: outgoing (dark bg, white text, rounded-lg rounded-br-sm) / incoming (card bg, border, rounded-lg rounded-bl-sm)
  - System events as centered pills: `text-[11px] text-muted-foreground bg-muted rounded-full`
  - Compose bar: text input, send button, template picker (employer side)

**`packages/ui/components/inbox/message-bubble.tsx`:**
- Bubble component per design system Section 7.9:
  - Max width 70%, padding `px-3.5 py-2.5`
  - Timestamp: `text-[10px]` inside bubble
  - Read receipt: "Read" text for outgoing messages

**`apps/board/app/(admin)/inbox/page.tsx`:**
- Employer inbox per spec Section 33.3:
  - Split-pane: thread list (320px) + conversation (per design system Section 10.2)
  - Template picker in compose bar
  - Bulk messaging: select multiple threads -> send template

**`apps/web/app/(auth)/inbox/page.tsx`:**
- Candidate inbox per spec Section 34.2:
  - Split-pane at lg+, stacked on mobile (per design system Section 9.4)
  - Filters: All, Unread, Companies, System
  - Mobile: thread list full screen, tap -> conversation with back arrow

### 7.3.3 Activity Feeds

**`apps/api/services/activity.py`:**
- `log_activity(application_id, job_id, company_id, candidate_id, actor_type, actor_id, action, metadata, visibility)` -- create activity_log entry
- Called from all event-generating code: stage changes, messages, applications, matches, notes, interviews
- Visibility field controls who sees what (per spec Section 34.5): company_only, candidate_only, both, internal

**`apps/api/routers/activity.py`:**
- `GET /activity/company/:id` -- company-wide activity feed (per spec Section 33.4). Filtered to `visibility IN (company_only, both)`. Grouped by day. Paginated.
- `GET /activity/candidate/:id` -- candidate activity feed (per spec Section 34.3). Filtered to `visibility IN (candidate_only, both)`. Grouped by day.
- `GET /activity/application/:id` -- per-application timeline
- Query params: `event_type` filter, `since` date filter

**`apps/board/app/(admin)/activity/page.tsx`:**
- Employer activity feed per spec Section 33.4 and design system Section 10.3:
  - Centered feed max-width 640px
  - Chronological, grouped by day
  - Each entry: icon (from Lucide per event type), description, timestamp
  - Filterable by event type

**`apps/web/app/(auth)/activity/page.tsx`:**
- Candidate activity feed per spec Section 34.3:
  - Similar layout, candidate perspective
  - Events: stage changes, messages, matches, profile updates

### 7.3.4 Notification System

**`apps/workers/notifications.py`:**
- Celery task: `process_notification(event_type, user_id, data)`
- Implements the full notification architecture from spec Section 15.2:
  1. Look up user's `notification_preferences` for this `event_type`
  2. For each enabled channel:
     - **in_app**: insert into `notifications` table
     - **email**: enqueue email send. Use correct template from `packages/email`.
     - **push**: send via Web Push API (service worker registration stored on user)
     - **slack**: POST to user's connected Slack webhook
  3. Respect frequency setting: instant (send now), daily_digest (aggregate), weekly_digest (aggregate), off (skip)

**Notification events (per spec Section 15.1):**

Candidate events:
- `new_match` -- email + push + in-app (batched if > 5/hour)
- `application_viewed` -- email + in-app
- `application_stage_changed` -- email + push + in-app
- `application_rejected` -- email + in-app (delayed 24h per spec)
- `interview_invited` -- email + push + in-app
- `weekly_digest` -- email (Monday 9am local)
- `profile_incomplete` -- email + in-app (once, 3 days after signup)

Company events:
- `new_application` -- email + slack + in-app
- `high_match_candidate` -- email + slack + in-app (score > 90 only)
- `weekly_hiring_digest` -- email (Monday 9am)
- `job_milestone` -- email + in-app
- `board_sync_issue` -- email (debounced 1h)
- `interview_completed` -- email + slack + in-app

**`apps/api/routers/notifications.py`:**
- `GET /notifications` -- list notifications for current user. Filters: unread, type. Paginated.
- `PATCH /notifications/:id/read` -- mark as read
- `POST /notifications/read-all` -- mark all as read
- `GET /notifications/preferences` -- get notification preferences
- `PUT /notifications/preferences` -- update notification preferences

**`packages/email/templates/` (additions):**
- `new-match.tsx` -- job card with match score, company logo, "Apply" button per spec Section 15.3
- `application-update.tsx` -- status badge + next steps per spec Section 15.3
- `weekly-digest-candidate.tsx` -- summary stats + top 5 matches + application updates per spec Section 15.3
- `new-candidate.tsx` -- candidate summary card (name, headline, match score, skills, "Review" button) per spec Section 15.3
- `weekly-digest-company.tsx` -- applications this week, top candidates, job performance stats per spec Section 15.3

**Push notifications:**
- Service worker registration in `apps/web` and `apps/board`
- Web Push API integration (VAPID keys in env config)
- Permission requested after second visit (per spec Section 15.4)

**`apps/api/routers/notes.py`:**
- `POST /applications/:id/notes` -- add internal note (company only, not visible to candidate per spec Section 33.2)
- `GET /applications/:id/notes` -- list notes for application
- `PATCH /notes/:id` -- edit note
- `DELETE /notes/:id` -- delete note
- `PATCH /notes/:id/pin` -- pin/unpin note

**Database migration:**
- `kova_db/migrations/versions/004_engagement.py` -- creates: messages, activity_log, notes, notifications, notification_preferences tables with all indexes per spec Section 10.2

### 7.3.5 Candidate Application Tracker (Enhanced)

Upgrade the basic tracker from Phase 2 to full kanban:

**`apps/web/app/(auth)/applications/page.tsx`:**
- Full application tracker kanban per spec Section 34.1:
  - Columns: Applied, In Review, Interview, Offer (read-only -- candidates cannot drag between columns, updates come from company-side stage changes)
  - Cards: company logo, job title, stage time, match score
  - Manual add: candidates add external applications (applied directly on company site)
  - Stale highlight: applications with no movement > 2 weeks
  - Personal notes per application
  - Archive: move old applications out of view
  - Rejected column: collapsed by default

## 7.4 Exit Criteria

- [ ] Employer pipeline kanban works: drag-and-drop moves candidates between stages, triggers activity log entry and candidate notification
- [ ] Custom stages: companies can add/remove/rename/reorder stages
- [ ] Bulk actions work: select multiple candidates, advance/reject/email in batch
- [ ] Employer inbox shows all message threads with unread indicators, sorted by latest message
- [ ] Messages sent from employer inbox are delivered to candidate's email
- [ ] Candidate replies via email (to reply+{id}@mail.kova.sh) appear in the inbox thread
- [ ] Candidate inbox shows messages from companies and system notifications
- [ ] Activity feeds show chronological events grouped by day, filterable by event type
- [ ] Employer activity feed shows: applications, stage changes, messages, AI matches, milestones
- [ ] Candidate activity feed shows: stage changes, messages, matches, profile updates (but NOT: resume views, internal notes per spec Section 34.3)
- [ ] Notification preferences work: users can toggle channels per event type and set frequency
- [ ] Email notifications use correct templates with company logos, match scores, and action buttons
- [ ] Push notifications work on supported browsers (Chrome, Firefox, Edge)
- [ ] Candidate tracker kanban reflects real-time stage changes from companies
- [ ] Internal notes on candidates are visible only to company team members, never to candidates

## 7.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Email bridge complexity** (inbound email parsing, threading) | Messages lost, threading broken | Use a proven inbound email service (Resend, SendGrid, or Mailgun inbound routing). Test with multiple email clients (Gmail, Outlook, Apple Mail). Unique reply-to addresses per thread guarantee correct routing. |
| **Notification spam** | Users turn off all notifications, reducing engagement | Implement batching (> 5 matches/hour -> single digest per spec Section 15.1). Respect frequency settings. Default to sensible frequencies. "Mute for 24h" quick action on notifications. |
| **Kanban performance with many candidates** | Slow drag-and-drop, janky animations | Virtualize columns: only render visible cards. Paginate: show top 10 per column with "+N more" link. Use React.memo aggressively on card components. Test with 100+ candidates per column. |
| **dnd-kit complexity** | Drag-and-drop bugs, especially on mobile | Build kanban component in packages/ui with comprehensive tests. Test on iOS Safari and Android Chrome specifically. Provide non-drag alternatives (dropdown to move between stages). |

---

# 8. Phase 5: Intelligence (Week 19--22)

## 8.1 What Gets Built

AI-powered screening and interviews, comprehensive analytics dashboards, and the full internal admin dashboard. This is where Kova becomes meaningfully smarter than a basic job board.

## 8.2 Dependencies

- Phase 2 complete (candidates, profiles, match engine)
- Phase 4 complete (pipeline, messaging, activity feeds for interview flow)
- S3/R2 configured (for video storage)

## 8.3 Technical Tasks

### 8.3.1 AI Pre-Screen Reports

**`apps/api/services/ai_screening.py`:**
- Celery task: `generate_prescreen_report(application_id)`
- Triggered automatically when application reaches "Screening" stage (or configurable trigger)
- Inputs: candidate profile (experience, skills, education), job description, job requirements
- Claude API call (Sonnet for depth): generate structured report per spec Section 7.3:
  - Strengths (3-5 bullet points)
  - Gaps / areas of concern
  - Suggested interview topics and questions (tailored to this candidate x job pairing)
  - Overall recommendation: Strong Yes / Yes / Maybe / No
  - Confidence level (based on profile completeness)
- Store report in `applications.ai_report` (JSONB field, added via migration)
- Notify company: "AI screening complete for {candidate} -- Recommended: {recommendation}"

**`apps/board/app/(admin)/pipeline/[applicationId]/scorecard/page.tsx`:**
- Scorecard tab in candidate detail:
  - AI pre-screen report display: strengths, gaps, suggested questions, recommendation badge
  - Human scorecard: structured rating per competency (added by interviewer), overall rating, notes
  - Combined view: AI assessment + human assessment side by side

### 8.3.2 Async Video Interviews

**`apps/api/routers/interviews.py`:**
- `POST /interviews` -- create async video interview for an application. Body: `{application_id, questions: [{text, rubric?, time_limit?}]}`. Max 5 questions, max 2min per answer per spec Section 19.1.
- `GET /interviews/:id` -- get interview status, questions, responses, AI report
- `PATCH /interviews/:id` -- update interview (candidate submits responses)
- `POST /interviews/:id/responses/:index` -- upload video response for question index (tus.io resumable upload per spec Section 19.2)

**`apps/api/services/video_processing.py`:**
- Celery task: `process_interview_video(interview_id, question_index)`
- Pipeline per spec Section 19.3:
  1. Transcode to MP4 (H.264) if needed (ffmpeg)
  2. Generate thumbnail (first frame)
  3. Extract audio track
  4. Send audio to Deepgram API for transcription
  5. Store transcript in interview responses
  6. Send transcript + question + rubric to Claude for analysis: summarize answer (2-3 sentences), score against rubric, extract key talking points, flag concerns
  7. When all questions processed: update interview status to "completed"
  8. Notify company: "Interview completed for {candidate}"

**Video Recording UI (candidate side):**
- `apps/web/app/(auth)/interviews/[id]/page.tsx`:
  - Full-screen recording view per spec Section 19.1
  - Question displayed at top with timer countdown
  - Browser MediaRecorder API (WebM/VP9 or MP4/H.264)
  - Preview before submit, re-record allowed (max 2 retries)
  - Chunked upload via tus.io protocol (resumable)
  - Fallback: if MediaRecorder not supported, offer written response option

**Video Playback UI (employer side):**
- `apps/board/app/(admin)/pipeline/[applicationId]/interview/page.tsx`:
  - Interview tab in candidate detail
  - Video player for each question's response
  - Transcript displayed alongside video
  - AI analysis: summary, score, talking points, concerns
  - Signed URLs for video access (1-hour expiry per spec Section 19.2)

**Storage:**
- Videos stored in S3/R2: `/interviews/{interview_id}/{question_index}.webm`
- Retention: 90 days after interview completion, then hard delete per spec Section 19.2
- Access control: signed URLs, scoped to candidate (own video) and company (their job)

**Database migration:**
- `kova_db/migrations/versions/005_intelligence.py` -- creates: interviews table (if not already), webhook_subscriptions, audit_log. Adds `ai_report` JSONB column to applications table.

### 8.3.3 Analytics Dashboards

**`apps/api/routers/analytics.py`:**
- `GET /analytics/jobs/:id` -- per-job analytics: views, clicks, applies by date and source. Conversion funnel: viewed -> clicked -> applied.
- `GET /analytics/board` -- board-level analytics: aggregate stats across all jobs. Top performing jobs. Source breakdown (direct vs. platform).
- `GET /analytics/company/:id/pipeline` -- pipeline analytics: candidates per stage, time-in-stage averages, conversion rates between stages, source quality (which sources produce hires)
- `GET /analytics/company/:id/hiring` -- hiring velocity: time-to-fill per role, offer acceptance rate, interview-to-offer ratio
- `GET /analytics/platform` -- platform-wide analytics (admin only): total jobs, companies, candidates, boards, applications. Growth trends. Funnel: discovered -> contacted -> deployed -> active.

**`apps/board/app/(admin)/analytics/page.tsx`:**
- Company analytics dashboard:
  - Job performance: views, applies, conversion per job (Recharts bar/line charts per design system Section 1.3)
  - Pipeline health: candidates per stage, time-in-stage, stage conversion rates
  - Source breakdown: direct applications vs. Kova platform applications
  - Hiring velocity: time-to-fill trend, offers extended vs. accepted
  - Date range selector: 7d, 30d, 90d, custom

**`apps/cloud/app/(dashboard)/analytics/page.tsx`:**
- Same analytics available in cloud dashboard (synced data)

**Analytics data collection:**
- `apps/api/middleware/analytics.py` -- middleware tracking job views (increment `job_analytics.views`) and clicks (increment `job_analytics.clicks`)
- Application submissions increment `job_analytics.applies`
- Daily aggregation Celery task: roll up hourly counters into daily `job_analytics` rows

### 8.3.4 Admin Dashboard (apps/admin) -- Full Build

Complete the admin dashboard with all modules from spec Section 12:

**`apps/admin/app/(dashboard)/layout.tsx`:**
- Admin sidebar: Dashboard, Scrapers, Companies, Outreach, Jobs (Moderation), Analytics, Users, Settings

**`apps/admin/app/(dashboard)/page.tsx`:**
- Platform metrics per spec Section 12.1: jobs, companies, candidates, boards, applications (real-time counts)
- Today's stats: new companies, new jobs, new candidates, boards deployed, applications
- Conversion funnel: Discovered -> Contacted -> Replied -> Deployed -> Active

**`apps/admin/app/(dashboard)/moderation/page.tsx`:**
- Job moderation queue per spec Section 12.2:
  - Jobs flagged by AI (quality score < 60): spam, duplicate, low quality, suspicious
  - Quality score breakdown per spec Section 16.1
  - Actions: approve, reject, merge duplicates, flag for re-scrape
  - Rules engine config: auto-reject threshold, auto-approve threshold

**`apps/admin/app/(dashboard)/analytics/page.tsx`:**
- Platform analytics per spec Section 12.2:
  - Growth dashboard: daily/weekly/monthly charts for all key metrics
  - Full funnel: job posted -> viewed -> applied -> interview -> hired
  - Search analytics: top queries, zero-result queries, search-to-apply conversion
  - Candidate analytics: signup sources, profile completion rates, activity patterns
  - System health: API latency P50/P95/P99, error rates, queue depths, scraper throughput

**`apps/admin/app/(dashboard)/users/page.tsx`:**
- User management: list all users, search, filter by role
- User detail: profile, workspaces, activity, permissions
- Impersonate (for support)

### 8.3.5 Webhook System

**`apps/api/routers/webhooks.py`:**
- `POST /webhooks` -- subscribe to events per spec Section 9.2: job.created, job.updated, job.archived, application.created, application.updated, application.stage_changed, candidate.created, candidate.matched, interview.completed, interview.scored, board.connected, board.disconnected
- `GET /webhooks` -- list subscriptions
- `DELETE /webhooks/:id` -- unsubscribe
- `POST /webhooks/test` -- send test event to a subscription

**`apps/workers/webhooks.py`:**
- Celery task: `fire_webhook(subscription_id, event_type, payload)`
- Sign payload with subscription secret (HMAC-SHA256)
- Retry 3x with exponential backoff on failure
- Disable subscription after 10 consecutive failures
- Payload format per spec Section 9.2: `{event, timestamp, data}`

### 8.3.6 Slack Integration

**`apps/api/routers/integrations/slack.py`:**
- `GET /integrations/slack/authorize` -- redirect to Slack OAuth
- `GET /integrations/slack/callback` -- handle OAuth, store webhook URL
- `POST /integrations/slack/configure` -- choose channel for notifications
- `DELETE /integrations/slack/disconnect` -- remove integration

**`apps/workers/slack.py`:**
- Send rich Slack messages with candidate info and action buttons per spec Section 15.5
- Slack interactive actions (Advance / Pass buttons) call back to API to update application stage

## 8.4 Exit Criteria

- [ ] AI pre-screen reports generate automatically when applications reach Screening stage
- [ ] Reports contain relevant strengths, gaps, and tailored interview questions
- [ ] Recommendation accuracy: spot-check 20 reports, > 80% have sensible recommendations
- [ ] Async video interviews work end-to-end: company creates questions -> candidate records and uploads -> video processed -> AI analysis generated -> company reviews
- [ ] Video recording works on Chrome, Firefox, Safari (desktop and mobile)
- [ ] Transcription accuracy > 90% on clear speech
- [ ] Video processing pipeline completes within 5 minutes per interview (5 questions)
- [ ] Analytics dashboards show accurate data for: job views/applies/conversions, pipeline health, hiring velocity
- [ ] Admin dashboard shows platform-wide metrics, scraper health, moderation queue, and system health
- [ ] Job moderation queue correctly flags low-quality jobs (quality score < 60) and auto-approves high-quality ones (> 80 + connected source)
- [ ] Webhook subscriptions fire events correctly with signed payloads
- [ ] Slack integration delivers rich candidate cards with working Advance/Pass action buttons

## 8.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Video processing pipeline reliability** | Interviews stuck in "processing" state | Each step is idempotent and retryable. Dead letter queue for failures. Admin dashboard shows processing queue status. Alert on stuck interviews (> 30 min). Manual re-process button. |
| **Transcription cost** | Budget overrun at scale | Deepgram is ~$0.10 per 10 minutes (per spec Section 19.4). Monitor costs. Batch transcriptions during off-peak. At extreme scale, evaluate open-source alternatives (Whisper). |
| **AI screening bias** | Biased recommendations | No name, photo, or demographic data in screening prompts (per spec Section 7.4). Regular bias audits on recommendation distributions. Human always makes final decision -- AI is advisory only. |
| **Analytics accuracy** | Misleading data leads to wrong decisions | Use database-level counters (not client-side tracking) for views/applies. Deduplicate views by user session. Cross-check daily aggregation against raw event counts. Automated anomaly detection for suspicious spikes. |

---

# 9. Phase 6: Polish & Launch (Week 23--26)

## 9.1 What Gets Built

Dark mode, mobile PWA, SEO optimization, performance tuning, accessibility audit, and the beta launch program. Everything built so far gets polished to production quality.

## 9.2 Dependencies

- All previous phases functionally complete
- All UI components in packages/ui must be built before dark mode pass

## 9.3 Technical Tasks

### 9.3.1 Dark Mode

**`packages/ui/styles/dark.css`:**
- Implement all dark mode tokens from design system Section 12.2
- Applied via `.dark` class on `<html>` (per design system Section 12.1)

**`packages/ui/lib/use-dark-mode.ts`:**
- Hook: reads from localStorage, checks `prefers-color-scheme` media query
- Toggles `.dark` class on `<html>`
- Check on page load before paint (prevent flash per design system Section 12.1)
- Stores preference in localStorage

**Dark mode pass across all components:**
- Every component in `packages/ui/` tested in both light and dark mode
- Specific attention to per design system Section 12.3:
  - Match score badges: `bg-primary-900 text-primary-300` in dark
  - Borders lighten for visibility
  - Shadows change to subtle glow or removed
  - Frosted glass nav works in both modes
  - Company logos displayed as-is (no filter)

**Dark mode toggle:**
- Settings page (persistent)
- Quick access in nav dropdown per design system Section 12.1
- Applied in all four apps (web, board, cloud, admin)

### 9.3.2 Mobile PWA

**`apps/web/public/manifest.json`:**
- PWA manifest: name, short_name, icons, start_url, display: standalone, theme_color, background_color
- Per spec Section 26.2: installable, push notifications, offline support

**`apps/web/public/sw.js`:**
- Service worker: cache recent search results, job detail pages, static assets
- Offline: show cached results with "You're offline" banner
- Push notification handling: display native notification, click -> navigate to action_url

**Mobile-specific refinements per design system Section 13:**
- Candidate bottom tab bar: `app/components/bottom-tabs.tsx` per design system Section 8.2: [Search] [Applications] [Inbox] [Matches] [Profile], icons + labels, active/inactive states, unread badge on Inbox
- Touch targets: minimum 44x44px per design system Section 13.2
- Swipe actions (per design system Section 13.3):
  - Job feed: swipe right = save, swipe left = dismiss
  - Pipeline: swipe right = advance, swipe left = reject
- Bottom sheets: all modals become bottom sheets on mobile per design system Section 7.5
- Full-screen search overlay on mobile per design system Section 13.3
- Pull-to-refresh on job feed and inbox per design system Section 13.3
- Sticky apply button on job detail per design system Section 13.3

### 9.3.3 SEO Optimization

**`apps/web/` SEO improvements:**

- `app/sitemap.xml/route.ts` -- dynamic sitemap with all active jobs and company pages (per spec Section 24.1). Updated daily. Paginated sitemaps if > 50k URLs.
- `app/robots.txt/route.ts` -- allow all crawling, reference sitemap
- Every job page: valid `JobPosting` JSON-LD with title, description, salary, location, datePosted, validThrough, employmentType, hiringOrganization (per spec Section 24.4)
- Every company page: `Organization` JSON-LD
- Open Graph + Twitter Card meta tags on all pages (per spec Section 24.1)
- URL structure: `/jobs/{slugified-title}-at-{company}-{short-id}` (per spec Section 24.1)
- Title tags: `{Title} at {Company} | Kova` (per spec Section 24.1)
- Meta descriptions: AI-generated summaries, 155 chars, includes salary + location
- Programmatic landing pages per spec Section 24.3:
  - `app/remote-engineering-jobs/page.tsx`
  - `app/startup-jobs-nyc/page.tsx`
  - `app/series-a-startup-jobs/page.tsx`
  - `app/backend-engineer-jobs/page.tsx`
  - `app/jobs-at-yc-startups/page.tsx`
  - Each with unique intro text + filtered results + salary insights
  - Auto-generated from popular search queries and categories

**`apps/board/` SEO improvements:**
- Same JSON-LD structured data on all job pages
- Sitemap at `careers.{company}.com/sitemap.xml` (per spec Section 24.5)
- Canonical URLs on board job pages (self-referencing per spec Section 24.1)

### 9.3.4 Performance Optimization

Target metrics from design system Section 13.4:
- First Contentful Paint: < 1.5s on 3G
- Largest Contentful Paint: < 2.5s on 3G
- Time to Interactive: < 3.5s on 3G
- Cumulative Layout Shift: < 0.1
- Lighthouse Performance: > 90
- Initial JS bundle: < 150KB gzipped

**Specific optimizations:**
- `next.config.js` optimizations: image optimization (next/image), font optimization (next/font), lazy loading for below-fold content
- Code splitting: route-based splitting (automatic with Next.js), dynamic imports for heavy components (kanban, charts, video player, rich text editor)
- Search result caching: Redis cache for popular search queries (TTL 5min)
- API response caching: Redis cache for company profiles, job details (TTL 1min)
- Database query optimization: EXPLAIN ANALYZE on all slow queries, add missing indexes, use connection pooling (PgBouncer or managed pooling)
- Typesense query optimization: tune relevance weights, use caching
- Image optimization: company logos resized and cached via CDN, WebP format
- CSS optimization: Tailwind purging (automatic), critical CSS inlining
- Bundle analysis: `@next/bundle-analyzer` to identify and eliminate large dependencies

**Load testing:**
- k6 scripts: API handles 1000 req/s, search handles 500 concurrent queries per spec Section 28.2
- Profile and fix bottlenecks

### 9.3.5 Accessibility Audit

Per spec Section 27:

**Automated testing:**
- axe-core integration in Playwright E2E tests per spec Section 27.3
- Every public page tested for WCAG 2.1 AA compliance
- CI check: PR fails if new accessibility violations introduced

**Manual testing:**
- Screen reader testing with VoiceOver (macOS/iOS) and NVDA (Windows)
- Keyboard navigation audit: all interactive elements reachable, visible focus indicators, logical tab order, skip-to-content links per spec Section 27.2
- Color contrast verification: minimum 4.5:1 for normal text, 3:1 for large text
- `prefers-reduced-motion` check: all animations disabled when set per spec Section 27.2

**Specific fixes:**
- Job cards: meaningful `aria-label` per spec Section 27.2: "Senior Backend Engineer at Acme, Remote, $150k-$200k, 94% match"
- Search results announced via `aria-live`: "12 results found for backend engineer"
- All form fields have associated labels and error descriptions via `aria-describedby`
- Text scales correctly at 200% zoom, no horizontal scrolling

### 9.3.6 Comprehensive Testing Pass

Complete the testing pyramid per spec Section 28:

**E2E tests (Playwright):**
- Candidate flow: search -> view job -> apply -> view tracker
- Company flow: deploy board -> create job -> view pipeline -> advance candidate
- Company flow: sign up on cloud -> generate license key -> connect board
- Admin flow: review moderation queue -> approve/reject jobs
- Cross-flow: company sends message -> candidate receives in inbox -> candidate replies -> company sees reply
- Video interview flow: company creates interview -> candidate records -> processing completes -> company reviews

**Integration tests (pytest + TestClient):**
- Every API endpoint tested against real Postgres
- Auth: all roles, all permission boundaries
- Sync protocol: all scenarios from spec Section 13 (push, pull, conflict resolution, offline recovery)
- Rate limiting: verify correct limits per consumer type

**Visual regression (Playwright screenshots):**
- Key screens captured and diffed against baselines
- Homepage, search results, job detail, candidate dashboard, company pipeline, inbox

### 9.3.7 CLI and SDKs

**`packages/cli/`:**
- `@kova/cli` npm package per spec Section 9.3
- Commands: `kova login`, `kova jobs list`, `kova jobs create`, `kova candidates list`, `kova board init`, `kova board deploy`, `kova board status`, `kova analytics dashboard`
- Human-readable output by default, `--json` for machines
- Tab completion for bash/zsh/fish

**`packages/sdk-typescript/`:**
- Auto-generated from OpenAPI spec at `localhost:4000/openapi.json` per spec Section 9.5
- `@kova/sdk` npm package
- Full TypeScript types, auto-paginating iterators, webhook verification helper

**`pypackages/sdk-python/`:**
- Auto-generated from OpenAPI spec per spec Section 9.4
- `kova` PyPI package
- Pydantic models, async support, typed exceptions

**Generation pipeline:**
- `pnpm generate:sdk` reads OpenAPI spec, generates both SDKs per spec Section 29.5
- SDKs tested against the running API

### 9.3.8 Job Sharing and Referral Mechanics

Per spec Section 25:

**Job sharing:**
- Share buttons on every job card and job detail: copy link, Twitter/X, LinkedIn, WhatsApp/Telegram, email per spec Section 25.1
- Tracked referral links: `?ref=share_{id}` -- track clicks, applies, attribution

**"Powered by Kova" link:**
- Footer link on all board deployments: `<a href="https://kova.sh?ref=board_{board_id}">Powered by Kova</a>` per spec Section 25.3
- Track traffic from board referrals

**Candidate referrals:**
- Refer a friend page: enter friend's email or share personal referral link per spec Section 25.2
- `?ref=cand_{candidate_id}` tracking

### 9.3.9 Beta Launch Program

**Beta infrastructure:**
- Feature flags system: environment variable-based for now (`FEATURE_AI_INTERVIEWS=true`)
- Error monitoring: Sentry integration in all apps per spec Section 20.6
- Performance monitoring: API latency tracking (P50/P95/P99)
- Logging: structured JSON logs, forwarded to log aggregation service

**Beta onboarding:**
- Select 20-30 companies for closed beta (from outreach pipeline or manual selection)
- Each company gets: personalized onboarding, direct Slack channel for feedback, priority bug fixes
- Candidate beta: open registration on kova.sh with "Beta" badge

**Documentation:**
- API docs: auto-generated Swagger at `/docs` (FastAPI built-in)
- Board deployment guide: GitHub README with "Deploy to Vercel" button, Docker instructions, configuration reference
- SDK quickstart guides: getting started pages in each SDK's README

## 9.4 Exit Criteria

- [ ] Dark mode works across all four apps with correct token overrides; no visual glitches
- [ ] Dark mode toggle persists across sessions (localStorage) and respects OS preference
- [ ] PWA installable on iOS Safari and Android Chrome; push notifications work; offline shows cached content
- [ ] Mobile bottom tab bar, swipe actions, bottom sheets, and pull-to-refresh all work on real devices
- [ ] All job and company pages pass Google Rich Results test (valid JobPosting/Organization structured data)
- [ ] Programmatic SEO landing pages render with unique content and filtered results
- [ ] Sitemap includes all active pages, is parseable by Google Search Console
- [ ] Lighthouse Performance score > 90 on homepage, search results, and job detail pages
- [ ] Initial JS bundle < 150KB gzipped
- [ ] API handles 1000 req/s without errors under load test
- [ ] Search handles 500 concurrent queries with P95 < 200ms
- [ ] All public pages pass WCAG 2.1 AA automated checks (axe-core)
- [ ] Manual keyboard and screen reader testing completed with no critical issues
- [ ] All E2E test flows pass: candidate apply, company pipeline, board-cloud sync, messaging, interviews
- [ ] CLI works for core commands: login, jobs list, board init, board status
- [ ] TypeScript and Python SDKs generated from OpenAPI, tested against running API
- [ ] 10+ beta companies deployed with boards connected and receiving applications
- [ ] No P0 bugs in production; P1 bugs tracked with resolution timeline
- [ ] Error rate < 0.1% in production API
- [ ] All critical alerts (spec Section 20.6) routed to Slack with correct thresholds

## 9.5 Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Dark mode reveals component inconsistencies** | Ugly dark mode, extra rework | Do a dark-mode audit of every component midway through Phase 4 (not just Phase 6). Fix issues incrementally rather than all at end. |
| **Performance targets hard to hit** | Slow site, bad Lighthouse scores | Profile early (Phase 2+). Address largest bundle contributors immediately. Use Next.js built-in optimizations (image, font, code splitting). Do not add heavy dependencies without bundle impact analysis. |
| **SEO changes take weeks to index** | No organic traffic at launch | Submit sitemaps to Google Search Console as soon as pages exist (Phase 2). Build programmatic pages early. Structured data validation throughout development. |
| **Beta users find critical bugs** | Bad first impression | Run thorough QA internally before beta invites. Have a fast bug fix pipeline (same-day for P0, 48h for P1). Dedicated Slack channel for beta feedback with fast response times. |
| **Scope creep in polish phase** | Phase 6 never ends | Hard cutoff: beta launch happens on Week 26 regardless. Features not ready move to post-launch backlog. "Polish" means fixing existing features, not adding new ones. |

---

# 10. Cross-Cutting Concerns

These are not tied to a single phase but apply throughout development.

## 10.1 Security

| Concern | Implementation | When |
|---------|---------------|------|
| **SQL injection** | SQLAlchemy parameterized queries (never raw SQL) | Phase 0+ |
| **XSS** | React's default escaping + CSP headers | Phase 0+ |
| **CSRF** | SameSite cookies + CSRF token for state-changing requests | Phase 0 |
| **API key storage** | Only store hashes (bcrypt). Display prefix only in UI. | Phase 0 |
| **Password storage** | bcrypt via passlib. Optional (magic link primary). | Phase 0 |
| **Session management** | Signed JWTs, short expiry (15min), refresh rotation per spec Section 11.5 | Phase 0 |
| **File upload validation** | Validate MIME type, max file size (10MB resume, 50MB video), virus scan | Phase 1 (resume), Phase 5 (video) |
| **Rate limiting** | Redis sliding window per spec Section 30.2 | Phase 0 |
| **Input validation** | Pydantic v2 on all API inputs, Zod on all frontend forms | Phase 0+ |
| **Secrets management** | Environment variables only. Never in code. .env excluded from git. | Phase 0 |
| **HTTPS** | Enforced everywhere. HSTS headers. | Phase 0 |
| **Dependency scanning** | Dependabot (GitHub) for both npm and pip | Phase 0 |

## 10.2 Monitoring and Observability

| Tool | Purpose | When |
|------|---------|------|
| **Sentry** | Error tracking (both frontend and backend) | Phase 0 |
| **OpenTelemetry** | Distributed tracing, metrics (per spec Section 10.3) | Phase 1 |
| **Celery Flower** | Task queue monitoring dashboard | Phase 1 |
| **Custom health endpoint** | `/health` returns status of all dependencies | Phase 0 |
| **Structured logging** | JSON logs with request_id, user_id, trace_id | Phase 0 |
| **Uptime monitoring** | External monitoring for all public endpoints | Phase 6 (beta) |

## 10.3 Data Privacy (GDPR)

Per spec Section 17:

| Requirement | Implementation | Phase |
|-------------|---------------|-------|
| **Consent at signup** | Explicit consent checkbox with link to privacy policy | Phase 2 |
| **Data export (DSAR)** | `GET /candidates/me/export` returns all personal data as JSON | Phase 2 |
| **Account deletion** | `DELETE /candidates/me` removes profile, resume, applications, matches, notifications | Phase 2 |
| **Cookie policy** | Essential cookies only (session, CSRF). No third-party trackers. Plausible for analytics. | Phase 0 |
| **Data retention** | Automated cleanup: inactive profiles (12 months), old applications (24 months), scraped jobs (90 days stale) per spec Section 17.3 | Phase 6 |
| **Candidate data visibility** | Companies only see candidates who applied to their jobs per spec Section 17.2. Never: other companies applied to, salary expectations (unless shared), application history elsewhere. | Phase 2 |

## 10.4 Internationalization Readiness

Per spec Section 32:

| Task | When |
|------|------|
| All UI strings in locale files (`locales/en.json`) not hardcoded | Phase 0+ (discipline from day one) |
| `next-intl` configured in all Next.js apps | Phase 0 |
| URL structure supports locale prefix (`/en/jobs/...`) | Phase 6 |
| Email templates support language selection | Phase 6 |
| Actual translation to other languages | Post-launch |

## 10.5 Git and Deployment Strategy

| Concern | Approach |
|---------|----------|
| **Branching** | trunk-based development. Short-lived feature branches. PRs to `main`. |
| **Commits** | Conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `test:` |
| **CI** | Every PR: lint, typecheck, unit test, integration test, build. Every merge to main: E2E + deploy staging. |
| **Backend deploy** | GitHub Actions: build Docker image -> push to ghcr.io -> SSH into Hetzner VPS -> `docker compose -f docker-compose.production.yml pull && up -d` -> run migrations -> health check. |
| **Frontend deploy** | Vercel auto-deploys apps/web, apps/cloud, apps/admin on push to main. Preview deploys on PRs. |
| **Staging** | Automatic deploy on merge to main. Separate staging database and services on Hetzner VPS. |
| **Production** | Manual promotion from staging with approval. Same Hetzner VPS workflow targeting production compose file. |
| **Database migrations** | Run via `docker compose exec kova-api alembic upgrade head` after deploy (per spec Section 31). Forward-only, backward-compatible. |
| **Feature flags** | Environment variable-based. `FEATURE_{NAME}=true/false`. |
| **Rollback** | Revert the merge commit. Database migrations are backward-compatible so old code still works. |

---

# 11. Milestone Summary

| Week | Phase | Key Milestone | Demo-able |
|------|-------|---------------|-----------|
| 2 | 0 | Monorepo running. DB schema deployed. Auth working. All 4 apps render placeholder pages. | Developer can clone, run `./dev.sh`, see all apps |
| 4 | 1 | API CRUD for jobs, companies, applications. Board public page renders jobs. | Visit board, see job listings |
| 6 | 1 | Board admin panel complete. Cloud signup + license key flow working. Board-cloud sync operational. | Company deploys board, creates job, it appears in cloud |
| 8 | 2 | Typesense search working. Aggregated platform homepage with job search. | Search "backend engineer remote" on kova.sh, get results in < 200ms |
| 10 | 2 | Candidate profiles, resume parsing, AI matching. Candidate dashboard with matches. | Upload resume, see match scores on job cards |
| 12 | 3 | Scrapers running for 3+ sources. Scraped jobs appearing in search. | Search shows mix of verified (board) and scraped jobs |
| 14 | 3 | Outreach sequences sending. Admin dashboard for scraper/outreach management. | Admin sees company pipeline, outreach analytics |
| 16 | 4 | Pipeline kanban with drag-and-drop. Messaging/inbox for both sides. | Drag candidate to Interview stage, candidate gets notification |
| 18 | 4 | Full notification system. Activity feeds. Candidate tracker kanban. | Candidate sees real-time stage updates, weekly digest emails |
| 20 | 5 | AI screening reports. Async video interviews end-to-end. | Company sees AI report with recommendation, plays interview video |
| 22 | 5 | Analytics dashboards. Full admin dashboard. Webhook system. | Company views hiring analytics, admin sees platform metrics |
| 24 | 6 | Dark mode. PWA. SEO. Performance optimized. | Dark mode toggle works, Lighthouse > 90, PWA installable |
| 26 | 6 | Beta launch. CLI + SDKs. 10+ companies onboarded. | Full platform live with real users and data |

**Total effort estimate:**
- 26 weeks of focused execution
- Team: 2-3 full-stack engineers minimum (1 Python-heavy, 1 React-heavy, 1 generalist)
- External services budget: ~$500/month during development (Claude API, Deepgram, email sending, hosting)
- Production budget at scale: ~$3,000-5,000/month (dominated by AI matching costs per spec Section 14.5)
