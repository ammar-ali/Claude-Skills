---
name: crash-triage
description: Find, group, diagnose and prioritize app crashes, ANRs and non-fatal errors from Crashlytics, Play Console vitals, BigQuery or logcat, and decide on a fix. Use when asked to look at crashes, a crash-free rate drop, an ANR, a stack trace, or "why does this crash". Never publishes a fix or changes a rollout itself.
---

# Crash triage

## 1. Sources
- **Crashlytics / Play Console Android vitals:** issues grouped by stack trace, with versions, devices, OS, and event counts and **distinct users**. Play vitals also show ANR rate and the "bad behaviour" thresholds that affect store visibility.
- **BigQuery exports** (Crashlytics and Analytics): query by version/device/OS; join with analytics user properties (plan, language, installer) when available.
- **logcat / bugreport** for a reproduced crash; **tombstones** for native crashes.
- **User reports:** reviews and emails give steps but no traces; map them to a version and device.
Read mapped traces: the R8 mapping file for that exact versionCode must have been uploaded (see r8-proguard); if traces are obfuscated, stop and fix that first.

## 2. Triage order
1. **Scope:** which version(s) introduced it (first seen), which OS/devices/OEMs, which percentage of sessions/users, trend (new, growing, flat, fading), whether the latest build fixes it.
2. **Impact ranking:** affected users x severity (crash on launch or on a core flow >> rare screen), regressions in the newest version first, then top issues overall. Compare against the previous release's baseline crash-free rate.
3. **Group sanity:** merge duplicates with different stack traces but the same root cause; split issues that share only a generic top frame.
4. **Decide per issue:** fix now (hotfix), fix next release, mitigate (flag/kill switch/graceful handling), ignore (third-party/rare/old OS), need more data (add a non-fatal log with context).

## 3. Diagnose a stack trace
- Read from the **"Caused by"** at the bottom upward; find the first frame in your own package; open the code at that line for the version shipped (`git checkout <tag>` or the commit for that versionCode).
- Typical causes: `NullPointerException`/`IllegalState` after lifecycle (view/binding used after `onDestroyView`, Activity gone), `IllegalStateException: Can not perform this action after onSaveInstanceState`, `TransactionTooLargeException` (too much in a Bundle), `CursorWindow`/`SQLite` on big data, `OutOfMemoryError` (bitmaps, big lists), `ConcurrentModificationException`, `NetworkOnMainThread`, `SecurityException` (missing permission or special access revoked), `ActivityNotFoundException` (no handler for an intent: guard `resolveActivity`/try-catch), `RemoteServiceException` for foreground service/notification rules (missing channel, started too late), `ForegroundServiceStartNotAllowedException` (background start limits), `WindowManager$BadTokenException`, `Resources$NotFoundException` after R8 shrink, `ClassNotFoundException`/`NoSuchMethodException` in release only (missing keep rule), `UnsatisfiedLinkError` (ABI/16 KB), `DeadObjectException`/binder errors (system-side, often not actionable).
- OEM-specific: cluster by manufacturer; custom ROMs break background work, storage permissions and intents.
- **ANRs:** main thread blocked > 5 s (input) / broadcast 10 s / service 20 s: look at the main thread's stack in the ANR trace for I/O, locks, big `onCreate`, binder calls, `SharedPreferences.commit()`, synchronous broadcast receivers; move work off-main.
- Reproduce: same OS/device class on an emulator, same locale, same data size, same steps; add a failing unit test when it is logic; for lifecycle bugs rotate, background/foreground, kill process (`adb shell am kill <pkg>`), low memory (`adb shell am send-trim-memory`).

## 4. Fix and verify
Smallest safe fix; no broad `try/catch` that hides the cause (catch narrowly, report a non-fatal with feature and stage); add a regression test; test the release (R8) build; note the fix version; after release, watch that issue's rate drop for that version. Close the issue only when the data shows it.

## 5. Add observability when data is missing
Custom keys on crash reports (screen, plan, language, installer, free storage/RAM class), a rate-limited non-fatal for survivable errors, breadcrumbs for the last few user actions. No personal data in keys or logs.

## 6. Report format
Per issue: title, first seen version, affected versions/devices/OS, events and users, trend, root cause (with file:line) or best hypothesis marked as such, proposed fix, risk, priority, and what data would confirm it. End with the top 3 actions.
