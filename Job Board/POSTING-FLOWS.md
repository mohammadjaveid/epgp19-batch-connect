# Posting Flows

Goal: a batchmate can post a role in under 30 seconds. Every method ends on the same short review screen.

## Mandatory fields (5)
| Field | Source |
|---|---|
| Role title | Typed or extracted |
| Company | Defaults to poster's profile company |
| Location (or Remote) | Typed or extracted |
| How to apply | Refer through me, company link, or email the poster |
| Poster | Automatic from login, shown as the referrer |

**Optional:** skills (auto-suggested), seniority, experience, work mode, description, department, salary band, openings, expiry.
**Automatic:** posted date, expiry (45 days), section and batch, status, duplicate check.
**Checkboxes:** "I'm authorised to share this role" (required), "Hide company name until interest" (optional).

## Methods
1. **Manual form**: five fields up front, extras collapsed.
2. **Paste text**: paste a WhatsApp, LinkedIn or email message. The portal extracts title, company, location and skills, and shows a preview to confirm.
3. **Forward**: send the message to `jobs@epgpconnect.online` (email-to-post) or a portal WhatsApp Business number (bot replies with a preview link). No scraping of private groups.
4. **Careers link import**: poster enters the careers URL and optional requisition ID(s). The portal reads the public page (structured job data where present), previews, and the poster confirms.
5. **Bulk upload**: CSV with `title, company, location, apply_link` for HR and TA batchmates.

## Limits and fallbacks
- Workday has no official public API; page reading can break. Always offer "paste the text instead".
- Greenhouse, Lever and similar have public feeds and are more reliable.
- LinkedIn blocks automated page reading; accept pasted text, not LinkedIn URLs.
- Public postings only. Never import login-protected or internal-only jobs.
- Duplicate key: company + requisition ID (or company + title + location).
- Optional weekly re-check of imported links; auto-close when the page disappears.

## Quality and trust
- Moderation queue for flagged posts (money requests, spam, duplicates); report button.
- Reminder at day 30: Keep, Close or Filled.
- "Post again" templates for repeat posters.
- Referral badge ("Helped 5 batchmates") to reward supply.

## Build order
1. Manual form 2. Paste text 3. Email-to-post 4. Careers link import 5. WhatsApp bot and bulk upload
