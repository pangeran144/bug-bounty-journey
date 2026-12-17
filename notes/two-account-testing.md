# Two-account testing checklist

Study note, 2026-12-17. No target tested yet — this is the concrete
procedure for my first hunting method from the roadmap: two test
accounts, A and B, checking whether A can access or modify B's data.
It applies to IDOR and broken access control, the bug class most
beginner-friendly because it needs logic, not payloads.

## Setup (once per lab or program)

1. Create accounts A and B with emails I control, same role and
   privilege level. Label them clearly (e.g. `tester-a`, `tester-b`)
   so screenshots and notes never get mixed up.
2. Seed B with distinctive data A should never see: a profile field,
   an order, a document, a private note — each with a unique string
   like `B-PRIVATE-1234` so a leak is unmistakable in a response.
3. Inventory what each account owns: user IDs, object IDs in URLs,
   and any IDs inside API responses. Write them in a table; the
   test is swapping these values between sessions.
4. Confirm scope first (Day 8 note): only assets the program lists,
   only my own accounts, stop at proof.

## The test loop (per endpoint)

1. As B, perform the normal action (view, edit, delete B's object)
   and capture the request in Burp.
2. Replay the identical request with A's session cookie/token.
   Change nothing else — same ID, same body.
3. Compare three things: status code, response body (does it
   contain B's unique string?), and side effect (did B's object
   actually change or disappear when checked as B?).
4. Repeat for each verb: read (GET), update (PUT/PATCH/POST),
   delete (DELETE). Read-only protection with an unprotected update
   is a common half-fix.
5. Also test logged-out: replay with no session at all. Some
   endpoints forget authentication entirely, not just authorization.
6. Try ID variations only after the direct swap: sequential IDs,
   IDs from A's own objects, and removing the ID parameter. Keep it
   manual and minimal — no enumeration scripts against real
   programs without explicit permission.

## Reading the result

- **Proof of bug:** A's session returns B's unique string, or B's
  object changes after A's request. Save the request/response pair
  immediately (Day 9 note), redact my tokens, stop.
- **Not a bug:** 401/403, a redirect to login, 200 with only public
  or empty data, or A's own data returned instead of B's. Note it
  as tested-and-clean so I don't retest the same endpoint later.
- **Suspicious, needs a second look:** different error messages for
  existing vs non-existing IDs (information leak), or success on
  update but not read. Verify once more from a fresh login before
  concluding anything.

## Record-keeping

- One table per program: endpoint, verb, A→B result, date. Clean
  results are progress too; they map where the app does check.
- Screenshot the moment B's data appears in A's session, before
  exploring further — state can change and proof can vanish.

## Next

Run this exact loop on the queued PortSwigger access-control lab,
where the victim data is designed to be touched, then repeat it on
Hacker101 levels before any real program.
