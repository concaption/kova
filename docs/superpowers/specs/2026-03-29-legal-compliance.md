# Kova -- Legal & Compliance Considerations

## Document Version: 1.0 | Date: 2026-03-29

**Disclaimer**: This document is a practical engineering and business guide, not legal advice. Every section should be reviewed by qualified legal counsel before launch. Do not treat this as a substitute for a licensed attorney's guidance.

---

# Table of Contents

1. [Scraping Legality](#1-scraping-legality)
2. [Cold Email Compliance](#2-cold-email-compliance)
3. [Candidate Data / PII Compliance](#3-candidate-data--pii-compliance)
4. [Employment Law Considerations](#4-employment-law-considerations)
5. [Terms of Service Framework](#5-terms-of-service-framework)
6. [Privacy Policy Framework](#6-privacy-policy-framework)
7. [Open Source License Compliance](#7-open-source-license-compliance)
8. [AI-Specific Regulations](#8-ai-specific-regulations)
9. [Risk Matrix](#9-risk-matrix)

---

# 1. Scraping Legality

Kova's growth engine depends on scraping public job listings and company information from third-party websites. This is the highest-risk legal area for the business and requires careful design.

## 1.1 Legal Landscape Overview

Web scraping of publicly available data sits in a legal gray zone. The law varies by jurisdiction and is evolving rapidly. The core tension: data published on the open web is accessible to anyone, but website operators argue their terms of service restrict automated access.

**Key legal frameworks at play:**

| Framework | Jurisdiction | Relevance |
|-----------|-------------|-----------|
| Computer Fraud and Abuse Act (CFAA) | US (federal) | Criminalizes "unauthorized access" to computer systems |
| California Comprehensive Computer Data Access and Fraud Act | US (California) | State-level analog to CFAA |
| Copyright Act | US (federal) | Protects original expression in job descriptions |
| GDPR | EU/EEA | Restricts processing of personal data scraped from public sources |
| Data Protection Act 2018 | UK | UK analog to GDPR |
| Privacy Act 1988 | Australia | Restricts collection of personal information |
| Unfair competition / tortious interference | US (state) | Companies may claim scraping causes business harm |

## 1.2 hiQ Labs v. LinkedIn -- The Key Precedent

The Ninth Circuit's decision in *hiQ Labs, Inc. v. LinkedIn Corp.* (2022) is the most relevant US precedent for Kova's scraping activities.

**What happened**: hiQ scraped public LinkedIn profiles for workforce analytics. LinkedIn sent a cease-and-desist and blocked hiQ's scrapers. hiQ sued for injunctive relief.

**What the court held**:

- Scraping publicly accessible data likely does **not** violate the CFAA because the CFAA's "without authorization" language applies to circumventing access barriers (like passwords), not to accessing data that anyone with a browser can see.
- LinkedIn could not use the CFAA to prevent scraping of data it had made publicly available.
- The court granted hiQ a preliminary injunction requiring LinkedIn to remove its technical blocks.

**What this means for Kova**:

- Scraping **public** job listings (no login required) has strong legal footing under the CFAA.
- Scraping data behind a login wall (LinkedIn's authenticated pages, private company dashboards) is a different legal question and carries substantially more risk.
- This precedent is binding only in the Ninth Circuit. Other circuits may rule differently.
- The Supreme Court's 2021 decision in *Van Buren v. United States* narrowed the CFAA's scope, reinforcing that the statute covers gate-based access restrictions, not use-based restrictions. This supports hiQ's reasoning.

**Limitations of the precedent**:

- hiQ was decided on CFAA grounds. It does not immunize against contract claims (ToS violations), state unfair competition claims, or copyright claims.
- The case settled in 2022 before a final judgment on the merits. It is persuasive but not dispositive.

## 1.3 CFAA Risk Analysis

The CFAA (18 U.S.C. 1030) criminalizes accessing a "protected computer" "without authorization" or "exceeding authorized access."

**Low risk for Kova**: Scraping publicly accessible pages (no authentication, no paywall, no CAPTCHA circumvention). Under *Van Buren* and *hiQ*, accessing data available to any member of the public does not constitute "without authorization."

**Medium risk for Kova**: Scraping pages that require a free account to view (e.g., some AngelList/Wellfound job details). Creating an account means accepting ToS, which may prohibit scraping. Violating ToS alone is unlikely to trigger CFAA liability post-*Van Buren*, but it creates contract liability.

**High risk for Kova**: Circumventing technical access barriers (CAPTCHAs, IP blocks, rate-limit evasion via proxies at scale). If a site actively blocks our scraper and we bypass those blocks, the legal argument shifts -- we are no longer accessing "public" data but rather defeating access controls. This is the riskiest area.

**Product implementation -- CFAA mitigation**:

- Never scrape content behind authentication walls. If a login is required to see the data, do not scrape it.
- If a site actively blocks our scraper (403, IP ban, CAPTCHA), stop scraping that source. Do not escalate with proxy rotation or CAPTCHA-solving services against sites that have explicitly blocked us.
- Maintain a per-source configuration with a `blocked_by_site` flag. When set, immediately cease all scraping activity for that source.
- Log all scraping activity with timestamps, URLs, response codes, and user-agent strings to demonstrate good-faith compliance.

## 1.4 Terms of Service Violations vs. Legal Liability

Most websites Kova scrapes (LinkedIn, Indeed, Greenhouse) prohibit scraping in their Terms of Service. This creates a **contract law** risk separate from the CFAA.

**The legal question**: Can a website enforce its ToS against a scraper that never agreed to the ToS (i.e., never created an account, never clicked "I agree")?

**Current legal consensus**:

- **Browse-wrap ToS** (the "by using this site you agree" footer links): Generally unenforceable against scrapers. Courts have repeatedly held that passively browsing a website does not constitute acceptance of a browse-wrap agreement unless the user had actual or constructive notice of the terms. (*Specht v. Netscape*, *Nguyen v. Barnes & Noble*.)
- **Click-wrap ToS** (must click "I agree" before access): Enforceable. If Kova creates an account on a service and agrees to ToS that prohibit scraping, Kova is bound by those terms.
- **Practical reality**: Even with browse-wrap, a website could pursue a breach-of-contract claim. Defending such a claim costs money even if Kova ultimately prevails.

**Product implementation -- ToS mitigation**:

- Do not create accounts on third-party platforms for the purpose of scraping. Use only unauthenticated access.
- Maintain a legal review log of ToS for each scraping source. Categorize sources by risk level.
- For high-value sources with aggressive ToS (LinkedIn, Indeed), explore partnership/API access agreements instead of scraping. LinkedIn has a Marketing API and a Jobs API. Indeed has a publisher program.

## 1.5 robots.txt -- Legal Weight vs. Ethical Obligation

`robots.txt` is a voluntary protocol (RFC 9309, adopted 2022). It tells crawlers which paths a website operator prefers not to be accessed.

**Legal weight**: In most jurisdictions, `robots.txt` is not legally binding. Ignoring it does not, by itself, create liability. However:

- Courts may consider robots.txt compliance when evaluating a scraper's good faith.
- Ignoring robots.txt after being notified that a site does not want to be scraped strengthens a plaintiff's case in any subsequent legal action.
- The *hiQ* court noted that LinkedIn had previously allowed scraping (its robots.txt permitted public profiles). This cut against LinkedIn's claim that hiQ's access was "unauthorized."

**Product implementation -- robots.txt compliance**:

- Parse and respect `robots.txt` for every domain we scrape. The scraper architecture already specifies this (Section 5.4 of the product spec).
- Cache `robots.txt` per domain. Refresh every 24 hours.
- If `robots.txt` disallows the paths we need (e.g., `/jobs/`), do not scrape those paths. Move the source to the "needs partnership" category.
- Log all robots.txt checks alongside scraping activity.

## 1.6 Risk Mitigation: What We Scrape, How We Scrape

### What to scrape (safe tier)

| Source | Risk Level | Rationale |
|--------|-----------|-----------|
| **Company career pages** (e.g., `acme.com/careers`) | Low | Public pages. No ToS typically prohibit indexing. Same as Google indexing them. |
| **Greenhouse/Lever/Ashby public board APIs** | Low | These have public JSON endpoints specifically designed for external consumption (e.g., `boards.greenhouse.io/{company}/jobs`). They are APIs, not scraping. |
| **Crunchbase public profiles** | Low-Medium | Public pages. Crunchbase does have ToS restrictions but also has a paid API. Use the API where possible. |
| **Y Combinator directory** | Low | Public pages. YC does not actively block scrapers. |
| **GitHub READMEs / "we're hiring" signals** | Low | Public repositories. GitHub's ToS allow automated access within rate limits. GitHub has a public API. |
| **RSS feeds (TechCrunch, etc.)** | Very Low | RSS is designed for automated consumption. |

### What to scrape with caution (medium tier)

| Source | Risk Level | Rationale |
|--------|-----------|-----------|
| **AngelList/Wellfound** | Medium | ToS prohibit scraping. Some data requires authentication. Explore API partnership. |
| **Product Hunt** | Medium | ToS prohibit scraping, but Product Hunt has a public GraphQL API. Use the API. |
| **X (Twitter)** | Medium-High | Aggressive anti-scraping enforcement post-2023. API access is expensive. ToS strictly prohibit scraping. |

### What to avoid scraping (high tier)

| Source | Risk Level | Rationale |
|--------|-----------|-----------|
| **LinkedIn (authenticated pages)** | High | Actively litigates against scrapers. Aggressive technical countermeasures. ToS strictly prohibit it. The *hiQ* precedent helps for public pages only, but LinkedIn has made most job detail pages require authentication. |
| **Indeed** | High | Actively blocks scrapers. Has filed lawsuits against competitors scraping their listings. Pursue their Publisher Partner Program instead. |
| **Glassdoor** | High | Authentication required for most content. Aggressive anti-scraping measures. |

### How to scrape (engineering practices)

| Practice | Implementation |
|----------|---------------|
| **Identification** | Set User-Agent to `KovaBot/1.0 (+https://kova.sh/bot)`. Include a link to a page explaining what KovaBot is, what it scrapes, and how to opt out. |
| **Rate limiting** | Maximum 1 request per second per domain (already specified in product spec). For smaller sites, reduce to 1 request per 5 seconds. |
| **robots.txt compliance** | Parse and obey. No exceptions. |
| **Opt-out mechanism** | Publish an opt-out page at `kova.sh/bot`. Accept opt-out requests via email at `bot@kova.sh`. Process opt-outs within 24 hours. Add opted-out domains to a blocklist. |
| **No authentication circumvention** | Never log in to a third-party site with a fake or real account to scrape data. |
| **No CAPTCHA solving** | If a CAPTCHA is presented, stop. Mark the source as blocked. |
| **No aggressive proxy rotation** | Use proxies for geographic distribution and reliability, not for evading blocks. If a site blocks our IP, do not rotate to circumvent the block. |
| **Caching** | Use ETags and Last-Modified headers. Do not re-scrape unchanged pages. |
| **Data minimization** | Scrape only what we need: job title, description, salary, location, company info. Do not bulk-download entire websites. |
| **Store source URLs** | Always store the original source URL for attribution and removal requests. |

## 1.7 Country-Specific Considerations

### European Union (GDPR)

Scraping personal data (names, email addresses of founders) from public sources triggers GDPR obligations even if the data is publicly available.

**Kova's GDPR obligations for scraped personal data**:

- **Lawful basis**: Legitimate interest (Article 6(1)(f)). Kova must conduct a Legitimate Interest Assessment (LIA) documenting: (a) the legitimate interest pursued (building a job marketplace to connect companies with candidates), (b) necessity (scraping public business contact info is necessary to identify and contact companies), (c) balancing test (the interest does not override the data subject's rights because the data is already public and the processing is B2B commercial contact).
- **Transparency**: Under Article 14, when collecting personal data not obtained directly from the data subject, Kova must provide a privacy notice within one month of collection, or at the time of first communication (whichever is sooner). Implement: when we first email a founder, our email includes a link to our privacy policy and a clear statement about where we obtained their information.
- **Right to object**: Data subjects can object to processing based on legitimate interest (Article 21). If a founder says "stop processing my data," we must comply immediately unless we can demonstrate compelling legitimate grounds. Implement: honor all objections immediately. Add the individual to a suppression list.
- **Data minimization**: Scrape only business contact information (name, title, business email, LinkedIn URL). Do not scrape personal details (home address, personal phone, personal social media).

**EU Database Directive (Directive 96/9/EC)**: The EU grants *sui generis* database rights to database creators. Scraping a "substantial part" of a database protected by this directive may infringe the database right. This is particularly relevant for Crunchbase and similar aggregators that invest heavily in data compilation. Mitigation: scrape individual pages as needed, not bulk-download entire databases.

### United Kingdom

Post-Brexit, the UK has its own data protection regime (UK GDPR + Data Protection Act 2018). The requirements are substantially similar to EU GDPR. Key differences:

- The UK Information Commissioner's Office (ICO) is the supervisory authority.
- Cross-border data transfers from the UK require adequacy decisions or appropriate safeguards (Standard Contractual Clauses).
- The UK does not have an equivalent of the EU Database Directive (the UK retained it via the Copyright and Rights in Databases Regulations 1997).

**Implementation**: Apply the same GDPR-standard practices to UK data subjects. Maintain a UK-specific privacy notice if needed.

### Australia

The Privacy Act 1988 (Australia) governs the collection, use, and disclosure of personal information. The Australian Privacy Principles (APPs) apply.

- **APP 3 (Collection)**: Kova may collect personal information only by lawful and fair means, and must not collect information that is unreasonably intrusive. Scraping publicly available business contact information is generally permissible, but Kova must have a clear purpose for the collection.
- **APP 5 (Notification)**: At or before the time of collection (or as soon as practicable after), Kova must notify the individual of matters including the identity of the collecting entity, the purposes of collection, and the entities to which the information may be disclosed.
- **APP 7 (Direct marketing)**: Individuals must be able to opt out of direct marketing. Every outreach email to Australian recipients must include an unsubscribe mechanism.

**Implementation**: Include Australian recipients in the same opt-out and notification workflows as EU/UK data subjects.

## 1.8 Copyright Considerations

Job descriptions may be protected by copyright as original creative works. Scraping and republishing them in full could constitute copyright infringement.

**Mitigation**:

- For scraped jobs, display a summary/excerpt on the Kova platform with a "View full listing" link to the original source.
- For connected-board jobs (where the company has opted in), the company grants Kova a license to display the full description through our Terms of Service.
- When a company claims their profile and connects their board, migrate from scraped data to company-provided data.
- For scraped job descriptions, AI-generated summaries of key requirements (skills, salary, location) are less likely to infringe than verbatim reproduction of the full text. Facts (salary ranges, required skills, location) are not copyrightable. Expression (how the job description is written) is.

## 1.9 Recommendations Summary

| Category | Action | Priority |
|----------|--------|----------|
| **Safe to scrape now** | Company career pages, Greenhouse/Lever/Ashby public APIs, YC directory, GitHub, RSS feeds | Launch |
| **Scrape with caution** | Crunchbase (prefer API), AngelList (prefer API), Product Hunt (use their API) | Launch with monitoring |
| **Pursue partnerships instead** | LinkedIn (Jobs API or Marketing API), Indeed (Publisher Program) | Pre-launch outreach |
| **Do not scrape** | LinkedIn authenticated pages, Indeed directly, Glassdoor | Never |
| **Legal counsel review** | Engage attorney experienced in CFAA/web scraping to review our scraping practices and sources | Before launch |
| **robots.txt compliance** | Already in product spec. Verify implementation before go-live. | Before launch |
| **Opt-out mechanism** | Build and publish `kova.sh/bot` page with opt-out instructions | Before launch |
| **Article 14 notices** | Draft GDPR-compliant notice for scraped personal data. Include in first outreach email. | Before launch |

---

# 2. Cold Email Compliance

Kova's outreach automation sends cold emails to startup founders and hiring leads to convert them into board deployers. This section covers the legal requirements for this activity in each major jurisdiction.

## 2.1 CAN-SPAM Act (United States)

The CAN-SPAM Act (15 U.S.C. 7701-7713) governs commercial email messages sent to US recipients. It applies to any email whose primary purpose is commercial (advertising or promoting a product or service).

**Kova's outreach emails are clearly commercial**: We are promoting the Kova platform to founders. CAN-SPAM applies.

**Requirements and implementation**:

| CAN-SPAM Requirement | How Kova Must Comply | Product Implementation |
|---------------------|---------------------|----------------------|
| **No false or misleading header information** | The "From," "To," and "Reply-To" fields must accurately identify the sender. | Send from a real domain (e.g., `outreach@kova.sh`). Use real sender names (e.g., "Usama from Kova"). Reply-To must go to a monitored inbox. |
| **No deceptive subject lines** | Subject line must not mislead the recipient about the content. | Subject lines like "Congrats on the raise, {name}" are acceptable -- they relate to the content. Do not use misleading subjects like "Re: your application" or "Important account notice." |
| **Identify the message as an ad** | The law requires some disclosure that the message is a commercial solicitation. | Include a small footer: "This is a commercial message from Kova." The law does not require specific language or placement, just that a reasonable person would understand it is promotional. |
| **Provide a physical postal address** | Every commercial email must include the sender's valid physical mailing address. | Include Kova's registered business address in the email footer. A PO Box or registered commercial mail receiving agency address is acceptable. |
| **Provide an opt-out mechanism** | Every email must include a clear way to opt out of future messages. | Include an "Unsubscribe" link in every email footer. The link must work for at least 30 days after sending. |
| **Honor opt-outs within 10 business days** | Once someone opts out, stop sending within 10 business days. | Implement: process unsubscribes within 24 hours (far exceeding the legal requirement). Add to suppression list immediately. The product spec already requires 24-hour honor. |
| **No requirement for prior consent** | CAN-SPAM does **not** require opt-in consent before sending. You can send unsolicited commercial email as long as you follow the rules. | Kova can legally cold-email US founders without prior consent, provided all other requirements are met. |

**Penalties**: Up to $51,744 per non-compliant email (adjusted for inflation). These are per-email penalties. At scale, violations can be catastrophic.

**Product implementation checklist**:

- [ ] Every outreach email template includes: physical address, unsubscribe link, sender identification, commercial message disclosure
- [ ] Unsubscribe link directs to a one-click unsubscribe page (no login required, no "tell us why" gate)
- [ ] Unsubscribe processing runs every hour, suppression applied within 24 hours
- [ ] All email templates reviewed by legal counsel before launch
- [ ] A/B test subject lines reviewed to ensure none are deceptive

## 2.2 GDPR (European Union)

GDPR applies when sending emails to data subjects in the EU/EEA, regardless of where Kova is located.

**Lawful basis for B2B cold email under GDPR**:

GDPR does not have a blanket prohibition on cold B2B email. The key question is the lawful basis for processing the recipient's personal data (their name and email address).

- **Consent (Article 6(1)(a))**: Not practical for cold outreach -- we do not have prior consent.
- **Legitimate interest (Article 6(1)(f))**: The most viable basis. Kova must conduct a Legitimate Interest Assessment (LIA).

**Legitimate Interest Assessment for outreach emails**:

| Element | Assessment |
|---------|-----------|
| **Purpose** | Inform startup founders about a free tool (Kova job board) that is directly relevant to their business activity (hiring). |
| **Necessity** | Email is the least intrusive effective channel to reach founders of newly funded startups. There is no centralized opt-in directory for this purpose. |
| **Balancing test** | The data processed is minimal (name, business email, company name). The emails are relevant to the recipient's professional role. The emails are infrequent (max 4 per sequence over 14 days). An easy opt-out is provided. The recipient's rights are not overridden because: (a) data is already public, (b) processing is B2B and professional in nature, (c) the product offered is free and relevant. |
| **Conclusion** | Legitimate interest is a viable lawful basis, provided the LIA is documented and opt-out is immediate. |

**Additional GDPR requirements for email outreach**:

| Requirement | Implementation |
|------------|---------------|
| **Article 13/14 transparency** | First email must include or link to a privacy notice explaining: what data we have, where we got it, why we are emailing, their rights (access, deletion, objection), and our contact details. |
| **Right to object (Article 21)** | Must be honored immediately. An unsubscribe counts as an objection. Add to suppression list. |
| **Data minimization** | Collect and store only what is needed: name, business email, company, role. Do not store personal phone numbers or home addresses. |
| **Record of processing activities** | Maintain a record under Article 30 documenting the outreach processing activity, its lawful basis, data categories, recipients, retention periods, and safeguards. |
| **Data retention** | Delete outreach contact data 24 months after last interaction (already in product spec). For individuals who opt out, move to suppression list (retain only the email hash to prevent re-contact). |

**The ePrivacy Directive (Directive 2002/58/EC) -- the more restrictive layer**:

The ePrivacy Directive layers on top of GDPR for electronic communications. Article 13 generally requires prior consent for unsolicited commercial email. However, most EU member states implement a **B2B exemption** that allows unsolicited email to business contacts (not consumers) under certain conditions:

| Country | B2B Cold Email Permitted? | Conditions |
|---------|--------------------------|-----------|
| **Germany** | Restrictive | Generally requires prior consent even for B2B. Legitimate interest arguments are weak. Cold email to German recipients is high-risk. |
| **France** | Yes, with conditions | B2B cold email is permitted if the message is relevant to the recipient's professional function. Must include opt-out. |
| **Netherlands** | Yes, with conditions | Similar to France. B2B exemption applies. |
| **Ireland** | Restrictive | Similar to Germany. Prior consent generally required. |
| **Italy** | Restrictive | Requires consent for email marketing, including B2B. |

**Product implementation for EU compliance**:

- [ ] Maintain a country-level compliance matrix in the outreach system
- [ ] For restrictive countries (Germany, Ireland, Italy): do not include in cold outreach sequences unless explicit consent has been obtained through another channel (e.g., they signed up for a newsletter, attended an event)
- [ ] For permissive countries (France, Netherlands): proceed with legitimate interest basis, include full privacy notice in first email
- [ ] Document the LIA and make it available for regulatory inquiries
- [ ] Privacy notice link in every email: "Why am I receiving this? [link]"
- [ ] One-click unsubscribe in every email (no login, no friction)

## 2.3 CASL (Canada)

Canada's Anti-Spam Legislation (CASL) is one of the strictest anti-spam laws globally. It requires **consent before sending** commercial electronic messages (CEMs) to Canadian recipients.

**Consent types under CASL**:

| Type | Definition | Relevance to Kova |
|------|-----------|-------------------|
| **Express consent** | The recipient explicitly agreed to receive messages (opt-in). | Kova does not have this for cold outreach targets. |
| **Implied consent** | Consent is implied from an existing business relationship, a published business email address, or a public role/function. | This is Kova's potential path forward for Canadian recipients. |

**Implied consent for Kova**:

CASL Section 10(9)(b) provides implied consent when an individual has **conspicuously published** their electronic address (e.g., on their company's website, LinkedIn profile, or public directory) **without a statement that they do not wish to receive unsolicited commercial messages**, AND the message is relevant to their business role or function.

**Conditions for relying on published-address implied consent**:

1. The email address must be conspicuously published (e.g., on the company's "Team" page or a public LinkedIn profile).
2. The address must not be accompanied by a "no unsolicited messages" statement.
3. The message must be relevant to the recipient's business, role, or functions.
4. The message must identify the sender and include an unsubscribe mechanism.

**Product implementation for CASL compliance**:

- [ ] For Canadian recipients, verify that the email address was obtained from a conspicuous public source. Store the source URL in the `founders` table.
- [ ] Include in every email to Canadian recipients: sender identification, physical address, unsubscribe mechanism, and a statement identifying the message as a CEM.
- [ ] Honor unsubscribes within 10 business days (CASL requirement). Kova already implements 24-hour processing.
- [ ] Do not email Canadian recipients whose addresses were obtained from sources where a "no unsolicited email" statement is present.
- [ ] Maintain records of implied consent basis for each Canadian contact for at least 3 years.

**Penalties**: Up to CAD $10 million per violation for organizations. CASL includes a private right of action. This is a serious law.

## 2.4 PECR (United Kingdom)

The Privacy and Electronic Communications Regulations 2003 (PECR) govern electronic marketing in the UK, operating alongside UK GDPR.

**Key rules for cold B2B email**:

- PECR Regulation 22 requires consent for unsolicited marketing emails to **individual subscribers** (natural persons).
- **Corporate subscribers** (email addresses like `info@company.com` or `hiring@company.com`) are exempt from the consent requirement under PECR. You can cold-email corporate addresses.
- **Named individuals at companies** (e.g., `sarah@company.com`): The ICO's guidance states that emails to named individuals at their corporate email addresses **do** require consent or a soft opt-in relationship. However, the ICO's enforcement practice has been lenient for B2B communications that are relevant to the recipient's professional role.

**Product implementation for UK compliance**:

- [ ] For UK recipients, prefer generic business addresses over personal named addresses where possible.
- [ ] Where emailing named individuals, ensure the message is directly relevant to their professional role (as a founder/hiring lead, receiving information about a free hiring tool meets this test).
- [ ] Include unsubscribe in every email. Honor immediately.
- [ ] Include Kova's identity and contact information.

## 2.5 Best Practices Across All Jurisdictions

| Practice | Implementation | Legal Basis |
|----------|---------------|-------------|
| **Business email only** | Never email personal addresses (gmail.com, yahoo.com, etc.). Only email company domain addresses. | Reduces risk under every regime. B2B exemptions require business context. |
| **Clear sender identity** | From: "Usama at Kova" `<usama@kova.sh>`. Not "A friend" or "Job Board." | CAN-SPAM, GDPR, CASL all require clear identification. |
| **Unsubscribe in every email** | One-click, no login required. Link must function for 30+ days. | Required by CAN-SPAM, GDPR, CASL, PECR. |
| **Physical address in footer** | Kova's registered business address. | CAN-SPAM requires it. Best practice everywhere. |
| **Relevance** | Only email people in hiring/leadership roles about a hiring tool. | Strengthens legitimate interest arguments. |
| **Frequency limits** | Max 4 emails per sequence over 14 days. No re-enrollment after sequence completes. | Demonstrates respect for recipient. Reduces complaint risk. |
| **Immediate opt-out processing** | Suppress within 24 hours. Maintain suppression list forever. | Exceeds all legal minimums. |
| **Source tracking** | Store where each email address was found (URL, date, context). | Required for CASL implied consent. Helpful for GDPR accountability. |
| **Clean list hygiene** | Verify emails before sending (Hunter.io/ZeroBounce). Remove hard bounces immediately. | Reduces spam complaints and improves deliverability. |

## 2.6 Risk Level Assessment for Kova's Outreach Sequences

| Sequence | Target | Jurisdiction Risk | Overall Risk |
|----------|--------|-------------------|-------------|
| **Sequence 1: New Startup** | Founders of recently funded companies | US: Low. EU (permissive countries): Low-Medium. EU (restrictive countries): High. Canada: Medium. UK: Low-Medium. | **Medium** -- exclude restrictive EU countries. |
| **Sequence 2: Growing Company** | Founders/hiring leads with many open roles | Same as above | **Medium** -- same treatment. |
| **Sequence 3: Weekly Digest** | Companies already on the platform | All jurisdictions: Very Low -- existing relationship / implied consent. | **Very Low** |

---

# 3. Candidate Data / PII Compliance

Kova collects, stores, and processes sensitive personal information from job seekers: names, emails, phone numbers, employment history, education, skills, resumes, and salary expectations. This is the most heavily regulated category of data Kova handles.

## 3.1 GDPR Compliance (EU/EEA)

### 3.1.1 Lawful Basis

For candidate data, the lawful basis is **consent** (Article 6(1)(a)). Unlike the outreach emails (where we can argue legitimate interest), candidates provide their data voluntarily when they create a profile on Kova. We must obtain clear, affirmative, specific consent.

**Implementation -- consent collection**:

- At signup, present a clear consent notice: "By creating a profile, you consent to Kova processing your personal data to match you with job opportunities, share your profile with employers you apply to, and send you job recommendations. You can withdraw consent at any time."
- The consent must be: (a) freely given (not bundled with ToS acceptance -- separate checkbox), (b) specific (state what processing the consent covers), (c) informed (link to full privacy policy), (d) unambiguous (affirmative action -- a checked checkbox that the user can uncheck, or a button click).
- Store the consent record: `data_consent_at` timestamp (already in the database schema), consent version, consent text, IP address, and user agent at the time of consent.
- If we change how we process data, obtain fresh consent for the new processing purposes.

### 3.1.2 Data Processing Records (Article 30)

Kova must maintain a Record of Processing Activities (ROPA). This is an internal document, not published, but must be produced on request by a supervisory authority.

**Kova's ROPA entries for candidate data**:

| Field | Value |
|-------|-------|
| **Controller** | Kova [legal entity name] |
| **Purpose** | Job matching, application processing, employer communication, job recommendations |
| **Categories of data subjects** | Job seekers / candidates |
| **Categories of personal data** | Name, email, phone, location, timezone, employment history, education, skills, resume, salary expectations, application records, match scores |
| **Categories of recipients** | Employers (only for candidates who apply to their jobs), AI service provider (Anthropic -- for matching/parsing), email service provider (for notifications), hosting provider |
| **Transfers to third countries** | Data stored in US-based cloud infrastructure. Safeguards: Standard Contractual Clauses (SCCs) with each processor. |
| **Retention periods** | Active profiles: indefinite while account active. Inactive profiles: 12 months. Applications: 24 months. Resumes: deleted on account deletion or 24 months after last update. |
| **Technical and organizational measures** | Encryption at rest and in transit, role-based access control, audit logging, regular security assessments |

### 3.1.3 DSAR Handling (Data Subject Access Requests)

Under Article 15, any candidate can request a copy of all personal data Kova holds about them. Kova must respond within 30 days.

**Product implementation**:

- Build a self-service "Download my data" feature in Settings (already specified in Section 17.1 of product spec as completing within 24 hours).
- The export must include: profile data, resume, all applications and their statuses, match scores, messages with employers, activity log entries visible to the candidate, consent records, and notification preferences.
- Export format: JSON (machine-readable, for portability) and CSV (human-readable).
- Verify the requester's identity before fulfilling the request (the fact that they are logged in to their account is sufficient for self-service).
- For requests received by email (not self-service), verify identity before responding. Require the request to come from the email address on the account.
- Log all DSARs in the audit log.
- If Kova cannot fulfill a request within 30 days (complex case), notify the data subject within 30 days and explain the delay. Maximum extension: 2 additional months.

### 3.1.4 Right to Deletion (Right to Erasure, Article 17)

Candidates can request deletion of all their personal data. Kova must comply unless there is a legal obligation to retain the data.

**Product implementation**:

- Self-service "Delete my account" in Settings (already specified in product spec as completing within 72 hours).
- Deletion scope:
  - **Deleted**: Profile, resume (hard delete from S3/R2), applications, match scores, messages, activity log entries, notification preferences, candidate skills, candidate education, candidate experiences, saved jobs, notification history.
  - **Anonymized (not deleted)**: Aggregate analytics (e.g., "1 candidate applied to this job" -- the count remains, the candidate identity is removed). Application stage conversion statistics. This is permissible because anonymized data is no longer personal data under GDPR.
  - **Retained**: Suppression record (email hash only, to prevent re-contact if they also opted out of outreach). Audit log entries for the deletion itself (legal basis: legitimate interest in maintaining compliance records).
- Notify all data processors (Anthropic, email providers, hosting providers) to delete any copies of the candidate's data they hold.
- If the candidate applied to companies and those companies downloaded or exported the candidate's data, Kova cannot force the company to delete it. However, Kova will: (a) delete the data from Kova's systems, (b) notify the company that the candidate has requested deletion, and (c) recommend the company delete the data from their systems. Document this limitation in the privacy policy.

### 3.1.5 Data Portability (Article 20)

Candidates have the right to receive their data in a structured, commonly used, machine-readable format, and to transmit it to another controller.

**Product implementation**:

- The "Download my data" export (JSON format) satisfies this requirement.
- Include all data the candidate provided (profile, resume, preferences) and all data generated through automated processing (match scores, AI-extracted skills).
- The export should be downloadable as a ZIP file containing structured JSON files.

### 3.1.6 Privacy by Design (Article 25)

GDPR requires data protection to be built into systems from the start, not bolted on after.

**How Kova implements privacy by design**:

| Principle | Implementation |
|-----------|---------------|
| **Data minimization** | Only collect fields necessary for matching. No unnecessary demographic data. No social security numbers. No date of birth (unless required for employment verification in a later product phase). |
| **Purpose limitation** | Candidate data is used only for job matching and application processing. It is never used for advertising. It is never sold. |
| **Pseudonymization** | Where possible, use candidate_id (UUID) rather than name/email in internal processing. Match computation uses IDs, not PII. |
| **Access control** | Companies see candidate data only after the candidate applies to their job. Companies never see: other applications, salary expectations (unless candidate opts in), match scores for other companies. |
| **Encryption** | All data encrypted at rest (database-level encryption). All data encrypted in transit (TLS 1.3). Resume files encrypted in object storage. |
| **Audit logging** | Every access to candidate data is logged. Every stage change, profile view, and data export is recorded. |
| **Retention limits** | Automated data lifecycle: inactive profiles deleted after 12 months. Applications anonymized after 24 months. Resumes hard-deleted on account deletion. |

### 3.1.7 Data Protection Officer (DPO)

Under Article 37, a DPO is mandatory when the controller's core activities involve "regular and systematic monitoring of data subjects on a large scale" or "processing on a large scale of special categories of data."

**When Kova needs a DPO**:

- At launch (small scale): A DPO is not legally required, but designating a privacy lead is a best practice.
- At scale (processing data for tens of thousands of candidates): A DPO becomes advisable and potentially mandatory, particularly if Kova operates in the EU. "Regular and systematic monitoring" could include AI-based profiling and matching of candidates.
- If Kova establishes a legal entity in the EU or has significant EU operations: mandatory.

**Product implementation**:

- Pre-launch: Designate an internal privacy lead responsible for GDPR compliance. Document this in the ROPA.
- At 10,000+ EU candidates: Formally appoint a DPO (internal or external). Publish the DPO's contact information in the privacy policy and register with the relevant supervisory authority.

### 3.1.8 Cross-Border Data Transfers

If Kova stores data on US-based infrastructure (likely, given Railway/Vercel/AWS), transferring EU personal data to the US requires safeguards.

**Options**:

| Mechanism | Status | Recommendation |
|-----------|--------|---------------|
| **EU-US Data Privacy Framework (DPF)** | Active since July 2023. Provides adequacy for self-certified US companies. | If Kova's US entity self-certifies under the DPF, transfers are lawful. This is the simplest path. |
| **Standard Contractual Clauses (SCCs)** | Valid. Required if DPF does not apply or as a fallback. | Execute SCCs with every data processor (hosting provider, AI provider, email provider). |
| **Binding Corporate Rules (BCRs)** | Complex, expensive, for multinational corporations. | Not relevant for Kova at current stage. |

**Product implementation**:

- Self-certify under the EU-US Data Privacy Framework. This requires: (a) a US legal entity, (b) committing to the DPF principles, (c) maintaining a complaint-handling mechanism, (d) annual re-certification.
- As a fallback, execute SCCs with all data processors.
- Document all data transfers and safeguards in the ROPA.
- If Kova establishes EU-based infrastructure (e.g., EU-region database), this simplifies compliance by keeping EU data in the EU.

## 3.2 CCPA/CPRA (California)

The California Consumer Privacy Act (CCPA), as amended by the California Privacy Rights Act (CPRA), applies to businesses that meet any of the following thresholds:

- Annual gross revenue over $25 million, OR
- Buy, sell, or share personal information of 100,000+ California consumers/households/devices, OR
- Derive 50%+ of revenue from selling/sharing personal information.

**When CCPA applies to Kova**: Likely once Kova reaches scale (100,000+ users with California residents in the mix, or $25M+ revenue). Given that Kova's target is US startups and tech workers, a significant portion of users will be Californians.

**Candidate rights under CCPA/CPRA**:

| Right | Kova's Implementation |
|-------|----------------------|
| **Right to know** | Candidates can request: what categories of personal information Kova collects, the sources, the business purpose, the categories of third parties with whom it is shared, and the specific pieces of personal information collected. Implement via the "Download my data" feature. |
| **Right to delete** | Same as GDPR deletion right. Implement via "Delete my account." Kova must also direct service providers to delete the data. |
| **Right to correct** | Candidates can request correction of inaccurate personal information. Self-service profile editing covers most cases. Add a "Request correction" support flow for edge cases. |
| **Right to opt out of sale/sharing** | Kova does not sell personal information. However, "sharing" under CPRA includes providing data to third parties for cross-context behavioral advertising. Kova does not do this (no third-party trackers). If this ever changes, implement a "Do Not Sell or Share My Personal Information" link. |
| **Right to limit use of sensitive personal information** | CPRA defines sensitive PI to include Social Security numbers, precise geolocation, racial/ethnic origin, etc. Kova does not collect most sensitive PI categories. If Kova collects precise geolocation in the future, implement a limitation mechanism. |
| **Non-discrimination** | Kova cannot discriminate against candidates who exercise their privacy rights (e.g., cannot provide worse search results or matching). |

**Product implementation**:

- [ ] Add a "Privacy" section to candidate settings with: Download my data, Delete my account, Correct my information
- [ ] Add a "Do Not Sell or Share My Personal Information" link in the website footer (even if Kova does not sell data -- the link can lead to a page explaining that Kova does not sell data)
- [ ] Include a CCPA-specific section in the privacy policy
- [ ] Implement a mechanism to verify the identity of Californians making privacy requests (email verification is sufficient for account holders)
- [ ] Maintain records of all CCPA requests and responses for 24 months

**Privacy notice at collection (CCPA 1798.100(b))**:

At or before the point of collection, inform consumers of:
- The categories of personal information to be collected
- The purposes for which the information will be used
- Whether the information is sold or shared
- The retention period for each category

Implement: display this information on the signup page and link to the full privacy policy.

## 3.3 State-by-State Privacy Laws

Multiple US states have enacted comprehensive privacy laws beyond California. Kova must comply with each as it reaches the relevant thresholds.

| State | Law | Effective | Threshold | Key Differences from CCPA |
|-------|-----|-----------|-----------|--------------------------|
| **Virginia** | VCDPA | Jan 2023 | 100K consumers or 25K consumers + 50% revenue from data sales | No private right of action. Requires data protection assessments for certain processing. |
| **Colorado** | CPA | Jul 2023 | 100K consumers or 25K consumers + revenue from data sales | Universal opt-out mechanism required. Data protection assessments required. |
| **Connecticut** | CTDPA | Jul 2023 | 100K consumers or 25K consumers + 25% revenue from data sales | Similar to Virginia. Includes right to opt out of profiling. |
| **Utah** | UCPA | Dec 2023 | $25M revenue + 100K consumers or 25K consumers + 50% revenue from data sales | Narrow scope. Consumer-friendly but less onerous for businesses. |
| **Texas** | TDPSA | Jul 2024 | No revenue threshold. Applies to any business operating in Texas that processes personal data and is not a small business (SBA definition). | Very broad applicability. No private right of action. |
| **Oregon** | OCPA | Jul 2024 | 100K consumers or 25K consumers + 25% revenue from data sales | Includes requirements for data concerning minors. |
| **Montana** | MCDPA | Oct 2024 | 50K consumers (lower threshold). | Lower threshold means earlier applicability. |
| **Iowa** | ICDPA | Jan 2025 | 100K consumers or 25K consumers + 50% revenue from data sales | Narrower rights than other states. No right to correct. |
| **Delaware** | DPDPA | Jan 2025 | 35K consumers or 10K consumers + 20% revenue from data sales | Very low threshold. Kova may trigger this early. |
| **New Hampshire** | NHPA | Jan 2025 | 35K consumers or 10K consumers + 25% revenue from data sales | Low threshold. Similar to Delaware. |
| **New Jersey** | NJDPA | Jan 2025 | 100K consumers or 25K consumers + revenue from data sales | Broad applicability (NJ is a large state). |
| **Tennessee** | TIPA | Jul 2025 | 25K consumers + $25M revenue | Higher threshold. |
| **Minnesota** | MCDPA | Jul 2025 | 100K consumers or 25K consumers + 25% revenue from data sales | Includes strong profiling rights. |
| **Maryland** | MODPA | Oct 2025 | 35K consumers or 10K consumers + 20% revenue from data sales | Low threshold. Restricts "selling" broadly. |
| **Nebraska** | NDPA | Jan 2025 | No revenue threshold. Broad applicability. | Similar to Texas in broad applicability. |
| **Indiana** | ICDPA | Jan 2026 | 100K consumers or 25K consumers + 50% revenue from data sales | Standard thresholds. |

**Product implementation strategy**:

Rather than building state-by-state compliance, implement a unified privacy framework that meets the strictest requirements:

- Provide all rights: access, deletion, correction, portability, opt-out of sale/sharing, opt-out of profiling.
- Conduct data protection assessments for high-risk processing (AI matching and profiling of candidates qualifies).
- Implement universal opt-out mechanism support (Global Privacy Control signal recognition).
- Present privacy notices at collection.
- Apply these controls to all US users, not just residents of specific states.

## 3.4 Data Breach Notification Requirements

If Kova experiences a data breach involving candidate personal information, notification requirements are triggered under multiple jurisdictions simultaneously.

| Jurisdiction | Notification Deadline | Who to Notify | Threshold |
|-------------|----------------------|---------------|-----------|
| **GDPR** | 72 hours to supervisory authority. "Without undue delay" to data subjects if high risk. | Supervisory authority + affected individuals (if high risk). | Any breach involving personal data, unless unlikely to result in risk. |
| **CCPA** | "Most expedient time possible and without unreasonable delay" | Affected California residents + Attorney General (if 500+ residents affected). | Breach of unencrypted personal information, or encrypted data where the encryption key was also compromised. |
| **US state laws (general)** | Most states: 30-60 days. Some states: "without unreasonable delay." | Affected residents of each state + state AG (varies by state). | Varies. Generally: unauthorized access to name + SSN, driver's license, financial account number, or health data. Some states include email + password. |
| **UK GDPR** | 72 hours to ICO. "Without undue delay" to data subjects if high risk. | ICO + affected individuals. | Same as EU GDPR. |

**Product implementation -- breach response plan**:

- [ ] Develop an incident response plan **before launch**. Document: who is responsible, escalation path, communication templates, notification procedures.
- [ ] Implement automated breach detection: monitor for unusual data access patterns, bulk data exports, unauthorized API key usage.
- [ ] Maintain a contact list for relevant regulatory authorities (EU DPAs, state AGs, UK ICO).
- [ ] Prepare template notification letters for affected individuals, customizable by jurisdiction.
- [ ] Test the breach response plan at least annually.
- [ ] Encrypt all candidate PII at rest. This is the single most effective mitigation -- many breach notification requirements are triggered only for unencrypted data.

---

# 4. Employment Law Considerations

As a job marketplace, Kova must comply with employment law even though we are a platform, not an employer. Employment laws regulate how jobs are advertised, how candidates are screened, and what information must be disclosed.

## 4.1 EEOC Compliance (Non-Discriminatory Job Listings)

The Equal Employment Opportunity Commission (EEOC) enforces federal laws prohibiting employment discrimination based on race, color, religion, sex, national origin, age (40+), disability, or genetic information.

**How this applies to Kova**:

- **Scraped job listings**: Kova is not the author of scraped job descriptions. However, by republishing them, Kova could be seen as facilitating discriminatory advertising. If a scraped job description contains discriminatory language (e.g., "young, energetic team" -- age discrimination; "native English speaker" -- national origin discrimination), Kova could face complaints.
- **Connected board job listings**: Companies author their own descriptions. Kova's Terms of Service must require non-discriminatory listings.
- **AI matching**: If Kova's AI matching engine produces discriminatory outcomes (e.g., systematically ranking candidates of certain demographics lower), Kova could face disparate impact claims.

**Product implementation**:

- [ ] Build an AI-based job description scanner that flags potentially discriminatory language. Run it on all listings (scraped and connected). Flag patterns: age-coded language ("recent graduate," "digital native," "young"), gender-coded language ("rockstar," "aggressive" -- research shows these discourage women applicants), disability-exclusionary language ("must be able to lift 50 lbs" when not job-essential), national origin language ("native speaker").
- [ ] Require connected-board companies to acknowledge non-discrimination policy in the Terms of Service.
- [ ] Include a "Report this listing" feature for candidates to flag discriminatory postings.
- [ ] Regularly audit AI matching outcomes for disparate impact (see Section 8 on AI-specific regulations).

## 4.2 Pay Transparency Laws

An increasing number of jurisdictions require salary information in job postings. Kova aggregates jobs from many sources and displays them on a unified platform, making salary display a core compliance consideration.

| Jurisdiction | Requirement | Effective |
|-------------|-------------|-----------|
| **Colorado** | Must disclose salary range and benefits in all job postings. | Jan 2021 |
| **New York City** | Must disclose salary range (min-max) in all job postings. | Nov 2022 |
| **California** | Must provide pay scale for the position in all postings. | Jan 2023 |
| **Washington State** | Must disclose salary range (or salary for fixed-pay roles) in all postings. | Jan 2023 |
| **New York State** | Must disclose salary range in all postings. | Sep 2023 |
| **Illinois** | Must disclose pay scale and benefits in all postings. | Jan 2025 |
| **Minnesota** | Must disclose starting salary range. | Jan 2025 |
| **Massachusetts** | Must disclose pay range upon request, and in postings for employers with 25+ employees. | Jul 2025 |
| **New Jersey** | Must disclose salary range and benefits in all postings. | Jun 2025 |
| **Vermont** | Must disclose salary range in all postings. | Jul 2025 |

**How this applies to Kova**:

- Kova is a platform, not an employer. The compliance obligation falls primarily on the employer posting the job.
- However, as the publisher of the aggregated listing, Kova could be seen as facilitating non-compliance by displaying jobs without salary ranges in jurisdictions that require them.
- Scraped jobs often lack salary information.

**Product implementation**:

- [ ] Display salary ranges prominently when available. The product spec already includes salary_min/salary_max fields.
- [ ] For scraped jobs where salary is not provided: display "Salary not disclosed" rather than omitting the field. This is transparent to candidates.
- [ ] For connected board jobs: nudge companies in jurisdictions with pay transparency laws to include salary ranges. Display a warning in the board admin: "Your job posting in [jurisdiction] may require a salary range to comply with local law."
- [ ] In the aggregated platform's search filters, allow filtering for "salary disclosed" jobs.
- [ ] AI extraction from scraped descriptions should specifically look for salary information (already specified in product spec).
- [ ] Do not allow companies to hide salary information for jobs in jurisdictions that require disclosure, when those companies are using a connected board. Display a soft requirement: "Pay transparency laws in [jurisdiction] require salary ranges in job postings."

## 4.3 AI Bias in Screening

This is one of the fastest-moving areas of employment law. Kova uses AI for candidate matching, resume parsing, and (in later phases) AI-conducted interviews.

**NYC Local Law 144** (effective July 2023):

- Applies to employers and employment agencies using an "automated employment decision tool" (AEDT) in New York City.
- Requires an annual **bias audit** of the AEDT conducted by an independent auditor.
- Requires notice to candidates that an AEDT is being used, at least 10 business days before use.
- Requires disclosure of the type of data collected and the data retention policy.
- The bias audit must evaluate the tool's impact ratios (selection rates) by sex/gender and race/ethnicity.

**How this applies to Kova**:

Kova's AI matching engine is an AEDT if it is used to "substantially assist or replace discretionary decision making" in hiring. If companies in NYC use Kova's match scores to screen candidates, Kova's matching engine likely falls within the scope of Local Law 144.

**Product implementation for NYC LL 144**:

- [ ] Conduct an annual bias audit of the matching engine. Engage an independent auditor with expertise in algorithmic fairness.
- [ ] The audit must evaluate impact ratios for: sex/gender categories, race/ethnicity categories (where data is available). Since Kova does not collect race/ethnicity data directly, the audit may use proxy methods or statistical estimates, or the auditor may note that the data was unavailable.
- [ ] Publish the results of the bias audit on Kova's website (as required by the law).
- [ ] Provide notice to candidates: "Kova uses AI-powered matching to connect you with relevant job opportunities. [Learn more about how it works and your rights.]"
- [ ] The notice must be displayed at least 10 business days before the AEDT is used on the candidate. Since matching begins at profile creation, display the notice during signup.
- [ ] Allow candidates to request an alternative selection process (manual review, or to opt out of AI matching).

**EEOC guidance on AI in hiring** (May 2023 joint statement, October 2023 technical assistance):

- The EEOC has stated that employers are liable for Title VII violations caused by AI tools, even if the tool was developed by a third party (like Kova).
- If Kova's matching engine causes disparate impact against a protected class, the employer using Kova is liable -- and the employer will look to Kova for indemnification.
- The EEOC recommends: testing AI tools for adverse impact, providing reasonable accommodations for candidates who cannot use AI tools (e.g., due to disability), and maintaining human oversight.

**Product implementation for EEOC compliance**:

- [ ] Design the matching engine to exclude protected characteristics from scoring: no name, age, gender, race, photo, or national origin in the scoring input. The product spec already states "No name, photo, or demographic data during scoring."
- [ ] Regularly test for disparate impact using statistical analysis (the four-fifths rule: if the selection rate for a protected group is less than 80% of the selection rate for the highest-scoring group, there is a prima facie case of adverse impact).
- [ ] Document the matching engine's methodology and keep records of test results.
- [ ] Include in the ToS: Kova is a tool to assist hiring decisions, not to replace human judgment. Companies are responsible for their own hiring decisions.

## 4.4 Fair Credit Reporting Act (FCRA)

The FCRA (15 U.S.C. 1681 et seq.) applies if Kova provides "consumer reports" -- defined as communications bearing on a consumer's creditworthiness, credit standing, credit capacity, character, general reputation, personal characteristics, or mode of living, used for employment purposes.

**When FCRA applies to Kova**:

- If Kova provides match scores, AI pre-screen reports, or vetting reports to employers, and employers use these to make hiring decisions, Kova may be acting as a "Consumer Reporting Agency" (CRA) under FCRA.
- The FTC has taken the position that any entity assembling and providing background information about individuals for employment decisions is a CRA.
- Match scores based on publicly available information and candidate-provided data may or may not trigger FCRA depending on how they are used.

**Key FCRA obligations if Kova is a CRA**:

| Obligation | Requirement |
|-----------|-------------|
| **Permissible purpose** | Only provide reports for a permissible purpose (employment, with the consumer's consent). |
| **Consumer consent** | The employer must certify that it has the consumer's written consent before obtaining the report. |
| **Accuracy** | Kova must follow reasonable procedures to ensure maximum possible accuracy. |
| **Adverse action notice** | If an employer takes adverse action (rejection) based on the report, the employer must notify the candidate and provide a copy of the report. |
| **Dispute resolution** | Candidates must be able to dispute the accuracy of information in the report. Kova must investigate within 30 days. |

**Product implementation -- FCRA risk mitigation**:

- [ ] Consult with a FCRA attorney to determine whether Kova's match scores and AI reports constitute "consumer reports."
- [ ] If they do: implement the full FCRA compliance framework (consent, accuracy procedures, dispute resolution, adverse action notices).
- [ ] If they do not: document the legal basis for that conclusion and design the product to stay outside FCRA's scope. Key: position match scores as "informational" rather than "reports" and never include background-check-like information (criminal records, credit history, etc.).
- [ ] In the ToS, disclaim that Kova match scores are not consumer reports and should not be used as the sole basis for hiring decisions.
- [ ] In Phase v2/v3 (AI interviews, vetting reports): FCRA compliance becomes more critical. The AI interview report with scoring and recommendations looks much more like a consumer report. Plan for full FCRA compliance before launching these features.

## 4.5 ADA Compliance

The Americans with Disabilities Act (ADA) requires that Kova's platform be accessible to individuals with disabilities.

**Two dimensions of ADA compliance for Kova**:

**1. Platform accessibility (website and application)**:

- All Kova web applications must conform to WCAG 2.1 Level AA standards (the widely accepted benchmark for ADA compliance in digital contexts).
- The product spec already includes an Accessibility section (Section 27). Compliance must be verified, not just designed.

**Product implementation**:

- [ ] Conduct automated accessibility testing (Axe, Lighthouse) on every page.
- [ ] Conduct manual accessibility testing with screen readers (NVDA, VoiceOver) before launch.
- [ ] Ensure all interactive elements are keyboard-navigable.
- [ ] Ensure all images have alt text, all videos have captions, all forms have labels.
- [ ] The video interview feature (v2) must provide an alternative for candidates who cannot use video (e.g., written response option, phone-based interview). The product spec already includes a fallback to written responses.

**2. AI-based screening and disability accommodation**:

- If a candidate's disability affects their performance on an AI-scored assessment (e.g., a speech impediment affecting an AI voice interview's scoring), Kova must provide a reasonable accommodation.
- The EEOC has stated that AI tools must not screen out individuals with disabilities unless the criteria measured are job-related and consistent with business necessity.

**Product implementation**:

- [ ] Allow candidates to request accommodations for AI interviews: extended time, written alternatives, human interviewer instead of AI.
- [ ] Build an accommodation request flow into the interview scheduling process.
- [ ] Do not penalize candidates who use accommodations in their match scores or reports.

---

# 5. Terms of Service Framework

Kova needs three sets of terms, covering its three user types.

## 5.1 Company Terms (Companies Deploying the Board)

| Clause | Key Content |
|--------|------------|
| **License grant** | Kova grants a non-exclusive, non-transferable license to use the OSS job board software under the BSL 1.1 license. The license key activates platform features. |
| **Acceptable use** | Company will not: post fraudulent job listings, discriminate in job postings (in compliance with EEOC and applicable law), use the platform for illegal purposes, scrape or bulk-download Kova candidate data, resell or sublicense the platform. |
| **Job listing requirements** | Company represents that all job listings are for genuine open positions. Company will comply with applicable pay transparency laws. Company will remove filled positions within 30 days. |
| **Candidate data handling** | Company may access candidate data only for candidates who apply to their jobs. Company will not use candidate data for purposes other than evaluating the candidate for the applied role. Company will comply with applicable data protection laws when handling candidate data received through Kova. |
| **Intellectual property** | Company retains ownership of their job descriptions, company profile content, and branding. Company grants Kova a license to display this content on the aggregated platform (subject to visibility controls). Kova retains ownership of the platform software, AI models, match algorithms, and aggregated analytics. |
| **"Powered by Kova" badge** | Company agrees to display the "Powered by Kova" badge on the free-tier job board as required by the BSL 1.1 license. Removal requires a commercial license agreement. |
| **Service availability** | Kova provides the platform "as is" for the free tier. No SLA, no uptime guarantee. Kova will make reasonable efforts to maintain availability but makes no commitment. For the cloud sync service, Kova targets 99.9% availability but this is a goal, not a contractual commitment on the free tier. |
| **Data backup** | The OSS board runs on the company's own infrastructure. Data backup is the company's responsibility. Cloud-synced data is backed up by Kova's infrastructure, but Kova does not guarantee against data loss on the free tier. |
| **Termination** | Either party can terminate at any time. On termination by the company: license key is revoked, sync stops, jobs are removed from the aggregated platform, the OSS board continues to function in standalone mode (per the BSL license). On termination by Kova: Kova provides 30 days notice, during which the company can export all data via the API. |
| **Data on termination** | On account closure: company data (profile, job listings, analytics) is retained for 90 days in case of re-activation, then deleted. Candidate applications associated with the company's jobs are anonymized (company can no longer access them, but aggregate statistics are retained). |
| **Liability limitation** | To the maximum extent permitted by law, Kova's total liability is limited to the amount paid by the company for Kova services in the 12 months preceding the claim (for the free tier, this is $0). Kova is not liable for indirect, consequential, incidental, or punitive damages. |
| **Indemnification** | Company indemnifies Kova against claims arising from: the company's job listings, the company's handling of candidate data, the company's violation of employment laws. |

## 5.2 Candidate Terms (Job Seekers Using the Platform)

| Clause | Key Content |
|--------|------------|
| **Account** | Candidates must provide accurate information. One account per person. Must be 18 or older. |
| **Profile and resume** | Candidate retains ownership of their profile content, resume, and all personal data. Candidate grants Kova a license to process this data for job matching, display candidate profiles to employers they apply to, and send job recommendations. |
| **Application process** | When a candidate applies to a job, their profile information (name, email, headline, experience, skills, education, resume, match score, cover letter, custom answers) is shared with the company. The candidate consents to this sharing at the time of application. |
| **AI features** | Kova uses AI to match candidates with jobs, parse resumes, and (in later versions) conduct interviews. Candidates are informed that AI is involved. Candidates can request human review of any AI-generated assessment. Match scores are informational and do not guarantee interview or hire. |
| **Data rights** | As detailed in the Privacy Policy: right to access, delete, correct, and port their data. Self-service tools provided. |
| **Acceptable use** | Candidates will not: create fake profiles, submit fraudulent applications, scrape job listings or company data from the platform, use the platform for purposes other than genuine job seeking. |
| **Intellectual property** | Candidate owns their content. Kova owns the platform, matching algorithms, and aggregated insights. Kova may use anonymized, aggregated data (e.g., "average salary for backend engineers") for platform features. |
| **No employment guarantee** | Kova is a platform connecting candidates with companies. Kova does not guarantee employment, interview, or any specific outcome. Kova is not a party to any employment relationship. |
| **Liability limitation** | Same structure as company terms. Kova's liability is limited to direct damages, capped at the amount paid (free tier = $0). |
| **Termination** | Candidate can delete their account at any time (self-service). On deletion: all personal data is erased per the deletion policy in Section 3. Kova can terminate accounts for ToS violations with notice and an opportunity to export data (except in cases of fraud or abuse). |

## 5.3 API/Developer Terms

| Clause | Key Content |
|--------|------------|
| **API access** | API access requires an API key. API keys are scoped to a workspace and permissions. |
| **Rate limits** | 1,000 requests per minute (standard). 10,000 for connected boards. Exceeding rate limits results in 429 responses. Persistent abuse may result in key revocation. |
| **Acceptable use** | API users will not: build a competing job marketplace using Kova's data, bulk-download candidate or job data for non-Kova purposes, sell or redistribute data obtained through the API, use the API to send spam or unsolicited communications to Kova users. |
| **Data ownership** | Data accessed through the API belongs to its original owner (company owns job data, candidate owns profile data, Kova owns platform metadata). API users receive a limited license to use the data for the stated integration purpose. |
| **Availability** | API is provided "as is." Kova will make reasonable efforts to maintain availability and provide advance notice of breaking changes. Kova will not introduce breaking changes without a new API version (e.g., `/v2`). |
| **Attribution** | Applications built on the Kova API must include attribution: "Powered by Kova" or "Data from Kova." |
| **Termination** | Kova can revoke API keys for ToS violations. Kova will provide 30 days notice before discontinuing the API entirely. |

## 5.4 Content Moderation Rights

The ToS (across all user types) must reserve Kova's right to:

- Remove any content that violates the ToS, is illegal, is discriminatory, is spam, or is harmful.
- Suspend or terminate accounts engaged in abuse without prior notice.
- Modify or remove scraped content that infringes copyright, is inaccurate, or is requested to be removed by the content owner.
- Use AI-based moderation tools to flag and remove content (with human review available).

---

# 6. Privacy Policy Framework

The privacy policy must be comprehensive, clear, and accessible. It must comply with GDPR, CCPA/CPRA, and all applicable state privacy laws.

## 6.1 Data We Collect

### Candidates

| Category | Specific Data | Purpose | Lawful Basis (GDPR) |
|----------|--------------|---------|---------------------|
| **Account data** | Name, email, password hash | Account creation, authentication | Consent |
| **Profile data** | Headline, location, timezone, phone | Job matching, employer display | Consent |
| **Professional data** | Work history, education, skills, resume | Job matching, employer evaluation | Consent |
| **Preference data** | Desired roles, salary range, location preferences, remote preference | Job recommendations, matching | Consent |
| **Application data** | Applications submitted, custom answers, cover letters | Connecting with employers | Consent |
| **Usage data** | Search queries, job views, save actions, click patterns | Service improvement, recommendations | Legitimate interest |
| **Device data** | IP address, browser type, device type | Security, fraud prevention | Legitimate interest |
| **Communication data** | Messages with employers via the platform | Facilitating the application process | Consent |

### Companies

| Category | Specific Data | Purpose | Lawful Basis (GDPR) |
|----------|--------------|---------|---------------------|
| **Account data** | Admin name, email, password hash | Account management | Contract performance |
| **Company data** | Company name, website, description, industry, stage, employee count, funding, logo | Platform display, job context | Contract performance |
| **Job data** | Job titles, descriptions, salary ranges, locations, requirements | Platform display, candidate matching | Contract performance |
| **Analytics data** | Job views, application counts, conversion rates | Board analytics dashboard | Contract performance |
| **Team data** | Team member names, emails, roles | Board access management | Contract performance |

### Scraped Contacts (Founders/Hiring Leads)

| Category | Specific Data | Purpose | Lawful Basis (GDPR) |
|----------|--------------|---------|---------------------|
| **Business contact data** | Name, title, business email, LinkedIn URL | Outreach to convert to platform users | Legitimate interest |
| **Company data** | Company name, funding stage, employee count | Targeting relevant outreach | Legitimate interest |
| **Outreach data** | Email open/click/reply events | Measuring outreach effectiveness | Legitimate interest |

## 6.2 How We Use Data

- **Job matching**: AI-powered matching of candidate profiles to job listings.
- **Platform display**: Showing job listings, company profiles, and candidate information (to employers of applied jobs only).
- **Recommendations**: Sending job recommendations via email, push, and in-app notifications.
- **Service improvement**: Analyzing usage patterns to improve search, matching, and user experience.
- **Communication**: Facilitating messages between candidates and employers.
- **Analytics**: Providing employers with aggregated analytics about their job listings.
- **Outreach**: Contacting potential platform users (founders/hiring leads) about the Kova platform.
- **Security**: Preventing fraud, abuse, and unauthorized access.

## 6.3 Who We Share Data With

| Recipient | What Data | Why | Safeguards |
|-----------|----------|-----|-----------|
| **Employers** (when a candidate applies) | Candidate profile, resume, match score, cover letter, custom answers | Application processing | Data processing agreement with employers. Employers bound by ToS to use data only for evaluation. |
| **AI provider** (Anthropic) | Resume text, job descriptions, candidate profiles (for matching) | AI matching and parsing | Data processing agreement. Anthropic processes but does not retain data. |
| **Email provider** (Resend/SendGrid) | Recipient email, notification content | Sending notifications | DPA in place. Provider acts as processor. |
| **Hosting provider** (Railway/AWS/Vercel) | All data (infrastructure) | Platform hosting | DPA in place. Encryption at rest. |
| **No other sharing** | We do not sell data. We do not share data with advertisers. We do not share data with data brokers. | -- | -- |

## 6.4 Data Retention Periods

| Data Type | Retention | After Expiry |
|-----------|----------|-------------|
| Active candidate profiles | Indefinite while account active | -- |
| Inactive candidate profiles | 12 months after last login. Notification at 11 months. | Full deletion |
| Resumes | Deleted on account deletion or 24 months after last update | Hard delete from storage |
| Applications | 24 months from application date | Anonymized |
| Scraped company data | Indefinite (public business information) | Refreshed or removed when stale |
| Scraped job data | 90 days after marked stale/closed | Hard delete |
| Outreach contact data | 24 months after last interaction | Anonymized |
| Outreach email logs | 24 months | Anonymized |
| Audit logs | 3 years | Archived to cold storage, then deleted |
| Usage analytics | 90 days identifiable, then anonymized | Anonymized data retained indefinitely |

## 6.5 User Rights

| Right | How to Exercise | Response Time |
|-------|----------------|---------------|
| **Access** | Settings > Download my data (self-service) | Instant (automated export) |
| **Deletion** | Settings > Delete my account (self-service) | Within 72 hours |
| **Correction** | Edit profile directly (self-service), or contact support | Instant (self-service) or 30 days (support) |
| **Portability** | Settings > Download my data (JSON format) | Instant (automated export) |
| **Opt-out of marketing** | Unsubscribe link in any email, or Settings > Notifications | Instant |
| **Opt-out of AI profiling** | Settings > AI Matching > Disable (match scores stop computing) | Instant |
| **Object to processing** | Contact privacy@kova.sh | 30 days |
| **Withdraw consent** | Settings > Privacy > Withdraw consent (triggers account deletion flow) | 72 hours |

## 6.6 Cookie Policy

Kova uses only essential cookies:

| Cookie | Purpose | Duration | Consent Required? |
|--------|---------|----------|-------------------|
| `kova_session` | Session authentication | 15 minutes (refreshed) | No (strictly necessary) |
| `kova_refresh` | Session refresh token | 30 days | No (strictly necessary) |
| `kova_csrf` | CSRF protection | Session | No (strictly necessary) |
| `kova_workspace` | Current workspace ID | Session | No (strictly necessary) |

No third-party cookies. No tracking cookies. No advertising cookies. No consent banner needed (all cookies are strictly necessary). If Kova adds any non-essential cookies in the future, implement a cookie consent banner before deploying them.

## 6.7 Children's Privacy (COPPA)

Kova is not directed at children under 13 (COPPA) or under 16 (GDPR). The platform requires users to be 18 or older (employment context).

- The Terms of Service require users to be 18+.
- If Kova becomes aware that a user is under 18, the account will be terminated and all data deleted.
- Kova does not knowingly collect data from children.

---

# 7. Open Source License Compliance

## 7.1 BSL 1.1 Implications

The BSL 1.1 license for Kova's open-source job board has specific legal implications that affect Kova and its users.

**What BSL 1.1 permits**:

- Anyone can view, modify, and run the source code for internal use.
- Anyone can deploy the job board for their own company's hiring needs.
- Anyone can contribute to the codebase.
- After the Change Date (4 years from each version's release), the code converts to Apache 2.0 -- full permissive open-source.

**What BSL 1.1 restricts** (the "Additional Use Grant"):

- No one may use the software to provide a **competing hosted job board service**. The Additional Use Grant must be precisely worded. Draft:

> **Additional Use Grant**: You may use the Licensed Work for any purpose except to offer a commercial hosted job board, careers page service, or recruitment platform that competes with Kova.

**Enforcement considerations**:

- BSL 1.1 is a **copyright license**. Violations are enforced as copyright infringement, which has strong legal remedies (injunctions, statutory damages).
- Kova must register copyright in the software with the US Copyright Office. This is a prerequisite for statutory damages and is inexpensive ($65).
- Monitor for commercial competitors using the code. GitHub search, Google alerts, and community reports are the primary detection channels.
- Before enforcement, send a cease-and-desist letter. Most violations are resolved at this stage.

## 7.2 "Powered by Kova" Enforcement

The BSL license can require the "Powered by Kova" badge as a condition of the free license.

**Implementation**:

- The badge requirement is baked into the BSL Additional Use Grant: "Free use requires visible 'Powered by Kova' attribution on all public-facing pages of the job board."
- The job board's source code includes the badge in the footer. Removing it requires modifying the source code.
- If a deployer removes the badge without a commercial license, they are in violation of the license terms.
- Enforcement: detect removal (community reports, periodic checks of known deployments), send a friendly reminder email, escalate to cease-and-desist if needed.
- Commercial license for badge removal: offer as a paid option when monetization begins.

## 7.3 Contributor License Agreement (CLA)

If external developers contribute to Kova's open-source codebase, Kova needs a CLA to ensure it can enforce the license and change the license terms in the future.

**Why a CLA is needed**:

- Without a CLA, contributors retain copyright in their contributions and only license them under the project's current license.
- If Kova wants to offer commercial licenses (for badge removal, or for the SaaS hosted version), it needs the right to license contributions under terms other than BSL 1.1.
- Without a CLA, any contributor could block a license change by withholding consent.

**CLA type**: Use a **Developer Certificate of Origin (DCO)** combined with a **Contributor License Agreement**.

- **DCO** (lightweight): Contributors sign off (`Signed-off-by: Name <email>`) on each commit, certifying they have the right to submit the code and agree to the project's license. Implement via a Git hook that checks for sign-off.
- **CLA** (comprehensive): Contributors grant Kova a perpetual, worldwide, non-exclusive, royalty-free license to use, reproduce, modify, distribute, and sublicense their contributions. Implement via a CLA bot on GitHub (e.g., CLA Assistant) that requires signing before a PR is merged.

**Product implementation**:

- [ ] Draft a CLA. Use Apache Foundation's ICLA as a template -- it is well-understood and widely accepted.
- [ ] Set up CLA Assistant (or similar) on the GitHub repository. All PRs from external contributors require CLA signature before merge.
- [ ] Document the CLA requirement in `CONTRIBUTING.md`.
- [ ] Keep a record of all CLA signatories.

## 7.4 Dependency License Compliance

Kova's codebase depends on hundreds of open-source packages. Each has its own license. Some licenses are incompatible with BSL 1.1 or impose conditions on distribution.

**License compatibility analysis**:

| Dependency License | Compatible with BSL 1.1? | Notes |
|-------------------|-------------------------|-------|
| **MIT** | Yes | Permissive. Include copyright notice and license text. |
| **Apache 2.0** | Yes | Permissive. Include NOTICE file and license text. Patent grant included. |
| **BSD (2/3-clause)** | Yes | Permissive. Include copyright notice. |
| **ISC** | Yes | Permissive. Similar to MIT. |
| **MPL 2.0** | Yes, with care | File-level copyleft. Modified MPL files must remain under MPL. Unmodified files can be included without issue. |
| **LGPL 2.1/3.0** | Yes, with care | Dynamic linking is fine. Static linking may trigger copyleft. Most Node/Python packages are dynamically linked. |
| **GPL 2.0/3.0** | Potentially incompatible | GPL requires derivative works to be GPL-licensed. Including GPL code in a BSL-licensed project may violate GPL. Avoid GPL dependencies or isolate them. |
| **AGPL 3.0** | Incompatible | AGPL extends GPL to network use. Any AGPL dependency would require the entire application to be AGPL-licensed. Do not include AGPL dependencies. |
| **SSPL** | Incompatible | Similar to AGPL but broader. Do not include. |
| **Unlicense / CC0** | Yes | Public domain. No restrictions. |

**Product implementation**:

- [ ] Run a license scanner on all dependencies before launch. Tools: `license-checker` (npm), `pip-licenses` (Python), `scancode-toolkit`.
- [ ] Create a dependency license report and include it in the repository as `LICENSES.md` or `THIRD_PARTY_NOTICES`.
- [ ] Set up CI to scan for new dependencies with incompatible licenses on every PR.
- [ ] Maintain a blocklist of license types that cannot be used: GPL, AGPL, SSPL, Creative Commons NonCommercial.
- [ ] For borderline cases (MPL, LGPL), review the specific usage to ensure compliance.
- [ ] Include all required attribution notices (copyright notices, NOTICE files) in the distribution.

---

# 8. AI-Specific Regulations

Kova uses AI extensively: matching, resume parsing, job description extraction, outreach personalization, and (in later phases) AI-conducted interviews and vetting. Hiring is classified as a high-risk use case by regulators globally.

## 8.1 EU AI Act

The EU AI Act (Regulation 2024/1689) entered into force in August 2024, with provisions phasing in through 2027.

**Classification of Kova's AI systems**:

| AI System | EU AI Act Classification | Rationale |
|-----------|------------------------|-----------|
| **AI matching engine** | **High-risk** (Annex III, Category 4: Employment) | AI systems used for recruitment, screening, or filtering of applicants are explicitly classified as high-risk. |
| **Resume parsing** | **High-risk** | Part of the recruitment screening pipeline. |
| **AI interview (v3)** | **High-risk** | AI system used to evaluate candidates for employment decisions. |
| **Job description extraction** | **Minimal risk** | Extracting structured data from web pages. Not used for employment decisions. |
| **Outreach personalization** | **Minimal risk** | Marketing communication. Not employment-related. |
| **Search re-ranking** | **Minimal risk** (potentially **limited risk**) | Ranking search results. Not directly an employment decision tool. |

**High-risk AI requirements (Articles 8-15)**:

| Requirement | Kova's Implementation |
|------------|----------------------|
| **Risk management system** (Art. 9) | Establish a documented risk management process for the matching engine. Identify and mitigate risks of bias, inaccuracy, and unfairness. Update continuously. |
| **Data governance** (Art. 10) | Training and testing data must be relevant, representative, free of errors, and complete. Document the data used to train/configure the matching engine. Ensure training data does not encode historical biases. |
| **Technical documentation** (Art. 11) | Maintain detailed documentation of: the matching engine's design, development, and testing; its intended purpose; its performance metrics; its limitations; and the data used. |
| **Record-keeping** (Art. 12) | Log all matching operations: input data, output scores, timestamps. Retain logs for a period appropriate to the intended purpose. |
| **Transparency** (Art. 13) | Provide clear information to employers using the matching engine: how it works, its capabilities and limitations, the degree of accuracy, and known risks. |
| **Human oversight** (Art. 14) | The matching engine must be designed to allow effective human oversight. Employers must be able to override AI recommendations. Candidates must have access to human review. |
| **Accuracy, robustness, cybersecurity** (Art. 15) | The matching engine must achieve appropriate levels of accuracy and be resilient to errors, faults, and adversarial attacks. |
| **Conformity assessment** (Art. 43) | For high-risk AI in employment, self-assessment is permitted (no third-party audit required by the regulation, though member states may add requirements). Conduct an internal conformity assessment before deployment. |
| **Registration** (Art. 49) | Register the high-risk AI system in the EU database for high-risk AI systems before placing it on the market or putting it into service in the EU. |

**Timeline for compliance**:

- Prohibited AI practices: February 2025 (already in effect).
- High-risk AI obligations for listed categories: August 2026 (approaching).
- Full enforcement: August 2027.

**Product implementation for EU AI Act**:

- [ ] Classify each AI system by risk level (done above).
- [ ] For high-risk systems (matching, resume parsing, AI interviews): develop technical documentation, implement logging, establish the risk management process, and conduct a conformity assessment before offering the service to EU users.
- [ ] Register high-risk AI systems in the EU database before August 2026.
- [ ] Implement a human oversight mechanism: employers can override match scores, candidates can request human review.
- [ ] Provide transparency information to all users about how AI is used.

## 8.2 NYC Local Law 144

Covered in detail in Section 4.3. Summary of requirements:

- Annual bias audit by an independent auditor.
- Publication of audit results.
- Candidate notice at least 10 business days before AEDT use.
- Disclosure of data collected and retention policy.

**Implementation timeline**: Must be compliant before offering AI matching to NYC-based employers or for NYC-based job listings.

## 8.3 EEOC Guidance on AI in Hiring

Covered in detail in Section 4.3. Key points:

- Employers (and by extension, platforms they use) are liable for disparate impact caused by AI tools.
- AI tools must be validated for job-relatedness and business necessity.
- Reasonable accommodations must be provided for candidates with disabilities.

## 8.4 Transparency Requirements

Across all regulatory frameworks (EU AI Act, NYC LL 144, EEOC guidance, GDPR Article 22), there is a consistent requirement: **tell candidates that AI is involved in screening them.**

**Product implementation -- transparency notices**:

| Touchpoint | Notice |
|-----------|--------|
| **Candidate signup** | "Kova uses AI to match your profile with job opportunities and to help employers evaluate candidates. Learn more about how our AI works." (Link to AI transparency page.) |
| **Match score display** | "This match score was generated by Kova's AI matching engine based on your skills, experience, and preferences compared to the job requirements. It is informational and does not determine hiring outcomes." |
| **AI interview invitation** | "This interview will be conducted by Kova's AI interviewer. The AI will ask you questions, evaluate your responses, and generate a summary for the employer. You can request a human-conducted interview instead." |
| **AI pre-screen report (sent to employer)** | "This report was generated by AI. It should be used as a supplement to, not a replacement for, human evaluation." |
| **Platform-wide** | Maintain an "AI Transparency" page at `kova.sh/ai` explaining: what AI systems Kova uses, how they work, what data they use, their limitations, and candidate rights (opt-out, human review, explanation). |

## 8.5 Right to Human Review

GDPR Article 22 provides that data subjects have the right not to be subject to a decision based solely on automated processing, including profiling, which produces legal effects or similarly significantly affects them.

**How this applies to Kova**:

- If Kova's AI matching engine is the sole basis for a hiring decision (rejection), the candidate has a right to human review under GDPR.
- In practice, Kova is a tool -- employers make the final decision. However, if a low match score means a candidate is never shown to an employer, the AI is effectively making an exclusion decision.

**Product implementation**:

- [ ] Never fully exclude candidates based solely on AI scores. Show all applicants to employers, with match scores as a ranking aid, not a hard filter. If an employer chooses to filter by minimum match score, make this an employer decision, not a Kova default.
- [ ] Allow candidates to request human review of their match score or AI interview results. Route requests to Kova support for manual evaluation.
- [ ] Document that Kova's AI is a recommendation tool, not a decision-making tool. Reinforce this in the ToS and in employer-facing documentation.

## 8.6 Additional AI Regulations to Monitor

| Regulation | Status | Relevance |
|-----------|--------|-----------|
| **Illinois AI Video Interview Act** | In effect | Requires consent before AI analysis of video interviews. Requires disclosure of how AI works. Requires data destruction within 30 days of request. Kova must comply for v2 video interviews with Illinois candidates. |
| **Maryland HB 1202** | In effect | Prohibits employers from using facial recognition during interviews without candidate consent. Kova's AI interviews do not use facial recognition, but must not add it without compliance. |
| **Colorado AI Act (SB 24-205)** | Feb 2026 | Requires developers and deployers of high-risk AI systems to use reasonable care to avoid algorithmic discrimination. Applies to AI systems making consequential decisions about employment. |
| **Federal AI legislation** | Proposed | Multiple bills pending. The landscape is evolving. Monitor for new requirements. |

---

# 9. Risk Matrix

This matrix prioritizes legal risks by likelihood and severity, and maps each to a concrete mitigation action.

## 9.1 Risk Assessment

| # | Legal Area | Risk | Likelihood | Severity | Current Mitigation | Recommended Action | Priority |
|---|-----------|------|-----------|----------|-------------------|-------------------|----------|
| 1 | **Scraping: LinkedIn** | LinkedIn sends C&D or sues for scraping authenticated content | High | High | Product spec says "respect robots.txt." No login-based scraping policy yet. | Do not scrape LinkedIn authenticated pages. Pursue LinkedIn API partnership. Document policy. | **P0 -- before launch** |
| 2 | **Scraping: Indeed** | Indeed blocks scrapers and pursues legal action | Medium | High | None | Do not scrape Indeed directly. Pursue Indeed Publisher Program. | **P0 -- before launch** |
| 3 | **Cold email: Germany/Italy** | Regulator complaint for unsolicited B2B email to recipients in restrictive EU countries | Medium | High (fines up to 4% revenue under GDPR) | Product spec mentions CAN-SPAM/GDPR in a table row. | Exclude restrictive EU countries from cold outreach. Implement country-level suppression. | **P0 -- before launch** |
| 4 | **Candidate PII: GDPR breach notification** | Data breach with no response plan | Low | Critical (72-hour deadline, reputational damage) | None | Develop and test incident response plan. Implement encryption at rest. | **P0 -- before launch** |
| 5 | **AI bias: NYC LL 144** | NYC regulator or plaintiff alleges bias in AI matching for NYC roles | Medium | High (fines, injunction, reputational damage) | Product spec mentions "bias mitigation" and "no demographic data during scoring." | Conduct bias audit before launch. Implement candidate notice. Publish audit results. | **P0 -- before launch** |
| 6 | **Cold email: CAN-SPAM** | Complaint for missing physical address or unsubscribe link | Low (easy to implement) | High ($51K per email) | Product spec mentions unsubscribe. | Audit all email templates for CAN-SPAM compliance. Add physical address. | **P0 -- before launch** |
| 7 | **Scraping: copyright** | Company sues for republishing copyrighted job descriptions | Low | Medium | Scraped jobs link to source. | Display summaries/excerpts for scraped jobs, not full text. Link to original. | **P1 -- before launch** |
| 8 | **Employment law: pay transparency** | Regulatory complaint for displaying jobs without salary in required jurisdictions | Low | Medium | Product spec has salary fields. | Implement nudges for connected boards. Display "Salary not disclosed" for scraped jobs. | **P1 -- before launch** |
| 9 | **FCRA: match scores** | FTC determines Kova's match scores are "consumer reports" | Low | High (FCRA violations carry statutory damages) | Product spec positions scores as informational. | Consult FCRA attorney. Design product to stay outside CRA definition. Add disclaimers. | **P1 -- before launch** |
| 10 | **ToS: missing or inadequate** | Dispute with no contractual framework | High (no ToS exist yet) | Medium | None | Draft and publish ToS for all three user types. | **P0 -- before launch** |
| 11 | **Privacy policy: missing** | Regulatory complaint or user dispute with no published policy | High (no policy exists yet) | High (GDPR, CCPA both require published policy) | None | Draft and publish comprehensive privacy policy. | **P0 -- before launch** |
| 12 | **EU AI Act: high-risk AI** | Non-compliance with high-risk AI requirements for matching engine | Medium (enforcement from Aug 2026) | High (fines up to 3% global revenue) | Product spec has some AI transparency. | Begin technical documentation. Plan conformity assessment. Register before Aug 2026. | **P1 -- within 6 months** |
| 13 | **Open source: GPL dependency** | Accidentally including a GPL dependency in BSL codebase | Medium | Medium (license incompatibility, potential injunction) | None | Run license scanner on all dependencies. Set up CI check. | **P1 -- before launch** |
| 14 | **CLA: missing** | External contributor blocks license change | Medium | Medium (blocks commercial licensing) | None | Set up CLA bot on GitHub before accepting external contributions. | **P1 -- before accepting PRs** |
| 15 | **CASL: Canada cold email** | Canadian regulator complaint for unsolicited email | Low | High (CAD $10M max penalty) | None | Implement implied consent verification for Canadian recipients. Store source URLs. | **P1 -- before launch** |
| 16 | **Cold email: CCPA opt-out** | California recipient exercises "do not sell" right via Global Privacy Control | Low | Medium | None | Implement GPC signal detection. Suppress recipients sending GPC signals. | **P2 -- within 3 months** |
| 17 | **ADA: platform accessibility** | Lawsuit for inaccessible website (common in US) | Medium | Medium (injunction + attorney fees) | Product spec has accessibility section. | Conduct WCAG 2.1 AA audit before launch. | **P1 -- before launch** |
| 18 | **State privacy laws: low-threshold states** | Delaware/New Hampshire privacy law violation (35K consumer threshold) | Low (early stage) | Medium | None | Implement unified privacy framework meeting strictest requirements. | **P2 -- within 6 months** |
| 19 | **Illinois AI Video Interview Act** | Non-compliance for v2 video interviews with Illinois candidates | Low (v2 not launched yet) | Medium | None | Before v2 launch: implement consent flow, AI disclosure, data destruction on request for Illinois candidates. | **P2 -- before v2 launch** |
| 20 | **Cross-border data transfers** | EU DPA challenge to US data transfers | Low-Medium | High | Product spec mentions encryption. | Self-certify under EU-US DPF. Execute SCCs with all processors. | **P1 -- before EU launch** |

## 9.2 Prioritized Legal Actions Before Launch

**Must complete before launch (P0)**:

1. Engage legal counsel (attorney experienced in tech, employment law, privacy, and web scraping)
2. Draft and publish Terms of Service (all three user types)
3. Draft and publish Privacy Policy (comprehensive, multi-jurisdiction)
4. Implement CAN-SPAM compliance in all email templates (physical address, unsubscribe, identification)
5. Implement country-level suppression for cold outreach (exclude Germany, Italy, Ireland from cold email)
6. Formalize "do not scrape" policy for LinkedIn authenticated pages, Indeed, and Glassdoor
7. Build and publish the `kova.sh/bot` opt-out page for scraping
8. Develop incident response plan for data breaches
9. Implement database encryption at rest
10. Conduct initial bias assessment of the matching engine
11. Implement candidate consent collection at signup (GDPR-compliant)
12. Build GDPR self-service tools: Download my data, Delete my account

**Should complete within 3 months (P1)**:

13. Conduct WCAG 2.1 AA accessibility audit
14. Run dependency license scanner and remediate any incompatibilities
15. Set up CLA bot on GitHub
16. Consult FCRA attorney on match score classification
17. Begin EU AI Act technical documentation for matching engine
18. Register copyright in the Kova software
19. Implement pay transparency nudges for connected boards
20. Self-certify under EU-US Data Privacy Framework (or execute SCCs)
21. Conduct and publish NYC LL 144 bias audit

**Should complete within 6 months (P2)**:

22. Implement unified US state privacy framework (meeting strictest state requirements)
23. Implement Global Privacy Control signal detection
24. Appoint a privacy lead (internal DPO equivalent)
25. Register high-risk AI system in EU database (before August 2026 deadline)
26. Draft commercial license terms (for badge removal, competing service use)

---

# Appendix A: Legal Counsel Engagement Guide

When engaging legal counsel, prioritize the following specializations:

| Specialization | What They Cover | When Needed |
|---------------|----------------|-------------|
| **Privacy / data protection** | GDPR, CCPA, state privacy laws, data breach response | Before launch |
| **Employment law** | EEOC, pay transparency, AI bias, FCRA | Before launch |
| **Internet law / CFAA** | Web scraping legality, ToS enforcement, CFAA defense | Before launch |
| **IP / open source licensing** | BSL 1.1 drafting, CLA, copyright registration, dependency compliance | Before launch |
| **AI regulation** | EU AI Act compliance, NYC LL 144, algorithmic auditing | Within 6 months |
| **Commercial email** | CAN-SPAM, CASL, ePrivacy Directive | Before launch |

Consider engaging a firm with a tech practice rather than individual specialists -- many of these areas overlap.

---

# Appendix B: Regulatory Monitoring

The legal landscape for AI in hiring, data privacy, and web scraping is evolving rapidly. Kova should:

- Subscribe to regulatory updates from: ICO (UK), CNIL (France), FTC (US), EEOC (US), EU AI Office.
- Monitor proposed legislation in: the US Congress (federal AI/privacy bills), EU (ePrivacy Regulation, AI Act amendments), individual US states.
- Review this document quarterly and update as regulations change.
- Maintain a relationship with legal counsel for ongoing advisory on new requirements.

---

*This document was prepared as an internal planning guide. All recommendations should be reviewed by qualified legal counsel before implementation. Nothing in this document constitutes legal advice.*
