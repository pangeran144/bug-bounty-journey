# XSS testing checklist (study note)

Cross-site scripting is what happens when an app puts attacker-controlled
data into a page without encoding it for the context it lands in, so the
browser runs it as code instead of showing it as text. The bug is never
"the payload" — it is the missing output encoding at one specific sink.

## Three flavours

- **Reflected**: input from the request (query param, header, form field)
  is echoed straight into the response. Needs the victim to open a crafted
  link, so impact depends on delivery.
- **Stored**: input is saved (comment, profile name, support ticket) and
  rendered later to other users, often including admins. Usually the most
  valuable kind because it fires without a crafted link.
- **DOM-based**: the page's own JavaScript takes a source (`location.hash`,
  `document.referrer`, `postMessage` data) and writes it to a sink
  (`innerHTML`, `document.write`, `eval`) without sanitising. The payload
  may never reach the server, so server logs and WAFs see nothing.

## Context decides the payload

Before trying anything, find where the input lands:

- **HTML body**: need a new tag or event handler, e.g. an `<img>` with an
  `onerror`. If `<` and `>` are encoded, this context is closed.
- **Attribute value**: check whether the quote can be broken out of, or
  whether an event attribute can be added. An unquoted attribute is the
  easiest break-out.
- **JavaScript string**: look for unescaped quotes/backslashes, or a
  `</script>` sequence that ends the block early. JSON embedded in HTML is
  a classic spot: `</script>` inside a JSON string still closes the tag.
- **URL context** (`href`, `src`): `javascript:` schemes and quote
  break-outs matter more than tags.

Testing with a unique marker string first (and checking exactly how it is
encoded in the response) beats spraying payload lists blindly.

## Defences and their limits

- **Context-aware output encoding** is the real fix; a generic "strip
  `<script>`" filter is not, because event handlers and other tags remain.
- **CSP** can block inline script execution and limit exfiltration, but a
  policy with `unsafe-inline` or broad allowlists gives little protection.
  CSP is a seatbelt, not the brakes.
- **`HttpOnly` cookies** stop cookie theft via `document.cookie`, but XSS
  can still act as the victim from inside the page: read page content,
  submit forms, call the API with the victim's session.
- **Input validation** (allowlists for names, numbers, etc.) helps but
  cannot replace encoding, because the same data may be safe in one
  context and dangerous in another.

## What a good report shows

- The exact source and sink, with the minimal proof (an `alert` is fine
  for a lab; for a real program, a harmless marker that proves execution
  in the victim's origin).
- Who is affected (self-XSS only is usually not a bug), whether it is
  stored, and whether an admin or other users would trigger it.
- The encoding that is missing, so the fix is obvious: encode for the
  context, or sanitise with a maintained library before a DOM sink.

## Practice plan

- PortSwigger Web Security Academy XSS labs (apprentice first): reflected
  into HTML with nothing encoded, stored into HTML, DOM XSS in
  `document.write` and `innerHTML` sinks.
- For each lab, write down the context and which characters were encoded
  before looking at any hint.
