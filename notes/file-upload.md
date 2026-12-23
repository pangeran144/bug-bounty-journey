# File upload vulnerabilities — study note

A file upload feature becomes a vulnerability when the server trusts what the
user sends: the filename, the extension, the `Content-Type`, or the file
contents. The worst case is uploading a web shell (for example a `.php` file
that the server then executes), but even without code execution, uploads can
lead to stored XSS (an SVG or HTML file served from the site's own origin),
path traversal (a crafted filename escaping the upload folder), or overwriting
existing files.

## Where to look

- Avatar / profile picture, document attachments, import features (CSV, XML),
  and any "upload" button in settings.
- Note where the file ends up: is the URL predictable, served from the main
  domain or a separate storage domain, and does the server execute it or just
  serve it back?

## Testing checklist (own account, in-scope target or lab only)

1. Upload a harmless baseline file first (a real PNG) and record the returned
   URL and response.
2. Try changing only the extension (`.png` → `.php`, `.phtml`, `.php5`,
   `.asp`, `.jsp` depending on the stack) and see which check fires, if any.
3. Try double extensions (`shell.php.png`, `shell.png.php`) and case tricks
   (`.pHp`) — some servers and filters disagree about what the final
   extension is.
4. Change the `Content-Type` header while keeping the content, and vice versa:
   a filter that only reads the header is easy to walk past.
5. For image checks, embed a harmless marker inside a valid image's metadata
   or trailing bytes (a polyglot) instead of sending a raw script.
6. Try an SVG with a harmless script marker to test stored XSS — SVG is XML,
   so it can carry JavaScript that runs when someone opens the file directly.
7. Check the filename itself: `../` sequences, absolute paths, very long
   names, and names that collide with existing files (overwrite risk).
8. Check size and count limits, and whether the upload is scanned or renamed
   to a random name (random renaming + separate storage domain is the strong
   defense).

## What counts as a finding

- Uploaded file executes server-side → critical, stop at a harmless proof
  (e.g. a file that only prints a fixed string), never a real shell.
- SVG/HTML served from the main origin with script running → stored XSS.
- Filename traversal writing outside the upload folder, or overwriting
  another user's file → report with your own two test files.

## Defenses to recognize (so I don't report non-issues)

- Allowlist of extensions *and* content sniffing, files renamed randomly,
  stored outside the web root or on a separate domain, served with
  `Content-Disposition: attachment` and a safe `Content-Type`. If all of that
  is in place, the upload is probably fine — move on.

Next step: PortSwigger Web Security Academy "File upload vulnerabilities"
labs (apprentice level) after the first access-control lab.
