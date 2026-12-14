# Seven patterns to hunt

Problems that creep into code written quickly, especially with AI help. Each one looks harmless on the day it's
written. Each one tends to come back after it's fixed, so each has an automatic check that stops it returning.

In this file, **CI** means the automatic checks that run on every change (tests, lint, scripts).

**Count them, don't just spot them.** A number ("12 silent catches, down from 40") can be compared next time.

---

## 1. Silent failure

**What it looks like:** an error is caught and thrown away. Nothing is logged, the user isn't told, and background
jobs report "success" anyway.

**Why it hurts:** when something breaks for a user, there's no trace. You can't fix what you can't see.

**How to spot it:** count `catch` blocks (or `try/except`, `.catch()`, `runCatching`) that neither log, show an
error, nor re-throw. Compare against the number of log calls.

**Check that stops it coming back:**
- A lint rule against empty or ignored catches: ESLint `no-empty` (JavaScript/TypeScript), detekt `EmptyCatchBlock` and
  `SwallowedException` (Kotlin), Ruff `S110`/`S112` (Python; `BLE001` for over-broad catches).
- A small script that fails if the count of silent catches goes up (see "Ratchets" below).

---

## 2. Background work nobody owns

**What it looks like:** "fire and forget" work started with no owner: `GlobalScope` (Kotlin), a promise nobody
awaits (JavaScript), a thread started and never joined. Writes can run out of order, or be lost when the screen or
request ends.

**Why it hurts:** data goes missing or gets overwritten in rare timing cases that are almost impossible to reproduce.

**How to spot it:** search for the unowned forms in your language. In JavaScript/TypeScript, look for promises
that are neither awaited nor returned.

**Check that stops it coming back:**
- TypeScript: ESLint `@typescript-eslint/no-floating-promises` (needs type-aware linting turned on).
- Kotlin: a script that counts `GlobalScope` and fails above the current number.
- Replace them with one owned queue or scope for background writes.

---

## 3. Promises to users that no test protects

**What it looks like:** something users rely on staying the same is not pinned by a test. Examples: the order of
items, results generated from a seed, ids stored in saved data, URLs people bookmarked, the format of exported files.

**Why it hurts:** a harmless-looking refactor quietly changes it, and users' saved data or habits break.

**How to spot it:** ask "what would users notice if this changed?" for every stored id, list order, generated
result and export format.

**Check that stops it coming back:** a "golden" or snapshot test that pins the exact current value or output, with a
failure message that says why it's frozen and where the decision is written down.

---

## 4. Stored data without a version

**What it looks like:** data saved to disk, a database, local storage or a document store with no version marker,
parsed by position or by splitting strings. Settings read with raw string keys scattered through the code.

**Why it hurts:** the first time the format changes, old data either crashes the app or is read wrongly. With no
version, the code can't tell old data from new.

**How to spot it:** for each stored format, ask: "Can data written by the oldest version still in use load today?"
Find every place a setting key is typed as a raw string.

**Check that stops it coming back:**
- A version field in every stored format.
- Tests that load saved samples from old versions (keep the samples in the repo).
- Typed accessors for settings: one place defines each key.
- Database migrations tested from every old schema version.

---

## 5. Logic inside the UI

**What it looks like:** business rules (points, prices, permissions, scheduling) written inside screen or component
code. Screen files of 500+ lines. Data code that imports UI code (a dependency cycle).

**Why it hurts:** the rules can't be tested without the UI, the same rule gets copied to a second screen and drifts,
and every change touches a huge file.

**How to spot it:** list the five largest UI files. Look for imports from the data layer into the UI layer and back.

**Check that stops it coming back:**
- A file-size limit in CI that only goes down.
- A dependency rule (ArchUnit or Konsist for Java/Kotlin, `dependency-cruiser` for JavaScript/TypeScript,
  `import-linter` for Python) that forbids data code importing UI code.

---

## 6. Copy-paste structure

**What it looks like:** the same block of layout, setup or state handling repeated across several screens or
features with small differences.

**Why it hurts:** a fix lands in three copies out of five. The differences stop being deliberate.

**How to spot it:** name the repeated block and count the copies. Tools like `jscpd` (many languages) or PMD's CPD help.

**Check that stops it coming back:** a duplication threshold in CI, and one shared helper adopted one copy at a time.

---

## 7. Time read once

**What it looks like:** "today" or "now" read once and kept in something long-lived: a cached value, a widget, a
background worker, a server instance, a page left open overnight.

**Why it hurts:** after midnight, a time-zone change or a daylight-saving switch, it shows or saves the wrong day.
These bugs only appear for real users at odd hours.

**How to spot it:** search for `now()`, `Date()`, `LocalDate.now()`, `datetime.now()` and check where the result is
stored. Also check for time zones: is "today" the user's today or the server's?

**Check that stops it coming back:** pass a clock into code instead of reading the system time directly, and test
across midnight and a time-zone change with a fake clock.

---

## Ratchets: checks that only get stricter

When you find 40 silent catches, you can't fix them all today. Don't wait: write down today's count as a
**baseline** and add a check that fails if the count goes **up**. Lower the baseline whenever code improves.
Never raise it to make a build pass.

A ratchet is usually a 20-line script in your build: count something, compare with a number in a file, fail if worse.
