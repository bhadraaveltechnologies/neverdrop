# When something has been breached

Stay calm, write down times, and do these in order. Claude helps with each
step; the owner decides anything that takes the app down, changes a key, or
goes to a customer or an authority.

**The deadlines are legal matters. Checked on 30 December 2026 against
law-firm and news summaries, not the gazette: confirm on cert-in.org.in and
meity.gov.in, and with a lawyer, before relying on them.**

| Who | When | Basis |
|---|---|---|
| CERT-In | Within **6 hours** of noticing a listed cyber incident; it need not be complete | CERT-In Directions, 28 April 2022 |
| People affected, and the Data Protection Board | Without delay; the detailed report to the Board within **72 hours** | DPDP Rules 2025, breach duties due to apply from about mid-May 2027 |
| The client whose app it is, Razorpay, the insurer | As the contract says; usually at once | Contract |

## First hour: stop it, keep the evidence
1. Note the time it was noticed, by whom, and what was seen. The clock above starts here.
2. **Copy before you clean**: the app, proxy and database logs, the list of running containers, and a snapshot of the server (from the host's panel). Do not wipe or rebuild yet.
3. Stop the bleeding with the smallest step that works: switch off the feature, close the account, or take the app offline.
4. Change what leaked, at its source, then on the server: Razorpay keys and webhook secret, database password, `BETTER_AUTH_SECRET` (signs everyone out), mail, Google, hub and admin keys, GitHub tokens and deploy keys. Old keys are **revoked**, not only replaced.
5. Email or GitHub account taken over? Recover those first; they open everything else.

## Same day: understand it
6. How did they get in, when did it start, what could they reach, what did they take or change? Work from logs, not hope. Write "not known yet" where that is true.
7. List the people and the kinds of data affected.
8. Report to CERT-In, using the form and address on cert-in.org.in. Tell the client.
9. Money moved? Razorpay support, the bank, and the national cyber-crime helpline **1930** (cybercrime.gov.in), at once: early calls can freeze funds.

## Then: close it and tell people
10. Fix the hole, with a test (SKILL.md section 8). Rebuild the server from clean images; a cleaned one is not trusted. Restore data from a backup older than the break-in.
11. Tell those affected plainly: what happened, what data, what we did, what they should do, how to reach us. No blame, no minimising. The owner approves the words.
12. Within a week, write one page: what happened, why it was possible, what changed. Keep it private.

## Ready beforehand
- Logs of app, proxy and database kept **180 days** (CERT-In, in India) and, once the DPDP Rules apply, access logs **one year**. Docker's default of a few rotated files is far less than this.
- A backup off the server, restored once for practice.
- A list, kept away from the server, of every key, where it is changed, and who can.
- The phone numbers of the owner, the VPS host and a lawyer.
