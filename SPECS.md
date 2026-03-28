# Ultimate HR Tech System — Product Specification

## Document Version: 1.0 | Date: 2026-03-28

---

# Table of Contents

1. [Vision & Philosophy](#1-vision--philosophy)
2. [System Architecture](#2-system-architecture)
3. [User Personas & Access Model](#3-user-personas--access-model)
4. [Core Modules](#4-core-modules)
5. [Data Model & Integration Architecture](#5-data-model--integration-architecture)
6. [AI & Automation Layer](#6-ai--automation-layer)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [Competitive Differentiation](#8-competitive-differentiation)
9. [Rollout Strategy](#9-rollout-strategy)

---

# 1. Vision & Philosophy

## 1.1 Product Vision

Build a **unified, AI-native HR platform** that manages the complete employee lifecycle — from workforce planning through alumni — in a single system, while delivering tailored experiences to every user type (employees, managers, recruiters, HR admins, executives, external stakeholders).

## 1.2 Design Principles

| Principle | What It Means |
|-----------|---------------|
| **Single Source of Truth** | One employee record, one data model, zero manual reconciliation. Every module reads/writes to the same core graph. |
| **User-Centric, Not Admin-Centric** | The system is designed for employees and managers first. HR admin efficiency follows naturally from good self-service. |
| **AI-Native, Not AI-Bolted** | AI is embedded in every workflow (screening, writing reviews, answering questions, predicting attrition) — not a separate add-on. |
| **Global-First** | Multi-country, multi-currency, multi-language, multi-entity from day one. Not an afterthought. |
| **Workflow > Features** | Ship configurable workflows, not rigid feature pages. Every org runs HR differently; the system adapts. |
| **Meet Users Where They Are** | Key actions happen in Slack/Teams/Email/Mobile. The full app is there when you need depth. |
| **Compliance as Infrastructure** | Compliance is built into data flows, not a reporting layer. The system prevents violations, not just detects them. |

## 1.3 Target Market

| Segment | Company Size | Key Needs |
|---------|-------------|-----------|
| **Primary** | Mid-market (100–2,000 employees) | Full platform, fast deployment, grows with them |
| **Secondary Up** | Enterprise (2,000–20,000) | Multi-entity, global payroll, advanced analytics |
| **Secondary Down** | Growth-stage (25–100) | Simple core HR + recruiting + payroll that scales |

## 1.4 Competitive Landscape & Positioning

| Competitor | Strength | Gap We Exploit |
|------------|----------|----------------|
| **Workday** | Enterprise depth | Expensive, 6–12 month implementation, poor SMB/mid-market UX |
| **Rippling** | HR + IT + Finance breadth | Modules lack depth vs. best-of-breed; sales-heavy culture |
| **BambooHR** | SMB ease of use | No real payroll depth, no global, weak analytics |
| **Deel/Remote** | Global EOR/contractors | Weak core HRIS, no performance/engagement/LMS |
| **Greenhouse** | Best-in-class ATS | Recruiting only — no HRIS, payroll, or lifecycle |
| **Lattice** | Performance + engagement | No payroll, no ATS, no core HR records |
| **ADP** | Payroll dominance | Dated UX, slow innovation, fragmented products |
| **HiBob** | Modern mid-market HRIS | No payroll processing, weak ATS, limited global |

**Our position**: The depth of Workday, the breadth of Rippling, the UX of BambooHR, the global reach of Deel, the recruiting power of Greenhouse, and the engagement tools of Lattice — in one platform, powered by AI.

---

# 2. System Architecture

## 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────────────┐  │
│  │ Web App  │  │Mobile App│  │Slack/Teams│  │Email/SMS Triggers  │  │
│  │ (React)  │  │(RN/Flutter)│ │  Bot     │  │                    │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────────────┘  │
└─────────────────────────┬───────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────────┐
│                      API GATEWAY                                     │
│  Authentication (SSO/SAML/OIDC) │ Rate Limiting │ RBAC │ Audit Log  │
└─────────────────────────┬───────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────────┐
│                    SERVICE LAYER (Microservices)                      │
│                                                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐ │
│  │  People Core │ │  Recruiting  │ │  Payroll     │ │ Time &     │ │
│  │  Service     │ │  Service     │ │  Engine      │ │ Attendance │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐ │
│  │  Performance │ │  Learning    │ │  Compensation│ │ Benefits   │ │
│  │  Service     │ │  Service     │ │  Service     │ │ Service    │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐ │
│  │  Engagement  │ │  Compliance  │ │  Analytics   │ │ Workflows  │ │
│  │  Service     │ │  Engine      │ │  Engine      │ │ Engine     │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────────┘ │
│  ┌──────────────┐ ┌──────────────┐                                  │
│  │  AI Service  │ │  Notification│                                  │
│  │  (LLM + ML) │ │  Service     │                                  │
│  └──────────────┘ └──────────────┘                                  │
└─────────────────────────┬───────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────────┐
│                      DATA LAYER                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐ │
│  │ PostgreSQL   │ │ Event Store  │ │ Search Index │ │ Object     │ │
│  │ (Primary DB) │ │ (Kafka)      │ │ (OpenSearch) │ │ Store (S3) │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐               │
│  │ Redis Cache  │ │ Analytics DW │ │ Vector DB    │               │
│  │              │ │ (ClickHouse) │ │ (Embeddings) │               │
│  └──────────────┘ └──────────────┘ └──────────────┘               │
└─────────────────────────────────────────────────────────────────────┘
```

## 2.2 Core Architecture Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Data Model** | Unified Employee Graph | Single employee record referenced everywhere. No syncing. |
| **Event Architecture** | Event-sourced via Kafka | Every change emits an event. Enables audit trails, real-time sync, and workflow triggers. |
| **Multi-tenancy** | Shared infrastructure, isolated data (row-level security) | Cost-efficient, easy to deploy updates, strong data isolation. |
| **Deployment** | Cloud-native (AWS/GCP), Kubernetes | Horizontal scaling, region-specific data residency for GDPR. |
| **API Design** | REST for CRUD, GraphQL for complex queries, Webhooks for events | REST for simplicity, GraphQL for flexible frontend needs, webhooks for integrations. |

## 2.3 The Employee Graph (Core Data Model)

The **Employee Graph** is the foundational innovation. Instead of siloed tables per module, every entity is a node in a connected graph:

```
                        ┌──────────────┐
                        │   PERSON     │
                        │  (Core Node) │
                        └──────┬───────┘
              ┌────────────────┼────────────────┐
              ▼                ▼                 ▼
     ┌────────────┐   ┌──────────────┐   ┌──────────────┐
     │ Employment │   │ Compensation │   │  Documents   │
     │  History   │   │   History    │   │              │
     └────────────┘   └──────────────┘   └──────────────┘
              │                │
     ┌────────┴────┐   ┌──────┴──────┐
     ▼             ▼   ▼             ▼
┌─────────┐ ┌──────┐ ┌──────┐ ┌──────────┐
│  Roles  │ │Teams │ │Benefits│ │  Equity  │
└─────────┘ └──────┘ └──────┘ └──────────┘
     │          │
     ▼          ▼
┌─────────┐ ┌──────────┐
│  Goals  │ │ Reports  │
│  & OKRs │ │ (People) │
└─────────┘ └──────────┘
```

**Key property**: When a promotion happens, the Employment node updates, Compensation node gets a new entry, the Org Chart re-renders, payroll picks up the new salary — all from ONE event. No batch sync. No stale data.

---

# 3. User Personas & Access Model

## 3.1 User Types & Role-Based Access

### Internal Users

| # | Persona | Primary Use | Interaction Frequency | Platform | Access Level |
|---|---------|-------------|----------------------|----------|-------------|
| 1 | **Employee** | Self-service: PTO, pay stubs, benefits, profile, learning | Weekly | Mobile-first | Own data only |
| 2 | **People Manager** | Approve requests, run reviews, view team data, hire | Daily–Weekly | Desktop + Mobile | Direct reports + team |
| 3 | **HR Admin / Generalist** | Employee records, onboarding, compliance, transactions | Daily (6–8h) | Desktop | Business unit scope |
| 4 | **Recruiter** | Source, screen, schedule, offer management | Daily (6–8h) | Desktop + Mobile | Candidate data, assigned reqs |
| 5 | **Hiring Manager** | Create reqs, review candidates, give feedback, approve offers | Intermittent | Mobile-first | Own requisitions only |
| 6 | **Comp & Benefits Specialist** | Salary bands, comp reviews, benefits admin, equity | Daily | Desktop | All comp data (sensitive) |
| 7 | **Payroll Admin** | Process payroll, tax compliance, deductions | Daily (peaks at cycle) | Desktop | Highly sensitive financial data |
| 8 | **L&D Manager** | Training programs, compliance training, skill tracking | Daily | Desktop | Learning data org-wide |
| 9 | **People Analytics** | Dashboards, reports, predictive models | Daily (6–8h) | Desktop | Broad read access (governed) |
| 10 | **HR Director / CHRO** | Strategy, analytics, workforce planning, exec reporting | Daily (dashboards) | Desktop + Mobile | Organization-wide |
| 11 | **Executive / C-Suite** | Headcount dashboards, org health, cost metrics | Weekly | Mobile + Desktop | Aggregate metrics, sensitive exec data |
| 12 | **IT Admin** | System config, SSO, integrations, provisioning | As needed | Desktop | System admin, no employee data |
| 13 | **Finance** | Payroll costs, headcount budget, audit trails | Monthly | Desktop | Financial + headcount data |
| 14 | **Legal / Compliance** | Compliance reports, policy management, audit | As needed | Desktop | Compliance-scoped read access |

### External Users

| # | Persona | Primary Use | Access Level |
|---|---------|-------------|-------------|
| 15 | **Job Candidate** | Apply, schedule interviews, accept offers | Candidate portal only |
| 16 | **Contractor** | Time tracking, invoicing, limited self-service | Contractor-scoped |
| 17 | **Staffing Agency** | Submit candidates, manage placements | Agency portal |
| 18 | **Benefits Broker** | Plan management, enrollment data | Benefits-scoped |
| 19 | **Background Check Vendor** | Verification workflows | Verification-scoped |
| 20 | **External Auditor** | Compliance data, read-only reports | Audit-scoped read-only |

## 3.2 Permission Architecture

```
Organization
  └── Entity (Legal Entity / Country)
       └── Business Unit
            └── Department
                 └── Team
                      └── Individual

Permissions = Role (what you can do) × Scope (whose data you see)
```

**Row-Level Security**: Every data query is filtered by the user's scope. A manager sees their direct reports. An HR generalist sees their assigned business unit. An executive sees the org. This is enforced at the database level, not the application level.

**Sensitive Data Tiers**:
- **Tier 1 (General)**: Name, title, department, work email, org chart position
- **Tier 2 (Personal)**: Home address, phone, emergency contacts, DOB
- **Tier 3 (Sensitive)**: SSN/tax ID, bank details, compensation, performance ratings
- **Tier 4 (Restricted)**: Medical/disability, legal proceedings, investigation records

Each tier requires explicit role assignment and all access is audit-logged.

---

# 4. Core Modules

## 4.1 People Core (HRIS)

The central system of record. Every other module extends this.

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Employee Profile** | Unified profile: personal info, employment history, comp history, documents, org position, skills, certifications | P0 |
| **Org Chart** | Interactive, real-time org chart. Drag-and-drop reorgs. Matrix reporting support. Span-of-control analytics. | P0 |
| **Employee Directory** | Searchable directory with filters (department, location, skills, title). Photo, pronouns, timezone, Slack handle. | P0 |
| **Document Management** | Upload, categorize, e-sign, version control. Auto-reminders for expiring docs (certifications, visas, licenses). | P0 |
| **Self-Service Portal** | Employee hub: PTO balances, pay stubs, benefits, personal info updates, tasks, company directory, internal job board. | P0 |
| **Workflow Engine** | Configurable approval workflows for any HR action (transfers, promotions, leaves, data changes). Multi-level, conditional routing. | P0 |
| **Multi-Entity Management** | Multiple legal entities, each with own policies, currencies, and compliance rules. Unified reporting across all. | P0 |
| **Custom Fields & Objects** | Admin-configurable custom fields on any entity. Custom objects for org-specific data (e.g., project assignments, security clearances). | P1 |
| **HR Help Desk** | Ticketing system for employee HR inquiries. AI-powered auto-responses for common questions. SLA tracking. | P1 |
| **Policy Management** | Policy library with version control, acknowledgment tracking, and automated distribution to relevant employees. | P1 |

### Key Workflows

**Onboarding Orchestration**:
```
Offer Accepted
  → Auto-create employee record (from candidate data, zero re-entry)
  → Trigger document collection (I-9, W-4, direct deposit, agreements)
  → Trigger IT provisioning (laptop order, account creation, access setup)
  → Auto-enroll in benefits (30-day enrollment window)
  → Auto-assign compliance training
  → Auto-assign buddy (matching algorithm: same team, 6+ months tenure)
  → Generate 30/60/90 day plan template for manager
  → Schedule orientation session based on start date cohort
  → Send welcome packet with company info, team intro, first-week agenda
  → Track completion of all tasks with escalation for overdue items
```

**Offboarding Orchestration**:
```
Termination Date Set
  → Trigger exit interview scheduling
  → Generate knowledge transfer checklist
  → Schedule access revocation (immediate for involuntary, end-of-day for voluntary)
  → Calculate final paycheck (PTO payout, prorated amounts per state law)
  → Generate COBRA notification
  → Trigger equipment return workflow
  → Archive email and files per retention policy
  → Auto-create backfill requisition (if approved)
  → Add to alumni network
```

---

## 4.2 Talent Acquisition (ATS + CRM)

Full-lifecycle recruiting: plan → source → screen → interview → offer → hire.

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Job Requisition Management** | Create reqs with pre-populated job family defaults. Multi-level approval routing. Budget validation against workforce plan. | P0 |
| **Job Distribution** | One-click post to 200+ job boards (LinkedIn, Indeed, Glassdoor, niche boards). Internal job board for mobility. | P0 |
| **Candidate Pipeline** | Visual Kanban pipeline. Customizable stages per job family. Bulk actions. Duplicate detection and merge. | P0 |
| **AI Resume Screening** | AI-powered screening that scores candidates against job requirements with explainable matching. Configurable auto-reject/advance thresholds. | P0 |
| **Interview Scheduling** | Self-schedule links for candidates. Reads interviewer calendar availability. Panel scheduling. Automated reminders. Timezone-aware. | P0 |
| **Structured Scorecards** | Configurable interview scorecards with rating rubrics per competency. Mobile-optimized for hiring managers. 2-minute completion target. | P0 |
| **Offer Management** | Offer letter generation from templates with auto-populated comp data. Approval routing. E-signature. Expiration tracking. | P0 |
| **Candidate CRM** | Talent pools for passive candidates. Nurture campaigns with email sequences. Source tracking with ROI analytics. | P1 |
| **Referral Management** | Employee referral portal with tracking. Automated bonus payout upon hire milestone (configurable: at hire, at 90 days). | P1 |
| **Hiring Analytics** | Pipeline velocity, source effectiveness, time-to-fill, offer acceptance rate, quality-of-hire (12-month performance correlation), recruiter productivity, DEI funnel analysis. | P0 |
| **Collaborative Hiring** | @mentions, shared notes, interview debrief tools, hiring committee decision workflows. | P1 |
| **Background Check Integration** | Automated initiation upon offer acceptance. Status tracking. Adverse finding adjudication workflow. Vendors: Checkr, Sterling, HireRight. | P0 |
| **Agency Portal** | External portal for staffing agencies to submit candidates, track status, and manage placements. Fee tracking. | P2 |

### Key Differentiators vs. Competitors

- **Zero re-entry**: Candidate data flows directly into employee record upon hire — no manual transfer.
- **AI screening with explanation**: Not a black box. Shows exactly why a candidate scored high/low against each requirement.
- **Hiring manager experience**: All key actions (review candidate, give feedback, approve offer) available via Slack/email notification — no ATS login required.
- **Scheduling that actually works**: Built-in scheduling (no separate tool needed) that handles panel interviews, timezone math, and interviewer load balancing.

---

## 4.3 Compensation & Benefits

### Compensation Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Job Architecture** | Define levels (IC1–IC6, M1–M5), job families, and career tracks. Map every role to the architecture. | P0 |
| **Salary Bands** | Min/mid/max bands per level, job family, and geography. Geographic differentials. Band width and overlap configuration. | P0 |
| **Market Benchmarking** | Integrate market data feeds (Pave, Levels.fyi, Radford, Mercer). Auto-compare internal pay to market percentile targets. | P1 |
| **Comp Review Cycles** | Full workflow: budget cascading → manager proposals → HR review → calibration sessions → multi-level approval → communication. All in-platform, zero spreadsheets. | P0 |
| **Pay Equity Analytics** | Regression-based pay equity analysis by gender, race, and intersectional groups. Auto-flag disparities. Remediation modeling. | P0 |
| **Total Rewards Statements** | Auto-generated per-employee statements showing: base, bonus, equity, benefits value, employer tax contributions, perks. | P1 |
| **Equity Management** | Grant tracking (ISOs, NSOs, RSUs), vesting schedules, exercise windows, 409A valuations, tax implications modeling, termination equity treatment. | P1 |
| **Compa-Ratio Dashboard** | Real-time view of where every employee sits within their band. Alerts for above-max or below-min. | P0 |

### Benefits Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Benefits Marketplace** | All plans (medical, dental, vision, life, disability, 401k, HSA/FSA, perks) in one enrollment interface with plan comparison tools. | P0 |
| **Decision Support** | AI-powered plan recommendations based on employee profile (age, family size, health needs, financial situation). Cost calculators. | P1 |
| **Open Enrollment** | Configurable enrollment windows. Communication campaigns. Deadline reminders. Auto-rollover for employees who don't make changes. | P0 |
| **Life Event Changes** | Qualifying life event triggers benefits change window. Guided workflow for marriage, birth, divorce, etc. | P0 |
| **Carrier Connectivity** | EDI feeds to benefits carriers for real-time enrollment data sync. Eliminating manual carrier file management. | P0 |
| **ACA Compliance** | Automated ACA tracking: variable-hour employee measurement, 1094-C/1095-C generation, affordability testing. | P1 |
| **COBRA Administration** | Automated COBRA notification, election tracking, and premium collection. Or integration with third-party COBRA admin. | P1 |

---

## 4.4 Payroll Engine

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Multi-Country Payroll** | Process payroll in 50+ countries from a single interface. Country-specific tax engines, statutory contributions, and reporting. | P0 |
| **US Payroll (Deep)** | Federal, state, local tax calculation. All 50 states. Multi-state employees (remote work tax nexus). Automatic tax code updates. | P0 |
| **Pay Schedules** | Support weekly, biweekly, semi-monthly, monthly. Multiple schedules per entity. Off-cycle payroll runs. | P0 |
| **Pre-Payroll Validation** | Automated audit before processing: flags missing data, unusual amounts, new hires without complete setup, termed employees with pending pay. | P0 |
| **Deduction Management** | Pre-tax and post-tax deductions. Automatic ordering per legal requirements. Garnishment processing with jurisdiction-specific rules. | P0 |
| **Tax Filing & Deposits** | Automated federal/state tax deposits on schedule. Quarterly filings (941). Annual filings (940, W-2, 1099). State equivalents. | P0 |
| **Direct Deposit & Pay Cards** | ACH file generation. Split deposits. Pay card option for unbanked employees. On-demand pay (earned wage access). | P0 |
| **Retroactive Calculations** | Automatic retro-pay calculation when effective-dated changes are entered after the pay period has closed. | P0 |
| **GL Integration** | Automated journal entries to general ledger. Configurable account mapping. Cost center and department allocation. | P0 |
| **Contractor Payments** | Invoice management, 1099 tracking, multi-currency payments for international contractors. | P1 |
| **Year-End Processing** | W-2 generation with employee self-service access. 1099-NEC for contractors. ACA forms. State reconciliations. Amendment processing (W-2c). | P0 |
| **Payroll Analytics** | Total labor cost, cost per employee, payroll accuracy rate, payroll processing time, tax liability forecasting. | P1 |

### Key Differentiators

- **Unified with HR**: Employee changes (hire, term, promotion, transfer, address change) flow directly to payroll. No manual data entry, no batch sync, no discrepancies.
- **Smart validation**: The pre-payroll engine catches errors before they become expensive mistakes. Variance detection vs. prior period. Missing data alerts. Negative net pay warnings.
- **Global from one screen**: Process US payroll and UK payroll from the same interface. Unified reporting across countries.

---

## 4.5 Time & Attendance

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Time Tracking** | Web/mobile clock in/out. GPS-enabled for field workers. QR code / NFC for physical locations. Biometric integration. | P0 |
| **PTO Management** | Configurable accrual policies (by tenure, level, location). Request/approval workflow. Real-time balance visibility. Calendar view. Blackout periods. | P0 |
| **Leave Management** | All leave types: vacation, sick, personal, bereavement, jury duty, parental, FMLA, military, sabbatical. State-specific paid leave compliance. | P0 |
| **Shift Scheduling** | Visual schedule builder. Shift templates. Open shift bidding. Swap requests. Minimum rest compliance. Overtime forecasting. | P1 |
| **Timesheet Approvals** | Manager approval workflow. Automated reminders before payroll deadline. Bulk approval. Exception-based review. | P0 |
| **Overtime Management** | FLSA compliance (weekly). State-specific rules (CA daily OT). Pre-approval workflows. Real-time overtime alerts. | P0 |
| **Absence Analytics** | Absenteeism rates, PTO utilization trends, overtime costs, Bradford Factor scores. | P1 |
| **Team Calendar** | Unified view of who's out, who's on which shift, and coverage gaps. | P0 |

---

## 4.6 Performance Management

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Goal Management** | OKRs and KPIs. Company → team → individual goal cascade with alignment visualization. Progress tracking. Goal weighting. | P0 |
| **Continuous Feedback** | Real-time peer and manager feedback. Praise/recognition. Linked to goals and competencies. Public or private. | P0 |
| **1:1 Meeting Tools** | Shared agendas, recurring scheduling, notes, action items. AI-suggested talking points based on recent feedback, goal progress, and upcoming deadlines. | P1 |
| **Performance Reviews** | Configurable review cycles (annual, semi-annual, quarterly). Self-assessment + manager assessment + 360/peer feedback. | P0 |
| **Review Calibration** | Calibration session tool: managers see proposed ratings across their teams, HR facilitates cross-team calibration, rating distribution visualization. | P0 |
| **Competency Framework** | Define competencies per level and role. Rate employees against competencies. Gap analysis drives L&D. | P1 |
| **PIP Management** | Structured performance improvement plan workflow: goals, milestones, weekly check-ins, documentation, outcome decision. Legal review integration. | P1 |
| **Promotion Workflow** | Nomination → criteria validation → review committee → approval → comp adjustment → announcement. Tied to competency framework and calibration. | P1 |
| **Performance Analytics** | Rating distribution, calibration drift, goal completion rates, review completion tracking, promotion velocity by demographic. | P0 |

### Key Differentiators

- **AI-assisted review writing**: Manager writes bullet points; AI drafts a constructive, well-structured review. Manager edits and finalizes. Reduces time from 45 min to 10 min per review.
- **Anti-recency-bias**: System prompts managers with data from the entire review period (feedback received, goals completed, notable contributions) — not just the last month.
- **Calibration without spreadsheets**: Visual calibration tool replaces the "export to Excel, reformat, import" dance.

---

## 4.7 Learning & Development

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Course Management** | Create, curate, and manage learning content. Support for SCORM, video, documents, quizzes. | P0 |
| **Learning Paths** | Multi-course sequences tied to roles, skills, or career tracks. Prerequisite management. | P0 |
| **Compliance Training** | Auto-assignment based on role, location, and regulatory requirements. Completion tracking. Escalation for overdue. 100% completion dashboards. | P0 |
| **External Content Integration** | Integrate LinkedIn Learning, Coursera, Udemy Business, and other providers. Unified completion tracking. | P1 |
| **Skill Taxonomy** | Organization-wide skill catalog. Self-assessment + manager validation. Map skills to roles. Skill gap analysis. | P1 |
| **Career Pathing** | Visual career ladders (IC and management tracks). Competency requirements per level. Internal mobility recommendations. | P1 |
| **Certification Tracking** | Track certifications with expiration dates. Auto-reminders for renewal. Recertification auto-enrollment. | P0 |
| **Learning Analytics** | Completion rates, time-to-completion, assessment scores, skill gap closure, learning ROI (correlation with performance and retention). | P1 |
| **Budget Management** | Per-employee L&D budget tracking. Tuition reimbursement requests and approvals. Conference/event management. | P2 |

---

## 4.8 Employee Engagement

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Pulse Surveys** | Configurable short surveys (5–15 questions). Scheduled (weekly/monthly/quarterly). Anonymous with minimum threshold (5 respondents). Benchmarking. | P0 |
| **eNPS** | Automated Employee Net Promoter Score tracking with trend analysis and drill-down. | P0 |
| **Recognition & Rewards** | Peer-to-peer recognition tied to company values. Points-based rewards. Milestone celebrations (work anniversaries, birthdays). Public feed. | P1 |
| **Sentiment Analysis** | AI-powered analysis of open-ended survey responses. Theme extraction. Sentiment trending over time. | P1 |
| **Manager Insights** | Team engagement dashboard for managers with action recommendations. "Your team's engagement dropped 12% — here are 3 things to try." | P1 |
| **Anonymous Feedback Channel** | Safe channel for employees to raise concerns. Routed to HR. Two-way anonymous communication. | P1 |
| **Action Planning** | From survey results to action items. Track commitments and follow-through. Close the feedback loop with employees. | P1 |
| **Exit Surveys** | Structured exit interviews with data aggregation. Trend analysis of departure reasons. | P0 |

---

## 4.9 Workforce Planning & Analytics

### Workforce Planning Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Headcount Planning** | Scenario modeling: plan headcount by department with fully-loaded cost calculations. Budget approval workflows. Planned vs. actual tracking. | P0 |
| **Org Design** | Visual org design tool. Model reorgs before implementing. Impact analysis (reporting changes, comp implications). | P1 |
| **Succession Planning** | 9-box grid (performance × potential). Successor mapping for critical roles. Readiness tracking. Flight risk indicators. | P1 |

### Analytics Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Executive Dashboard** | Real-time KPIs: headcount, turnover, time-to-fill, engagement score, DEI metrics, cost-per-hire. Sub-3-second load. | P0 |
| **Self-Service Analytics** | Drag-and-drop report builder for HR users. Pre-built templates for common analyses. Filtered by user's scope (RBAC). | P0 |
| **DEI Analytics** | Representation at every level. Hiring funnel demographic analysis. Promotion rates by group. Attrition by group. Intersectional analysis. | P0 |
| **Predictive Models** | Flight risk prediction. Time-to-fill forecasting. Hiring success prediction. Workforce demand modeling. | P1 |
| **Natural Language Queries** | Ask questions in English: "Show me voluntary turnover in engineering for Q4 by tenure band." AI generates the report. | P1 |
| **Benchmarking** | Compare metrics against industry benchmarks. Sourced from anonymized platform data (with customer opt-in). | P2 |
| **People Data Warehouse** | Unified data model across all modules. Pre-built ETL. SQL access for advanced analysts. API access for BI tools. | P0 |
| **Scheduled Reports** | Auto-generate and distribute reports on schedule (weekly headcount email to execs, monthly DEI report to CHRO). | P1 |

---

## 4.10 Compliance Engine

The compliance engine is not a module — it's infrastructure that runs across all modules.

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Multi-Jurisdiction Rule Engine** | Configurable rules per country, state, and city. Automatically applied to all HR workflows. Auto-updated as laws change. | P0 |
| **I-9 Management** | Digital I-9 completion. Section 1 (employee) and Section 2 (employer) with document verification. E-Verify integration. Re-verification alerts. | P0 |
| **EEO Reporting** | Automated EEO-1 data compilation. Job category mapping. Filing-ready report generation. | P0 |
| **Pay Transparency** | Automatic salary range inclusion in job postings for jurisdictions requiring it (CO, NY, CA, WA, etc.). | P0 |
| **Data Privacy (GDPR/CCPA)** | Data subject access request (DSAR) workflow. Right to deletion. Consent management. Data processing agreements. Cross-border transfer compliance. Data retention automation. | P0 |
| **Audit Trail** | Every data access and change is logged: who, what, when, where, and why. Tamper-proof. Exportable for auditors. | P0 |
| **Compliance Calendar** | Automated tracking of all compliance deadlines (filings, training renewals, visa expirations, certification renewals). | P1 |
| **Policy Acknowledgment** | Automated policy distribution with read-and-acknowledge tracking. Version control. Re-acknowledgment on updates. | P1 |
| **Labor Law Alerts** | Monitoring service for relevant law changes. Alerts to compliance team. Impact assessment tooling. | P2 |

---

## 4.11 Notification & Communication Hub

### Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Omni-Channel Delivery** | Every notification can be delivered via: in-app, email, Slack/Teams, SMS, mobile push. User preference controls. | P0 |
| **Smart Routing** | System determines the right channel based on urgency and user behavior. Urgent approvals → push + Slack. FYIs → email digest. | P1 |
| **Action-in-Channel** | Users can take actions (approve PTO, submit feedback, complete a survey) directly from Slack/email without visiting the app. | P0 |
| **Digest Mode** | Aggregate non-urgent notifications into daily/weekly digests to prevent notification fatigue. | P1 |
| **Escalation Chains** | Configurable escalation: if a manager doesn't approve PTO within 48h, escalate to skip-level. If training isn't completed by due date, escalate to HR. | P0 |
| **Company Announcements** | Broadcast announcements with targeting (by department, location, level). Acknowledgment tracking. | P1 |

---

## 4.12 AI Copilot

An AI assistant embedded throughout the platform, not a standalone chatbot.

### Capabilities

| Capability | Description | Where It Shows Up |
|------------|-------------|-------------------|
| **HR Help Desk Bot** | Answers employee questions about policies, PTO balances, benefits, payroll. Reduces HR ticket volume by 40–60%. | Employee self-service portal, Slack |
| **Resume Screening** | Scores and ranks candidates against job requirements with explainable reasoning. | Recruiting pipeline |
| **Review Writing Assistant** | Turns manager bullet points into well-written, constructive performance reviews. Flags potential bias. | Performance reviews |
| **Job Description Generator** | Generates inclusive, compelling job descriptions from role requirements. Checks for biased language. | Requisition creation |
| **Compensation Recommender** | Suggests offer amounts based on candidate experience, market data, internal equity, and budget. | Offer creation |
| **Meeting Prep** | Before a 1:1, provides manager with: recent feedback received, goal progress, upcoming deadlines, tenure milestones. | 1:1 meeting tool |
| **Attrition Predictor** | ML model that identifies employees at flight risk based on engagement, compensation, tenure, manager quality, and behavioral signals. | Manager dashboard, HR alerts |
| **Policy Navigator** | Natural language interface for complex policy questions: "What's the parental leave policy for a California employee who's been here 8 months?" | Employee self-service, HR admin |
| **Analytics Copilot** | Natural language queries on HR data: "What was our engineering attrition in Q3 among employees with < 2 years tenure?" | Analytics module |
| **Onboarding Assistant** | Guides new hires through their first 30 days with personalized checklists, resource recommendations, and check-ins. | Employee portal, Slack |

---

# 5. Data Model & Integration Architecture

## 5.1 Core Entities

```
Person
├── personal_info (name, DOB, SSN, address, contacts)
├── employment[] (entity, department, team, title, level, status, dates)
├── compensation[] (base, bonus_target, equity_grants, effective_dates)
├── benefits_enrollments[] (plan, coverage_level, dependents, dates)
├── documents[] (type, file, signed, expiration_date)
├── time_entries[] (clock_in, clock_out, type, approved_by)
├── leave_balances[] (type, accrued, used, available)
├── goals[] (title, description, key_results[], status, period)
├── feedback[] (from, to, content, type, date)
├── reviews[] (cycle, self_assessment, manager_assessment, peer_feedback[], rating)
├── learning[] (course, status, completion_date, score, certification)
├── skills[] (skill, proficiency_level, validated_by, date)
├── compliance[] (type, status, due_date, completed_date)
└── notes[] (author, content, category, visibility, date)

Organization
├── entities[] (legal_entity, country, currency, policies)
├── departments[] (name, parent, head, budget)
├── teams[] (name, department, manager, members[])
├── locations[] (address, timezone, type)
├── job_families[] (name, levels[], salary_bands[])
└── policies[] (type, jurisdiction, content, version, effective_date)

Candidate (extends Person on hire)
├── applications[] (job, source, stage, scores[], events[])
├── interviews[] (type, interviewers[], scorecard, date)
├── offers[] (compensation, status, expiration)
└── referral (referrer, bonus_status)

Job_Requisition
├── title, description, requirements[]
├── job_family, level, salary_band
├── department, hiring_manager, recruiter
├── approvals[] (approver, status, date)
├── postings[] (channel, url, status)
└── pipeline_metrics (applications, screens, interviews, offers)
```

## 5.2 Event-Driven Architecture

Every state change emits an event to Kafka:

```
employee.hired         → triggers: onboarding, payroll setup, IT provisioning
employee.promoted      → triggers: comp change, title update, org chart, new access
employee.transferred   → triggers: manager change, team update, policy update
employee.terminated    → triggers: offboarding, final pay, access revocation, COBRA
compensation.changed   → triggers: payroll update, total rewards refresh
leave.requested        → triggers: manager notification, calendar update
review.completed       → triggers: analytics update, comp review input
training.completed     → triggers: compliance check, certification update
```

Other services subscribe to events they care about. This eliminates point-to-point integrations and enables real-time propagation.

## 5.3 External Integrations

| Category | Integrations | Method |
|----------|-------------|--------|
| **Identity** | Okta, Azure AD, Google Workspace, OneLogin | SCIM + SAML/OIDC |
| **Communication** | Slack, Microsoft Teams, Gmail, Outlook | API + Bot framework |
| **Job Boards** | LinkedIn, Indeed, Glassdoor, ZipRecruiter, niche boards | API + XML feeds |
| **Background Check** | Checkr, Sterling, HireRight | API |
| **Benefits Carriers** | Medical/dental/vision/life carriers | EDI (834/835) + API |
| **Payroll Tax** | Federal (IRS), State agencies | Direct filing + API |
| **Accounting** | QuickBooks, Xero, NetSuite, SAP | API + GL export |
| **BI Tools** | Tableau, Power BI, Looker | API + Data warehouse access |
| **Calendar** | Google Calendar, Outlook Calendar | API |
| **E-Signature** | DocuSign, HelloSign, PandaDoc (or built-in) | API |
| **Banking** | ACH networks, international payment rails | Secure file transfer + API |
| **Learning Content** | LinkedIn Learning, Coursera, Udemy Business | LTI + API |
| **IT/MDM** | Jamf, Intune, Kandji | API (for device provisioning) |
| **EOR Partners** | Country-specific employers of record for global hiring | API |

## 5.4 API Strategy

- **Public REST API**: Full CRUD on all entities. OAuth 2.0. Webhooks for events. Rate-limited. Versioned.
- **GraphQL**: For complex frontend queries and custom reporting.
- **Webhooks**: Push events to external systems in real-time.
- **Bulk API**: For data migration, large imports, and batch operations.
- **Marketplace**: Third-party app marketplace with vetted integrations.

---

# 6. AI & Automation Layer

## 6.1 AI Architecture

```
┌────────────────────────────────────────────┐
│              AI Service Layer              │
│                                            │
│  ┌──────────────────────────────────────┐  │
│  │      LLM Layer (Claude/GPT-4o)      │  │
│  │  - Text generation (reviews, JDs)   │  │
│  │  - Q&A (policy questions, help)     │  │
│  │  - Summarization (meeting notes)    │  │
│  │  - Classification (resume scoring)  │  │
│  └──────────────────────────────────────┘  │
│  ┌──────────────────────────────────────┐  │
│  │      ML Layer (Custom Models)       │  │
│  │  - Flight risk prediction           │  │
│  │  - Time-to-fill forecasting         │  │
│  │  - Compensation benchmarking        │  │
│  │  - Candidate-job matching           │  │
│  │  - Anomaly detection (payroll)      │  │
│  └──────────────────────────────────────┘  │
│  ┌──────────────────────────────────────┐  │
│  │      RAG Layer (Knowledge Base)     │  │
│  │  - Company policies                 │  │
│  │  - Benefits documentation           │  │
│  │  - Employee handbook                │  │
│  │  - Compliance regulations           │  │
│  └──────────────────────────────────────┘  │
└────────────────────────────────────────────┘
```

## 6.2 Workflow Automation Engine

A no-code/low-code automation builder:

```
WHEN [trigger]
  IF [conditions]
    THEN [actions]
    ELSE [alternative actions]
  NOTIFY [people] via [channel]
  WAIT FOR [approval/event/time]
  ESCALATE after [duration]
```

**Pre-built templates**:
- Onboarding orchestration (15+ steps across 5 teams)
- Offboarding orchestration (12+ steps)
- Performance review cycle management
- Compensation review workflow
- Benefits open enrollment
- Compliance training assignment
- PTO approval with team coverage check
- Promotion approval chain
- Visa expiration action plan

**Custom workflows**: Admins build their own using a visual drag-and-drop builder.

---

# 7. Non-Functional Requirements

## 7.1 Security

| Requirement | Specification |
|------------|---------------|
| **Encryption at Rest** | AES-256 for all data. Customer-managed keys (BYOK) for enterprise. |
| **Encryption in Transit** | TLS 1.3 for all connections. Certificate pinning for mobile apps. |
| **Authentication** | SSO (SAML 2.0, OIDC), MFA (TOTP, WebAuthn), password policy enforcement. |
| **Authorization** | Attribute-based access control (ABAC) with row-level security. |
| **Audit Logging** | Immutable audit log for every data access and modification. 7-year retention. |
| **SOC 2 Type II** | Annual certification. Continuous monitoring. |
| **Penetration Testing** | Annual third-party pen testing. Quarterly automated scanning. Bug bounty program. |
| **Data Residency** | Region-specific data storage (US, EU, APAC) for GDPR/regulatory compliance. |
| **Secrets Management** | No credentials in code. HSM-backed secret storage. Regular rotation. |

## 7.2 Performance

| Metric | Target |
|--------|--------|
| **Page Load** | < 2 seconds (P95) |
| **API Response** | < 200ms (P95) for reads, < 500ms (P95) for writes |
| **Search** | < 500ms for employee directory search across 100K+ records |
| **Payroll Processing** | < 5 minutes for 10,000 employees |
| **Report Generation** | < 10 seconds for standard reports, < 60 seconds for complex analytics |
| **Uptime** | 99.95% (excluding scheduled maintenance) |
| **Concurrent Users** | Support 50,000+ simultaneous users |

## 7.3 Scalability

| Dimension | Target |
|-----------|--------|
| **Employees per Tenant** | 1 to 100,000+ |
| **Multi-Tenant** | 10,000+ tenants on shared infrastructure |
| **Data Volume** | 100M+ employee records across all tenants |
| **Global** | Sub-200ms latency from any major geography |
| **Payroll Countries** | 50+ countries at launch, expandable |

## 7.4 Compliance & Certifications

- SOC 2 Type II
- ISO 27001
- GDPR compliance
- CCPA/CPRA compliance
- HIPAA (for self-insured customers accessing health data)
- FedRAMP (future, for government customers)

## 7.5 Accessibility

- WCAG 2.1 AA compliance across all interfaces
- Screen reader compatible
- Keyboard navigation for all workflows
- High contrast mode
- Multi-language support (i18n): 20+ languages at launch

---

# 8. Competitive Differentiation

## 8.1 Why This System Wins

| Differentiator | What It Means | Why Competitors Can't Match |
|---------------|---------------|----------------------------|
| **Unified Employee Graph** | One record, zero sync, real-time propagation | Competitors were built module-by-module; retrofitting a unified data model is a multi-year rewrite |
| **AI-Native** | AI in every workflow from day one | Competitors bolt on AI features to legacy architectures; the AI can't access all the data |
| **Zero Re-Entry** | Candidate → Employee → Alumnus with no manual data transfer | Requires ATS + HRIS + Payroll to share one data model — impossible when they're separate products |
| **Act from Anywhere** | Complete key actions from Slack/Teams/Email/Mobile | Most platforms require logging into the full app; notification-based actions need deep integration |
| **Compliance as Infrastructure** | Rules enforced in real-time, not reported after the fact | Compliance modules are add-ons in most systems, not embedded in every workflow |
| **Spreadsheet Killer** | Comp reviews, headcount planning, and calibration run natively | The biggest HR operations still happen in spreadsheets because the tools aren't good enough |
| **Global-First** | Multi-entity, multi-currency, multi-language from the core | Most platforms add international as an afterthought, resulting in bolted-on country packs |
| **Implementation Speed** | Go live in 2–4 weeks (SMB), 4–8 weeks (mid-market), 8–16 weeks (enterprise) | Workday/SAP take 6–18 months. Our unified architecture eliminates integration work |

## 8.2 Module-by-Module Competitive Edge

| Module | Beats BambooHR By | Beats Workday By | Beats Rippling By |
|--------|-------------------|-------------------|-------------------|
| **HRIS** | Global, workflow engine, analytics depth | UX, speed, cost, implementation time | Depth of HR-specific features |
| **ATS** | Actually competitive with Greenhouse | ATS that recruiters actually like | Scheduling, scorecards, CRM |
| **Payroll** | Real payroll engine (not bolted on) | Cost, UX, faster country rollout | Payroll as first-class citizen |
| **Performance** | Competency frameworks, calibration, AI writing | Modern UX, continuous feedback | Depth rivaling Lattice |
| **Engagement** | Pulse surveys, recognition, action planning | Real-time sentiment, not annual surveys | Dedicated engagement vs. checkbox |
| **Analytics** | Predictive models, NL queries, data warehouse | Self-service for mid-market, no BI team needed | Unified data (HR + all modules) |

---

# 9. Rollout Strategy

## 9.1 Module Priority & Phasing

### Phase 1: Foundation (Months 1–8)
Build the core that everything else depends on.

| Module | Status | Rationale |
|--------|--------|-----------|
| People Core (HRIS) | Build | The Employee Graph is the foundation |
| Workflow Engine | Build | Powers every module's approval/automation flows |
| Notification Hub | Build | Every module needs omni-channel notifications |
| Self-Service Portal | Build | Employee experience from day one |
| AI Copilot (Help Desk) | Build | Immediate value for employees and HR |
| Compliance Engine | Build | Embedded in all data flows from the start |

### Phase 2: Hire-to-Pay (Months 6–14)
The most critical business pipeline.

| Module | Status | Rationale |
|--------|--------|-----------|
| Talent Acquisition (ATS) | Build | Brings candidates into the Employee Graph |
| Onboarding | Build | First employee experience; ties recruiting to HRIS |
| Compensation | Build | Offer generation needs salary bands + equity |
| Benefits | Build | Onboarding includes benefits enrollment |
| Payroll (US) | Build | The non-negotiable for US customers |
| Time & Attendance | Build | Required for payroll accuracy |

### Phase 3: Develop & Retain (Months 12–20)
The engagement and growth layer.

| Module | Status | Rationale |
|--------|--------|-----------|
| Performance Management | Build | Goals, reviews, calibration, PIPs |
| Learning & Development | Build | Skill gaps → training → career growth |
| Employee Engagement | Build | Surveys, recognition, sentiment |
| Offboarding | Build | Completes the lifecycle |

### Phase 4: Scale & Intelligence (Months 18–24+)
Advanced capabilities.

| Module | Status | Rationale |
|--------|--------|-----------|
| Workforce Planning | Build | Headcount planning, scenario modeling |
| Advanced Analytics | Build | Predictive models, NL queries, data warehouse |
| Global Payroll (50+ countries) | Build/Partner | Country-by-country rollout |
| Contractor Management | Build | Freelancer payments, 1099, multi-currency |
| Marketplace | Build | Third-party integrations, app ecosystem |
| EOR Partnerships | Partner | For customers hiring in countries without entities |

## 9.2 Go-To-Market

| Segment | Pricing Model | Entry Point |
|---------|--------------|-------------|
| **Growth** (25–100) | $12–$18 PEPM | Core HR + Recruiting + Payroll |
| **Mid-Market** (100–2,000) | $18–$30 PEPM | Full platform |
| **Enterprise** (2,000+) | Custom pricing | Full platform + dedicated support + custom SLA |

**Free tier**: People directory + basic employee self-service for up to 25 employees (lead generation).

## 9.3 Key Metrics

| Metric | Target (Year 1) | Target (Year 3) |
|--------|-----------------|-----------------|
| Customers | 200+ | 2,000+ |
| ARR | $5M | $50M |
| Employee records managed | 50K | 1M |
| NPS | 50+ | 60+ |
| Time to go live (mid-market) | < 6 weeks | < 4 weeks |
| Payroll accuracy | 99.99% | 99.99% |
| Platform uptime | 99.9% | 99.95% |

---

# Appendix A: Inspiration Sources

| System | What We Learn From Them |
|--------|------------------------|
| **Workday** | Enterprise-grade data model, unified architecture, financial planning integration |
| **Rippling** | HR + IT + Finance convergence, employee graph concept, automation breadth |
| **BambooHR** | SMB UX simplicity, fast time-to-value, employee self-service |
| **Greenhouse** | Structured hiring methodology, interviewer scorecards, integration ecosystem |
| **Ashby** | Built-in analytics as differentiator, modern ATS UX, scheduling |
| **Lattice** | Performance + engagement combination, OKR management, 1:1 tools |
| **Deel** | Global-first architecture, EOR model, contractor management |
| **Gusto** | Payroll simplicity, transparent pricing, small business delight |
| **Culture Amp** | Survey science, action planning, manager insights |
| **HiBob** | Modern mid-market HRIS, employee experience focus, visual org chart |
| **Personio** | European mid-market, compliance-first, recruiting + HR bundle |
| **Darwinbox** | Emerging market HCM, mobile-first, voice-enabled HR |
| **Notion** | Flexible workspace paradigm — what if HR tools were this configurable? |
| **Linear** | Dev tool UX applied to business tools — speed, keyboard shortcuts, opinionated defaults |

# Appendix B: Glossary

| Term | Definition |
|------|-----------|
| **HRIS** | Human Resource Information System — core employee record system |
| **HCM** | Human Capital Management — broader term encompassing HRIS + talent management |
| **ATS** | Applicant Tracking System — manages recruiting pipeline |
| **PEPM** | Per Employee Per Month — common HR tech pricing model |
| **EOR** | Employer of Record — entity that legally employs workers on behalf of another company |
| **OKR** | Objectives and Key Results — goal-setting framework |
| **PIP** | Performance Improvement Plan — formal underperformance remediation |
| **FLSA** | Fair Labor Standards Act — US wage and hour law |
| **FMLA** | Family and Medical Leave Act — US leave law |
| **COBRA** | Consolidated Omnibus Budget Reconciliation Act — post-employment benefits continuation |
| **EDI** | Electronic Data Interchange — standard for benefits carrier file transfers |
| **SCIM** | System for Cross-domain Identity Management — user provisioning standard |
| **RBAC** | Role-Based Access Control |
| **ABAC** | Attribute-Based Access Control |
| **GL** | General Ledger — accounting system |
| **ACH** | Automated Clearing House — US electronic payment network |
