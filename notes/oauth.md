# OAuth 2.0 vulnerabilities — study note

OAuth lets an app delegate login to a provider (Google, GitHub, etc.) instead
of handling passwords itself. The flow moves tokens and authorization codes
through the browser, so most bugs are about where those values can be sent,
replayed, or attached to the wrong account.

## Where to look

- "Login with X" buttons and the redirect to the provider: `client_id`,
  `redirect_uri`, `response_type`, `scope`, and `state` parameters.
- The callback endpoint that receives the `code` or `access_token`.
- Account-linking settings: connecting a social account to an existing
  password account.

## Testing checklist (own accounts, in-scope target or lab only)

1. Check `state`: it should be an unpredictable value tied to my session.
   If it is missing or not verified on the callback, the flow may be open
   to login CSRF — an attacker attaching their provider account to a
   victim's session.
2. Probe `redirect_uri` validation with my own flow: subdomains, path
   traversal, `@` tricks, and open-redirect parameters on the allowed host.
   A loose check can leak the authorization code to an attacker site.
3. See whether the authorization code can be replayed, or used after
   logout, and whether it is bound to the client that requested it.
4. In account linking, test whether linking is confirmed with the account
   password and whether an unverified provider email can take over an
   existing account with the same address.
5. Check token handling after login: access tokens in URLs tend to leak
   through logs, referrers, and browser history.

## What counts as a finding

- A code or token from my own test account delivered to a redirect I
  control, a login CSRF proven between my two test accounts, or an
  account-linking takeover between accounts I own. Stop at proof; never
  touch other people's accounts or tokens.

## Defenses to recognize (so I don't report non-issues)

- Exact-match `redirect_uri` allowlist, `state` (and PKCE) verified,
  single-use short-lived codes, and password confirmation before linking.
- If redirects are strict and state is checked, the flow is doing its
  job — move on.

Next step: PortSwigger Web Security Academy "OAuth authentication" labs
(apprentice level) after the first access-control lab.
