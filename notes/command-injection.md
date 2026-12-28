# OS command injection — study note

OS command injection happens when an application builds a shell command out
of user input without keeping that input separate from the command itself.
If the app runs something like `convert <filename> out.png` and I control
`<filename>`, a value containing shell syntax (`;`, `&&`, `|`, backticks,
`$(...)`) may run a second command of my choosing with the app's privileges.
That is usually critical: it can mean reading files, changing data, or full
server takeover — so proof must stay minimal.

## Where to look

- Features that smell like a shell tool behind the scenes: image conversion,
  PDF generation, ping/traceroute/network diagnostics, archive extraction,
  file renaming, email sending, backup/export jobs.
- Parameters that become part of a filename, hostname, email address, or
  format string passed to an external program.
- Note the normal response and timing first. A baseline error message is how
  I tell "command failed" apart from "my input was treated as plain data".

## Testing checklist (own account, in-scope target or lab only)

1. Baseline: send a normal value, then a value with a harmless shell
   separator and nothing after it, and compare status, size, and timing.
2. Try the common separators one at a time: `;`, `&&`, `||`, `|`, a newline
   (`%0a`), `$(...)`, and backticks. Which one works depends on how the
   command is built and which shell runs it.
3. If output is visible, use the smallest harmless proof the rules allow —
   in a lab, something like `whoami` or `id`. On a real program, stop as
   soon as execution is proven; never read other users' data or secrets.
4. If output is blind (nothing comes back), use timing: a separator plus a
   delay command (e.g. `sleep 5` in a lab) and check whether the response
   actually takes ~5 seconds longer than baseline, repeatably.
5. Another blind option is an out-of-band interaction to a collaborator
   domain I control, but only if the program rules allow it.
6. Watch for filters: if spaces or separators are blocked, note exactly what
   is rejected. Encoding tricks only matter if the server decodes after the
   filter runs — don't brute-force past a filter that clearly holds.

## What counts as a finding

- A command I injected actually executes, proven with minimum impact:
  `whoami` output, a repeatable timing delay, or one out-of-band hit.
- Severity is usually high/critical because the command runs as the app
  user. Report the exact parameter and payload, then stop — no exploring
  the filesystem, no persistence, no using any secret I happen to see.

## Defenses to recognize (so I don't report non-issues)

- The app calls the program with an argument list instead of a shell string
  (no shell involved), or it validates input against a strict allowlist
  (e.g. only letters, digits, and a fixed extension for a filename).
- If separators are treated as literal characters and errors match the
  baseline, the input is probably passed safely — move on.

Next step: PortSwigger Web Security Academy "OS command injection" labs
(apprentice level) after the first access-control lab.
