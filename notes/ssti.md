# Server-side template injection (SSTI) — study note

SSTI happens when user input is pasted into a server-side template
instead of being passed as data, so the template engine evaluates it.
Unlike XSS (runs in a browser), SSTI runs on the server, which is why
it can escalate to reading files or remote code execution.

## Where to look

- Inputs reflected in server-rendered pages, emails, PDFs, or error
  pages: names, greetings, search terms, custom subjects.
- Error messages that leak the template engine (Jinja2, Twig,
  Freemarker, Velocity, ERB), which tells me the exact syntax.

## Testing checklist (own accounts, in-scope target or lab only)

1. Probe with a harmless math expression in the engine's syntax
   (e.g. `{{7*7}}`): if the page shows 49 instead of the literal text,
   the input is being evaluated.
2. Confirm with a second expression (e.g. `{{7*'7'}}`) to tell engines
   apart — different engines answer differently.
3. Stop at the minimal proof that evaluation happens. Reading files or
   running commands is beyond what a first proof needs, and on a real
   program it can cross scope rules.
4. Check whether the same field is also reflected elsewhere (email,
   PDF export) — a stored template injection fires for whoever opens
   that output, not just me.

## What counts as a finding

- My input evaluated by the template engine in a lab or in-scope
  target, shown with a harmless expression. Impact escalates from
  there, but the proof stays minimal.

## Defenses to recognize (so I don't report non-issues)

- User input passed as template variables, never concatenated into the
  template string; sandboxed engines; autoescaping alone does not fix
  SSTI, it only fixes XSS.

Next step: PortSwigger Web Security Academy "Server-side template
injection" labs (apprentice level) after the first access-control lab.
