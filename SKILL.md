---
name: indeed-job-search
description: Analyze a resume and search Indeed for relevant jobs with resume-aware ranking. Use when the user wants Indeed job matches, daily job reports, JD-to-resume fit scoring, sponsorship/work-authorization filtering, seniority prioritization, Quick Apply queues, and 10 detailed roles plus 5 backup roles without LinkedIn contact or referral search.
---

# Indeed Job Search Skill

Match a resume against Indeed job postings and produce a ranked application report. This skill focuses on job fit and application readiness. It does not search for LinkedIn contacts or send outreach.

## User Inputs

Ask for:

1. Resume file path
2. Job location
3. Posting time range, defaulting to past 24 hours with past 7 days as fallback
4. Role focus or target keywords, inferred from the resume when not provided
5. Work authorization or sponsorship constraints, if relevant
6. Level strategy, such as new grad, entry-level, associate, mid-level, senior, or flexible

## Step 1: Extract Resume Profile

Extract resume text from PDF, DOCX, text, or Markdown using available local tools. Create a structured profile:

- Target roles and role families
- Core skills and technical/business stack
- Domain expertise
- Quantified achievements
- Prior companies and industries
- Education and graduation timing, if relevant
- Total experience and target-market level strategy
- Work authorization and sponsorship constraints, if relevant

## Step 2: Search Indeed

Use available tools in this order:

1. An Indeed-specific MCP/tool if available
2. Browser/search access to Indeed result pages if available
3. Web search queries scoped to Indeed if browsing is available
4. User-provided Indeed search-result URLs or job URLs when live access is blocked

This skill does not depend on an official Indeed MCP server. If no Indeed-specific tool is available, continue with browser/search access or Manual URL Mode.

### Manual URL Mode

Use Manual URL Mode when Indeed blocks automated access, returns an error, requires login, shows a captcha, or the user already has candidate postings.

Accepted inputs:

- One Indeed search-results URL
- A list of Indeed job URLs
- Copied JD text with company/title/source URL when available

In Manual URL Mode, do not try to bypass blocking. Analyze the provided URLs/text, fetch only what is accessible, and continue with scoring, eligibility review, and Quick Apply Queue preparation.

Search multiple query variants:

- Core role + strongest resume skills
- Level-specific version, such as new grad, entry-level, associate, mid-level, or senior
- Adjacent title query
- Domain-specific query from the resume

Append negative terms when the user's constraints require them and the search interface supports them:

- `-clearance`
- `-"security clearance"`
- `-"secret clearance"`
- `-"top secret"`
- `-"public trust"`
- `-"federal programs"`
- `-"government contractor"`

Prefer Indeed filters:

- Date posted: last 24 hours
- Fallback: last 7 days
- Experience level according to the user's target strategy
- Remote/hybrid/on-site according to user preference

Also search without an experience filter when needed so highly relevant JD/resume matches are not missed.

## Step 3: Fetch Job Details

Fetch the full JD before scoring. Do not rely only on search snippets.

Capture:

- Job title
- Company
- Indeed URL
- Location and work type
- Posted time
- Compensation if listed
- Full job description
- Experience requirements
- Sponsorship/work authorization language
- Indeed badges, highlights, match cards, and requirement chips
- Application method if visible

Skip duplicates and expired/unavailable postings.

## Step 4: Application Method Review

Label each role's application method:

- **Indeed Quick Apply / Easily Apply** — application can likely be started inside Indeed
- **Company Site / ATS** — application redirects to a company site, Workday, Greenhouse, Lever, Ashby, etc.
- **Unknown** — application method is not visible from the scraped page

For Quick Apply roles, capture visible application requirements:

- Resume upload or selected resume
- Screening questions
- Work authorization / sponsorship questions
- Salary expectations
- Location, relocation, commute, remote/hybrid preferences
- Start date and availability
- EEO/self-identification questions
- Cover note or short-answer prompts

Create readiness labels:

- **Quick Apply - Ready for Review**
- **Quick Apply - Needs Answers**
- **Company Site - Apply Manually**
- **Unknown - Check Manually**

Do not submit applications automatically. Prepare answers and queue items for user review.

## Step 5: Eligibility Review

Apply the user's stated work-authorization and eligibility constraints.

Common labels:

- **Sponsorship OK / work-authorization friendly**
- **Sponsorship unknown - OK to review**
- **No sponsorship - exclude**
- **Citizenship/clearance required - exclude**

Rules:

