# Writing a triage-ready bug report

Study note, 2026-12-16. No bug found yet — this is preparation so the
first real finding is not wasted by a confusing report. Triagers read
many reports a day; a clear one gets validated faster and rated on its
real impact instead of being closed as "needs more info".

## The structure that works

1. **Title: vulnerability + location + impact.**
   Weak: "IDOR bug". Strong: "IDOR in GET /api/orders/{id} lets any
   logged-in user read other users' order details". The triager knows
   the bug class, the endpoint, and the impact before opening it.
2. **Summary in 2–3 sentences.** What is broken, who can exploit it,
   and what they get. No payloads here, just the story.
3. **Steps to reproduce, numbered, from a fresh account.**
   Start from account creation/login with my own test accounts A and
   B. Every step is one action with the exact request or click. If a
   step needs Burp, say what to change in Repeater, not "intercept
   and modify".
4. **Proof.** Minimal evidence: the request/response pair (redact my
   own tokens), a screenshot showing B's data in A's session, or a
   short video for multi-step flows. Stop at my own second account —
   never prove impact on a real user's data.
5. **Impact, stated honestly.** What an attacker gains, how many
   users are affected, and what is *not* possible. Overclaiming
   ("full account takeover" for a read-only IDOR) hurts credibility
   and can lower the severity.
6. **Suggested fix, one or two lines.** E.g. "check that the order's
   owner matches the session user before returning it". Shows I
   understand the root cause; triagers and developers appreciate it.

## Pre-submit checklist

- [ ] Reproduced from scratch following my own steps, word for word.
- [ ] Tested only in-scope assets with my own accounts.
- [ ] Searched the program for duplicates of the same endpoint/bug.
- [ ] Removed tokens, cookies, and personal data from evidence.
- [ ] Severity matches the demonstrated impact, not the worst case
      I can imagine.
- [ ] One bug per report; separate findings get separate reports.

## Habits while hunting that make reporting easy

- Keep a per-program folder: scope snapshot, hypotheses tried, and
  the exact requests that worked, saved as I go.
- Screenshot the moment something looks wrong, before exploring
  further — state changes can make a bug hard to reproduce later.
- Note timestamps and account names (A/B) so the steps stay accurate.

## Next

Use this template for the first lab write-up (the queued PortSwigger
access-control lab) as practice: title, summary, steps, proof,
impact — even though a lab needs no report, the muscle is the same.
