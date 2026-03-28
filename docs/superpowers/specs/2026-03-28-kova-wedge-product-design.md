# Kova — Wedge Product Design Spec

## Document Version: 1.0 | Date: 2026-03-28

---

# Table of Contents

1. [Overview & Strategy](#1-overview--strategy)
2. [System Architecture](#2-system-architecture)
3. [Open-Source Job Board](#3-open-source-job-board)
4. [Aggregated Job Platform](#4-aggregated-job-platform)
5. [Scraping & Discovery Engine](#5-scraping--discovery-engine)
6. [Outreach Automation](#6-outreach-automation)
7. [Candidate Platform](#7-candidate-platform)
8. [UX & Interaction Design](#8-ux--interaction-design)
9. [API-First Architecture & Developer Experience](#9-api-first-architecture--developer-experience)
10. [Data Model & Technical Stack](#10-data-model--technical-stack)

---

# 1. Overview & Strategy

## 1.1 What Is Kova?

Kova is a **two-sided job marketplace ecosystem** designed as the go-to-market wedge for an ultimate HR tech platform. It connects startups that need to hire with candidates looking for their next role — powered by AI matching, open-source infrastructure, and automated growth engines.

## 1.2 Strategic Context

Kova is not the final product — it's the **trojan horse**. The long-term vision is a unified, AI-native HR platform (HRIS, payroll, performance, engagement, analytics — see SPECS.md). Kova is the free wedge that acquires companies and candidates. Once startups are using Kova to hire, we upsell them into the full HR platform as they scale.

```
FREE: Kova job board + aggregated platform + AI matching
  → Companies hire through Kova
  → They grow to 50-100+ employees
  → They need HRIS, payroll, performance management
  → They're already in the Kova ecosystem
  → Upsell to full HR platform ($12-$30 PEPM)
```

## 1.3 Business Model

- **Wedge phase**: Entirely free. Maximize adoption.
- **Monetization**: Comes later via the full HR platform upsell.
- **Growth engine**: Automated scraping discovers companies → outreach converts them → they deploy the free job board → their jobs get distribution → candidates come → flywheel spins.

## 1.4 Target Users

**Companies (Supply Side):**
- VC-backed startups (Seed through Series B) — primary target
- Discovered via Crunchbase, YC, AngelList, Product Hunt, tech news
- Expand to broader SMBs over time

**Job Seekers (Demand Side):**
- Engineers, designers, PMs, and operators looking for startup roles
- Come via the aggregated job search platform, digest emails, and word-of-mouth

## 1.5 The Two-Sided Flywheel

```
Scrapers find companies → Outreach emails founders → They deploy OSS job board
         |                                                    |
  Jobs populate aggregator  <---- API key connects them ------+
         |
  Candidates search & apply
         |
  AI matches & vets candidates
         |
  Companies see value → upsell to HR platform
```

Both sides grow simultaneously. Scrapers bootstrap supply before companies opt in. The verified badge + one-click apply on connected boards creates a quality gap that incentivizes companies to deploy.

---

# 2. System Architecture

## 2.1 Five Core Systems

| # | System | Role | Users |
|---|--------|------|-------|
| 1 | **Open-Source Job Board** | Company-side entry point. One-click deploy. Connects to platform via API key. | Companies/Startups |
| 2 | **Aggregated Job Platform** | Candidate-side entry point. Search all jobs across all boards + scraped sources. | Job seekers |
| 3 | **Scraping & Discovery Engine** | Supply-side growth engine. Finds companies, founders, jobs automatically. | Internal (automated) |
| 4 | **Outreach Automation** | Converts discovered companies into job board deployers. Email sequences to founders. | Internal (automated) |
| 5 | **Candidate Platform** | Resume upload, AI matching, vetting, interviews (progressive). | Job seekers |

## 2.2 Architecture Diagram

```
+---------------------------------------------------------------------+
|                    KOVA CLOUD (Our Platform)                          |
|                                                                      |
|  +--------------+   +--------------+   +---------------------------+ |
|  |  Scraping &  |-->|  Outreach    |-->|  Company converts ->      | |
|  |  Discovery   |   |  Automation  |   |  deploys OSS job board    | |
|  |  Engine      |   |  (emails)    |   +-------------+-------------+ |
|  +------+-------+   +--------------+               |                 |
|         | scraped jobs                    API key connects            |
|         v                                          v                 |
|  +--------------------------------------------------------------+   |
|  |              UNIFIED JOBS DATABASE                            |   |
|  |   (scraped jobs + API-connected job board posts)              |   |
|  +-----------------------------+--------------------------------+   |
|                                |                                     |
|                                v                                     |
|  +--------------------------------------------------------------+   |
|  |           AGGREGATED JOB PLATFORM (Search & Browse)           |   |
|  +-----------------------------+--------------------------------+   |
|                                |                                     |
|                                v                                     |
|  +--------------------------------------------------------------+   |
|  |           CANDIDATE PLATFORM                                  |   |
|  |   Resume/CV upload -> AI matching -> Vetting -> Interviews    |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  +--------------------------------------------------------------+   |
|  |           ADMIN DASHBOARD (Our Cloud)                         |   |
|  |   API key management, analytics, company management,          |   |
|  |   outreach campaigns, scraper config, job moderation          |   |
|  +--------------------------------------------------------------+   |
+---------------------------------------------------------------------+

+---------------------------------------------------------------------+
|              OPEN-SOURCE JOB BOARD (Deployed by companies)           |
|                                                                      |
|  Self-hosted | One-click deploy (Vercel/Railway/Docker)              |
|  Connects to Kova Cloud via API key                                  |
|  Jobs sync bidirectionally: local board <-> aggregated platform      |
|  Theming, custom domain, company branding                            |
+---------------------------------------------------------------------+
```

## 2.3 Core Design Principle: API-First

```
Database <- API <- Everything else
                   +-- Web UI (Next.js)
                   +-- Mobile
                   +-- CLI (kova)
                   +-- Python SDK
                   +-- TypeScript SDK
                   +-- Slack/Teams bot
                   +-- Email notifications
                   +-- Webhooks (outbound)
                   +-- Third-party integrations
```

Nothing bypasses the API. The web UI has zero special access. Anything you can do in the browser, you can do via CLI or SDK.

---

# 3. Open-Source Job Board

The company-side hero product. A beautiful, self-hosted careers page + job board that takes 5 minutes to deploy.

## 3.1 Features

| Feature | Description |
|---------|-------------|
| **One-Click Deploy** | Deploy to Vercel, Railway, Netlify, or Docker. `npx create-kova-board` or "Deploy to Vercel" button on GitHub README. |
| **API Key Connection** | Sign up on Kova cloud -> get API key -> paste into env var. Jobs sync to aggregated platform. |
| **Theming Engine** | Company logo, colors, fonts, custom CSS. Pre-built themes (minimal, bold, corporate, startup). |
| **Custom Domain** | Point `careers.theircompany.com` at the deployment. SSL auto-configured. |
| **Job Management** | Create/edit/archive jobs. Rich text descriptions. Salary range. Department, location, remote/hybrid/onsite tags. |
| **Application Flow** | Candidates apply directly on the board. Configurable fields (resume required, cover letter optional, custom questions). |
| **SEO Optimized** | Server-rendered job pages with structured data (JSON-LD). Sitemap auto-generated. |
| **Analytics Dashboard** | Views, applies, conversion rates per job. Source tracking. |
| **Embeddable Widget** | Embed job listings on any existing website via `<script>` tag or iframe. |
| **ATS Lite** | Basic candidate management: view applicants, star/reject, notes, stages (New -> Reviewing -> Interview -> Offer -> Hired/Rejected). |
| **Team Collaboration** | Invite team members. Role-based access (admin, hiring manager, viewer). |
| **Webhook Support** | Fire webhooks on events (new application, job posted, candidate stage change). |

## 3.2 API Key Mechanics

```
Company signs up on cloud.kova.sh
  -> Gets API key (e.g., kova_live_sk_abc123...)
  -> Pastes into job board env: KOVA_API_KEY=kova_live_sk_abc123
  -> On boot, job board registers with cloud:
      POST cloud.kova.sh/api/v1/boards/register
      { api_key, board_url, company_name, company_logo }
  -> Cloud validates key, creates board record
  -> Bidirectional sync begins:
      - New jobs on their board -> pushed to aggregated platform
      - Candidate applications from aggregated platform -> pushed back to their board
```

The API key gives us read access to their jobs and write access to send them candidates. The company retains full control. They can revoke the key anytime. The board works fully offline/disconnected too — the key only enables the network effect.

## 3.3 Data Flow

| From Their Board -> To Us | From Us -> To Their Board |
|--------------------------|--------------------------|
| Job listings (title, description, salary, location, type) | Candidate applications from aggregated platform |
| Company profile (name, logo, description, size, industry) | Application analytics (views from our platform) |
| Job status changes (archived, filled) | -- |
| Aggregate apply counts (not candidate PII unless they apply through us) | -- |

---

# 4. Aggregated Job Platform

The candidate-side hero. A fast, AI-powered job search engine aggregating jobs from connected boards, scraped sources, and curated listings.

## 4.1 Three Job Sources

1. **Connected job boards** — companies using the OSS board with API key (verified, real-time)
2. **Scraped jobs** — from LinkedIn, company sites, startup job pages (may go stale)
3. **Manually curated** — our team adds high-signal companies early on to bootstrap

## 4.2 Features

| Feature | Description |
|---------|-------------|
| **Search & Filters** | Full-text search. Filters: location, remote/hybrid/onsite, salary range, department, company size, funding stage, experience level, date posted. |
| **AI-Powered Search** | Natural language queries: "backend engineer at Series A startups in NYC paying over $150k". |
| **Job Cards** | Company logo, title, salary range, location, remote tag, posting date, funding stage. One-click expand. |
| **Company Profiles** | Description, size, funding, tech stack, open roles. |
| **Job Alerts** | Subscribe to search queries. Notified via email/push when new matches appear. Frequency: instant, daily, weekly. |
| **Save & Track** | Save jobs. Track application status. Personal job hunting dashboard. |
| **Source Badges** | "Verified" (connected board), "Scraped" (found by engine), "Partner" (integrated source). Transparency builds trust. |
| **Trending Companies** | Companies with most new postings, fastest growing, recently funded. |
| **Salary Insights** | Aggregated salary data from postings. "Backend engineers at Series A: $140k-$190k median." |
| **Mobile-First** | Responsive web. One-tap save. One-tap apply. |

## 4.3 Search Architecture

```
Candidate types query
  -> Typesense handles full-text matching
  -> AI layer re-ranks results based on:
      - Query intent (parsed by LLM)
      - Candidate profile match (if logged in)
      - Job freshness (newer = higher)
      - Source quality (connected > scraped)
      - Company signals (funding, growth)
  -> Results returned in < 200ms
```

## 4.4 Job Freshness & Deduplication

| Rule | Logic |
|------|-------|
| **Freshness decay** | Scraped jobs lose ranking weight after 14 days. Removed after 30 days unless re-confirmed. Connected jobs stay until company archives. |
| **Deduplication** | Same job from multiple sources? Merge into one listing. Prefer the connected source. Fuzzy matching on title + company + location. |
| **Stale detection** | Scraper re-checks scraped URLs weekly. 404 or "position filled" -> mark as closed. |
| **Verified badge** | Connected board jobs get a "Verified" badge. Candidates know these are real-time and they can apply directly. |

## 4.5 Connected vs. Scraped Ratio (Target)

```
Month 1:  95% scraped / 5% connected    (bootstrapping)
Month 6:  70% scraped / 30% connected   (outreach converting)
Month 12: 40% scraped / 60% connected   (flywheel working)
Month 24: 15% scraped / 85% connected   (platform established)
```

---

# 5. Scraping & Discovery Engine

Kova's automated growth engine. Runs in the background, continuously finding new companies, founders, and jobs.

## 5.1 Company Discovery

| Source | What We Scrape | Frequency |
|--------|---------------|-----------|
| **Crunchbase / PitchBook** | Newly funded companies (Seed, A/B), founders, funding, industry, location | Daily |
| **Y Combinator** | New batch companies, Demo Day, YC directory | Weekly + batch events |
| **AngelList / Wellfound** | Startup profiles, team pages, job listings | Daily |
| **LinkedIn** | Company pages, founder profiles, employee count changes | Daily |
| **Product Hunt** | Newly launched products -> map to company | Daily |
| **Tech news** (TechCrunch, etc.) | Funding announcements, launches -> extract company + founder | Real-time (RSS) |
| **GitHub** | Trending orgs, repos with "we're hiring" in README | Weekly |

**Data per company:**

```
Company {
  name, website, description
  industry, stage (seed/A/B/C/growth)
  funding_total, last_round_date, last_round_amount
  employee_count, growth_rate
  location, remote_policy
  tech_stack (if detectable)
  founders[] {
    name, title, email, linkedin_url, twitter
  }
  careers_page_url
  source, discovered_at
  status: new | contacted | converted | declined | stale
}
```

**Email discovery** for founders: Hunter.io / Apollo.io API, LinkedIn -> company domain -> common patterns, public GitHub profiles, company team pages.

## 5.2 Job Scraping

| Source | Method | Frequency |
|--------|--------|-----------|
| **Company careers pages** | Playwright headless browser | Every 6 hours |
| **LinkedIn Jobs** | API or scrape company listings | Daily |
| **Greenhouse/Lever/Ashby public APIs** | Predictable public JSON URLs (`boards.greenhouse.io/{company}/jobs`) | Every 6 hours |
| **Indeed / Glassdoor** | Scrape company-specific listings | Daily |
| **AngelList / Wellfound** | Job listings from startup profiles | Daily |

**Job normalization** — every scraped job normalized into:

```
Job {
  title (normalized)
  company_id
  description (cleaned markdown)
  salary_min, salary_max, salary_currency
  location, remote_type
  department, seniority, employment_type
  skills[] (AI-extracted from description)
  source_url
  first_seen_at, last_seen_at
  status: active | stale | closed
  is_verified: boolean
}
```

AI (Claude) parses unstructured career pages into structured job objects.

## 5.3 Scraper Architecture

```
+---------------------------------------------+
|            SCHEDULER (Cron + BullMQ)         |
|  - Company discovery: daily/weekly per source |
|  - Job scraping: every 6 hours per company    |
|  - Stale check: weekly                        |
|  - Email discovery: on new company found      |
+---------------------+-----------------------+
                      | enqueues jobs
                      v
+---------------------------------------------+
|           WORKER POOL (Python/Node)          |
|  - Playwright workers for JS-heavy sites     |
|  - HTTP workers for API/static scraping      |
|  - Rate limiting per domain                  |
|  - Proxy rotation for scale                  |
|  - Retry with exponential backoff            |
+---------------------+-----------------------+
                      | raw HTML/JSON
                      v
+---------------------------------------------+
|          AI EXTRACTION (Claude API)          |
|  - Parse unstructured -> structured          |
|  - Normalize titles, departments, seniority  |
|  - Extract salary ranges from descriptions   |
|  - Deduplicate against existing jobs         |
+---------------------+-----------------------+
                      | structured data
                      v
+---------------------------------------------+
|   UNIFIED JOBS DATABASE (PostgreSQL)         |
|   + Search Index (Typesense)                 |
+---------------------------------------------+
```

## 5.4 Respectful Scraping

| Practice | Implementation |
|----------|---------------|
| **Rate limiting** | Max 1 request/second per domain. Configurable per source. |
| **robots.txt** | Respect robots.txt directives. Skip disallowed paths. |
| **Caching** | Don't re-scrape unchanged pages. Use ETags/Last-Modified. |
| **Identification** | Custom User-Agent: `KovaBot/1.0 (https://kova.sh/bot)` |
| **Opt-out** | Companies can email to opt out. Immediate removal. |

---

# 6. Outreach Automation

Converts discovered companies into Kova board deployers. The scraping engine finds them — outreach closes them.

## 6.1 The Conversion Funnel

```
Company discovered by scraper
  -> Email verified for founder/hiring lead
  -> Enters outreach sequence
  -> Opens email -> Clicks link -> Visits Kova
  -> Deploys open-source board
  -> Connects API key
  -> Jobs flow into aggregated platform
  -> Sees candidates applying
  -> Converted.
```

## 6.2 Email Sequences

**Sequence 1: New Startup (just raised funding)**

| Day | Email | Subject (example) | Content |
|-----|-------|--------------------|---------|
| 0 | Welcome | "Congrats on the raise, {name}" | Personalized congrats. "Free, open-source careers page, deploy in 5 minutes." |
| 3 | Value | "{company} has 4 open roles - free distribution" | Show their scraped jobs. "Deploy Kova and these get seen by {X}k candidates." |
| 7 | Social proof | "Here's what {similar_startup} did" | Case study from a similar-stage company. |
| 14 | Last touch | "Still hiring? Quick question" | Short, human. One-click deploy link. |

**Sequence 2: Growing company (many open roles, no Kova board)**

| Day | Email | Subject | Content |
|-----|-------|---------|---------|
| 0 | Insight | "{company} has {N} open roles across {sources}" | "Want all of these on one page with free candidate distribution?" |
| 4 | Data | "Your {role} posting is getting views on Kova" | Show real view data from the aggregated platform. |
| 10 | Direct | "5 min setup, here's the repo" | Link to GitHub repo + deploy button. No sales call. |

**Sequence 3: Digest for existing platform companies**

| Frequency | Content |
|-----------|---------|
| Weekly | "{X} candidates viewed your roles. {Y} applications. Top match: 94% for {role}." |
| Milestones | "Your Senior Engineer posting hit 500 views" / "New 96% match for your open role" |

## 6.3 Personalization

Merge fields from scraped data: `{founder_name}`, `{company_name}`, `{funding_stage}`, `{open_role_count}`, `{open_roles_list}`, `{similar_company_example}`, `{candidate_view_count}`, `{top_match_score}`.

AI writes a genuinely personalized opening line per company using their description and recent news.

## 6.4 Technical Architecture

```
+--------------------------------------------+
|          OUTREACH SERVICE                   |
|                                             |
|  +----------------+  +-------------------+  |
|  | Sequence Engine |  | Email Composer    |  |
|  | (state machine  |  | (templates +     |  |
|  |  per contact)   |  |  AI personalize) |  |
|  +--------+-------+  +---------+---------+  |
|           |                     |            |
|           v                     v            |
|  +--------------------------------------+   |
|  |       EMAIL DELIVERY                  |   |
|  |  Multiple sending domains             |   |
|  |  Warm-up rotation                     |   |
|  |  Deliverability monitoring            |   |
|  |  (Resend / custom SMTP)               |   |
|  +------------------+-------------------+   |
|                     |                        |
|  +------------------v-------------------+   |
|  |       TRACKING & ANALYTICS           |   |
|  |  Opens, clicks, replies, bounces     |   |
|  |  Sequence conversion rates           |   |
|  |  A/B test results                    |   |
|  +--------------------------------------+   |
+--------------------------------------------+
```

## 6.5 Deliverability & Compliance

| Concern | Approach |
|---------|----------|
| **CAN-SPAM / GDPR** | Unsubscribe in every email. Honor opt-outs within 24h. Business addresses only. |
| **Domain warming** | Multiple sending domains. Start 20/day, ramp over 4 weeks. |
| **Reply handling** | Real inbox. AI categorizes: interested / not interested / OOO / unsubscribe. |
| **Bounce handling** | Hard bounces -> remove. Soft bounces -> retry 2x then pause. |
| **Sending limits** | Max 100 emails/day per domain. Spread across recipient's business hours. |

---

# 7. Candidate Platform

Where job seekers upload their profile, get matched, and go through progressive vetting.

## 7.1 Progressive Feature Rollout

| Phase | Features | When |
|-------|----------|------|
| **v1 (Launch)** | Profile creation, resume upload, AI matching & scoring | Day 1 |
| **v2 (+3 months)** | Async video interviews, written assessments, cover letter generator | After traction |
| **v3 (+6 months)** | AI live interviewer, deep vetting reports, skill certifications | After PMF |

## 7.2 v1: Profile & AI Matching

**Profile creation** — multiple entry points:

- **Upload resume/CV** (PDF, DOCX) -> AI extracts structured profile in < 10 seconds
- **Connect LinkedIn** -> OAuth -> pull public profile data
- **Manual entry** -> guided form

**Candidate profile schema:**

```
Candidate {
  name, email, phone, location, timezone
  headline
  resume_url, linkedin_url

  experience[] {
    company, title, start_date, end_date, description
  }
  education[] {
    school, degree, field, year
  }
  skills[] {
    name, proficiency (1-5), source
  }
  preferences {
    roles[], seniority, locations[], remote_ok
    salary_min, salary_currency
    company_stage[], industries[]
  }
  match_scores[] {
    job_id, score (0-100), breakdown
  }
}
```

**AI Matching Engine:**

```
For each candidate x relevant jobs:

1. SKILLS MATCH (40% weight)
   - Required skills vs. candidate skills
   - Fuzzy matching: "React" = "React.js" = "ReactJS"
   - Adjacent skills: "Python" partially matches "Django"

2. EXPERIENCE MATCH (25% weight)
   - Years of experience vs. requirement
   - Relevance of past roles
   - Company stage similarity

3. SENIORITY MATCH (15% weight)
   - Candidate level vs. job level
   - Slight upward stretch OK

4. LOGISTICS MATCH (10% weight)
   - Location/timezone compatibility
   - Remote policy alignment

5. SALARY MATCH (10% weight)
   - Candidate minimum vs. job range

-> Composite score 0-100 with explainable breakdown
-> Both candidate and company see the score
```

**Candidate experience:**
- Daily/weekly job digest email with top matches
- One-tap apply from digest or platform
- Match notifications for high-score new jobs
- Application tracking board (Applied -> Viewed -> Interview -> Offer -> Hired/Rejected)

## 7.3 v2: Async Interviews & Assessments

| Feature | How It Works |
|---------|-------------|
| **Video responses** | Company sets 3-5 questions per role. Candidate records 2-min video answers. AI transcribes and summarizes. |
| **Written assessments** | Timed or untimed. Technical or behavioral. AI scores against rubric. |
| **Cover letter generator** | AI drafts tailored cover letter from candidate profile + job. Candidate edits and submits. |
| **AI pre-screen report** | Per candidate: strengths, gaps, talking points, suggested interview questions for hiring manager. |

## 7.4 v3: AI Live Interviewer

| Aspect | Design |
|--------|--------|
| **Format** | Text-based conversational interview (voice in future). 15-20 minutes. |
| **Behavior** | Role-specific questions, follow-ups, probes on experience. Conversational. |
| **Scoring** | Scores per competency, confidence level, quotes as evidence, overall recommendation. |
| **Transparency** | Candidate knows it's AI. Full transcript available. Can request human interview instead. |
| **Bias mitigation** | No name, photo, or demographic data during scoring. Regular bias audits. |

---

# 8. UX & Interaction Design

## 8.1 UX Philosophy: Invisible HR

The system should feel like it barely exists. Things just happen.

| Principle | In Practice |
|-----------|------------|
| **2-tap max** | Any common action completes in 2 taps/clicks max. |
| **No login walls** | Browse, search, view companies — all without signup. Signup only to take action. |
| **Progressive disclosure** | Show the minimum. Reveal complexity only when asked. |
| **Notifications ARE the product** | For 80% of interactions, the notification is the entire experience. |
| **Speed is a feature** | Search < 200ms. Pages < 1s. Deploy < 5 min. Post a job < 2 min. Apply < 30 seconds. |
| **Zero jargon** | No "requisitions" or "pipelines". Just "jobs", "candidates", "stages". |

## 8.2 Per-User Experience Flows

**Job Seeker:**
```
Land on kova.sh (no signup) -> Search -> Results in < 200ms
-> Tap job card -> "Apply with Kova" (one click) -> Done in 30 seconds
-> Next day: push notification "3 new jobs match your profile"
-> Weekly digest: "2 applications viewed, 8 new matches, 1 interview request"
```

**Startup Founder:**
```
Get outreach email -> Click "Deploy" -> GitHub repo -> "Deploy to Vercel"
-> Set API key -> Board is live -> Jobs auto-populate from scraped data
-> Candidates start appearing -> Weekly: "14 applied, top match: 95%"
-> Review in simple ATS -> Never think about it again.
```

**Hiring Manager:**
```
Slack notification: "New candidate for Sr. Engineer - 93% match"
-> See candidate summary card in Slack
-> Two buttons: [Advance] [Pass]
-> Tap Advance -> Done. Never opened the app.
```

## 8.3 Design Language

Inspiration: Linear (speed, keyboard shortcuts), Vercel (deploy UX, developer-first), Cal.com (open-source energy), Notion (flexibility, clean typography), Superhuman (half-second interactions).

## 8.4 Key Screens

**kova.sh (Public Homepage):**
```
+------------------------------------------+
|  KOVA                          Sign In   |
|                                          |
|     Find your next role at a             |
|     startup that matters.                |
|                                          |
|  +------------------------------------+  |
|  | Search roles, companies, skills    |  |
|  +------------------------------------+  |
|                                          |
|  Trending: AI - Fintech - Climate - Dev  |
|                                          |
|  [Job Card] [Job Card] [Job Card]        |
|                                          |
|  12,847 jobs from 2,341 startups         |
+------------------------------------------+
```

**Open-Source Board (Deployed by Company):**
```
+------------------------------------------+
|  ACME INC             careers.acme.com   |
|                                          |
|  We're building the future of _____.     |
|  Join us.                                |
|                                          |
|  Engineering (4)                         |
|  +-- Senior Backend Engineer    Remote   |
|  +-- Frontend Engineer          NYC      |
|  +-- Platform Engineer          Remote   |
|  +-- Engineering Manager        NYC      |
|                                          |
|  Product (2)                             |
|  +-- Senior PM                  Remote   |
|  +-- Product Designer           NYC      |
|                                          |
|  Powered by Kova                         |
+------------------------------------------+
```

**Candidate Dashboard:**
```
+------------------------------------------+
|  KOVA           Jobs  Profile  Settings   |
|                                          |
|  Good morning, Sarah. 6 new matches.     |
|                                          |
|  YOUR APPLICATIONS     MATCHES           |
|  [Acme - Sr. BE]       [96% Foo Inc]     |
|  [Interview stage]     [93% Bar Co]      |
|                        [91% Baz Ltd]     |
|  [Foo - Platform]      [+ 2 more]        |
|  [Applied]                               |
|                        SAVED (3)         |
|  Profile: 85% complete [CTO @ Waldo]     |
|  + Add skills          [EM @ Corge]      |
+------------------------------------------+
```

---

# 9. API-First Architecture & Developer Experience

## 9.1 REST API

Base URL: `api.kova.sh/v1`

Authentication: `Authorization: Bearer kova_live_sk_abc123...`

**Key endpoints:**

| Resource | Endpoints | Description |
|----------|-----------|-------------|
| **Jobs** | `GET/POST/PATCH/DELETE /jobs` | Full CRUD. Search with query params. |
| **Candidates** | `GET/POST/PATCH /candidates` | Manage profiles. Resume upload. |
| **Applications** | `GET/POST/PATCH /applications` | Apply, move through stages. |
| **Companies** | `GET /companies` | Browse companies. |
| **Matches** | `GET /jobs/:id/matches`, `GET /candidates/:id/matches` | AI match scores both directions. |
| **Interviews** | `POST/GET/PATCH /interviews` | Create, get results. |
| **Analytics** | `GET /analytics/jobs/:id`, `GET /analytics/board` | Views, applies, conversions. |
| **Board** | `GET/PATCH /board/config` | Configure the OSS board. |
| **Webhooks** | `POST/GET/DELETE /webhooks` | Subscribe to events. |

**Design decisions:**
- Cursor-based pagination (`?cursor=xxx&limit=20`)
- Rate limits: 1000 req/min standard, 10,000 for connected boards
- All responses include `request_id` for debugging

## 9.2 Webhooks

Available events:
```
job.created          job.updated          job.archived
application.created  application.updated  application.stage_changed
candidate.created    candidate.matched
interview.completed  interview.scored
board.connected      board.disconnected
```

Payload format:
```json
{
  "event": "application.created",
  "timestamp": "2026-03-28T12:00:00Z",
  "data": {
    "application_id": "app_abc123",
    "job_id": "job_xyz789",
    "candidate": {
      "name": "Sarah Chen",
      "match_score": 94
    }
  }
}
```

## 9.3 CLI: `kova`

Install: `npm install -g @kova/cli` or `brew install kova`

```bash
# Auth
kova login
kova auth set-key kova_live_sk_abc123

# Jobs
kova jobs list
kova jobs list --remote --min-salary 150000
kova jobs create --title "Senior BE" --remote --salary 150-200k
kova jobs create -f job.yaml
kova jobs edit job_abc123            # Opens $EDITOR
kova jobs archive job_abc123
kova jobs stats job_abc123

# Candidates
kova candidates list --job job_abc123
kova candidates search "go python senior backend"
kova candidates match job_abc123

# Applications
kova applications list --status interview
kova applications advance app_abc123
kova applications reject app_abc123 --reason "experience"

# Board management
kova board init
kova board deploy
kova board config set theme dark
kova board config set domain careers.acme.com
kova board sync
kova board status

# Analytics
kova analytics dashboard              # Terminal dashboard
kova analytics export --format csv

# Pipe-friendly
kova jobs list --json | jq '.[] | select(.department=="engineering")'
```

**CLI principles:** Human-readable output by default, `--json` for machines. `--yaml` input for batch operations. Pipe-friendly. `$EDITOR` integration. Tab completion for bash/zsh/fish.

## 9.4 Python SDK

```bash
pip install kova
```

```python
from kova import Kova

client = Kova(api_key="kova_live_sk_abc123")

# List jobs
jobs = client.jobs.list(remote=True, min_salary=150000)

# Create a job
job = client.jobs.create(
    title="Senior Backend Engineer",
    salary_min=150000, salary_max=200000,
    remote=True, skills=["Go", "Python", "PostgreSQL"],
)

# AI matches
matches = client.matches.for_job(job.id, min_score=80)

# Upload candidate
candidate = client.candidates.create(
    resume=open("resume.pdf", "rb"),
    preferences={"roles": ["Backend Engineer"], "remote": True}
)

# Search with natural language
results = client.jobs.search("backend engineer at series A in NYC over 150k")

# Webhooks
client.webhooks.create(
    url="https://yourapp.com/hooks/kova",
    events=["application.created"],
)
```

## 9.5 TypeScript SDK

```bash
npm install @kova/sdk
```

```typescript
import { Kova } from '@kova/sdk';

const kova = new Kova({ apiKey: 'kova_live_sk_abc123' });

const jobs = await kova.jobs.list({ remote: true, minSalary: 150000 });

const job = await kova.jobs.create({
  title: 'Senior Backend Engineer',
  salaryMin: 150000, salaryMax: 200000,
  remote: true, skills: ['Go', 'Python', 'PostgreSQL'],
});

const matches = await kova.matches.forJob(job.id, { minScore: 80 });

// Webhook handler
import { verifyWebhook } from '@kova/sdk';
app.post('/hooks/kova', (req, res) => {
  const event = verifyWebhook(req, process.env.KOVA_WEBHOOK_SECRET);
  if (event.type === 'application.created') {
    console.log(`New application: ${event.data.candidate.name}`);
  }
  res.sendStatus(200);
});
```

## 9.6 SDK Design Principles

| Principle | Implementation |
|-----------|---------------|
| **Parity** | Every API endpoint has SDK method and CLI command. Generated from same OpenAPI spec. |
| **Type-safe** | Full TypeScript types. Python type hints + Pydantic models. |
| **Pagination built-in** | `.list()` returns auto-paginating iterator. |
| **Error handling** | Typed exceptions: `KovaAuthError`, `KovaNotFoundError`, `KovaRateLimitError`. |
| **Async native** | Both SDKs support async/await. Sync wrappers available. |
| **Minimal deps** | Python: `httpx` + `pydantic`. TypeScript: zero runtime deps. |
| **OpenAPI spec** | Published at `api.kova.sh/openapi.json`. Generate clients in any language. |

---

# 10. Data Model & Technical Stack

## 10.1 Entity Relationship

```
Company ------< Job ------< Application >------ Candidate
   |              |              |                   |
   +-- Board      +-- Match -----+                   |
   +-- Founder    +-- Interview                      |
   +-- Outreach   +-- JobAnalytics          CandidateSkill
       Sequence
```

## 10.2 Database Schema (PostgreSQL)

```sql
-- COMPANIES
companies (
  id              uuid PRIMARY KEY,
  name            text NOT NULL,
  slug            text UNIQUE NOT NULL,
  website         text,
  description     text,
  industry        text,
  stage           enum(seed, series_a, series_b, series_c, growth, public),
  employee_count  int,
  funding_total   bigint,
  last_round_date date,
  logo_url        text,
  tech_stack      text[],
  location        text,
  remote_policy   enum(remote, hybrid, onsite),
  source          enum(scraped, manual, connected),
  status          enum(new, contacted, converted, declined, stale),
  created_at      timestamptz,
  updated_at      timestamptz
)

-- FOUNDERS
founders (
  id              uuid PRIMARY KEY,
  company_id      uuid REFERENCES companies,
  name            text NOT NULL,
  title           text,
  email           text,
  email_verified  boolean DEFAULT false,
  linkedin_url    text,
  twitter_url     text
)

-- BOARDS
boards (
  id              uuid PRIMARY KEY,
  company_id      uuid REFERENCES companies,
  api_key_hash    text NOT NULL,
  board_url       text,
  custom_domain   text,
  theme           jsonb DEFAULT '{}',
  status          enum(active, disconnected, revoked),
  last_sync_at    timestamptz,
  created_at      timestamptz
)

-- JOBS
jobs (
  id              uuid PRIMARY KEY,
  company_id      uuid REFERENCES companies,
  board_id        uuid REFERENCES boards NULL,
  title           text NOT NULL,
  title_normalized text NOT NULL,
  description     text,
  department      text,
  seniority       enum(intern, junior, mid, senior, staff, principal,
                       lead, manager, director, vp, c_level),
  employment_type enum(full_time, part_time, contract, internship),
  salary_min      int,
  salary_max      int,
  salary_currency text DEFAULT 'USD',
  location        text,
  remote_type     enum(remote, hybrid, onsite),
  skills          text[],
  apply_url       text,
  source          enum(connected, scraped, manual),
  source_url      text,
  is_verified     boolean DEFAULT false,
  status          enum(active, stale, closed, archived),
  first_seen_at   timestamptz,
  last_seen_at    timestamptz,
  expires_at      timestamptz,
  created_at      timestamptz,
  updated_at      timestamptz
)

-- CANDIDATES
candidates (
  id              uuid PRIMARY KEY,
  name            text NOT NULL,
  email           text UNIQUE NOT NULL,
  phone           text,
  location        text,
  timezone        text,
  headline        text,
  resume_url      text,
  linkedin_url    text,
  github_url      text,
  portfolio_url   text,
  years_experience int,
  preferences     jsonb DEFAULT '{}',
  profile_completeness int DEFAULT 0,
  status          enum(active, inactive, hired),
  created_at      timestamptz,
  updated_at      timestamptz
)

-- CANDIDATE EXPERIENCES
candidate_experiences (
  id              uuid PRIMARY KEY,
  candidate_id    uuid REFERENCES candidates,
  company_name    text,
  title           text,
  start_date      date,
  end_date        date,
  description     text,
  sort_order      int
)

-- CANDIDATE SKILLS
candidate_skills (
  candidate_id    uuid REFERENCES candidates,
  skill           text NOT NULL,
  proficiency     int CHECK (proficiency BETWEEN 1 AND 5),
  source          enum(resume, linkedin, self_reported, verified),
  PRIMARY KEY (candidate_id, skill)
)

-- MATCHES
matches (
  id              uuid PRIMARY KEY,
  job_id          uuid REFERENCES jobs,
  candidate_id    uuid REFERENCES candidates,
  score           int CHECK (score BETWEEN 0 AND 100),
  breakdown       jsonb,
  computed_at     timestamptz,
  UNIQUE(job_id, candidate_id)
)

-- APPLICATIONS
applications (
  id              uuid PRIMARY KEY,
  job_id          uuid REFERENCES jobs,
  candidate_id    uuid REFERENCES candidates,
  board_id        uuid REFERENCES boards NULL,
  match_score     int,
  stage           enum(applied, reviewing, interview, offer,
                       hired, rejected, withdrawn),
  cover_letter    text,
  custom_answers  jsonb DEFAULT '{}',
  source          enum(direct, aggregated, referral),
  applied_at      timestamptz,
  updated_at      timestamptz,
  UNIQUE(job_id, candidate_id)
)

-- INTERVIEWS
interviews (
  id              uuid PRIMARY KEY,
  application_id  uuid REFERENCES applications,
  type            enum(async_video, written, ai_live),
  status          enum(pending, in_progress, completed, expired),
  questions       jsonb,
  responses       jsonb,
  ai_report       jsonb,
  started_at      timestamptz,
  completed_at    timestamptz,
  expires_at      timestamptz
)

-- OUTREACH
outreach_sequences (
  id              uuid PRIMARY KEY,
  name            text,
  trigger         enum(new_funded, high_job_count, manual),
  steps           jsonb,
  status          enum(active, paused, archived),
  created_at      timestamptz
)

outreach_contacts (
  id              uuid PRIMARY KEY,
  founder_id      uuid REFERENCES founders,
  sequence_id     uuid REFERENCES outreach_sequences,
  current_step    int DEFAULT 0,
  status          enum(active, replied, converted, unsubscribed, bounced),
  next_send_at    timestamptz,
  created_at      timestamptz
)

email_events (
  id              uuid PRIMARY KEY,
  contact_id      uuid REFERENCES outreach_contacts,
  type            enum(sent, delivered, opened, clicked, replied, bounced),
  metadata        jsonb DEFAULT '{}',
  created_at      timestamptz
)

-- SCRAPING
scraping_jobs (
  id              uuid PRIMARY KEY,
  source          text NOT NULL,
  target_url      text NOT NULL,
  company_id      uuid REFERENCES companies NULL,
  status          enum(pending, running, completed, failed),
  result          jsonb,
  error           text,
  started_at      timestamptz,
  completed_at    timestamptz,
  next_run_at     timestamptz
)

-- ANALYTICS
job_analytics (
  job_id          uuid REFERENCES jobs,
  date            date,
  views           int DEFAULT 0,
  clicks          int DEFAULT 0,
  applies         int DEFAULT 0,
  source          text,
  PRIMARY KEY (job_id, date, source)
)

-- WEBHOOKS
webhook_subscriptions (
  id              uuid PRIMARY KEY,
  board_id        uuid REFERENCES boards,
  url             text NOT NULL,
  events          text[] NOT NULL,
  secret          text NOT NULL,
  status          enum(active, disabled),
  created_at      timestamptz
)

-- AUDIT LOG
audit_log (
  id              uuid PRIMARY KEY,
  actor_type      enum(user, system, api),
  actor_id        text,
  action          text NOT NULL,
  resource_type   text NOT NULL,
  resource_id     uuid,
  metadata        jsonb DEFAULT '{}',
  created_at      timestamptz
)
```

## 10.3 Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **OSS Job Board** | Next.js 15, Tailwind, TypeScript | One-click Vercel deploy. SSR for SEO. |
| **Aggregated Platform** | Next.js 15, Tailwind, TypeScript | Shared component library with OSS board. |
| **API** | Hono or Fastify, TypeScript | Fast, typed, edge-deployable. |
| **Database** | PostgreSQL 16 | Solid. JSON support. Full-text search. |
| **Search** | Typesense | Sub-50ms. Typo-tolerant. Easy to run. |
| **Cache** | Redis | Sessions, rate limiting, queue backing. |
| **Queue** | BullMQ (Redis-backed) | Scraping, email, AI processing, match computation. |
| **Scraping** | Python, Playwright, Scrapy | Python dominates scraping. Playwright for JS sites. |
| **AI** | Claude API (Anthropic) | Resume parsing, job extraction, matching, interviews. |
| **Email** | Resend | Developer-first. React Email templates. |
| **Storage** | S3 or Cloudflare R2 | Resumes, logos, video recordings. |
| **Auth** | Better Auth or Lucia | OAuth for candidates. API keys for boards. |
| **Monitoring** | Sentry + Axiom | Errors + logs. |
| **Deploy** | Vercel (web) + Railway/Fly (API, workers) | Vercel for frontend. Railway for long-running services. |
| **CI/CD** | GitHub Actions | Standard. Fast. |

## 10.4 Monorepo Structure

```
kova/
+-- apps/
|   +-- web/                  # Aggregated platform + candidate portal (Next.js)
|   +-- board/                # Open-source job board (Next.js) <- OSS repo
|   +-- api/                  # REST API (Hono/Fastify)
|   +-- scraper/              # Scraping engine (Python)
|   +-- outreach/             # Email outreach service (Node)
|   +-- ai/                   # AI processing service (Python)
|
+-- packages/
|   +-- sdk-typescript/       # @kova/sdk
|   +-- sdk-python/           # kova (PyPI)
|   +-- cli/                  # @kova/cli
|   +-- db/                   # Drizzle schema, migrations
|   +-- ui/                   # Shared UI components (React)
|   +-- config/               # Shared TypeScript/ESLint config
|   +-- types/                # Shared types (generated from OpenAPI)
|
+-- docs/                     # Documentation site
+-- docker-compose.yml        # Local dev: Postgres, Redis, Typesense
+-- turbo.json                # Turborepo config
+-- package.json
```

## 10.5 Infrastructure

```
                    +-------------+
                    |  Cloudflare  |
                    |  (DNS + CDN) |
                    +------+------+
                           |
          +----------------+----------------+
          v                v                v
   +------------+  +------------+   +------------+
   |   Vercel   |  |   Vercel   |   |  Railway   |
   | apps/web   |  | apps/board |   |  apps/api  |
   +------------+  +------------+   +------+-----+
                                           |
                    +----------------------+
                    |                      |
             +------v------+       +------v------+
             | PostgreSQL   |       |    Redis    |
             | (Neon or     |       |  (Upstash)  |
             |  Supabase)   |       +------+------+
             +-------------+               |
                                    +------v------+
                                    |   BullMQ    |
                                    |   Workers   |
                                    | - Scraper   |
                                    | - AI jobs   |
                                    | - Email     |
                                    | - Matching  |
                                    +-------------+
          +------------+  +------------+  +----------+
          | Typesense  |  | S3 / R2    |  |  Resend  |
          | (search)   |  | (files)    |  | (email)  |
          +------------+  +------------+  +----------+
```
