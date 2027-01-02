# Web cache poisoning — study note

A cache stores a response so later visitors get it without hitting the
origin. If the cache key ignores something that changes the response —
an unkeyed header like `X-Forwarded-Host`, a query parameter, a cookie —
an attacker can get a poisoned response stored and served to everyone
else who requests that URL.

## Where to look

- Pages behind a CDN or reverse proxy that reflect request headers into
  the response (host, forwarded-for, user-agent based content).
- Responses with cache headers (`Cache-Control: public`, `Age`, `X-Cache`)
  on pages that also vary by unkeyed input.
- Fat GET / parameter cloaking setups where the cache and origin parse
  the query string differently.

## Testing checklist (own accounts, in-scope target or lab only)

1. Confirm the page is cacheable and note the cache key behavior with a
   harmless cache-buster parameter on my own request.
2. Send one benign marker through a suspected unkeyed input and check
   whether it is reflected in the response.
3. Re-request the same URL without the marker: if the marker is still
   served from cache, that is the proof — stop there and report it,
   do not leave a poisoned page up for real visitors.

## What counts as a finding

- A stored response containing attacker-controlled content being served
  to a clean follow-up request, ideally on a page real users visit.

## Defenses to recognize (so I don't report non-issues)

- Including every response-varying input in the cache key (`Vary`
  headers), not reflecting unvalidated headers, and marking
  personalized responses `Cache-Control: private, no-store`.

Next step: PortSwigger Web Security Academy "Web cache poisoning" labs
after the first access-control lab.
