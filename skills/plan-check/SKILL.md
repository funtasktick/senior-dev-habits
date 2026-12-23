---
name: plan-check
description: Before building a feature or change, answer the 7 questions an experienced developer would ask - failure, data, undo, exposure, reuse, tests, and the strongest case against the plan. Use when a plan is drafted, or when the user asks to check a plan.
---

# Plan check

Run this on a plan **before any code is written**. The goal is to catch what nobody asked about.

1. Read the project's `CLAUDE.md` and `docs/decisions.md` (if present). Settled decisions are not re-argued unless
   the plan gives a concrete new reason.
2. Answer each question for the plan, in plain words, with file names where they help. "Not applicable" needs a reason.

| # | Question | What a good answer covers |
|---|---|---|
| 1 | **Failure:** what happens when this fails, and how do we find out? | Errors are logged or shown, never swallowed. Background jobs report failure honestly. |
| 2 | **Data:** what happens to existing users' data? | Database schema, stored formats, settings, exports, caches. Can data from the oldest version in use still load? Is there a tested upgrade path? |
| 3 | **Undo:** how do we roll it back or turn it off? | A feature flag, a reversible migration, or a stated reason why it can't be undone. |
| 4 | **Exposure:** what new risk does this add? | New permissions, data leaving the device or server, new public endpoints, access rules, third-party services, legal or store-policy changes, cost (cloud bills). How could someone misuse this, and how would we notice? |
| 5 | **Reuse:** what existing code does this duplicate or could it use? | Name the helpers. |
| 6 | **Tests:** how is it tested, and can a rule become an automatic check? | Unit tests, golden/snapshot tests for anything users rely on staying the same, a CI check for anything that could come back. |
| 7 | **Devil's advocate:** the three strongest reasons this design is wrong. | Argue against the plan honestly, then answer each point or change the plan. |

3. Check the plan against the seven patterns in `${CLAUDE_PLUGIN_ROOT}/skills/arch-review/patterns.md` (installed as a plugin) or `../arch-review/patterns.md` (copied by hand) (silent failure, unowned background work,
   unprotected promises to users, unversioned stored data, logic in UI, copy-paste structure, time read once). Flag
   any the plan would add.
4. If question 4 found new exposure (a new package, public endpoint, login, stored data, paid service or AI feature),
   answer the matching questions in `${CLAUDE_PLUGIN_ROOT}/skills/arch-review/security-questions.md` (installed as a plugin) or `../arch-review/security-questions.md` (copied by hand).
   Skip the ones that don't apply.
5. Output: the table filled in, a short list of changes to the plan, and any new entry for `docs/decisions.md`.
   Don't start writing code until the user has seen the answers.
