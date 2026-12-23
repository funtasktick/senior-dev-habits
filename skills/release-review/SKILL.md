---
name: release-review
description: Before a release - run /simplify, /code-review and /security-review over the WHOLE code base (not just the latest diff), fix the findings, then run the project's full build and test checks. Use when the user asks for a release build or a release review.
---

# Release review (whole code base)

Reviews of each change only see that change. This pass catches what older code got wrong and what many changes did
together. Run it once per release.

## 0. Before you start
- Read `CLAUDE.md` (build and test command, rules) and `docs/decisions.md`. Anything a decision settles is not a
  finding unless you show concrete new harm.
- `git status` should be clean apart from files the project deliberately keeps untracked. Don't commit on your own;
  ask the user.
- If the project's `CLAUDE.md` says something must not run alongside the build (an emulator, a dev server), check it.

## 1. Split the code into slices
One reviewer can't hold a large code base at once. List the source files with line counts and group them into
slices of roughly 3,000-4,000 lines that belong together (by package, feature or folder). Always give these their
own attention, inside a slice:
- entry points and configuration (manifest, routing, `package.json`, build files, environment and deploy config),
- data storage (database schema, migrations, stored formats, backup or export code),
- access rules (auth, permissions, security rules, API handlers),
- anything that handles input from outside (files, links, network requests, user uploads).
Skip generated code, vendored libraries and build output. Save the slice list in the report.

## 2. Three reviews, slice by slice
Run them one after another, not all at once, to stay within usage limits. Reviewers that judge findings should use
the strongest model at high effort; plain searching and listing can go to a cheaper model.

The tree is clean, so a review that looks at a diff would see nothing. Pass the target in this form:
`<paths> - review the full current contents of these files at HEAD (whole-file review, not a diff; they have no pending changes)`
If a review replies that there's nothing to review, it ignored this. Rerun that slice as an agent with the review's
method written into its prompt.

- **Simplify** (`/simplify`): cleanup only: duplication, needless complexity, wasted work.
- **Code review** (`/code-review high`): correctness, and the rules in `CLAUDE.md`.
- **Security review:** `/security-review` only looks at pending changes, so for the whole code base launch one agent
  per slice that follows the same method: the same categories (injection, auth, secrets, crypto, data exposure,
  unsafe parsing), a separate false-positive check for each finding, and only findings with confidence 8/10 or
  higher. Give each agent the project's attack surface: what input comes from outside, what's public, what data is
  sensitive.

Every slice reviewer also gets the seven patterns in `${CLAUDE_PLUGIN_ROOT}/skills/arch-review/patterns.md` (installed as a plugin) or `../arch-review/patterns.md` (copied by hand) and reports any **new** instance.
Known instances already on the project's backlog are not new findings.

## 2b. Security checks for the whole project (once, not per slice)
The slice reviews read code. These look at what surrounds it. Follow the ground rules in
`${CLAUDE_PLUGIN_ROOT}/skills/arch-review/security-questions.md` (installed as a plugin) or `../arch-review/security-questions.md` (copied by hand): own project only, stop at the
fix, never print a secret.
- **Dependencies (question 1):** run the project's known-problems scan. List packages added since the last release and
  what each is for.
- **Build pipeline (question 2):** read the CI and release files. Look for third-party steps that aren't pinned, wide
  permissions, and secrets that outside pull requests can reach.
- **AI setup (question 3):** list changes since the last release to `CLAUDE.md`, skills, plugins and AI tool permissions.
- **Leaked keys (question 4):** scan the files **and** the git history with a tool that hides the values. A key that was
  exposed must be replaced by the user; deleting it isn't enough.

If a tool isn't installed, or a check is blocked, report it as "not covered". Don't install anything without asking.

## 3. Ratchets: must only get better
- Baselines in ratchet checks are never raised to make a build pass. Lower them when code improves.
- Golden or snapshot tests that pin something users rely on are not updated unless the user agreed to the change and
  `docs/decisions.md` records it.
- Any database or stored-format change ships with a test that loads data in the old format.

## 4. Sort the findings
One list, worst first, with duplicates merged. Mark each one:
- **Fix now:** clear, small, low risk.
- **Ask the user:** changes what users see, changes stored data, or is large.
- **Later:** goes on the project's backlog, with the user's OK.
- **Skip:** false positive, or settled by `docs/decisions.md` (say which decision).
Show the list to the user before fixing anything in the "ask" group.

## 5. Fix
- Code changes at high effort, with the smallest change that works, reusing existing code where possible.
- If a finding could come back, add an automatic check (test, lint rule, ratchet script) so it can't.
- Record new decisions in `docs/decisions.md`.

## 6. Run the checks and report
- Run the project's full build and test command from `CLAUDE.md`.
- Report: findings fixed, asked, deferred and skipped, one line each; check results; and what this review could not
  cover (real devices, production settings, store or console settings, anything that needs a human).
- Don't commit or push unless the user asks.
