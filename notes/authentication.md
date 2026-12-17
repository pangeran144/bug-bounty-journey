# Authentication — testing checklist

Study note (2026-12-10), written before the authentication labs. To be revised with real lab observations later.

## The mental model

Authentication answers "who is asking?" — the first of the three checks from the [access control note](access-control-idor.md). It breaks in three places:

1. **Credential checking** — the login form itself accepts something it shouldn't.
2. **Session handling** — after login, the token that proves identity can be guessed, fixed, or kept alive too long.
3. **Recovery flows** — password reset / "forgot password" is a second login door, often weaker than the first.

## What to look at in a login form

- **Error messages:** "user does not exist" vs "wrong password" leaks which usernames are valid (username enumeration). One generic message for both is the fix.
- **Response timing / size differences** can leak the same thing even when the text is identical.
- **Rate limiting:** is there lockout or throttling after repeated failures? (Test gently, only on my own account, only where allowed — no aggressive brute force.)
- **Password policy:** minimum length, breached-password checks, and whether the policy is enforced server-side, not just in the form.
- **Stay-logged-in / remember-me cookies:** what do they contain? A predictable value (username, timestamp, simple hash) is a session waiting to be forged.

## Session token checks

- Is the session ID long and random, or sequential/predictable?
- Does the session ID change after login (session fixation if it doesn't)?
- Does logout actually invalidate the token server-side, or only delete the cookie in the browser?
- Does changing the password kill other existing sessions?

## Password reset checks

- Is the reset token random, single-use, and short-lived?
- Does the reset link leak through the `Referer` header to third-party resources on the reset page?
- Can the token be reused after a successful reset, or used for a different account by swapping an ID parameter?
- Does the "email sent" response reveal whether the account exists?

## Things that are NOT proof of a bug

- My own account locking after my own failed attempts — that's the control working.
- A long session lifetime on its own, without a way to steal or guess the token.
- Username enumeration on a site where usernames are public by design (e.g. public profiles) — severity depends on context.

## Reporting discipline

- Only my own accounts, only in-scope targets, smallest possible proof.
- For enumeration: two responses (valid vs invalid user) side by side is the whole report.
- Never actually take over or lock out someone else's account to "prove" impact.
