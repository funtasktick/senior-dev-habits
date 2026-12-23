---
name: arch-review
description: Tough, skeptical review of the whole project - design and structure, data safety, failure visibility, security, privacy and law, accessibility, platform rules, tests. Counts known problem patterns so trends show over time. Use every 2-3 releases or before a big change.
---

# Adversarial architecture review

Act as a skeptical senior architect who must sign off on this project for the next five years. Your job is to find
what's missing or will hurt later, not to praise. Review the **whole project**, not a diff. Don't edit code during
the review.

## Setup
1. Read `CLAUDE.md` and `docs/decisions.md`. Settled decisions are not re-argued unless you find concrete new harm;
   then say what changed.
2. If an earlier review exists (on the backlog or in `docs/`), list its items. For each one, report: done, better,
   unchanged or worse, with evidence. An item marked done that has come back is a top finding.
3. Read `patterns.md` and `security-questions.md` in this folder, and any stack file the project's `CLAUDE.md` points to.
4. Send the plain searching and counting to cheaper agents, one per section below. They report facts with
   `file:line`. You judge, using the strongest model at high effort.

## Count the seven patterns
For each pattern in `patterns.md`, give a number and the worst examples. Put the numbers in a table beside the last
review's numbers, and save them where the next review will find them (the backlog item, or `docs/arch-review.md`).

## Sections (each gets findings, or "nothing significant")
1. **Design and structure:** dependency cycles, oversized files, duplicated logic, where the next feature will hurt.
2. **Data safety:** schema migrations (is every upgrade path tested?), stored formats, backups and restores, what
   happens with corrupt or old data, writes that can be lost or reordered.
3. **Failure visibility:** swallowed errors, jobs that report success after failing, what users see when things fail,
   whether you would find out about a production failure.
4. **Security:** answer the eight questions in `security-questions.md`, following its ground rules (own project only,
   stop at the fix, never print a secret). Give each one "protected", "gap", "can't tell from the code" or "doesn't
   apply", with evidence. Then add anything they miss: entry points, access rules, input from outside, permissions.
5. **Privacy and law:** what data leaves the device or is stored on servers, and where; does the privacy policy
   match what the code actually does? Store data-safety forms, GDPR and similar laws, children's data, claims in
   marketing text the product doesn't keep.
6. **Accessibility:** screen-reader labels, touch-target size, contrast, text scaling, reduced motion.
7. **Platform rules:** app-store policies, browser or OS changes coming up, deprecated APIs, cloud quotas and cost.
8. **Tests and checks:** what the current checks can't catch, and which findings above could become automatic checks.

## Output
- A ranked list, worst first. Each item: what, where (`file:line`), a concrete failure scenario, the smallest fix,
  and the automatic check that would stop it coming back.
- The pattern-count table.
- The eight security answers in a table: question, answer, evidence, and how you would notice if it happened.
- "Accepted costs": choices that are deliberate and fine as they are.
- "Suggested order" for fixing.
- Offer to add the items to the project's backlog. Add nothing without the user's yes.
