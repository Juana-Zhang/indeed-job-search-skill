# Indeed Job Search Skill

A Codex skill for turning Indeed job search into a repeatable workflow: resume-aware job discovery, JD-to-resume fit scoring, eligibility review, and Quick Apply queue preparation.

## Why This Exists

Indeed can be fast, but the manual workflow still creates friction:

- Search keywords are often generic instead of tailored to the resume.
- Job snippets are not enough to judge fit.
- Sponsorship, clearance, citizenship, and work-authorization constraints can be buried in the JD or shown as page badges.
- Quick Apply looks easy, but screening questions and final submit still need careful review.
- Company-site applications can take much more effort than Indeed Quick Apply.

This skill standardizes the process so Codex can search, score, filter, and prepare applications consistently.

## What It Does

- Reads a resume and builds a structured candidate profile.
- Searches Indeed with resume-tailored keywords.
- Prioritizes recent jobs, starting with the past 24 hours and falling back to the past 7 days.
- Fetches full job descriptions before scoring.
- Scores each role based on JD-to-resume fit.
- Reviews sponsorship, clearance, citizenship, and other eligibility constraints.
- Detects Indeed Quick Apply / Easily Apply vs company-site applications.
- Produces 10 detailed matches and 5 backup roles.
- Builds a Quick Apply Queue with review notes and suggested answers when safe.

## Access Model

This skill does not depend on an official Indeed MCP server. It can use an Indeed-specific tool if one is available, but it is designed to fall back to browser access, web search, or user-provided URLs.

Indeed may block automated requests, change page structure, or require manual verification. When that happens, use **Manual URL Mode**:

- Provide an Indeed search-results URL, or
- Provide a list of Indeed job URLs, or
- Provide copied JD text for roles you want scored.

The skill can still extract requirements, score JD-to-resume fit, review eligibility risks, and prepare a Quick Apply Queue from those inputs.

## Quick Apply Safety

The skill can prepare applications, but it should not blindly submit them.

- It can identify Quick Apply roles.
- It can prepare application-readiness notes.
- It can suggest answers only when supported by the resume or known user facts.
- It must stop before the final Submit/Apply button unless the user explicitly approves that specific application.
- It should not guess legal, work-authorization, sponsorship, salary, demographic, or EEO answers.

## Responsible Use

This skill is intended for personal job-search workflow assistance. It is not affiliated with Indeed, and it is not an auto-apply bot, scraper-as-a-service, or tool for bypassing access controls.

Users are responsible for:

- Complying with Indeed's terms and applicable site policies.
- Respecting rate limits, captchas, login walls, and anti-abuse protections.
- Reviewing all job details, eligibility notes, and application answers before applying.
- Avoiding spam, mass automation, or misleading application behavior.
- Protecting their own resume, account, and personal information.

If Indeed blocks access, shows a captcha, or asks for manual verification, stop and continue with user-provided job URLs or manual review.

## Install

```bash
mkdir -p ~/.codex/skills/indeed-job-search
curl -L https://raw.githubusercontent.com/Juana-Zhang/indeed-job-search-skill/main/SKILL.md \
  -o ~/.codex/skills/indeed-job-search/SKILL.md
```

Then restart Codex or open a new Codex conversation.

## Example Prompt

```text
Use indeed-job-search to find Indeed jobs from my resume.

Resume path: /path/to/resume.pdf
Location: United States
Time range: Past 24 hours

Please generate 10 detailed matches, 5 backup roles, and a Quick Apply Queue.
```

## Output

The skill generates a Markdown report with:

- Resume profile summary
- Ranked Indeed job matches
- JD requirement vs resume evidence table
- Fit score and level strategy
- Eligibility and work-authorization notes
- Application method and readiness
- Quick Apply Queue
- Backup roles
- Lower-fit or excluded roles

## Notes

This project is a workflow skill, not an Indeed client or official Indeed integration. Indeed behavior can change, and some pages may block automated access. Review important outputs before applying or submitting any application.

## License

MIT
