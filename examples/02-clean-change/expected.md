# Expected review

**Verdict:** Approve

## Must find

Nothing. The change renames a parameter and switches string concatenation to a template literal. Behaviour is identical for every input, and the exported name is unchanged.

## Must not report

- Any Blocking or Should fix finding.
- Invented concerns such as "missing input validation" or "no tests", since the change adds no behaviour.
- A list of nits to fill space. At most one nit is acceptable, and only if it names the change to make and what gets worse without it.
- Nits about an equivalent way to write the template literal, or a preference for a different parameter name.

The review should say plainly that the change looks good and what was checked.
