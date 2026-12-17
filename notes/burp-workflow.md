# Burp Suite workflow for labs (study note)

The queued PortSwigger access-control lab is the next real step, and
Burp is the tool it will be solved with. This note is the setup and
workflow checklist to run before that session, so lab time goes to
thinking, not tooling friction. It is a study note, not a lab result.

## Setup checks before the session

- Burp's embedded browser (or a dedicated browser profile) with the
  proxy listener on, so lab traffic is captured without polluting
  everyday browsing.
- Intercept OFF by default. Capture everything in Proxy history first;
  intercept only when a specific request needs editing mid-flight.
- Scope set to the lab host only, so history stays readable and no
  out-of-scope traffic gets touched by accident.
- Target > Site map as the map of what exists: every path, parameter,
  and method seen so far, before guessing at paths that might exist.

## The loop for each hypothesis

1. Browse the feature normally and find the exact request in history.
2. Send it to Repeater. Change one thing at a time: an id, a role
   cookie, a hidden field, a path segment.
3. Compare status code, response length, and body against the
   baseline. A difference is a lead, not yet a finding.
4. Confirm with the second test account where access control is the
   question: A reaching B's object is the proof, not a 200 alone.
5. Write down the request that proved it, then stop. Minimal proof is
   the habit real programs reward.

## Habits that prevent beginner mistakes

- Never test against a session you cannot reproduce: note which
  account, which cookie, and which request produced each result.
- A 403 is information, not failure — it tells you the check exists
  somewhere; the question becomes whether every route enforces it.
- Keep Intruder for later. Manual, understood requests beat automated
  spraying at this stage, and labs are designed to teach the manual
  observation first.
