# senior-dev-habits

**The checks an experienced developer does without being asked, packaged as Claude Code skills, for people who build software with AI.**

AI coding tools write tidy code quickly. What they usually miss is what nobody asked for:

- error handling nobody will ever see fail,
- what happens to users' saved data when a format changes,
- how to undo a release,
- security and privacy gaps,
- code that becomes painful to change a year from now.

Experienced developers check these things out of habit. Newer developers often don't know to ask. This repo turns those habits into steps your AI assistant follows every time.

## What's inside

| Piece | What it does | When to use it |
|---|---|---|
| [`plan-check`](skills/plan-check/SKILL.md) skill | Asks 7 hard questions about a plan before any code is written: failure, data, undo, exposure, reuse, tests, and the best case against the plan. | Before every feature or change. |
| [`release-review`](skills/release-review/SKILL.md) skill | Reviews the **whole** code base, not just the latest change, then fixes what it finds and runs your checks. | Before every release. |
| [`arch-review`](skills/arch-review/SKILL.md) skill | A tough, skeptical review of the design: structure, data safety, security, privacy and law, accessibility, platform rules. It counts problems so you can see the trend. | Every 2-3 releases, or before a big change. |
| [`patterns.md`](skills/arch-review/patterns.md) | Seven problems that creep into code written quickly with AI: how to spot each one, why it hurts, and an automatic check that stops it coming back. | Reference for the skills, and for you. |
| [`security-questions.md`](skills/arch-review/security-questions.md) | Eight plain-language security questions for small projects, including risky packages, leaked keys and hidden instructions aimed at your AI. Based on MITRE ATT&CK®, a public catalogue of what real attackers do. | Reference for the skills, and for you. |
| [`templates/`](templates/) | A `decisions.md` log and a CLAUDE.md snippet to set up the habits in a project. | Once per project. |
| [`stacks/`](stacks/) | Extra checks for specific platforms: Android, and web apps on Firebase. | Add the one for your stack. |

## Words used here

- **CLAUDE.md:** a notes file in your project that Claude Code reads at the start of every session.
- **Skill:** a set of instructions Claude Code follows when you type its name, like `/plan-check`.
- **Automatic check:** a test or script that runs on every change and fails if something is wrong (often called CI).
- **Ratchet:** an automatic check that only gets stricter: "no more than 12 of these", lowered as you fix them.
- **Golden test:** a test that pins an exact output, so any change to it is noticed.
- **Migration:** the step that upgrades users' stored data when its format changes.

## The idea in four lines

1. **Ask before building:** answer the 7 questions for every plan.
2. **Write decisions down:** the AI forgets between sessions; `decisions.md` doesn't.
3. **Review the whole thing before each release:** each review of a small change looks fine on its own, but problems build up across many changes.
4. **Turn every finding into an automatic check:** a test or script that fails if the mistake comes back. Reviews are easy to forget to run; checks run every time.

## Install

You need [Claude Code](https://claude.com/claude-code).

**Option 1: as a plugin (easiest).** In Claude Code's chat box, type:

```
/plugin marketplace add funtasktick/senior-dev-habits
/plugin install senior-dev-habits@senior-dev-habits
```

Then type `/reload-plugins` or start a new session. The skills are named
`/senior-dev-habits:plan-check`, `/senior-dev-habits:release-review` and `/senior-dev-habits:arch-review`.

**Option 2: copy the files.** Copy the three folders in `skills/` (keep them together: two of them read
files in `arch-review/`) into your project's `.claude/skills/` folder, or into `~/.claude/skills/` for every
project. The skills are then named `/plan-check`, `/release-review` and `/arch-review`.

**Then, in each project (either option):**
1. Copy [`templates/CLAUDE-snippet.md`](templates/CLAUDE-snippet.md) into your project's `CLAUDE.md` and fill in
   your build and test command.
2. Copy [`templates/decisions.md`](templates/decisions.md) to `docs/decisions.md` in your project.
3. If there's a file in `stacks/` for the technology you build on, copy it into your project (for example into
   `docs/`) and put its path in the "Stack notes" line of your `CLAUDE.md`.

The skills use Claude Code's built-in `/simplify`, `/code-review` and `/security-review` where they exist, and fall
back to their own instructions where they don't.

## Honest limits

- This came out of one real project, a mobile app built by one person with AI. It has not been tested widely yet.
- Reviews by an AI catch a lot, but not everything. Before anything high-stakes (payments, health data, children's data), pay an experienced human to review it.
- The security questions are a starting point, not a security test. They only read your own project, never probe live systems, and can't prove it's safe. Claude's safeguards may occasionally block a security check; the skills then report it as "not covered".
- Whole-code-base reviews use a lot of your Claude usage allowance. That's why `release-review` runs once per release, not on every change.

## Contributing

Ideas, new stack files and better checks are welcome. Please open an issue first for large changes.

## License

[MIT](LICENSE)

MITRE ATT&CK® and ATT&CK® are registered trademarks of The MITRE Corporation. This project isn't affiliated with or
endorsed by MITRE. Technique names and IDs are used under MITRE's terms; see the notice in
[`security-questions.md`](skills/arch-review/security-questions.md#credit-and-licence).
