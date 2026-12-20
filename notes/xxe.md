# XXE — study note

XML external entity injection: an application parses user-supplied XML with external entities enabled, so a crafted `<!ENTITY>` can make the parser read local files or fetch internal URLs and return the result.

## What to test

- **XML inputs**: SOAP endpoints, SVG uploads, DOCX/XLSX imports, SAML responses, any `Content-Type: application/xml` request I can convert from JSON.
- **Basic entity**: define `<!ENTITY xxe "test">` and reference `&xxe;` in a field the response echoes. If "test" comes back, entities resolve.
- **File read**: `<!ENTITY xxe SYSTEM "file:///etc/passwd">` in a lab or my own test target. On real programs, stop at a harmless proof file or hostname, never secrets.
- **Blind XXE**: nothing echoed. Use an external DTD on my own server and parameter entities to exfiltrate via callback, or trigger error messages containing the file content.
- **SSRF via XXE**: point the entity at internal URLs (`http://localhost/admin`, cloud metadata) when direct SSRF inputs do not exist.
- **SVG upload**: an SVG is XML. If the app renders or converts it server-side, entities inside may resolve.

## Method

1. Find an XML parser in the request path, prove entity expansion with a harmless string.
2. Escalate one step: file read of a known harmless file, or a callback to my server.
3. Stop at minimal proof; never read credentials or other users' files.

## Why it pays

XXE combines file disclosure and internal network access in one payload, and it hides in file-upload and import features that scanners rarely exercise properly.
