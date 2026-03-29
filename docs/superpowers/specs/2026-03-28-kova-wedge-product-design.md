# Kova — Wedge Product Design Spec

## Document Version: 1.5 | Date: 2026-03-28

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
11. [Auth & User System](#11-auth--user-system)
12. [Admin Dashboard](#12-admin-dashboard)
13. [Board-to-Cloud Sync Protocol](#13-board-to-cloud-sync-protocol)
14. [Match Computation Strategy](#14-match-computation-strategy)
15. [Notification System](#15-notification-system)
16. [Content Moderation & Spam Prevention](#16-content-moderation--spam-prevention)
17. [Data Privacy & Candidate Rights](#17-data-privacy--candidate-rights)
18. [OSS Licensing](#18-oss-licensing)
19. [Video Infrastructure](#19-video-infrastructure)
20. [Error Handling & Resilience](#20-error-handling--resilience)
21. [Aggregated Platform Visibility Controls](#21-aggregated-platform-visibility-controls)
22. [Company Claiming & Profile Merging](#22-company-claiming--profile-merging)
23. [Board Local Infrastructure](#23-board-local-infrastructure)
24. [SEO & Organic Growth](#24-seo--organic-growth)
25. [Viral & Referral Mechanics](#25-viral--referral-mechanics)
26. [Mobile Strategy](#26-mobile-strategy)
27. [Accessibility](#27-accessibility)
28. [Testing Strategy](#28-testing-strategy)
29. [Local Development Setup](#29-local-development-setup)
30. [API Error Format & Rate Limiting](#30-api-error-format--rate-limiting)
31. [Database Migration Strategy](#31-database-migration-strategy)
32. [Internationalization](#32-internationalization)
33. [Employer Experience — Pipeline, Inbox & Activity](#33-employer-experience--pipeline-inbox--activity)
34. [Candidate Experience — Tracker, Inbox & Activity](#34-candidate-experience--tracker-inbox--activity)

---

# 1. Overview & Strategy

## 1.1 What Is Kova?

Kova is a **two-sided job marketplace ecosystem** designed as the go-to-market wedge for an ultimate HR tech platform. It connects startups that need to hire with candidates looking for their next role — powered by AI matching, open-source infrastructure, and automated growth engines.

## 1.2 Strategic Context

Kova is not the final product — it's the **trojan horse**. The long-term vision is a unified, AI-native HR platform (HRIS, payroll, performance, engagement, analytics). Kova is the free wedge that acquires companies and candidates. Once startups are using Kova to hire, we upsell them into the full HR platform as they scale.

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
  Jobs populate aggregator  <---- License key connects them ------+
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
| 1 | **Open-Source Job Board** | Company-side entry point. One-click deploy. Connects to platform via license key. | Companies/Startups |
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
|         | scraped jobs                    License key connects            |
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
|  |   License key management, analytics, company management,       |   |
|  |   outreach campaigns, scraper config, job moderation          |   |
|  +--------------------------------------------------------------+   |
+---------------------------------------------------------------------+

+---------------------------------------------------------------------+
|              OPEN-SOURCE JOB BOARD (Deployed by companies)           |
|                                                                      |
|  Self-hosted | One-click deploy (Vercel/Netlify/Railway/Docker)      |
|  Connects to Kova Cloud via license key                                  |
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
| **License Key Connection** | Sign up on Kova cloud -> get license key -> paste into env var. Jobs sync to aggregated platform. |
| **Theming Engine** | Company logo, colors, fonts, custom CSS. Pre-built themes (minimal, bold, corporate, startup). |
| **Custom Domain** | Point `careers.theircompany.com` at the deployment. SSL auto-configured. |
| **Job Management** | Create/edit/archive jobs. Rich text descriptions. Salary range. Department, location, remote/hybrid/onsite tags. |
| **Application Flow** | Candidates apply directly on the board. Configurable fields (resume required, cover letter optional, custom questions). |
| **SEO Optimized** | Server-rendered job pages with structured data (JSON-LD). Sitemap auto-generated. |
| **Analytics Dashboard** | Views, applies, conversion rates per job. Source tracking. |
| **Embeddable Widget** | Embed job listings on any existing website via `<script>` tag or iframe. |
| **ATS Lite** | Basic candidate management: view applicants, star/reject, notes, stages (New -> Reviewing -> Interview -> Offer -> Hired/Rejected). |
| **Team Collaboration** | Invite team members. Role-based access (admin, hiring manager, viewer). |
| **Platform Visibility** | Control whether jobs appear on the Kova aggregated platform: all jobs, selected jobs, or none. Per-job toggle available. (See Section 21.) |
| **Webhook Support** | Fire webhooks on events (new application, job posted, candidate stage change). |

## 3.2 API Key Mechanics

```
Company signs up on cloud.kova.sh
  -> Creates workspace -> Gets license key (e.g., KOVA-A1B2C-D3E4F-G5H6I-J7K8L)
  -> Pastes into job board env: KOVA_LICENSE_KEY=KOVA-A1B2C-D3E4F-G5H6I-J7K8L
  -> On boot, job board validates with cloud:
      POST cloud.kova.sh/api/v1/licenses/validate
      { license_key, board_url, company_name, company_logo }
  -> Cloud validates key, creates board record, links to workspace
  -> Bidirectional sync begins:
      - New jobs on their board -> pushed to aggregated platform
      - Candidate applications from aggregated platform -> pushed back to their board
```

The license key activates the board's connection to the Kova ecosystem. The company retains full control. They can revoke the key anytime from the cloud dashboard. The board works fully offline/disconnected too — the license key only enables the network effect (distribution, AI matching, platform applications).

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

1. **Connected job boards** — companies using the OSS board with license key (verified, real-time)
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
| **X (Twitter)** | Founders posting "we're hiring" tweets, startup launch announcements, funding news | Daily |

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
|            SCHEDULER (Celery Beat + Redis)         |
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
  -> Connects license key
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
-> Set license key -> Board is live -> Jobs auto-populate from scraped data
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
User ---< CompanyMembership >--- Company (Workspace) ------< Job ------< Application >------ Candidate --- User
                                    |              |              |                   |
                                    +-- Board      +-- Match -----+                   |
                                    +-- Founder    +-- Interview                      |
                                    +-- LicenseKey +-- JobAnalytics         CandidateSkill
                                    +-- Outreach                            CandidateEducation
                                        Sequence

A single User can belong to multiple Companies (workspaces) via CompanyMembership.
A Candidate links to a User for auth. A Company is a workspace in the cloud version.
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
  claimed_by_board_id uuid REFERENCES boards NULL,  -- set when a company deploys a board and claims this profile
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

-- LICENSE KEYS (board activation)
license_keys (
  id              uuid PRIMARY KEY,
  workspace_id    uuid REFERENCES companies,  -- the workspace (company) this key belongs to
  key_hash        text UNIQUE NOT NULL,
  key_prefix      text NOT NULL,              -- "KOVA-A1B2C" for display
  name            text,                        -- "Production Board" etc.
  activated_at    timestamptz,
  revoked_at      timestamptz NULL,
  created_by      uuid REFERENCES users,
  created_at      timestamptz
)

-- BOARDS
boards (
  id              uuid PRIMARY KEY,
  company_id      uuid REFERENCES companies,
  license_key_id  uuid REFERENCES license_keys,
  board_url       text,
  custom_domain   text,
  theme           jsonb DEFAULT '{}',
  platform_visibility enum(all_jobs, selected_jobs, none) DEFAULT 'all_jobs',
  -- all_jobs: all jobs appear on kova.sh (default, maximum distribution)
  -- selected_jobs: only jobs with show_on_platform=true appear
  -- none: no jobs appear on kova.sh (board-only mode, no aggregated distribution)
  accept_platform_applications boolean DEFAULT true,
  -- whether to receive applications from kova.sh candidates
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
  show_on_platform boolean DEFAULT true, -- company controls: show on kova.sh aggregated platform?
  status          enum(active, stale, closed, archived),
  first_seen_at   timestamptz,
  last_seen_at    timestamptz,
  expires_at      timestamptz,
  created_at      timestamptz,
  updated_at      timestamptz
)

-- USERS (auth for all user types)
users (
  id              uuid PRIMARY KEY,
  email           text UNIQUE NOT NULL,
  name            text,
  avatar_url      text,
  role            enum(candidate, company_admin, company_member, platform_admin),
  password_hash   text NULL,           -- null for magic link / OAuth-only users
  email_verified  boolean DEFAULT false,
  last_login_at   timestamptz,
  created_at      timestamptz,
  updated_at      timestamptz
)

-- OAUTH ACCOUNTS (Google, GitHub, LinkedIn)
oauth_accounts (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  provider        enum(google, github, linkedin),
  provider_id     text NOT NULL,
  access_token    text,
  refresh_token   text,
  expires_at      timestamptz,
  UNIQUE(provider, provider_id)
)

-- SESSIONS
sessions (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  token_hash      text UNIQUE NOT NULL,
  ip_address      text,
  user_agent      text,
  expires_at      timestamptz NOT NULL,
  created_at      timestamptz
)

-- API KEYS
api_keys (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,           -- who created it
  company_id      uuid REFERENCES companies NULL,  -- scoped to company (for boards)
  key_hash        text UNIQUE NOT NULL,
  key_prefix      text NOT NULL,                   -- "kova_live_sk_abc" for display
  name            text,                             -- "Production Board" etc.
  scopes          text[] DEFAULT '{}',             -- ["board:sync", "jobs:read", "jobs:write"]
  last_used_at    timestamptz,
  expires_at      timestamptz NULL,                -- null = never expires
  revoked_at      timestamptz NULL,
  created_at      timestamptz
)

-- COMPANY MEMBERSHIPS (multi-user access per company)
company_memberships (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  company_id      uuid REFERENCES companies,
  role            enum(owner, admin, hiring_manager, viewer),
  invited_by      uuid REFERENCES users NULL,
  accepted_at     timestamptz NULL,
  created_at      timestamptz,
  UNIQUE(user_id, company_id)
)

-- CANDIDATES (links to users for auth)
candidates (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users UNIQUE,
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
  data_consent_at timestamptz,         -- GDPR: when they consented to data processing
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

-- CANDIDATE EDUCATION
candidate_education (
  id              uuid PRIMARY KEY,
  candidate_id    uuid REFERENCES candidates,
  school          text,
  degree          text,
  field           text,
  start_year      int,
  end_year        int,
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

-- NOTIFICATIONS
notifications (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  type            text NOT NULL,       -- "new_match", "application_update", "new_candidate", etc.
  title           text NOT NULL,
  body            text,
  action_url      text,                -- deep link into the app
  resource_type   text,                -- "job", "application", "candidate"
  resource_id     uuid,
  channel         enum(in_app, email, push, slack),
  status          enum(pending, sent, read, failed),
  sent_at         timestamptz,
  read_at         timestamptz,
  created_at      timestamptz
)

CREATE INDEX idx_notifications_user ON notifications(user_id, status, created_at DESC);

-- NOTIFICATION PREFERENCES
notification_preferences (
  id              uuid PRIMARY KEY,
  user_id         uuid REFERENCES users,
  event_type      text NOT NULL,       -- "new_match", "application_created", "weekly_digest"
  channel_email   boolean DEFAULT true,
  channel_push    boolean DEFAULT true,
  channel_slack   boolean DEFAULT false,
  channel_in_app  boolean DEFAULT true,
  frequency       enum(instant, daily_digest, weekly_digest, off) DEFAULT 'instant',
  UNIQUE(user_id, event_type)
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

-- MESSAGES (employer <-> candidate communication)
messages (
  id              uuid PRIMARY KEY,
  application_id  uuid REFERENCES applications,  -- always in context of an application
  sender_type     enum(company, candidate, system),
  sender_id       uuid,                           -- user_id of sender
  body            text NOT NULL,
  attachments     jsonb DEFAULT '[]',             -- [{filename, url, size}]
  is_email        boolean DEFAULT false,          -- true if sent/received via email
  email_message_id text,                          -- email Message-ID for threading
  read_at         timestamptz,                    -- null if unread
  created_at      timestamptz
)

CREATE INDEX idx_messages_application ON messages(application_id, created_at);
CREATE INDEX idx_messages_unread ON messages(sender_type, read_at) WHERE read_at IS NULL;

-- ACTIVITY LOG (per-application timeline)
activity_log (
  id              uuid PRIMARY KEY,
  application_id  uuid REFERENCES applications NULL,
  job_id          uuid REFERENCES jobs NULL,
  company_id      uuid REFERENCES companies NULL,
  candidate_id    uuid REFERENCES candidates NULL,
  actor_type      enum(company_user, candidate, system, ai),
  actor_id        uuid,
  action          text NOT NULL,                  -- "stage_changed", "note_added", "message_sent",
                                                  -- "resume_viewed", "match_computed", "interview_scheduled",
                                                  -- "email_sent", "feedback_submitted"
  metadata        jsonb DEFAULT '{}',             -- action-specific data, e.g. {from_stage, to_stage}
  visibility      enum(company_only, candidate_only, both, internal),
  created_at      timestamptz
)

CREATE INDEX idx_activity_application ON activity_log(application_id, created_at DESC);
CREATE INDEX idx_activity_candidate ON activity_log(candidate_id, created_at DESC);
CREATE INDEX idx_activity_company ON activity_log(company_id, created_at DESC);

-- NOTES (internal company notes on candidates, not visible to candidate)
notes (
  id              uuid PRIMARY KEY,
  application_id  uuid REFERENCES applications,
  author_id       uuid REFERENCES users,
  body            text NOT NULL,
  is_pinned       boolean DEFAULT false,
  created_at      timestamptz,
  updated_at      timestamptz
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

| Layer | Technology | Hosting Options |
|-------|-----------|----------------|
| **OSS Job Board** | Next.js 15, Tailwind, TypeScript | Vercel, Netlify, Railway, Docker, any Node host |
| **Aggregated Platform** | Next.js 15, Tailwind, TypeScript | Vercel (our deployment). Shared component library. |
| **Cloud Dashboard** | Next.js 15, Tailwind, TypeScript | Vercel (our deployment). Company workspace management. |
| **Admin Dashboard** | Next.js 15, Tailwind, TypeScript | Vercel (our deployment, internal only). Scraper/outreach/moderation management. |
| **API** | FastAPI, Python 3.12 | Hetzner VPS via Docker. Any VPS/Docker host works. |
| **Database** | PostgreSQL 16, SQLAlchemy + Alembic | Hetzner VPS via Docker Compose. Any Postgres host works (Neon, Supabase, RDS, etc.). |
| **Search** | Typesense | Hetzner VPS via Docker Compose. Self-hosted or Typesense Cloud. |
| **Cache** | Redis | Hetzner VPS via Docker Compose. Any Redis host works (Upstash, ElastiCache, etc.). |
| **Task Queue** | Celery + Redis (broker) | Hetzner VPS via Docker (same host as API). Workers scale independently. |
| **Scraping** | Python, Playwright, Scrapy | Hetzner VPS via Docker (same host as API/workers). |
| **AI** | Claude API (Anthropic) | Anthropic API (required dependency) |
| **Email** | SMTP (any provider) | Resend, SendGrid, Postmark, Amazon SES, self-hosted SMTP |
| **Object Storage** | S3-compatible | AWS S3, Cloudflare R2, MinIO, DigitalOcean Spaces |
| **Auth** | FastAPI auth (jose + passlib) | Self-contained within the API |
| **Monitoring** | OpenTelemetry (standard) | Sentry, Axiom, Datadog, Grafana — any OTEL-compatible backend |
| **CI/CD** | GitHub Actions | GitHub Actions builds Docker images for backend, pushes to Hetzner. Vercel auto-deploys frontends on git push. |

**Why FastAPI (not Hono/Express/Node):**
- The heaviest backend work is AI-powered (resume parsing, matching, job extraction, interview analysis). Python is the native language for this. With FastAPI, AI logic and API live in the same process — no inter-service network hops.
- Scrapers and AI service are already Python. Unifying the backend on Python means one runtime, one dependency stack, one team.
- FastAPI auto-generates an OpenAPI spec from Pydantic models. This spec generates both the TypeScript and Python SDKs automatically.
- Pydantic models do triple duty: API request/response validation, Python SDK models, and OpenAPI spec generation.
- Clean language split: **TypeScript** for all frontend apps (Next.js), **Python** for all backend services (FastAPI + scrapers + AI + outreach).

**Principle: No vendor lock-in.** Every component is either open-source or uses standard protocols (Postgres, Redis, S3, SMTP, OTEL). The only hard dependency is the Claude API for AI features — and even that degrades gracefully (Section 20).

## 10.4 Monorepo Structure

```
kova/
+-- apps/
|   +-- web/                  # Aggregated platform + candidate portal (Next.js)
|   +-- board/                # Open-source job board (Next.js) <- OSS repo
|   +-- cloud/                # Cloud dashboard for companies (Next.js)
|   +-- admin/                # Internal admin dashboard (Next.js)
|   +-- api/                  # REST API (FastAPI, Python)
|   +-- scraper/              # Scraping engine (Python, Scrapy + Playwright)
|   +-- workers/              # Celery workers — matching, email, AI processing (Python)
|   +-- outreach/             # Email outreach service (Python)
|
+-- packages/
|   +-- sdk-typescript/       # @kova/sdk (auto-generated from OpenAPI)
|   +-- sdk-python/           # kova (PyPI, Pydantic models from FastAPI)
|   +-- cli/                  # @kova/cli (TypeScript)
|   +-- ui/                   # Shared UI components (React)
|   +-- email/                # Email templates (React Email)
|   +-- config/               # Shared TypeScript/ESLint config
|   +-- types/                # Shared TS types (generated from OpenAPI)
|
+-- pypackages/
|   +-- kova-core/            # Shared Python models, utils, AI helpers
|   +-- kova-db/              # SQLAlchemy models, Alembic migrations
|
+-- docs/                     # Documentation site
+-- docker-compose.yml        # Local dev: Postgres, Redis, Typesense
+-- turbo.json                # Turborepo config (TypeScript apps)
+-- pyproject.toml            # Python workspace config (uv/poetry)
+-- package.json
```

## 10.5 Infrastructure

```
                         +-------------+
                         |  Cloudflare  |
                         |  (DNS + CDN) |
                         +------+------+
                                |
          +----------+----------+----------+
          v          v          v          v
   +----------+ +----------+ +----------+ +-------------------+
   |  Vercel  | |  Vercel  | |  Vercel  | | Company's choice  |
   | apps/web | |apps/cloud| |apps/admin| | apps/board (OSS)  |
   +----------+ +----------+ +----------+ | Vercel, Netlify,  |
                                          | Railway, Docker…  |
                                          +-------------------+

   +----------------------------------------------------------+
   |              HETZNER VPS (Docker Compose)                 |
   |                                                           |
   |  +------------+   +------------+   +------------------+   |
   |  |  FastAPI    |   | Celery     |   | Scrapers /       |   |
   |  |  apps/api   |   | Workers    |   | Outreach         |   |
   |  +------+------+   | - AI jobs  |   | (Python)         |   |
   |         |          | - Email    |   +------------------+   |
   |         |          | - Matching |                          |
   |         |          +------+-----+                          |
   |         |                 |                                |
   |  +------v------+  +------v------+  +------------------+   |
   |  | PostgreSQL  |  |    Redis    |  |    Typesense     |   |
   |  | (primary DB)|  | (cache +   |  |    (search)      |   |
   |  |             |  |  broker)   |  |                   |   |
   |  +-------------+  +------------+  +------------------+   |
   +----------------------------------------------------------+

          +------------+  +----------+
          | S3 / R2    |  |  Resend  |
          | (files)    |  | (email)  |
          +------------+  +----------+

CI/CD: GitHub Actions builds Docker images -> pushes to Hetzner VPS.
       Vercel auto-deploys all frontend apps on git push.
```

---

# 11. Auth & User System

## 11.1 User Types & Auth Methods

| User Type | Auth Method | Flow |
|-----------|------------|------|
| **Candidate** | Magic link (primary), Google OAuth, LinkedIn OAuth, GitHub OAuth | Enter email -> click link -> logged in. Or "Sign in with Google/LinkedIn/GitHub". No passwords by default. |
| **Company Admin** | Magic link (primary), Google OAuth | Sign up -> create workspace -> get license key. Invite team members via email. |
| **Company Member** | Invite link -> Magic link / OAuth | Admin invites by email -> member clicks link -> creates account -> auto-joined to workspace. |
| **Platform Admin** | Magic link + mandatory TOTP MFA | Internal team only. Elevated access to admin dashboard. MFA enforced. |

**Why magic link as primary**: Startup founders hate password forms. Magic link = enter email, click link, done. Zero friction. Passwords available as optional fallback.

## 11.2 Multi-Workspace Support (Cloud Version)

A single user account can belong to **multiple company workspaces**. This is critical for:
- HR consultants managing hiring for multiple startups
- Fractional HR leads working across 2-3 companies
- Agency recruiters managing multiple client accounts
- Founders who are involved in multiple companies

**How it works:**

```
User: sarah@hrpro.com
  +-- Workspace: Acme Inc (role: Admin)
  +-- Workspace: Foo Corp (role: Hiring Manager)
  +-- Workspace: Bar Labs (role: Owner)
```

**Workspace switcher** (cloud.kova.sh):
```
+------------------------------------------+
| KOVA CLOUD                 sarah@hrpro   |
|                                          |
| [v] Acme Inc                             |
|     Foo Corp                             |
|     Bar Labs                             |
|     + Create new workspace               |
+------------------------------------------+
```

- Top-left workspace switcher (like Slack, Notion, Linear)
- Each workspace has its own: jobs, candidates, applications, board connection, settings, license key
- User permissions are scoped per workspace (admin in one, viewer in another)
- Switching workspaces is instant (no re-login)
- Data is fully isolated between workspaces — no cross-workspace data leakage
- Notifications indicate which workspace they're from: "[Acme] New candidate for Sr. Engineer"

**Note on OSS board**: The self-hosted board is always single-company. Multi-workspace is a cloud-only feature. The board connects to one workspace via its license key.

## 11.3 Auth Flows

**Candidate signup:**
```
kova.sh -> "Apply" or "Save Job" -> prompted to sign in
  -> Enter email
  -> Option A: Magic link sent -> click -> logged in, returned to action
  -> Option B: "Continue with Google/LinkedIn/GitHub" -> OAuth -> logged in
  -> First login: auto-create candidate profile (name from OAuth, email verified)
  -> Resume upload prompted on first visit to dashboard
```

**Company signup (cloud.kova.sh):**
```
cloud.kova.sh/signup -> Enter email + company name
  -> Magic link sent -> click -> logged in
  -> Onboarding wizard:
     1. Company profile (name, website, industry, size)
     2. Generate license key (shown once, copy to clipboard)
     3. "Deploy your board" instructions (link to GitHub repo)
  -> Dashboard available immediately
  -> User can create additional workspaces later from the workspace switcher
```

**OSS board team management:**
```
Board admin (/admin) -> Team -> Invite Member
  -> Enter email + select role (Admin, Hiring Manager, Viewer)
  -> Invitee gets email with invite link
  -> Click -> create account (magic link / OAuth) or log into existing account
  -> Auto-joined to this board's workspace with assigned role
  -> Invite link expires after 7 days

Board admin can also:
  -> View all team members and their roles
  -> Change a member's role
  -> Remove a member (revokes access immediately)
  -> Transfer ownership to another admin
```

## 11.4 License Key System

The connection between the OSS board and Kova Cloud uses a **license key** (not an API key). This distinction matters:
- A **license key** activates the board's connection to the Kova ecosystem. It's baked into the deployment.
- **API keys** are separate, used by developers to interact with the API programmatically (SDK, CLI, integrations).

**License key format**: `KOVA-` + 4 groups of 5 alphanumeric chars (e.g., `KOVA-A1B2C-D3E4F-G5H6I-J7K8L`)

**License key properties:**

| Property | Spec |
|----------|------|
| **Format** | `KOVA-XXXXX-XXXXX-XXXXX-XXXXX` (human-readable, easy to copy/paste) |
| **Scope** | Always tied to one workspace (company). Cannot be shared across workspaces. |
| **Capabilities** | Board sync, job distribution, receive platform applications, analytics, AI matching, email delegation. |
| **Activation** | Set as env var: `KOVA_LICENSE_KEY=KOVA-A1B2C-D3E4F-G5H6I-J7K8L`. Board validates on boot. |
| **Validation** | Board calls `POST /licenses/validate` on startup. Cloud returns: valid/invalid, workspace name, feature flags, sync endpoint. |
| **Revocation** | Revocable from cloud dashboard. Board gets 401 on next sync attempt. Falls back to standalone mode gracefully. |
| **One per board** | Each board instance uses exactly one license key. One workspace can have multiple boards (e.g., staging + production). |
| **Free** | License keys are free during the wedge phase. Unlimited boards per workspace. |

**API keys** (separate, for developers):

| Property | Spec |
|----------|------|
| **Format** | `kova_live_sk_` + 32 random chars |
| **Scope** | Tied to a workspace. Scoped by permissions. |
| **Purpose** | Programmatic API access: SDK, CLI, custom integrations, webhooks. |
| **Created by** | Workspace admin via cloud dashboard or CLI. |

**API key scopes:**

| Scope | What It Allows | Who Gets It |
|-------|---------------|-------------|
| `jobs:read` | Read job listings | Any API consumer |
| `jobs:write` | Create, edit, archive jobs | Company admin/member |
| `candidates:read` | Read candidate profiles (for matched candidates only) | Company with applications |
| `applications:read` | Read applications for company's jobs | Company admin/member |
| `applications:write` | Move candidates through stages | Company admin/hiring manager |
| `analytics:read` | Read board and job analytics | Company admin |
| `admin:*` | Full platform admin access | Platform admins only |

## 11.5 Session Management

- Sessions stored in PostgreSQL (not Redis — survives cache flush)
- Session token: signed JWT with short expiry (15 min), auto-refreshed via refresh token (30 days)
- Refresh token rotation: each refresh issues a new refresh token and invalidates the old one
- Concurrent sessions allowed (user can be logged in on phone + desktop)
- Session includes `active_workspace_id` — tracks which workspace the user is currently viewing
- "Sign out everywhere" option clears all sessions for a user

## 11.6 Company Roles & Permissions

| Role | Jobs | Candidates | Applications | Settings | Team | License Key |
|------|------|-----------|-------------|----------|------|-------------|
| **Owner** | CRUD | View matched | Advance/reject | Full | Add/remove/change roles | View/regenerate |
| **Admin** | CRUD | View matched | Advance/reject | Full | Add/remove (not owner) | View |
| **Hiring Manager** | View + edit assigned | View for own jobs | Advance/reject own | None | None | None |
| **Viewer** | View | None | View own | None | None | None |

**Owner-specific powers:**
- Transfer ownership to another admin
- Delete the workspace entirely
- Regenerate the license key (invalidates old one)
- Only one owner per workspace (can be transferred, not shared)

---

# 12. Admin Dashboard

The internal control panel for operating Kova. Accessible at `admin.kova.sh` to platform admins only.

## 12.1 Dashboard Home

```
+--------------------------------------------------------+
| KOVA ADMIN                                              |
|                                                         |
| PLATFORM METRICS (real-time)                            |
| Jobs: 12,847  Companies: 2,341  Candidates: 48,392     |
| Boards: 847   Applications: 156,283                    |
|                                                         |
| TODAY                                                   |
| +42 new companies  +187 new jobs  +923 new candidates   |
| +12 boards deployed  +3,421 applications                |
|                                                         |
| CONVERSION FUNNEL                                       |
| Discovered: 14,382 -> Contacted: 8,291 -> Replied: 1,204|
| -> Deployed: 847 -> Active (7d): 623                    |
| Conversion rate: 5.9% (discovered to deployed)          |
+--------------------------------------------------------+
```

## 12.2 Modules

### Scraper Management

| Feature | Description |
|---------|-------------|
| **Source status** | Health per source (Crunchbase, LinkedIn, YC, etc.). Last run, success rate, error count. Green/yellow/red. |
| **Job queue** | View pending, running, failed scraping jobs. Retry failed jobs. Pause/resume sources. |
| **Error logs** | Per-source error logs with stack traces. Alert when error rate exceeds threshold. |
| **Source config** | Add/edit/disable scraping sources. Set frequency, rate limits, proxy config. |
| **Stats** | Companies discovered per source per day. Jobs scraped per source. Data quality scores. |

### Company Management

| Feature | Description |
|---------|-------------|
| **Company pipeline** | Kanban view: New -> Contacted -> Replied -> Deployed -> Active -> Churned. |
| **Company detail** | Profile, founder contacts, outreach history, board status, job count, candidate flow. |
| **Manual add** | Manually add companies + founders to the pipeline (for high-value targets). |
| **Bulk actions** | Bulk enroll in outreach sequence, bulk tag, bulk update status. |
| **Company search** | Search/filter by stage, industry, location, employee count, job count, board status. |

### Outreach Management

| Feature | Description |
|---------|-------------|
| **Sequence builder** | Create/edit email sequences. Set triggers, delays, templates. |
| **Campaign analytics** | Per-sequence: sent, delivered, opened, clicked, replied, converted. A/B test results. |
| **Reply inbox** | Unified inbox for all outreach replies. AI-categorized (interested, not interested, OOO, unsubscribe). Quick actions. |
| **Sending health** | Domain reputation, bounce rates, spam complaints per sending domain. Warm-up progress. |
| **Blacklist** | Companies/domains that have opted out. Auto-enforced. |

### Job Moderation

| Feature | Description |
|---------|-------------|
| **Moderation queue** | Jobs flagged by AI for review (spam, duplicate, low quality, suspicious). |
| **Quality scores** | Per-job quality score (0-100). Breakdown: completeness, description quality, company legitimacy. |
| **Bulk actions** | Approve, reject, merge duplicates, flag for re-scrape. |
| **Rules engine** | Configure auto-moderation rules: auto-reject if quality < 20, auto-approve if quality > 80 and source is connected. |

### Platform Analytics

| Feature | Description |
|---------|-------------|
| **Growth dashboard** | Daily/weekly/monthly: new companies, jobs, candidates, boards, applications. Trend charts. |
| **Funnel analytics** | Full funnel: job posted -> viewed -> applied -> interview -> hired. Per-source, per-company-stage. |
| **Search analytics** | Top search queries, zero-result queries, search-to-apply conversion. |
| **Candidate analytics** | Signup sources, profile completion rates, activity patterns, match distribution. |
| **System health** | API latency P50/P95/P99, error rates, queue depths, scraper throughput, AI processing times. |

---

# 13. Board-to-Cloud Sync Protocol

## 13.1 Sync Architecture

The OSS board and Kova Cloud communicate via a **push-based protocol with pull fallback**.

```
OSS Board                          Kova Cloud
    |                                   |
    |--- POST /sync/jobs (on change) -->|  Board pushes job changes immediately
    |                                   |
    |<-- POST /webhook (new app) -------|  Cloud pushes new applications to board
    |                                   |
    |--- GET /sync/pull (every 5min) -->|  Board pulls any missed updates (fallback)
    |                                   |
    |<-- GET /sync/pull (every 5min) ---|  Cloud pulls any missed jobs (fallback)
```

## 13.2 Sync Events

**Board -> Cloud (push on change):**

| Event | Trigger | Payload |
|-------|---------|---------|
| `job.created` | New job published on board | Full job object |
| `job.updated` | Job edited on board | Changed fields + job ID |
| `job.archived` | Job archived/closed on board | Job ID + status |
| `company.updated` | Company profile edited | Changed fields |
| `application.stage_changed` | Candidate moved to new stage on board | Application ID + new stage |
| `board.heartbeat` | Every 5 minutes | Board URL, job count, uptime |

**Cloud -> Board (push via webhook):**

| Event | Trigger | Payload |
|-------|---------|---------|
| `application.created` | Candidate applies via aggregated platform | Candidate name, email, resume URL, match score, answers |
| `application.updated` | Application status changes on cloud side | Application ID + new data |
| `candidate.matched` | High-score match computed for a board's job | Candidate summary + match score (company must have job for this candidate to be relevant) |

## 13.3 Conflict Resolution

| Conflict | Resolution |
|----------|-----------|
| Job edited on board AND cloud simultaneously | **Last-write-wins** with `updated_at` timestamp. Whichever write is newer takes precedence. |
| Application stage changed on both sides | **Board wins**. The company's board is the source of truth for their hiring decisions. Cloud syncs to match. |
| Board offline for > 24 hours | On reconnect, full reconciliation: board sends all current jobs, cloud sends all pending applications. Diff applied. |
| Duplicate application (candidate applies on both board and cloud) | Deduplicate by `(job_id, candidate_email)`. Keep the earlier application. Merge any additional data from the later one. |

## 13.4 Sync Reliability

| Mechanism | How It Works |
|-----------|-------------|
| **Outbox pattern** | Changes on the board are written to a local `sync_outbox` table before being sent. Retried until acknowledged. |
| **Idempotency keys** | Every sync request includes an idempotency key. Cloud ignores duplicates. |
| **Pull fallback** | Every 5 minutes, both sides poll for any events they may have missed. Belt-and-suspenders. |
| **Sync status indicator** | Board admin dashboard shows sync health: "Last synced: 2 seconds ago" or "Sync delayed: retrying..." |
| **Manual resync** | `kova board sync --force` triggers a full reconciliation on demand. |

## 13.5 Offline Behavior

The OSS board works fully without the cloud connection:
- Jobs can be created, edited, archived locally
- Candidates can apply directly on the board
- All data stored in the board's own database
- When connection is restored, the outbox drains and everything syncs
- The only features that require cloud: aggregated platform distribution, AI matching, analytics from external traffic

---

# 14. Match Computation Strategy

## 14.1 The Scale Problem

Naive approach: 100k candidates x 10k jobs = 1 billion match pairs. At 50ms per AI scoring call, that's ~1.5 years of compute time. We need to be smart.

## 14.2 Strategy: Pre-filter, Then Score

```
Step 1: COARSE FILTER (SQL, instant)
  - Match candidate preferences to job attributes
  - Candidate wants "Backend Engineer" + "Remote" + "$150k+"
  - Filter to jobs matching those preferences
  - Reduces candidate x job pairs by ~95%

Step 2: SKILL OVERLAP FILTER (SQL/code, fast)
  - Compute skill intersection between candidate and job
  - Require at least 30% skill overlap to proceed
  - Reduces remaining pairs by ~70%

Step 3: AI SCORING (Claude API, slower)
  - Only for pairs that pass both filters
  - Full scoring with the 5-factor model (skills, experience, seniority, logistics, salary)
  - Produces the 0-100 score with explainable breakdown

Effective ratio: ~0.5-2% of all possible pairs get AI-scored
100k candidates x 10k jobs x 1.5% = 15M scores (manageable)
```

## 14.3 When Matches Are Computed

| Trigger | What Happens |
|---------|-------------|
| **New job posted** | Coarse filter all active candidates -> skill filter -> AI score top 500 candidates for this job. Run as background job. Complete in < 5 minutes. |
| **New candidate created** | Coarse filter all active jobs -> skill filter -> AI score top 100 jobs for this candidate. Run as background job. Complete in < 2 minutes. |
| **Candidate updates profile** | Re-score all existing matches for this candidate. Compute new matches if preferences changed. |
| **Job updated** | Re-score all existing matches for this job if requirements changed. |
| **Nightly batch** | Full re-computation for any stale matches (> 7 days old) where either party has been updated. Catch-up for anything missed. |

## 14.4 Match Storage & Caching

- Computed matches stored in `matches` table with `computed_at` timestamp
- Top matches per job cached in Redis (sorted set by score) for fast API response
- Top matches per candidate cached in Redis for the candidate dashboard
- Cache invalidated when new matches are computed
- Match scores are deterministic given the same inputs — no need to recompute if nothing changed

## 14.5 AI Scoring Budget

At scale (100k candidates, 10k jobs):
- New job: ~500 AI scoring calls = ~$0.50 per new job posted (Claude Haiku for scoring)
- New candidate: ~100 AI scoring calls = ~$0.10 per new candidate
- Nightly batch: ~50k re-scores = ~$50/night
- Monthly AI matching cost at scale: ~$3,000-5,000
- Use Claude Haiku for scoring (fast, cheap). Reserve Opus/Sonnet for resume parsing and interview analysis.

---

# 15. Notification System

## 15.1 Notification Events

### For Candidates

| Event | Channel | Frequency | Content |
|-------|---------|-----------|---------|
| `new_match` | Email, Push, In-app | Instant (batched if > 5/hour) | "New 94% match: Senior Engineer at Acme" |
| `application_viewed` | Email, In-app | Instant | "Acme viewed your application for Senior Engineer" |
| `application_stage_changed` | Email, Push, In-app | Instant | "You've moved to Interview stage at Acme" |
| `application_rejected` | Email, In-app | Instant (delayed 24h from rejection to soften) | "Update on your application at Acme" |
| `interview_invited` | Email, Push, In-app | Instant | "Acme wants to interview you for Senior Engineer" |
| `weekly_digest` | Email | Weekly (Monday 9am local) | "Your week: 3 new matches, 1 application viewed, 12 new jobs in your area" |
| `profile_incomplete` | Email, In-app | Once, 3 days after signup | "Complete your profile to get better matches" |

### For Companies (Board Admins / Hiring Managers)

| Event | Channel | Frequency | Content |
|-------|---------|-----------|---------|
| `new_application` | Email, Slack, In-app | Instant | "New candidate for Senior Engineer — 93% match" |
| `high_match_candidate` | Email, Slack, In-app | Instant (only for score > 90) | "Top candidate alert: Sarah Chen, 96% match for your Senior Engineer role" |
| `weekly_hiring_digest` | Email | Weekly (Monday 9am) | "This week: 14 new candidates, 3 interviews, top match 95%" |
| `job_milestone` | Email, In-app | On milestone | "Your Senior Engineer posting hit 500 views" |
| `board_sync_issue` | Email | On error (debounced 1h) | "Your Kova board hasn't synced in 6 hours" |
| `interview_completed` | Email, Slack, In-app | Instant | "AI interview complete for Sarah Chen — recommended: Strong Yes" |

### For Platform Admins

| Event | Channel | Frequency |
|-------|---------|-----------|
| `scraper_failure` | Slack #alerts | On error (debounced) |
| `high_bounce_rate` | Slack #alerts | When > 5% bounces on any sending domain |
| `new_board_deployed` | Slack #wins | Instant |
| `conversion_milestone` | Slack #wins | On milestones (100th board, 10k jobs, etc.) |

## 15.2 Notification Architecture

```
Event occurs (e.g., application.created)
  -> Event emitted to Celery task queue
  -> Notification worker picks up event
  -> Looks up user's notification_preferences for this event_type
  -> For each enabled channel:
      - in_app: Insert into notifications table
      - email: Enqueue email send via Resend
      - push: Send via Web Push API (service worker)
      - slack: POST to user's connected Slack webhook
  -> Respect frequency setting:
      - instant: send now
      - daily_digest: aggregate, send at 9am local time
      - weekly_digest: aggregate, send Monday 9am local time
      - off: skip
```

## 15.3 Email Templates

Built with React Email. Key templates:

| Template | When | Design |
|----------|------|--------|
| **Magic link** | Login/signup | Clean, one big "Sign In" button. Expires in 15 min. |
| **New match** | High-score job match | Job card with match score, company logo, salary, one-click "Apply" button. |
| **Application update** | Stage change | Status badge (Applied/Reviewing/Interview/Offer), next steps. |
| **Weekly digest (candidate)** | Monday 9am | Summary stats + top 5 matches + application updates. |
| **New candidate (company)** | New application | Candidate summary card: name, headline, match score, skills, "Review" button. |
| **Weekly digest (company)** | Monday 9am | Applications this week, top candidates, job performance stats. |
| **Board deployed** | Welcome email after board connects | Congrats + next steps (customize theme, add team, post first job). |
| **Team invite** | Company member invited | "{Name} invited you to join {Company} on Kova." One-click accept. |

## 15.4 Push Notifications

- Web Push via Service Worker (no native app needed for MVP)
- Permission requested after second visit (not on first load — reduces dismissal)
- Push payload: title, body, action URL, icon (company logo for job matches)
- Fallback: if push not enabled, increase email frequency

## 15.5 Slack Integration

For companies:
- Connect Slack via OAuth during board setup (optional)
- Choose a channel for hiring notifications
- Rich message cards with candidate info and action buttons (Advance / Pass)
- Actions in Slack update the application stage via API — no need to leave Slack

---

# 16. Content Moderation & Spam Prevention

## 16.1 Job Quality Scoring

Every job (scraped or submitted) gets an automated quality score (0-100):

```
Quality Score Breakdown:
  Title quality (0-15):
    - Has a real job title (not "HIRING!!!" or "Click here") = +10
    - Title length 3-10 words = +5

  Description quality (0-25):
    - Length > 200 chars = +5
    - Length > 500 chars = +5
    - Contains responsibilities section = +5
    - Contains requirements section = +5
    - Not mostly ALL CAPS or emoji spam = +5

  Company legitimacy (0-30):
    - Company has a website = +5
    - Website is reachable = +5
    - Company has > 1 job = +5
    - Company in our database (scraped/verified) = +10
    - Company has a connected board = +5

  Completeness (0-20):
    - Has location or remote tag = +5
    - Has salary range = +5
    - Has department = +5
    - Has seniority level = +5

  Freshness (0-10):
    - Posted/scraped within 7 days = +10
    - Posted/scraped within 30 days = +5
    - Older than 30 days = +0
```

**Auto-moderation rules:**
- Score >= 60: Auto-publish
- Score 30-59: Queue for manual review
- Score < 30: Auto-reject (log for audit, don't show to candidates)
- Connected board jobs start with +20 bonus (trusted source)

## 16.2 Spam Detection

| Signal | Detection | Action |
|--------|-----------|--------|
| **Duplicate jobs** | Fuzzy title + company match (Levenshtein distance < 3) | Merge and keep the freshest version |
| **Fake companies** | No website, no LinkedIn, no funding data, suspicious description | Flag for review. Block if confirmed. |
| **Scam postings** | AI classifier trained on known scam patterns (advance fee, personal info requests, too-good-to-be-true pay) | Auto-reject + add to blocklist |
| **SEO spam** | Keyword-stuffed descriptions, hidden text, irrelevant content | Auto-reject |
| **Bulk posting abuse** | Same company posting > 50 identical jobs | Rate limit + flag for review |

## 16.3 Candidate Abuse Prevention

| Signal | Detection | Action |
|--------|-----------|--------|
| **Mass applications** | > 50 applications in 24 hours | Rate limit to 20/day. Flag for review. |
| **Fake profiles** | AI-generated resume text, impossible experience claims, stolen photos | AI detection + manual review queue |
| **Duplicate accounts** | Same resume uploaded under different emails | Merge prompt. If intentional evasion, block. |
| **Scraping our data** | Abnormal API usage patterns, high read-to-action ratio | Rate limit. Block if persists. |

## 16.4 Moderation Workflow

```
Content flagged (by AI, rules, or user report)
  -> Enters moderation queue in admin dashboard
  -> Moderator reviews:
     - Approve (publish / restore)
     - Reject (remove + notify if company-submitted)
     - Escalate (unclear case -> senior moderator)
  -> Decision logged in audit_log with reason
  -> Patterns from decisions feed back into AI classifier training
```

---

# 17. Data Privacy & Candidate Rights

## 17.1 GDPR Compliance

| Requirement | Implementation |
|------------|---------------|
| **Lawful basis** | Consent for candidates (explicit opt-in at signup). Legitimate interest for scraped company data (public business info). |
| **Data minimization** | Only collect what's needed. No unnecessary demographic data. |
| **Right to access (DSAR)** | Candidate can export all their data from Settings -> "Download my data" (JSON/CSV). Auto-generated within 24 hours. |
| **Right to deletion** | Settings -> "Delete my account". Removes: profile, resume, applications, matches, notifications. Retained (anonymized): aggregate analytics. Completed within 72 hours. |
| **Right to rectification** | Self-service profile editing covers most cases. Contact support for edge cases. |
| **Data portability** | Export includes: profile, resume, application history, match scores. Standard JSON format. |
| **Consent withdrawal** | Candidate can withdraw consent anytime. Triggers same flow as deletion. |
| **Breach notification** | Automated detection -> notify affected users within 72 hours -> notify supervisory authority if required. |

## 17.2 Candidate Data Visibility Rules

**What companies see BEFORE a candidate applies:**
- Nothing. Companies cannot browse the candidate database. They only see candidates who apply to their jobs, or who are presented as anonymized match summaries ("5 strong matches available for your Senior Engineer role — deploy a Kova board to receive applications").

**What companies see AFTER a candidate applies:**
- Full candidate profile: name, email, headline, experience, skills, education, resume, match score breakdown, cover letter, custom answers.

**What companies NEVER see:**
- Other companies the candidate applied to
- Candidate's salary expectations (unless candidate opts to share)
- Application history at other companies
- Match scores for other companies' jobs

## 17.3 Data Retention

| Data Type | Retention | After Expiry |
|-----------|----------|-------------|
| Active candidate profiles | Indefinite while account active | -- |
| Inactive candidate profiles (no login for 12 months) | Notify at 11 months -> delete at 12 months unless they log back in | Full deletion |
| Applications | 24 months from application date | Anonymized (candidate_id nulled, aggregate stats kept) |
| Resumes (files) | Deleted when candidate deletes account or 24 months after last update | Hard delete from S3/R2 |
| Scraped company data | Indefinite (public business info) | Refreshed or removed when stale |
| Scraped job data | 90 days after marked stale/closed | Hard delete |
| Outreach email history | 24 months | Anonymized |
| Audit logs | 3 years | Archived to cold storage |

## 17.4 Cookie & Tracking Policy

- **No third-party trackers**. No Google Analytics, no Facebook Pixel. We use Plausible or self-hosted analytics (privacy-first, no cookies needed).
- **Essential cookies only**: session token, CSRF token. No consent banner needed for these.
- **Optional cookie**: "Remember me" preference. Consent collected if used.
- **Candidate tracking on aggregated platform**: We track search queries and click events (first-party) for search quality improvement. Anonymized after 90 days.
- **No selling data**. Ever. Not to recruiters, not to advertisers, not to anyone.

---

# 18. OSS Licensing

## 18.1 License Choice: BSL 1.1 (Business Source License)

The open-source job board uses **BSL 1.1** (same approach as Sentry, MariaDB, CockroachDB, and HashiCorp).

**What this means:**

| Who | Can They Use It? | Details |
|-----|-----------------|---------|
| **Startups deploying for themselves** | Yes, completely free | Deploy, customize, use with no restrictions. This is 99% of users. |
| **Developers contributing** | Yes, fully open | All source code visible. PRs welcome. Fork freely. |
| **Competitors building a hosted job board service** | No, not without a commercial license | Cannot offer Kova-as-a-service or a competing hosted job board platform using our code. |
| **After change date (4 years)** | Converts to Apache 2.0 | Full open-source. Anyone can do anything. |

## 18.2 Why BSL Over MIT or AGPL

| License | Pros | Cons | Why Not |
|---------|------|------|---------|
| **MIT** | Maximum adoption | Competitors can fork, strip branding, host competing service | We lose our moat |
| **AGPL** | Forces code sharing for hosted versions | Scares enterprise legal teams, reduces adoption | Adoption matters more than enforcement |
| **BSL 1.1** | Open code, free for self-hosting, protects against competing services | Technically "source-available" not "open-source" by OSI definition | Best balance of adoption + protection |

## 18.3 "Powered by Kova" Requirement

BSL allows us to require the "Powered by Kova" badge on free deployments. This is critical for the flywheel:
- Every deployed job board becomes free marketing
- Candidates see "Powered by Kova" -> visit kova.sh -> sign up
- Companies see competitors using Kova -> deploy their own
- Badge can be removed only with a paid commercial license (future monetization lever)

---

# 19. Video Infrastructure

For v2 async video interviews and beyond.

## 19.1 Recording

| Aspect | Design |
|--------|--------|
| **Technology** | Browser MediaRecorder API (no third-party SDK needed for MVP). Records to WebM (VP9) or MP4 (H.264). |
| **UI** | Full-screen recording view. Question displayed at top. Timer countdown. Preview before submit. Re-record allowed (max 2 retries per question). |
| **Constraints** | Max 2 minutes per answer. Max 5 questions per interview. Total max ~10 min of video per interview. |
| **Fallback** | If browser doesn't support MediaRecorder (rare), fall back to written response for that question. |

## 19.2 Upload & Storage

```
Candidate records video in browser
  -> Chunks uploaded in real-time via tus.io protocol (resumable uploads)
  -> Stored in S3/R2: /interviews/{interview_id}/{question_index}.webm
  -> Upload confirmation triggers processing pipeline
```

| Aspect | Spec |
|--------|------|
| **Max file size** | ~50 MB per answer (2 min at 720p) |
| **Storage per interview** | ~250 MB max (5 questions) |
| **Storage cost** | R2: $0.015/GB/month. 10k interviews/month = ~2.5 TB = ~$37.50/month |
| **Retention** | 90 days after interview completion. Then hard delete. Company can download before expiry. |
| **Access control** | Signed URLs with 1-hour expiry. Only the candidate (their own video) and the company (for their job) can access. |

## 19.3 Processing Pipeline

```
Video uploaded to S3/R2
  -> Celery task enqueued: "process_interview_video"
  -> Worker picks up:
     1. Transcode to MP4 (H.264) if needed (for browser compatibility)
     2. Generate thumbnail (first frame)
     3. Extract audio track
     4. Send audio to transcription (Deepgram API — fast, cheap, accurate)
     5. Store transcript in interviews.responses[].transcript
     6. Send transcript to Claude for analysis:
        - Summarize the answer (2-3 sentences)
        - Score against the question's rubric (if provided)
        - Extract key talking points
        - Flag any concerns
     7. Update interview status to "completed" when all questions processed
     8. Notify company: "Interview completed for {candidate}"
```

## 19.4 Cost Estimates

| Component | Cost per Interview (5 questions) |
|-----------|--------------------------------|
| Storage (90 days) | ~$0.004 |
| Transcription (Deepgram) | ~$0.10 (10 min audio) |
| AI analysis (Claude Haiku) | ~$0.05 |
| Transcoding (if needed) | ~$0.02 |
| **Total** | **~$0.17 per interview** |

At 10k interviews/month: ~$1,700/month. Very manageable.

## 19.5 Future: AI Live Interviewer (v3)

For v3 AI live interviews, the infrastructure extends:
- **Real-time voice**: WebRTC connection to an AI agent (using Claude or similar with voice I/O)
- **Turn-based**: AI asks question (TTS) -> candidate speaks (STT) -> AI processes -> follow-up
- **Latency target**: < 2 seconds between candidate finishing and AI responding
- **Recording**: Full session recorded for review. Transcript generated in real-time.
- **Cost**: Higher per interview (~$1-2) due to real-time AI compute and voice APIs

---

# 20. Error Handling & Resilience

## 20.1 AI Service Degradation

Claude API is a critical dependency. When it's unavailable:

| Feature | With AI | Without AI (degraded) | Impact |
|---------|---------|----------------------|--------|
| **Job search** | AI re-ranking of results | Typesense full-text search only (still works, less smart) | Minor — search still works |
| **Resume parsing** | AI extracts structured profile in 10s | Candidate fills in form manually | Moderate — worse onboarding UX |
| **AI matching** | Full 5-factor scoring | Skill-overlap scoring only (SQL-based, no AI) | Moderate — scores are cruder |
| **Job description extraction** | AI parses unstructured career pages | Scraper stores raw HTML, queues for AI processing when available | Low — delayed not lost |
| **AI interviews** | AI conducts interview | "Interviews temporarily unavailable. Try again later." | High — feature offline |
| **Email personalization** | AI writes opening lines | Fall back to template-only personalization (merge fields, no AI copy) | Low |

**Implementation:**
```
try:
  result = await claude.complete(prompt)
except AIServiceError:
  log.warn("AI service unavailable, using fallback")
  result = fallback_method(input)
  queue_for_retry(original_task)  # Re-process when AI is back
```

- All AI calls have a 30-second timeout
- Circuit breaker: if > 50% of AI calls fail in 5 minutes, switch to degraded mode for 10 minutes before retrying
- Queue: failed AI tasks are queued and retried with exponential backoff (1min, 5min, 15min, 1hr)
- Alert: Slack notification to #alerts when degraded mode activates

## 20.2 Scraper Failure Modes

| Failure | Detection | Recovery |
|---------|-----------|----------|
| **Site blocks us (403/429)** | HTTP status code | Back off exponentially. Rotate proxy. If persistent, disable source and alert. |
| **Site layout changes** | AI extraction returns low-confidence results or empty fields | Flag source for review. Queue for manual scraper update. Existing data preserved. |
| **Site is down (5xx)** | HTTP status code | Retry with backoff. Skip after 3 failures. Auto-retry next scheduled run. |
| **Rate limited by external API** | 429 response with retry-after header | Respect retry-after. Reduce concurrency for that source. |
| **Proxy failure** | Connection timeout | Rotate to next proxy. Mark failed proxy for health check. |
| **Data quality drop** | AI quality score for scraped jobs drops below threshold | Alert. Pause source. Manual investigation. |

## 20.3 Database & Infrastructure Failures

| Component | Failure Mode | Mitigation |
|-----------|-------------|------------|
| **PostgreSQL** | Primary down | Use managed Postgres with automatic failover, or self-hosted with streaming replication. Read replicas available. RPO < 1 min. |
| **Redis** | Cache down | Application functions without cache (slower). Queue jobs are durable (Redis AOF persistence + Celery retry). Managed Redis providers handle failover automatically. |
| **Typesense** | Search down | Fall back to PostgreSQL full-text search (slower but functional). |
| **S3/R2** | Storage down | Extremely rare (11 nines durability). Resume uploads queue locally and retry. |
| **Vercel** | Frontend down | Cloudflare CDN serves cached pages. API on Hetzner is independent. |
| **Hetzner VPS** | API/workers down | Docker restart policies auto-restart crashed containers. Health check endpoints for monitoring. Systemd ensures Docker Compose services survive reboots. |

## 20.4 Queue Resilience

Celery tasks are the backbone of async processing. Failure handling:

| Mechanism | Configuration |
|-----------|--------------|
| **Retry** | Failed jobs retry 3 times with exponential backoff (1min, 5min, 15min) |
| **Dead letter queue** | After 3 retries, moved to DLQ for manual inspection |
| **Idempotency** | All queue processors are idempotent. Safe to retry without side effects. |
| **Monitoring** | Queue depth alerts: if pending jobs > 10,000, alert. If processing time > 5x normal, alert. |
| **Priority queues** | Application processing (user-facing) > match computation > scraping > outreach emails |

## 20.5 Graceful Degradation Summary

```
Full System (everything working):
  AI search + AI matching + AI resume parsing + AI interviews
  + Real-time scraping + Outreach + Video processing

Degraded Level 1 (AI partially down):
  Text search + SQL matching + Manual profile entry
  + Scraping queued + Outreach with templates + Video queued
  -> Users notice: "slightly less smart", no features fully offline

Degraded Level 2 (AI fully down):
  Text search + SQL matching + Manual profile entry
  + Scraping paused + Outreach paused + Interviews offline
  -> Core job search, apply, and board functionality still works
  -> Users notice: AI features unavailable, core flow intact

Degraded Level 3 (Database issues):
  Cached pages served by CDN
  -> Read-only mode. No new applications or signups.
  -> Rare. Auto-recovery expected in minutes.
```

## 20.6 Monitoring & Alerting

| What | Tool | Alert Threshold |
|------|------|----------------|
| **API errors** | Sentry | Error rate > 1% of requests |
| **API latency** | Axiom | P95 > 500ms for reads, > 2s for writes |
| **Queue depth** | Celery Flower dashboard + custom metric | Pending tasks > 10,000 |
| **Scraper health** | Custom dashboard | Any source error rate > 20% |
| **AI service** | Custom health check | > 10% failure rate in 5 min window |
| **Outreach deliverability** | Email provider dashboard + custom | Bounce rate > 5% on any domain |
| **Uptime** | Better Uptime or similar | Any service down > 2 min |
| **Disk/memory** | Docker / VPS metrics (Grafana, htop, or OTEL collector) | > 80% utilization |

All critical alerts route to Slack #alerts. P1 incidents page on-call via PagerDuty/Opsgenie.

---

# 21. Aggregated Platform Visibility Controls

Companies must have full control over whether and how their jobs appear on the aggregated platform (kova.sh).

## 21.1 Visibility Levels

| Level | Behavior | Who Uses This |
|-------|----------|---------------|
| **All Jobs** (default) | Every job on the board automatically appears on kova.sh. Maximum distribution. | Most companies — this is the whole value proposition of connecting. |
| **Selected Jobs** | Only jobs explicitly marked `show_on_platform=true` appear on kova.sh. Per-job toggle in board admin. | Companies that want some roles private (e.g., confidential exec search) while distributing others. |
| **None** | No jobs appear on kova.sh. Board operates in standalone mode. License key still works for analytics, AI matching for direct applicants, and future HR features. | Stealth-mode companies, companies using Kova board for its UX but not wanting public distribution. |

## 21.2 How It Works

### Board-Level Setting

```
Board Settings > Distribution

  [x] Show jobs on Kova aggregated platform
      ( ) All jobs (recommended — maximum candidate reach)
      ( ) Selected jobs only (choose per job)
      ( ) None (board-only mode)

  [x] Accept applications from Kova platform
      When candidates on kova.sh apply to your jobs,
      receive their applications on your board.
```

Configurable via:
- Board admin UI: Settings -> Distribution
- CLI: `kova board config set platform_visibility all_jobs|selected_jobs|none`
- API: `PATCH /board/config { "platform_visibility": "selected_jobs" }`
- Env var: `KOVA_PLATFORM_VISIBILITY=all_jobs` (initial setting, overridable via UI)

### Per-Job Toggle (when board is set to "Selected Jobs")

```
Job Editor > Distribution

  [x] Show on Kova platform
      This job will appear on kova.sh and be visible
      to all candidates searching for roles.
```

Configurable via:
- Board admin UI: toggle on each job card or in job editor
- CLI: `kova jobs update job_abc123 --show-on-platform true`
- API: `PATCH /jobs/job_abc123 { "show_on_platform": true }`

### Accept Platform Applications Toggle

Separate from visibility. A company might want their jobs visible (for brand awareness / SEO) but not accept applications through Kova — instead redirecting to their own application flow.

| Setting | Behavior |
|---------|----------|
| **Accept on** (default) | Candidates on kova.sh see "Apply with Kova" button. Application flows through to the board. |
| **Accept off** | Candidates on kova.sh see "Apply on company site" button. Redirects to the job's `apply_url` on the company's board. We track the click but not the outcome. |

## 21.3 Sync Protocol Impact

When visibility settings change:

```
Company sets platform_visibility = "none"
  -> Board sends sync event: board.visibility_changed { visibility: "none" }
  -> Cloud removes all jobs from this board from the Typesense search index
  -> Jobs remain in PostgreSQL (not deleted) with a flag `indexed=false`
  -> If company switches back to "all_jobs", jobs are re-indexed immediately
  -> Applications already received are not affected
```

When a specific job's `show_on_platform` is toggled off:

```
Job show_on_platform = false
  -> Board sends sync event: job.updated { show_on_platform: false }
  -> Cloud removes this job from Typesense search index
  -> Job remains in PostgreSQL with indexed=false
  -> Existing applications for this job are not affected
  -> Match computation skips this job for new candidates
```

## 21.4 Impact on Other Systems

| System | When visibility = none | When visibility = selected |
|--------|----------------------|--------------------------|
| **Aggregated search** | Company's jobs don't appear in search results | Only `show_on_platform=true` jobs appear |
| **AI matching** | No new matches computed for this company's jobs | Matches only computed for visible jobs |
| **Job alerts / digests** | Jobs excluded from candidate emails | Only visible jobs included |
| **Company profile on kova.sh** | Company page exists but shows "No public jobs" | Shows only visible jobs |
| **Scraping** | If company was previously scraped AND now has a board, scraped jobs are replaced by board status. No visibility = no listings. | Scraped jobs for same role are de-duped against board jobs. |
| **Analytics** | Board still gets analytics for direct traffic. No aggregated platform views. | Analytics split: direct vs. platform traffic for visible jobs only. |

## 21.5 Default & Incentive Design

Default is **all_jobs** because the flywheel depends on companies sharing their jobs on the platform. But we never force it. The incentive structure:

- Companies with `all_jobs` see a "Kova Distribution" badge on their board showing how many views/applies came from the platform.
- Companies with `none` see: "You're not distributing on Kova. Your jobs received 0 views from our 48k+ candidate network this week. Turn on distribution?"
- Gentle nudge, never annoying. Shown once per week max in the board dashboard.

---

# 22. Company Claiming & Profile Merging

When a scraped company deploys a Kova board, they need to "claim" their existing profile and merge data.

## 22.1 The Problem

Before a company deploys a board, they may already exist in our database because:
- We scraped their jobs from LinkedIn/Greenhouse/their careers page
- We scraped their company data from Crunchbase/AngelList
- We scraped their founders for outreach

When they deploy a board and connect, we need to merge the scraped identity with the real company, not create a duplicate.

## 22.2 Claiming Flow

```
Company deploys board and sets KOVA_API_KEY
  -> Board registers: POST /boards/register { company_name, website, ... }
  -> Cloud checks: does a company with this website domain already exist?

  IF MATCH FOUND (domain match):
    -> Auto-claim: link this board to the existing company record
    -> Company source changes from "scraped" to "connected"
    -> Company status changes to "converted"
    -> Scraped jobs for this company are marked as "superseded"
       (hidden from search, replaced by board's jobs going forward)
    -> Scraped company data (description, funding, etc.) preserved as fallback
       but company can now edit their profile via the board
    -> Founder outreach sequence for this company is auto-paused
    -> Notification to our admin: "Company {name} claimed their profile"

  IF NO MATCH:
    -> Create new company record with source = "connected"
    -> No merging needed

  IF AMBIGUOUS MATCH (multiple possible matches):
    -> Queue for manual review by platform admin
    -> Board functions immediately (new company record created)
    -> Admin merges records later if needed
```

## 22.3 Data Merge Rules

| Field | Rule |
|-------|------|
| **Name** | Use board-provided name (company knows their own name) |
| **Website** | Use board-provided (authoritative) |
| **Description** | Use board-provided if present, else keep scraped |
| **Logo** | Use board-provided if present, else keep scraped |
| **Industry, stage, funding** | Keep scraped data as defaults. Company can edit via profile. |
| **Employee count** | Use board-provided if present, else keep scraped |
| **Tech stack** | Merge: union of scraped and board-provided |
| **Founders** | Keep scraped founder records. Link to company membership if same email. |
| **Jobs** | Scraped jobs marked `superseded`. Board jobs are now the source of truth. |
| **Outreach history** | Preserved in outreach tables (historical record). Sequence paused. |
| **Analytics** | Scraped-era analytics preserved. New analytics start fresh for board-era. |

## 22.4 Profile Editing After Claiming

Once claimed, the company can edit their profile from:
- Board admin UI: Settings -> Company Profile
- Cloud dashboard: cloud.kova.sh -> Company Profile
- CLI: `kova board config set company.description "We build..."`
- API: `PATCH /companies/:id { description: "We build..." }`

Changes propagate to:
- The company profile page on kova.sh
- Job cards (company name, logo, stage badge)
- Search index (company attributes used in filtering)

---

# 23. Board Local Infrastructure

The OSS board needs to run independently. This means it needs its own database and email capability.

## 23.1 Board Database Options

The board needs persistent storage for jobs, applications, team members, and settings. The challenge: one-click deploy to Vercel (which has no persistent storage).

| Deploy Target | Database | How It Works |
|--------------|----------|-------------|
| **Vercel / Netlify** (serverless) | **Any hosted Postgres** (Neon, Supabase, Railway, RDS, etc.) | Serverless hosts have no persistent disk. Provide a `DATABASE_URL` pointing to any Postgres instance. |
| **Railway** | **Railway Postgres** | Railway offers one-click Postgres addon. Provisioned automatically. |
| **Docker (self-hosted)** | **Postgres** (compose service) | docker-compose includes Postgres. Zero config. Best for development and self-hosting. |
| **VPS (bare metal)** | **Postgres** (system package) | Standard `apt install postgresql`. Most control. |

**Why Postgres (not SQLite, not MongoDB, not anything else):**
- **Concurrent writes**: Multiple candidates applying simultaneously need proper write concurrency. SQLite's single-writer lock queues all writes — breaks at 50+ concurrent users.
- **Same engine everywhere**: Board and cloud both use Postgres. Same SQLAlchemy models. Same Alembic migrations. Same query patterns. Zero cognitive overhead.
- **Serverless compatible**: Postgres works on serverless via connection pooling (PgBouncer, or managed pooling from hosts like Neon/Supabase). Not an issue for traditional hosts.
- **Scale headroom**: Handles millions of rows and hundreds of concurrent connections effortlessly. No ceiling for any realistic board size.
- **No vendor lock**: It's just Postgres. Host it anywhere — your own server, Docker, any cloud provider's managed Postgres, or any serverless Postgres service.

**Setup flow:**
```
npx create-kova-board
  -> "Enter your Postgres connection string"
  -> DATABASE_URL=postgres://user:pass@host:5432/kova_board
  -> Or for Docker: "docker-compose up" (Postgres included, zero config)
  -> Board runs migrations on first boot -> ready.
```

For the simplest possible setup (local dev or small deploy):
```bash
docker-compose up   # Starts Postgres + the board. Done.
```

## 23.2 Board Email Infrastructure

The board needs to send transactional emails: application confirmations to candidates, team invite links, notification digests.

| Scenario | Email Provider | How |
|----------|---------------|-----|
| **Board connected to Kova Cloud** (has license key) | **Kova Cloud sends emails on behalf of the board** | Board tells cloud to send email via sync API. Cloud uses Resend. Sender: `notifications@kova.sh` or custom domain. Zero config for the company. |
| **Board without license key** (standalone mode) | **Company provides SMTP or Resend API key** | Set `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` env vars. Or `RESEND_API_KEY`. Fallback: no emails sent, all notifications are in-app only. |

**Default (connected board):** The board delegates email to Kova Cloud. This means:
- Zero email config for the company (huge DX win)
- Emails come from `noreply@kova.sh` (or company's custom domain if configured)
- Cloud handles deliverability, warming, bounce management
- Company can see sent emails in their board dashboard

**Standalone fallback:** If the company wants fully self-hosted email:
```env
# .env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=hiring@acme.com
SMTP_PASS=app-specific-password
EMAIL_FROM=hiring@acme.com
```

## 23.3 Board-Cloud Data Relationship

```
Board Local DB (PostgreSQL)                Kova Cloud DB (PostgreSQL)
+---------------------------+              +---------------------------+
| jobs (source of truth     |  -- sync --> | jobs (copy, indexed for   |
|  for this company's jobs) |              |  search if visible)       |
| applications (all apps    | <-- sync --  | applications (apps from   |
|  including from kova.sh)  |              |  aggregated platform)     |
| team_members (board auth) |              | company_memberships       |
| settings (theme, config)  |  -- sync --> | boards (config copy)      |
| sync_outbox (pending)     |              |                           |
+---------------------------+              +---------------------------+
```

The board's local DB is the **source of truth** for that company's data. Cloud holds a synced copy for the aggregated platform. If cloud goes down, the board keeps working. If the board goes down, cloud still shows the last-synced data.

---

# 24. SEO & Organic Growth

Kova needs organic traffic. Every job page, company page, and search result should rank in Google.

## 24.1 Job Pages SEO

Every job on kova.sh gets its own URL: `kova.sh/jobs/senior-backend-engineer-at-acme-abc123`

| SEO Element | Implementation |
|-------------|---------------|
| **URL structure** | `/jobs/{slugified-title}-at-{company}-{short-id}` — human-readable, keyword-rich |
| **Title tag** | `{Title} at {Company} | Kova` — e.g., "Senior Backend Engineer at Acme \| Kova" |
| **Meta description** | AI-generated summary from job description. 155 chars. Includes salary + location. |
| **Structured data (JSON-LD)** | `JobPosting` schema with title, description, salary, location, datePosted, employmentType, hiringOrganization. Google for Jobs picks this up. |
| **Open Graph / Twitter cards** | Rich preview when shared on social: company logo, title, salary, location. |
| **Server-side rendered** | Next.js SSR. Full HTML delivered to crawlers. No client-side-only rendering. |
| **Sitemap** | Auto-generated sitemap at `kova.sh/sitemap.xml`. Updated daily. Includes all active jobs and company pages. |
| **Canonical URLs** | If a job exists on kova.sh AND the company's board, kova.sh page has `rel=canonical` pointing to itself. Board page is separate (different domain). |

## 24.2 Company Pages SEO

Every company gets: `kova.sh/companies/{slug}`

Content: company description, funding stage, tech stack, employee count, open roles. Pulled from scraped or claimed data. Updated in real-time.

## 24.3 Search Landing Pages

Auto-generated landing pages for common searches:

```
kova.sh/remote-engineering-jobs
kova.sh/startup-jobs-nyc
kova.sh/series-a-startup-jobs
kova.sh/backend-engineer-jobs
kova.sh/jobs-at-yc-startups
```

These are programmatically generated from popular search queries and job categories. Each has unique content (intro text, filtered results, salary insights). Indexed by Google. Drive long-tail organic traffic.

## 24.4 Google for Jobs Integration

Google for Jobs scrapes `JobPosting` structured data and shows jobs directly in search results. This is free, high-intent traffic.

Requirements:
- Valid `JobPosting` JSON-LD on every job page
- `datePosted` and `validThrough` fields
- Accurate `jobLocation` or `jobLocationType: TELECOMMUTE`
- `baseSalary` when available
- Linked `hiringOrganization` with logo

## 24.5 OSS Board SEO

The OSS board also gets SEO benefits:
- Each job on the company's board is a separate page with `JobPosting` structured data
- Sitemap auto-generated at `careers.acme.com/sitemap.xml`
- `robots.txt` allows crawling by default
- This means company boards rank in Google too — "Acme careers" → their Kova board

---

# 25. Viral & Referral Mechanics

Organic growth beyond scraping and outreach.

## 25.1 Job Sharing

Every job card and job page has share buttons:

| Channel | Format |
|---------|--------|
| **Copy link** | One-click copy `kova.sh/jobs/senior-be-at-acme-abc123` |
| **Twitter/X** | Pre-formatted tweet: "{Company} is hiring a {Title}. {salary} {remote_tag}. Apply: {url}" |
| **LinkedIn** | Share with rich preview (Open Graph) |
| **WhatsApp / Telegram** | Direct share link with preview |
| **Email** | "Send to a friend" — opens email client with pre-filled subject + body |

**Tracked referrals**: Each share generates a unique link (`?ref=share_xyz`). We track:
- How many people clicked the shared link
- How many applied
- Source attribution in analytics ("12 applies came from social shares this week")

## 25.2 Candidate Referrals

Candidates can refer friends:

```
Candidate Dashboard > Refer a Friend
  -> Enter friend's email (or share a personal referral link)
  -> Friend signs up and creates profile
  -> Referrer gets a notification: "Your friend joined Kova!"
  -> If friend gets hired through Kova: referrer gets featured on leaderboard
     (no monetary reward in free phase — recognition only)
```

**Referral tracking**: `?ref=cand_{candidate_id}` in the invite link. Tracked in analytics.

## 25.3 "Powered by Kova" Flywheel

The BSL license requires "Powered by Kova" on free board deployments. This is a growth engine:

```
Candidate visits acme.com/careers (Kova board)
  -> Sees "Powered by Kova" footer link
  -> Clicks -> lands on kova.sh
  -> Discovers more jobs from other companies
  -> Signs up -> creates profile -> applies to multiple companies
  -> Each new candidate makes the platform more valuable for companies
```

**Measurement**: Track traffic from `?ref=board_{board_id}`. Attribute new signups to the referring board.

## 25.4 Company Referrals

Companies refer other companies:

```
Board Dashboard > Refer a Company
  -> Enter founder's name + email
  -> Kova sends a warm intro email: "{Company} uses Kova for their careers page.
     They thought you'd like it. Free, open-source, 5 min deploy."
  -> If referred company deploys: referring company gets featured as "Kova Community Member"
```

## 25.5 Content & Community

| Initiative | Description |
|-----------|-------------|
| **Salary transparency data** | Aggregate salary data from job postings into public reports. "Startup Salary Report 2026". Link-bait that drives traffic and press. |
| **Hiring benchmarks** | "Average time-to-hire at Series A startups: 34 days." Public data from platform (anonymized). |
| **GitHub community** | OSS repo is the community hub. Issues, discussions, PRs. Contributors get recognition. |
| **Blog** | Hiring tips, startup hiring playbooks, product updates. SEO-optimized content. |

---

# 26. Mobile Strategy

## 26.1 Approach: PWA First, Native Later

| Phase | Platform | Rationale |
|-------|----------|-----------|
| **Launch** | Progressive Web App (PWA) | Installable from browser. Push notifications. Offline support. No App Store review. Ships with web codebase — zero extra development. |
| **Post-PMF** | React Native or Flutter | If usage data shows mobile-heavy candidate base, invest in native. Reuse API layer. |

## 26.2 PWA Capabilities

| Feature | PWA Support |
|---------|------------|
| **Install to home screen** | Yes (Add to Home Screen prompt) |
| **Push notifications** | Yes (Web Push API + Service Worker) |
| **Offline search results** | Yes (Service Worker caches recent searches) |
| **Camera for video interviews** | Yes (MediaRecorder API) |
| **Resume upload** | Yes (file picker) |
| **Biometric auth** | Yes (WebAuthn — fingerprint/face on supporting devices) |

## 26.3 Mobile-Optimized Screens

All key screens are already designed mobile-first (Section 8). Specific mobile considerations:

| Screen | Mobile Optimization |
|--------|-------------------|
| **Job search** | Full-screen search bar. Swipeable job cards (swipe right = save, swipe left = skip). Infinite scroll. |
| **Job detail** | Bottom sheet that slides up from job card. "Apply" button fixed at bottom of screen. |
| **Candidate dashboard** | Tab navigation (Matches / Applications / Saved / Profile). Pull-to-refresh. |
| **Board admin** | Simplified mobile admin: review candidates (approve/reject swipe), view stats. Full management on desktop. |
| **Notifications** | Native-feeling notification center. Group by type. Quick actions inline. |

## 26.4 Performance Targets (Mobile)

| Metric | Target |
|--------|--------|
| **First Contentful Paint** | < 1.5s on 3G |
| **Largest Contentful Paint** | < 2.5s on 3G |
| **Time to Interactive** | < 3.5s on 3G |
| **Lighthouse score** | > 90 (Performance, Accessibility, Best Practices) |
| **Bundle size** | < 150KB initial JS (gzipped) |

---

# 27. Accessibility

## 27.1 Standards

- **WCAG 2.1 AA** compliance across all public-facing interfaces (kova.sh, OSS board, candidate portal)
- **Section 508** compliance for potential government/enterprise customers
- Automated testing with axe-core in CI pipeline. Every PR checked.

## 27.2 Implementation

| Area | Requirements |
|------|-------------|
| **Keyboard navigation** | All interactive elements reachable and operable via keyboard. Visible focus indicators. Logical tab order. Skip-to-content links. |
| **Screen readers** | All images have alt text. Form fields have labels. Dynamic content updates announced via ARIA live regions. Semantic HTML throughout (no div-soup). |
| **Color contrast** | Minimum 4.5:1 ratio for normal text, 3:1 for large text. Don't convey information by color alone (match scores use numbers + color). |
| **Motion** | Respect `prefers-reduced-motion`. No auto-playing animations. Disable parallax and transitions for users who prefer reduced motion. |
| **Text scaling** | All text renders correctly at 200% zoom. No horizontal scrolling at standard zoom levels. |
| **Forms** | Error messages associated with fields via `aria-describedby`. Inline validation with clear error text. |
| **Job cards** | Each job card is a single focusable element with meaningful aria-label: "Senior Backend Engineer at Acme, Remote, $150k-$200k, 94% match". |
| **Search** | Search results announced to screen readers: "12 results found for backend engineer". Filters are accessible dropdowns, not custom inaccessible components. |

## 27.3 Testing

| Level | Tool | When |
|-------|------|------|
| **Automated** | axe-core + Playwright | Every PR (CI) |
| **Manual** | Screen reader testing (VoiceOver, NVDA) | Monthly |
| **Audit** | Third-party accessibility audit | Before launch, then annually |

---

# 28. Testing Strategy

## 28.1 Testing Pyramid

```
          /  E2E Tests  \          ~10% of tests
         / (Playwright)   \        Critical user flows only
        /------------------\
       / Integration Tests   \     ~30% of tests
      / (API + DB, real deps) \    Every endpoint, every service boundary
     /------------------------\
    /      Unit Tests           \  ~60% of tests
   / (Vitest for TS, pytest     \  Business logic, utilities, helpers
  /  for Python)                 \
 /--------------------------------\
```

## 28.2 What Gets Tested

| Layer | Tool | What | Coverage Target |
|-------|------|------|----------------|
| **Unit (TypeScript)** | Vitest | Frontend components, UI logic, SDK client, CLI commands | 80%+ |
| **Unit (Python)** | pytest | API route handlers, matching algorithm, scraper parsers, AI prompt builders, data extraction, Pydantic models | 80%+ |
| **Integration (API)** | pytest + httpx (TestClient) | Every API endpoint against a real Postgres instance. Auth, RBAC, pagination, error cases. | 100% of endpoints |
| **Integration (Sync)** | pytest | Board-to-cloud sync protocol. Conflict resolution. Offline recovery. | All sync scenarios |
| **Integration (Queue)** | pytest + Celery test utils | Task processing: scraping, matching, email, AI. Retry logic. Dead letter queue. | All task types |
| **E2E (Web)** | Playwright | Critical flows: candidate search + apply, company deploy board + post job, admin moderate job. | Top 10 user flows |
| **E2E (CLI)** | Shell scripts + assertions | `kova jobs list`, `kova board init`, `kova login` — happy paths. | Core commands |
| **Visual regression** | Playwright screenshots | Key screens don't change unexpectedly. | Key pages |
| **Accessibility** | axe-core (in Playwright) | Every page passes WCAG 2.1 AA. | All public pages |
| **Load** | k6 | API handles 1000 req/s. Search handles 500 concurrent queries. | Pre-launch, then quarterly |

## 28.3 CI Pipeline

```
Every PR:
  1. Lint (ESLint, Prettier, Ruff for Python)
  2. Type check (tsc --noEmit)
  3. Unit tests (Vitest + pytest, parallel)
  4. Integration tests (spin up Postgres + Redis in CI, run API tests)
  5. Build all apps (catch build errors)
  6. Accessibility check (axe-core on built pages)
  7. Bundle size check (fail if > threshold)

Every merge to main:
  8. E2E tests (Playwright against staging)
  9. Deploy to staging (auto)

Release:
  10. E2E tests against staging (full suite)
  11. Deploy to production (manual approval)
```

## 28.4 Test Database

- CI uses a disposable Postgres instance (GitHub Actions service container)
- Each test suite gets a fresh database (migrations run before suite, truncate between tests)
- Test fixtures are minimal — just enough data to test the scenario
- No shared state between test files (parallel-safe)

---

# 29. Local Development Setup

## 29.1 Prerequisites

```
Required:
  - Node.js 20+
  - Python 3.11+
  - Docker (for Postgres, Redis, Typesense)
  - pnpm (package manager)

Optional:
  - Anthropic API key (for AI features — works without it, just no AI)
```

## 29.2 Getting Started

```bash
# Clone
git clone https://github.com/kova-sh/kova.git
cd kova

# Install TypeScript dependencies
pnpm install

# Install Python dependencies
uv sync  # or: pip install -e ".[dev]"

# Start infrastructure (Postgres, Redis, Typesense)
docker-compose up -d

# Run database migrations
uv run alembic upgrade head

# Seed with sample data (optional)
uv run python scripts/seed.py

# Start all apps in dev mode
pnpm dev          # Starts all Next.js apps
uv run uvicorn apps.api.main:app --reload --port 4000  # Start API
uv run celery -A apps.workers.main worker --loglevel=info  # Start workers

# Or use the convenience script:
./dev.sh          # Starts everything (infra + frontend + API + workers)
```

This starts:
- `localhost:3000` — Aggregated platform (apps/web)
- `localhost:3001` — OSS job board (apps/board)
- `localhost:3002` — Cloud dashboard (apps/cloud)
- `localhost:3003` — Admin dashboard (apps/admin)
- `localhost:4000` — FastAPI API (apps/api) + Swagger docs at `/docs`
- `localhost:5432` — PostgreSQL
- `localhost:6379` — Redis
- `localhost:8108` — Typesense

## 29.3 Environment Variables

```bash
# .env.local (auto-loaded by all apps)

# Database (auto-set by docker-compose)
DATABASE_URL=postgres://kova:kova@localhost:5432/kova_dev

# Redis
REDIS_URL=redis://localhost:6379

# Typesense
TYPESENSE_URL=http://localhost:8108
TYPESENSE_API_KEY=dev-key

# AI (optional — features degrade gracefully without it)
ANTHROPIC_API_KEY=sk-ant-...

# Email (optional — falls back to console logging in dev)
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=

# Object storage (optional — falls back to local ./uploads dir in dev)
S3_ENDPOINT=
S3_BUCKET=
S3_ACCESS_KEY=
S3_SECRET_KEY=
```

## 29.4 docker-compose.yml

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

  typesense:
    image: typesense/typesense:27.1
    ports: ["8108:8108"]
    environment:
      TYPESENSE_API_KEY: dev-key
      TYPESENSE_DATA_DIR: /data
    volumes:
      - tsdata:/data

volumes:
  pgdata:
  tsdata:
```

## 29.5 Developer Workflows

| Task | Command |
|------|---------|
| Start everything | `./dev.sh` |
| Start frontend apps only | `pnpm dev` |
| Start API only | `uv run uvicorn apps.api.main:app --reload` |
| Start workers only | `uv run celery -A apps.workers.main worker` |
| Run all tests | `pnpm test && uv run pytest` |
| Run TS tests | `pnpm test` |
| Run Python tests | `uv run pytest` |
| Run just board tests | `pnpm --filter board test` |
| Run just API tests | `uv run pytest apps/api/tests/` |
| Lint (TS) | `pnpm lint` |
| Lint (Python) | `uv run ruff check .` |
| Type check (TS) | `pnpm typecheck` |
| Type check (Python) | `uv run mypy apps/api/` |
| Create migration | `uv run alembic revision --autogenerate -m "description"` |
| Apply migrations | `uv run alembic upgrade head` |
| Reset database | `uv run python scripts/reset_db.py` |
| Generate SDKs from OpenAPI | `pnpm generate:sdk` (reads from `localhost:4000/openapi.json`) |
| Build all frontend | `pnpm build` |

---

# 30. API Error Format & Rate Limiting

## 30.1 Error Response Format

All API errors return a consistent JSON structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "salary_min must be a positive integer",
    "details": [
      {
        "field": "salary_min",
        "message": "must be a positive integer",
        "received": -5000
      }
    ],
    "request_id": "req_abc123def456"
  }
}
```

**Error codes:**

| HTTP Status | Code | When |
|------------|------|------|
| 400 | `VALIDATION_ERROR` | Invalid request body, missing required fields, type mismatches |
| 401 | `UNAUTHORIZED` | Missing or invalid API key / session token |
| 403 | `FORBIDDEN` | Valid auth but insufficient permissions for this action |
| 404 | `NOT_FOUND` | Resource doesn't exist or not accessible in this scope |
| 409 | `CONFLICT` | Duplicate application, email already registered, etc. |
| 422 | `UNPROCESSABLE` | Valid syntax but business rule violation (e.g., applying to archived job) |
| 429 | `RATE_LIMITED` | Too many requests. `Retry-After` header included. |
| 500 | `INTERNAL_ERROR` | Unexpected server error. `request_id` for debugging. |
| 503 | `SERVICE_UNAVAILABLE` | Dependent service down (AI, search). Includes degradation info. |

## 30.2 Rate Limiting

| Consumer | Limit | Window | Scope |
|----------|-------|--------|-------|
| **API key (standard)** | 1,000 requests | Per minute | Per key |
| **API key (board sync)** | 10,000 requests | Per minute | Per key |
| **Unauthenticated** | 60 requests | Per minute | Per IP |
| **Search endpoint** | 100 requests | Per minute | Per IP or key |
| **Application submit** | 20 applications | Per hour | Per candidate |
| **Resume upload** | 10 uploads | Per hour | Per candidate |
| **License key validation** | 60 requests | Per minute | Per key |

**Rate limit headers** (included on every response):
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1711648800
```

**When rate limited** (429 response):
```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Try again in 23 seconds.",
    "retry_after": 23
  }
}
```

**Implementation**: Redis sliding window counter. Key: `ratelimit:{identifier}:{window}`. Atomic increment + TTL.

---

# 31. Database Migration Strategy

## 31.1 Tool

**SQLAlchemy** for ORM + **Alembic** for migrations. Used across both the cloud platform and the OSS board (shared model package in `pypackages/kova-db/`).

## 31.2 Workflow

```
Developer changes models in pypackages/kova-db/models/
  -> Run: uv run alembic revision --autogenerate -m "add messages table"
  -> Alembic generates migration file in pypackages/kova-db/migrations/versions/
  -> Developer reviews the generated migration
  -> Commit migration file with the model change
  -> CI runs migrations against test DB to verify
  -> On deploy: migrations run automatically before app starts
```

## 31.3 Migration Rules

| Rule | Why |
|------|-----|
| **Migrations are forward-only** | No down migrations. If something goes wrong, write a new migration to fix it. Simpler, safer. |
| **Every migration must be backward-compatible** | The old version of the app must still work after the migration runs. This enables zero-downtime deploys. |
| **No data-destructive operations without review** | Dropping columns/tables requires explicit approval. Alembic autogenerate flags these. |
| **Migrations run in a transaction** | Each migration is atomic. If it fails, nothing changes. |
| **Shared model package** | Core models in `pypackages/kova-db/`. Board-specific models tagged. Cloud-specific models tagged. Alembic can scope migrations. |

## 31.4 OSS Board Migrations

The OSS board runs migrations automatically on startup:
```
Board boots up
  -> FastAPI lifespan event calls alembic.upgrade("head")
  -> If pending migrations: apply them
  -> If fresh database: run all migrations from scratch
  -> App starts serving requests
```

This means board updates (new versions) can include schema changes. The board handles them automatically — no manual migration step for the deployer.

---

# 32. Internationalization

## 32.1 Strategy: English First, i18n-Ready Architecture

| Phase | Scope | When |
|-------|-------|------|
| **Launch** | English only. All UI strings externalized (not hardcoded). | Day 1 |
| **Post-traction** | Add top 5 languages: Spanish, French, German, Portuguese, Japanese. | When we have significant non-English traffic |
| **Scale** | Community-contributed translations. 20+ languages. | When community is large enough |

## 32.2 Architecture

- All UI strings extracted to locale files: `locales/en.json`, `locales/es.json`, etc.
- Using `next-intl` (for Next.js apps) — supports server-side rendering of localized content
- URL structure: `kova.sh/en/jobs/...`, `kova.sh/es/jobs/...` (locale prefix)
- Default: English. Auto-detected from browser `Accept-Language` header. User can override.
- API responses are always in English (data is English). UI chrome is localized.
- Job descriptions stay in their original language (we don't auto-translate job content).
- Email templates: one per language. Template selection based on user's language preference.

## 32.3 What Gets Localized

| Localized | Not Localized |
|-----------|--------------|
| UI labels, buttons, navigation | Job titles and descriptions (company-authored content) |
| Error messages | API responses |
| Email subject lines and body templates | Company names, candidate names |
| Search placeholder text and filters | Scraped data |
| Notification text | Salary amounts (always in original currency) |
| Legal text (privacy policy, terms) | Log messages |

---

# 33. Employer Experience — Pipeline, Inbox & Activity

The employer side needs to go beyond "ATS Lite" into a real hiring workspace. This is what makes companies stay on Kova instead of switching to Greenhouse/Lever.

## 33.1 Hiring Pipeline (Kanban Board)

The core screen for any hiring manager or recruiter on the company side.

```
+------------------------------------------------------------------------+
| KOVA BOARD  /  Senior Backend Engineer  /  Pipeline     [+ Add Stage]  |
|                                                                         |
| APPLIED (12)    SCREENING (5)   INTERVIEW (3)   OFFER (1)   HIRED (0) |
| +-----------+   +-----------+   +-----------+   +-----------+          |
| | Sarah C.  |   | Alex M.   |   | Priya K.  |   | James L.  |          |
| | 96% match |   | 91% match |   | 88% match |   | 94% match |          |
| | 2h ago    |   | 1d ago    |   | 3d ago    |   | 5d ago    |          |
| +-----------+   +-----------+   +-----------+   +-----------+          |
| | David R.  |   | Chen W.   |   | Maria S.  |                         |
| | 93% match |   | 89% match |   | 85% match |                         |
| | 3h ago    |   | 2d ago    |   | 4d ago    |                         |
| +-----------+   +-----------+   +-----------+                          |
| | ...+10    |   | ...+3     |   |           |                          |
+------------------------------------------------------------------------+
```

**Features:**

| Feature | Description |
|---------|-------------|
| **Drag-and-drop** | Drag candidate cards between stages. Triggers stage change + activity log + candidate notification. |
| **Custom stages** | Companies can add/remove/rename/reorder stages per job or globally. Default: Applied → Screening → Interview → Offer → Hired/Rejected. |
| **Candidate cards** | Show: name, match score, headline, time in stage, unread messages indicator. Click to expand full profile. |
| **Bulk actions** | Select multiple candidates → bulk advance, bulk reject, bulk email. |
| **Filters** | Filter pipeline by: match score range, time in stage, source (direct/platform/referral), skills, has unread messages. |
| **Sort** | Sort within each column by: match score, newest first, time in stage. |
| **Rejected column** | Hidden by default. Toggle to show. Rejected candidates can be un-rejected (moved back). |
| **Pipeline per job** | Each job has its own pipeline. Switch between jobs via dropdown. |
| **Pipeline overview** | All-jobs view showing aggregate: total candidates per stage across all open roles. |

## 33.2 Candidate Detail View

Clicking a candidate card opens a full detail panel (side drawer or full page).

```
+------------------------------------------------------------------------+
| <- Back to Pipeline                               [Advance] [Reject]   |
|                                                                         |
| SARAH CHEN                                         Match: 96%          |
| Senior Backend Engineer | 8 years | Go, Python     [View Resume]      |
|                                                                         |
| TABS: [Profile] [Messages] [Activity] [Notes] [Scorecard] [Interview] |
|                                                                         |
| ┌── PROFILE TAB ──────────────────────────────────────────────────┐    |
| | Experience                                                       |    |
| | • Staff Engineer @ Stripe (2022–present)                         |    |
| | • Senior Engineer @ Datadog (2019–2022)                          |    |
| | • Backend Engineer @ Plaid (2017–2019)                           |    |
| |                                                                  |    |
| | Skills: Go (5/5), Python (4/5), PostgreSQL (5/5), Kafka (4/5)   |    |
| |                                                                  |    |
| | Match Breakdown                                                  |    |
| | Skills: 95% | Experience: 98% | Seniority: 100%                 |    |
| | Logistics: 90% | Salary: 92%                                    |    |
| └──────────────────────────────────────────────────────────────────┘    |
+------------------------------------------------------------------------+
```

**Tabs:**

| Tab | Content |
|-----|---------|
| **Profile** | Full candidate profile: experience, education, skills, match breakdown, resume download, LinkedIn link. |
| **Messages** | Threaded conversation with the candidate. Send messages (delivered via email + in-app). See read receipts. |
| **Activity** | Full timeline: when they applied, who viewed their profile, stage changes, messages sent, emails opened, interview scheduled, notes added. |
| **Notes** | Internal team notes (not visible to candidate). Pin important notes. Tag team members. |
| **Scorecard** | If interviews were conducted: structured scorecard with ratings per competency. AI pre-screen report if available. |
| **Interview** | Interview status: pending, completed, expired. View video responses. Read AI analysis. Schedule next round. |

## 33.3 Employer Inbox

A unified messaging hub for all candidate communication.

```
+------------------------------------------------------------------------+
| KOVA BOARD  /  Inbox                          [Compose] [Filter: All]  |
|                                                                         |
| +-------------------------------------------------------------------+ |
| | Sarah Chen — Senior BE         "Thanks for the update! I'm..."    | |
| | [unread] · 2h ago · 96% match                                     | |
| +-------------------------------------------------------------------+ |
| | Alex Martinez — Senior BE      "When would be a good time for..." | |
| | · 1d ago · 91% match                                              | |
| +-------------------------------------------------------------------+ |
| | Priya Kumar — Platform Eng     "I have a few questions about..."  | |
| | [unread] · 3d ago · 88% match                                     | |
| +-------------------------------------------------------------------+ |
|                                                                         |
| FILTERS: [All] [Unread (2)] [By Job ▼] [By Stage ▼]                   |
+------------------------------------------------------------------------+
```

**Features:**

| Feature | Description |
|---------|-------------|
| **Threaded conversations** | Each application has a message thread. All messages between company and candidate in one place. |
| **Compose** | Write messages to candidates. Rich text. Attach files. |
| **Email bridge** | Messages sent from Kova are delivered to the candidate's email. Candidate replies via email flow back into Kova's inbox. Uses `reply+{thread_id}@mail.kova.sh` for inbound routing. |
| **Templates** | Save and reuse message templates: "Interview scheduling", "Rejection (kind)", "Offer follow-up", etc. Merge fields: `{candidate_name}`, `{job_title}`, `{company_name}`. |
| **Bulk messaging** | Select multiple candidates → send same template to all (personalized per candidate). |
| **Read receipts** | See when the candidate opened the message (if via email: tracking pixel; if in-app: read_at timestamp). |
| **Unread count** | Badge on inbox icon showing total unread messages. Also shown on candidate cards in pipeline. |
| **Filters** | Filter by: unread, job, stage, date range. |
| **Search** | Full-text search across all message content. |

## 33.4 Employer Activity Feed

A real-time feed of everything happening across all hiring for this company.

```
+------------------------------------------------------------------------+
| KOVA BOARD  /  Activity                              [Filter: All]     |
|                                                                         |
| TODAY                                                                   |
| • Sarah Chen applied for Senior BE (96% match)              2h ago    |
| • AI screening complete for Alex Martinez — Recommended     3h ago    |
| • You moved Priya Kumar to Interview stage                  5h ago    |
| • James Liu accepted the offer for Platform Engineer!       6h ago    |
|                                                                         |
| YESTERDAY                                                              |
| • 4 new candidates applied for Senior Backend Engineer                 |
| • Chen Wang completed async video interview                           |
| • Your Senior BE posting hit 1,000 views                              |
| • AI detected 3 strong matches for your Frontend role                 |
+------------------------------------------------------------------------+
```

**Events tracked:**

| Event | Visibility |
|-------|-----------|
| Candidate applied | Company |
| Candidate moved to new stage | Company |
| Message sent/received | Company |
| AI screening completed | Company |
| AI match found (high score) | Company |
| Interview completed | Company |
| Offer accepted/declined | Company |
| Note added by team member | Company (internal) |
| Job posted/archived | Company |
| Job milestone (100 views, 500 views, etc.) | Company |
| Team member joined/left | Company |

## 33.5 Employer Email Integration

Companies can send emails directly from Kova. All email is tracked in the activity timeline.

| Feature | Description |
|---------|-------------|
| **Send from Kova** | Compose and send emails to candidates from within the platform. Delivered via SMTP. |
| **Email threading** | Replies from candidates are routed back into the message thread via inbound email parsing (`reply+{id}@mail.kova.sh`). |
| **Email templates** | Pre-built templates for common scenarios: rejection, advancement, interview scheduling, offer. Customizable per company. |
| **Sender identity** | Emails sent as `{user_name} via Kova <noreply@kova.sh>` by default. Companies can configure custom sending domain for white-label emails. |
| **Email tracking** | Open tracking (optional, configurable). Click tracking on links. Data feeds into activity timeline. |
| **Auto-emails** | Configurable auto-emails on stage changes: "When candidate moves to Rejected → send rejection template after 24h delay." |

---

# 34. Candidate Experience — Tracker, Inbox & Activity

Candidates need to feel in control of their job search. Kova should be the best job-tracking tool they've ever used.

## 34.1 Application Tracker (Kanban)

The candidate's view of all their applications across companies.

```
+------------------------------------------------------------------------+
| KOVA  /  My Applications                                [+ Apply]      |
|                                                                         |
| APPLIED (5)     IN REVIEW (2)   INTERVIEW (1)   OFFER (1)             |
| +-----------+   +-----------+   +-----------+   +-----------+          |
| | Acme Inc  |   | Foo Corp  |   | Bar Labs  |   | Qux Inc   |          |
| | Sr. BE    |   | Platform  |   | Staff Eng |   | Lead Eng  |          |
| | 3d ago    |   | 1w ago    |   | 2w ago    |   | 3d ago    |          |
| | 96% match |   | 91% match |   | 88% match |   | 94% match |          |
| +-----------+   +-----------+   +-----------+   +-----------+          |
| | Baz Ltd   |   | Waldo Co  |                                         |
| | Frontend  |   | Fullstack |                                         |
| | 5d ago    |   | 1w ago    |                                         |
| +-----------+   +-----------+                                          |
| ...                                                                     |
|                                                                         |
| REJECTED (2) — collapsed, click to expand                              |
+------------------------------------------------------------------------+
```

**Features:**

| Feature | Description |
|---------|-------------|
| **Auto-populated** | Applications submitted through Kova automatically appear on the tracker. No manual entry. |
| **Manual add** | Candidates can manually add applications made outside Kova (e.g., applied directly on company website). Track everything in one place. |
| **Real-time updates** | When a company moves the candidate to a new stage, the card moves automatically on the tracker. Push notification sent. |
| **Stage colors** | Visual color coding: blue (applied), yellow (in review), purple (interview), green (offer), gray (rejected). |
| **Time tracking** | Shows how long the candidate has been in each stage. Highlights stale applications (> 2 weeks with no movement). |
| **Notes** | Personal notes on each application (not visible to company). "Interviewer seemed enthusiastic", "Salary might be low". |
| **Archive** | Archive old/rejected applications. Clean up the board. Archived apps still visible via filter. |

## 34.2 Candidate Inbox

Messages from companies and system notifications in one place.

```
+------------------------------------------------------------------------+
| KOVA  /  Inbox                                   [Filter: All]         |
|                                                                         |
| +-------------------------------------------------------------------+ |
| | Bar Labs — Staff Engineer       "We'd love to schedule a..."      | |
| | [unread] · 2h ago                                                  | |
| +-------------------------------------------------------------------+ |
| | Acme Inc — Senior BE            "Thank you for applying..."       | |
| | · 3d ago                                                           | |
| +-------------------------------------------------------------------+ |
| | Kova (System)                   "3 new matches this week"         | |
| | · 5d ago                                                           | |
| +-------------------------------------------------------------------+ |
|                                                                         |
| FILTERS: [All] [Unread (1)] [Companies] [System]                      |
+------------------------------------------------------------------------+
```

**Features:**

| Feature | Description |
|---------|-------------|
| **Company messages** | Messages from hiring managers/recruiters at companies they applied to. |
| **Reply directly** | Reply to company messages from within Kova. Delivered via email to the company. |
| **System messages** | Match notifications, application updates, interview invitations, weekly digest summaries. |
| **Email integration** | Candidates receive messages in their email too. Replies flow back into Kova. |
| **Unread badge** | Unread count in the nav bar. Highlighted threads in the inbox. |
| **Search** | Full-text search across all messages. |

## 34.3 Candidate Activity Feed

A personal timeline of everything that's happened in their job search.

```
+------------------------------------------------------------------------+
| KOVA  /  Activity                                                      |
|                                                                         |
| TODAY                                                                   |
| • Bar Labs moved you to Interview stage for Staff Engineer   2h ago   |
| • New message from Bar Labs: "We'd love to schedule a..."   2h ago   |
| • 3 new job matches added to your feed                       6h ago   |
|                                                                         |
| THIS WEEK                                                              |
| • Acme Inc viewed your application for Senior BE             3d ago   |
| • You applied to Senior Backend Engineer at Acme Inc         3d ago   |
| • AI match: 96% for Senior BE at Acme Inc                   4d ago   |
| • You updated your profile (added Go, PostgreSQL)            5d ago   |
| • Weekly digest: 8 new matches, 2 applications viewed        7d ago   |
+------------------------------------------------------------------------+
```

**Events visible to candidate:**

| Event | Shown? | Notes |
|-------|--------|-------|
| Candidate applied | Yes | |
| Company viewed application | Yes | Shows "Acme viewed your application" — no specific person name |
| Candidate moved to new stage | Yes | Except: movement to "Rejected" is delayed 24h and shown gently |
| Message received | Yes | |
| New match found | Yes | Only for scores > 70 |
| Interview scheduled/completed | Yes | |
| Offer extended | Yes | |
| Profile updated | Yes | |
| Resume viewed by company | No | Too granular, could feel surveillance-like |
| Internal company notes | No | Never visible to candidate |
| Company team discussed candidate | No | Never visible |

## 34.4 Candidate Profile & Resume Management

The candidate can manage their profile, resume, and preferences all in one place.

| Feature | Description |
|---------|-------------|
| **Profile editor** | Edit all profile fields: headline, experience, education, skills, preferences. Changes trigger re-matching. |
| **Resume manager** | Upload multiple resume versions. Set a default. Use different resumes for different applications. |
| **Preference controls** | Job type, seniority, salary range, locations, remote preference, company stages, industries. Directly controls which matches appear. |
| **Profile visibility** | Toggle: "Show my profile to companies" — when off, candidates can still apply but won't appear in match lists. |
| **Profile completeness** | Progress bar: "Your profile is 85% complete. Add education to improve matches." Gamified nudges. |
| **Skill endorsements** | Future: verified skills via assessments or certifications. Verified skills get a badge and boost match scores. |

## 34.5 Shared Interaction Model

The messaging and activity systems are **two-sided** — the same data, different views.

```
Company sends message to candidate
  -> Stored in messages table (application_id, sender_type=company)
  -> Activity log entry: "Message sent to Sarah Chen" (company view)
  -> Activity log entry: "New message from Acme Inc" (candidate view)
  -> Notification: push + email to candidate
  -> Candidate sees it in their inbox
  -> Candidate replies -> same flow in reverse

Company moves candidate to Interview stage
  -> Application stage updated
  -> Activity log: "Sarah Chen moved to Interview" (company view)
  -> Activity log: "Acme moved you to Interview" (candidate view)
  -> Notification to candidate: "Update on your application at Acme"
  -> Candidate's tracker board auto-updates
```

The `activity_log.visibility` field controls what each side sees:
- `company_only`: Internal actions (notes, team discussions)
- `candidate_only`: Personal actions (profile updates, manual app tracking)
- `both`: Shared events (stage changes, messages)
- `internal`: Platform admin only (moderation, system events)
