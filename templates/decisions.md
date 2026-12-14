# Decisions

One entry per decision: what was decided, why, and what was rejected. Newest at the bottom.

Read this before changing anything listed here. Add an entry whenever a plan settles something that a later session
(human or AI) could undo by accident.

## D1. <Short title>
- **Decision:** <what we do>
- **Why:** <the reason, in a sentence or two>
- **Rejected:** <the alternatives, and why not>
- **Cost accepted:** <what we give up, if anything>
- **Enforced by:** <the test, lint rule or script that fails if this is broken, if any>

<!--
Examples of decisions worth recording:
- "We store no personal data on the server; everything is on the device."  Enforced by: permission check in CI.
- "Ids saved in user data never change."  Enforced by: golden test of the id list.
- "No state-management framework; plain components and hooks."  Cost accepted: some large components.
- "All writes go through one queue."  Enforced by: lint rule against floating promises.
-->
