# Kova — Launch & Go-to-Market Plan

## Document Version: 1.0 | Date: 2026-03-29

---

## Context

This plan covers taking Kova from code-complete to live product with traction. Kova is a free, open-source job marketplace ecosystem: an OSS job board for startups, an aggregated job search platform for candidates, AI-powered matching, and automated scraping/outreach engines. The goal of this phase is maximum adoption — zero monetization. Revenue comes later via the HR platform upsell once companies are embedded in the ecosystem.

**Reference**: Product design spec at `docs/superpowers/specs/2026-03-28-kova-wedge-product-design.md`.

**Key domains**:
- `kova.sh` — Aggregated job platform (candidate-facing)
- `cloud.kova.sh` — Company dashboard (employer-facing)
- `api.kova.sh` — REST API
- `github.com/kova-hq/kova` — OSS monorepo
- `github.com/kova-hq/board` — Standalone OSS job board repo

**Launch target date**: June 3, 2026 (Wednesday). Pre-launch begins April 8, 2026.

---

# 1. Pre-Launch Phase (April 8 - June 2, 2026)

Eight weeks of preparation. The platform must have a critical mass of jobs, a tested product, and an audience waiting before anyone sees the public launch.

## 1.1 Seed the Database (Weeks 1-6: April 8 - May 20)

Target: **5,000+ jobs from 500+ startups** live on kova.sh before launch day.

| Week | Scraping Milestone | Details |
|------|-------------------|---------|
| Week 1 (Apr 8-14) | Deploy scraping infra. First 200 companies discovered. | Spin up Celery workers, Playwright scrapers, proxy rotation. Scrape Crunchbase for Seed/A/B companies funded in last 6 months. Scrape YC W25 and S25 batches. Pull Greenhouse/Lever/Ashby public board APIs. |
| Week 2 (Apr 15-21) | 500 companies, 1,200 jobs. | Add AngelList/Wellfound scraper. Add LinkedIn company pages. Begin scraping company careers pages (Playwright). Normalize all jobs through Claude API extraction. |
| Week 3 (Apr 22-28) | 800 companies, 2,500 jobs. | Add Product Hunt launched companies. Add TechCrunch/tech news RSS funding announcement parser. Begin deduplication runs against Typesense index. |
| Week 4 (Apr 29 - May 5) | 1,200 companies, 3,500 jobs. | Add GitHub "we're hiring" README scraper. Add X/Twitter hiring tweet scanner. Full pipeline operating autonomously at this point. |
| Week 5 (May 6-12) | 1,800 companies, 4,500 jobs. | Focus on quality: deduplicate aggressively, remove stale/filled positions, verify salary data, normalize titles. Run freshness checks on all scraped URLs. |
| Week 6 (May 13-20) | 2,000+ companies, 5,000+ jobs. | Final data quality pass. Ensure every company has: logo, description, stage, location. Ensure every job has: normalized title, department, seniority, location, remote tag. Fill gaps with Claude API inference from job descriptions. |

**Scraping source priority**:
1. Greenhouse/Lever/Ashby public APIs (structured, reliable, high quality) — target 40% of jobs
2. YC directory + W25/S25 company pages — target 15% of jobs
3. Crunchbase-discovered company careers pages — target 20% of jobs
4. AngelList/Wellfound listings — target 15% of jobs
5. LinkedIn, Indeed, other sources — target 10% of jobs

**Quality gates before launch**:
- Every job has a normalized title (no "Join Our Team!" titles)
- 80%+ of jobs have salary data (extracted from description if not explicit)
- Every company has a logo (fallback: auto-generated from initials)
- Zero duplicate jobs in Typesense index (fuzzy match on title + company + location)
- Stale check: every scraped URL verified within 48 hours of launch

## 1.2 Beta Program (Weeks 2-7: April 15 - May 27)

Target: **25 hand-picked startups** deploy the OSS board, provide feedback, and give testimonials.

**Selection criteria for beta companies**:
- 10-100 employees (big enough to have open roles, small enough to care about free tools)
- Active hiring (3+ open roles)
- Technical founder or engineering-led culture (will appreciate OSS)
- Mix of stages: 10 Seed, 10 Series A, 5 Series B
- Mix of sectors: SaaS, fintech, AI/ML, dev tools, climate tech

**Where to find beta companies**:
- Personal network: founders you know, YC batchmates, indie hacker connections — goal: 8-10 from warm intros
- Twitter DMs to founders who tweet about hiring challenges — goal: 5-7
- Dev tool Slack/Discord communities (e.g., Vercel Discord, Railway Discord) — goal: 5-6
- YC co-founder matching Slack, Indie Hackers forum — goal: 4-5

**Beta recruitment timeline**:

| Week | Action |
|------|--------|
| Week 2 (Apr 15-21) | Send 50 personal outreach messages. Target 25 replies, 15 "interested." |
| Week 3 (Apr 22-28) | Onboard first 10 beta companies. White-glove setup: help them deploy, configure theme, import existing jobs. Slack channel created for beta cohort. |
| Week 4 (Apr 29 - May 5) | Onboard remaining 15 companies. Begin collecting structured feedback via weekly 15-min calls + async Slack. |
| Week 5-6 (May 6-20) | Fix top 10 issues reported by beta. Ship improvements weekly. Track NPS (target: 50+). |
| Week 7 (May 21-27) | Collect testimonials. Ask each beta company for: 1 quote (named, with headshot), 1 screenshot of their board, permission to feature them as "launch partner." Target: 15 usable testimonials. |

**Beta feedback areas**:
- Deploy experience: how long did it take? What broke?
- Theme/branding: does the board look like their brand?
- Job management: easy to create/edit/archive jobs?
- ATS lite: does the candidate review flow work?
- License key connection: smooth? Any errors?
- What's missing that they need in the first 30 days?

## 1.3 Beta Candidates (Weeks 4-7: April 29 - May 27)

Target: **750 candidates** signed up with profiles before launch.

**Sourcing channels**:

| Channel | Target | Method |
|---------|--------|--------|
| Dev communities (Reddit, HN, Discord) | 200 | Posts in r/cscareerquestions, r/experienceddevs, Reactiflux Discord, Python Discord. "We're building an open-source job platform — looking for beta testers." |
| Twitter/X | 150 | Founder personal account thread: "Building a job search platform for startup roles. Need 500 beta testers. Free forever. DM or sign up at kova.sh/beta." |
| Existing networks | 150 | Personal outreach to engineers/designers/PMs you know. Ask each to refer 2-3 friends. |
| Beta company employees | 100 | Each of the 25 beta companies shares internally: "We're using Kova for our careers page. Check it out." |
| LinkedIn posts | 100 | 3 LinkedIn posts from founder account about building Kova. CTA: join the beta. |
| University/bootcamp communities | 50 | Reach out to 5 coding bootcamps and 5 university CS departments. Offer early access. |

**Beta candidate experience**:
- Sign up at kova.sh/beta (landing page with waitlist form)
- Upload resume, set preferences (roles, location, salary, remote)
- See their AI match scores against the 5,000+ jobs in the database
- Set up job alerts (daily or weekly digest)
- Provide feedback via in-app widget (1-question NPS + freeform)
- Goal: 50%+ of beta candidates complete their profile (resume + preferences)

## 1.4 GitHub Repo Preparation (Weeks 5-7: May 6-27)

The OSS repo is a growth channel. It needs to be polished before anyone sees it.

**Repository: `github.com/kova-hq/board`** (the standalone OSS board)

