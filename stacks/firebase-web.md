# Stack notes: web apps on Firebase

Extra checks for a web app using Firebase (Auth, Firestore, Storage, Cloud Functions, Hosting). The reviews and the
plan check use these on top of the seven general patterns.

## The big one: security rules are your real backend
In a Firebase web app, anyone can call Firestore and Storage directly with your public config. **Your security rules
are the only thing between the internet and your data.** Checks in the browser don't protect anything.

- **Never ship "test mode" rules** (`allow read, write: if true;` or a date-based open rule).
- Every rule checks **who** (`request.auth.uid`) and **what** (field types, allowed fields, sizes, who owns the document).
- Users must not be able to write fields that grant power: roles, `isAdmin`, credits, prices, other users' ids.
- Keep rules in the repo (`firestore.rules`, `storage.rules`) and deploy them from there, never only in the console.
- **Automatic check:** rules tests with the Firebase Emulator Suite and `@firebase/rules-unit-testing`, run in CI.
  For each collection, test that a signed-out user, another user and the owner get exactly the access intended.

## Keys and secrets
- The web config "API key" is public by design; that's fine. What matters is the rules, plus App Check and API-key
  restrictions in Google Cloud (restrict Firebase browser keys to the Firebase APIs they use).
- Real secrets (payment keys, admin credentials, third-party API keys) live only in Cloud Functions, using Secret
  Manager (declare them with `defineSecret`), never in client code or committed `.env` files.
- Consider App Check to make abuse of your backend from scripts harder.

## Security questions on Firebase
These go with [`security-questions.md`](https://github.com/funtasktick/senior-dev-habits/blob/main/skills/arch-review/security-questions.md).
- **Stolen login (question 6):** turn on two-step sign-in for every Google account that can open the Firebase console,
  and remove people and service accounts that no longer need access. Set admin rights with custom claims from the
  server, never from a document users can edit.
- **Stored data (question 7):** the rules tests above are the proof. Without them, the honest answer is "gap".
- **Running up the bill (question 8):** set maximum instances on every function, and per-user limits on anything that
  calls a paid API or sends email.
- **Build pipeline (question 2):** deploy from CI with short-lived credentials (Workload Identity Federation) instead of
  a service-account key file saved as a secret.
- **Would we notice?** Turn on alerts for function errors and unusual usage, and look at them.

## Data without migrations
Firestore has no schema and no migrations, so pattern 4 (stored data without a version) matters even more.
- Put a `schemaVersion` field on documents whose shape may change.
- Code reads old shapes safely (default values, no crash on missing fields).
- Changes to existing documents run as a tested, resumable script or function, not by hand in the console.
- Keep composite indexes in `firestore.indexes.json` in the repo.

## Cloud Functions
- Background functions can run more than once for the same event. Make them **safe to repeat** (idempotent): use
  the event id or a transaction so a second run does nothing.
- Never swallow errors in functions (pattern 1): log with structured logging, and let real failures fail.
- Validate every input to callable and HTTP functions on the server, even if the client already validated it.
- Set timeouts, memory and maximum instances so a bug can't run up a bill.

## Cost and abuse
- Set **budget alerts** in Google Cloud. Note that alerts warn; they don't stop spending.
- Look for reads inside loops, listeners left open, and queries without limits: these multiply cost.
- Rate-limit or require sign-in for anything that writes or sends email.

## Privacy and law
- Know which region your data is stored in, and say so in the privacy policy if your users expect it (e.g. the EU).
- When a user deletes their account, delete their data too (Firestore, Storage, and anything copied elsewhere).
- Check that the privacy policy matches what Analytics, Crashlytics and any other SDKs actually collect.

## Web-specific checks
- **Cross-site scripting:** never insert user text as HTML (`innerHTML`, `dangerouslySetInnerHTML`, `v-html`)
  without sanitizing it.
- Set a Content Security Policy and other security headers in `firebase.json` hosting config.
- Pattern 2 in TypeScript: enable `@typescript-eslint/no-floating-promises`.
- Pattern 7: "today" depends on the user's time zone; the server's clock is usually UTC.
