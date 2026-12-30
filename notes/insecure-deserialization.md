# Insecure deserialization — study note

Serialization turns an object into bytes/text so it can be stored or
sent; deserialization rebuilds the object from that data. It becomes a
vulnerability when an app deserializes data an attacker can control —
a cookie, hidden field, or API payload — without verifying it was not
tampered with, because rebuilding the object can trigger code paths
the developer never intended to expose.

## Where to look

- Opaque blobs in cookies, hidden form fields, or request bodies:
  base64 that decodes to structured data, Java serialized streams
  (often starting with `rO0`), PHP `O:...` objects, Python pickle,
  .NET ViewState, Ruby Marshal.
- Values that change predictably when I change my own account state
  (role, user id, theme) — that hints the blob carries object fields.
- Error messages naming a deserializer or class when I send a
  malformed blob in a lab.

## Testing checklist (own accounts, in-scope target or lab only)

1. Decode my own blob first. If fields are readable (e.g. a role or
   user id in plain structure), that is data exposure worth noting.
2. In a lab, flip one harmless field in my own object (e.g. my own
   display flag) and see whether the server accepts the modified
   object without a signature check. Acceptance = integrity is missing.
3. Stop at that minimal proof. Gadget chains that escalate to remote
   code execution are beyond a first proof, and firing one at a real
   program can cross scope rules and cause real damage.
4. Note whether the blob is signed (HMAC) or encrypted with integrity:
   a signed blob I cannot forge is the defense working, not a finding.

## What counts as a finding

- The server deserializing my modified object with no integrity
  check, shown with a harmless field change on my own account.
  Impact depends on what classes/gadgets exist server-side, but the
  proof stays at "my tampered object was trusted".

## Defenses to recognize (so I don't report non-issues)

- Not deserializing untrusted input at all (plain JSON data instead
  of native objects), signing serialized data with a server-side key,
  allowlisting classes that may be rebuilt, and keeping deserializers
  patched. Base64 alone is encoding, not protection.

Next step: PortSwigger Web Security Academy "Insecure
deserialization" labs (apprentice level) after the first
access-control lab.
