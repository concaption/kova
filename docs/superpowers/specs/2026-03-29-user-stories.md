# Kova -- User Stories & Flows

## Document Version: 1.0 | Date: 2026-03-29

**Source**: [Kova Wedge Product Design Spec](./2026-03-28-kova-wedge-product-design.md)

---

# Table of Contents

1. [Candidate Stories (CAND)](#1-candidate-stories-cand)
2. [Company Admin Stories (COMP)](#2-company-admin-stories-comp)
3. [Hiring Manager Stories (HM)](#3-hiring-manager-stories-hm)
4. [Platform Admin Stories (ADMIN)](#4-platform-admin-stories-admin)
5. [Edge Cases & Error States (EDGE)](#5-edge-cases--error-states-edge)
6. [End-to-End Flows](#6-end-to-end-flows)

---

# 1. Candidate Stories (CAND)

## Registration & Profile

### CAND-001: Sign up with magic link

**As a** candidate, **I want to** sign up using my email and a magic link, **so that** I can create an account without setting a password.

**Acceptance Criteria:**
- Entering a valid email on the sign-up page sends a magic link to that address within 10 seconds.
- Clicking the magic link logs the user in and redirects them to the candidate dashboard.
- The magic link expires after 15 minutes and shows an "expired" message if clicked later.
- If the email does not exist in the system, a new user record with role `candidate` is created on first click.
- If the email already exists, the magic link logs them into their existing account.
- The sign-up page is accessible without any prior authentication (no login wall for browsing).

**Priority:** P0
**Dependencies:** None

---

### CAND-002: Sign up with OAuth (Google, LinkedIn, GitHub)

**As a** candidate, **I want to** sign up using my Google, LinkedIn, or GitHub account, **so that** I can onboard in one click without entering my email manually.

**Acceptance Criteria:**
- Buttons for "Continue with Google", "Continue with LinkedIn", and "Continue with GitHub" are visible on the sign-up page.
- Clicking any OAuth button redirects to the provider's consent screen and back upon approval.
- On first OAuth login, a new user record is created with name and email pulled from the OAuth provider.
- Email from the OAuth provider is marked as verified automatically.
- If an account with the same email already exists, the OAuth account is linked to the existing user.
- On subsequent logins via the same OAuth provider, the user is logged in directly.

**Priority:** P0
**Dependencies:** None

---

### CAND-003: Create candidate profile

**As a** candidate, **I want to** fill out my profile with headline, experience, education, and skills, **so that** the platform can match me to relevant jobs.

**Acceptance Criteria:**
- The profile editor has sections for: headline, work experience (company, title, dates, description), education (school, degree, field, years), and skills (name, proficiency 1-5).
- All fields support inline editing and auto-save on blur or after 2 seconds of inactivity.
- Profile completeness percentage updates in real-time as fields are filled.
- Adding or removing a skill triggers a re-computation of match scores for the candidate.
- Experience entries can be reordered via drag-and-drop.
- At least a headline and one experience entry are required for the profile to be considered "active".

**Priority:** P0
**Dependencies:** CAND-001 or CAND-002

---

### CAND-004: Upload resume

**As a** candidate, **I want to** upload my resume in PDF or DOCX format, **so that** the platform can extract my profile automatically using AI.

**Acceptance Criteria:**
- The upload accepts PDF and DOCX files up to 10 MB.
- Uploading a resume triggers AI extraction that populates experience, education, and skills within 10 seconds.
- Extracted data is presented for review before saving -- the candidate can edit any field before confirming.
- If AI extraction fails (e.g., Claude API down), the candidate is prompted to fill in the profile manually with a message explaining the temporary issue.
- The resume file is stored securely in S3/R2 and accessible only to the candidate and companies they apply to.
- A candidate can upload multiple resume versions and set one as the default.
- Upload rate limit: 10 uploads per hour per candidate.

**Priority:** P0
**Dependencies:** CAND-001 or CAND-002

---

### CAND-005: Connect LinkedIn profile

**As a** candidate, **I want to** connect my LinkedIn account, **so that** my profile is populated from LinkedIn data without manual entry.

**Acceptance Criteria:**
- A "Connect LinkedIn" button triggers LinkedIn OAuth.
- On authorization, public profile data (name, headline, experience, education, skills) is pulled and used to populate the candidate profile.
- The candidate reviews the imported data before it is saved.
- The LinkedIn URL is stored on the candidate profile and visible to companies on applications.
- If the candidate already has profile data, imported LinkedIn data merges (union of skills, newer experience entries added, existing entries not overwritten without confirmation).

**Priority:** P1
**Dependencies:** CAND-002

---

### CAND-006: Edit profile preferences

**As a** candidate, **I want to** set my job preferences (roles, seniority, salary range, locations, remote preference, company stage, industries), **so that** I receive matches tailored to what I am looking for.

**Acceptance Criteria:**
- Preferences form includes: desired roles (multi-select text input), seniority level, minimum salary and currency, preferred locations (multi-select), remote/hybrid/onsite preference, company stages (seed through growth, multi-select), and industries (multi-select).
- Saving preferences triggers a background re-computation of match scores for the candidate.
- Default preferences on new signup: no restrictions (match everything).
- Changes to preferences update the "Matches" tab content within 2 minutes.

**Priority:** P0
**Dependencies:** CAND-003

---

### CAND-007: Toggle profile visibility

**As a** candidate, **I want to** toggle whether my profile is visible to companies in match lists, **so that** I can control my exposure while still being able to apply.

**Acceptance Criteria:**
- A toggle labeled "Show my profile to companies" is available in Settings.
- When off, the candidate does not appear in company match results or high-match alerts.
- When off, the candidate can still search, save, and apply to jobs normally.
- When turned back on, match recomputation triggers and the candidate re-enters match results.
- Default is on.

**Priority:** P1
**Dependencies:** CAND-006

---

### CAND-008: View profile completeness

**As a** candidate, **I want to** see a progress bar showing how complete my profile is, **so that** I know what to add to improve my matches.

**Acceptance Criteria:**
- A progress bar is displayed on the dashboard showing profile completeness as a percentage (0-100%).
- Below the progress bar, specific suggestions are listed (e.g., "Add education to improve matches", "Upload a resume for better AI extraction").
- Completeness formula considers: headline, at least 1 experience entry, at least 1 education entry, at least 3 skills, resume uploaded, preferences set.
- The bar updates immediately when profile changes are saved.

**Priority:** P2
**Dependencies:** CAND-003

---

## Job Search & Discovery

### CAND-009: Search jobs with text and filters

**As a** candidate, **I want to** search for jobs using keywords and filter by location, remote/hybrid/onsite, salary range, department, company size, funding stage, experience level, and date posted, **so that** I can find roles that match my criteria.

**Acceptance Criteria:**
- A search bar on the main page accepts free-text queries.
- Search results appear in under 200 ms.
- Filters are available as dropdowns/selectors beside or below the search bar: location, remote type, salary min/max, department, company size, funding stage, seniority, date posted.
- Filters and search text combine conjunctively (AND logic).
- Results are paginated with cursor-based pagination (infinite scroll or "Load more").
- Each result shows: company logo, job title, salary range, location, remote tag, posting date, funding stage, and source badge (Verified / Scraped / Partner).
- Clearing all filters returns to the default feed (trending/recent jobs).
- Search works without login (no login wall).

**Priority:** P0
**Dependencies:** None

---

### CAND-010: Natural language job search

**As a** candidate, **I want to** type natural language queries like "backend engineer at Series A startups in NYC paying over $150k", **so that** I can search conversationally without using separate filter controls.

**Acceptance Criteria:**
- The same search bar accepts natural language input.
- AI parses the query into structured intent (role, location, salary, stage, etc.) and applies as filters + ranking signals.
- Results are re-ranked by AI based on query intent, candidate profile (if logged in), job freshness, source quality, and company signals.
- If AI parsing fails, the system falls back to plain full-text search via Typesense.
- Response time remains under 500 ms (AI re-ranking is async and overlaps with initial retrieval).

**Priority:** P1
**Dependencies:** CAND-009

---

### CAND-011: View job detail page

**As a** candidate, **I want to** click on a job card to see the full job listing, **so that** I can read the description, requirements, salary, and company information before applying.

**Acceptance Criteria:**
- Clicking a job card opens a detail view (full page or side panel on desktop, full page on mobile).
- The detail page shows: title, company name and logo, salary range, location, remote type, department, seniority, employment type, full description (rendered markdown), required skills, source badge, and date posted.
- Company information section shows: description, industry, stage, employee count, funding total, tech stack, and link to company profile page.
- If the candidate is logged in, their match score for this job is shown with a breakdown.
- An "Apply" button is prominently visible (fixed at bottom on mobile).
- A "Save" button allows bookmarking without applying.
- Job detail pages are server-side rendered with JSON-LD structured data for SEO.

**Priority:** P0
**Dependencies:** CAND-009

---

### CAND-012: View company profile

**As a** candidate, **I want to** view a company's profile page on Kova, **so that** I can learn about the company and see all their open roles.

**Acceptance Criteria:**
- Each company has a page at `/companies/{slug}`.
- The page shows: company name, logo, description, industry, stage, employee count, funding total, tech stack, location, remote policy.
- All open jobs at that company are listed below the company info.
- If the company has a connected board (verified), a "Verified" badge appears.
- The page is server-side rendered with structured data for SEO.

**Priority:** P1
**Dependencies:** CAND-009

---

### CAND-013: Browse trending companies

**As a** candidate, **I want to** browse a "Trending Companies" section showing companies with the most new postings, fastest growth, or recent funding, **so that** I can discover hot startups to apply to.

**Acceptance Criteria:**
- A "Trending Companies" section is visible on the homepage or a dedicated page.
- Companies are ranked by: number of new postings in the last 7 days, recent funding events, and growth rate.
- Each card shows: company name, logo, stage, number of open roles, and a brief tagline.
- Clicking a card navigates to the company profile page.

**Priority:** P2
**Dependencies:** CAND-012

---

## Applying to Jobs

### CAND-014: One-click apply

**As a** candidate, **I want to** apply to a job with one click using my saved profile and default resume, **so that** applying is frictionless and takes under 30 seconds.

**Acceptance Criteria:**
- If the candidate is logged in with a complete profile and default resume, a "Quick Apply" button is shown on job cards and detail pages.
- Clicking "Quick Apply" submits an application immediately with: candidate profile, default resume, and match score.
- A confirmation toast appears: "Application submitted to {Company} for {Role}".
- The application appears in the candidate's tracker under "Applied".
- The company receives a notification of the new application.
- If the candidate is not logged in, clicking apply prompts sign-up/login first, then returns them to complete the action.
- Rate limit: 20 applications per hour per candidate.

**Priority:** P0
**Dependencies:** CAND-003, CAND-004

---

### CAND-015: Apply with cover letter

**As a** candidate, **I want to** write or attach a cover letter when applying, **so that** I can personalize my application.

**Acceptance Criteria:**
- When applying, an expandable "Add cover letter" section is available.
- The candidate can type a cover letter in a rich text field (max 5,000 characters).
- The cover letter is stored with the application and visible to the company.
- Submitting without a cover letter is allowed (it is optional unless the company requires it).

**Priority:** P1
**Dependencies:** CAND-014

---

### CAND-016: Apply with custom question answers

**As a** candidate, **I want to** answer company-specific screening questions when applying, **so that** I can complete their required application form.

**Acceptance Criteria:**
- If a job has custom questions defined by the company, they appear on the application form.
- Question types supported: short text, long text, single-select, multi-select, yes/no.
- Required questions must be answered before submission; optional questions can be skipped.
- Answers are stored as JSON in the application's `custom_answers` field and visible to the company.

**Priority:** P1
**Dependencies:** CAND-014

---

### CAND-017: Generate AI cover letter

**As a** candidate, **I want to** have AI draft a tailored cover letter based on my profile and the job listing, **so that** I can save time while still personalizing my application.

**Acceptance Criteria:**
- An "AI Draft" button appears in the cover letter field on the application form.
- Clicking it generates a cover letter (within 5 seconds) using the candidate's profile and the job description.
- The generated text appears in the editor as a draft that the candidate can edit before submitting.
- If AI is unavailable, the button is hidden and the candidate writes their own.
- The AI-generated text is clearly labeled as a draft for the candidate to review and personalize.

**Priority:** P2
**Dependencies:** CAND-015

---

### CAND-018: Select resume for application

**As a** candidate, **I want to** choose which resume to attach when applying to a specific job, **so that** I can tailor my resume per role.

**Acceptance Criteria:**
- If the candidate has multiple uploaded resumes, a dropdown appears on the application form to select one.
- The default resume is pre-selected.
- If only one resume is uploaded, no dropdown is shown (it is auto-attached).

**Priority:** P2
**Dependencies:** CAND-004, CAND-014

---

## Application Tracking

### CAND-019: View application tracker (kanban)

**As a** candidate, **I want to** see all my applications organized in a kanban board by stage (Applied, In Review, Interview, Offer, Hired, Rejected), **so that** I can track my job search progress at a glance.

**Acceptance Criteria:**
- The tracker page shows columns: Applied, In Review, Interview, Offer, and a collapsible Rejected column.
- Each card shows: company name, job title, time since last update, and match score.
- Cards move automatically when a company changes the candidate's stage.
- Real-time updates via push or polling (within 30 seconds of a stage change).
- Rejected column is collapsed by default; clicking "Rejected (N)" expands it.
- Cards within each column are sorted by most recent activity.

**Priority:** P0
**Dependencies:** CAND-014

---

### CAND-020: Manually add external application

**As a** candidate, **I want to** manually add an application I submitted outside of Kova, **so that** I can track all my applications in one place.

**Acceptance Criteria:**
- A "+ Add Application" button on the tracker opens a form with: company name, job title, stage, date applied, notes.
- Manually added applications appear alongside Kova applications in the kanban.
- Manually added cards are visually distinguished (e.g., a small "manual" tag).
- The candidate can update the stage of manual applications themselves (drag between columns).

**Priority:** P2
**Dependencies:** CAND-019

---

### CAND-021: Get notified on application stage change

**As a** candidate, **I want to** receive a notification when a company moves my application to a new stage, **so that** I stay informed without constantly checking.

**Acceptance Criteria:**
- When a company changes the candidate's application stage, the candidate receives an in-app notification, email, and (if enabled) push notification.
- Notification content: "Your application at {Company} for {Role} moved to {Stage}."
- Rejection notifications are delayed by 24 hours from the actual rejection and worded gently.
- The notification includes an action URL that opens the specific application in the tracker.
- Stage change is reflected in the activity feed and the tracker kanban simultaneously.

**Priority:** P0
**Dependencies:** CAND-019

---

### CAND-022: Add personal notes to an application

**As a** candidate, **I want to** add private notes to any application, **so that** I can record thoughts like "interviewer was great" or "salary might be low".

**Acceptance Criteria:**
- Each application card has a "Notes" section accessible from the expanded view.
- Notes are plain text with no character limit.
- Notes are private -- never visible to the company.
- Notes auto-save on blur or after 2 seconds of inactivity.

**Priority:** P2
**Dependencies:** CAND-019

---

### CAND-023: Archive old applications

**As a** candidate, **I want to** archive rejected or old applications, **so that** my tracker stays clean and focused on active applications.

**Acceptance Criteria:**
- Each application card has an "Archive" action.
- Archived applications are removed from the main kanban view.
- An "Archived" filter/toggle shows all archived applications.
- Archived applications can be un-archived.

**Priority:** P2
**Dependencies:** CAND-019

---

## Inbox & Messaging

### CAND-024: Receive messages from companies

**As a** candidate, **I want to** see messages from companies in my Kova inbox, **so that** I can read and respond to hiring communications.

**Acceptance Criteria:**
- The inbox lists all message threads, one per application.
- Each thread shows: company name, job title, last message preview, timestamp, and unread indicator.
- Threads are sorted by most recent message.
- An unread count badge is shown in the navigation bar.
- Messages from companies are also delivered to the candidate's email.

**Priority:** P0
**Dependencies:** CAND-014

---

### CAND-025: Reply to company messages

**As a** candidate, **I want to** reply to a company's message directly from my Kova inbox, **so that** I can continue the conversation without leaving the platform.

**Acceptance Criteria:**
- Opening a thread shows the full conversation history.
- A reply text box is at the bottom of the thread.
- Replies are delivered to the company's Kova inbox and, if the company has email integration, to their email.
- Replies via email (from the candidate's email client) also flow back into the Kova thread.
- Sent messages appear in the thread immediately with a "Sent" indicator.

**Priority:** P0
**Dependencies:** CAND-024

---

### CAND-026: View system messages

**As a** candidate, **I want to** see system notifications (match alerts, weekly digests, interview invitations) in my inbox, **so that** I have one place for all Kova communications.

**Acceptance Criteria:**
- System messages appear in the inbox with sender shown as "Kova".
- System messages are filterable separately from company messages via a "System" filter.
- System messages include action URLs (e.g., "View Match" links directly to the job).
- System messages are not reply-able.

**Priority:** P1
**Dependencies:** CAND-024

---

### CAND-027: Search inbox

**As a** candidate, **I want to** search across all my messages, **so that** I can find a specific conversation or detail.

**Acceptance Criteria:**
- A search bar at the top of the inbox accepts text queries.
- Search matches against message body, company name, and job title.
- Results highlight the matching text.
- Results are ordered by relevance, with most recent as a tiebreaker.

**Priority:** P2
**Dependencies:** CAND-024

---

## Matches, Alerts & Notifications

### CAND-028: Receive match notifications for new high-score jobs

**As a** candidate, **I want to** be notified when a new job is posted that matches my profile at 70% or above, **so that** I can apply quickly to strong matches.

**Acceptance Criteria:**
- When a new match is computed with score >= 70, a notification is created.
- If more than 5 matches occur in one hour, they are batched into a single notification.
- Each notification includes: job title, company, match score, salary, and a one-click "Apply" link.
- Notifications are delivered via in-app, email, and (if enabled) push.
- Candidates can configure the minimum score threshold in notification preferences.

**Priority:** P0
**Dependencies:** CAND-006

---

### CAND-029: Receive weekly job digest email

**As a** candidate, **I want to** receive a weekly digest email summarizing my top matches, application updates, and new jobs in my area, **so that** I stay engaged even when I am not actively checking Kova.

**Acceptance Criteria:**
- Email is sent every Monday at 9 AM in the candidate's local timezone.
- Content includes: summary stats (new matches, applications viewed by companies, new jobs matching preferences), top 5 matches with match score, and application status updates since last digest.
- Each job in the digest has a one-click "Apply" button.
- Candidates can unsubscribe from the digest via a link in the email or from notification preferences.

**Priority:** P1
**Dependencies:** CAND-006

---

### CAND-030: Manage notification preferences

**As a** candidate, **I want to** control which notifications I receive and through which channels (email, push, in-app), **so that** I am not overwhelmed by alerts.

**Acceptance Criteria:**
- Settings page lists every notification event type: new match, application viewed, stage changed, interview invited, weekly digest, profile incomplete reminder.
- For each event, the candidate can toggle channels: email, push, in-app.
- For each event, the candidate can set frequency: instant, daily digest, weekly digest, off.
- Changes take effect immediately.
- Default: all events enabled on all channels at instant frequency, except weekly digest (weekly by definition).

**Priority:** P1
**Dependencies:** CAND-001

---

## Saved Jobs & Alerts

### CAND-031: Save and unsave jobs

**As a** candidate, **I want to** bookmark a job for later, **so that** I can review and apply when I am ready.

**Acceptance Criteria:**
- A "Save" icon (bookmark) appears on every job card and detail page.
- Clicking it toggles the saved state (save/unsave) immediately.
- Saved jobs appear in a "Saved" tab on the candidate dashboard.
- Saving works without completing an application.
- The saved list persists across sessions.

**Priority:** P0
**Dependencies:** CAND-001

---

### CAND-032: Set job alerts for a search query

**As a** candidate, **I want to** subscribe to a search query so I am notified when new matching jobs are posted, **so that** I do not have to re-run the same search daily.

**Acceptance Criteria:**
- After performing a search, a "Create Alert" button appears below the search bar.
- Clicking it saves the current query + filters as a job alert.
- The candidate can choose alert frequency: instant, daily, or weekly.
- When new jobs matching the saved query appear, the candidate receives a notification per the chosen frequency.
- Alerts can be managed (edited, paused, deleted) from a "My Alerts" section in Settings.
- Maximum 10 active alerts per candidate.

**Priority:** P1
**Dependencies:** CAND-009, CAND-030

---

## Video Interviews & Assessments

### CAND-033: Complete async video interview

**As a** candidate, **I want to** record video answers to a company's interview questions, **so that** I can showcase myself beyond my resume.

**Acceptance Criteria:**
- When invited to an async video interview, the candidate sees the interview in their dashboard and receives a notification.
- The interview screen shows questions one at a time, each with a 2-minute time limit.
- The candidate can preview their recording before submitting each answer.
- Re-recording is allowed up to 2 times per question.
- Videos are uploaded via resumable upload protocol and stored securely.
- The interview expires after 7 days if not completed, with a reminder at day 5.
- If the browser does not support MediaRecorder, a written response fallback is offered.
- On completion, the company is notified and can view the recordings plus AI-generated summaries.

**Priority:** P2
**Dependencies:** CAND-014

---

### CAND-034: Complete written assessment

**As a** candidate, **I want to** complete a written assessment for a job, **so that** I can demonstrate my skills through a structured evaluation.

**Acceptance Criteria:**
- When invited to a written assessment, the candidate sees it in their dashboard with a due date.
- The assessment may be timed (countdown visible) or untimed.
- Question types: short text, long text (essay), multiple choice.
- Answers auto-save every 30 seconds.
- On submission, the company receives the responses and an AI-generated score against the rubric.
- Timed assessments lock and auto-submit when time expires.

**Priority:** P2
**Dependencies:** CAND-014

---

### CAND-035: View interview and assessment status

**As a** candidate, **I want to** see the status of all pending, completed, and expired interviews/assessments, **so that** I know what actions are needed from me.

**Acceptance Criteria:**
- The dashboard shows an "Interviews" section listing all interviews and assessments.
- Each item shows: company, role, type (video/written), status (pending/in-progress/completed/expired), and due date.
- Pending items are sorted by due date (soonest first).
- Completed items show a checkmark and the completion date.
- Expired items show an "Expired" label.

**Priority:** P2
**Dependencies:** CAND-033, CAND-034

---

## Data Privacy & Account Management

### CAND-036: Download all personal data

**As a** candidate, **I want to** export all data Kova holds about me, **so that** I can exercise my right to data access (GDPR DSAR).

**Acceptance Criteria:**
- Settings page includes a "Download my data" button.
- Clicking it queues a data export job that completes within 24 hours.
- The export includes: profile, resume files, application history, match scores, messages, notification history, and activity log.
- Export format is JSON and/or CSV, delivered as a downloadable ZIP file.
- The candidate is notified by email when the export is ready.

**Priority:** P1
**Dependencies:** CAND-001

---

### CAND-037: Delete account and all data

**As a** candidate, **I want to** permanently delete my account and all associated data, **so that** I can exercise my right to deletion (GDPR).

**Acceptance Criteria:**
- Settings page includes a "Delete my account" button with a confirmation step ("Type DELETE to confirm").
- Deletion removes: profile, resume files, applications, matches, notifications, messages, and activity log.
- Aggregated anonymous analytics are retained (no PII).
- Deletion completes within 72 hours.
- The candidate receives a confirmation email to their registered address after deletion.
- The account cannot be recovered after deletion.

**Priority:** P1
**Dependencies:** CAND-001

---

### CAND-038: Receive incomplete profile nudge

**As a** candidate, **I want to** receive a one-time reminder to complete my profile if it is incomplete 3 days after signup, **so that** I get better match results.

**Acceptance Criteria:**
- If profile completeness is below 80% three days after account creation, an email and in-app notification are sent.
- The notification lists specific missing items (e.g., "Add skills", "Upload resume").
- The reminder is sent only once -- never repeated.
- If the profile is already >= 80% complete, no reminder is sent.

**Priority:** P2
**Dependencies:** CAND-008

---

---

# 2. Company Admin Stories (COMP)

## Signup & Workspace Setup

### COMP-001: Sign up and create workspace

**As a** company admin, **I want to** sign up on cloud.kova.sh and create a workspace for my company, **so that** I can start managing hiring on Kova.

**Acceptance Criteria:**
- The signup page at `cloud.kova.sh/signup` accepts email and company name.
- A magic link is sent to the email; clicking it logs the user in.
- An onboarding wizard follows with three steps: (1) company profile (name, website, industry, size), (2) license key generation, (3) board deployment instructions.
- A workspace is created with the user as Owner.
- The dashboard is accessible immediately after onboarding.

**Priority:** P0
**Dependencies:** None

---

### COMP-002: Generate license key

**As a** company admin, **I want to** generate a license key for my workspace, **so that** I can connect my open-source job board to the Kova platform.

**Acceptance Criteria:**
- The license key is generated during onboarding step 2 and displayed once.
- The key follows the format `KOVA-XXXXX-XXXXX-XXXXX-XXXXX`.
- A "Copy to clipboard" button is present.
- The key is stored as a hash in the database (the full key is not retrievable after the initial display).
- The key prefix (first segment) is shown in the dashboard for identification.
- The key is tied to exactly one workspace.

**Priority:** P0
**Dependencies:** COMP-001

---

### COMP-003: Deploy open-source job board

**As a** company admin, **I want to** deploy the Kova open-source job board to Vercel, Railway, or Docker, **so that** I have a branded careers page live in under 5 minutes.

**Acceptance Criteria:**
- Deployment instructions are shown during onboarding step 3 and available in the dashboard.
- A "Deploy to Vercel" button is provided that pre-fills the `KOVA_LICENSE_KEY` environment variable.
- Alternative instructions for Railway, Docker, and manual Node hosting are listed.
- On first boot, the board validates the license key against `POST /licenses/validate`.
- On successful validation, the board appears in the workspace dashboard as "Connected".
- If validation fails, the board operates in standalone mode and shows a clear error in the admin panel.

**Priority:** P0
**Dependencies:** COMP-002

---

### COMP-004: Configure board theme and branding

**As a** company admin, **I want to** customize my job board's colors, logo, fonts, and choose a pre-built theme, **so that** the careers page matches my company brand.

**Acceptance Criteria:**
- The board admin UI (Settings > Theme) has controls for: logo upload, primary color, secondary color, font family, and a theme selector (minimal, bold, corporate, startup).
- Custom CSS is supported for advanced users (textarea for raw CSS).
- Preview mode shows changes before saving.
- Theme configuration syncs to Kova Cloud.
- Changes take effect immediately after save (no redeploy required).

**Priority:** P1
**Dependencies:** COMP-003

---

### COMP-005: Configure custom domain

**As a** company admin, **I want to** point `careers.mycompany.com` at my Kova job board, **so that** candidates see a professional, branded URL.

**Acceptance Criteria:**
- Board admin UI (Settings > Domain) has a field for entering a custom domain.
- Instructions for DNS configuration (CNAME record) are displayed.
- SSL is auto-configured (via the hosting platform or Let's Encrypt).
- After DNS propagation, the board is accessible at the custom domain.
- The custom domain is stored in the board record and visible in the cloud dashboard.

**Priority:** P1
**Dependencies:** COMP-003

---

### COMP-006: Create additional workspace

**As a** user who is already part of one workspace, **I want to** create a new workspace for a different company, **so that** I can manage hiring for multiple organizations.

**Acceptance Criteria:**
- The workspace switcher (top-left dropdown) includes a "+ Create new workspace" option.
- Clicking it opens a mini onboarding flow (company name, website, industry).
- A new workspace is created with the user as Owner, including a new license key.
- Switching between workspaces is instant (no re-login).
- Data is fully isolated between workspaces.

**Priority:** P1
**Dependencies:** COMP-001

---

## Job Management

### COMP-007: Post a new job

**As a** company admin, **I want to** create a new job listing with title, description, salary, location, department, seniority, and skills, **so that** candidates can find and apply to it.

**Acceptance Criteria:**
- The "New Job" form includes: title (required), description (rich text, required), department, seniority (dropdown), employment type (full-time/part-time/contract/internship), salary range (min/max/currency), location, remote type (remote/hybrid/onsite), required skills (tags input), and custom screening questions.
- Saving the job publishes it to the board immediately.
- If platform visibility is "all_jobs" or "selected_jobs" (and the job's `show_on_platform` is true), the job syncs to the aggregated platform within 60 seconds.
- AI match computation starts for the new job within 5 minutes of creation.
- A success confirmation shows: "Job posted. It will reach {N}k candidates on Kova."
- The job appears in the job list in the board admin.

**Priority:** P0
**Dependencies:** COMP-003

---

### COMP-008: Edit an existing job

**As a** company admin, **I want to** edit a job listing's details, **so that** I can correct mistakes or update requirements.

**Acceptance Criteria:**
- Clicking "Edit" on a job opens the same form as creation, pre-filled with current data.
- Changes are saved immediately on submit.
- Edits to requirements (skills, seniority, description) trigger re-computation of match scores for that job.
- Edits sync to the aggregated platform within 60 seconds.
- An activity log entry records the edit with the editor's identity and timestamp.

**Priority:** P0
**Dependencies:** COMP-007

---

### COMP-009: Archive a job

**As a** company admin, **I want to** archive a filled or cancelled job, **so that** it no longer accepts applications and is removed from search results.

**Acceptance Criteria:**
- An "Archive" action is available on each job card and in the job detail page.
- Archiving changes the job status to `archived`.
- Archived jobs are removed from the aggregated platform search index within 60 seconds.
- Archived jobs no longer accept applications (returns an error if attempted).
- Existing applications for the archived job remain visible in the pipeline.
- Archived jobs can be un-archived (reactivated).
- Archiving triggers a sync event to Kova Cloud.

**Priority:** P0
**Dependencies:** COMP-007

---

### COMP-010: Set per-job platform visibility

**As a** company admin, **I want to** control whether each job appears on the Kova aggregated platform, **so that** I can keep confidential roles private while distributing others.

**Acceptance Criteria:**
- When board-level visibility is set to "selected_jobs", each job editor/card shows a toggle: "Show on Kova platform."
- Toggling off removes the job from the aggregated search index within 60 seconds.
- Toggling on adds the job to the aggregated search index within 60 seconds.
- Existing applications from the platform are not affected by toggling off.
- The toggle is not shown when board-level visibility is "all_jobs" (all visible) or "none" (all hidden).

**Priority:** P1
**Dependencies:** COMP-007

---

### COMP-011: Set board-level platform visibility

**As a** company admin, **I want to** set a board-wide policy for whether my jobs appear on the Kova aggregated platform (all, selected, or none), **so that** I control distribution at a high level.

**Acceptance Criteria:**
- Board Settings > Distribution has three radio options: "All jobs" (default), "Selected jobs only", "None (board-only mode)".
- Changing to "none" removes all jobs from the aggregated platform index and pauses match computation.
- Changing to "selected_jobs" enables per-job toggles (COMP-010).
- Changing back to "all_jobs" re-indexes all active jobs immediately.
- A gentle nudge appears when set to "none": "You're not distributing on Kova. Your jobs received 0 views from our {N}k+ candidate network this week."

**Priority:** P1
**Dependencies:** COMP-007

---

### COMP-012: Toggle platform application acceptance

**As a** company admin, **I want to** control whether candidates on kova.sh can apply directly through Kova or must go to my board, **so that** I can route applications as I prefer.

**Acceptance Criteria:**
- Board Settings > Distribution includes a checkbox: "Accept applications from Kova platform".
- When on (default), candidates on kova.sh see "Apply with Kova" and their application flows through to the board.
- When off, candidates on kova.sh see "Apply on company site" with a redirect to the job's `apply_url` on the company board.
- Redirect clicks are tracked in analytics.

**Priority:** P2
**Dependencies:** COMP-011

---

### COMP-013: Add custom screening questions to a job

**As a** company admin, **I want to** add screening questions to a job posting, **so that** candidates provide additional information when applying.

**Acceptance Criteria:**
- The job editor has an "Application Questions" section.
- Question types supported: short text, long text, single-select (options), multi-select (options), yes/no.
- Each question can be marked as required or optional.
- Questions are displayed to candidates on the application form.
- Answers appear on the candidate's application detail in the pipeline.

**Priority:** P1
**Dependencies:** COMP-007

---

## Pipeline & Candidate Management

### COMP-014: View hiring pipeline (kanban)

**As a** company admin, **I want to** see all candidates for a job organized in a kanban board by stage, **so that** I can track where each candidate is in the hiring process.

**Acceptance Criteria:**
- The pipeline page shows columns for each stage: Applied, Screening, Interview, Offer, Hired.
- Each candidate card shows: name, match score, headline, time in current stage, and unread messages indicator.
- Cards are sortable within each column by: match score, newest first, or time in stage.
- A dropdown allows switching between jobs to view each job's pipeline.
- A "Rejected" column is hidden by default and toggleable.
- Aggregate counts are shown per column.

**Priority:** P0
**Dependencies:** COMP-007

---

### COMP-015: Move candidates between pipeline stages (drag-and-drop)

**As a** company admin, **I want to** drag a candidate card from one stage to another, **so that** I can advance or regress candidates through the hiring process.

**Acceptance Criteria:**
- Candidate cards can be dragged between columns.
- Dropping a card in a new column updates the application stage in the database.
- An activity log entry is created: "{User} moved {Candidate} from {OldStage} to {NewStage}."
- The candidate receives a notification of the stage change (with 24h delay for rejections).
- The change syncs to Kova Cloud within 60 seconds.
- Keyboard-accessible alternative: a "Move to" dropdown on each card.

**Priority:** P0
**Dependencies:** COMP-014

---

### COMP-016: Customize pipeline stages

**As a** company admin, **I want to** add, remove, rename, and reorder pipeline stages, **so that** the hiring process matches our actual workflow.

**Acceptance Criteria:**
- A "Customize Stages" option is available on the pipeline page.
- Stages can be added (with a name), renamed, reordered (drag), or removed.
- Default stages: Applied, Screening, Interview, Offer, Hired, Rejected.
- "Applied" and "Hired" stages cannot be removed (they are system stages).
- Removing a stage with existing candidates requires moving them to another stage first.
- Custom stages can be set per-job or globally (company default).

**Priority:** P1
**Dependencies:** COMP-014

---

### COMP-017: Bulk actions on candidates

**As a** company admin, **I want to** select multiple candidates and perform bulk actions (advance, reject, email), **so that** I can process large applicant pools efficiently.

**Acceptance Criteria:**
- Checkboxes appear on each candidate card for multi-select.
- A "Select all in column" option is available.
- Bulk actions bar appears when candidates are selected: "Advance to {Stage}", "Reject", "Send Message".
- Bulk advance moves all selected candidates to the chosen stage.
- Bulk reject moves all to Rejected stage with a configurable rejection reason.
- Bulk message opens a template-based compose screen (COMP-024).
- Each bulk action creates individual activity log entries per candidate.

**Priority:** P1
**Dependencies:** COMP-015

---

### COMP-018: Filter and sort pipeline

**As a** company admin, **I want to** filter the pipeline by match score range, time in stage, application source, skills, and unread messages, **so that** I can focus on the most relevant candidates.

**Acceptance Criteria:**
- Filter controls are available above the kanban board.
- Available filters: match score (range slider), time in current stage (dropdown: <1 day, <1 week, >1 week, >2 weeks), source (direct/platform/referral), skills (tag input), has unread messages (toggle).
- Filters apply across all columns simultaneously.
- Active filter count is shown on the filter bar.
- Clearing filters restores the full view.

**Priority:** P1
**Dependencies:** COMP-014

---

### COMP-019: View candidate profile and match breakdown

**As a** company admin, **I want to** click on a candidate card to see their full profile, match score breakdown, experience, skills, resume, and cover letter, **so that** I can evaluate them thoroughly.

**Acceptance Criteria:**
- Clicking a candidate card opens a side panel or full page with tabs: Profile, Messages, Activity, Notes, Scorecard, Interview.
- Profile tab shows: name, headline, experience history, education, skills with proficiency ratings, match score with breakdown (skills %, experience %, seniority %, logistics %, salary %), resume download link, LinkedIn link, cover letter text, and custom question answers.
- Match breakdown is visual (bar chart or similar) with tooltips explaining each factor.
- The "View Resume" button opens the resume PDF in a new tab or inline viewer.

**Priority:** P0
**Dependencies:** COMP-014

---

### COMP-020: View AI screening results

**As a** company admin, **I want to** see the AI pre-screen report for a candidate, **so that** I have a quick summary of strengths, gaps, and suggested interview questions.

**Acceptance Criteria:**
- If an AI pre-screen report has been generated, it appears in the candidate detail Scorecard tab.
- The report includes: summary (2-3 sentences), strengths (bullet list), gaps or concerns (bullet list), and suggested interview questions (3-5 questions).
- The report is clearly labeled as AI-generated.
- If no report is available (AI not yet processed or unavailable), a placeholder message is shown.

**Priority:** P1
**Dependencies:** COMP-019

---

### COMP-021: View all-jobs pipeline overview

**As a** company admin, **I want to** see an aggregate view of candidates across all open jobs, **so that** I understand overall hiring status at a glance.

**Acceptance Criteria:**
- A "Pipeline Overview" view shows total candidate counts per stage across all active jobs.
- Each job is listed with its own candidate counts per stage in a summary row.
- Clicking a job navigates to its specific pipeline view.
- The overview updates in real-time as candidates move between stages.

**Priority:** P1
**Dependencies:** COMP-014

---

## Inbox & Messaging

### COMP-022: View employer inbox

**As a** company admin, **I want to** see all candidate conversations in a unified inbox, **so that** I can manage communications in one place.

**Acceptance Criteria:**
- The inbox page lists all message threads, one per application.
- Each thread shows: candidate name, job title, last message preview, timestamp, unread indicator, and match score.
- Threads are sorted by most recent message (newest first).
- Unread count badge appears in the navigation bar.
- Filters available: Unread, By Job, By Stage.

**Priority:** P0
**Dependencies:** COMP-007

---

### COMP-023: Send message to a candidate

**As a** company admin, **I want to** compose and send a message to a candidate from within the platform, **so that** all hiring communication is centralized.

**Acceptance Criteria:**
- From the inbox or candidate detail view, a compose area allows writing a message.
- Rich text formatting is supported.
- File attachments are supported.
- The message is delivered to the candidate's Kova inbox and their email.
- A "Sent" indicator appears on the message.
- The message is recorded in the activity log.

**Priority:** P0
**Dependencies:** COMP-022

---

### COMP-024: Use message templates

**As a** company admin, **I want to** save and reuse message templates with merge fields, **so that** I can send consistent messages efficiently.

**Acceptance Criteria:**
- A "Templates" section in Settings allows creating, editing, and deleting templates.
- Templates support merge fields: `{candidate_name}`, `{job_title}`, `{company_name}`.
- When composing a message, a "Use Template" button inserts a chosen template with merge fields auto-populated.
- Pre-built templates are provided: "Interview scheduling", "Rejection (kind)", "Offer follow-up", "Next steps".

**Priority:** P1
**Dependencies:** COMP-023

---

### COMP-025: Bulk message candidates

**As a** company admin, **I want to** send the same template message to multiple candidates at once, **so that** I can communicate with groups efficiently.

**Acceptance Criteria:**
- From the pipeline (with candidates selected) or from the inbox, a "Bulk Message" option is available.
- The compose screen shows a template selector and the list of recipients.
- Each recipient receives a personalized copy (merge fields resolved per candidate).
- Individual delivery status is tracked.
- Activity log entries are created per candidate.

**Priority:** P1
**Dependencies:** COMP-024, COMP-017

---

### COMP-026: View read receipts on messages

**As a** company admin, **I want to** see when a candidate has read my message, **so that** I know if they have seen my communication.

**Acceptance Criteria:**
- Each sent message shows a read indicator: "Read at {timestamp}" or "Unread".
- Read is determined by: in-app -- the `read_at` timestamp when the candidate opens the thread; email -- tracking pixel open event.
- Read receipt tracking is configurable (can be disabled by the company if desired).

**Priority:** P2
**Dependencies:** COMP-023

---

## Activity Feed

### COMP-027: View company activity feed

**As a** company admin, **I want to** see a real-time feed of all hiring events across all jobs, **so that** I stay informed about team hiring activity.

**Acceptance Criteria:**
- The Activity page shows a chronological feed of events grouped by day.
- Events include: candidate applied, candidate moved to new stage, message sent/received, AI screening completed, AI match found, interview completed, offer accepted/declined, note added, job posted/archived, job milestones, team member joined/left.
- Each event shows: description, timestamp, and actor name (if applicable).
- Events link to the relevant resource (candidate detail, job, message).
- Filter by event type and by job.

**Priority:** P1
**Dependencies:** COMP-007

---

## Team Management

### COMP-028: Invite team member

**As a** company admin, **I want to** invite colleagues to my workspace by email and assign them a role, **so that** they can help with hiring.

**Acceptance Criteria:**
- Team Settings page has an "Invite Member" button.
- Form accepts: email address and role (Admin, Hiring Manager, Viewer).
- An invitation email is sent with a link that expires in 7 days.
- Clicking the invite link prompts account creation (magic link or OAuth) or login.
- On acceptance, the user is added to the workspace with the assigned role.
- Pending invitations are listed with the option to cancel or resend.

**Priority:** P0
**Dependencies:** COMP-001

---

### COMP-029: Manage team member roles

**As a** company admin, **I want to** change a team member's role or remove them from the workspace, **so that** I can manage access as the team evolves.

**Acceptance Criteria:**
- The Team Settings page lists all members with their roles.
- An admin can change any member's role (except the Owner, unless they are the Owner doing a transfer).
- An admin can remove a member (revokes access immediately).
- Owners can transfer ownership to another admin.
- Only one owner per workspace; transfer moves ownership, does not share it.
- Changes take effect immediately (no re-login required for the affected user).

**Priority:** P1
**Dependencies:** COMP-028

---

### COMP-030: View team members and roles

**As a** company admin, **I want to** see a list of all team members, their roles, and invitation status, **so that** I know who has access to our hiring workspace.

**Acceptance Criteria:**
- Team Settings page shows: member name, email, role, status (active/pending invite), and joined date.
- For pending invitations: email, role, invited date, and "Resend" / "Cancel" actions.
- The list is searchable by name or email.

**Priority:** P1
**Dependencies:** COMP-028

---

## Analytics

### COMP-031: View job analytics

**As a** company admin, **I want to** see views, applications, and conversion rates for each job, **so that** I can measure job posting effectiveness.

**Acceptance Criteria:**
- Each job's detail page includes an Analytics tab.
- Metrics shown: total views, total applies, view-to-apply conversion rate, applications by source (direct, platform, referral), and views over time (line chart, daily).
- Data is available for the last 30, 60, and 90 days.
- A comparison to company average is shown ("This job converts 2x better than your average").

**Priority:** P1
**Dependencies:** COMP-007

---

### COMP-032: View board-wide analytics dashboard

**As a** company admin, **I want to** see aggregate analytics across all my jobs (total views, applies, funnel, source breakdown), **so that** I understand overall hiring performance.

**Acceptance Criteria:**
- The Analytics page shows: total views, total applies, total hires, overall conversion funnel (posted -> viewed -> applied -> interview -> offer -> hired), applications by source (pie chart), and top-performing jobs (ranked by conversion rate).
- Date range selector allows filtering by: last 7 days, 30 days, 90 days, or custom range.
- Data can be exported as CSV.

**Priority:** P1
**Dependencies:** COMP-031

---

### COMP-033: View Kova distribution impact

**As a** company admin, **I want to** see how many views and applications came from the Kova aggregated platform versus direct traffic to my board, **so that** I can measure the value of platform distribution.

**Acceptance Criteria:**
- Analytics dashboard includes a "Kova Distribution" section.
- Shows: views from kova.sh, applies from kova.sh, and candidates discovered through the platform.
- If distribution is off, a message shows: "Turn on distribution to reach {N}k+ candidates."
- Breakdown is available per job.

**Priority:** P2
**Dependencies:** COMP-032

---

## Board Configuration

### COMP-034: Regenerate license key

**As a** company owner, **I want to** regenerate my license key, **so that** I can revoke the old key if it was compromised.

**Acceptance Criteria:**
- Only the workspace Owner can regenerate the license key.
- A confirmation dialog warns: "This will disconnect your current board. You'll need to update the environment variable with the new key."
- The old key is immediately revoked (board gets 401 on next sync).
- A new key is generated and displayed once.
- The board falls back to standalone mode until the new key is configured.

**Priority:** P1
**Dependencies:** COMP-002

---

### COMP-035: View board sync status

**As a** company admin, **I want to** see the sync status of my connected board, **so that** I know if data is flowing correctly between my board and Kova Cloud.

**Acceptance Criteria:**
- The cloud dashboard shows board status: "Connected -- Last synced: 2 seconds ago" (green) or "Sync delayed: retrying..." (yellow) or "Disconnected" (red).
- Sync health is shown with: last successful sync timestamp, total jobs synced, total applications received from platform.
- An alert appears if the board has not synced in over 6 hours.

**Priority:** P1
**Dependencies:** COMP-003

---

### COMP-036: Configure auto-emails on stage changes

**As a** company admin, **I want to** set up automatic emails that are sent when a candidate moves to a specific stage, **so that** candidates receive timely updates without manual effort.

**Acceptance Criteria:**
- Settings > Automation page lists each pipeline stage.
- For each stage, the admin can enable an auto-email and select a template.
- A delay option is available (e.g., send 24 hours after moving to Rejected).
- Auto-emails are sent from the company's configured sender identity.
- Auto-email sends are recorded in the activity log.

**Priority:** P2
**Dependencies:** COMP-024, COMP-016

---

### COMP-037: Configure webhook subscriptions

**As a** company admin, **I want to** subscribe to webhook events (new application, stage change, etc.), **so that** I can integrate Kova with my other tools.

**Acceptance Criteria:**
- Settings > Webhooks page allows creating a webhook subscription: URL, events (multi-select from available event types), and a secret for signature verification.
- Available events: `job.created`, `job.updated`, `job.archived`, `application.created`, `application.stage_changed`, `interview.completed`.
- Webhook payloads include the event type, timestamp, and relevant data.
- Failed deliveries are retried 3 times with exponential backoff.
- Delivery logs show recent events with status (delivered/failed) and response codes.

**Priority:** P2
**Dependencies:** COMP-001

---

### COMP-038: Embed job listings widget on external site

**As a** company admin, **I want to** embed my Kova job listings on my main website via a script tag or iframe, **so that** candidates can see open roles without visiting a separate careers page.

**Acceptance Criteria:**
- Settings > Widget page provides a script tag snippet and an iframe snippet.
- The embedded widget shows all active jobs with company branding.
- Clicking a job in the widget opens the job detail on the board (or a modal, configurable).
- The widget is responsive and adapts to the container width.
- The widget respects the board's theme settings.

**Priority:** P2
**Dependencies:** COMP-004

---

---

# 3. Hiring Manager Stories (HM)

### HM-001: Receive Slack notification for new candidate

**As a** hiring manager, **I want to** receive a Slack notification when a new candidate applies to one of my assigned jobs, **so that** I can review them without opening the Kova dashboard.

**Acceptance Criteria:**
- When a candidate applies to a job the hiring manager is assigned to, a Slack message is sent to the configured channel.
- The message includes: candidate name, match score, headline, job title, and two action buttons: [Advance] and [Pass].
- Notifications are sent only for jobs assigned to the hiring manager, not all company jobs.
- The notification links to the candidate detail page on the board.

**Priority:** P0
**Dependencies:** COMP-007, COMP-028

---

### HM-002: Advance or pass on a candidate via Slack

**As a** hiring manager, **I want to** tap "Advance" or "Pass" on a Slack notification to move a candidate forward or reject them, **so that** I can act on candidates in under 5 seconds without leaving Slack.

**Acceptance Criteria:**
- Clicking "Advance" moves the candidate to the next stage in the pipeline.
- Clicking "Pass" moves the candidate to the Rejected stage.
- After clicking either button, the Slack message updates to show the action taken: "You advanced Sarah Chen to Screening."
- The action is recorded in the activity log with the hiring manager as the actor.
- The candidate receives the appropriate stage change notification.

**Priority:** P0
**Dependencies:** HM-001

---

### HM-003: Submit interview feedback / scorecard

**As a** hiring manager, **I want to** submit structured feedback after interviewing a candidate, **so that** the hiring team has documented evaluations for decision-making.

**Acceptance Criteria:**
- From the candidate detail view (Scorecard tab), the hiring manager can fill in a feedback form.
- The form includes: overall recommendation (Strong Yes / Yes / Neutral / No / Strong No), ratings per competency (configurable list, e.g., technical skills, communication, culture fit -- each rated 1-5), and free-text notes.
- Submitted scorecards are visible to all company members with access to the candidate.
- Multiple team members can submit independent scorecards for the same candidate.
- Scorecards are timestamped and attributed to the submitter.

**Priority:** P1
**Dependencies:** COMP-019

---

### HM-004: View pipeline for assigned jobs only

**As a** hiring manager, **I want to** see the pipeline view filtered to only the jobs I am assigned to, **so that** I focus on my responsibilities without noise from other roles.

**Acceptance Criteria:**
- The hiring manager's default pipeline view shows only jobs they are assigned to (based on their `company_membership` role and job assignments).
- A job assignment mechanism exists: admins can assign hiring managers to specific jobs.
- The hiring manager can see a dropdown of their assigned jobs to switch between them.
- They cannot see pipelines or candidate details for jobs they are not assigned to.

**Priority:** P0
**Dependencies:** COMP-014, COMP-028

---

### HM-005: View candidate summary from notification

**As a** hiring manager, **I want to** see a candidate's key information (match score, headline, experience summary, skills) directly in the notification, **so that** I can make a quick decision without digging through the full profile.

**Acceptance Criteria:**
- Slack notifications and email notifications include a candidate summary card.
- The card shows: name, headline, match score, top 5 skills, years of experience, current/most recent role, and a 2-sentence AI summary.
- The card links to the full profile for detailed review.

**Priority:** P1
**Dependencies:** HM-001

---

### HM-006: Participate in hiring debrief

**As a** hiring manager, **I want to** view all team scorecards for a candidate in one place, **so that** the hiring team can discuss and make a collective decision.

**Acceptance Criteria:**
- The candidate's Scorecard tab shows all submitted scorecards stacked chronologically.
- Each scorecard shows: submitter name, date, overall recommendation, per-competency ratings, and notes.
- An aggregate view summarizes: average recommendation, average per-competency score, and areas of agreement/disagreement.
- Notes from different reviewers are visible to all team members (not to the candidate).

**Priority:** P1
**Dependencies:** HM-003

---

### HM-007: Add internal note on a candidate

**As a** hiring manager, **I want to** add an internal note to a candidate's profile, **so that** I can share observations with the team.

**Acceptance Criteria:**
- The Notes tab on the candidate detail view has a text input for adding notes.
- Notes are attributed to the author with a timestamp.
- Notes are visible to all company members with access to the candidate.
- Notes are never visible to the candidate.
- Notes can be pinned to the top of the list.
- Team members can be @mentioned in notes (triggers a notification to the mentioned user).

**Priority:** P1
**Dependencies:** COMP-019

---

### HM-008: Receive notification when interview is completed

**As a** hiring manager, **I want to** be notified when a candidate completes an async video interview or written assessment, **so that** I can review the results promptly.

**Acceptance Criteria:**
- When an interview or assessment is completed, the assigned hiring manager receives notifications via Slack, email, and in-app.
- The notification includes: candidate name, job title, interview type, and AI recommendation summary.
- A link in the notification goes directly to the candidate's Interview tab.

**Priority:** P1
**Dependencies:** CAND-033, CAND-034

---

### HM-009: Review async video interview responses

**As a** hiring manager, **I want to** watch a candidate's video responses and read AI-generated summaries of each answer, **so that** I can evaluate the candidate efficiently.

**Acceptance Criteria:**
- The Interview tab on the candidate detail view shows each question with: the video recording (playable inline), the AI transcription, and the AI summary (2-3 sentences per answer).
- An overall AI assessment shows: strengths, concerns, and an overall recommendation.
- The hiring manager can rate each answer (thumbs up/down or 1-5 scale) for their own records.
- Videos load within 3 seconds.

**Priority:** P2
**Dependencies:** CAND-033

---

### HM-010: Schedule next interview round

**As a** hiring manager, **I want to** schedule a follow-up interview with a candidate (e.g., a live call), **so that** the process moves forward.

**Acceptance Criteria:**
- From the candidate detail view, a "Schedule Interview" action opens a scheduling form.
- The form includes: interview type (video call, phone, on-site), date/time, duration, interviewer(s), and notes/agenda.
- The candidate receives a notification with interview details and a calendar invite (if email integration supports it).
- The scheduled interview appears in the candidate's Interview tab and the activity feed.

**Priority:** P2
**Dependencies:** COMP-019

---

### HM-011: View application source attribution

**As a** hiring manager, **I want to** see where each candidate came from (applied via Kova platform, direct on board, referral), **so that** I understand which channels produce the best candidates.

**Acceptance Criteria:**
- Each candidate card in the pipeline shows a source tag: "Platform", "Direct", or "Referral".
- The candidate detail view shows the full source attribution: source type, referral link (if applicable), and timestamp.
- The pipeline can be filtered by source.

**Priority:** P2
**Dependencies:** COMP-014

---

---

# 4. Platform Admin Stories (ADMIN)

## Dashboard & Metrics

### ADMIN-001: View platform dashboard

**As a** platform admin, **I want to** see a real-time dashboard showing total jobs, companies, candidates, boards, and applications, **so that** I understand the overall health and growth of the platform.

**Acceptance Criteria:**
- The admin dashboard at `admin.kova.sh` shows top-line metrics: total jobs, total companies, total candidates, total boards deployed, total applications.
- A "Today" section shows daily deltas: new companies, new jobs, new candidates, new boards, new applications.
- A conversion funnel shows: Discovered -> Contacted -> Replied -> Deployed -> Active (7d).
- All numbers update in real-time or within 60 seconds.
- Only users with `platform_admin` role can access this dashboard (enforced by mandatory TOTP MFA).

**Priority:** P0
**Dependencies:** None

---

### ADMIN-002: View growth dashboard with trend charts

**As a** platform admin, **I want to** see daily, weekly, and monthly growth trends for key metrics, **so that** I can identify growth patterns and anomalies.

**Acceptance Criteria:**
- Trend charts are available for: new companies, jobs, candidates, boards, and applications over time.
- Time range selector: last 7 days, 30 days, 90 days, all time.
- Charts show daily data points with week-over-week and month-over-month percentage changes.
- Data can be exported as CSV.

**Priority:** P1
**Dependencies:** ADMIN-001

---

### ADMIN-003: View system health metrics

**As a** platform admin, **I want to** see API latency (P50/P95/P99), error rates, queue depths, scraper throughput, and AI processing times, **so that** I can detect and respond to operational issues.

**Acceptance Criteria:**
- System Health page shows: API latency percentiles (P50, P95, P99) for reads and writes, API error rate (percentage), Celery queue depth (pending tasks), scraper throughput (jobs scraped per hour), AI service success rate, and email delivery rate.
- Thresholds are visualized (green/yellow/red): P95 > 500ms for reads = yellow, error rate > 1% = red, queue depth > 10,000 = red.
- Alerts link to the relevant monitoring tool (Sentry, Axiom, etc.).
- Data refreshes every 30 seconds.

**Priority:** P1
**Dependencies:** ADMIN-001

---

### ADMIN-004: View funnel analytics

**As a** platform admin, **I want to** see the full candidate funnel (job posted -> viewed -> applied -> interview -> hired) broken down by source and company stage, **so that** I can identify bottlenecks and optimize the platform.

**Acceptance Criteria:**
- Funnel visualization shows drop-off rates between each stage.
- Filters available: by source (connected/scraped), by company stage (seed/A/B), by time period.
- Conversion rates are calculated and displayed at each step.
- Zero-result search queries are listed separately for search quality improvement.

**Priority:** P1
**Dependencies:** ADMIN-001

---

### ADMIN-005: View search analytics

**As a** platform admin, **I want to** see top search queries, zero-result queries, and search-to-apply conversion rates, **so that** I can improve search relevance and identify content gaps.

**Acceptance Criteria:**
- Search Analytics page lists: top 50 queries by volume, top 50 zero-result queries, search-to-apply conversion rate (how many searches lead to an application).
- Each query shows: volume, click-through rate, and apply rate.
- Zero-result queries are actionable (suggest adding content or adjusting search).
- Time range filter available.

**Priority:** P2
**Dependencies:** ADMIN-001

---

## Scraper Management

### ADMIN-006: View scraper source health

**As a** platform admin, **I want to** see the health status of each scraping source (Crunchbase, LinkedIn, YC, etc.), **so that** I know which sources are working and which need attention.

**Acceptance Criteria:**
- Scraper Management page lists all configured sources.
- Each source shows: name, last run timestamp, success rate (percentage), error count (last 24h), jobs scraped (last 24h), and status indicator (green/yellow/red).
- Green: success rate > 95%. Yellow: success rate 80-95%. Red: success rate < 80% or no successful run in 24h.
- Clicking a source shows detailed error logs with stack traces.

**Priority:** P0
**Dependencies:** ADMIN-001

---

### ADMIN-007: Retry failed scraping jobs

**As a** platform admin, **I want to** retry failed scraping jobs, **so that** temporary failures do not result in missing data.

**Acceptance Criteria:**
- The scraper job queue page shows all pending, running, completed, and failed jobs.
- Failed jobs show: error message, target URL, company name (if applicable), and failure timestamp.
- A "Retry" button on each failed job re-enqueues it.
- A "Retry All Failed" button re-enqueues all failed jobs for a specific source.
- Retry count is tracked and displayed.

**Priority:** P0
**Dependencies:** ADMIN-006

---

### ADMIN-008: Pause and resume scraping sources

**As a** platform admin, **I want to** pause and resume individual scraping sources, **so that** I can stop problematic scraping without affecting other sources.

**Acceptance Criteria:**
- Each source has a "Pause" / "Resume" toggle.
- Pausing a source cancels all pending scraping jobs for that source and stops new ones from being scheduled.
- Resuming a source re-enables scheduling from the next scheduled run time.
- Paused sources show a "Paused" status indicator in the source list.
- An activity log entry records who paused/resumed and when.

**Priority:** P1
**Dependencies:** ADMIN-006

---

### ADMIN-009: Configure scraping source settings

**As a** platform admin, **I want to** add, edit, or disable scraping sources and configure their frequency, rate limits, and proxy settings, **so that** I can tune the scraping engine.

**Acceptance Criteria:**
- Source configuration page allows: adding a new source (name, type, URL pattern, frequency, rate limit), editing an existing source's parameters, and disabling a source (soft delete).
- Frequency options: every 6 hours, daily, weekly, custom cron expression.
- Rate limit is configurable per domain (requests per second).
- Proxy rotation settings: enable/disable, proxy pool selection.
- Changes take effect on the next scheduled run.

**Priority:** P1
**Dependencies:** ADMIN-006

---

### ADMIN-010: View scraper statistics

**As a** platform admin, **I want to** see companies discovered per source per day and jobs scraped per source, **so that** I can measure source ROI and data quality.

**Acceptance Criteria:**
- Statistics page shows per-source metrics: companies discovered (daily/weekly/total), jobs scraped (daily/weekly/total), data quality score (average quality of scraped jobs), and cost estimate (if applicable, e.g., API calls).
- A chart shows trends over time per source.
- Sources are ranked by ROI (companies converted / effort).

**Priority:** P2
**Dependencies:** ADMIN-006

---

## Outreach Management

### ADMIN-011: Create and edit email outreach sequences

**As a** platform admin, **I want to** create and manage email sequences for converting discovered companies, **so that** outreach is automated and optimizable.

**Acceptance Criteria:**
- Sequence builder page allows creating a new sequence with: name, trigger (new funded, high job count, manual), and steps.
- Each step has: delay (days after previous step), email template (subject + body with merge fields), and optional A/B variant.
- Sequences can be edited, duplicated, paused, and archived.
- Merge fields available: `{founder_name}`, `{company_name}`, `{funding_stage}`, `{open_role_count}`, `{similar_company_example}`, etc.
- An AI personalization toggle auto-generates a custom opening line per company.

**Priority:** P0
**Dependencies:** ADMIN-001

---

### ADMIN-012: View outreach campaign analytics

**As a** platform admin, **I want to** see per-sequence analytics (sent, delivered, opened, clicked, replied, converted), **so that** I can measure and improve outreach effectiveness.

**Acceptance Criteria:**
- Each sequence shows: total contacts enrolled, emails sent, delivery rate, open rate, click rate, reply rate, conversion rate (deployed a board), and A/B test results (if variants exist).
- Funnel visualization: enrolled -> sent -> opened -> clicked -> replied -> converted.
- Comparison between sequences in a summary table.
- Time-series chart showing daily/weekly conversion rates.

**Priority:** P1
**Dependencies:** ADMIN-011

---

### ADMIN-013: Manage outreach reply inbox

**As a** platform admin, **I want to** see all replies to outreach emails in a unified inbox with AI categorization, **so that** I can quickly handle responses.

**Acceptance Criteria:**
- Outreach inbox lists all replies grouped by AI category: interested, not interested, out of office, unsubscribe request, other.
- Each reply shows: sender name, company, sequence name, step number, reply text, and AI-assigned category.
- Quick actions per reply: mark as interested (move company to "Replied" pipeline stage), mark as not interested, unsubscribe contact, reassign category.
- Unsubscribe requests are honored automatically within 24 hours.

**Priority:** P1
**Dependencies:** ADMIN-011

---

### ADMIN-014: View email sending health

**As a** platform admin, **I want to** monitor sending domain reputation, bounce rates, and warm-up progress, **so that** I can maintain high deliverability.

**Acceptance Criteria:**
- Sending Health page shows per-domain: emails sent (daily), bounce rate, spam complaint rate, warm-up progress (if new domain), and overall domain health score.
- Thresholds: bounce rate > 5% = red alert, spam complaints > 0.1% = red alert.
- Warm-up progress shows: current daily send limit, target limit, days remaining.
- A blacklist section shows all opted-out companies/domains with date and reason.

**Priority:** P1
**Dependencies:** ADMIN-011

---

### ADMIN-015: Manage outreach blacklist

**As a** platform admin, **I want to** view and manage the list of companies and domains that have opted out of outreach, **so that** compliance is enforced and I can manually add entries.

**Acceptance Criteria:**
- Blacklist page shows all entries with: company/domain, date added, reason (unsubscribe reply, manual opt-out, email from company, etc.).
- Entries can be manually added (company name or domain) or removed (with confirmation).
- The outreach system automatically checks the blacklist before sending any email.
- Importing a CSV of domains to blacklist is supported.

**Priority:** P1
**Dependencies:** ADMIN-011

---

## Job Moderation

### ADMIN-016: Review job moderation queue

**As a** platform admin, **I want to** review jobs flagged by AI for quality issues (spam, duplicates, low quality), **so that** the platform maintains high-quality listings.

**Acceptance Criteria:**
- Moderation Queue page lists all flagged jobs sorted by flag date (newest first).
- Each job shows: title, company, quality score (0-100), flag reason(s), source (scraped/connected/manual), and a preview of the description.
- Actions per job: Approve (publish), Reject (remove), and Edit (fix issues then approve).
- Rejected jobs are removed from the search index and logged in the audit trail with the rejection reason.

**Priority:** P0
**Dependencies:** ADMIN-001

---

### ADMIN-017: Merge duplicate job listings

**As a** platform admin, **I want to** merge duplicate job listings that were scraped from multiple sources, **so that** candidates see clean, deduplicated results.

**Acceptance Criteria:**
- Duplicate detection shows pairs/groups of potential duplicates with a similarity score.
- For each duplicate group, the admin can: merge (keep the best version, redirect the others), dismiss (mark as not duplicate), or edit and merge.
- Merging retains the freshest source, the connected source (if one is verified), and the most complete data.
- Merged jobs show a single listing in search results.

**Priority:** P1
**Dependencies:** ADMIN-016

---

### ADMIN-018: Configure auto-moderation rules

**As a** platform admin, **I want to** set rules for automatic job approval and rejection based on quality scores and source type, **so that** high-confidence decisions are automated.

**Acceptance Criteria:**
- Rules Engine page allows creating rules with conditions and actions.
- Conditions: quality score (range), source type, company connected status, keyword presence.
- Actions: auto-approve, auto-reject, flag for review.
- Default rules: score >= 60 auto-approve, score 30-59 flag, score < 30 auto-reject, connected board jobs get +20 bonus.
- Rules are evaluated in order; first match wins.
- Rules can be enabled/disabled and reordered.

**Priority:** P1
**Dependencies:** ADMIN-016

---

## Company Management

### ADMIN-019: View company pipeline (kanban)

**As a** platform admin, **I want to** see all discovered companies in a kanban pipeline (New -> Contacted -> Replied -> Deployed -> Active -> Churned), **so that** I can track the company conversion funnel.

**Acceptance Criteria:**
- Company Management page shows a kanban with columns: New, Contacted, Replied, Deployed, Active, Churned.
- Each card shows: company name, stage, founder name, job count, and source.
- Cards can be dragged between columns to manually update status.
- Counts per column are shown.
- Filters: by industry, stage, location, employee count, source.

**Priority:** P0
**Dependencies:** ADMIN-001

---

### ADMIN-020: View company detail

**As a** platform admin, **I want to** see a company's full profile including founder contacts, outreach history, board status, and job count, **so that** I have full context for managing the relationship.

**Acceptance Criteria:**
- Clicking a company card opens a detail view showing: company profile (name, website, industry, stage, funding, employee count, tech stack), founder contacts (name, title, email, LinkedIn), outreach history (sequence, step, email events), board status (connected/not, last sync), job count (active/archived), and candidate flow (applications received, hires).
- Links to the company's profile on kova.sh and their board (if deployed) are provided.

**Priority:** P0
**Dependencies:** ADMIN-019

---

### ADMIN-021: Manually add a company

**As a** platform admin, **I want to** manually add a company and its founders to the pipeline, **so that** I can track high-value targets that scrapers missed.

**Acceptance Criteria:**
- A "+ Add Company" button opens a form with: company name, website, industry, stage, founder name, founder email, and notes.
- The company is created with source = "manual" and status = "new".
- The company enters the pipeline and can be enrolled in an outreach sequence.

**Priority:** P1
**Dependencies:** ADMIN-019

---

### ADMIN-022: Perform bulk actions on companies

**As a** platform admin, **I want to** select multiple companies and bulk-enroll them in an outreach sequence, bulk-tag, or bulk-update status, **so that** I can manage large numbers of companies efficiently.

**Acceptance Criteria:**
- Checkboxes on company cards enable multi-select.
- Bulk action bar shows: "Enroll in Sequence", "Add Tag", "Update Status".
- Bulk enroll adds all selected companies' founders to the chosen outreach sequence.
- Bulk tag adds a label for filtering.
- Bulk status updates move all to the selected pipeline status.
- Individual activity log entries are created per company.

**Priority:** P1
**Dependencies:** ADMIN-019, ADMIN-011

---

### ADMIN-023: Search and filter companies

**As a** platform admin, **I want to** search and filter companies by stage, industry, location, employee count, job count, board status, and outreach status, **so that** I can find specific segments of companies.

**Acceptance Criteria:**
- A search bar accepts text queries (searches company name and website).
- Filters: funding stage, industry, location, employee count range, number of open jobs, board connected (yes/no), pipeline status, source.
- Results update instantly as filters change.
- Results can be sorted by: name, date discovered, funding total, job count.

**Priority:** P1
**Dependencies:** ADMIN-019

---

### ADMIN-024: View candidate analytics

**As a** platform admin, **I want to** see candidate signup sources, profile completion rates, activity patterns, and match score distribution, **so that** I can understand the demand side of the marketplace.

**Acceptance Criteria:**
- Candidate Analytics page shows: total candidates (active/inactive), signup sources (organic, referral, board "Powered by Kova", digest email), profile completion distribution (histogram), average match scores, and activity patterns (daily active candidates, applications per day).
- Time range filter available.

**Priority:** P2
**Dependencies:** ADMIN-001

---

---

# 5. Edge Cases & Error States (EDGE)

### EDGE-001: Candidate applies to an archived job

**As a** candidate, **I want to** see a clear error if I try to apply to a job that was archived while I was viewing it, **so that** I am not confused by a silent failure.

**Acceptance Criteria:**
- If a candidate submits an application for a job that has been archived since the page was loaded, the API returns HTTP 422 with error code `UNPROCESSABLE` and message "This position is no longer accepting applications."
- The UI shows a friendly error: "This role has been filled or closed. Here are similar open roles." with 3 similar job suggestions.
- The job detail page refreshes to show an "Archived" badge.

**Priority:** P1
**Dependencies:** CAND-014, COMP-009

---

### EDGE-002: Duplicate application attempt

**As a** candidate, **I want to** be informed if I have already applied to a job, **so that** I do not waste time or appear unprofessional.

**Acceptance Criteria:**
- If a candidate attempts to apply to a job they have already applied to, the API returns HTTP 409 with error code `CONFLICT` and message "You have already applied to this position."
- The UI shows: "You applied to this role on {date}. View your application." with a link to the application in the tracker.
- The "Apply" button on the job card/detail changes to "Applied" with a checkmark for jobs the candidate has already applied to.

**Priority:** P0
**Dependencies:** CAND-014

---

### EDGE-003: AI service unavailable during resume parsing

**As a** candidate, **I want to** still be able to upload my resume and fill in my profile manually if AI extraction is temporarily unavailable, **so that** I can complete my onboarding.

**Acceptance Criteria:**
- If the Claude API returns an error or times out during resume parsing, the upload still succeeds (file stored in S3/R2).
- The candidate sees: "We couldn't auto-extract your profile right now. Please fill in the details below. We'll try again shortly."
- The parsing task is queued for retry (1 min, 5 min, 15 min, 1 hr).
- When retry succeeds, the candidate is notified: "Your resume has been processed. Review your updated profile."
- The manual profile form is pre-displayed so the candidate can proceed immediately.

**Priority:** P0
**Dependencies:** CAND-004

---

### EDGE-004: Board loses connection to Kova Cloud

**As a** company admin, **I want to** continue using my job board normally when the connection to Kova Cloud is lost, **so that** my careers page stays operational.

**Acceptance Criteria:**
- The board functions fully offline: jobs can be created/edited/archived, candidates can apply directly.
- Changes are written to the local `sync_outbox` table.
- The board admin UI shows a yellow banner: "Kova Cloud connection lost. Your board is working normally. Changes will sync when the connection is restored."
- On reconnection, the outbox drains automatically and all changes sync.
- Applications from the Kova platform are queued on the cloud side and delivered when the board reconnects.

**Priority:** P0
**Dependencies:** COMP-003

---

### EDGE-005: Empty state -- candidate has no matches

**As a** candidate, **I want to** see helpful guidance when I have no job matches, **so that** I understand why and what to do.

**Acceptance Criteria:**
- The Matches tab on the dashboard shows a friendly empty state (not a blank page).
- Message: "No matches yet. Here's how to improve: (1) Complete your profile, (2) Add more skills, (3) Broaden your preferences."
- Suggested actions are clickable links to the relevant settings.
- If the candidate has a complete profile but still no matches, the message changes to: "We're looking for the right roles for you. We'll notify you when we find a match."

**Priority:** P1
**Dependencies:** CAND-028

---

### EDGE-006: Empty state -- company has no applicants

**As a** company admin, **I want to** see helpful guidance when a job has zero applicants, **so that** I know how to attract candidates.

**Acceptance Criteria:**
- The pipeline page for a job with no applicants shows an empty state.
- Message: "No applicants yet. Tips: (1) Ensure distribution is on (reach {N}k+ candidates), (2) Add a salary range (jobs with salary get 3x more applies), (3) Share on social media."
- If distribution is off, a prominent call-to-action says: "Turn on Kova distribution" with a one-click toggle.
- The empty state includes the job's current view count ("This job has been viewed {N} times").

**Priority:** P1
**Dependencies:** COMP-014

---

### EDGE-007: Rate limit exceeded on applications

**As a** candidate, **I want to** be informed when I have hit the application rate limit, **so that** I know to slow down and understand why the action failed.

**Acceptance Criteria:**
- When the candidate exceeds 20 applications per hour, the API returns HTTP 429 with a `retry_after` value.
- The UI shows: "You've applied to a lot of roles today! To ensure quality, you can submit more applications in {N} minutes."
- The "Apply" button is temporarily disabled with a countdown timer.
- The message tone is friendly, not punitive.

**Priority:** P1
**Dependencies:** CAND-014

---

### EDGE-008: License key validation failure on board boot

**As a** company admin, **I want to** see a clear error and fallback when my license key is invalid or revoked, **so that** my board still works and I know how to fix it.

**Acceptance Criteria:**
- If `POST /licenses/validate` returns invalid, the board admin panel shows: "License key is invalid or revoked. Your board is running in standalone mode. Jobs will not appear on the Kova platform. Get a new key at cloud.kova.sh."
- The board's public-facing careers page continues to work normally.
- All features that require cloud (platform distribution, AI matching for platform candidates, analytics from kova.sh traffic) are disabled.
- A "Retry Connection" button is available in the admin panel.

**Priority:** P0
**Dependencies:** COMP-002, COMP-003

---

### EDGE-009: Candidate account inactive for 11 months

**As a** candidate, **I want to** receive a warning before my account is deleted due to inactivity, **so that** I have a chance to log in and keep my data.

**Acceptance Criteria:**
- If a candidate has not logged in for 11 months, an email is sent: "Your Kova account will be deleted in 30 days due to inactivity. Log in to keep your account."
- If the candidate logs in within 30 days, the inactivity timer resets.
- If the candidate does not log in, the account and all data are deleted at the 12-month mark per the data retention policy.
- Deletion follows the same process as CAND-037 (full data removal, anonymized aggregate stats retained).

**Priority:** P1
**Dependencies:** CAND-001

---

### EDGE-010: Scraper site layout change causes extraction failure

**As a** platform admin, **I want to** be alerted when a scraping source starts returning low-quality or empty data, **so that** I can update the scraper before data quality degrades.

**Acceptance Criteria:**
- If AI extraction for a source returns low-confidence results (below threshold) or empty fields for more than 20% of scraped pages in a run, an alert is triggered.
- Alert sent to Slack #alerts with: source name, error rate, sample failing URLs, and last successful extraction date.
- The source is auto-paused if error rate exceeds 50%.
- Existing data is preserved (not overwritten with bad data).
- A manual review task is created in the admin dashboard.

**Priority:** P1
**Dependencies:** ADMIN-006

---

### EDGE-011: Email bounce handling for outreach

**As a** platform admin, **I want to** have bounced email addresses automatically handled, **so that** our sending reputation is protected.

**Acceptance Criteria:**
- Hard bounces (permanent failure) immediately remove the contact from active outreach sequences and mark the email as invalid.
- Soft bounces (temporary failure) trigger up to 2 retries, then pause the contact.
- Bounce events are recorded in `email_events` with type `bounced` and metadata containing the bounce reason.
- The admin can view all bounced contacts in the Sending Health page.
- If a sending domain's bounce rate exceeds 5%, an alert fires and sending from that domain is paused.

**Priority:** P1
**Dependencies:** ADMIN-014

---

### EDGE-012: Concurrent pipeline stage change conflict

**As a** company admin, **I want to** be handled gracefully when two team members try to move the same candidate to different stages simultaneously, **so that** data integrity is maintained.

**Acceptance Criteria:**
- The system uses last-write-wins with timestamp comparison.
- If a second stage change arrives within 5 seconds of the first, the UI shows: "This candidate was just moved to {Stage} by {User}. Your change was not applied. Refresh to see the latest."
- The activity log records both attempts and the resolution.
- The candidate receives only one notification (for the final state).

**Priority:** P2
**Dependencies:** COMP-015

---

### EDGE-013: Video interview browser incompatibility

**As a** candidate, **I want to** be informed if my browser does not support video recording and be given an alternative, **so that** I can still complete the interview.

**Acceptance Criteria:**
- On opening the video interview page, the system checks for MediaRecorder API support.
- If unsupported, a message appears: "Your browser doesn't support video recording. You can: (1) Switch to Chrome, Firefox, or Edge, or (2) Submit written answers instead."
- The written fallback uses the same questions in a text form.
- The company is notified that the candidate used the written fallback.

**Priority:** P2
**Dependencies:** CAND-033

---

### EDGE-014: Search returns zero results

**As a** candidate, **I want to** see helpful suggestions when my search returns no results, **so that** I can adjust my query and find jobs.

**Acceptance Criteria:**
- The zero-results page shows: "No jobs found for '{query}'."
- Suggestions include: "Try broadening your search", "Remove some filters", and links to popular categories (e.g., "Browse remote engineering jobs", "Browse all startup jobs").
- If the candidate is logged in, top matches from their profile are shown as alternatives.
- The zero-result query is logged for search analytics (ADMIN-005).

**Priority:** P1
**Dependencies:** CAND-009

---

### EDGE-015: Webhook delivery failure

**As a** company admin, **I want to** be notified if webhook deliveries to my URL are consistently failing, **so that** I can fix my integration.

**Acceptance Criteria:**
- After 3 consecutive delivery failures, the webhook subscription is marked as "unhealthy".
- An email is sent to the workspace admin: "Your webhook at {URL} is failing. Check your endpoint. We'll keep retrying for 24 hours."
- After 24 hours of continuous failure, the webhook is auto-disabled.
- Delivery logs in Settings > Webhooks show each attempt with the response code and error.
- The admin can re-enable the webhook after fixing the endpoint.

**Priority:** P2
**Dependencies:** COMP-037

---

---

# 6. End-to-End Flows

## Flow 1: Company Discovers Kova, Deploys Board, Posts Job, Receives Candidate, Hires

**Personas involved:** Platform Admin, Company Admin, Candidate, Hiring Manager

**Steps:**

1. **[ADMIN-006, ADMIN-010]** The scraping engine discovers a newly funded Series A startup ("Acme Inc") via Crunchbase. The company, its founder (Jane Doe), and their 4 open roles are stored in the database.
2. **[ADMIN-019, ADMIN-011]** The company enters the admin pipeline as "New". The outreach sequence "New Startup" is triggered, sending a personalized email to Jane: "Congrats on the raise, Jane. Free careers page, deploy in 5 minutes."
3. **[ADMIN-012]** Jane opens the email (tracked), clicks the deploy link, and lands on the Kova GitHub repo.
4. **[COMP-001, COMP-002, COMP-003]** Jane signs up on cloud.kova.sh, creates the "Acme Inc" workspace, generates a license key, and clicks "Deploy to Vercel." In 3 minutes, `careers.acme.com` is live with the Kova board.
5. **[COMP-007]** Jane posts a "Senior Backend Engineer" job with salary range $150k-$200k, remote, and required skills: Go, Python, PostgreSQL.
6. **[COMP-004, COMP-005]** Jane customizes the board theme to match Acme's brand and sets up the custom domain.
7. **[COMP-028, HM-004]** Jane invites her engineering lead (Mike) as a Hiring Manager and assigns him to the Senior BE role.
8. **[CAND-009, CAND-011]** Sarah, a candidate on kova.sh, searches "backend engineer remote $150k+" and finds the Acme job (verified badge). She clicks the job card and reviews the details.
9. **[CAND-014]** Sarah clicks "Quick Apply" -- her profile, default resume, and 96% match score are submitted instantly.
10. **[CAND-019, CAND-021]** The application appears in Sarah's tracker under "Applied." She receives confirmation.
11. **[HM-001, HM-002]** Mike receives a Slack notification: "New candidate for Sr. Engineer -- 96% match." He sees the candidate summary and clicks [Advance].
12. **[COMP-015, COMP-019]** Sarah moves to "Screening" in the pipeline. Jane reviews Sarah's full profile, match breakdown, and AI pre-screen report.
13. **[COMP-023, CAND-024, CAND-025]** Jane sends Sarah a message via the inbox: "We'd love to set up a technical interview." Sarah receives it by email and replies.
14. **[HM-003, HM-006]** After the interview, Mike and Jane submit scorecards. They review each other's feedback in the debrief view.
15. **[COMP-015]** Jane moves Sarah to "Offer" and then "Hired." Sarah's tracker updates automatically. The activity feed records the milestone.

**Stories touched:** ADMIN-006, ADMIN-010, ADMIN-019, ADMIN-011, ADMIN-012, COMP-001, COMP-002, COMP-003, COMP-004, COMP-005, COMP-007, COMP-028, HM-004, CAND-009, CAND-011, CAND-014, CAND-019, CAND-021, HM-001, HM-002, COMP-015, COMP-019, COMP-023, CAND-024, CAND-025, HM-003, HM-006

---

## Flow 2: Candidate Signs Up, Builds Profile, Gets Matched, Applies, Tracks Progress

**Personas involved:** Candidate

**Steps:**

1. **[CAND-002]** Alex lands on kova.sh from a Google search for "startup engineering jobs." He clicks "Sign up with Google" and creates an account.
2. **[CAND-004]** Alex uploads his resume (PDF). AI extracts his experience (5 years, Python, Django, AWS), education (BS Computer Science), and skills within 8 seconds.
3. **[CAND-003]** Alex reviews the extracted profile, corrects a job title, and adds two additional skills manually.
4. **[CAND-006]** Alex sets preferences: Backend Engineer, Mid-Senior, $130k+ minimum, Remote only, Seed to Series B companies.
5. **[CAND-008]** His profile completeness shows 90%. A suggestion says "Add education details to reach 100%." He adds his university.
6. **[CAND-028]** Within 2 minutes, Alex receives 6 match notifications: jobs scoring 72-95% match across various companies.
7. **[CAND-031]** Alex saves 3 jobs that interest him for later review.
8. **[CAND-011, CAND-014]** Alex opens the top match (95% at Foo Corp) and clicks "Quick Apply." Application submitted in under 30 seconds.
9. **[CAND-015]** For his second choice (Bar Labs, 88%), Alex writes a short cover letter explaining his interest in their product, then applies.
10. **[CAND-019]** Alex checks his tracker: two applications in "Applied" column, three in "Saved."
11. **[CAND-021]** Two days later, Alex receives a push notification: "Foo Corp moved you to Interview stage." His tracker updates automatically.
12. **[CAND-024, CAND-025]** Alex receives a message from Foo Corp in his inbox about scheduling an interview. He replies directly.
13. **[CAND-029]** The following Monday, Alex receives his weekly digest: "1 application in Interview, 1 in Applied, 4 new matches."
14. **[CAND-032]** Alex creates a job alert for "python backend remote 130k+" to be notified of future matches daily.

**Stories touched:** CAND-002, CAND-003, CAND-004, CAND-006, CAND-008, CAND-028, CAND-031, CAND-011, CAND-014, CAND-015, CAND-019, CAND-021, CAND-024, CAND-025, CAND-029, CAND-032

---

## Flow 3: Platform Admin Manages Scraper Failure and Outreach Campaign

**Personas involved:** Platform Admin

**Steps:**

1. **[ADMIN-003]** The platform admin notices the system health dashboard showing a yellow indicator on scraper throughput -- it has dropped 40% in the last 6 hours.
2. **[ADMIN-006]** Navigating to Scraper Management, the admin sees the LinkedIn source is red: success rate 45%, 200+ failed jobs in the last 24 hours.
3. **[ADMIN-010]** The source detail shows the error: LinkedIn changed their page layout, causing the AI extraction to return empty fields for 55% of scrapes.
4. **[ADMIN-008]** The admin pauses the LinkedIn source to prevent further bad data from entering the system.
5. **[ADMIN-007]** After the engineering team pushes a scraper fix, the admin resumes the LinkedIn source and clicks "Retry All Failed" to reprocess the 200 failed jobs.
6. **[ADMIN-006]** Over the next hour, the admin monitors the source health returning to green (98% success rate).
7. **[ADMIN-011]** Meanwhile, the admin creates a new outreach sequence targeting companies discovered in the last 7 days with 5+ open roles. The sequence has 3 steps over 10 days.
8. **[ADMIN-022]** The admin selects 150 companies from the pipeline that match the criteria and bulk-enrolls them in the new sequence.
9. **[ADMIN-012]** Over the following 2 weeks, the admin monitors the sequence analytics: 92% delivery rate, 34% open rate, 8% reply rate, 3% conversion rate (5 new boards deployed).
10. **[ADMIN-013]** The admin reviews replies in the outreach inbox: 4 interested, 6 not interested, 2 unsubscribe requests. The unsubscribes are auto-honored.

**Stories touched:** ADMIN-003, ADMIN-006, ADMIN-007, ADMIN-008, ADMIN-010, ADMIN-011, ADMIN-012, ADMIN-013, ADMIN-022

---

## Flow 4: Candidate Encounters Error States and Recovers

**Personas involved:** Candidate

**Steps:**

1. **[CAND-001]** Maria signs up via magic link on her phone.
2. **[CAND-004, EDGE-003]** She uploads her resume, but Claude API is temporarily down. She sees: "We couldn't auto-extract your profile right now. Please fill in the details below." She fills in her profile manually.
3. **[EDGE-003]** 10 minutes later, she receives a notification: "Your resume has been processed. Review your updated profile." The AI extraction has completed and populated additional skills and details she missed.
4. **[CAND-009, EDGE-014]** Maria searches for "climate tech product manager in london." No results. The page shows: "No jobs found. Try broadening your search." Suggested links: "Browse all product manager jobs," "Browse remote jobs." She broadens to "product manager remote" and finds 23 results.
5. **[CAND-014, EDGE-001]** Maria clicks "Apply" on a Product Manager role at GreenTech Inc. But the company archived the job 2 minutes ago. She sees: "This role has been filled or closed. Here are similar open roles." Three alternatives are shown.
6. **[CAND-014]** She applies to one of the alternatives successfully.
7. **[CAND-014, EDGE-002]** Later, she forgets she already applied and tries again. The button shows "Applied" with a checkmark. Clicking it says: "You applied on March 25. View your application."
8. **[CAND-014, EDGE-007]** Over the next hour, enthusiastic Maria applies to 21 jobs. On the 21st, she sees: "You've applied to a lot of roles today! You can submit more applications in 38 minutes." She takes a break.

**Stories touched:** CAND-001, CAND-004, CAND-009, CAND-014, EDGE-001, EDGE-002, EDGE-003, EDGE-007, EDGE-014

---

## Flow 5: Company with Existing Scraped Profile Claims and Merges

**Personas involved:** Company Admin, Platform Admin

**Steps:**

1. **[ADMIN-006]** The scraping engine previously discovered "Waldo Corp" from Crunchbase and scraped 6 jobs from their Greenhouse page. Waldo Corp exists in the database with source = "scraped" and has a company profile with funding data, founder info, and jobs.
2. **[ADMIN-011]** An outreach email was sent to Waldo's founder. The founder clicks through and decides to deploy a Kova board.
3. **[COMP-001, COMP-002, COMP-003]** The founder signs up, creates a workspace, and deploys the board with the license key.
4. **Board registers via `POST /boards/register`**. The cloud detects a domain match with the existing scraped "Waldo Corp" record.
5. **Auto-claiming** occurs: the board is linked to the existing company record. Source changes from "scraped" to "connected." Status changes to "converted." The 6 previously scraped jobs are marked as "superseded."
6. **[ADMIN-019]** In the admin pipeline, the company card moves from "Contacted" to "Deployed" automatically. The outreach sequence for this company is auto-paused.
7. **[COMP-007, COMP-008]** The founder posts 8 jobs from their board. These replace the superseded scraped jobs in the search index. One scraped job that has no board equivalent is removed.
8. **Data merge**: The company profile retains scraped funding data as defaults but allows the founder to edit via the board admin.
9. **[COMP-031, COMP-033]** The founder sees analytics split into pre-connection (scraped era) and post-connection (board era), and a distribution badge showing views from kova.sh.

**Stories touched:** ADMIN-006, ADMIN-011, ADMIN-019, COMP-001, COMP-002, COMP-003, COMP-007, COMP-008, COMP-031, COMP-033

---

## Flow 6: Multi-Workspace User Managing Hiring Across Companies

**Personas involved:** Company Admin (HR Consultant)

**Steps:**

1. **[COMP-001]** Priya, an HR consultant, signs up on Kova and creates a workspace for her first client: "Alpha Startup."
2. **[COMP-002, COMP-003]** She generates a license key and deploys a board for Alpha Startup.
3. **[COMP-007]** She posts 3 jobs for Alpha Startup.
4. **[COMP-006]** Priya creates a second workspace for another client: "Beta Labs." She generates a new license key and deploys a separate board.
5. **[COMP-007]** She posts 2 jobs for Beta Labs.
6. **Workspace switching**: Priya uses the top-left workspace switcher to switch between Alpha Startup and Beta Labs instantly, with no re-login.
7. **[COMP-014]** She reviews the pipeline for Alpha Startup (5 candidates in Screening), switches to Beta Labs (2 candidates in Applied), and takes actions in each.
8. **[COMP-022, COMP-023]** Messages and notifications are labeled by workspace: "[Alpha] New candidate for Frontend Engineer" and "[Beta] New candidate for Designer."
9. **Data isolation**: Priya confirms that candidates who applied to Alpha Startup's jobs are not visible in Beta Labs' pipeline, and vice versa. No cross-workspace data leakage.
10. **[COMP-028]** For Alpha Startup, Priya invites the client's CTO as a Hiring Manager. For Beta Labs, she invites the client's CEO. Each has access only to their respective workspace.

**Stories touched:** COMP-001, COMP-002, COMP-003, COMP-006, COMP-007, COMP-014, COMP-022, COMP-023, COMP-028

---

# Appendix: Story Summary

| Persona | ID Range | Total Stories |
|---------|----------|---------------|
| Candidate (CAND) | CAND-001 to CAND-038 | 38 |
| Company Admin (COMP) | COMP-001 to COMP-038 | 38 |
| Hiring Manager (HM) | HM-001 to HM-011 | 11 |
| Platform Admin (ADMIN) | ADMIN-001 to ADMIN-024 | 24 |
| Edge Cases (EDGE) | EDGE-001 to EDGE-015 | 15 |
| **Total** | | **126** |

| Priority | Count |
|----------|-------|
| P0 | 31 |
| P1 | 57 |
| P2 | 38 |

| End-to-End Flows | Count |
|-------------------|-------|
| Full lifecycle flows | 6 |
