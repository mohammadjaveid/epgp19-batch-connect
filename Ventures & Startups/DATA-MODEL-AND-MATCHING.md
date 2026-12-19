# Data Model and Matching

## Tables
- `members` (existing): id, email, section, batch, company, city
- `profiles`: member_id, skills[], domains[], pref_locations[], open_remote, cv_url, notice_period, open_to_work, hide_from_companies[]
- `jobs`: id, poster_id, title, org, location, work_mode, skills[], seniority, description, apply_method, apply_url, status (open/closed/filled), expires_at, created_at
- `job_matches`: job_id, member_id, score, reasons json, created_at
- `job_status`: job_id, member_id, status (new, starred, applied, shortlisted, not_shortlisted, not_relevant), reason, updated_at
- `referral_requests`: job_id, seeker_id, poster_id, state, created_at

Row-level security: seekers read/write only their own `job_status` and `profiles`; posters see only applicants who applied.

## Match score (v1, 0-100)
`score = 70 * skill_overlap + 20 * location_fit + 10 * domain_fit`
- `skill_overlap` = matched job skills / total job skills (normalise synonyms: PM = Product Management)
- `location_fit` = 1 if job city is in preferred list, or role is remote and member is open to remote
- `domain_fit` = 1 if job domain is in member domains

Notify when score >= 60 and the role is new. Re-score on profile update.

## v2 ideas
CV text extraction for skills, embedding similarity for titles, learning from Star and Not relevant signals.

## Posting additions
`jobs` also stores: `source` (form, paste, email, whatsapp, careers_link, bulk), `source_ref` (URL or message id), `req_id`, `confidential` (bool), `poster_authorised` (bool), `reviewed_at`, `reported_count`. Unique index on `(org, req_id)` where `req_id` is not null.

## Ventures tables
- `venture_posts`: id, author_id, type (cofounder, idea, startup), headline, domain, brings[], needs[], commitment, tested_text, hidden_until_interest, employer_ok, status, created_at
- `venture_replies`: post_id, member_id, reaction (problem, would_pay, can_introduce, exists), note, show_identity
- `intros`: post_id, from_id, to_id, state (requested, accepted, declined, expired), created_at
- `startups`: id, founder_id, name, stage, sector, looking_for[]
