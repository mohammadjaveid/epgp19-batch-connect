# EPGP Connect · Job Board

A batch-only job board for IIM Kozhikode EPGP. Batchmates post openings from their organisations; everyone else gets matched roles on a personal dashboard and tracks each one through to an outcome.

- Live portal: https://epgpconnect.online
- Demo screen: `demo/index.html` (open locally, no build needed)
- Ventures (co-founders, ideas, startups): [docs/VENTURES.md](docs/VENTURES.md), demo in `demo/ventures.html`
- Product spec: [docs/PRD.md](docs/PRD.md)
- Posting flows: [docs/POSTING-FLOWS.md](docs/POSTING-FLOWS.md)
- Data model and matching: [docs/DATA-MODEL-AND-MATCHING.md](docs/DATA-MODEL-AND-MATCHING.md)

## Core flows
1. **Post**: any verified `@iimk.ac.in` member posts a role in under 30 seconds: paste text, forward a message, import a careers link, fill the form, or bulk upload. Five required fields.
2. **Match**: roles are scored against each member's skills, location and domain.
3. **Review**: member sees ranked matches and marks each: Star, Applied, Shortlisted, Not shortlisted, Not relevant.
4. **Apply**: via referral from the poster, the company link, or email.

## Principles
Consent-first (same as EPGP Connect), batch-only visibility, no recruiter spam, poster acts as the referrer.
