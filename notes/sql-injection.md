# SQL injection testing checklist (study note)

SQL injection is what happens when user input is concatenated into a SQL
query instead of being sent as a bound parameter, so the input can change
the query's logic. The bug is the missing parameterisation at one specific
query — the payload is secondary, same lesson as XSS and output encoding.

## Where to look

- Any parameter that plausibly reaches a database: ids, search boxes,
  sort/order fields, filters, login forms, report parameters.
- Second-order spots: a value stored safely on signup (e.g. a username)
  that a later query concatenates unsafely.
- Sort columns and table names often cannot be bound parameters, so apps
  interpolate them — check whether they are allowlisted.

## Confirming it, gently

- Start with syntax probes: a single quote, then compare `AND 1=1` vs
  `AND 1=2` style boolean pairs. A consistent difference in the response
  (content, length, status) is the signal, not one error page.
- Error-based: a database error that echoes query structure confirms the
  input reached the SQL parser.
- Time-based (blind): a conditional delay proves execution when nothing
  is reflected — keep delays short and rare; it is the slowest, noisiest
  proof and rarely needed once boolean behaviour is shown.
- Stop at proof: showing the query logic can be influenced (or reading
  one harmless value like the database version in a lab) is enough for a
  report. Never dump other users' data to "prove impact".

## What a good report shows

- The exact parameter and request, the boolean pair that flips the
  response, and which database behaviour it demonstrates.
- Whether it is in-band, error-based, or blind, and what data class the
  query touches (auth, orders, admin) without extracting real records.
- The fix: parameterised queries / prepared statements everywhere,
  allowlists for identifiers that cannot be bound, least-privilege DB
  user so one injection cannot read the whole schema.

## Practice plan

- PortSwigger Web Security Academy SQL injection labs (apprentice first):
  WHERE-clause retrieval, login bypass, UNION-based column counting.
- For each lab, write down which probe first proved injection before
  looking at any hint, and revise this note with real observations.
