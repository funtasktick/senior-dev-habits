# Stack notes: Android apps

Extra checks for Android apps (Kotlin, Jetpack Compose, Room, WorkManager, widgets). The reviews and the plan check
use these on top of the seven general patterns.

## Permissions and exposure
- Keep a list of allowed permissions and check the built app against it in CI (`aapt2 dump permissions <apk>`).
  A library can add a permission without you noticing.
- Every component with `android:exported="true"` other than the launcher activity needs a reason. Check intents,
  deep links and receivers for input from other apps.
- If the app doesn't need the internet, don't request the permission: it removes a whole class of risk.

## Data
- Room: export schemas (`room.schemaLocation`), commit them, and test every migration with `MigrationTestHelper`
  (add the schema folder to the test assets in Gradle).
  Never use destructive fallback migrations in a released app.
- Backup files and anything imported by the user are untrusted input: parse defensively, check sizes, and test with
  corrupt files.
- Android Auto Backup: decide what is backed up (`dataExtractionRules`, plus
  `fullBackupContent` for Android 11 and older) and check no secrets are included.

## Background work and time
- Pattern 2: avoid `GlobalScope`; use an application-wide scope or WorkManager for work that must outlive a screen.
- Workers return `Result.retry()` or `Result.failure()` honestly, not `success()` after an error (pattern 1).
- Pattern 7: widgets, workers and long-lived sessions often read the date once. Recompute it, and test across
  midnight and a time-zone change.

## Release
- Never read, print or commit the signing keystore or its password file. Keep them out of the repo (`.gitignore`).
- Raise `versionCode` for every store upload; test the R8-minified release build, not just the debug build.
- Keep up with the target SDK the store requires each year, and check behaviour changes in each new Android version
  (edge-to-edge, foreground service types, exact alarms, notification permission).

## Store and law
- The store's data-safety form must match what the app and every library actually collect.
- Health or medical wording can turn an app into a regulated health app. Avoid claims you can't back up.
