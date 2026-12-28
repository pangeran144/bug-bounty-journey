# GraphQL API vulnerabilities — study note

GraphQL exposes one endpoint where the client asks for exactly the fields
it wants. That flexibility is the attack surface: if the server does not
check authorization per field and per object, a query can ask for data the
UI never shows — other users' objects by ID, or fields meant for admins.

## Where to look

- Endpoints like `/graphql` in scope, especially ones the web or mobile
  app already uses with my own test account.
- Introspection left enabled in production, revealing the full schema:
  types, fields, and mutations I would never guess from the UI.
- Mutations that change state (update profile, change email, grant role)
  reachable with a low-privilege account.

## Testing checklist (own accounts, in-scope target or lab only)

1. With account A, query my own object; then change only the ID to
   account B's object and see whether the server returns B's data.
2. Ask for fields the UI does not display (e.g. `isAdmin`, internal
   notes, other users' email) and check whether they come back.
3. Try a mutation with account A that should be admin-only, using B or
   myself as the target — never a real user.
4. Check batching/aliasing: many aliased copies of one query in a single
   request can bypass rate limits on sensitive operations.
5. Stop at minimal proof with my two test accounts; a schema alone
   (introspection on) is usually informational, not a finding.

## What counts as a finding

- Reading or modifying my other test account's data through a field or
  mutation my account should not reach. Impact shown with A vs B only.

## Defenses to recognize (so I don't report non-issues)

- Per-field and per-object authorization on the server, introspection
  disabled or restricted in production, query depth/cost limits, and
  rate limiting that counts aliased operations individually.

Next step: PortSwigger Web Security Academy "GraphQL API vulnerabilities"
labs (apprentice level) after the first access-control lab.
