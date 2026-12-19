# Job Board PRD

## Roles
- **Poster**: posts and manages roles from their organisation, sees applicants who opted in.
- **Seeker**: maintains profile, reviews matches, tracks status.
- **Admin (batch committee)**: moderates, removes spam, sees aggregate stats.

## MVP
| Area | Feature |
|---|---|
| Auth | Reuse EPGP Connect login (`@iimk.ac.in` only) |
| Post | Five required fields; paste, forward, careers-link import, form, bulk (see POSTING-FLOWS.md) |
| Profile | CV upload, skills, preferred locations, domain, notice period, open-to-work toggle |
| Match | Score per role, reasons shown ("4 of 5 skills, location fits") |
| Dashboard | Statuses: New, Starred, Applied, Shortlisted, Not shortlisted, Not relevant; filters and counts |
| Search | Keyword, location, skill, work mode, company, seniority |
| Alerts | In-app plus daily/weekly email digest, per-member frequency |
| Poster tools | Edit, close, mark filled, "ask for referral" requests |

## Suggested additions (v2)
- **Referral-first apply**: seeker taps "Request referral", poster approves; keeps it warm and trackable.
- **Confidential posting**: hide company name until a seeker shows interest.
- **Seeker privacy**: CV visible only to a poster after the seeker applies. Open-to-work is never shown to colleagues of the same employer (blocklist by company).
- **Saved searches** with alerts.
- **Why-not-matched hint**: "Add SQL to see 6 more roles".
- **Status reasons** on Not relevant (location, salary, seniority) to improve matching.
- **Interview log**: dates, rounds, notes per application.
- **Batch hiring board**: roles filled via the batch, shown on the portal as a success counter.
- **Freelance, advisory, board and mentoring opportunities** as separate types.
- **Circles integration**: post to a Circle (e.g. fintech, consulting) only.
- **Weekly leaderboard of helpful posters** (referrals given), to encourage supply.
- **Duplicate and stale detection**, report button, auto-expiry.
- **Analytics for admin**: posts, applies, shortlist rate, time to fill.

## Out of scope for MVP
Open internet job listings, recruiter accounts, in-app chat (use email/LinkedIn).

## Success metrics
Roles posted per week, % of members with complete profile, apply rate on matched roles, shortlist rate, roles marked filled.

## Roadmap
1. Week 1-2: post, browse, search, profile
2. Week 3-4: matching, dashboard statuses, email digest
3. Week 5+: referral flow, saved searches, analytics

## Gaps to decide before launch
- Company policy: confirm posters may share openings; keep the authorised checkbox.
- CV and profile data: consent, retention, delete-my-data, and DPDP Act 2023 compliance.
- Who moderates, and response time for reports.
- Pilot with one or two sections before opening to all 600.
- Notification channel: email first, WhatsApp digest later.
- Posts from outside the batch (friends, recruiters): default no.
