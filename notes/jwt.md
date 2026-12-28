# JWT vulnerabilities — study note

A JSON Web Token is three base64url parts joined by dots: header, payload,
signature. The payload is readable by anyone — it is encoded, not encrypted —
so trust comes only from the server verifying the signature correctly.

## Where to look

- Login/session tokens in cookies or `Authorization: Bearer` headers.
- Payload claims that decide identity or privilege: `sub`, `user_id`, `role`,
  `admin`, `exp`.
- Header fields the server might trust: `alg`, `kid`, `jku`, `x5u`.

## Testing checklist (own account, in-scope target or lab only)

1. Decode my own token and note which claims matter. Change nothing yet;
   first check whether the app even verifies the signature by sending the
   token with a corrupted signature and comparing the response.
2. Try `alg: none` with an empty signature (and case variants) — a server
   that accepts it is not verifying at all.
3. If the algorithm is HS256, check whether the secret could be weak or
   guessable from public wordlists in a lab setting; a cracked secret means
   I can sign any payload.
4. Watch for algorithm confusion: a server expecting RS256 that can be
   switched to HS256 using its own public key as the HMAC secret.
5. Check `kid` handling: a key ID that flows into a file path or database
   query may allow path traversal or injection to point at a known key.
6. Confirm expiry is enforced: an expired token from my own account should
   be rejected, not silently accepted.

## What counts as a finding

- A modified token (changed identity/role claim) that the server accepts
  with my own test accounts, proven minimally — e.g. account A presenting a
  token claiming to be account B and seeing only B's own test data.
- Stop at proof; never use a forged token against other people's accounts.

## Defenses to recognize (so I don't report non-issues)

- Strict algorithm allowlist, strong secret or proper asymmetric keys,
  `kid` resolved against a fixed key set, and expiry checked server-side.
- If tampered tokens are rejected consistently, the JWT handling is doing
  its job — move on.

Next step: PortSwigger Web Security Academy "JWT" labs (apprentice level)
after the first access-control lab.
