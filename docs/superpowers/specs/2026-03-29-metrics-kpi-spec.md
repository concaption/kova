# Kova — Metrics, KPIs, and Analytics Dashboard Specification

## Document Version: 1.0 | Date: 2026-03-29

---

# Table of Contents

1. [North Star Metric](#1-north-star-metric)
2. [Metric Categories & Definitions](#2-metric-categories--definitions)
3. [Dashboard Specifications](#3-dashboard-specifications)
4. [Metric Collection Architecture](#4-metric-collection-architecture)
5. [Targets & Milestones](#5-targets--milestones)
6. [A/B Testing Framework](#6-ab-testing-framework)

---

# 1. North Star Metric

## 1.1 Definition

**North Star Metric: Active Connected Boards**

```
Active Connected Boards = COUNT(boards)
  WHERE boards.status = 'active'
  AND boards.last_sync_at > NOW() - INTERVAL '7 days'
  AND EXISTS (
    SELECT 1 FROM jobs
    WHERE jobs.board_id = boards.id
    AND jobs.status = 'active'
  )
```

An Active Connected Board is a company-deployed job board that has synced with Kova Cloud within the last 7 days and has at least one active job listing.

## 1.2 Why This Metric

Kova is a two-sided marketplace wedge. The long-term business model depends on converting free job board users into paid HR platform customers. The metric that best captures the health of the entire system is the number of companies actively using Kova to hire.

**Why not "Successful hires through the platform"?**
Hires are a lagging indicator. A company might use Kova for months before making their first hire. By the time hire data is available, it is too late to course-correct on growth. Additionally, hire tracking depends on companies updating application stages to "hired", which many will not do consistently in the early months. It is hard to measure and easy to undercount.

**Why not "Candidates registered"?**
Candidates are the demand side. Without companies posting real jobs, candidate registrations are hollow. A marketplace with 100k candidates and zero real jobs is worthless. Supply must lead demand in Kova's flywheel.

**Why not "Jobs posted"?**
Jobs are a component of supply, but scraped jobs are low-quality and unverifiable. A platform with 50k scraped jobs and zero connected boards is not growing — it is just a scraper. Connected boards represent genuine company commitment.

**Why Active Connected Boards works:**

| Signal | What It Proves |
|--------|---------------|
| Company deployed the board | They invested setup time (5-10 minutes) — genuine interest |
| Board synced within 7 days | They have not abandoned it — ongoing engagement |
| At least one active job | They are actually hiring — real supply for candidates |
| Connected to Kova Cloud | They are in the ecosystem — visible to candidates, trackable for upsell |

Active Connected Boards is a **leading indicator** of everything downstream: job volume, candidate applications, matches, hires, and eventually upsell revenue. It is measurable in real-time, directly influenced by the team's work (scraping, outreach, product quality), and never ambiguous.

## 1.3 Supporting Metrics

The North Star is supported by three metric pillars:

```
                   Active Connected Boards
                   (North Star)
                          |
          +---------------+---------------+
          |               |               |
    Supply Health    Demand Health    Marketplace Health
    (Companies)      (Candidates)     (Matching)
```

Each pillar has its own set of metrics defined in Section 2.

---

# 2. Metric Categories & Definitions

## 2.1 Supply Side (Companies)

### Companies Discovered

**Definition:** Total number of unique companies added to the Kova database by automated scrapers or manual entry.

```
companies_discovered_total = COUNT(companies)

companies_discovered(period, source) = COUNT(companies)
  WHERE companies.created_at BETWEEN {period_start} AND {period_end}
  AND companies.source = {source}  -- 'crunchbase', 'yc', 'angellist', 'linkedin', 'producthunt', 'technews', 'github', 'twitter', 'manual'
```

**Granularity:** Daily, weekly, monthly. Broken down by source.

### Companies Contacted

**Definition:** Companies where at least one outreach email has been sent to a founder or hiring lead.

```
companies_contacted(period) = COUNT(DISTINCT companies.id)
  WHERE companies.status IN ('contacted', 'converted', 'declined')
  AND EXISTS (
    SELECT 1 FROM outreach_contacts oc
    JOIN founders f ON oc.founder_id = f.id
    JOIN email_events ee ON ee.contact_id = oc.id
    WHERE f.company_id = companies.id
    AND ee.type = 'sent'
    AND ee.created_at BETWEEN {period_start} AND {period_end}
  )
```

### Companies Converted

**Definition:** Companies that have deployed a board and connected it to Kova Cloud via license key.

```
companies_converted(period) = COUNT(companies)
  WHERE companies.status = 'converted'
  AND companies.updated_at BETWEEN {period_start} AND {period_end}

conversion_rate = companies_converted / companies_contacted * 100
```

### Active Boards

**Definition:** Boards that have synced within the last 7 days and have at least one active job. This is the North Star metric.

```
active_boards = COUNT(boards)
  WHERE boards.status = 'active'
  AND boards.last_sync_at > NOW() - INTERVAL '7 days'
  AND EXISTS (
    SELECT 1 FROM jobs
    WHERE jobs.board_id = boards.id
    AND jobs.status = 'active'
  )
```

### Jobs Posted

**Definition:** Total active jobs on the platform across all sources.

```
jobs_total = COUNT(jobs) WHERE jobs.status = 'active'

jobs_new(period) = COUNT(jobs)
  WHERE jobs.created_at BETWEEN {period_start} AND {period_end}

jobs_new_per_day = jobs_new(today) -- daily snapshot
jobs_new_per_week = jobs_new(last_7_days) -- rolling 7-day
```

### Jobs by Source

**Definition:** Breakdown of active jobs by their origin.

```
jobs_by_source(source) = COUNT(jobs)
  WHERE jobs.status = 'active'
  AND jobs.source = {source}  -- 'connected', 'scraped', 'manual'
```

### Connected vs. Scraped Ratio

**Definition:** The proportion of active jobs that come from connected boards versus scraped sources. This ratio tracks the flywheel's maturity.

```
connected_ratio = COUNT(jobs WHERE source = 'connected' AND status = 'active')
                  / COUNT(jobs WHERE status = 'active') * 100

scraped_ratio = 100 - connected_ratio
```

**Tracked over time as a time-series** to compare against targets (Month 1: 5% connected, Month 6: 30%, Month 12: 60%).

---

## 2.2 Demand Side (Candidates)

### Candidates Registered

**Definition:** Total users who have created a candidate account.

```
candidates_registered_total = COUNT(candidates)

candidates_registered(period) = COUNT(candidates)
  WHERE candidates.created_at BETWEEN {period_start} AND {period_end}
```

### Profiles Completed

**Definition:** Candidates who have filled in sufficient profile data to receive meaningful matches. A profile is "complete" when `profile_completeness >= 70`.

```
profiles_completed = COUNT(candidates)
  WHERE candidates.profile_completeness >= 70

profile_completion_rate = profiles_completed / candidates_registered_total * 100
```

**Profile completeness scoring** (0-100):

| Component | Points | Condition |
|-----------|--------|-----------|
| Resume uploaded | 25 | `resume_url IS NOT NULL` |
| At least 3 skills | 15 | `COUNT(candidate_skills) >= 3` |
| At least 1 experience entry | 15 | `COUNT(candidate_experiences) >= 1` |
| Preferences set (roles + location) | 15 | `preferences->>'roles' IS NOT NULL AND (preferences->>'locations' IS NOT NULL OR preferences->>'remote_ok' = 'true')` |
| Headline set | 10 | `headline IS NOT NULL AND LENGTH(headline) > 10` |
| Education added | 10 | `COUNT(candidate_education) >= 1` |
| LinkedIn connected | 5 | `linkedin_url IS NOT NULL` |
| Portfolio/GitHub linked | 5 | `portfolio_url IS NOT NULL OR github_url IS NOT NULL` |

```
profile_completeness = SUM(points for each satisfied condition)
```

### Active Candidates

**Definition:** Candidates who have performed a search or submitted an application within the last 30 days.

```
active_candidates = COUNT(DISTINCT candidates.id)
  WHERE (
    EXISTS (
      SELECT 1 FROM analytics_events ae
      WHERE ae.user_id = candidates.user_id
      AND ae.event_name IN ('job.searched', 'job.viewed')
      AND ae.timestamp > NOW() - INTERVAL '30 days'
    )
    OR EXISTS (
      SELECT 1 FROM applications a
      WHERE a.candidate_id = candidates.id
      AND a.applied_at > NOW() - INTERVAL '30 days'
    )
  )
```

### Applications Submitted

**Definition:** Total applications across the platform.

```
applications_total = COUNT(applications)

applications_per_candidate_avg = COUNT(applications)
  / COUNT(DISTINCT applications.candidate_id)
```

### Application-to-Interview Rate

**Definition:** Percentage of applications that progress to the interview stage.

```
application_to_interview_rate = COUNT(applications WHERE stage IN ('interview', 'offer', 'hired'))
  / COUNT(applications) * 100
```

### Candidate Engagement

**Definition:** Unique active candidates segmented by recency.

```
DAU = COUNT(DISTINCT user_id)
  FROM analytics_events
  WHERE user_id IN (SELECT user_id FROM candidates)
  AND timestamp::date = CURRENT_DATE

WAU = COUNT(DISTINCT user_id)
  FROM analytics_events
  WHERE user_id IN (SELECT user_id FROM candidates)
  AND timestamp > NOW() - INTERVAL '7 days'

MAU = COUNT(DISTINCT user_id)
  FROM analytics_events
  WHERE user_id IN (SELECT user_id FROM candidates)
  AND timestamp > NOW() - INTERVAL '30 days'

stickiness = DAU / MAU * 100  -- higher = more engaged user base
```

---

## 2.3 Marketplace Health

### Jobs per Candidate (Supply/Demand Ratio)

**Definition:** Ratio of active jobs to active candidates. Indicates whether the marketplace is supply-constrained or demand-constrained.

```
jobs_per_candidate = COUNT(jobs WHERE status = 'active')
  / NULLIF(active_candidates, 0)
```

**Interpretation:**
- Ratio > 5.0: Supply-heavy. Too many jobs per candidate. Focus on candidate acquisition.
- Ratio 1.0 - 5.0: Healthy range for a job marketplace.
- Ratio < 1.0: Demand-heavy. Candidates are competing for limited jobs. Focus on company acquisition.

### Average Match Score

**Definition:** The mean AI match score across all computed matches.

```
avg_match_score = AVG(matches.score)
  WHERE matches.computed_at > NOW() - INTERVAL '30 days'

avg_match_score_applied = AVG(applications.match_score)
  WHERE applications.applied_at > NOW() - INTERVAL '30 days'
  AND applications.match_score IS NOT NULL
```

**Interpretation:** If average match scores for applied candidates are consistently below 50, the matching algorithm needs recalibration or the candidate/job pool has a fundamental skills mismatch.

### Apply Rate

**Definition:** Percentage of job views that result in an application.

```
apply_rate = SUM(job_analytics.applies)
  / NULLIF(SUM(job_analytics.views), 0) * 100
  WHERE job_analytics.date BETWEEN {period_start} AND {period_end}
```

**Healthy range:** 2-8%. Below 2% suggests poor job quality or mismatch. Above 8% suggests candidates are spray-applying indiscriminately.

### Time to First Application

**Definition:** Median time between a job being posted and receiving its first application.

```
time_to_first_application = MEDIAN(
  first_app.applied_at - jobs.created_at
)
WHERE first_app = (
  SELECT MIN(applied_at) FROM applications
  WHERE applications.job_id = jobs.id
)
AND jobs.created_at BETWEEN {period_start} AND {period_end}
```

**Target:** Under 48 hours for connected board jobs. Under 72 hours for scraped jobs.

### Application Velocity per Job

**Definition:** Average number of applications received per active job per week.

```
application_velocity = COUNT(applications WHERE applied_at > NOW() - INTERVAL '7 days')
  / NULLIF(COUNT(jobs WHERE status = 'active'), 0)
```

### Hiring Funnel

**Definition:** Conversion rates between each stage of the hiring pipeline.

```
funnel_posted    = COUNT(jobs WHERE status = 'active' AND created_at BETWEEN {start} AND {end})
funnel_viewed    = COUNT(DISTINCT job_id FROM job_analytics WHERE views > 0 AND date BETWEEN {start} AND {end})
funnel_applied   = COUNT(DISTINCT job_id FROM applications WHERE applied_at BETWEEN {start} AND {end})
funnel_interview = COUNT(DISTINCT job_id FROM applications WHERE stage IN ('interview','offer','hired') AND updated_at BETWEEN {start} AND {end})
funnel_offer     = COUNT(DISTINCT job_id FROM applications WHERE stage IN ('offer','hired') AND updated_at BETWEEN {start} AND {end})
funnel_hired     = COUNT(DISTINCT job_id FROM applications WHERE stage = 'hired' AND updated_at BETWEEN {start} AND {end})
```

**Stage-to-stage conversion rates:**

```
posted_to_viewed_rate    = funnel_viewed / NULLIF(funnel_posted, 0) * 100
viewed_to_applied_rate   = funnel_applied / NULLIF(funnel_viewed, 0) * 100
applied_to_interview_rate = funnel_interview / NULLIF(funnel_applied, 0) * 100
interview_to_offer_rate  = funnel_offer / NULLIF(funnel_interview, 0) * 100
offer_to_hired_rate      = funnel_hired / NULLIF(funnel_offer, 0) * 100
overall_conversion       = funnel_hired / NULLIF(funnel_posted, 0) * 100
```

---

## 2.4 Outreach

### Email Volume and Delivery

```
emails_sent(period)      = COUNT(email_events WHERE type = 'sent' AND created_at BETWEEN {start} AND {end})
emails_delivered(period)  = COUNT(email_events WHERE type = 'delivered' AND created_at BETWEEN {start} AND {end})
emails_opened(period)     = COUNT(email_events WHERE type = 'opened' AND created_at BETWEEN {start} AND {end})
emails_clicked(period)    = COUNT(email_events WHERE type = 'clicked' AND created_at BETWEEN {start} AND {end})
emails_replied(period)    = COUNT(email_events WHERE type = 'replied' AND created_at BETWEEN {start} AND {end})
emails_bounced(period)    = COUNT(email_events WHERE type = 'bounced' AND created_at BETWEEN {start} AND {end})

delivery_rate = emails_delivered / NULLIF(emails_sent, 0) * 100
open_rate     = emails_opened / NULLIF(emails_delivered, 0) * 100
click_rate    = emails_clicked / NULLIF(emails_delivered, 0) * 100
reply_rate    = emails_replied / NULLIF(emails_delivered, 0) * 100
bounce_rate   = emails_bounced / NULLIF(emails_sent, 0) * 100
```

### Emails Converted

**Definition:** An outreach contact whose status transitions to `converted` (they deployed a board).

```
emails_converted(period) = COUNT(DISTINCT outreach_contacts.id)
  WHERE outreach_contacts.status = 'converted'
  AND outreach_contacts.created_at BETWEEN {start} AND {end}

outreach_conversion_rate = emails_converted / NULLIF(COUNT(DISTINCT outreach_contacts WHERE status != 'bounced'), 0) * 100
```

### Sequence Conversion Rates

**Definition:** Per-sequence performance from first touch to board deployment.

```
sequence_conversion_rate(sequence_id) =
  COUNT(outreach_contacts WHERE sequence_id = {seq} AND status = 'converted')
  / NULLIF(COUNT(outreach_contacts WHERE sequence_id = {seq} AND status NOT IN ('bounced')), 0) * 100
```

### Bounce Rate per Sending Domain

```
bounce_rate_by_domain(domain) =
  COUNT(email_events ee
    JOIN outreach_contacts oc ON ee.contact_id = oc.id
    WHERE ee.type = 'bounced'
    AND ee.metadata->>'sending_domain' = {domain}
    AND ee.created_at BETWEEN {start} AND {end}
  )
  / NULLIF(COUNT(... WHERE ee.type = 'sent' AND same filters), 0) * 100
```

**Alert threshold:** Bounce rate > 5% on any domain triggers an alert and pauses sending from that domain.

### Unsubscribe Rate

```
unsubscribe_rate(period) =
  COUNT(outreach_contacts WHERE status = 'unsubscribed' AND updated_at BETWEEN {start} AND {end})
  / NULLIF(emails_delivered(period), 0) * 100
```

**Alert threshold:** Unsubscribe rate > 2% triggers sequence review.

### Best Performing Sequences and Templates

**Definition:** Rank sequences by conversion rate and identify the top-performing email template at each step by open rate and reply rate.

```
-- Rank sequences
SELECT
  os.id,
  os.name,
  COUNT(oc.id) FILTER (WHERE oc.status = 'converted') AS conversions,
  COUNT(oc.id) FILTER (WHERE oc.status = 'converted')::float
    / NULLIF(COUNT(oc.id) FILTER (WHERE oc.status NOT IN ('bounced')), 0) * 100
    AS conversion_rate
FROM outreach_sequences os
JOIN outreach_contacts oc ON oc.sequence_id = os.id
GROUP BY os.id
ORDER BY conversion_rate DESC;

-- Rank templates per step (stored in outreach_sequences.steps JSONB)
-- Templates are A/B variants within each step
-- Ranked by: reply_rate for final steps, open_rate for initial steps
```

---

## 2.5 Scraping

### Companies Discovered per Day

```
companies_discovered_daily(date, source) = COUNT(companies)
  WHERE companies.created_at::date = {date}
  AND companies.source = 'scraped'
  -- Further filtered by scraping_jobs.source for granular source attribution
```

### Jobs Scraped per Day

```
jobs_scraped_daily(date, source) = COUNT(jobs)
  WHERE jobs.source = 'scraped'
  AND jobs.first_seen_at::date = {date}
```

### Scraper Success Rate per Source

**Definition:** Percentage of scraping jobs that completed successfully.

```
scraper_success_rate(source) =
  COUNT(scraping_jobs WHERE source = {source} AND status = 'completed')
  / NULLIF(COUNT(scraping_jobs WHERE source = {source} AND status IN ('completed', 'failed')), 0) * 100
```

**Measured over:** Last 24 hours (real-time health), last 7 days (trend).

**Alert thresholds:**
- Green: >= 95%
- Yellow: 80-95%
- Red: < 80%

### Data Quality Score Distribution

**Definition:** Distribution of job quality scores (from Section 16.1 of the product spec) for scraped jobs.

```
quality_distribution = HISTOGRAM(
  SELECT quality_score FROM jobs
  WHERE source = 'scraped'
  AND created_at > NOW() - INTERVAL '7 days'
  -- Buckets: 0-19 (rejected), 20-39 (low), 40-59 (review), 60-79 (acceptable), 80-100 (high)
)

avg_quality_score = AVG(quality_score)
  FROM jobs WHERE source = 'scraped'
  AND created_at > NOW() - INTERVAL '7 days'
```

### Stale Job Detection Rate

**Definition:** Percentage of scraped jobs that are detected as stale (404, filled, expired) on re-check.

```
stale_detection_rate =
  COUNT(jobs WHERE source = 'scraped' AND status = 'stale' AND updated_at > NOW() - INTERVAL '7 days')
  / NULLIF(COUNT(jobs WHERE source = 'scraped' AND (status = 'active' OR (status = 'stale' AND updated_at > NOW() - INTERVAL '7 days'))), 0) * 100
```

**Healthy range:** 5-15% per weekly check. Above 20% suggests the source is degrading or scraping frequency is too low.

---

## 2.6 Platform Health

### API Latency

**Definition:** Response time percentiles for API requests, measured server-side from request received to response sent.

```
api_latency_p50 = PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY response_time_ms)
  FROM api_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'

api_latency_p95 = PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY response_time_ms)
  FROM api_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'

api_latency_p99 = PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY response_time_ms)
  FROM api_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'
```

**Thresholds:**

| Percentile | Green | Yellow | Red |
|-----------|-------|--------|-----|
| P50 | < 100ms | 100-200ms | > 200ms |
| P95 | < 500ms | 500-1000ms | > 1000ms |
| P99 | < 2000ms | 2000-5000ms | > 5000ms |

### API Error Rate

```
api_error_rate =
  COUNT(api_request_logs WHERE status_code >= 500 AND timestamp > NOW() - INTERVAL '5 minutes')
  / NULLIF(COUNT(api_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'), 0) * 100
```

**Thresholds:** Green < 0.5%, Yellow 0.5-1%, Red > 1%.

### Search Latency

**Definition:** Time for Typesense to return search results, measured from query sent to results received.

```
search_latency_p50 = PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY search_time_ms)
  FROM search_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'

search_latency_p95 = PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY search_time_ms)
  FROM search_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'
```

**Target:** P50 < 50ms, P95 < 200ms (per product spec: search results in < 200ms).

### Uptime

```
uptime_percentage(period) =
  (total_minutes_in_period - downtime_minutes) / total_minutes_in_period * 100

-- Downtime = period where health check endpoint returns non-200
-- Measured per service: API, web frontend, search, workers
```

**Target:** 99.9% (allows ~43 minutes downtime per month).

### Queue Depth and Processing Time

```
queue_depth = COUNT(celery_tasks WHERE status = 'pending')

queue_depth_by_priority = COUNT(celery_tasks WHERE status = 'pending')
  GROUP BY priority  -- 'critical' (applications), 'high' (matching), 'normal' (scraping), 'low' (outreach)

avg_processing_time = AVG(completed_at - enqueued_at)
  FROM celery_tasks WHERE status = 'completed'
  AND completed_at > NOW() - INTERVAL '5 minutes'

dead_letter_count = COUNT(celery_tasks WHERE status = 'dead_letter')
```

**Alert thresholds:**

| Metric | Green | Yellow | Red |
|--------|-------|--------|-----|
| Queue depth (total) | < 1,000 | 1,000-10,000 | > 10,000 |
| Avg processing time | < 30s | 30s-120s | > 120s |
| Dead letter count (24h) | < 10 | 10-100 | > 100 |

### AI Service Latency and Error Rate

```
ai_latency_p50 = PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY response_time_ms)
  FROM ai_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'

ai_latency_p95 = PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY response_time_ms)
  FROM ai_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'

ai_error_rate =
  COUNT(ai_request_logs WHERE status = 'error' AND timestamp > NOW() - INTERVAL '5 minutes')
  / NULLIF(COUNT(ai_request_logs WHERE timestamp > NOW() - INTERVAL '5 minutes'), 0) * 100
```

**Thresholds:** Error rate > 10% in a 5-minute window triggers circuit breaker (per product spec Section 20.1). AI latency P95 > 30s triggers alert.

---

## 2.7 Revenue Readiness (Future)

These metrics identify companies likely to convert to the paid HR platform.

### Companies at Upsell Threshold

**Definition:** Companies that have grown enough to need full HR tooling.

```
companies_at_upsell_threshold = COUNT(companies)
  WHERE companies.status = 'converted'
  AND companies.employee_count >= 50
  AND companies.created_at < NOW() - INTERVAL '6 months'
  AND EXISTS (
    SELECT 1 FROM boards
    WHERE boards.company_id = companies.id
    AND boards.status = 'active'
    AND boards.last_sync_at > NOW() - INTERVAL '7 days'
  )
```

### Feature Usage Predicting Upgrade

**Definition:** Behavioral signals that correlate with readiness for paid HR tooling.

```
high_volume_hiring_companies = COUNT(DISTINCT companies.id)
  WHERE (
    SELECT COUNT(*) FROM jobs
    WHERE jobs.company_id = companies.id
    AND jobs.status = 'active'
  ) >= 10

team_growth_companies = COUNT(DISTINCT companies.id)
  WHERE (
    SELECT COUNT(*) FROM company_memberships
    WHERE company_memberships.company_id = companies.id
    AND company_memberships.accepted_at IS NOT NULL
  ) >= 5

heavy_pipeline_companies = COUNT(DISTINCT companies.id)
  WHERE (
    SELECT COUNT(*) FROM applications a
    JOIN jobs j ON a.job_id = j.id
    WHERE j.company_id = companies.id
    AND a.applied_at > NOW() - INTERVAL '30 days'
  ) >= 50
```

**Upsell readiness score** (0-100):

| Signal | Points |
|--------|--------|
| Employee count >= 50 | 20 |
| Active for 6+ months | 15 |
| 10+ active jobs | 15 |
| 5+ team members on Kova | 15 |
| 50+ applications/month | 10 |
| Uses interview feature | 10 |
| Uses Slack integration | 5 |
| Uses API/webhooks | 5 |
| Multiple hiring managers | 5 |

```
upsell_readiness_score = SUM(points for each satisfied condition)
```

Companies with score >= 60 enter the upsell pipeline.

---

# 3. Dashboard Specifications

## 3.1 Internal Ops Dashboard (admin.kova.sh)

Accessible to platform admins only. Authenticated via magic link + mandatory TOTP MFA.

### 3.1.1 Dashboard Home

**Layout:** Full-width page. Top row of KPI cards, then chart sections, then data tables.

**Global controls:**
- Date range picker (preset: Today, Last 7 days, Last 30 days, Last 90 days, Custom range)
- Source filter (All, Connected, Scraped, Manual)
- Company stage filter (All, Seed, Series A, Series B, Series C, Growth)
- Auto-refresh toggle (default: on, every 60 seconds)

**Row 1: KPI Cards (6 cards, equal width)**

| Card | Value | Subtext | Trend |
|------|-------|---------|-------|
| Active Boards (North Star) | `623` | `+12 this week` | Sparkline (last 30 days) |
| Total Jobs | `12,847` | `+187 today` | Sparkline |
| Total Candidates | `48,392` | `+923 today` | Sparkline |
| Applications Today | `3,421` | `vs 2,847 yesterday (+20.2%)` | Sparkline |
| Connected Ratio | `31.4%` | `Target: 30% (Month 6)` | Sparkline |
| Outreach Conversion | `5.9%` | `Discovered -> Deployed` | Sparkline |

**Row 2: Growth Charts (2 charts, 50/50 split)**

Left chart: **Supply Growth** (stacked area chart)
- X-axis: Date (daily for < 30 days, weekly for > 30 days)
- Y-axis: Count
- Series: New companies discovered (gray), Companies contacted (blue), Companies converted (green), Active boards (dark green)
- Tooltip shows exact values on hover

Right chart: **Demand Growth** (stacked area chart)
- X-axis: Date
- Y-axis: Count
- Series: New candidates registered (gray), Profiles completed (blue), Active candidates (green), Applications submitted (teal)

**Row 3: Marketplace Health (3 charts, 33/33/33 split)**

Left: **Connected vs. Scraped Ratio** (area chart, percentage stacked)
- Shows the connected/scraped ratio over time
- Target line overlay showing the expected trajectory (5% -> 30% -> 60%)

Center: **Hiring Funnel** (horizontal funnel/bar chart)
- Bars: Posted -> Viewed -> Applied -> Interview -> Offer -> Hired
- Conversion rate shown between each bar
- Filterable by date range and source

Right: **Apply Rate Trend** (line chart)
- Daily apply rate (applies / views * 100)
- 7-day moving average overlay
- Horizontal lines at 2% (floor) and 8% (ceiling)

**Row 4: Conversion Funnel (full width)**

```
+--------+    +----------+    +---------+    +----------+    +---------+
|Discovered|-->|Contacted |-->| Replied |-->| Deployed |-->|  Active  |
| 14,382  |   |  8,291   |   |  1,204  |   |    847   |   |    623   |
|         |   | (57.7%)  |   | (14.5%) |   | (70.3%)  |   | (73.6%) |
+---------+   +----------+   +---------+   +----------+   +---------+
```

Full-width horizontal funnel. Each stage shows absolute count and conversion rate from the previous stage. Clickable to drill into the list of companies at each stage.

**Row 5: Activity Tables (2 tables, 50/50 split)**

Left: **Recent Board Deployments** (table, last 20)
- Columns: Company, Founder, Source, Board URL, Deployed At, Jobs Count
- Row click opens company detail

Right: **Recent High-Match Applications** (table, last 20, score >= 85)
- Columns: Candidate, Job Title, Company, Match Score, Applied At
- Row click opens application detail

### 3.1.2 Scraper Management Screen

**Top row: Source Health Cards (1 per source)**

Each card shows:
- Source name and icon (Crunchbase, LinkedIn, YC, etc.)
- Status indicator: Green (healthy), Yellow (degraded), Red (failing)
- Last successful run timestamp
- Success rate (last 24h): e.g., `96.2%`
- Companies found today: e.g., `+42`
- Jobs scraped today: e.g., `+187`

**Main content: Scraping Jobs Table**
- Columns: Source, Target URL, Company, Status (pending/running/completed/failed), Started At, Duration, Error (if failed)
- Filters: Source, Status, Date range
- Actions: Retry failed, Pause source, Resume source

**Bottom: Data Quality Panel**
- Histogram of quality scores for jobs scraped in selected period
- Buckets: 0-19 (red, auto-rejected), 20-39 (orange, low), 40-59 (yellow, needs review), 60-79 (light green, acceptable), 80-100 (green, high quality)
- Average quality score with trend arrow

### 3.1.3 Outreach Analytics Screen

**Top row: Email Performance Cards (6 cards)**

| Card | Metric | Example |
|------|--------|---------|
| Sent | Total emails sent in period | `8,291` |
| Delivery Rate | Delivered / Sent | `97.3%` |
| Open Rate | Opened / Delivered | `42.1%` |
| Click Rate | Clicked / Delivered | `8.7%` |
| Reply Rate | Replied / Delivered | `4.2%` |
| Conversion Rate | Deployed board / Contacted | `5.9%` |

**Main chart: Sequence Performance Comparison** (grouped bar chart)
- X-axis: Sequence name (e.g., "New Startup", "High Job Count", "Manual")
- Y-axis: Rate (percentage)
- Bars per sequence: Open rate, Click rate, Reply rate, Conversion rate
- Sorted by conversion rate descending

**Secondary chart: Sending Domain Health** (table)
- Columns: Domain, Emails Sent (period), Delivery Rate, Bounce Rate, Spam Complaints, Status (Healthy/Warming/Paused)
- Red row highlight if bounce rate > 5%

**Bottom: Reply Inbox Summary**
- Cards showing counts: Interested, Not Interested, OOO, Unsubscribe, Uncategorized
- Click each card to see the list of replies

### 3.1.4 Platform Analytics Screen

**Search Analytics Section:**
- Top 20 search queries (last 7 days) with search count, result count, and apply rate
- Zero-result queries (last 7 days) — searches that returned no results, sorted by frequency
- Search-to-apply conversion rate trend (line chart)

**Candidate Analytics Section:**
- Signup source breakdown (pie chart): Direct, Google organic, referral, digest email, social
- Profile completion distribution (histogram): 0-20%, 20-40%, 40-60%, 60-80%, 80-100%
- DAU/WAU/MAU trend (line chart with 3 series)
- Stickiness ratio (DAU/MAU) trend (line chart)

**System Health Section:**
- API latency gauge: P50, P95, P99 shown as colored gauges (green/yellow/red per thresholds)
- API error rate (last hour): single number with trend
- Search latency: P50 and P95
- Queue depth: current pending tasks with breakdown by priority
- AI service status: latency and error rate
- Uptime badges per service (API, Web, Search, Workers)

---

## 3.2 Company Dashboard (cloud.kova.sh / Board Admin)

Accessible to company admins, hiring managers, and viewers (scoped by role permissions).

### 3.2.1 Dashboard Home

**Header:** Company name, logo, board connection status (green dot if synced within 5 minutes, yellow if > 1 hour, red if > 24 hours).

**Row 1: KPI Cards (4 cards)**

| Card | Value | Subtext |
|------|-------|---------|
| Active Jobs | `6` | `2 new this week` |
| Total Applications | `142` | `+23 this week` |
| Interviews Scheduled | `4` | `2 this week` |
| Avg Match Score | `78` | `Top candidate: 96` |

**Row 2: Job Performance Table**

| Column | Description |
|--------|-------------|
| Job Title | Title of the job listing |
| Status | Active / Paused / Closed |
| Posted | Date posted |
| Views | Total views from all sources |
| Platform Views | Views from kova.sh specifically |
| Applications | Total applications received |
| Apply Rate | Applications / Views * 100, shown as percentage |
| Avg Match | Average match score of applicants |
| Pipeline | Mini bar showing count per stage: Applied / Reviewing / Interview / Offer |

Sortable by any column. Click a row to open job detail.

**Row 3: Pipeline Overview (horizontal stacked bar chart)**
- One bar per job
- Segments colored by stage: Applied (gray), Reviewing (blue), Interview (yellow), Offer (green), Hired (dark green), Rejected (red)
- Shows at a glance where candidates are across all jobs

### 3.2.2 Job Detail Analytics

Accessible by clicking a job in the table above.

**Top: Job Header**
- Title, department, location, posted date, status
- Quick actions: Edit, Pause, Close

**Section 1: Performance Over Time** (line chart)
- X-axis: Date
- Y-axis: Count
- Series: Views (blue), Applications (green)
- Date range selector

**Section 2: Source Effectiveness** (horizontal bar chart)
- Where candidates came from:
  - Kova platform (aggregated search)
  - Direct (company board)
  - Referral
  - Job alert email
  - External (if apply_url redirect tracked)
- Each bar shows: views and applications from that source

**Section 3: Candidate Pipeline** (kanban-style horizontal funnel)
- Columns: Applied, Reviewing, Interview, Offer, Hired, Rejected
- Count in each column
- Conversion rate between columns
- Average time spent in each stage

**Section 4: Match Score Distribution** (histogram)
- X-axis: Match score buckets (0-20, 20-40, 40-60, 60-80, 80-100)
- Y-axis: Number of applicants
- Highlights the sweet spot where most hired candidates fall

### 3.2.3 Candidate Pipeline Velocity

**Definition:** How quickly candidates move through stages.

**Metrics displayed:**

| Metric | Formula | Display |
|--------|---------|---------|
| Avg time: Applied -> Reviewing | AVG(stage_change_timestamp - applied_at) for transitions to 'reviewing' | e.g., `1.2 days` |
| Avg time: Reviewing -> Interview | AVG(interview_start - reviewing_start) | e.g., `3.4 days` |
| Avg time: Interview -> Offer | AVG(offer_timestamp - interview_start) | e.g., `5.1 days` |
| Avg time: Offer -> Hired | AVG(hired_timestamp - offer_timestamp) | e.g., `2.8 days` |
| Total time: Applied -> Hired | AVG(hired_timestamp - applied_at) | e.g., `12.5 days` |

Shown as a horizontal timeline visualization with colored segments per stage.

### 3.2.4 Team Activity

**Table:**
- Columns: Team Member, Role, Applications Reviewed (period), Avg Response Time, Notes Added, Last Active
- Sorted by applications reviewed descending
- Helps identify bottlenecks (hiring manager who hasn't reviewed in a week)

---

## 3.3 Candidate Dashboard (kova.sh)

Accessible to logged-in candidates.

### 3.3.1 Dashboard Home

**Header:** "Good morning, {name}. {N} new matches."

**Section 1: Application Tracking Stats (3 cards)**

| Card | Value | Subtext |
|------|-------|---------|
| Applications | `8` | `3 in review, 1 interview` |
| Profile Views | `12` | `+4 this week` |
| Matches This Week | `6` | `Top: 96% at Acme` |

**Section 2: Application Status Board**
- List of applications, each showing:
  - Company logo, company name, job title
  - Current stage badge (Applied / Reviewing / Interview / Offer / Rejected)
  - Date applied
  - Match score
  - Last activity (e.g., "Viewed 2 days ago", "Interview scheduled for Mar 31")
- Sorted by last activity date descending

### 3.3.2 Profile Strength

**Visual:** Circular progress ring showing profile completeness percentage.

**Checklist below the ring:**

| Item | Status | Action |
|------|--------|--------|
| Resume uploaded | Check/X | "Upload resume" link |
| 3+ skills added | Check/X | "Add skills" link |
| Work experience | Check/X | "Add experience" link |
| Preferences set | Check/X | "Set preferences" link |
| Headline written | Check/X | "Write headline" link |
| Education added | Check/X | "Add education" link |
| LinkedIn connected | Check/X | "Connect LinkedIn" link |
| Portfolio linked | Check/X | "Add portfolio" link |

Each completed item turns green. Incomplete items show what percentage boost completing them would provide (e.g., "+15% by uploading resume").

### 3.3.3 Match Activity

**"New Matches This Week" section:**
- List of matched jobs, each showing:
  - Match score (large, colored: green > 80, yellow 60-80, gray < 60)
  - Job title, company name, company logo
  - Location, salary range, remote tag
  - "Apply" button (one-click if profile complete)
- Sorted by match score descending
- Pagination: show top 10, "See all matches" link

---

# 4. Metric Collection Architecture

## 4.1 Event Schema

Every tracked interaction produces an event conforming to this schema:

```json
{
  "event_id": "evt_a1b2c3d4e5f6",
  "event_name": "job.viewed",
  "timestamp": "2026-03-29T14:22:31.042Z",
  "user_id": "usr_x7y8z9",
  "session_id": "ses_m1n2o3",
  "properties": {
    "job_id": "job_abc123",
    "company_id": "comp_def456",
    "source": "search",
    "search_query": "backend engineer remote",
    "match_score": 87,
    "position_in_results": 3
  },
  "context": {
    "ip_hash": "sha256:...",
    "user_agent": "Mozilla/5.0...",
    "referrer": "https://kova.sh/jobs",
    "page_url": "https://kova.sh/jobs/senior-backend-engineer-at-acme-abc123",
    "device_type": "desktop",
    "country": "US",
    "region": "CA"
  }
}
```

**Field definitions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `event_id` | string | Yes | Unique ID, format `evt_` + 12 alphanumeric chars. Generated by the emitting service. |
| `event_name` | string | Yes | Dot-separated event name, format `{entity}.{action}`. |
| `timestamp` | ISO 8601 | Yes | When the event occurred, millisecond precision, UTC. |
| `user_id` | string | No | Authenticated user ID. Null for anonymous events. |
| `session_id` | string | No | Browser session ID for client-side events. Null for server-side events. |
| `properties` | object | Yes | Event-specific data. Schema varies by event_name. |
| `context` | object | No | Contextual metadata. Only for client-side events. IP is hashed, never stored raw. |

## 4.2 Event Catalog

### Client-Side Events (Page Views, Clicks)

Tracked via a lightweight first-party JavaScript snippet embedded in all Kova frontends (kova.sh, cloud.kova.sh, board instances). No third-party trackers.

| Event Name | Trigger | Properties |
|------------|---------|------------|
| `page.viewed` | Any page load | `{ page_path, page_title, referrer }` |
| `job.searched` | Search query submitted | `{ query, filters: { location, remote, salary_min, department, seniority }, result_count, latency_ms }` |
| `job.viewed` | Job detail page opened or job card expanded | `{ job_id, company_id, source: "search" \| "alert" \| "digest" \| "direct" \| "referral", match_score, position_in_results }` |
| `job.saved` | Candidate saves a job | `{ job_id, company_id }` |
| `job.apply_started` | Candidate clicks "Apply" button | `{ job_id, company_id, source }` |
| `job.apply_completed` | Application submitted successfully | `{ job_id, company_id, application_id, source, had_resume: bool, had_cover_letter: bool }` |
| `job.apply_abandoned` | Candidate started but did not complete application within 10 minutes | `{ job_id, company_id, abandoned_at_step: "resume" \| "questions" \| "review" }` |
| `job.shared` | Candidate shares a job (copy link, social) | `{ job_id, company_id, share_method: "copy_link" \| "twitter" \| "linkedin" \| "email" }` |
| `company.viewed` | Company profile page opened | `{ company_id }` |
| `candidate.signup_started` | Candidate begins signup flow | `{ method: "magic_link" \| "google" \| "linkedin" \| "github", trigger: "apply" \| "save" \| "direct" }` |
| `candidate.signup_completed` | Candidate account created | `{ method, trigger }` |
| `candidate.profile_updated` | Candidate updates any profile field | `{ fields_updated: string[], profile_completeness_before: int, profile_completeness_after: int }` |
| `candidate.resume_uploaded` | Resume file uploaded | `{ file_type: "pdf" \| "docx", file_size_kb: int }` |
| `match.viewed` | Candidate views a match card | `{ job_id, match_score }` |
| `alert.clicked` | Candidate clicks a job from an email alert | `{ job_id, alert_type: "instant" \| "daily" \| "weekly" }` |
| `board.widget_loaded` | Embeddable widget loads on external site | `{ board_id, host_domain }` |

### Server-Side Events (API Events)

Emitted by the FastAPI backend when state changes occur. These are authoritative and cannot be spoofed by clients.

| Event Name | Trigger | Properties |
|------------|---------|------------|
| `job.created` | New job published via API | `{ job_id, company_id, board_id, source, department, seniority, remote_type }` |
| `job.updated` | Job edited | `{ job_id, fields_changed: string[] }` |
| `job.archived` | Job closed/archived | `{ job_id, reason: "filled" \| "expired" \| "manual" \| "stale" }` |
| `application.created` | New application received | `{ application_id, job_id, candidate_id, company_id, source: "direct" \| "aggregated" \| "referral", match_score }` |
| `application.stage_changed` | Candidate moves to new pipeline stage | `{ application_id, job_id, candidate_id, from_stage, to_stage, changed_by: user_id }` |
| `application.rejected` | Candidate rejected | `{ application_id, job_id, candidate_id, reason }` |
| `candidate.created` | New candidate account | `{ candidate_id, signup_method, has_resume: bool }` |
| `candidate.matched` | Match score computed | `{ candidate_id, job_id, score, breakdown }` |
| `match.computed_batch` | Batch match computation completed | `{ job_id, candidates_scored: int, avg_score: float, top_score: int, duration_ms: int }` |
| `board.connected` | New board validates license key | `{ board_id, company_id, board_url }` |
| `board.synced` | Board sync heartbeat received | `{ board_id, company_id, jobs_count, last_sync_duration_ms }` |
| `board.disconnected` | Board fails to sync for > 24 hours | `{ board_id, company_id, last_sync_at }` |
| `outreach.email_sent` | Outreach email dispatched | `{ contact_id, sequence_id, step_number, sending_domain, template_variant }` |
| `outreach.email_delivered` | Delivery confirmation | `{ contact_id, sending_domain }` |
| `outreach.email_opened` | Email open tracked (pixel) | `{ contact_id }` |
| `outreach.email_clicked` | Link in email clicked | `{ contact_id, link_url }` |
| `outreach.email_replied` | Reply received | `{ contact_id, sentiment: "interested" \| "not_interested" \| "ooo" \| "unsubscribe" }` |
| `outreach.email_bounced` | Bounce notification | `{ contact_id, bounce_type: "hard" \| "soft", sending_domain }` |
| `scraper.job_completed` | Scraping job finished | `{ scraping_job_id, source, status: "completed" \| "failed", companies_found: int, jobs_found: int, duration_ms: int, error: string \| null }` |
| `interview.completed` | AI interview or assessment submitted | `{ interview_id, application_id, type, ai_recommendation, score }` |
| `message.sent` | Message sent between company and candidate | `{ message_id, application_id, sender_type, is_email: bool }` |
| `api.request` | Every API request (sampled at 100% for errors, 10% for success in high-traffic) | `{ method, path, status_code, response_time_ms, user_id, error_code }` |

## 4.3 Client-Side Tracking Implementation

```typescript
// packages/analytics/src/tracker.ts
// Lightweight first-party analytics client. No cookies. No third-party deps.

interface KovaEvent {
  event_name: string;
  properties: Record<string, unknown>;
}

class KovaAnalytics {
  private endpoint: string;
  private queue: KovaEvent[] = [];
  private flushInterval: number = 5000; // batch every 5 seconds
  private sessionId: string;

  constructor(endpoint: string) {
    this.endpoint = endpoint; // e.g., "https://api.kova.sh/v1/events"
    this.sessionId = this.getOrCreateSessionId();
    setInterval(() => this.flush(), this.flushInterval);
    // Flush on page unload
    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'hidden') this.flush();
    });
  }

  track(event_name: string, properties: Record<string, unknown> = {}) {
    this.queue.push({
      event_name,
      properties: {
        ...properties,
        _timestamp: new Date().toISOString(),
        _session_id: this.sessionId,
        _page_url: window.location.href,
        _referrer: document.referrer,
      },
    });
  }

  private async flush() {
    if (this.queue.length === 0) return;
    const batch = this.queue.splice(0, this.queue.length);
    // Use sendBeacon for reliability on page unload
    const payload = JSON.stringify({ events: batch });
    if (navigator.sendBeacon) {
      navigator.sendBeacon(this.endpoint, payload);
    } else {
      fetch(this.endpoint, { method: 'POST', body: payload, keepalive: true });
    }
  }

  private getOrCreateSessionId(): string {
    // Session ID stored in sessionStorage (tab-scoped, no cookies)
    let sid = sessionStorage.getItem('kova_sid');
    if (!sid) {
      sid = 'ses_' + crypto.randomUUID().replace(/-/g, '').slice(0, 12);
      sessionStorage.setItem('kova_sid', sid);
    }
    return sid;
  }
}
```

**Privacy guarantees:**
- No cookies set. Session ID lives in `sessionStorage` (cleared when tab closes).
- IP addresses hashed server-side on ingestion, raw IP never stored.
- No fingerprinting. No cross-site tracking.
- User ID only attached when authenticated (server verifies JWT).
- All data first-party. Sent only to `api.kova.sh`. Zero third-party scripts.
- Compliant with GDPR without a cookie banner (no cookies, no personal data in analytics unless authenticated).

## 4.4 Server-Side Tracking Implementation

```python
# pypackages/kova-core/kova_core/analytics.py

from datetime import datetime, timezone
from uuid import uuid4
from typing import Any

class AnalyticsEmitter:
    """Server-side event emitter. Writes to events table via async batch insert."""

    def __init__(self, db_pool, queue):
        self.db_pool = db_pool
        self.queue = queue  # Celery or in-process buffer
        self._buffer: list[dict] = []
        self._buffer_size = 100
        self._flush_interval_seconds = 5

    def track(
        self,
        event_name: str,
        properties: dict[str, Any],
        user_id: str | None = None,
    ):
        event = {
            "event_id": f"evt_{uuid4().hex[:12]}",
            "event_name": event_name,
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "user_id": user_id,
            "properties": properties,
        }
        self._buffer.append(event)
        if len(self._buffer) >= self._buffer_size:
            self._flush()

    def _flush(self):
        if not self._buffer:
            return
        batch = self._buffer[:]
        self._buffer.clear()
        # Async insert — non-blocking. If DB is slow, events queue in Celery.
        self.queue.send_task("analytics.batch_insert", args=[batch])
```

## 4.5 Storage Architecture

### Phase 1 (Launch - 100k events/day): PostgreSQL

Events stored in a partitioned PostgreSQL table:

```sql
CREATE TABLE analytics_events (
  event_id        text PRIMARY KEY,
  event_name      text NOT NULL,
  timestamp       timestamptz NOT NULL,
  user_id         text,
  session_id      text,
  properties      jsonb NOT NULL DEFAULT '{}',
  context         jsonb DEFAULT '{}',
  created_at      timestamptz DEFAULT NOW()
) PARTITION BY RANGE (timestamp);

-- Monthly partitions
CREATE TABLE analytics_events_2026_03 PARTITION OF analytics_events
  FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');
CREATE TABLE analytics_events_2026_04 PARTITION OF analytics_events
  FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
-- Auto-create partitions via pg_partman or a cron job

-- Indexes for common query patterns
CREATE INDEX idx_events_name_ts ON analytics_events (event_name, timestamp DESC);
CREATE INDEX idx_events_user_ts ON analytics_events (user_id, timestamp DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_events_session ON analytics_events (session_id, timestamp DESC) WHERE session_id IS NOT NULL;

-- GIN index for JSONB property queries
CREATE INDEX idx_events_properties ON analytics_events USING GIN (properties);
```

**Retention:** Raw events kept for 90 days in hot storage. After 90 days, rolled up into daily aggregate tables and raw events moved to cold storage (S3 as Parquet files).

### Phase 2 (Scale - 1M+ events/day): ClickHouse

When PostgreSQL becomes the bottleneck (query times on analytics_events exceeding 5 seconds for dashboard queries), migrate the events table to ClickHouse:

```sql
-- ClickHouse schema
CREATE TABLE analytics_events (
  event_id        String,
  event_name      LowCardinality(String),
  timestamp       DateTime64(3, 'UTC'),
  user_id         Nullable(String),
  session_id      Nullable(String),
  properties      String,  -- JSON string, parsed at query time
  context         String,
  date            Date MATERIALIZED toDate(timestamp)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (event_name, timestamp, event_id)
TTL timestamp + INTERVAL 365 DAY;
```

**Migration trigger:** When analytics_events exceeds 50M rows or dashboard queries take > 5 seconds on average.

### Aggregate Tables (Pre-computed)

For dashboard performance, maintain materialized aggregate tables refreshed by a nightly Celery job (and incrementally updated every 5 minutes for today's data):

```sql
-- Daily job analytics (already in product spec schema)
-- job_analytics (job_id, date, views, clicks, applies, source)
-- Incrementally updated by the event ingestion pipeline

-- Daily platform stats
CREATE TABLE daily_platform_stats (
  date                    date PRIMARY KEY,
  companies_total         int,
  companies_new           int,
  companies_contacted     int,
  companies_converted     int,
  boards_active           int,
  boards_new              int,
  jobs_total              int,
  jobs_new                int,
  jobs_connected          int,
  jobs_scraped            int,
  candidates_total        int,
  candidates_new          int,
  candidates_active       int,
  profiles_completed      int,
  applications_total      int,
  applications_new        int,
  avg_match_score         numeric(5,2),
  apply_rate              numeric(5,4),
  connected_ratio         numeric(5,4),
  emails_sent             int,
  emails_delivered        int,
  emails_opened           int,
  emails_clicked          int,
  emails_replied          int,
  emails_bounced          int,
  scraper_jobs_completed  int,
  scraper_jobs_failed     int,
  api_requests_total      bigint,
  api_errors_total        int,
  api_latency_p50_ms      int,
  api_latency_p95_ms      int,
  api_latency_p99_ms      int,
  computed_at             timestamptz DEFAULT NOW()
);

-- Hourly snapshot for real-time dashboard (kept for 7 days, then aggregated into daily)
CREATE TABLE hourly_platform_stats (
  hour                    timestamptz PRIMARY KEY,
  -- same columns as daily_platform_stats
  -- refreshed every 5 minutes for the current hour
);
```

## 4.6 Dashboard Tooling

### Internal Dashboards (admin.kova.sh)

**Primary:** Built-in with Next.js + Recharts. Custom-built dashboards as React components consuming the FastAPI analytics endpoints.

**Why built-in instead of Metabase/Grafana:**
- The admin dashboard already exists as a Next.js app (product spec Section 12). Adding analytics pages is natural.
- Company-facing and candidate-facing dashboards must be embedded in the product UX. External tools cannot provide that.
- Recharts is lightweight, customizable, and renders server-side for fast loads.

**Secondary (infrastructure monitoring):** Grafana connected to OpenTelemetry metrics for API latency, error rates, queue depths, and system resource utilization. This is for on-call engineers, not product operators.

### API Endpoints for Dashboards

```
GET /api/v1/analytics/platform/overview       -- KPI cards for admin dashboard
GET /api/v1/analytics/platform/growth          -- Time-series for growth charts
GET /api/v1/analytics/platform/funnel          -- Conversion funnel data
GET /api/v1/analytics/platform/search          -- Search analytics
GET /api/v1/analytics/platform/health          -- System health metrics

GET /api/v1/analytics/company/{id}/overview    -- Company dashboard KPIs
GET /api/v1/analytics/company/{id}/jobs        -- Per-job performance
GET /api/v1/analytics/company/{id}/pipeline    -- Pipeline velocity
GET /api/v1/analytics/company/{id}/team        -- Team activity

GET /api/v1/analytics/candidate/overview       -- Candidate dashboard (authenticated)
GET /api/v1/analytics/candidate/matches        -- Match activity
GET /api/v1/analytics/candidate/profile        -- Profile completeness

GET /api/v1/analytics/outreach/overview        -- Outreach metrics
GET /api/v1/analytics/outreach/sequences       -- Per-sequence performance
GET /api/v1/analytics/outreach/domains         -- Sending domain health

GET /api/v1/analytics/scraper/overview         -- Scraper health
GET /api/v1/analytics/scraper/sources          -- Per-source status
```

All endpoints accept `?start_date=` and `?end_date=` query parameters. Default: last 30 days.

---

# 5. Targets & Milestones

## 5.1 Month 1 Targets (Launch)

Focus: Bootstrap supply. Get scrapers running. Send first outreach. Prove the pipeline works.

| Metric | Target | Red | Yellow | Green |
|--------|--------|-----|--------|-------|
| Companies discovered | 2,000 | < 500 | 500-1,999 | >= 2,000 |
| Companies contacted | 500 | < 100 | 100-499 | >= 500 |
| Companies converted (boards deployed) | 20 | < 5 | 5-19 | >= 20 |
| Active boards (North Star) | 15 | < 5 | 5-14 | >= 15 |
| Jobs on platform (total) | 5,000 | < 1,000 | 1,000-4,999 | >= 5,000 |
| Connected ratio | 5% | < 1% | 1-4% | >= 5% |
| Candidates registered | 500 | < 100 | 100-499 | >= 500 |
| Profiles completed (>= 70%) | 200 | < 50 | 50-199 | >= 200 |
| Applications submitted | 300 | < 50 | 50-299 | >= 300 |
| Outreach open rate | 40% | < 20% | 20-39% | >= 40% |
| Outreach reply rate | 4% | < 1% | 1-3% | >= 4% |
| Scraper success rate | 90% | < 70% | 70-89% | >= 90% |
| API uptime | 99% | < 95% | 95-98% | >= 99% |
| API latency P95 | < 500ms | > 2s | 500ms-2s | < 500ms |

## 5.2 Month 3 Targets

Focus: Flywheel starting to turn. Candidates finding jobs. Companies seeing value.

| Metric | Target | Red | Yellow | Green |
|--------|--------|-----|--------|-------|
| Companies discovered | 8,000 | < 3,000 | 3,000-7,999 | >= 8,000 |
| Companies contacted | 4,000 | < 1,500 | 1,500-3,999 | >= 4,000 |
| Companies converted | 150 | < 50 | 50-149 | >= 150 |
| Active boards (North Star) | 100 | < 30 | 30-99 | >= 100 |
| Jobs on platform | 15,000 | < 5,000 | 5,000-14,999 | >= 15,000 |
| Connected ratio | 15% | < 5% | 5-14% | >= 15% |
| Candidates registered | 5,000 | < 1,500 | 1,500-4,999 | >= 5,000 |
| Active candidates (30d) | 2,000 | < 500 | 500-1,999 | >= 2,000 |
| Profiles completed | 2,500 | < 750 | 750-2,499 | >= 2,500 |
| Applications submitted | 5,000 | < 1,500 | 1,500-4,999 | >= 5,000 |
| Apply rate | 3% | < 1% | 1-2.9% | >= 3% |
| Application-to-interview rate | 8% | < 2% | 2-7% | >= 8% |
| Time to first application (median) | 48 hours | > 120h | 48-120h | < 48h |
| Candidate DAU | 200 | < 50 | 50-199 | >= 200 |
| Candidate WAU | 800 | < 200 | 200-799 | >= 800 |
| Outreach conversion rate | 4% | < 1.5% | 1.5-3.9% | >= 4% |
| Scraper success rate | 93% | < 75% | 75-92% | >= 93% |
| API uptime | 99.5% | < 97% | 97-99.4% | >= 99.5% |

## 5.3 Month 6 Targets

Focus: Marketplace health proven. Candidates being hired. Connected ratio growing.

| Metric | Target | Red | Yellow | Green |
|--------|--------|-----|--------|-------|
| Companies discovered | 20,000 | < 8,000 | 8,000-19,999 | >= 20,000 |
| Companies converted | 500 | < 150 | 150-499 | >= 500 |
| Active boards (North Star) | 350 | < 100 | 100-349 | >= 350 |
| Jobs on platform | 40,000 | < 15,000 | 15,000-39,999 | >= 40,000 |
| Connected ratio | 30% | < 15% | 15-29% | >= 30% |
| Candidates registered | 25,000 | < 8,000 | 8,000-24,999 | >= 25,000 |
| Active candidates (30d) | 10,000 | < 3,000 | 3,000-9,999 | >= 10,000 |
| Applications submitted (cumulative) | 50,000 | < 15,000 | 15,000-49,999 | >= 50,000 |
| Apply rate | 4% | < 2% | 2-3.9% | >= 4% |
| Application-to-interview rate | 10% | < 4% | 4-9% | >= 10% |
| Hires through platform | 100 | < 20 | 20-99 | >= 100 |
| Time to first application (median) | 24 hours | > 72h | 24-72h | < 24h |
| Candidate DAU | 800 | < 200 | 200-799 | >= 800 |
| Candidate MAU | 12,000 | < 4,000 | 4,000-11,999 | >= 12,000 |
| Stickiness (DAU/MAU) | 7% | < 3% | 3-6% | >= 7% |
| Avg match score (applied) | 65 | < 45 | 45-64 | >= 65 |
| Outreach conversion rate | 5% | < 2% | 2-4.9% | >= 5% |
| API uptime | 99.9% | < 99% | 99-99.8% | >= 99.9% |
| Companies at upsell threshold | 10 | < 2 | 2-9 | >= 10 |

## 5.4 Month 12 Targets

Focus: Flywheel self-sustaining. Organic growth exceeding outreach-driven growth. Upsell pipeline active.

| Metric | Target | Red | Yellow | Green |
|--------|--------|-----|--------|-------|
| Companies converted | 2,000 | < 600 | 600-1,999 | >= 2,000 |
| Active boards (North Star) | 1,200 | < 400 | 400-1,199 | >= 1,200 |
| Jobs on platform | 100,000 | < 40,000 | 40,000-99,999 | >= 100,000 |
| Connected ratio | 60% | < 35% | 35-59% | >= 60% |
| Candidates registered | 100,000 | < 35,000 | 35,000-99,999 | >= 100,000 |
| Active candidates (30d) | 40,000 | < 12,000 | 12,000-39,999 | >= 40,000 |
| Applications submitted (cumulative) | 500,000 | < 150,000 | 150,000-499,999 | >= 500,000 |
| Apply rate | 5% | < 2.5% | 2.5-4.9% | >= 5% |
| Application-to-interview rate | 12% | < 5% | 5-11% | >= 12% |
| Hires through platform | 1,000 | < 250 | 250-999 | >= 1,000 |
| Time to first application (median) | 12 hours | > 48h | 12-48h | < 12h |
| Candidate DAU | 3,000 | < 800 | 800-2,999 | >= 3,000 |
| Candidate MAU | 45,000 | < 15,000 | 15,000-44,999 | >= 45,000 |
| Stickiness (DAU/MAU) | 8% | < 4% | 4-7% | >= 8% |
| Jobs per candidate ratio | 2.5 | < 0.5 or > 10 | 0.5-1.0 or 5-10 | 1.0-5.0 |
| Avg match score (applied) | 70 | < 50 | 50-69 | >= 70 |
| Companies at upsell threshold | 80 | < 20 | 20-79 | >= 80 |
| Upsell readiness score >= 60 | 30 companies | < 5 | 5-29 | >= 30 |
| Organic signups (no outreach) | 40% of new boards | < 15% | 15-39% | >= 40% |
| API uptime | 99.9% | < 99.5% | 99.5-99.8% | >= 99.9% |

## 5.5 What "Good" Looks Like at Each Stage

| Stage | Description | Key Indicator |
|-------|-------------|---------------|
| **Month 1** | Proof of pipeline. Scrapers work. Outreach sends. A few real companies deploy boards. Candidates trickle in. | 15+ active boards. Supply bootstrapped. |
| **Month 3** | Flywheel spin-up. Companies see real candidates applying. Candidates find relevant jobs. First hires happen. | 100+ active boards. First 10 hires. |
| **Month 6** | Marketplace health proven. Connected ratio crossing 30%. Companies renewing engagement (not churning). Word-of-mouth starting. | 350+ active boards. 100 hires. 30% connected ratio. |
| **Month 12** | Self-sustaining growth. Organic signups exceeding outreach. Upsell pipeline populated. Platform is the default for startup hiring. | 1,200+ active boards. 60% connected. Upsell pipeline with 80 companies. |

---

# 6. A/B Testing Framework

## 6.1 What to A/B Test

### Outreach Tests

| Test | Variants | Primary Metric | Secondary Metric |
|------|----------|---------------|-----------------|
| Subject line | 2-4 variants per sequence step | Open rate | Reply rate |
| Email body length | Short (3 sentences) vs. medium (2 paragraphs) vs. long (3+ paragraphs) | Reply rate | Conversion rate |
| Personalization depth | Template-only vs. AI-personalized opening line vs. fully AI-written | Reply rate | Time to compose (cost) |
| Send timing | 9am vs. 11am vs. 2pm local time | Open rate | Reply rate |
| Sequence length | 3 steps vs. 4 steps vs. 5 steps | Conversion rate | Unsubscribe rate |
| CTA style | "Deploy in 5 min" vs. "See your candidates" vs. "Book a demo" | Click rate | Conversion rate |

### Search & Ranking Tests

| Test | Variants | Primary Metric | Secondary Metric |
|------|----------|---------------|-----------------|
| Search ranking algorithm | Freshness-weighted vs. match-score-weighted vs. hybrid | Apply rate (applies / searches) | Time to first application |
| Job card design | Compact (title + company + location) vs. rich (+ salary + match score + skills) | Click-through rate (views / impressions) | Apply rate |
| Results per page | 10 vs. 20 vs. 50 | Searches with apply | Pages viewed per session |
| Filter defaults | All jobs vs. matching-preferences-only for logged-in users | Apply rate | Search refinement rate |

### Candidate Experience Tests

| Test | Variants | Primary Metric | Secondary Metric |
|------|----------|---------------|-----------------|
| Apply flow | 1-click (resume only) vs. 2-step (resume + questions) | Application completion rate | Application-to-interview rate |
| Profile completion nudges | No nudge vs. banner vs. email at 24h vs. email at 72h | Profile completion rate | Candidate retention (30d) |
| Match notification frequency | Instant vs. daily digest vs. weekly digest | Click-through rate | Unsubscribe rate |
| Job alert email design | Text-heavy vs. card-based vs. minimal | Click-through rate | Apply rate from email |

### Company Experience Tests

| Test | Variants | Primary Metric | Secondary Metric |
|------|----------|---------------|-----------------|
| Onboarding wizard | 3-step vs. 5-step vs. skip-and-explore | Board deployment completion rate | Time to first job posted |
| Candidate card in inbox | Summary vs. full profile vs. AI recommendation | Response rate (advance or reject) | Time to first action |
| Weekly digest content | Stats only vs. stats + top candidates vs. stats + candidates + recommendations | Digest open rate | Board login rate |

## 6.2 How to Run Tests

### Feature Flag System

All A/B tests run through a feature flag system built into the API. No external dependency.

```sql
CREATE TABLE feature_flags (
  id              uuid PRIMARY KEY,
  name            text UNIQUE NOT NULL,         -- e.g., "search_ranking_v2"
  description     text,
  status          text NOT NULL DEFAULT 'off',  -- 'off', 'percentage', 'on'
  percentage      int DEFAULT 0,                -- 0-100, used when status = 'percentage'
  variants        jsonb DEFAULT '[]',           -- [{"name": "control", "weight": 50}, {"name": "variant_a", "weight": 50}]
  target_audience text DEFAULT 'all',           -- 'all', 'candidates', 'companies', 'internal'
  created_at      timestamptz DEFAULT NOW(),
  updated_at      timestamptz DEFAULT NOW()
);

CREATE TABLE feature_flag_assignments (
  user_id         text NOT NULL,
  flag_name       text NOT NULL REFERENCES feature_flags(name),
  variant         text NOT NULL,    -- which variant this user was assigned
  assigned_at     timestamptz DEFAULT NOW(),
  PRIMARY KEY (user_id, flag_name)
);
```

### Assignment Logic

```python
# pypackages/kova-core/kova_core/feature_flags.py

import hashlib

def get_variant(user_id: str, flag_name: str, flag_config: dict) -> str:
    """Deterministic variant assignment based on user_id + flag_name hash.
    Same user always gets the same variant for a given flag.
    No randomness — reproducible and debuggable."""

    if flag_config["status"] == "off":
        return "control"
    if flag_config["status"] == "on":
        return flag_config["variants"][0]["name"]  # default variant when fully on

    # Deterministic hash -> bucket (0-99)
    hash_input = f"{user_id}:{flag_name}"
    hash_value = int(hashlib.sha256(hash_input.encode()).hexdigest()[:8], 16)
    bucket = hash_value % 100

    # Check if user falls within the rollout percentage
    if bucket >= flag_config["percentage"]:
        return "control"  # not in the experiment

    # Assign variant based on weights
    cumulative = 0
    for variant in flag_config["variants"]:
        cumulative += variant["weight"]
        if (hash_value % sum(v["weight"] for v in flag_config["variants"])) < cumulative:
            return variant["name"]

    return "control"  # fallback
```

### Test Lifecycle

```
1. DESIGN
   - Hypothesis: "AI-personalized subject lines will increase open rates by 15%"
   - Variants: control (template), variant_a (AI-personalized)
   - Primary metric: open_rate
   - Minimum sample size: calculated (see 6.3)
   - Duration estimate: based on current traffic

2. CONFIGURE
   - Create feature flag: "outreach_subject_ai_v1"
   - Set percentage: 50% (50/50 split)
   - Set variants: [{"name": "control", "weight": 50}, {"name": "ai_personalized", "weight": 50}]
   - Set target audience: applies to outreach contacts

3. RUN
   - Flag goes live
   - Events tracked with flag variant as a property:
     analytics.track("outreach.email_opened", {
       contact_id: ...,
       variant: "ai_personalized",  // from feature flag
       flag: "outreach_subject_ai_v1"
     })
   - Monitor daily for anomalies (crash in any metric = pause test)

4. ANALYZE
   - After minimum sample size reached AND minimum duration (7 days)
   - Query results (see 6.3)
   - Check statistical significance

5. DECIDE
   - Ship winner, or keep testing (see 6.4)

6. CLEAN UP
   - Set flag to "on" with winning variant (100% rollout)
   - Remove flag after 2 weeks of stable 100% rollout
   - Document results in test log
```

## 6.3 Statistical Significance Requirements

### Minimum Sample Sizes

For a two-variant test with:
- Baseline conversion rate: p
- Minimum detectable effect (MDE): the smallest improvement worth shipping
- Significance level (alpha): 0.05 (5% false positive rate)
- Power (1 - beta): 0.80 (80% chance of detecting a real effect)

**Formula (per variant):**

```
n = (Z_alpha/2 + Z_beta)^2 * (p1*(1-p1) + p2*(1-p2)) / (p2 - p1)^2

Where:
  Z_alpha/2 = 1.96 (for alpha = 0.05)
  Z_beta = 0.84 (for power = 0.80)
  p1 = baseline rate
  p2 = baseline rate * (1 + MDE)
```

**Pre-calculated sample sizes for common Kova tests:**

| Test Type | Baseline Rate | MDE | Sample per Variant | At Current Traffic, Duration |
|-----------|--------------|-----|-------------------|----------------------------|
| Outreach open rate | 40% | 15% relative (40% -> 46%) | 2,400 | ~10 days at 500 emails/day |
| Outreach reply rate | 4% | 30% relative (4% -> 5.2%) | 7,500 | ~30 days at 500 emails/day |
| Apply rate | 4% | 20% relative (4% -> 4.8%) | 12,000 job views | ~4 days at 6,000 views/day (Month 6) |
| Job card CTR | 15% | 10% relative (15% -> 16.5%) | 5,500 impressions | ~2 days at 5,000+ searches/day (Month 6) |
| Profile completion | 50% | 10% relative (50% -> 55%) | 3,200 signups | ~20 days at 300 signups/day (Month 6) |
| Application completion | 70% | 5% relative (70% -> 73.5%) | 4,800 apply starts | ~8 days at 1,200 apply starts/day (Month 6) |

### Significance Calculation

```python
# Used in the admin dashboard test results page

from scipy import stats
import numpy as np

def calculate_significance(
    control_successes: int,
    control_total: int,
    variant_successes: int,
    variant_total: int,
) -> dict:
    """Two-proportion z-test for A/B test results."""

    p_control = control_successes / control_total
    p_variant = variant_successes / variant_total
    p_pooled = (control_successes + variant_successes) / (control_total + variant_total)

    se = np.sqrt(p_pooled * (1 - p_pooled) * (1/control_total + 1/variant_total))
    z_score = (p_variant - p_control) / se
    p_value = 2 * (1 - stats.norm.cdf(abs(z_score)))  # two-tailed

    # Confidence interval for the difference
    se_diff = np.sqrt(
        p_control * (1 - p_control) / control_total
        + p_variant * (1 - p_variant) / variant_total
    )
    ci_95 = (
        (p_variant - p_control) - 1.96 * se_diff,
        (p_variant - p_control) + 1.96 * se_diff,
    )

    return {
        "control_rate": round(p_control * 100, 2),
        "variant_rate": round(p_variant * 100, 2),
        "relative_lift": round((p_variant - p_control) / p_control * 100, 2),
        "p_value": round(p_value, 4),
        "is_significant": p_value < 0.05,
        "confidence_interval_95": (round(ci_95[0] * 100, 2), round(ci_95[1] * 100, 2)),
        "z_score": round(z_score, 3),
    }
```

### Guardrails

Every A/B test monitors guardrail metrics alongside the primary metric. If a guardrail metric degrades significantly, the test is paused regardless of primary metric performance.

| Test Area | Guardrail Metrics |
|-----------|------------------|
| Outreach | Unsubscribe rate (must not increase > 50% relative), bounce rate |
| Search/ranking | Zero-result rate, search abandonment rate |
| Candidate UX | Application abandonment rate, signup completion rate |
| Company UX | Board deployment completion rate, 7-day retention |

## 6.4 Decision Framework

After a test reaches minimum sample size and has run for at least 7 days:

```
IF p_value < 0.05 AND relative_lift > 0 AND no guardrail violations:
    -> SHIP the winning variant
    -> Roll out to 100%
    -> Document: "Test X shipped. Variant Y improved {metric} by Z%."

IF p_value < 0.05 AND relative_lift < 0 AND no guardrail violations:
    -> REVERT to control
    -> Document: "Test X reverted. Variant Y decreased {metric} by Z%."

IF p_value >= 0.05 AND test has run for >= 2x minimum duration:
    -> INCONCLUSIVE. No statistically significant difference detected.
    -> Decision options:
       a) Ship the simpler variant (reduce complexity)
       b) Redesign and retest with a larger MDE
       c) Ship either (no measurable difference)
    -> Document decision and rationale.

IF p_value >= 0.05 AND test has NOT run for 2x minimum duration:
    -> KEEP RUNNING. Insufficient data.
    -> Re-evaluate weekly.
    -> Hard stop at 3x minimum duration — if still inconclusive, treat as "no difference."

IF any guardrail metric shows significant degradation (p_value < 0.05 for negative change):
    -> PAUSE immediately.
    -> Investigate root cause.
    -> Fix or abandon the test.
```

### Test Velocity Target

| Stage | Tests Running Concurrently | New Tests per Month |
|-------|---------------------------|-------------------|
| Month 1-3 | 1-2 | 2-3 |
| Month 3-6 | 2-4 | 4-6 |
| Month 6-12 | 4-8 | 6-10 |

**Rule:** Never run two tests that affect the same user flow simultaneously (e.g., do not test search ranking and job card design at the same time). Use the feature flag system's `target_audience` field and mutual exclusion groups to prevent conflicts.

### Test Log

All test results are recorded in a persistent test log:

```sql
CREATE TABLE ab_test_log (
  id                  uuid PRIMARY KEY,
  flag_name           text NOT NULL,
  hypothesis          text NOT NULL,
  primary_metric      text NOT NULL,
  variants            jsonb NOT NULL,       -- [{"name": "control", ...}, {"name": "variant_a", ...}]
  started_at          timestamptz NOT NULL,
  ended_at            timestamptz,
  sample_sizes        jsonb,                -- {"control": 5000, "variant_a": 5000}
  results             jsonb,                -- output of calculate_significance()
  decision            text,                 -- "shipped", "reverted", "inconclusive", "paused"
  decision_rationale  text,
  decided_by          uuid REFERENCES users,
  created_at          timestamptz DEFAULT NOW()
);
```

This table is queryable from the admin dashboard and serves as institutional memory. Before designing a new test, the team reviews past tests to avoid repeating failed experiments.

---

# Appendix: Metric Computation Schedule

| Computation | Frequency | Method |
|------------|-----------|--------|
| Real-time KPI cards (admin dashboard) | Every 60 seconds | Live query against aggregate tables + Redis counters |
| Hourly platform stats | Every 5 minutes (rolling) | Celery periodic task, writes to `hourly_platform_stats` |
| Daily platform stats | Once at 00:05 UTC | Celery periodic task, writes to `daily_platform_stats` |
| Job analytics (views, applies) | Real-time | Incremented on event ingestion |
| Match scores | On job/candidate create/update | Celery task triggered by event |
| Profile completeness | On profile update | Computed inline in API response, cached in `candidates.profile_completeness` |
| Scraper health metrics | Every 5 minutes | Celery periodic task, aggregates from `scraping_jobs` table |
| Outreach metrics | Every 15 minutes | Celery periodic task, aggregates from `email_events` table |
| A/B test results | Every hour | Celery periodic task, queries events with flag variant property |
| Upsell readiness scores | Daily | Celery periodic task, scores all converted companies |
| Data quality scores | On job ingestion | Computed inline during scraper processing |
| Stale job detection | Weekly | Celery periodic task, re-checks scraped job URLs |
| Raw event archival (to S3) | Daily for events older than 90 days | Celery periodic task, exports partition to Parquet, drops partition |
