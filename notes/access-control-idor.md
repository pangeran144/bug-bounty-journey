# Access control & IDOR — testing checklist

Study note (2026-12-09), written before solving the first lab. To be revised with real lab observations later.

## The mental model

Every request that touches an object should pass three server-side checks:

1. **Authentication** — who is asking?
2. **Authorization** — is this user allowed to perform this action?
3. **Object ownership** — does this specific object belong to (or is it shared with) this user?

IDOR (Insecure Direct Object Reference) is what happens when check 3 is missing: the server trusts the object ID in the request (`/orders/1234`, `{"user_id": 42}`) without verifying it belongs to the caller.

- **Horizontal escalation:** user A reads/edits user B's data at the same privilege level.
- **Vertical escalation:** a normal user reaches admin-only functions (e.g. an unprotected `/admin` panel).

## Two-account test method

1. Create accounts A and B that I own. Never test against other people's data.
2. As B, perform an action and capture the request (Burp Suite): note every object ID in the URL, body, and headers.
3. Replay the same request as A, keeping B's object ID.
4. Compare: if A gets B's data or the action succeeds, authorization is missing. If the server returns 401/403/404, the control works — note which one, it hints at how the app is built.
5. Repeat for read, update, and delete separately; apps often protect one verb and forget another.

## Where IDs hide

- URL path and query string: `/profile?id=...`, `/api/invoices/987`
- JSON/form body fields: `account_id`, `document_id`, `owner`
- Headers and cookies that carry a user or tenant ID
- Indirect references: sequential filenames, predictable export/download links

## Things that are NOT proof of a bug

- Data that is public by design (public profiles, published posts).
- An ID being predictable on its own — predictability plus missing authorization is the bug.
- My own data returned to my own account, obviously.

## Things that are NOT a fix

- Hiding links/buttons in the frontend.
- Using UUIDs instead of sequential IDs (harder to guess ≠ checked).
- Checking ownership on the "view" endpoint but not on "edit"/"delete".

## Reporting discipline

- Stop at the smallest proof: my account A touching my account B's object is enough.
- Record the exact request/response pair for A vs B; that diff is the report.
- Only test inside a program's stated scope.