| Item | Spec | Due |
|------|------|-----|
| README.md | Hero banner image. One-line description. Screenshot. "Deploy in 5 minutes" section with Vercel/Railway/Docker buttons. Feature list with checkmarks. Quick start guide. Config reference. License section. "Powered by Kova" note. Contributing link. | May 13 |
| Deploy buttons | "Deploy to Vercel" button (template deploy). "Deploy to Railway" button. `docker-compose.yml` for self-hosting. `npx create-kova-board` scaffolding CLI. All tested end-to-end. | May 13 |
| CONTRIBUTING.md | How to set up local dev. PR process. Code style guide. Issue templates (bug, feature request, question). | May 20 |
| Docs site | `docs.kova.sh` — hosted on Vercel. Covers: installation, configuration, theming, custom domain setup, license key, API reference, FAQ. Built with Nextra or Fumadocs. | May 27 |
| Issue templates | `.github/ISSUE_TEMPLATE/bug_report.yml`, `feature_request.yml`, `question.yml` | May 13 |
| GitHub Actions CI | Lint, type-check, test on every PR. Build check passes before merge. | May 13 |
| License | BSL 1.1 (Business Source License) with "Powered by Kova" attribution requirement for free deployments. FOSS conversion after 3 years. | May 6 |
| First release | `v1.0.0` tagged release with changelog. Binaries/Docker images published. | May 27 |

**Repository: `github.com/kova-hq/kova`** (main monorepo — public, but the board repo is the primary OSS face)

- Clean README pointing to board repo, platform, docs
- Issue templates, contributing guide
- CI/CD pipeline green

## 1.5 Landing Page: kova.sh (Weeks 3-5: April 22 - May 12)

Before full launch, kova.sh is a waitlist landing page. After launch, it becomes the aggregated job platform.

**Pre-launch landing page (April 22 live)**:

```
+----------------------------------------------------+
|  KOVA                                    [GitHub]   |
|                                                     |
|  The startup job marketplace.                       |
|  Free. Open-source. AI-powered.                     |
|                                                     |
|  For startups: Deploy a careers page in 5 minutes.  |
|  For candidates: Find your next startup role.       |
|                                                     |
|  +-----------------------------------------------+  |
|  | Enter your email to get early access           |  |
|  +-----------------------------------------------+  |
|  [ I'm hiring ] [ I'm looking for a job ]           |
|                                                     |
|  ---                                                |
|  {Screenshot of the board}                          |
|  {Screenshot of the job search}                     |
|  {Screenshot of the match score}                    |
|                                                     |
|  TRUSTED BY (beta company logos — 10-15)            |
|  "{Quote from beta founder}" — Name, Title, Co.     |
|  "{Quote from beta candidate}" — Name               |
|                                                     |
|  Open source on GitHub [star count badge]            |
|  ---                                                |
|  Built by {founder name}. Follow on X.              |
+----------------------------------------------------+
```

**Technical**: Next.js static page. Email capture via Resend list or ConvertKit. Segment waitlist into "employer" vs "candidate" based on button click. Auto-confirm email. Redirect to thank-you page with "Share with a friend" referral link.

**Waitlist target**: 2,000 signups before launch day (1,200 candidates, 800 employers).

## 1.6 Content Preparation (Weeks 4-7: April 29 - May 27)

Five blog posts written, edited, and ready to publish. Blog at `kova.sh/blog` (Next.js MDX or Ghost).

| # | Title | Type | Publish Date | Purpose |
|---|-------|------|-------------|---------|
| 1 | "Why We Built Kova: The Startup Hiring Problem Nobody Talks About" | Founder story | Launch day (Jun 3) | Product Hunt "maker story." Authentic, personal, links to the product. |
| 2 | "The 2026 Startup Salary Report: What 5,000 Roles Actually Pay" | Data report | Launch day (Jun 3) | Linkbait. Aggregated salary data from our scraped jobs. Charts, breakdowns by role/stage/location. Shareable. |
| 3 | "How to Set Up a Careers Page in 5 Minutes with Kova" | Tutorial | Launch day (Jun 3) | SEO: "free careers page," "open source job board." Step-by-step with screenshots. |
| 4 | "The Startup Hiring Playbook: Lessons from 500 Companies" | Thought leadership | Launch week (Jun 5) | Insights from scraping 500+ startup hiring pages. What works, what doesn't. |
| 5 | "Open-Source vs. SaaS Job Boards: A Founder's Guide" | Comparison | Launch week (Jun 6) | SEO: captures founders searching for job board solutions. Positions Kova against Lever, Greenhouse, Ashby. |

**Writing process**: Draft by May 15. Edit pass by May 22. Final review and staging by May 27. Schedule in CMS.

## 1.7 Social Presence Setup (Weeks 1-3: April 8-28)

| Platform | Handle | Setup Actions | Due |
|----------|--------|---------------|-----|
| Twitter/X (company) | @kovahq | Bio: "The open-source startup job marketplace. Free forever." Pin: launch teaser. Profile image: Kova logo. Banner: product screenshot. | Apr 14 |
| Twitter/X (founder) | (personal) | Update bio to include "Building @kovahq." Begin tweeting build-in-public content: 2-3 tweets/week about building Kova. | Apr 8 |
| LinkedIn (page) | Kova | Company page. Logo, banner, description. Start posting weekly updates. | Apr 14 |
| GitHub | kova-hq | Org created. Logo, description, pinned repos. | Apr 8 |
| Dev community | -- | Create accounts on Indie Hackers, Dev.to. Join relevant Discords (Vercel, Railway, YC, Reactiflux). Don't post about Kova yet — just be present and helpful. | Apr 21 |

**Pre-launch social cadence (Weeks 3-8)**:

| Week | Content | Platform |
|------|---------|----------|
| Week 3 | "Building an open-source job board for startups. Here's why." (thread) | X, LinkedIn |
| Week 4 | Screenshot of the board deployed for a beta company. "First beta partner live." | X, LinkedIn |
| Week 5 | "We scraped 3,000 startup jobs. Here's what the data says." (teaser of salary report) | X, LinkedIn, Reddit |
| Week 6 | "25 startups are now using Kova. Here's what they said." (testimonial carousel) | X, LinkedIn |
| Week 7 | "Launch date: June 3. Sign up for early access." + waitlist link | X, LinkedIn, Indie Hackers |
| Week 8 | "Tomorrow we launch. Here's the story." (emotional build-up post) | X |

---

# 2. Launch Day Plan (June 3, 2026 — Wednesday)

Wednesday was chosen because: Product Hunt launches perform well Tues-Thurs, Hacker News traffic peaks midweek, and it avoids Monday chaos and Friday drop-off.

## 2.1 Launch Day Timeline (All times Pacific)

