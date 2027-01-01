# Prototype pollution — study note

In JavaScript, objects inherit properties from a shared prototype.
If an app merges user-controlled JSON into an object without blocking
keys like `__proto__`, an attacker can add properties to that shared
prototype, so objects created afterwards unexpectedly carry those
values — sometimes flipping a default like `isAdmin` or a config flag.

## Where to look

- JSON merge / deep-extend helpers that accept nested user input.
- Settings or profile update endpoints that accept arbitrary keys.
- Query-string parsers that build nested objects from bracket syntax.

## Testing checklist (own accounts, in-scope target or lab only)

1. Send a harmless marker first, e.g. `{"__proto__":{"polluted":"yes"}}`,
   on my own account or in a lab.
2. Check whether a fresh object/response now shows the marker where it
   should not — that is the proof, nothing more.
3. Stop there: do not chain into privilege changes on a real program
   beyond what the scope and rules allow.

## What counts as a finding

- The marker appearing on objects that never set it, showing the shared
  prototype was modified, ideally tied to a security-relevant default.

## Defenses to recognize (so I don't report non-issues)

- Blocking `__proto__`, `constructor`, and `prototype` keys during
  merges, using `Object.create(null)` maps, or schema-validating input
  so unexpected keys never reach the merge.

Next step: PortSwigger Web Security Academy "Prototype pollution" labs
after the first access-control lab.
