# Business logic flaws — study note

Business logic bugs happen when an application trusts the client to follow the intended flow. Each request is well-formed; the abuse is in the order, repetition, or values.

## What to test

- **Skip steps**: jump straight to the final request (e.g. confirm order) without the payment step, replaying a captured request with Burp Repeater.
- **Negative or zero values**: quantity `-1`, price `0`, discount over 100%. Watch whether totals, refunds, or balances move the wrong way.
- **Race conditions**: send the same "redeem coupon" or "withdraw" request in parallel (Burp Turbo Intruder or Repeater group) and see if a one-time action applies twice.
- **Parameter tampering**: change prices, user IDs, or role flags the server should compute itself but instead reads from the request.
- **Workflow state**: reuse an old token or step after it should have expired; apply a discount code after checkout totals are locked.

## Method

1. Map the intended flow first: list each step, what the server checks, and what it assumes.
2. For every assumption, craft the request that violates it with my own test accounts only.
3. Stop at proof: a screenshot of the wrong total or doubled balance is enough. Never take real money or touch other users' data.

## Why it pays

Scanners cannot find these because there is no payload signature. Programs pay for them when the impact is financial: free items, inflated refunds, or bypassed limits.
