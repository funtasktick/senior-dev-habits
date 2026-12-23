<!-- Copy the sections below into your project's CLAUDE.md and fill in the <angle brackets>. -->

## Checks (must all pass before a build is handed over)
- Build and test: `<your build + test + lint command>`
- Extra checks: `<ratchet scripts, security-rules tests, etc.>`
- Stack notes: see `<path to the stacks/ file for your platform, if any>`.

## Plan checklist (answer in every plan, before any code; or run /plan-check)
1. **Failure:** what happens when this fails, and how do we find out? (no swallowed errors)
2. **Data:** what happens to existing users' data, stored formats and settings? Upgrade path tested?
3. **Undo:** how is it rolled back or turned off?
4. **Exposure:** new permissions, data leaving the device or server, public endpoints, access rules, third parties, legal or store-policy changes, cost? How could someone misuse it, and how would we notice?
5. **Reuse:** what existing code does this duplicate or could it use?
6. **Tests:** how is it tested, and can the rule become an automatic check?
7. **Devil's advocate:** the three strongest reasons this design is wrong, and the answer to each.
Settled decisions live in `docs/decisions.md`: read before changing them, add one when a plan settles something.

## Reviews
- **Every change:** `/simplify`, `/code-review` and `/security-review` on the change; fix the findings before calling it done.
- **Before every release:** `/release-review` (the same three over the whole code base, then the checks).
- **Every 2-3 releases or before a big change:** `/arch-review`.
- A finding that could come back becomes an automatic check (test, lint rule, ratchet script).
