# United Shuttlers: security and privacy review (v2.22.0)

Scope: the app (`index.html`), the Supabase database (17 SQL files), and what each kind of user can see or do.
Method: read every row-security rule and trigger, scanned every place user text is put on screen, and tested member / admin sessions on a simulated database. **Not tested on your live Supabase project or on real phones.**

## What is protected, and where

| Area | Protection | Where |
|---|---|---|
| Who can manage sessions, members, payments | Admin only | Database policies (stage 3) |
| Anonymous visitors | No access to any table | `revoke ... from anon` (stage 1, 3) |
| Supreme admin account | Invisible and uneditable by others | stage 1d, 1e |
| Private messages | Readable only by the two people (not admins) | stage 7, 9 |
| Staff chat | Admins only | stage 8 |
| Player level dots | Admin only | stage 10 (`lv`) |
| Who is playing in a session | Names, guests and queue choices only; never payments | `session_players()` (stage 10) |
| Private profile | Other members get only the @username | stage 11 (database view) |
| Email, mobile number | Never sent to other members | Directory view has no such columns |
| Payment status | Members cannot mark themselves paid (except club credit) or refunded | stage 12 trigger |
| Club credit | Members can spend it, never add to it | `guard_profile` trigger |
| Role, approval, ban | Admin only; at least 2 admins always kept | `guard_profile` |
| History of sensitive changes | Audit log (role, approval, ban, username, credit, delete) | stage 3 |
| Text typed by people | Escaped before display (`esc()`); links must be http(s) | `index.html` |
| Secrets | Only the publishable key is in the app; no service_role key | `config.js` |

## Findings

| # | Finding | Severity | Status |
|---|---|---|---|
| 1 | The member directory returned real names for private profiles | Medium (privacy) | Fixed: stage 11 + app change |
| 2 | Friend-request notices included a private member's real name | Low | Fixed: uses username |
| 3 | A member could edit their own RSVP row through the API and set it to paid | Medium (money) | Fixed: stage 12 trigger |
| 4 | Members could stop receiving court updates after one unsaved local change | Bug | Fixed in v2.21.9 |
| 5 | Admin payments table was invisible (CSS name clash) | Bug | Fixed in v2.21.17 |
| 6 | Cancelling a club-credit-paid RSVP does not return the credit automatically | Low | Documented; admin uses Refund |
| 7 | A member could lower their own RSVP amount (e.g. remove a guest charge) via the API | Low | Open: admins see amounts in the payment list; consider a trigger if abused |
| 8 | Messages are not end-to-end encrypted; the Supabase project owner can read stored data | Inherent | Documented; protect the Supabase account with two-factor sign-in |
| 9 | Blocking is stored on the device only | Low | Documented |
| 10 | Two real people may share a name | Info | Admins see a "possible duplicate" warning (not blocked) |

## Registration double-ups

- Username, email and mobile are unique in the database (username and email ignore case) and are checked before the code is sent.
- Changing email, mobile or username in the profile re-checks against other members.
- The Terms & Conditions tick box is required at registration; the version and time are stored (stage 5).
- Admins see a **possible duplicate** tag on members and requests that share a name.

## Run order for the new files
Run `stage11-private-names.sql` and `stage12-payment-guard.sql` in Supabase > SQL Editor after the earlier stages. Both are safe to run again.

## Your checklist
- Two-factor sign-in on your Supabase account; share nobody the service_role key.
- Custom SMTP set up; Authentication rate limits at default.
- Admins: keep at least 2; review the audit log now and then.
- Have a lawyer read the Terms & Conditions and Privacy text before launch.
