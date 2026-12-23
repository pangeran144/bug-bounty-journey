# Path traversal — study note

Path traversal (directory traversal) happens when an application takes a
filename or path from the user and joins it to a base folder without checking
where the result actually points. If `../` sequences survive, the request can
climb out of the intended folder and read files elsewhere on the server —
classic examples are config files, source code, or `/etc/passwd` on Linux.

## Where to look

- Parameters that name a file: `?file=`, `?page=`, `?template=`, `?download=`,
  image/avatar URLs, export and report downloads.
- Anything that returns file contents based on a name you control. Note the
  normal value first (e.g. `report.pdf`) and what a missing file returns —
  that error response is your baseline for "file not found" vs "file read".

## Testing checklist (own account, in-scope target or lab only)

1. Baseline: request the normal file, then a clearly nonexistent name, and
   compare status code, size, and error text.
2. Try climbing one level at a time: `../`, `../../`, and so on, aimed at a
   harmless known file. In a lab that is `/etc/passwd`; on a real program,
   stop at the smallest proof the rules allow and never read other users'
   data or secrets.
3. If plain `../` is stripped, try encodings the server might decode after
   the filter runs: URL encoding (`%2e%2e%2f`), double encoding
   (`%252e%252e%252f`), and backslashes on Windows (`..\`).
4. Try tricks for naive filters: `....//` (removing one `../` leaves another),
   `..;/` on some Java stacks, and a null byte (`%00`) in old PHP apps.
5. Check whether an absolute path works directly (`/etc/passwd`) — some code
   ignores the base folder entirely when the input starts with `/`.
6. Check required extensions: if the app appends `.pdf`, test whether a
   trailing fragment, query string, or encoding makes it read a different
   file than intended.

## What counts as a finding

- Reading a file outside the intended folder that you should not be able to
  reach, proven with the minimum content needed (a known harmless file or
  the first line only), then stop.
- Reading source code or config is usually higher severity because it can
  expose credentials or more bugs — report it without using any secret you
  happen to see.

## Defenses to recognize (so I don't report non-issues)

- The app maps an ID to a file server-side instead of accepting a path, or it
  canonicalizes the resolved path and verifies it still starts with the base
  folder. An allowlist of filenames is also strong. If traversal attempts all
  return the same "not found" as a missing file, move on.

Next step: PortSwigger Web Security Academy "Path traversal" labs
(apprentice level) after the first access-control lab.
