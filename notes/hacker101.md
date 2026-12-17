# Hacker101 CTF plan (study note)

Hacker101 is the bridge between lab exercises and real programs: small
CTF-style challenges that award points, with private program invitations
on HackerOne as the milestone at 26 points. The value is not the flags
themselves — it is learning to read an unfamiliar app, form a hypothesis,
and prove it with the smallest possible request.

## How I will approach each challenge

- Map first, attack second: click through the whole app with Burp
  intercept off, note every parameter, role, and state change before
  sending a single probe.
- One hypothesis at a time, written down before testing: "this id looks
  sequential, so another user's object may be reachable" beats random
  payload spraying and leaves a trail I can learn from.
- Reuse the checklists in this repo in order: access control/IDOR with
  two accounts, authentication edges, XSS sinks, then SQL injection
  boolean pairs. Most beginner challenges fall to one of those four.
- Read the hint ladder only after a genuine attempt, and record which
  hint unblocked me — that gap is the actual lesson.

## Rules that carry over to real programs

- Proof stops early: the minimum request that demonstrates impact is the
  report; extracting extra data adds risk, not severity.
- Scope discipline starts here: only the challenge instance in front of
  me, never the platform around it.
- Write the report while solving: exact request, expected vs actual
  behaviour, and the fix I would suggest. A solved flag without notes
  teaches half as much.

## Milestones

1. First flag solved without hints, with a written hypothesis log.
2. 26 points for private invitations — pace over speed, one challenge
   fully understood beats three rushed.
3. Then pick a small paid public program and run the two-account IDOR
   method from the roadmap as the first hunting pass.