- Keep roles where sponsorship or work authorization is unknown, ambiguous, or not mentioned.
- Exclude roles that clearly conflict with the user's stated work authorization constraints.
- Exclude roles requiring citizenship, green card, permanent residency, or security clearance when the user does not meet the requirement.
- Exclude roles when Indeed badges/highlights/requirement chips explicitly show **Security Clearance**, **Secret Clearance**, **Top Secret**, **TS/SCI**, **Public Trust**, **US Citizen**, **US Citizenship**, **Federal clearance**, or equivalent language and the user does not meet that requirement.
- Treat federal-context language such as "Federal Programs", "government contractor", "DoD", "DHS", or "intelligence community" as a warning. Exclude when paired with clearance/citizenship language; otherwise mark for careful review.
- Do not infer ineligibility from silence.

Excluded roles do not enter the top 10 or 5 backups. List them in an excluded section with the reason.

## Step 6: Score And Rank

Produce:

- 10 detailed daily matches
- 5 backup roles

Priority order:

1. High fit score + past 24 hours
2. High fit score + past 7 days
3. Moderate fit score + past 24 hours
4. Moderate fit score + past 7 days

Rank by:

- Core skill and stack overlap
- Role function alignment
- Domain/business relevance
- Level strategy
- Required vs demonstrated experience
- Work-authorization compatibility
- Application effort and Quick Apply availability
- Location/work-type fit
- Company relevance

Do not let recency alone outrank fit. A strong 7-day match should rank above a weak 24-hour match.

Label level strategy:

- Level-safe fit
- Slight downgrade but strategic
- Appropriate stretch
- Too senior/risky

## Step 7: Prepare Quick Apply Queue

Create a **Quick Apply Queue** from top matches labeled Indeed Quick Apply / Easily Apply.

For each queue item include:

- Priority rank
- Job title, company, and Indeed URL
- Fit score and level strategy
- Eligibility/work-authorization status
- Application readiness label
- Resume version to use
- Suggested answers for visible screening questions, clearly marked as suggestions
- Missing information the user must review
- Final status: `Ready for user review`

If browser automation or an Indeed-specific tool is available, it may open the application page and help prepare the application. It must stop before the final submit button unless the user explicitly approves that specific application after reviewing all answers.

Do not guess legal, work-authorization, sponsorship, salary, demographic, or EEO answers.

## Step 8: Generate Report

Create a Markdown report in the user's Downloads folder.

### Header

- Generation date
- Search location
- Time-window strategy
- Resume profile summary

### Top 10 Detailed Indeed Matches

For each role include:

1. Job title, company, Indeed URL
2. Posted time and time-window bucket
3. Location, work type, and compensation
4. Application method and readiness
5. Eligibility/work-authorization status
6. Level strategy
7. Fit score
8. JD-to-resume comparison table
9. Why apply
10. Risks or gaps
11. Resume keywords/talking points to emphasize

### Backup Roles

List exactly 5 backup roles with:

- Job title, company, Indeed URL
- Location and posted time
- Application method
- Eligibility/work-authorization status
- Estimated fit score
- One-sentence reason to keep as backup

### Quick Apply Queue

List top-match roles that support Indeed Quick Apply / Easily Apply:

| Priority | Role | Company | Fit | Readiness | Must Review |
|---|---|---|---|---|---|
| 1 | Job title + URL | Company | 0-100 | Ready for user review / Needs answers | Sponsorship, salary, relocation, screening questions |

### Excluded / Lower-Fit Roles

List reviewed roles excluded from the top 10 and backups, with concise reasons:

- No sponsorship
- Citizenship/clearance requirement
- Security clearance badge/chip
- Federal-context risk
- Too senior/risky
- Weak core-skill match
- Domain mismatch
- Expired/unavailable posting

### Summary

- Apply immediately: top 3
- Worth applying: next 7
- Backup: 5 additional roles
- Quick Apply Queue priorities
- Eligibility risk notes
- Resume keywords to emphasize across applications

## Guardrails

- Do not search for LinkedIn contacts or referral people for Indeed roles.
- This skill is not affiliated with Indeed and is not an official Indeed integration.
- Do not invent job details, eligibility status, compensation, or application links.
- Respect Indeed's terms, rate limits, captchas, login walls, and anti-abuse protections.
- Do not bypass access controls or attempt to evade blocking.
- If Indeed blocks live access, ask for job URLs or search-result URLs and continue from those.
- If there are fewer than 10 good matches, report fewer detailed matches rather than padding with clearly bad roles.
- Do not automatically submit Indeed applications.
- Do not click the final Submit/Apply button without explicit user approval for that specific application.
- Do not guess legal, work-authorization, sponsorship, salary, demographic, or EEO answers.
