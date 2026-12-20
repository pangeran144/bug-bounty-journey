# SSRF — study note

Server-side request forgery: the application fetches a URL supplied by the user (image import, webhook test, PDF render, link preview) without restricting where it may point. The request then comes from the server, inside its network.

## What to test

- **URL parameters**: any field that takes a URL or hostname — `url=`, `callback=`, `image=`, `feed=`. First point it at a server I control (Burp Collaborator) and confirm the server really fetches it.
- **Localhost and internal ranges**: `http://localhost/admin`, `http://127.0.0.1:8080`, internal hostnames like `http://intranet`. Admin panels often trust requests from localhost.
- **Cloud metadata**: `http://169.254.169.254/latest/meta-data/` on AWS-style setups. Stop at proof that it responds; never exfiltrate real credentials.
- **Filter bypasses**: alternate IP spellings (`2130706433`, `0x7f000001`), DNS names resolving to internal IPs, redirects from an allowed domain to an internal one, `@` confusion (`http://allowed.com@127.0.0.1`).
- **Blind SSRF**: no response body shown. Use timing and out-of-band callbacks to confirm, and error messages that differ for open vs closed ports.

## Method

1. Find a fetch feature, prove server-side fetching with my own callback server.
2. Map what it can reach: localhost ports, internal hosts, metadata endpoint — with my own test account only.
3. Stop at minimal proof (a status code or title), never read other users' data or real secrets.

## Why it pays

SSRF turns one small input into internal network access: admin panels, internal APIs, cloud credentials. Programs rate it high when internal reach is proven.
