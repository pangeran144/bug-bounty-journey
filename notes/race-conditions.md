# Race conditions — study note

A race condition happens when an app checks a state, then acts on it,
but parallel requests can change that state in between. The classic
shape: a balance or one-time coupon is checked, several requests pass
the check at the same moment, and only afterwards does the app deduct
or mark it used — so one allowance gets spent more than once.

## Where to look

- One-time or limited actions: coupon redemption, gift-card balance,
  free-trial activation, referral bonus, limited-stock checkout.
- Anything with a "check then act" gap: check balance → transfer,
  check not-yet-used → redeem, check seats left → book.
- Rate limits and verification codes, where parallel attempts might
  slip past a counter that updates too late.

## Testing checklist (own accounts, in-scope target or lab only)

1. Confirm the normal limit first with my own account: redeem once,
   verify the second sequential attempt is refused.
2. In a lab, send the same request in parallel (e.g. Burp Repeater's
   parallel group) and see whether more than one succeeds.
3. Stop at the minimal proof — one extra redemption on my own
   account or lab balance is enough; never drain real value.
4. Note timing sensitivity: a single parallel burst failing does not
   prove the endpoint is safe, but do not hammer a real program.

## What counts as a finding

- The limit being bypassed by parallel requests, shown on my own
  account with the smallest possible impact, with request timing and
  counts documented for triage.

## Defenses to recognize (so I don't report non-issues)

- Atomic updates (deduct-and-check in one database operation),
  unique constraints on redemption records, row locking, and
  idempotency keys. If parallel requests still respect the limit,
  the defense is working.

Next step: PortSwigger Web Security Academy "Race conditions" labs
after the first access-control lab.