| Time (PT) | Action |
|-----------|--------|
| 12:01 AM | Product Hunt listing goes live (auto-scheduled). |
| 5:00 AM | Verify PH listing is live and rendering correctly. First maker comment posted. |
| 6:00 AM | Email blast to entire waitlist (2,000+): "Kova is live. Find your next role / deploy your careers page." |
| 6:30 AM | Twitter/X: Launch thread posted from company account. Founder personal account quote-tweets. |
| 7:00 AM | LinkedIn: Launch post from company page + founder personal profile. |
| 7:00 AM | Hacker News: "Show HN: Kova - Open-source job marketplace for startups" posted. |
| 7:30 AM | Reddit: Post in r/startups, r/SideProject, r/webdev. |
| 8:00 AM | Indie Hackers: Launch post with revenue/metrics transparency. |
| 8:00 AM | Discord/Slack communities: Share in Vercel Discord, Railway Discord, YC Slack, relevant founder Slacks. |
| 8:30 AM | Email beta companies: "We're live on Product Hunt. Would you upvote and share?" |
| 9:00 AM - 6:00 PM | Monitor and respond to all comments on PH, HN, Reddit, X. Answer every question. Fix reported bugs immediately. |
| 12:00 PM | Mid-day update tweet: "3 hours in. {X} upvotes on Product Hunt. {Y} new companies deployed. Thank you." |
| 6:00 PM | Evening update: "Day 1 numbers: {jobs}, {companies}, {candidates}, {PH rank}." |

## 2.2 Product Hunt Strategy

**Listing details**:
- **Tagline** (60 chars): "Free, open-source job marketplace for startups"
- **Description** (260 chars): "Deploy a beautiful careers page in 5 minutes. Get your jobs in front of 10,000+ candidates. AI matching, salary insights, and a growing startup job marketplace. 100% free. Open source."
- **Topics**: Hiring, Open Source, SaaS, Developer Tools, Artificial Intelligence
- **Thumbnail**: Animated GIF showing: search query typed -> results appearing -> match score -> apply button. 3-second loop.
- **Gallery images** (5):
  1. Aggregated job search with filters and match scores
  2. Company's OSS board (branded, deployed)
  3. AI match breakdown (skills, experience, salary, logistics)
  4. "Deploy to Vercel" one-click flow
  5. Candidate dashboard with applications and matches

**First maker comment** (posted at 5 AM):
```
Hey Product Hunt! I'm [name], and I built Kova because startup hiring is broken.

The problem: startups waste $20k+/year on ATS tools, get buried on LinkedIn,
and candidates can't find them. Meanwhile, great roles at Series A companies
go unfilled because nobody knows they exist.

Kova fixes this:

- For startups: Deploy a free, open-source careers page in 5 minutes.
  Your jobs automatically get distributed to thousands of candidates.

- For candidates: Search 5,000+ startup jobs with AI-powered matching.
  See salary data. Apply in 30 seconds.

Everything is free. The code is open source. No catch — this is the
wedge product for a larger HR platform we're building.

I'd love your feedback. What would make you switch from your current
job board / careers page?

GitHub: github.com/kova-hq/board
Live: kova.sh
```

**Hunter strategy**: Self-hunt. If you can get a well-known hunter (e.g., Chris Messina, Kevin William David, or a founder with 1,000+ PH followers), reach out 2 weeks before. Otherwise, self-hunting is fine for a genuine product.

**Upvote coordination** (organic, not manipulative):
- Email beta companies at 8:30 AM asking for genuine support
- Founder personal network: DM 20-30 friends who use Product Hunt
- Post in Twitter/X: "We're live on PH today. Would mean a lot if you checked it out."
- Do NOT use upvote rings, paid services, or fake accounts. PH detects and penalizes this.

**Target**: Top 5 Product of the Day. Stretch: #1 Product of the Day.

## 2.3 Hacker News Strategy

**Post title**: `Show HN: Kova – Open-source job marketplace for startups (kova.sh)`

**Why Show HN**: The product is live and usable. Show HN posts get more engagement than regular links. HN audience loves open-source, developer tools, and transparent business models.

**Post time**: 7:00 AM PT (10:00 AM ET). HN traffic peaks between 9 AM - 12 PM ET on weekdays.

**Submission comment** (posted immediately after):
```
Hi HN. I built Kova because I was frustrated with startup hiring
from both sides — as a founder trying to hire and as an engineer
looking for roles.

- Companies: deploy an open-source careers page (Next.js, one-click
  Vercel/Railway deploy). Connected boards sync jobs to our
  aggregated platform for free distribution.

- Candidates: search 5,000+ startup jobs. AI matching scores your
  fit. Salary data from actual postings.

Tech stack: Next.js (frontend), FastAPI (API), PostgreSQL,
Typesense (search), Celery (workers), Claude API (AI matching).
BSL licensed.

Repo: https://github.com/kova-hq/board

Happy to answer any questions about the tech, business model,
or approach.
```

**Engagement plan**: Check HN every 15 minutes for the first 4 hours. Reply to every comment thoughtfully. Be transparent about the business model (free wedge, future HR platform upsell). Don't be defensive about criticism. If someone finds a bug, fix it live and reply with the fix.

**Target**: Front page of HN for 4+ hours. 150+ points. 50+ comments.

## 2.4 Twitter/X Launch Thread

**Company account (@kovahq) — 8-tweet thread**:

```
Tweet 1 (hook):
Kova is live.

Free, open-source job marketplace for startups.
5,000+ jobs. 500+ companies. AI matching.

No catch. No paywall. Here's what we built: [thread]

Tweet 2 (for startups):
For startups:
Deploy a careers page in 5 minutes.
Your jobs get seen by 10,000+ candidates.
One-click Vercel deploy. Theme to your brand.

[screenshot of deployed board]

Tweet 3 (for candidates):
For candidates:
Search startup jobs with AI matching.
See real salary data.
Apply in 30 seconds.

[screenshot of search with match scores]

Tweet 4 (data):
We scraped 5,000+ jobs from 2,000 startups
to build the most complete startup job database.

Here's what we found:
- Median backend engineer salary at Series A: $165k
- 62% of roles are remote-friendly
- Most common skills: Python, TypeScript, React

[link to salary report]

Tweet 5 (open source):
The job board is fully open source.
Deploy it. Fork it. Contribute to it.

BSL license — free for all companies.

github.com/kova-hq/board
[star count badge]

Tweet 6 (how it works):
How the flywheel works:
1. We find companies (scrapers)
2. They deploy the free board
3. Jobs appear on kova.sh
4. Candidates search and apply
5. Companies hire
6. More companies join

[diagram]

Tweet 7 (social proof):
25 startups deployed during beta.

"{quote from beta company}" — Name, Co.
"{quote from beta company}" — Name, Co.

Tweet 8 (CTA):
Try it:
→ Hiring? Deploy in 5 min: github.com/kova-hq/board
→ Looking for a job? kova.sh
→ Curious? Star the repo: github.com/kova-hq/board

We're live on Product Hunt too: [PH link]
```

**Founder personal account**: Quote-tweet thread with personal story. "I've been building this for 6 months. Here's why..." Tag 5-10 relevant people (founders of beta companies, VCs who care about hiring, dev tool builders).

