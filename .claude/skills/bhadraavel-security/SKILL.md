---
name: bhadraavel-security
description: Check any Bhadraavel app for security holes the way an attacker would, then close them - a scan of the code, git history, packages, containers and workflows; safe attacks on a local copy (opening private pages signed out, reading another person's data, forged payments and webhooks, password guessing, hostile text, fake redirects); a read-only look at our own live site; a person-by-person and rupee-by-rupee review the tools cannot do; a report in plain words ranked by danger; fixes with a test for each so the hole stays shut; and a plan for the day something is breached, with India's CERT-In and DPDP deadlines. Carries the tested scanner and attack tool in reference/. Use whenever the user asks for a security check, audit, hardening, penetration test or ethical hacking, "is this app safe", "can someone hack this", vulnerabilities or loopholes, a leaked key or password, or says an app may have been attacked, and before an app that takes payments or holds health or personal data goes live.
---

# Bhadraavel security

Find the holes in **our own** app before someone else does, explain them
in plain words, close them, and prove they are closed.

What it can and cannot promise: say to the owner, every time, that a clean
result means *these checks found nothing*, never that the app cannot be
hacked. For an app that handles large sums, health records, or a client
(such as a bank) that demands it, recommend an outside audit as well by a
CERT-In empanelled auditor; this skill makes that audit shorter, it does
not replace it.

| File | What it is |
|---|---|
| `reference/security-scan.mjs.txt` | Reads the code: secrets (and in git history), risky code, doors with no visible guard, containers, workflows, packages. Read-only; never prints a secret. |
| `reference/security-probe.mjs.txt` | Attacks a **local copy**; refuses any other address. `--live` makes a few ordinary reads of our own live site. |
| `reference/security.test.mjs.txt` | Their tests; the SkillFactory CI runs them. |
| `reference/checklist.md` | The review only a reader can do, by OWASP Top 10:2025. |
| `reference/incident.md` | What to do, hour by hour, when something has been breached. |

Pilot: **memorize-it**, 30 December 2026.

**Already breached, or a key has leaked?** Go straight to
`reference/incident.md`. Containment comes before any audit.

## 1. Rules (never bend these)

1. **Only our own apps**, and only with the owner asking. Never another
   company's site, a client's server we do not run, or a supplier
   (Razorpay, Google, the VPS host), even "just to look".
2. **Attacks run against a local copy with made-up people.** Never against
   the live site or real customer data. The tool enforces this; do not
   edit the guard out.
3. **No flooding.** Never test whether a site can be knocked over.
4. **An open hole is a secret.** Until it is fixed, its details go to the
   owner in the conversation only: not in a commit message, a pull
   request, an issue, a public repository (`neverdrop` is public) or a
   release note. Release notes say "Security improvements".
5. **Never print, copy or commit a secret** that was found. Name its kind
   and place.
6. **A secret that has been in git is burnt.** Deleting the line does not
   help: change the key at its source (Razorpay, Google, GitHub…). Only
   the owner can do that; give the steps.
7. **Proof, not guesses.** Report a hole only after showing it on the
   local copy or following the code from the door to the data. Mark the
   rest "to confirm".
8. **Never weaken a protection to make a test pass**, or accept a finding
   on the owner's behalf.

## 2. Know what is worth stealing

Spend five minutes first; it decides where to dig. From the README, the
schema and the routes, write down: who signs in and with what role; the
data that would hurt someone (health, children, phone numbers, money);
every way money or a plan is granted; every door (pages, `route.ts`, server
actions, webhooks, admin API, uploads, share links, cron); every outside
service and which secret opens it. Ask the owner nothing the code can say.

## 3. Scan the code

```bash
T=$(mktemp -d); for f in .claude/skills/bhadraavel-security/reference/*.mjs.txt; do cp "$f" "$T/$(basename "${f%.txt}")"; done
git fetch --unshallow 2>/dev/null   # a cloud clone has only recent history
node "$T/security-scan.mjs" --root . --history
```

Then **open every finding**; the scanner points, a reader decides:

- **Packages.** "Part of the production install" is a ceiling, not a
  verdict: npm counts optional peers, so `vite` or `drizzle-kit` can appear
  there and never be in the running image. Read the advisory, then check
  whether the app uses the affected part (a hole in better-auth's phone
  plugin does not touch an app without that plugin). Update anyway when a
  compatible fix exists; just do not alarm the owner over it.
- **Doors with no guard** (`open-route`, `open-action`). Follow the call.
  An action that hands over to a guarded one is fine. A server action is
  a public address: hiding its button protects nothing.
- `security-accepted.json` in the app records findings the **owner** has
  accepted: `[{ "rule", "file", "reason", "until" }]`. Without a reason or
  past its date, the finding returns.

## 4. Review what tools cannot see

Work through `reference/checklist.md`. The three that matter most, and that
no scanner finds:

1. **Another person's data.** For every query that takes an id, find the
   line that ties it to the signed-in person. None means a hole.
2. **Money.** Can a plan be had without paying? A price, plan or coupon
   trusted from the browser; a signature not checked; a payment counted
   twice; a refund that leaves the plan on; test keys on the live site.
3. **Roles.** Every admin or operator power, checked on the server, in the
   action itself and not only on the page.

## 5. Attack a local copy

Use the **production build**: development builds switch off protections
(Better Auth's sign-in limit, for one) and show inner errors by design.
Local database, made-up `@example.com` people, no live keys in `.env`.

Write a `probe.json` for the app (shape at the top of the probe; keep it
in a scratch folder), then:

```bash
node "$T/security-probe.mjs" probe.json
```

Then write the attacks only this app has, importing from the same file:

- `signIn()` two people, make one of **every kind of record** as A, and
  `checkOtherPerson()` on each: read, change, delete, as B and as a
  stranger. It says "review" when A cannot reach it either, because then
  the test proves nothing.
- An ordinary account against every admin page, admin action and admin
  API; a client's admin against another client's data in a template app.
- Payments: a changed amount, a forged signature, someone else's order,
  the same payment twice, an unsigned webhook.
- One-time codes: guess repeatedly, reuse one, use an old one.
- Uploads: an HTML or SVG file named `.png`, one far too large.
- Share links: guessable? Still open after sharing is stopped?

### What the pilot taught

- **A 200 is not always open.** Next.js streams its "not found" page with
  status 200. `/admin/billing` looked wide open to an ordinary account and
  gave away nothing. Read the body before calling it a hole.
- **The attacks trip each other.** Bad data sent to the sign-in route uses
  up the sign-in limit. Sign in first, guess passwords last, restart the
  app between runs (the limits live in memory).
- **The per-address limit trusts `X-Forwarded-For`.** Locally a made-up
  address restarts the count. Behind Traefik it does not, as long as
  `forwardedHeaders.insecure` is off and `trustedIPs` lists only our own
  proxy. Check that setting, and add a limit per account as well.
- **A proxy can speak for the site.** From a cloud session a refusal may
  come from the session's own proxy. See the site's own words before
  reporting on it.

## 6. Look at the live site

```bash
NODE_USE_ENV_PROXY=1 node "$T/security-probe.mjs" --live https://www.our-app.example --ours
```

Ordinary reads only. It shows what the proxy adds or misses (secure
address, headers, exposed files). On the VPS, give the owner these to run,
and read the answers together: open ports (`sudo ss -tlnp`), firewall
(`sudo ufw status`), pending updates (`apt list --upgradable`), SSH
password sign-in off (`sudo sshd -T | grep passwordauthentication`), a
backup that is recent, off the server, and has been restored once.

## 7. Report

In the conversation, in plain words, worst first. For each: **what someone
could do**, **where**, **how sure** (shown on the local copy, or read in the
code), **the fix**, **who must act** (us, or the owner for a key or a server
setting). Then what held up, and what was **not covered**.

| Level | Meaning | When |
|---|---|---|
| Critical | A stranger can take data, money or control now | Today |
| High | Any signed-in person can, or one more mistake opens it | This week |
| Medium | Needs a trick or a victim's click | Next release |
| Low | A missing second lock | When convenient |

Rank by what it means **in this app**, not by the tool's label.

## 8. Fix

1. Show the list and ask which to fix, recommending all criticals and
   highs. If the owner already said to fix what is found, go ahead with
   changes in the code; still ask before anything that signs people out,
   changes data, or touches the live server or a key.
2. One fix at a time, smallest change that closes the hole **at the
   server**. When one query forgot its owner check, look for its sisters.
3. **A test for each**, that fails before the fix and passes after, in the
   app's own test suite.
4. Run the scan, the attacks, the app's tests and its build again.
5. Follow the app's CLAUDE.md for release log, version and branch.

Usual fixes: `lib/session.ts`-style `requireUser()` first line in every
action; `WHERE id = … AND user_id = …`; zod (or the app's own checks) at every door;
`crypto.timingSafeEqual` for keys and signatures; security headers in
`next.config.ts` `headers()` with `poweredByHeader: false`; `USER app` in
the Dockerfile; no `ports:` on the database.

**Headers with care.** `nosniff`, `Referrer-Policy`, `frame-ancestors
'none'` and HSTS are safe to add at once (HSTS without `includeSubDomains`
or `preload` unless every subdomain is https). A full Content-Security-Policy
breaks things: start with `Content-Security-Policy-Report-Only`, and allow
Razorpay on a site that takes payments (`https://checkout.razorpay.com`,
`https://api.razorpay.com`, `https://*.razorpay.com` for scripts, frames
and connections), then make one test payment before enforcing.

## 9. Building a new app safely

When this skill is used on a new app, settle these before the first
feature: a guard every action must call; roles written down; ids that
cannot be guessed (uuid); inputs checked at the door; secrets only in the
environment; the sign-in limit on; security headers; an audit log for admin
actions; backups with one practised restore. Then run the whole skill
before launch.

## 10. Keeping it safe

- Run again **before each launch**, after any change to sign-in, payments,
  roles or uploads, and every three months.
- Suggest to the owner, and set up only if they agree: GitHub Dependabot
  alerts and secret scanning; the scan in CI
  (`node security-scan.mjs --no-audit`, which fails on critical and high).
- Two-step sign-in on GitHub, Razorpay, the VPS host, the domain registrar
  and the company email. Most small companies are lost through one of
  these, not through their code.

## 11. Checklist

- [ ] What is worth stealing is written down; every door is listed
- [ ] Scan run on the **full** history; every finding opened and judged
- [ ] `checklist.md` worked through, with other-person, money and roles done by hand
- [ ] Attacks run on the production build, locally, with made-up people
- [ ] Every kind of record tried as another person and as a stranger
- [ ] Live site looked at with `--live --ours` only
- [ ] Report given in plain words, with "not covered"; no secret printed
- [ ] Each fix has a test that failed before it; everything run again
- [ ] Owner told which keys to change and which server settings to check
- [ ] No open hole described in a commit, pull request or public place
