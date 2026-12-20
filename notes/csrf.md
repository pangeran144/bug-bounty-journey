# CSRF — study note

Cross-Site Request Forgery tricks a logged-in victim's browser into sending a
request the victim did not intend. The server sees a valid session cookie and
assumes the user meant it. The bug is missing proof of intent, not missing
authentication.

## What to check

- **State-changing requests**: password/email change, transfer, delete,
  settings update. If a simple form POST (or even a GET) does it, test CSRF.
- **Anti-CSRF token**: is there one? Is it checked server-side, tied to the
  session, and unpredictable? Try removing it, sending an empty value, or
  reusing another account's token with my own two test accounts.
- **SameSite cookies**: `SameSite=Lax` blocks most cross-site POST cookies,
  `Strict` blocks more, `None` allows them. Check the actual `Set-Cookie`
  header instead of assuming.
- **Referer / Origin checks**: if the app relies on them, see whether the
  header can be omitted or spoofed in a lab setting.
- **Content-Type tricks**: a form can only send a few content types. If the
  server accepts `text/plain` where it expects JSON, a cross-site form may
  still forge the body.

## Method

1. In a lab or with my own accounts, capture the sensitive request in Burp.
2. Build a minimal HTML page that auto-submits the same request cross-site.
3. Open it while logged in as the victim test account and check whether the
   change actually happened server-side.
4. Stop at proof: one changed setting on my own account is enough.

## Why it matters

CSRF alone is often low severity, but chained with an email-change it becomes
account takeover via password reset. Report the full chain and the exact
preconditions (victim logged in, visits attacker page), not just "no token".
