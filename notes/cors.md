# CORS misconfiguration — study note

Cross-Origin Resource Sharing is how a server tells browsers which other
origins may read its responses. The same-origin policy blocks reading by
default; CORS relaxes it. Bugs appear when a server reflects whatever
`Origin` it receives while also allowing credentials, so any site can read
authenticated responses from a victim's browser.

## Where to look

- API responses carrying `Access-Control-Allow-Origin` together with
  `Access-Control-Allow-Credentials: true`.
- Endpoints returning account data (profile, settings, API keys) that a
  cross-origin page would want to read.
- Origin checks done with substring or regex matching instead of an
  exact allowlist.

## Testing checklist (own accounts, in-scope target or lab only)

1. Send a request with my own test origin and see whether it is reflected
   in `Access-Control-Allow-Origin` alongside credentials allowed.
2. Probe lookalike origins: subdomains of the target, the target as a
   subdomain of mine, and origins with the target name as a prefix/suffix.
3. Check whether `null` origin is trusted (sandboxed iframes send it).
4. Confirm actual impact with my two test accounts: a page on my origin
   reading the other account's authenticated response. Reflection alone
   without sensitive data or credentials is usually not a finding.

## What counts as a finding

- A cross-origin page I control reading sensitive, authenticated data
  from my own test account because the origin check is broken. Stop at
  proof; never read other people's data.

## Defenses to recognize (so I don't report non-issues)

- Exact-match origin allowlist, no credentials with a wildcard origin,
  and sensitive endpoints that do not emit CORS headers at all.
- `Access-Control-Allow-Origin: *` on public, unauthenticated data is
  normally intended — move on.

Next step: PortSwigger Web Security Academy "CORS" labs (apprentice
level) after the first access-control lab.
