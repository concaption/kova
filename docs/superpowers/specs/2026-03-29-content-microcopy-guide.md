# Kova — Content Strategy & Microcopy Guide

## Document Version: 1.0 | Date: 2026-03-29

---

# Table of Contents

1. [Brand Voice & Tone](#1-brand-voice--tone)
2. [Writing Principles](#2-writing-principles)
3. [UI Microcopy Library](#3-ui-microcopy-library)
4. [Email Copy](#4-email-copy)
5. [Notification Copy](#5-notification-copy)
6. [SEO Copy](#6-seo-copy)
7. [Legal Copy](#7-legal-copy)

---

# 1. Brand Voice & Tone

## 1.1 Kova's Personality in Words

Kova sounds like a sharp friend who works in tech and genuinely wants to help you. Not a recruiter. Not a corporation. Not a chatbot trying too hard to be fun. A person who respects your time, gets to the point, and knows their stuff.

**Four traits that define every sentence we write:**

| Trait | What It Sounds Like | What It Does NOT Sound Like |
|-------|--------------------|-----------------------------|
| **Crisp** | "3 new matches today." | "We are pleased to inform you that we have identified three potential opportunities that may align with your career objectives." |
| **Confident** | "The best startups hire here." | "We hope you'll consider using our platform for your hiring needs." |
| **Helpful** | "Add your skills to get better matches." | "Incomplete profiles may result in suboptimal matching outcomes." |
| **Human** | "Nice -- your application is in." | "Your application has been successfully submitted and is now being processed by our system." |

## 1.2 Tone Spectrum

Kova's tone shifts depending on context. It is never robotic, never sycophantic, and never try-hard casual.

```
WARM ←----------------------------------------------------→ DIRECT

Candidate onboarding          Candidate dashboard          Company pipeline
Welcome emails                Match notifications          Error messages
Empty states                  Application updates          Settings pages
Rejection softening           Digest emails                API documentation
```

**When to lean warm:**
- First-time experiences (onboarding, first application, first match)
- Delivering bad news (rejection, no matches, errors)
- Encouraging action (empty states, incomplete profiles)
- Candidate-facing surfaces where people are emotionally invested

**When to lean direct:**
- Company-side workflow tools (pipeline, inbox, settings)
- Confirmation messages (short, done, move on)
- Navigation and labels (no personality needed)
- Anything that interrupts a workflow

## 1.3 Candidate-Facing Tone

Candidates are people making a life decision. Respect that.

- Warm but not patronizing
- Encouraging but not fake-cheerful
- Clear about what happens next
- Honest about timelines and outcomes

**Examples:**

| Context | Copy |
|---------|------|
| First login greeting | "Welcome to Kova. Let's find you a role worth taking." |
| No matches yet | "No matches yet. Once you add your skills and preferences, we'll start finding roles that fit." |
| Application sent | "Application sent. You'll hear back if they want to move forward." |
| Rejection | "Acme has decided not to move forward with your application. Keep going -- your next match could be the one." |
| High match | "96% match. This one looks like a strong fit." |

## 1.4 Company-Facing Tone

Companies are busy. They want tools, not motivational speeches.

- Direct and efficient
- Professional without being stiff
- Respectful of their time
- Data-forward (show numbers, not fluff)

**Examples:**

| Context | Copy |
|---------|------|
| New candidate notification | "New candidate for Senior Engineer -- 93% match." |
| Empty pipeline | "No candidates yet. Share your job listing to start receiving applications." |
| Weekly digest subject | "Your hiring week: 14 candidates, 3 interviews, top match 95%." |
| Board deployed | "Your board is live. Jobs are syncing to the Kova platform." |
| Sync issue | "Your board hasn't synced in 6 hours. Check your connection." |

## 1.5 Word Choice

### Words We Use

| Instead of... | We say... | Why |
|--------------|-----------|-----|
| Requisitions | Roles or jobs | Human language |
| Resources | People or candidates | They are humans |
| Talent acquisition | Hiring | Nobody says "talent acquisition" out loud |
| Leverage | Use | Simpler |
| Utilize | Use | Even simpler |
| Facilitate | Help | Three syllables fewer |
| Onboard | Set up or get started | Less jargon |
| Touchpoint | Message or notification | Say what it is |
| Synergize | (delete the sentence) | Always |
| Pipeline (to candidates) | Application tracker | Candidates are not in a pipe |
| Requisition ID | Job reference | Human-readable |
| Stakeholders | Team or hiring team | Real word |
| End-to-end | Full or complete | Less buzzword |
| Best-in-class | Great or top | Humility |
| Robust | Strong or reliable | Less marketing-speak |
| Seamless | Easy or smooth | Overused to the point of meaninglessness |
| Circle back | Follow up | Office-speak |
| Bandwidth | Time | We are not routers |

### Words We Use on Purpose

| Word | When to use it |
|------|---------------|
| Match | The AI-computed fit score between a candidate and a job |
| Role | A specific job opening (interchangeable with "job") |
| Stage | Where a candidate is in the hiring process (Applied, Screening, Interview, Offer, Hired) |
| Board | The company's deployed job board (the OSS product) |
| Platform | kova.sh -- the aggregated job search destination |
| Verified | A job from a connected board (real-time, trustworthy) |
| Score | The 0-100 match percentage |
| Deploy | Setting up the open-source job board |

---

# 2. Writing Principles

## 2.1 Be Concise

Every word earns its place. If a sentence works without a word, cut the word.

| Before | After |
|--------|-------|
| "We have successfully processed your application and it has been sent to the hiring team." | "Application sent." |
| "It looks like there are no jobs that match your current preferences at this time." | "No matches right now. We'll notify you when something fits." |
| "Please click the button below to verify your email address and complete the sign-up process." | "Confirm your email to get started." |

## 2.2 Lead with the Action or Benefit

Put the important thing first. People scan.

| Before (buried) | After (front-loaded) |
|-----------------|---------------------|
| "To post a new job, click the button in the top right." | "Post a job -- click the + button above." |
| "Your profile completeness will improve if you add skills." | "Add skills to improve your matches." |
| "If you want to invite a team member, go to Settings." | "Invite your team from Settings > Team." |

## 2.3 Use Active Voice

The subject does the thing. Passive voice hides who is doing what.

| Passive | Active |
|---------|--------|
| "Your application was received." | "We got your application." |
| "The candidate has been advanced." | "You advanced Sarah to Interview." |
| "A new match has been found." | "We found a new match for you." |

## 2.4 Write at an 8th-Grade Reading Level

Short sentences. Common words. One idea per sentence. If you have to re-read it, rewrite it.

| Complex | Simple |
|---------|--------|
| "The AI-powered matching engine utilizes a multi-factor algorithm to determine compatibility." | "Our AI compares your skills, experience, and preferences to find jobs that fit." |
| "Configure your notification preferences to optimize your communication experience." | "Choose how you want to be notified." |

## 2.5 No Jargon, No Buzzwords

If your grandparent would not understand the word, find a different one. Exception: standard tech industry terms that our audience genuinely uses (e.g., "remote", "Series A", "full-stack").

**Banned words and phrases:**
- Synergy, synergize, synergistic
- Leverage (as a verb)
- Best-in-class
- Cutting-edge
- Revolutionary, disruptive
- Game-changer
- Scalable solution
- Paradigm
- Ecosystem (except when literally describing the Kova system)
- Empower
- Unlock (as in "unlock potential")
- Deep dive
- Move the needle
- Low-hanging fruit

## 2.6 Be Honest

Do not overpromise. Do not hide bad news behind euphemisms.

| Dishonest | Honest |
|-----------|--------|
| "You're almost there!" (when they are not) | "3 of 8 steps complete." |
| "Exciting update on your application!" (rejection) | "Update on your application at Acme." |
| "We're experiencing some difficulties." (site is down) | "Kova is down right now. We're working on it." |

---

# 3. UI Microcopy Library

## 3.1 Button Labels

### Primary Actions

| Action | Label | Context |
|--------|-------|---------|
| Submit an application | **Apply** | Job detail page, job cards |
| Apply using Kova profile | **Apply with Kova** | One-click apply on aggregated platform |
| Save a job for later | **Save** | Job cards, job detail |
| Un-save a job | **Saved** (toggle state) | Job cards, job detail |
| Post a new job | **Post Job** | Company job management |
| Create a new job draft | **Create Job** | Company job form |
| Publish a draft job | **Publish** | Company job editor |
| Sign in to account | **Sign in** | Auth pages |
| Create an account | **Get started** | Auth pages, marketing CTAs |
| Continue with OAuth | **Continue with Google** / **Continue with LinkedIn** / **Continue with GitHub** | Auth pages |
| Send a magic link | **Send link** | Magic link form |
| Upload a resume | **Upload resume** | Candidate profile |
| Download a resume | **Download resume** | Company candidate view |

### Pipeline Actions (Company)

| Action | Label | Context |
|--------|-------|---------|
| Move candidate forward | **Advance** | Pipeline card, candidate detail |
| Reject a candidate | **Reject** | Pipeline card, candidate detail |
| Send a message | **Send** | Inbox compose |
| Send message to multiple | **Send to all** | Bulk messaging |
| Add a note | **Add note** | Candidate detail notes tab |
| Schedule an interview | **Schedule interview** | Candidate detail |
| Move to specific stage | **Move to {Stage}** | Stage picker dropdown |

### General Actions

| Action | Label | Context |
|--------|-------|---------|
| Confirm a destructive action | **Yes, reject** / **Yes, archive** / **Yes, delete** | Confirmation dialogs |
| Cancel an action | **Cancel** | All dialogs and modals |
| Go back | **Back** | Navigation |
| See more items | **View all** | Truncated lists |
| Refresh data | **Refresh** | Stale data states |
| Copy to clipboard | **Copy** | License keys, links, share URLs |
| Copy success feedback | **Copied!** | After copy action |
| Share a job | **Share** | Job cards, job detail |
| Edit an item | **Edit** | Settings, profiles, jobs |
| Save changes | **Save changes** | Edit forms |
| Delete an item | **Delete** | Settings, destructive actions |
| Archive a job | **Archive** | Job management |
| Invite a team member | **Invite** | Team settings |
| Connect Slack | **Connect Slack** | Integration settings |
| Deploy a board | **Deploy** | Onboarding, marketing |
| Filter results | **Filter** | Search, pipeline, inbox |
| Clear filters | **Clear all** | Active filters |
| Load more results | **Load more** | Paginated lists |
| Submit search | **Search** | Search bars |
| Undo an action | **Undo** | Toast notifications |
| Dismiss a notification | **Dismiss** | Toasts, banners |
| Download data | **Download** | Exports, reports |
| Export data | **Export CSV** | Analytics, tables |

## 3.2 Form Labels and Placeholder Text

### Candidate Sign Up / Sign In

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| Email | Email | you@example.com | |
| Password (if enabled) | Password | | At least 8 characters |
| Magic link sent | | | Check your inbox. The link expires in 15 minutes. |

### Candidate Profile

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| Full name | Full name | Sarah Chen | |
| Headline | Headline | Senior Backend Engineer | One line that describes what you do. |
| Location | Location | San Francisco, CA | Where you're based. |
| Phone | Phone | +1 (555) 000-0000 | Optional. Only shared with companies you apply to. |
| LinkedIn | LinkedIn URL | linkedin.com/in/yourname | |
| GitHub | GitHub URL | github.com/yourname | Optional. |
| Portfolio | Portfolio URL | yoursite.com | Optional. |
| Resume upload | Resume | Drag and drop or click to upload (PDF, DOCX) | We'll use this to build your profile. You can edit everything after. |
| Skills | Skills | Type a skill and press Enter | Add your top skills. These are used for matching. |
| Preferred roles | Preferred roles | Backend Engineer, Staff Engineer | What roles are you looking for? |
| Salary minimum | Minimum salary | 150,000 | Only used for matching. Never shared with companies. |
| Salary currency | Currency | USD | |
| Preferred locations | Preferred locations | San Francisco, New York, Remote | |
| Remote preference | Remote preference | (select) Remote / Hybrid / On-site / Any | |
| Company stage preference | Company stage | (multi-select) Seed / Series A / Series B / Growth | |
| Years of experience | Years of experience | 8 | |

### Candidate Experience Entry

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| Company | Company | Stripe | |
| Title | Title | Staff Engineer | |
| Start date | Start date | Jan 2022 | |
| End date | End date | Present | Leave blank if current role. |
| Description | Description | Describe what you worked on... | Optional. Helps with matching. |

### Candidate Education Entry

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| School | School | MIT | |
| Degree | Degree | B.S. | |
| Field | Field of study | Computer Science | |
| Year | Graduation year | 2016 | |

### Company Sign Up

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| Your email | Your email | you@company.com | |
| Company name | Company name | Acme Inc | |
| Company website | Website | acme.com | |
| Industry | Industry | (select) Fintech / AI & ML / Climate / SaaS / Healthcare / Dev Tools / ... | |
| Company size | Company size | (select) 1-10 / 11-50 / 51-200 / 201-500 / 500+ | |

### Post a Job (Company)

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| Title | Job title | Senior Backend Engineer | |
| Department | Department | Engineering | |
| Seniority | Seniority level | (select) Junior / Mid / Senior / Staff / Lead / Manager / Director / VP / C-Level | |
| Employment type | Employment type | (select) Full-time / Part-time / Contract / Internship | |
| Location | Location | San Francisco, CA | Leave blank for fully remote roles. |
| Remote | Work arrangement | (select) Remote / Hybrid / On-site | |
| Salary min | Salary range (min) | 150,000 | |
| Salary max | Salary range (max) | 200,000 | Showing salary attracts 40% more candidates. |
| Currency | Currency | USD | |
| Description | Job description | Write a description using Markdown... | Include responsibilities, requirements, and what makes this role unique. |
| Skills | Required skills | Type a skill and press Enter | Skills are used for AI matching. |
| Custom questions | Custom questions | | Optional. Add up to 5 screening questions. |
| Application URL | External application URL | https://acme.com/apply/senior-be | Leave blank to accept applications through Kova. |
| Platform visibility | Show on Kova platform | (toggle) On | When on, this job is visible to all candidates on kova.sh. |

### Company Invite Team Member

| Field | Label | Placeholder | Help Text |
|-------|-------|-------------|-----------|
| Email | Email address | colleague@company.com | |
| Role | Role | (select) Admin / Hiring Manager / Viewer | Admins can manage jobs and team. Hiring Managers can review candidates for assigned jobs. Viewers have read-only access. |

### Search (Candidate Platform)

| Field | Label | Placeholder |
|-------|-------|-------------|
| Main search | Search | Search roles, companies, or skills |
| AI search | Search | "backend engineer at Series A startups in NYC paying over $150k" |
| Location filter | Location | City, state, or "Remote" |
| Salary filter | Min salary | $0 |
| Company filter | Company | Company name |

### Inbox Compose (Both Sides)

| Field | Label | Placeholder |
|-------|-------|-------------|
| Message body | Message | Type your message... |
| Template picker | Template | Choose a template... |
| Attachment | Attach file | |

### Board Settings - Distribution

| Field | Label | Help Text |
|-------|-------|-----------|
| Platform visibility | Show jobs on Kova platform | (Radio options below) |
| All jobs | All jobs (recommended) | Maximum reach. Every job appears on kova.sh. |
| Selected jobs | Selected jobs only | Choose which jobs appear on kova.sh. |
| None | None (board-only mode) | Jobs only appear on your board. No distribution to kova.sh candidates. |
| Accept platform apps | Accept applications from Kova platform | When on, candidates on kova.sh can apply directly to your jobs. |

## 3.3 Navigation Labels

### Candidate Top Nav

| Item | Label |
|------|-------|
| Job search | Jobs |
| Company directory | Companies |
| Salary data | Salaries |
| Auth entry | Sign in |
| Primary CTA | Get started |

### Candidate Bottom Tabs (Mobile)

| Item | Label | Icon |
|------|-------|------|
| Job search | Search | Search |
| Application tracker | Applications | Send |
| Messages | Inbox | Mail |
| Job matches | Matches | Zap |
| User profile | Profile | User |

### Company Sidebar

| Item | Label | Icon |
|------|-------|------|
| Hiring pipeline | Pipeline | LayoutGrid |
| Job listings | Jobs | Briefcase |
| Messages | Inbox | Mail |
| Activity feed | Activity | Activity |
| Team management | Team | Users |
| App settings | Settings | Settings |

### Company Settings Tabs

| Tab | Label |
|-----|-------|
| Company info | Company Profile |
| Team members | Team |
| Board connection | License Key |
| Visual customization | Board Theme |
| Platform distribution | Distribution |
| Notification preferences | Notifications |
| Third-party connections | Integrations |

## 3.4 Empty States

### Candidate Side

**No matches yet**
> Heading: No matches yet
> Body: Add your skills and job preferences so we can find roles that fit you.
> CTA: Complete your profile

**No applications**
> Heading: No applications yet
> Body: When you apply to a job, it'll show up here so you can track it.
> CTA: Browse jobs

**Empty inbox (candidate)**
> Heading: No messages yet
> Body: When a company reaches out about your application, their message will appear here.

**No saved jobs**
> Heading: Nothing saved yet
> Body: Tap the bookmark icon on any job to save it for later.
> CTA: Browse jobs

**Search returned no results**
> Heading: No results for "{query}"
> Body: Try different keywords or remove some filters.
> CTA: Clear filters

**Profile incomplete**
> Heading: Your profile is {X}% complete
> Body: Add {missing_field} to improve your match quality.
> CTA: Add {missing_field}

### Company Side

**Empty pipeline**
> Heading: No candidates yet
> Body: Share your job listing to start receiving applications. Jobs distributed on Kova get seen by thousands of candidates.
> CTA: View your jobs

**Empty pipeline for a specific job**
> Heading: No candidates for {job_title}
> Body: This job was posted {time_ago}. Candidates who apply will appear here.

**Empty inbox (company)**
> Heading: No messages yet
> Body: When you message a candidate or a candidate replies to you, conversations will appear here.

**No jobs posted**
> Heading: No jobs yet
> Body: Post your first job and start receiving candidates.
> CTA: Post a job

**Empty activity feed**
> Heading: Nothing here yet
> Body: As candidates apply and your team takes action, the activity feed will fill up.

**Empty team page**
> Heading: Just you so far
> Body: Invite your hiring team to collaborate on candidates.
> CTA: Invite a team member

**No integrations connected**
> Heading: No integrations yet
> Body: Connect Slack to get candidate notifications in your workspace.
> CTA: Connect Slack

**Pipeline overview -- no open jobs**
> Heading: No open jobs
> Body: Post a role to start building your pipeline.
> CTA: Post a job

**Kanban column empty (company pipeline)**
> Drop zone text: Drag candidates here

**Kanban column empty (candidate tracker)**
> Column text: No applications in this stage

## 3.5 Loading States

| Context | Copy |
|---------|------|
| Job search results loading | Finding jobs... |
| Match computation in progress | Finding your matches... |
| Resume uploading | Uploading resume... |
| Resume parsing (AI) | Reading your resume... |
| Profile creation from resume | Building your profile... |
| Application submitting | Sending your application... |
| Job publishing | Publishing your job... |
| Board syncing | Syncing with Kova... |
| Team invite sending | Sending invite... |
| AI interview processing | Processing your interview... |
| Analytics loading | Loading your data... |
| Message sending | Sending... |
| Match scores computing | Scoring candidates... |
| Export generating | Preparing your export... |
| Search re-ranking | Ranking results... |

## 3.6 Success Messages

| Context | Copy |
|---------|------|
| Application submitted | Application sent! |
| Job posted / published | Job posted! Your listing is live. |
| Job saved as draft | Draft saved. |
| Job archived | Job archived. |
| Profile updated | Profile updated. |
| Resume uploaded | Resume uploaded. We're building your profile from it. |
| Resume parsed | Profile ready. Review your details and make any edits. |
| Password changed | Password updated. |
| Team member invited | Invite sent to {email}. |
| Team member removed | {name} has been removed. |
| Candidate advanced | {name} moved to {stage}. |
| Candidate rejected | {name} marked as rejected. |
| Message sent | Message sent. |
| Board deployed | Board is live! |
| License key connected | Board connected to Kova. Jobs are syncing. |
| License key copied | Copied to clipboard. |
| Job link copied | Link copied. |
| Settings saved | Settings saved. |
| Slack connected | Slack connected. Notifications will go to #{channel}. |
| Notification preferences saved | Notification preferences updated. |
| Account deleted | Your account has been deleted. |
| Data export requested | We're preparing your data. You'll get an email when it's ready. |
| Bulk action completed | {N} candidates updated. |
| Custom domain configured | Custom domain set. DNS may take up to 24 hours to propagate. |

## 3.7 Error Messages

### Form Validation

| Error | Message |
|-------|---------|
| Required field empty | {Field} is required. |
| Invalid email | Enter a valid email address. |
| Email already registered | This email is already registered. Sign in instead? |
| Password too short | Password must be at least 8 characters. |
| Invalid URL | Enter a valid URL (e.g., https://example.com). |
| File too large | File must be under {size}MB. |
| Unsupported file type | Upload a PDF or DOCX file. |
| Salary min > salary max | Minimum salary can't be higher than maximum. |
| Salary negative | Enter a positive number. |
| Title too long | Title must be under 100 characters. |
| Description too short | Add at least 200 characters to your description. |
| Too many custom questions | You can add up to 5 custom questions. |
| Invalid salary format | Enter salary as a whole number (e.g., 150000). |
| Duplicate skill | You've already added this skill. |
| Invite email invalid | Enter a valid email address for the invite. |
| Invite already sent | An invite has already been sent to {email}. |

### API / System Errors

| Error | Message |
|-------|---------|
| Generic server error | Something went wrong. Try again, and if this keeps happening, contact support. |
| Network offline | You're offline. Check your connection and try again. |
| Request timeout | That took too long. Try again. |
| Rate limited | You're doing that too fast. Wait a moment and try again. |
| Service unavailable | Kova is temporarily unavailable. We're working on it. Try again shortly. |
| AI service down | AI features are temporarily unavailable. You can still search and apply normally. |
| Search service down | Search is temporarily unavailable. Try again in a few minutes. |
| File upload failed | Upload failed. Check your file and try again. |
| Sync failed (board) | Sync failed. We'll retry automatically. If this persists, check your license key. |
| Board not connected | Your board isn't connected to Kova. Add your license key in Settings. |
| License key invalid | This license key is invalid. Check for typos or generate a new one from cloud.kova.sh. |
| License key revoked | This license key has been revoked. Generate a new one from cloud.kova.sh. |
| Session expired | Your session expired. Sign in again. |
| Email delivery failed | We couldn't send the email. Check the address and try again. |
| Webhook delivery failed | Webhook delivery to {url} failed. We'll retry 3 times. |
| Application to archived job | This job is no longer accepting applications. |
| Duplicate application | You've already applied to this job. |
| Already applied (one-click) | You've already applied to this role at {company}. |

### Auth Errors

| Error | Message |
|-------|---------|
| Invalid magic link | This link has expired or already been used. Request a new one. |
| Magic link expired | This link expired. We sent you a new one. |
| Invalid credentials | Email or password is incorrect. |
| Account not found | No account found with this email. Sign up to get started. |
| OAuth failed | Sign-in with {provider} failed. Try again or use a magic link. |
| Unauthorized | You need to sign in to do that. |
| Forbidden | You don't have permission to do that. |
| MFA required | Enter your two-factor authentication code. |
| MFA invalid | Invalid code. Try again. |
| Invite link expired | This invite link has expired. Ask your admin to send a new one. |
| Invite link invalid | This invite link is invalid. |

## 3.8 Confirmation Dialogs

### Destructive Actions

**Reject a candidate**
> Title: Reject {name}?
> Body: {name} will be moved to the Rejected column and notified about this decision.
> Primary: Yes, reject
> Secondary: Cancel

**Archive a job**
> Title: Archive this job?
> Body: {job_title} will be removed from your board and the Kova platform. Existing applications won't be deleted.
> Primary: Yes, archive
> Secondary: Cancel

**Delete a job**
> Title: Delete {job_title}?
> Body: This job and all its applications will be permanently deleted. This can't be undone.
> Primary: Delete job
> Secondary: Cancel

**Remove a team member**
> Title: Remove {name}?
> Body: {name} will lose access to this workspace immediately.
> Primary: Remove
> Secondary: Cancel

**Delete account (candidate)**
> Title: Delete your account?
> Body: Your profile, resume, applications, and messages will be permanently deleted. This can't be undone.
> Primary: Delete my account
> Secondary: Keep my account

**Revoke license key**
> Title: Revoke this license key?
> Body: Your board will disconnect from Kova. Jobs will stop syncing. You can generate a new key afterward.
> Primary: Revoke key
> Secondary: Cancel

**Withdraw application (candidate)**
> Title: Withdraw your application?
> Body: Your application to {job_title} at {company} will be withdrawn. The company will be notified.
> Primary: Withdraw
> Secondary: Cancel

**Bulk reject candidates**
> Title: Reject {N} candidates?
> Body: All {N} selected candidates will be moved to Rejected and notified.
> Primary: Reject all
> Secondary: Cancel

**Disconnect Slack**
> Title: Disconnect Slack?
> Body: You'll stop receiving Kova notifications in Slack.
> Primary: Disconnect
> Secondary: Cancel

**Un-reject a candidate**
> Title: Move {name} back to {stage}?
> Body: {name} will be moved back to {stage}. They won't be notified about this change.
> Primary: Move back
> Secondary: Cancel

### Non-Destructive Confirmations

**Advance a candidate**
> Title: Move {name} to {stage}?
> Body: {name} will be notified about this update.
> Primary: Move to {stage}
> Secondary: Cancel

**Publish a job**
> Title: Publish {job_title}?
> Body: This job will go live on your board and the Kova platform.
> Primary: Publish
> Secondary: Save as draft

**Send bulk message**
> Title: Send to {N} candidates?
> Body: This message will be sent to all {N} selected candidates.
> Primary: Send to all
> Secondary: Cancel

## 3.9 Tooltips and Help Text

### Candidate Side

| Element | Tooltip / Help Text |
|---------|-------------------|
| Match score badge | This score shows how well your profile fits this role, based on skills, experience, and preferences. |
| Verified badge | This job is posted directly by the company through their Kova board. It's real-time and up to date. |
| Scraped badge | This job was found by our search engine. It may not be current. Apply on the company's site to be safe. |
| Salary "not shared" | This company hasn't listed a salary range. |
| "Only used for matching" (salary pref) | Companies never see your salary preference. We only use it to filter your matches. |
| Profile visibility toggle | When off, companies can't see your profile in match results. You can still apply to jobs directly. |
| Profile completeness bar | A complete profile gets better matches. Add skills, experience, and preferences. |
| "Apply with Kova" button | Apply using your Kova profile. One click, no forms. |
| Application tracker stage | This stage is set by the company. It updates automatically when they review your application. |
| "X days in this stage" | How long you've been in this stage. |

### Company Side

| Element | Tooltip / Help Text |
|---------|-------------------|
| Match score on candidate card | How well this candidate fits the role, based on skills, experience, seniority, location, and salary. |
| "Kova Distribution" badge | Views and applications from the Kova platform. |
| Platform visibility setting | Controls whether this job appears on kova.sh. All jobs is recommended for maximum reach. |
| Accept platform applications | When on, candidates from kova.sh can apply directly to this job. When off, they'll be redirected to your board. |
| License key field | This key connects your board to the Kova platform. Keep it private. You can regenerate it anytime. |
| Sync status indicator | Last synced: {time}. Your board syncs every 5 minutes. |
| "Powered by Kova" badge | Required for free boards. Removable with a commercial license. |
| Application source badge | Where this candidate applied from: your board, kova.sh, or a referral. |
| Custom stage name | Rename this stage for your workflow. Candidates see the standard stage name. |
| Bulk actions | Select multiple candidates to advance, reject, or message them at once. |
| Read receipt indicator | The candidate opened this message. |
| Template merge fields | Available fields: {candidate_name}, {job_title}, {company_name}, {stage}. |
| Webhook secret | Use this secret to verify that webhook payloads came from Kova. |
| AI pre-screen report | AI analysis of the candidate's fit for this role, including strengths, gaps, and suggested interview questions. |

## 3.10 Onboarding Copy

### Candidate First-Time Experience

**Step 1: Welcome screen (after first sign-in)**
> Heading: Welcome to Kova
> Subhead: Let's set you up so we can find roles that match.
> CTA: Get started
> Skip link: Skip for now

**Step 2: Resume upload**
> Heading: Upload your resume
> Body: We'll pull your experience, skills, and education from it. You can edit everything after.
> CTA: Upload resume
> Alt: I'll fill it in manually

**Step 3: AI parsing complete**
> Heading: Here's what we found
> Body: Review your profile below. Fix anything that looks off.
> CTA: Looks good
> Alt: Edit profile

**Step 4: Preferences**
> Heading: What are you looking for?
> Body: Set your preferences so we can show you relevant jobs.
> Fields: Preferred roles, locations, remote preference, salary minimum, company stage
> CTA: Save preferences

**Step 5: First matches**
> Heading: Your first matches
> Body: Based on your profile, here are roles that could be a fit.
> CTA: Browse matches
> Secondary: Go to dashboard

### Company First-Time Experience

**Step 1: Workspace created**
> Heading: {company_name} is set up
> Body: Now let's connect your job board.
> CTA: Continue

**Step 2: License key**
> Heading: Your license key
> Body: Copy this key and add it to your board's environment variables. This connects your board to the Kova platform.
> Key display: KOVA-XXXXX-XXXXX-XXXXX-XXXXX
> CTA: Copy key
> Help: Where do I put this?
> Help expanded: Add `KOVA_LICENSE_KEY=your-key` to your `.env` file, or set it as an environment variable in Vercel, Railway, or wherever you deploy.

**Step 3: Deploy your board**
> Heading: Deploy your job board
> Body: Pick how you want to deploy. It takes about 5 minutes.
> Option 1: Deploy to Vercel (one-click button)
> Option 2: Deploy to Railway (one-click button)
> Option 3: Clone the repo and self-host
> Link: View on GitHub

**Step 4: Board connected**
> Heading: You're connected
> Body: Your board is syncing with Kova. Jobs you post will be distributed to candidates on the platform.
> CTA: Post your first job
> Secondary: Go to dashboard

**Step 5: Post first job**
> Heading: Post your first job
> Body: Fill in the details below. The more complete the listing, the better candidates you'll attract.
> CTA: Post job
> Tip: Adding a salary range increases applications by 40%.

---

# 4. Email Copy

## 4.1 Transactional Email Templates

### Magic Link Login

**Subject:** Sign in to Kova

**Body:**

> Hi,
>
> You requested a sign-in link for Kova. Click the button below to log in.
>
> [Sign in to Kova]
>
> This link expires in 15 minutes. If you didn't request this, you can safely ignore this email.
>
> -- Kova

---

### Welcome Email (Candidate)

**Subject:** Welcome to Kova -- let's find your next role

**Body:**

> Hi {name},
>
> Welcome to Kova. You're set up and ready to go.
>
> Here's what happens next:
>
> - **Complete your profile** -- add your skills, experience, and preferences so our AI can match you to the right roles.
> - **Get matched** -- we'll send you jobs that fit your profile. The better your profile, the better your matches.
> - **Apply in one click** -- when you find something good, apply instantly with your Kova profile.
>
> [Go to your dashboard]
>
> Right now, there are {job_count} open roles from {company_count} startups on the platform.
>
> Good luck out there.
>
> -- Kova

---

### Welcome Email (Company)

**Subject:** {company_name} is set up on Kova

**Body:**

> Hi {name},
>
> Your workspace for {company_name} is ready.
>
> Here's what to do next:
>
> 1. **Deploy your job board** -- use your license key to connect your board to the Kova platform. [Deploy instructions]
> 2. **Post your first job** -- once your board is connected, post a job and it'll be distributed to {candidate_count}+ candidates.
> 3. **Invite your team** -- add your hiring managers so they can review candidates directly.
>
> [Go to your dashboard]
>
> Your license key is ready in your dashboard. If you need help deploying, check the [setup guide] or reply to this email.
>
> -- Kova

---

### New Match Notification (Candidate)

**Subject:** New {score}% match: {job_title} at {company_name}

**Body:**

> Hi {name},
>
> We found a new role that fits your profile.
>
> **{job_title}** at **{company_name}**
> {location} {remote_badge} | {salary_range}
> Match score: **{score}%**
>
> **Why it's a match:**
> {match_summary -- e.g., "Your Go and PostgreSQL experience matches their requirements. The seniority level and remote policy align with your preferences."}
>
> [View job] &nbsp; [Apply with Kova]
>
> -- Kova

---

### Application Received Confirmation (Candidate)

**Subject:** Application sent to {company_name}

**Body:**

> Hi {name},
>
> Your application for **{job_title}** at **{company_name}** has been sent.
>
> **What happens next:**
> The hiring team will review your application. If they want to move forward, they'll reach out through Kova or email. You can track the status of this application on your [dashboard].
>
> Match score: **{score}%**
>
> There's nothing else you need to do right now.
>
> -- Kova

---

### Application Stage Change (Candidate)

**Subject (advancing):** Update: {company_name} moved you to {stage}

**Subject (rejection, sent 24h after decision):** Update on your application at {company_name}

**Body (advancing):**

> Hi {name},
>
> Good news -- **{company_name}** has moved your application for **{job_title}** to **{stage}**.
>
> {stage-specific message}
>
> [View your application]
>
> -- Kova

Stage-specific messages:
- **Screening:** "They're reviewing your profile in detail."
- **Interview:** "They'd like to interview you. Expect to hear from them soon about scheduling."
- **Offer:** "An offer is on the way. Congratulations."

**Body (rejection):**

> Hi {name},
>
> {company_name} has decided not to move forward with your application for {job_title}.
>
> This doesn't mean anything is wrong with your profile. Hiring decisions come down to many factors, and the right role is still out there.
>
> You have {match_count} active matches right now. [Browse your matches]
>
> -- Kova

---

### New Candidate Notification (to Company)

**Subject:** New candidate for {job_title} -- {score}% match

**Body:**

> Hi {name},
>
> A new candidate applied for **{job_title}**.
>
> **{candidate_name}**
> {candidate_headline}
> Match score: **{score}%**
> Skills: {top_skills}
>
> [Review candidate]
>
> -- Kova

---

### Weekly Digest (Candidate)

**Subject:** Your week on Kova: {match_count} matches, {update_count} updates

**Body:**

> Hi {name},
>
> Here's your week.
>
> **Your applications**
> {For each application with updates:}
> - {job_title} at {company_name}: moved to {stage}
> {If no updates:}
> - No updates this week on your {active_count} active applications.
>
> **New matches**
> {Top 5 matches, each with: job_title, company, score, location/remote}
> [View all {total_match_count} matches]
>
> **New jobs in your area**
> {count} new jobs were posted this week that match your preferences.
> [Browse new jobs]
>
> -- Kova

---

### Weekly Digest (Company)

**Subject:** {company_name} hiring this week: {app_count} candidates, top match {top_score}%

**Body:**

> Hi {name},
>
> Here's your hiring update for {company_name}.
>
> **This week**
> - {app_count} new candidates applied
> - {interview_count} interviews scheduled
> - Top match: {top_score}% for {job_title}
>
> **By role:**
> {For each active job:}
> - {job_title}: {app_count} new candidates, {total_count} total
>
> **Top candidates to review:**
> {Top 3 unreviewed candidates with name, score, job}
>
> [Open your pipeline]
>
> -- Kova

---

### Team Invite

**Subject:** {inviter_name} invited you to join {company_name} on Kova

**Body:**

> Hi,
>
> {inviter_name} has invited you to join **{company_name}** on Kova as a {role}.
>
> Kova is where {company_name} manages their hiring -- reviewing candidates, tracking applications, and communicating with applicants.
>
> [Accept invite]
>
> This invite expires in 7 days.
>
> -- Kova

---

### Interview Invitation (Candidate)

**Subject:** {company_name} wants to interview you for {job_title}

**Body:**

> Hi {name},
>
> **{company_name}** would like to interview you for the **{job_title}** role.
>
> **Interview details:**
> - Type: {interview_type -- e.g., "Video responses (async)" or "AI-assisted interview"}
> - Questions: {question_count} questions
> - Time limit: {time_limit} per question
> - Deadline: Complete by {deadline}
>
> You can record your responses anytime before the deadline. Take your time, and re-record if needed.
>
> [Start interview]
>
> -- Kova

---

### Board Deployed Confirmation

**Subject:** Your Kova board is live

**Body:**

> Hi {name},
>
> Your job board for **{company_name}** is connected and syncing.
>
> **Your board:** {board_url}
>
> **Next steps:**
> 1. **Customize your board** -- add your logo, colors, and brand. [Theme settings]
> 2. **Post your first job** -- the more details, the better your matches. [Post a job]
> 3. **Invite your team** -- bring in your hiring managers. [Invite team]
> 4. **Check your distribution** -- your jobs are being shown to {candidate_count}+ candidates on kova.sh.
>
> You'll start receiving candidates as soon as your first job is live.
>
> -- Kova

---

## 4.2 Outreach Email Sequences

### Sequence 1: New Startup (Just Raised Funding)

**Email 1 (Day 0) -- Congrats on the raise**

Subject: Congrats on the raise, {founder_name}

> Hi {founder_name},
>
> Congrats on the {funding_stage} round -- that's a big milestone for {company_name}.
>
> {ai_personalized_line -- e.g., "Saw that you're building AI infrastructure for healthcare. The timing on that is perfect."}
>
> I'm building Kova -- a free, open-source job board that takes about 5 minutes to deploy. You get a branded careers page at careers.{domain} and your jobs get distributed to our network of {candidate_count}+ candidates automatically.
>
> No catch, no cost. It's open-source.
>
> [Deploy in 5 minutes]
>
> Cheers,
> {sender_name}

---

**Email 2 (Day 3) -- Show their jobs**

Subject: {company_name} has {job_count} open roles -- free distribution

> Hi {founder_name},
>
> I noticed {company_name} has {job_count} open roles:
>
> {For each role, max 5:}
> - {job_title} ({source -- e.g., "from your Greenhouse page"})
>
> Right now, those listings are scattered across different platforms. Kova aggregates them into one branded careers page and distributes them to {candidate_count}+ candidates.
>
> No cost. No contracts. Takes 5 minutes.
>
> [See how it works]
>
> {sender_name}

---

**Email 3 (Day 7) -- Social proof**

Subject: Here's what {similar_company} did

> Hi {founder_name},
>
> {similar_company} deployed their Kova board two weeks ago. Since then, they've received {app_count} applications with an average match score of {avg_score}%.
>
> They're a {similar_stage} {similar_industry} company, similar to {company_name}.
>
> Takes 5 minutes. No cost.
>
> [Deploy your board]
>
> {sender_name}

---

**Email 4 (Day 14) -- Last touch**

Subject: Still hiring? Quick question

> Hi {founder_name},
>
> Short version: Kova is a free, open-source careers page + job distribution tool. Companies like {similar_company_1} and {similar_company_2} use it.
>
> If hiring is a priority right now, I think you'd find it useful.
>
> Here's the repo: [github.com/kova-sh/kova]
>
> If the timing isn't right, no worries at all.
>
> {sender_name}

---

### Sequence 2: Growing Company (Many Open Roles, No Kova Board)

**Email 1 (Day 0) -- Your roles are already on Kova**

Subject: {company_name} has {job_count} open roles across {source_count} sources

> Hi {founder_name},
>
> {company_name} has {job_count} open roles listed across {sources -- e.g., "Greenhouse, LinkedIn, and your careers page"}.
>
> We've already aggregated them on Kova, and candidates are finding them. Want all of them on one branded page with free candidate distribution?
>
> [See your roles on Kova]
>
> It's open-source and free. Deploy in 5 minutes.
>
> {sender_name}

---

**Email 2 (Day 4) -- Show real data**

Subject: Your {role_title} posting is getting views on Kova

> Hi {founder_name},
>
> Your **{role_title}** listing has been viewed {view_count} times on Kova this week by candidates in our network.
>
> If you deploy a Kova board, those candidates can apply directly and you'll see AI-powered match scores for each one. Right now, they're just viewing -- you're not capturing them.
>
> [Deploy your board -- 5 minutes]
>
> {sender_name}

---

**Email 3 (Day 10) -- Direct, no fluff**

Subject: 5 min setup, here's the repo

> Hi {founder_name},
>
> Direct link: [github.com/kova-sh/kova]
>
> Click "Deploy to Vercel" in the README. Set one environment variable. Done.
>
> Your jobs get a branded page + distribution to {candidate_count}+ candidates. Free.
>
> No sales call, no demo, no follow-up unless you want it.
>
> {sender_name}

---

### Sequence 3: Digest for Existing Platform Companies

**Weekly digest**

Subject: {company_name}: {view_count} views, {app_count} applications this week

> Hi {name},
>
> Your weekly Kova hiring update:
>
> - **{view_count}** candidate views across your roles
> - **{app_count}** new applications
> - **Top match:** {score}% for {job_title} ({candidate_name})
>
> {If there are unreviewed candidates:}
> You have {unreviewed_count} candidates waiting for review.
>
> [Open your pipeline]
>
> -- Kova

---

**Milestone email**

Subject: Your {job_title} posting just hit {milestone} views

> Hi {name},
>
> Your **{job_title}** listing just passed **{milestone} views** on Kova.
>
> So far, you've received {app_count} applications for this role, with a top match score of {top_score}%.
>
> [Review candidates]
>
> -- Kova

---

# 5. Notification Copy

## 5.1 Push Notifications

### Candidate Push Notifications

| Event | Title | Body |
|-------|-------|------|
| New high match (>85%) | New match: {score}% | {job_title} at {company_name}. {salary_range}. |
| Application viewed | {company_name} viewed your application | For {job_title}. |
| Stage change (advancing) | {company_name}: moved to {stage} | Your application for {job_title} is progressing. |
| Stage change (rejection) | Update on your application | {company_name} -- {job_title}. |
| New message from company | Message from {company_name} | "{message_preview...}" |
| Interview invitation | Interview request from {company_name} | For {job_title}. Complete by {deadline}. |
| Weekly digest ready | Your weekly update is ready | {match_count} matches, {update_count} updates. |
| Profile incomplete (3 days after signup) | Finish your profile | Add your skills to start getting matches. |

### Company Push Notifications

| Event | Title | Body |
|-------|-------|------|
| New application | New candidate for {job_title} | {candidate_name} -- {score}% match. |
| High match candidate (>90%) | Top candidate: {score}% match | {candidate_name} for {job_title}. |
| New message from candidate | Message from {candidate_name} | "{message_preview...}" |
| Interview completed | Interview complete: {candidate_name} | AI recommendation: {recommendation}. |
| Job milestone | {job_title} hit {milestone} views | {app_count} applications so far. |
| Weekly digest ready | Your hiring week | {app_count} candidates, top match {top_score}%. |
| Board sync issue | Sync issue with your board | Your board hasn't synced in {hours} hours. |

## 5.2 In-App Notifications

### Candidate In-App

| Event | Text | Action URL |
|-------|------|-----------|
| New match | New {score}% match: **{job_title}** at {company_name} | /jobs/{job_id} |
| Application viewed | {company_name} viewed your application for **{job_title}** | /applications/{app_id} |
| Stage change (forward) | You moved to **{stage}** at {company_name} for {job_title} | /applications/{app_id} |
| Stage change (rejection) | Update on your application at {company_name} | /applications/{app_id} |
| New message | New message from **{company_name}** about {job_title} | /inbox/{thread_id} |
| Interview invited | **{company_name}** invited you to interview for {job_title} | /interviews/{interview_id} |
| Match batch (>5 in one hour) | **{count} new matches** found for your profile | /matches |
| Profile tip | Add {field} to improve your matches | /profile |
| Data export ready | Your data export is ready to download | /settings/privacy |

### Company In-App

| Event | Text | Action URL |
|-------|------|-----------|
| New application | **{candidate_name}** applied for {job_title} -- {score}% match | /pipeline/{job_id}?candidate={candidate_id} |
| High match alert | Top candidate: **{candidate_name}** ({score}%) for {job_title} | /pipeline/{job_id}?candidate={candidate_id} |
| New message | New message from **{candidate_name}** about {job_title} | /inbox/{thread_id} |
| Interview completed | **{candidate_name}** completed the interview for {job_title}. AI: {recommendation} | /pipeline/{job_id}?candidate={candidate_id}&tab=interview |
| AI screening done | AI screening complete for **{candidate_name}** -- {recommendation} | /pipeline/{job_id}?candidate={candidate_id}&tab=scorecard |
| Stage changed by teammate | {teammate_name} moved **{candidate_name}** to {stage} | /pipeline/{job_id}?candidate={candidate_id} |
| Job milestone | **{job_title}** hit {milestone} views | /jobs/{job_id}/analytics |
| Team member joined | **{member_name}** joined as {role} | /settings/team |
| Board connected | Your board is connected and syncing | /settings/license |
| Board sync warning | Board sync delayed. Last sync: {time_ago} | /settings/license |
| Offer accepted | **{candidate_name}** accepted the offer for {job_title}! | /pipeline/{job_id}?candidate={candidate_id} |

## 5.3 Slack Notification Cards

### New Candidate (to Company Slack Channel)

```
New candidate for Senior Backend Engineer

Sarah Chen
Staff Engineer | 8 years experience
Match: 96% | Skills: Go, Python, PostgreSQL, Kafka

Applied 2 minutes ago via Kova platform

[Advance]  [Pass]  [View Profile →]
```

### High Match Alert

```
Top candidate alert

Sarah Chen — 96% match for Senior Backend Engineer

Strengths: 8yr backend experience, Go + Python, worked at
Stripe and Datadog. Strong seniority and skill alignment.

[Review Candidate →]
```

### Interview Completed

```
Interview complete: Sarah Chen

Role: Senior Backend Engineer
AI recommendation: Strong Yes

Summary: Strong technical depth in distributed systems.
Clear communication. 8 years of relevant experience
with progression from mid to staff level.

[View Full Report →]
```

### Application Stage Change

```
Sarah Chen moved to Interview

Role: Senior Backend Engineer
Moved by: {teammate_name}
Previous stage: Screening

[View in Pipeline →]
```

### Weekly Hiring Summary

```
Weekly hiring summary for Acme Inc

This week:
• 14 new candidates across 3 roles
• 3 interviews completed
• 1 offer extended
• Top match: 96% (Sarah Chen → Sr. Backend Engineer)

Unreviewed: 8 candidates waiting

[Open Pipeline →]
```

### Board Sync Issue

```
⚠ Board sync issue

Your Kova board hasn't synced in 6 hours.
Last successful sync: Today at 9:14 AM

This may mean your board is down or the license key
needs to be re-validated.

[Check Board Status →]
```

---

# 6. SEO Copy

## 6.1 Meta Title and Description Templates

### Job Pages

**Title template:**
`{Job Title} at {Company Name} | Kova`

**Examples:**
- `Senior Backend Engineer at Acme Inc | Kova`
- `Product Designer at Foo Corp | Kova`

**Description template:**
`{Company Name} is hiring a {Job Title}. {Salary range if available}. {Location/Remote}. {1-sentence summary from job description}. Apply on Kova.`

**Examples:**
- `Acme Inc is hiring a Senior Backend Engineer. $150k-$200k. Remote. Build scalable distributed systems with Go and Python. Apply on Kova.`
- `Foo Corp is hiring a Product Designer. $130k-$170k. New York, NY. Shape the user experience for a fast-growing fintech platform. Apply on Kova.`

### Company Pages

**Title template:**
`{Company Name} Careers & Open Roles | Kova`

**Examples:**
- `Acme Inc Careers & Open Roles | Kova`
- `Foo Corp Careers & Open Roles | Kova`

**Description template:**
`See open roles at {Company Name}. {Stage} startup. {Industry}. {Employee count} employees. {Open role count} open positions. Browse and apply on Kova.`

**Examples:**
- `See open roles at Acme Inc. Series A startup. AI & ML. 45 employees. 6 open positions. Browse and apply on Kova.`

### Search / Category Landing Pages

**Title template:**
`{Category} Jobs at Startups | Kova`

**Examples:**
- `Remote Engineering Jobs at Startups | Kova`
- `Startup Jobs in NYC | Kova`
- `Backend Engineer Jobs at Startups | Kova`
- `Series A Startup Jobs | Kova`
- `Jobs at YC Startups | Kova`

**Description template:**
`Browse {count}+ {category} jobs at startups. {Filter details}. AI-matched to your profile. Apply in one click on Kova.`

**Examples:**
- `Browse 2,400+ remote engineering jobs at startups. From seed to Series C. AI-matched to your profile. Apply in one click on Kova.`
- `Browse 800+ startup jobs in NYC. Engineering, product, design, and ops roles. AI-matched to your profile. Apply in one click on Kova.`

### Homepage

**Title:**
`Kova -- Find Your Next Role at a Startup That Matters`

**Description:**
`Search {job_count}+ jobs at {company_count}+ startups. AI-powered matching. One-click apply. Free. Open-source. Kova is the job platform built for people, not paperwork.`

## 6.2 Homepage H1/H2

**H1:**
Find your next role at a startup that matters.

**H2:**
{job_count} jobs from {company_count} startups. AI-matched to you.

**Subtext below search bar:**
Search roles, companies, or skills

**Trending tags row:**
Trending: AI -- Fintech -- Climate -- Developer Tools -- Remote

**Footer stat line:**
{job_count} jobs from {company_count} startups, updated every hour.

## 6.3 Open Graph Descriptions

### Homepage OG

**og:title:** Kova -- Jobs at Startups That Matter
**og:description:** Search {job_count}+ startup jobs. AI matching. One-click apply. Free and open-source.
**og:image:** Kova branded card with logo, tagline, and stat badges

### Job Page OG

**og:title:** {Job Title} at {Company Name}
**og:description:** {Salary range}. {Location/Remote}. {1-line summary}. Apply on Kova.
**og:image:** Dynamic card with company logo, job title, salary, location, and match score placeholder

### Company Page OG

**og:title:** {Company Name} is hiring on Kova
**og:description:** {Open role count} open roles. {Industry}. {Stage}. Browse and apply.
**og:image:** Dynamic card with company logo, name, open role count, and stage badge

### Share Card (When Someone Shares a Job Link)

**twitter:card:** summary_large_image
**twitter:title:** {Company Name} is hiring a {Job Title}
**twitter:description:** {Salary range} | {Location/Remote}. Apply on Kova.

---

# 7. Legal Copy

All legal copy below is written in plain language. These are summaries and consent prompts shown in the product UI. Full legal documents (Terms of Service, Privacy Policy) are maintained separately by legal counsel. These plain-language versions make legal concepts understandable.

## 7.1 Cookie Consent

Kova uses minimal cookies (session and security tokens only). No third-party trackers. The consent banner appears only if optional cookies (e.g., "remember me") are used.

**Banner text:**

> Kova uses essential cookies to keep you signed in and keep the site secure. We don't use third-party trackers or sell your data. [Learn more](/privacy)

**If optional cookies are needed:**

> Kova uses cookies to keep you signed in and remember your preferences. We don't use third-party trackers or advertising cookies. You can change this anytime in Settings.
>
> [Accept all] &nbsp; [Essential only]

## 7.2 Data Consent (GDPR)

**Shown during candidate sign-up, before account creation:**

> **How we use your data**
>
> When you create a Kova account, we store your profile, resume, and application history to match you with jobs and let you apply. Here's what to know:
>
> - **Companies see your profile only when you apply to their jobs.** Your profile is not browsable by companies.
> - **We use AI to match you to jobs** based on your skills, experience, and preferences.
> - **We never sell your data.** Not to recruiters. Not to advertisers. Not to anyone.
> - **You can export or delete your data anytime** from Settings > Privacy.
> - **Inactive accounts are deleted after 12 months.** We'll email you a warning at 11 months.
>
> By creating an account, you consent to Kova processing your data as described above and in our [Privacy Policy](/privacy).
>
> [Create account]

**Data export request (Settings > Privacy):**

> **Download your data**
>
> Get a copy of everything Kova has about you: your profile, resume, applications, matches, and messages. We'll email you a download link within 24 hours.
>
> [Request my data]

**Account deletion (Settings > Privacy):**

> **Delete your account**
>
> This permanently deletes your profile, resume, applications, matches, messages, and notifications. Anonymized analytics data (no personal info) may be retained.
>
> This can't be undone. You can export your data first.
>
> [Export my data first] &nbsp; [Delete my account]

## 7.3 Terms of Service -- Plain Language Summary

**Shown on the Terms of Service page above the full legal text, and linked from sign-up:**

> ### Terms of Service -- the short version
>
> This is a human-readable summary. The [full terms](/terms/full) are the legally binding version.
>
> **What Kova is**
> Kova is a job marketplace that connects candidates with startups. We also offer a free, open-source job board that companies can deploy on their own infrastructure.
>
> **Your account**
> You need an account to apply to jobs or post listings. Keep your login secure. One person per account. You're responsible for what happens under your account.
>
> **For candidates**
> - Your profile and resume are yours. You can export or delete them anytime.
> - We show your info to companies only when you apply to their jobs.
> - We use AI to match you to roles. Match scores are estimates, not guarantees.
> - Don't submit false information, spam applications, or scrape other people's data.
>
> **For companies**
> - Jobs you post must be real, current openings at your company.
> - Candidate data you receive through Kova is for hiring purposes only. Don't sell it, share it outside your hiring team, or use it for marketing.
> - The open-source job board is licensed under BSL 1.1. You can self-host it for free. You can't use it to build a competing job board service.
> - The "Powered by Kova" badge is required on free deployments.
>
> **Content and conduct**
> - Don't post discriminatory, fraudulent, or misleading job listings.
> - Don't use Kova to harass, spam, or deceive anyone.
> - We can remove content or accounts that violate these terms.
>
> **Our responsibilities**
> - We'll do our best to keep the platform running and your data secure.
> - We use industry-standard security practices.
> - We're not responsible for hiring decisions made by companies or outcomes of applications.
>
> **Changes**
> - We may update these terms. We'll notify you by email at least 30 days before significant changes take effect.
>
> [Read the full Terms of Service](/terms/full)

## 7.4 Privacy Policy -- Plain Language Summary

**Shown on the Privacy Policy page above the full legal text:**

> ### Privacy Policy -- the short version
>
> This is a human-readable summary. The [full privacy policy](/privacy/full) is the legally binding version.
>
> **What we collect**
>
> | Data | Why | Who sees it |
> |------|-----|------------|
> | Email, name | Account and communication | Just us and companies you apply to |
> | Resume, skills, experience | Profile and AI matching | Companies you apply to |
> | Job preferences (salary, location, role type) | Finding you the right matches | Just us -- never shared with companies |
> | Application history | Your tracker and our analytics | Each company sees only their own applications |
> | Messages | Communication between you and companies | You and the company in the conversation |
> | Search queries, clicks | Improving search quality | Anonymized internally -- never shared |
>
> **What we don't do**
> - We don't sell your data. Ever.
> - We don't use third-party ad trackers (no Google Analytics, no Facebook Pixel).
> - We don't let companies browse candidate profiles. They only see you if you apply.
> - We don't share your salary preferences with companies.
> - We don't share which other companies you've applied to.
>
> **Your rights**
> - **See your data:** Download everything we have on you (Settings > Privacy > Download my data).
> - **Fix your data:** Edit your profile anytime. Contact us for anything else.
> - **Delete your data:** Delete your account and all associated data (Settings > Privacy > Delete my account). Completed within 72 hours.
> - **Take your data elsewhere:** Export in standard JSON format.
> - **Withdraw consent:** Delete your account. We stop processing immediately.
>
> **How long we keep data**
> - Active accounts: as long as the account exists.
> - Inactive accounts (no login for 12 months): deleted after a warning email.
> - Applications: anonymized after 24 months.
> - Resumes: deleted when account is deleted or 24 months after last update.
>
> **Security**
> - Data encrypted in transit (TLS) and at rest.
> - Passwords hashed with bcrypt.
> - Sessions use signed tokens with automatic expiry.
> - We use role-based access controls internally.
> - If there's ever a data breach, we'll notify you within 72 hours.
>
> **Cookies**
> - We use essential cookies only (session token, CSRF protection).
> - No third-party tracking cookies.
> - Analytics are privacy-first (Plausible or self-hosted), requiring no cookies.
>
> **Contact**
> Questions? Email privacy@kova.sh.
>
> [Read the full Privacy Policy](/privacy/full)
