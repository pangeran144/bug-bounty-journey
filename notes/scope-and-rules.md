# Reading scope & rules before hunting

Study note, 2026-12-15. No lab was run today; this is preparation for
roadmap step 3 (picking a first paid public program) so that when I do
start hunting, the legal/safe boundary is already a habit.

## The scope is the permission slip

- A bug bounty program is only permission for what it explicitly
  lists. "In scope" assets (domains, apps, APIs) can be tested;
  everything else — subdomains not listed, third-party services,
  sister companies — is out until the program says otherwise.
- Wildcard scope (`*.example.com`) still usually excludes things:
  read the exclusions list, not just the headline. Common carve-outs:
  DoS, social engineering, physical attacks, spam, and testing on
  production user data.
- Rules of engagement matter as much as scope: rate limits, required
  test-account naming, special headers to identify researcher traffic,
  and whether automated scanning is allowed at all.

## A 10-minute scope-reading routine

1. List in-scope assets and copy them into my notes verbatim.
2. List out-of-scope items and excluded vulnerability types
   (e.g. missing headers, self-XSS, clickjacking on non-sensitive
   pages are commonly non-qualifying).
3. Note safe-harbor language and disclosure rules: what I may publish,
   and when.
4. Note reward ranges and triage/response stats — a responsive small
   program beats a famous one that never replies.
5. Write down exactly which accounts I will create (A and B, my own)
   and how I will label them if the program asks.

## Habits that keep a beginner safe

- If I am not sure an asset is in scope, I stop and ask the program
  instead of testing first. Curiosity is not authorization.
- Proof of concept stops at "I can access my other test account's
  data" — never real users, never bulk extraction.
- Every request I send should be one I could explain to the triager:
  what I changed, why, and what I expected to learn.
- Keep a per-program folder: scope snapshot with date, accounts used,
  hypotheses tried, and outcomes, including the dead ends.

## How this connects to the queued lab

The first PortSwigger lab ("Unprotected admin functionality") is a
lab, so its scope is the lab instance itself. The same discipline
applies in miniature: only the lab host in Burp's scope, only the
accounts the lab gives me, and stop once the proof is done.
