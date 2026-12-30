# The review a tool cannot do

By OWASP Top 10:2025 (owasp.org/Top10/2025). For each line answer **yes**
(with the file that proves it), **no** (a finding) or **does not apply**.

## A01 Who may do what (broken access control)
- Every page, `route.ts` and server action checks who is asking, itself.
- Every query by id also checks the owner, list, clinic or tenant.
- Lists, exports, searches, pictures and downloads are limited the same way.
- Ids from the browser are never trusted to say who the person is.
- Admin and operator powers are checked in the action, not only the page.
- Share links are long and random, can be stopped, and show only the item.
- Addresses the server fetches are never chosen freely by a person (SSRF).
- Cookie-using POST routes check `Origin` or rely on `SameSite` knowingly.

## A02 Settings (security misconfiguration)
- The database has no public port; the container is not root.
- No debug pages, seed accounts, default passwords or test keys in production.
- Security headers are set. Errors shown to people carry no inner detail.
- `.env` on the server is readable by its owner only (`chmod 600`).

## A03 Other people's code (supply chain)
- A lock file is committed and CI uses `npm ci`.
- No known critical or high weakness in a package the app really uses.
- Third-party workflow steps that see secrets are pinned to a commit id.
- Deploy keys and tokens open only what they need.

## A04 Secrets and scrambling (cryptography)
- Passwords use bcrypt, scrypt or argon2, through the sign-in library.
- Codes and tokens come from `crypto`, and are stored hashed where they open an account.
- Https everywhere. Cookies Secure, HttpOnly, SameSite.
- Health and identity data: encrypted backups, and only what is needed is kept.

## A05 Hostile text (injection)
- SQL only through the query builder or parameters.
- `dangerouslySetInnerHTML` only on constants or cleaned HTML (allow-list).
- Links people type accept only `http:`, `https:`, `mailto:`, never `javascript:`.
- Text put in emails, CSV files (a cell starting `=`, `+`, `-`, `@`) and AI prompts is treated as hostile.
- Uploads are judged by their bytes, resized or re-encoded, and served with `nosniff`; SVG and HTML are refused.

## A06 The rules of the business (insecure design)
- **Money:** the server sets the price; signatures are checked on the raw body; each payment counts once; the amount paid equals the amount asked; a refund and its plan are handled; coupons cannot be used past their limit by two requests at once; test keys never run on the live site.
- Trials cannot be restarted by signing up again with the same identity.
- Every message, code or AI call that costs money has a limit per person and in total.
- Two requests arriving together cannot both win (one conditional update, in a transaction).

## A07 Signing in (authentication)
- Limits on sign-in, codes and password reset, per account and per address.
- Codes: at least 6 digits, short life, used once, few tries.
- Sign-in and reset give the same answer whether or not the account exists.
- Changing a password or email asks for the old one and ends other sessions.
- Someone who leaves (staff, clinic) loses access at once.

## A08 Trusting data (integrity)
- Webhooks are verified before anything is read from them, and replays do nothing.
- Nothing unsigned from the browser (hidden fields, cookies, local storage) is believed.

## A09 Knowing when it happens (logging and alerting)
- Admin actions, refunds, exports and failed sign-ins are recorded with who and when.
- Logs never hold passwords, codes, tokens, card or health details.
- Someone is told about a burst of failures (`bhadraavel-error-reporting`).
- Logs are kept long enough: see `incident.md`.

## A10 When things go wrong (exceptional conditions)
- If a check cannot run (hub, database or key missing), the answer is **no**.
- A half-finished payment or save is undone, not left.
- Missing settings stop the app or the feature loudly; they never open it.

## Phone apps and AI features, when there are any
- No key inside the Android or Flutter build; everything in it can be read.
- The app's API checks the person as strictly as the site does.
- What an AI reads (notes, web pages, uploads) cannot make it do things the person could not.