**Tag list** (ask for RT, don't expect it): @ycombinator, @vercel, @railway, @ProductHunt. Tag individual founders from beta companies.

## 2.5 Reddit Strategy

| Subreddit | Post Title | Notes |
|-----------|-----------|-------|
| r/startups (900k members) | "I built a free, open-source job marketplace for startups — 5,000 jobs, AI matching, deploy in 5 min" | Flair: "Share Your Startup." Be transparent about business model. Answer every comment. |
| r/SideProject (200k members) | "Show my side project: Open-source job board + marketplace for startup roles" | Side project angle. Talk about tech stack. |
| r/webdev (2.5M members) | "I built an open-source job board with Next.js + FastAPI — deploy to Vercel in 1 click" | Tech angle. Focus on architecture decisions. |
| r/cscareerquestions (1.2M members) | "I aggregated 5,000+ startup jobs with real salary data — here's the 2026 startup salary report" | Lead with salary data. Link to report. Kova as the source. |
| r/ExperiencedDevs (250k members) | "Built a startup job search with AI matching — transparent salary data from 5K+ roles" | Quality over hype. Talk about matching algorithm. |

**Rules**: Follow each subreddit's self-promotion rules. Most allow self-promotion if you're transparent and engaged. Don't post to all 5 at once — space them 2-3 hours apart. Start with r/startups at 7:30 AM PT, then r/SideProject at 9 AM, r/webdev at 11 AM, r/cscareerquestions at 1 PM, r/ExperiencedDevs at 3 PM.

## 2.6 GitHub Trending Strategy

Target: Trending on GitHub within first week.

**Actions**:
- Launch day: push the polished `v1.0.0` release to `kova-hq/board`
- Include "Deploy to Vercel" button in README — this drives stars (people star what they might deploy)
- Share repo link in every launch post (PH, HN, X, Reddit)
- Beta company founders and teams: ask them to star the repo (25 companies x average 5 team members = 125 organic stars)
- Engage with anyone who opens an issue or PR on launch day — respond within 30 minutes

**Star targets**:
- Launch day: 300 stars
- Week 1: 800 stars
- Month 1: 2,000 stars

**Contributor strategy**: Tag 5-10 "good first issue" issues in the repo before launch. Mention in README: "Want to contribute? Check out our good first issues." This drives engagement and makes the repo look active.

## 2.7 Email: Waitlist Blast

**Send time**: 6:00 AM PT on June 3.

**Subject line**: "Kova is live — find your next startup role (or fill yours)"

**Segmented sends**:

For candidates (1,200 on waitlist):
```
Subject: Kova is live — 5,000+ startup jobs with AI matching

{name},

Kova is officially live. Here's what's waiting for you:

- 5,000+ jobs from 2,000+ startups
- AI matching scores your fit for every role
- Real salary data (no more guessing)
- Apply in 30 seconds

See your matches: kova.sh

We're also on Product Hunt today — if you have a second,
an upvote would mean the world: [PH link]

— {founder name}
```

For employers (800 on waitlist):
```
Subject: Kova is live — deploy your careers page in 5 minutes

{name},

Your free, open-source careers page is ready.

- One-click deploy to Vercel or Railway
- Auto-distributed to 10,000+ candidates
- AI-powered matching finds your best applicants
- Completely free. Open source.

Deploy now: github.com/kova-hq/board
Or sign up: cloud.kova.sh

We're live on Product Hunt today: [PH link]

— {founder name}
```

---

# 3. First 100 Companies Strategy (June 3 - August 31, 2026)

## 3.1 Target Profile

**Tier 1 (highest priority, weeks 1-4):**
- YC companies: W25 and S25 batches (300+ companies, most actively hiring)
- a16z portfolio seed/Series A companies with 10-50 employees
- Top accelerator graduates: Techstars, First Round Capital portfolio, Sequoia seed portfolio
- Companies that raised Seed or Series A in last 90 days (Crunchbase signal)

**Tier 2 (weeks 3-8):**
- Series A/B companies with 20-100 employees and 5+ open roles
- Companies using Greenhouse/Lever/Ashby (they already have an ATS — pitch Kova as a free distribution layer)
- Dev tool companies (they appreciate OSS and have technical hiring needs)

**Tier 3 (weeks 6-12):**
- Broader VC-backed startups from other accelerators
- Remote-first companies (they need wider distribution)
- Climate tech, fintech, healthtech companies (sector diversity)

## 3.2 Outreach Channels

| Channel | Volume | Expected Response Rate | Expected Conversions |
|---------|--------|----------------------|---------------------|
| Automated cold email (our outreach engine) | 1,000 founders/month | 15% reply rate | 30-40 deployments/month |
| Warm intros (from beta companies, personal network) | 50/month | 40% reply rate | 15-20 deployments/month |
| Twitter DMs to founders posting about hiring | 100/month | 10% reply rate | 5-8 deployments/month |
| Inbound from launch channels (PH, HN, blog, SEO) | Passive | N/A | 15-25 deployments/month |
| GitHub discovery (founders who star/fork the repo) | Passive | N/A | 5-10 deployments/month |

**Total target**: 70-100 companies deployed by end of Month 3 (August 31).

## 3.3 Outreach Sequences

**Sequence A: Recently funded startup (triggered by scraper detecting new funding)**

| Day | Email | Subject | Content |
|-----|-------|---------|---------|
| 0 | Congrats | "Congrats on the raise, {founder_name}" | Personalized congrats referencing the specific round amount and investor names. "Now that you're scaling, you'll need to hire fast. We built a free, open-source careers page that deploys in 5 minutes and gets your jobs in front of 10,000+ candidates." Link to deploy. |
| 3 | Show their jobs | "{company} has {N} open roles — get them in front of 10K candidates" | "We already found your {N} open roles across {sources}. Deploy Kova and they'll be searchable by thousands of candidates with AI matching." Screenshot of their jobs on kova.sh (scraped). |
| 7 | Social proof | "How {similar_company} filled 3 roles in 2 weeks with Kova" | Mini case study from a beta company at a similar stage. Specific numbers: views, applications, time-to-fill. |
| 14 | Direct ask | "Quick question about {company}'s hiring" | Short, human-sounding. "Are you happy with your current careers page setup? Kova is free and takes 5 minutes. Happy to set it up for you if you send me your Vercel account." |

**Sequence B: Company with many open roles, no Kova board yet**

| Day | Email | Subject | Content |
|-----|-------|---------|---------|
| 0 | Data hook | "Your {title} posting is getting views on Kova" | Show actual view data from kova.sh for their scraped jobs. "X people have viewed your Senior Engineer role this week. Deploy a Kova board to accept applications directly." |
| 4 | Value prop | "{N} candidates on Kova match your open roles" | "We ran our AI matching engine against your roles. {N} candidates scored 80%+ for your {title} position. Deploy to see who they are." |
| 10 | One more try | "5 min setup. here's the repo." | Direct link to GitHub repo and deploy button. No sales call needed. "If you want, I'll literally set it up for you — just reply." |

**Sequence C: Founder who engaged with Kova content (liked/retweeted, commented on HN, etc.)**

| Day | Email | Subject | Content |
|-----|-------|---------|---------|
| 0 | Personal | "Saw you liked our post — quick thought" | "I noticed you engaged with our {content_type}. Are you currently hiring at {company}? We built Kova specifically for startups like yours. Free, open source, 5 min deploy." |

## 3.4 Value Proposition Messaging

**Primary message** (for all channels):
> "Free, open-source careers page that deploys in 5 minutes and gets your jobs in front of 10,000+ candidates."

**Supporting messages** (rotate based on context):

| Audience | Message |
|----------|---------|
| Technical founders | "Open-source Next.js job board. Deploy to Vercel in 1 click. Fork it, theme it, own it. Your jobs auto-distributed to our marketplace." |
| Non-technical founders | "Beautiful careers page, live in 5 minutes. No code needed. Free forever. Your jobs seen by thousands of startup candidates." |
| Hiring managers | "Your ATS is for managing candidates. Kova is for getting them in the door. Free distribution to 10,000+ job seekers." |
| YC founders | "Fellow YC founders built Kova. 50+ YC companies already use it. Free, open-source careers page with AI-powered candidate matching." |

## 3.5 Conversion Playbook

When a founder responds interested, this is the sequence:

| Step | Action | Owner | SLA |
|------|--------|-------|-----|
| 1 | Reply within 2 hours | Founder | 2h during business hours |
| 2 | Send deploy link: `github.com/kova-hq/board` + offer white-glove setup | Founder | Same reply |
| 3 | If they want help: ask for Vercel/Railway account or offer to do it on a 15-min screen share | Founder | Schedule within 24h |
| 4 | Once deployed: send license key setup instructions, help them connect to cloud.kova.sh | Founder | Within 1h of deploy |
| 5 | Verify their jobs appear on kova.sh | Automated | Within 5 min of license key activation |
| 6 | Send "welcome" email with: how to view analytics, how to manage candidates, how to invite team | Automated | Immediate |
| 7 | Check in after 3 days: "How's it going? Any candidates you like?" | Founder | Day 3 |
| 8 | Ask for testimonial after first hire (or after 30 days, whichever first) | Founder | Day 30 |

**If they push back** ("we already have an ATS"):
> "Kova works alongside your existing ATS. Think of it as a free distribution layer. Your jobs get seen by 10K+ candidates. Applications can forward to your existing system via webhooks. Zero migration needed."

**If they push back** ("we don't have time"):
> "Totally get it. I can set it up for you in 5 minutes. Just give me your company name and I'll deploy it and send you the link."

---

# 4. First 10,000 Candidates Strategy (June 3 - November 30, 2026)

## 4.1 SEO: Job Pages Indexed in Google for Jobs

This is the single highest-leverage candidate acquisition channel. Every job page on kova.sh has `JobPosting` JSON-LD structured data, which Google for Jobs ingests.

**Actions**:

| Action | Timeline | Expected Impact |
|--------|----------|----------------|
| Submit sitemap (`kova.sh/sitemap.xml`) to Google Search Console | Launch day | Crawl indexing begins within 48h |
| Ensure every job page has valid `JobPosting` JSON-LD (title, description, salary, location, datePosted, hiringOrganization) | Pre-launch | Google for Jobs eligibility |
| Auto-generate SEO landing pages for top search queries: `kova.sh/remote-engineering-jobs`, `kova.sh/startup-jobs-nyc`, `kova.sh/backend-engineer-jobs`, etc. | Week 2 post-launch | Long-tail organic traffic |
| Create 50 programmatic landing pages for: {role}-jobs-at-{stage}-startups, {role}-jobs-in-{city}, remote-{role}-jobs | Month 2 | 2,000+ indexed pages driving organic traffic |
| Monitor Google Search Console weekly: impressions, clicks, CTR, position | Ongoing | Iterate on titles/descriptions for CTR |

**SEO targets**:
- Month 1: 5,000 indexed pages, 10,000 organic impressions/month
- Month 3: 15,000 indexed pages, 100,000 organic impressions/month, 5,000 organic clicks/month
- Month 6: 25,000 indexed pages, 500,000 organic impressions/month, 25,000 organic clicks/month

## 4.2 Content Marketing

| Month | Content Piece | Type | Target Keywords | Distribution |
|-------|---------------|------|----------------|-------------|
| Jun | "2026 Startup Salary Report" | Data report | "startup salary," "engineer salary 2026," "Series A salary" | Blog, X, LinkedIn, Reddit, HN. Pitch to TechCrunch, The Pragmatic Engineer. |
| Jun | "How to Set Up a Careers Page in 5 Minutes" | Tutorial | "free careers page," "open source job board" | Blog, Dev.to, Hashnode, r/webdev |
| Jul | "Remote Startup Jobs: The Definitive 2026 Guide" | Long-form | "remote startup jobs," "remote engineering jobs" | Blog, SEO-optimized landing page |
| Jul | "Startup Hiring Benchmarks: Time-to-Hire, Cost-per-Hire, and More" | Data report | "time to hire startup," "cost per hire" | Blog, LinkedIn, X |
| Aug | "Series A Hiring: How to Build Your First 10-Person Engineering Team" | Playbook | "Series A hiring," "startup engineering team" | Blog, LinkedIn, founder communities |
| Aug | "The State of Technical Hiring 2026" | Annual report | "technical hiring 2026," "developer job market" | Blog, pitch to press |

## 4.3 Social Media

**Cadence**:
- Twitter/X (company): 5 posts/week (2 data insights, 1 product update, 1 job spotlight, 1 community/engagement)
- Twitter/X (founder): 3 posts/week (build-in-public updates, hiring insights, startup commentary)
- LinkedIn (company page): 3 posts/week (hiring insights, product updates, company spotlights)
- LinkedIn (founder): 2 posts/week (personal takes on hiring, startup life)

**Content types that perform**:
- Data nuggets: "We analyzed 5,000 startup job postings. The most in-demand skill in 2026 is..." (screenshot of chart)
- Job spotlights: "Coolest startup job of the week: {role} at {company}. {salary}. {why it's interesting}."
- Before/after: "Company X's old careers page vs. their new Kova board" (side by side)
- Milestone posts: "1,000 candidates on Kova." "100 companies deployed." (transparent numbers)

## 4.4 Community Engagement

| Community | Strategy | Frequency |
|-----------|----------|-----------|
| r/cscareerquestions | Answer hiring questions. Share salary data. Link to relevant Kova searches when genuinely helpful. | 3-5 comments/week |
| r/ExperiencedDevs | Share hiring benchmarks. Discuss startup vs. big tech compensation. | 2-3 comments/week |
| Hacker News (Who's Hiring threads) | First of every month: post "Kova aggregates {X}K startup jobs — search here: kova.sh" as a resource. | Monthly |
| Reactiflux Discord / Python Discord | Be helpful on career questions. Share relevant job postings when someone asks. | 2-3 comments/week |
| Blind | Share salary transparency data from Kova. | 1-2 posts/week |
| Dev.to / Hashnode | Cross-post blog content. Engage with comments. | Bi-weekly |

## 4.5 Referral Program

**Candidate referral (recognition-based, no cash in free phase)**:

```
Candidate Dashboard > Invite Friends
  -> Personal referral link: kova.sh/join?ref=cand_{id}
  -> Share via email, X, LinkedIn, or copy link
  -> Friend signs up and creates profile
  -> Referrer sees: "You've invited 4 friends. 2 have joined."
  -> Milestones:
     - 3 friends joined: "Super Connector" badge on profile
     - 10 friends joined: Featured on Kova leaderboard
     - Friend gets hired through Kova: "Matchmaker" badge
```

**Target**: 20% of new candidates come from referrals by Month 6.

## 4.6 Job Alerts & Email Digests

**Signup flows**:
- Homepage: "Get startup jobs in your inbox" email capture above the fold
- After search: "Get alerted when new {query} jobs are posted"
- After applying: "Get daily matches" checkbox (checked by default)
- Landing page (pre-launch): waitlist converts to digest automatically

**Digest format**:
- **Daily digest** (for active job seekers): Top 5 matches, new jobs in your saved searches, trending companies
- **Weekly digest** (default for new signups): Top 10 matches, salary insights, featured companies, hiring trends

**Targets**:
- Month 1: 2,000 digest subscribers
- Month 3: 8,000 digest subscribers
- Month 6: 20,000 digest subscribers
- Open rate target: 35%+ (high because content is personalized and actionable)

## 4.7 Candidate Acquisition Funnel Targets

| Month | New Candidates | Cumulative | Primary Source |
|-------|---------------|------------|---------------|
| Month 1 (Jun) | 2,000 | 2,750 (incl. 750 beta) | Launch channels (PH, HN, X, Reddit) + waitlist |
| Month 2 (Jul) | 2,500 | 5,250 | SEO beginning to kick in + content + social |
| Month 3 (Aug) | 3,000 | 8,250 | SEO growing + referrals + job alerts |
| Month 4 (Sep) | 3,500 | 11,750 | SEO as primary driver + "Powered by Kova" backlinks |
| Month 5 (Oct) | 4,000 | 15,750 | Compounding: SEO + referrals + digests + organic social |
| Month 6 (Nov) | 4,500 | 20,250 | All channels firing |

---

# 5. Growth Loops

Five self-reinforcing loops that compound over time.

## 5.1 Scrape-to-Convert Loop

```
Scraper discovers company → Scraper finds their jobs → Jobs appear on kova.sh (scraped) →
Outreach email to founder: "Your jobs are already getting views on Kova" →
Founder deploys board → Jobs become "verified" → More candidates trust and apply →
More companies see value → More companies deploy → Repeat
```

**Key metric**: Scrape-to-deploy conversion rate.
- Month 1: 2% of scraped companies deploy (scrape 2,000, convert 40)
- Month 6: 5% (scrape 5,000, convert 250)
- Month 12: 8% (flywheel + word of mouth)

## 5.2 Powered-by-Kova Backlink Loop

```
Company deploys board at careers.acme.com → Footer: "Powered by Kova" (links to kova.sh) →
Candidate visits acme.com/careers, sees a job they like but also sees "Powered by Kova" →
Clicks → Lands on kova.sh → Discovers 5,000+ more jobs → Signs up → Applies to multiple companies →
Companies get more applicants → More companies hear about Kova → Deploy → More backlinks → Repeat
```

**Key metric**: Referral traffic from "Powered by Kova" links.
- Month 1: 500 visits/month from board backlinks (25 boards)
- Month 3: 3,000 visits/month (100 boards)
- Month 6: 15,000 visits/month (300+ boards)
- Each board averages 50-100 career page visitors/month; 10% click "Powered by Kova"

## 5.3 Candidate Share Loop

```
Candidate finds great job on kova.sh → Shares with friend (X, LinkedIn, WhatsApp, email) →
Friend clicks tracked link (?ref=share_xyz) → Lands on job page → Signs up to apply →
Discovers more jobs → Shares their own favorites → Repeat
```

**Key metric**: Viral coefficient (K-factor).
- Target K-factor: 0.3 (every 10 candidates bring 3 more)
- This won't drive exponential growth alone, but adds 30% on top of other channels

## 5.4 OSS Community Loop

```
Developer finds Kova repo on GitHub → Stars/forks it → Deploys for their company →
Tells developer friends → They star/deploy → Repo trends on GitHub →
More developers discover it → More deployments → More jobs on platform → Repeat
```

**Key metric**: GitHub stars to deployment conversion.
- Target: 5% of people who star the repo eventually deploy a board
- 2,000 stars = 100 deployments

## 5.5 Content-to-SEO Loop

```
Publish salary report / hiring benchmark → Gets backlinks from press / blogs →
Domain authority increases → Job pages rank higher in Google → More organic traffic →
More candidates → More data → Better reports → More backlinks → Repeat
```

**Key metric**: Domain authority and organic traffic growth.
- Month 1: DA 15, 5K organic visits
- Month 6: DA 35, 25K organic visits
- Month 12: DA 50, 100K organic visits

---

# 6. Channel Strategy

## 6.1 Organic Channels

| Channel | Investment | Ramp Time | Month 6 Contribution |
|---------|-----------|-----------|---------------------|
| **SEO (job pages + landing pages)** | High: structured data, sitemaps, 50+ landing pages | 2-3 months to see results | 40% of candidate traffic |
| **Content marketing (blog + data reports)** | Medium: 2 posts/month, 1 data report/quarter | 1-2 months | 15% of candidate traffic |
| **Social media (X, LinkedIn)** | Medium: daily posting, engagement | Immediate but compounds | 15% of candidate traffic |
| **OSS community (GitHub, contributors)** | Medium: repo maintenance, community engagement | 1-2 months | 10% of company deployments |
| **"Powered by Kova" backlinks** | Free: automatic from board deployments | Scales with deployments | 20% of candidate traffic |

## 6.2 Outreach Channels

| Channel | Volume/Month | Cost | Expected Conversions |
|---------|-------------|------|---------------------|
| **Automated cold email (our engine)** | 1,000 contacts | Email infrastructure only ($100/month for sending domains + Resend) | 30-40 company deployments |
| **Twitter DMs** | 100 founders | Free (founder's time) | 5-8 deployments |
| **Warm intros** | 50 (from network + beta companies) | Free | 15-20 deployments |

## 6.3 Community Channels

| Community | Role | Investment |
|-----------|------|-----------|
| **Founder communities** (YC Slack, On Deck, Indie Hackers) | Share product, get feedback, recruit early adopters | 2-3 hours/week |
| **Dev communities** (Discord, Reddit, Dev.to) | Be helpful, share salary data, earn trust | 2-3 hours/week |
| **HR communities** (LinkedIn groups, HR tech Slacks) | Positioning for future HR platform upsell | 1 hour/week |

## 6.4 Partnership Channels

| Partner Type | Value Exchange | Target Partners | Timeline |
|-------------|---------------|----------------|----------|
| **Accelerators** | We provide free careers pages to their portfolio. They recommend Kova to new batches. | YC, Techstars, First Round, On Deck, South Park Commons, Entrepreneur First | Month 2-4 |
| **VC firms** | We provide hiring data/benchmarks to their portfolio ops teams. They recommend Kova to portfolio companies. | a16z portfolio ops, Sequoia scout network, First Round's Platform team | Month 3-6 |
| **Coworking spaces** | "Powered by Kova" job boards in their spaces (digital or physical). We feature their member companies. | WeWork, common desk spaces in SF/NYC/Austin | Month 4-6 |
| **Coding bootcamps** | We feature their graduates to hiring companies. They recommend Kova to students for job search. | App Academy, Hack Reactor, Flatiron, Lambda School | Month 3-5 |

**No paid advertising**. The entire budget is $0 for ads. All growth is organic, outreach-driven, or partnership-based. If we need to spend money, it goes to email infrastructure ($100/month), a Typesense Cloud instance ($50/month), and Anthropic API credits for AI matching ($200/month).

---

# 7. Content Calendar (First 3 Months)

## Month 1: June 2026 (Launch Month)

| Week | Blog | Social (X + LinkedIn) | Community |
|------|------|----------------------|-----------|
| **Week 1 (Jun 1-7)** | "Why We Built Kova" (launch day). "2026 Startup Salary Report" (launch day). "Set Up a Careers Page in 5 Minutes" (launch day). | Launch thread (X). Launch post (LinkedIn). Daily: respond to all PH/HN/Reddit comments. Share launch metrics transparently. | PH, HN, Reddit, Indie Hackers, Discord communities. |
| **Week 2 (Jun 8-14)** | "The Startup Hiring Playbook" (Jun 10). "OSS vs. SaaS Job Boards" (Jun 12). | 2 data nuggets from salary report. 1 product update ("1,000 candidates in first week"). 1 job spotlight. Company spotlight: beta partner. | Answer hiring questions on Reddit/HN. Join "Who's Hiring" thread if it falls on Jun 1. |
| **Week 3 (Jun 15-21)** | No new blog post (focus on distribution of existing content). | 2 data nuggets. 1 "behind the build" (technical architecture). 1 company spotlight. 1 candidate success story. | Cross-post salary report to Dev.to. Share tutorial on Hashnode. |
| **Week 4 (Jun 22-28)** | "Month 1 in the Open: Kova's First 30 Days" (transparent metrics post). | Month 1 numbers thread. 2 data insights. 1 product update. 1 job spotlight. | Share Month 1 metrics on Indie Hackers. Post in founder Slacks. |

## Month 2: July 2026 (Growth Month)

| Week | Blog | Social (X + LinkedIn) | Community |
|------|------|----------------------|-----------|
| **Week 5 (Jun 29 - Jul 5)** | "Remote Startup Jobs: The Definitive 2026 Guide" (Jul 1). | HN Who's Hiring comment (Jul 1). 3 social posts: remote work data, job spotlight, product update. | Reddit r/cscareerquestions: share remote job data. |
| **Week 6 (Jul 6-12)** | No new blog. Distribute remote jobs guide. | 2 data nuggets from remote jobs analysis. Company spotlight. Candidate testimonial. | Engage in X Spaces about startup hiring if opportunities arise. |
| **Week 7 (Jul 13-19)** | "Startup Hiring Benchmarks" data report. | Launch benchmarks report on social. 3 chart screenshots as separate posts. Tag VCs and HR thought leaders. | Pitch benchmarks report to The Pragmatic Engineer newsletter. |
| **Week 8 (Jul 20-26)** | "How {Company} Hired 5 Engineers in 30 Days with Kova" (case study). | Case study promotion. Product update (new feature shipped). 2 data nuggets. | Share case study in founder communities. |

## Month 3: August 2026 (Scaling Month)

| Week | Blog | Social (X + LinkedIn) | Community |
|------|------|----------------------|-----------|
| **Week 9 (Jul 27 - Aug 2)** | "Series A Hiring: Building Your First 10-Person Engineering Team." | HN Who's Hiring comment (Aug 1). 3 social posts. Milestone: 100 companies on Kova. | Reddit post: Series A hiring guide. |
| **Week 10 (Aug 3-9)** | No new blog. Distribution of Series A guide. | Company spotlights (2). Candidate success story. Product update. | Engage on Blind with salary data. |
| **Week 11 (Aug 10-16)** | "The State of Technical Hiring 2026" (major report). | Report launch thread. 5+ chart screenshots shared over the week. | Pitch report to TechCrunch, Protocol, The Information. If picked up, amplify on social. |
| **Week 12 (Aug 17-23)** | "Quarter 1 in the Open: Kova by the Numbers" (transparent metrics). | Q1 numbers thread. Celebrate milestones. Preview what's coming next. | Indie Hackers revenue/metrics update. Founder community updates. |

---

# 8. Milestones & Success Criteria

## 8.1 Week 1 Post-Launch (June 3-9)

| Metric | Target |
|--------|--------|
| Product Hunt rank | Top 5 Product of the Day |
| Hacker News | Front page for 4+ hours, 150+ points |
| GitHub stars | 300 |
| New company deployments (cumulative incl. beta) | 40 |
| New candidate signups | 1,500 |
| Jobs on platform (scraped + connected) | 5,500 |
| Waitlist-to-signup conversion | 60% |
| Applications submitted through Kova | 500 |
| kova.sh unique visitors | 15,000 |

## 8.2 Month 1 (June 30)

| Metric | Target |
|--------|--------|
| Company deployments (cumulative) | 60 |
| Connected boards (with license key) | 45 |
| Candidate signups (cumulative incl. beta) | 2,750 |
| Jobs on platform | 7,000 (5,500 scraped + 1,500 connected) |
| Applications submitted | 3,000 |
| GitHub stars | 800 |
| Email digest subscribers | 2,000 |
| kova.sh monthly unique visitors | 30,000 |
| Google-indexed pages | 5,000 |
| Organic search clicks | 500 |
| Blog post views (total) | 15,000 |
| NPS from beta + early companies | 50+ |

## 8.3 Month 3 (August 31)

| Metric | Target |
|--------|--------|
| Company deployments (cumulative) | 150 |
| Connected boards | 110 |
| Candidate signups | 8,250 |
| Jobs on platform | 15,000 (10,000 scraped + 5,000 connected) |
| Applications submitted (cumulative) | 15,000 |
| Hires attributed to Kova | 50 |
| GitHub stars | 2,000 |
| Email digest subscribers | 8,000 |
| kova.sh monthly unique visitors | 80,000 |
| Organic search clicks/month | 5,000 |
| Referral traffic from "Powered by Kova" | 3,000/month |
| Twitter/X followers (company) | 3,000 |

## 8.4 Month 6 (November 30)

| Metric | Target |
|--------|--------|
| Company deployments (cumulative) | 400 |
| Connected boards | 300 |
| Candidate signups | 20,000 |
| Jobs on platform | 30,000 (15,000 scraped + 15,000 connected) |
| Applications submitted (cumulative) | 60,000 |
| Hires attributed to Kova | 300 |
| GitHub stars | 5,000 |
| Email digest subscribers | 20,000 |
| kova.sh monthly unique visitors | 200,000 |
| Organic search clicks/month | 25,000 |
| Twitter/X followers (company) | 8,000 |
| Domain authority | 35 |
| Companies with 50+ employees (upsell candidates) | 30 |

## 8.5 Trigger for Next Phase: Building HR Platform Upsell

Begin building the HR platform upsell when ALL of the following are true:

| Condition | Threshold | Rationale |
|-----------|-----------|-----------|
| Connected boards | 200+ | Enough companies in the ecosystem to have a meaningful upsell funnel |
| Companies with 50+ employees | 20+ | These are the companies that actually need HRIS/payroll |
| Monthly hires via Kova | 50+ | Proves Kova delivers real hiring value (not just traffic) |
| Candidate-to-hire conversion | 0.5%+ | Platform matching quality is high enough to justify trust for deeper HR tools |
| Companies asking for more features | 10+ companies requesting payroll, HRIS, or performance features | Organic demand signal — build what they're asking for |
| Retention: 80%+ of boards still active after 90 days | Sustained | Companies are not churning — they see ongoing value |

**Expected trigger date**: Month 6-9 (November 2026 - February 2027). Begin scoping HR platform features when 3 of 6 conditions are met. Begin building when 5 of 6 are met.

---

# 9. Risk & Contingency

## 9.1 Product Hunt Launch Flops (< Top 20, < 100 upvotes)

**Probability**: 25%. Product Hunt is unpredictable and competitor launches can overshadow.

**Impact**: Lose one launch channel, miss 2,000-3,000 visitors and 200-300 signups on day 1.

**Contingency**:
- Product Hunt is ONE channel, not the only channel. HN, Reddit, X, and email still fire regardless.
- Do NOT relaunch on PH. One shot. Move on.
- Double down on Hacker News: the HN audience is a better fit anyway (technical, OSS-appreciating). Spend extra time in HN comments.
- Accelerate the content strategy: publish the salary report on launch day regardless. That's the real linkbait.
- Run a "failed Product Hunt launch" transparent thread on X: "We didn't crack PH today. Here's what we learned and what we're building anyway." This authenticity often generates more engagement than the PH launch itself.
- Redirect energy to outreach: manually reach out to 50 more founders in the first week.

## 9.2 Companies Deploy but Candidates Don't Come

**Probability**: 30%. This is the harder side of the marketplace to bootstrap.

**Impact**: Companies deploy, see zero applications, lose trust, disconnect boards.

**Signals**: After Month 1, < 1,000 candidate signups. < 500 applications submitted. Companies asking "where are the candidates?"

**Contingency**:
- **Seed candidates manually**: Reach out to 500 engineers/designers/PMs personally. Offer to upload their resume for them. White-glove onboarding.
- **Partner with coding bootcamps immediately**: App Academy, Hack Reactor, Flatiron graduates are actively job-seeking. Offer Kova as a job search tool to their career services departments. Target 200 candidates from bootcamp partnerships.
- **Aggregate more aggressively**: Expand scraping to include remote job boards (RemoteOK, We Work Remotely). Add these jobs to kova.sh. More jobs = more search traffic = more candidates.
- **Weekly "hot jobs" email**: Curate the 20 best jobs manually and send a digest to all signed-up candidates. High signal, low noise. Drives engagement.
- **Cross-post jobs to free job boards**: Post connected company jobs (with their permission) to HN Who's Hiring, Reddit hiring threads, and free job boards. Drive traffic back to kova.sh.
- **Invest in SEO sprint**: Hire a freelance SEO specialist for $2,000/month for 2 months. Focus on getting job pages indexed in Google for Jobs faster. This is the highest-ROI candidate acquisition channel long term.

## 9.3 Candidates Come but Companies Don't Deploy

**Probability**: 20%. Companies are harder to convert than candidates in many marketplace models.

**Impact**: Candidates sign up but only see scraped jobs (no "Verified" badges, no direct apply). Trust erodes.

**Signals**: After Month 1, < 30 company deployments. Outreach reply rate < 5%. Companies respond "not interested" or "we use Greenhouse."

**Contingency**:
- **Don't require deployment for value**: Make scraped jobs first-class. If a company's Greenhouse/Lever board is public, scrape it and display it cleanly. Candidates can apply via the original link. Kova still provides discovery value.
- **Reposition the value prop**: Instead of "deploy a board," pitch "free distribution for your existing jobs." No setup required. Their jobs are already on Kova. Just claim your company profile and verify the listings.
- **Build the "Claim Your Company" flow**: Company visits kova.sh, sees their scraped profile, clicks "Claim" -> verifies via domain email -> now they can edit their profile, manage listed jobs, and respond to candidate interest. Zero deployment friction.
- **Target companies on free ATS tiers**: Greenhouse and Lever charge per employee. Target companies on free tiers (< 10 employees) who might want to switch to a fully free tool.
- **Increase outreach volume**: 2,000 contacts/month instead of 1,000. Add LinkedIn outreach automation (via Phantombuster or similar). More touches = more conversions even at lower rates.

## 9.4 Scraping Gets Blocked

**Probability**: 40% for at least one major source. LinkedIn and Greenhouse actively fight scrapers.

**Impact**: Lose access to a data source. Jobs go stale. Database shrinks.

**Signals**: Scraper failure rate > 30% on a given source. IP blocks. CAPTCHAs. Legal cease-and-desist.

**Contingency**:
- **Diversify sources from day 1**: Never rely on a single source for > 30% of data. If LinkedIn blocks us, Greenhouse/Lever/Ashby public APIs still work. If those block us, company careers pages (custom scraping) still work.
- **Proxy rotation**: Use residential proxies (BrightData, Oxylabs) for sites that block datacenter IPs. Budget: $200/month.
- **Public API priority**: Greenhouse (`boards.greenhouse.io/{company}/jobs.json`), Lever (`api.lever.co/v0/postings/{company}`), and Ashby have public, documented APIs. These are the most reliable sources. Increase weight on these.
- **User-contributed data**: Allow companies to submit their jobs directly via the API or web form without deploying a board. "Add your jobs to Kova" form on kova.sh. This creates a non-scraping data source.
- **RSS/Atom feeds**: Many company blogs and career pages have RSS feeds. Subscribe to these for real-time job updates.
- **Legal**: Respect robots.txt. Identify as KovaBot. Include opt-out. If a company sends a C&D, comply immediately and remove their data. Don't fight legal battles during the free phase.

## 9.5 Low Engagement / High Churn

**Probability**: 35%. Companies deploy and forget. Candidates sign up and never return.

**Signals**: Board disconnection rate > 30% in first 90 days. Candidate return rate < 20% in first 30 days. Digest unsubscribe rate > 10%.

**Contingency**:
- **For companies**: Weekly automated "Your Kova Stats" email: "{X} people viewed your roles this week. {Y} applied. Your top match: {name}, 94% fit for {role}." Even if numbers are low, it shows activity and reminds them Kova exists.
- **For companies**: When a high-quality candidate matches (90%+), send a Slack notification or email immediately. Make the value tangible and timely.
- **For candidates**: Improve digest quality. Personalize based on their saved searches and application history. A/B test subject lines for open rate. Target: 35%+ open rate, 8%+ click rate.
- **For candidates**: Add "1-click apply" from the digest email itself (no need to visit kova.sh). Reduce friction to zero.
- **For both**: Ship features requested by beta users within 2 weeks. Show responsiveness. Build trust that Kova is actively maintained and improving.
- **Reactivation campaigns**: If a candidate hasn't logged in for 30 days, send: "3 new jobs match your profile since you last visited." Include the top 3 with match scores.

## 9.6 Technical Failure on Launch Day

**Probability**: 15%. Servers crash under load, search index corrupts, deploy button breaks.

**Contingency**:
- **Load test before launch**: Week 7 (May 27), simulate 10,000 concurrent users on kova.sh. Fix bottlenecks. Ensure Typesense handles 500 queries/second.
- **CDN caching**: Cloudflare CDN in front of everything. Static pages cached at edge. API rate-limited at 1,000 req/min. Search results cached for 60 seconds.
- **Staged rollout**: Open access to waitlist at 6 AM. Open to public at 7 AM (after confirming stability). This gives a 1-hour buffer.
- **Status page**: status.kova.sh (using Betteruptime or similar). If things break, communicate transparently. "We're experiencing high load. Working on it."
- **Rollback plan**: If the deploy button breaks, have a "manual deploy" guide ready as fallback. If search breaks, show a static curated list of top jobs.

---

# Summary: Key Numbers at a Glance

| Metric | Pre-Launch | Week 1 | Month 1 | Month 3 | Month 6 |
|--------|-----------|--------|---------|---------|---------|
| Jobs on platform | 5,000 | 5,500 | 7,000 | 15,000 | 30,000 |
| Companies (scraped) | 2,000 | 2,200 | 3,000 | 5,000 | 8,000 |
| Companies (deployed boards) | 25 | 40 | 60 | 150 | 400 |
| Candidate signups | 750 | 2,250 | 2,750 | 8,250 | 20,000 |
| Applications submitted | 0 | 500 | 3,000 | 15,000 | 60,000 |
| GitHub stars | 0 | 300 | 800 | 2,000 | 5,000 |
| Digest subscribers | 0 | 500 | 2,000 | 8,000 | 20,000 |
| Hires via Kova | 0 | 0 | 5 | 50 | 300 |
| Monthly unique visitors | 0 | 15,000 | 30,000 | 80,000 | 200,000 |
| Outreach emails/month | 0 | 250 | 1,000 | 1,000 | 1,000 |
| Marketing spend | $0 | $0 | $350 | $350 | $350 |

Marketing spend breakdown: $100/month email sending infrastructure, $50/month Typesense Cloud, $200/month Anthropic API credits. Everything else is time, not money.
