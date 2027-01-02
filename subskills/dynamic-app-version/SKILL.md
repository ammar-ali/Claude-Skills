---
name: dynamic-app-version
description: Set up, fix or audit automatic (dynamic) Android versionCode and versionName computed at build time from git, so nobody edits version numbers by hand. Use when asked to automate app versioning, bump versions, fix "version code already used" / "must be higher" upload errors, set up versions in CI, or show the version in analytics or the UI. Works for any Android Gradle project.
---

# Dynamic versionCode / versionName (Android + Git)

## The scheme
- `versionCode` = number of commits on the branch being built (`git rev-list --count HEAD`). Every new commit makes it larger, so each store upload is higher than the last without manual edits.
- `versionName` = `<major>.<minor>.<versionCode>` (e.g. `3.0.412`). Only `<major>.<minor>` is hand-written, in ONE constant, bumped for a bigger release (new release line). The patch part is the commit count, so the name and code always match and a user report ("version 3.0.412") maps to an exact commit.
- Expose the hand-written part as a `BuildConfig` field (e.g. `RELEASE_LINE = "3.0"`) so analytics, crash reports and "What's new" logic can use it without parsing `versionName`.

## Gradle Kotlin DSL (module `build.gradle.kts`)
```kotlin
// Bump by hand only for bigger releases. Falls back to 1 without git (source zip, no .git).
val appVersionMajorMinor = "1.0"
val gitCommitCount: Int = try {
    providers.exec {
        commandLine("git", "rev-list", "--count", "HEAD")
        workingDir = rootProject.projectDir
    }.standardOutput.asText.get().trim().toInt()
} catch (e: Exception) { 1 }

android {
    defaultConfig {
        versionCode = gitCommitCount
        versionName = "$appVersionMajorMinor.$gitCommitCount"
        buildConfigField("String", "RELEASE_LINE", "\"$appVersionMajorMinor\"")   // needs buildFeatures { buildConfig = true }
    }
}
```
Use `providers.exec` (configuration-cache safe), not `"git ...".execute()` or `Runtime.exec`. Groovy DSL: same logic with `providers.exec { commandLine 'git','rev-list','--count','HEAD' }.standardOutput.asText.get().trim().toInteger()`. Only the module that builds the APK/AAB needs this; library modules do not.

## Rules and pitfalls (check each one)
1. **Never lower the code.** Stores reject a versionCode that is not higher than any already uploaded for that app (Play: any track, ever). Commit count goes DOWN after a squash, rebase or history rewrite, or when building from another branch with fewer commits. Upload only from the branch whose count only grows (e.g. the release branch), and merge forward (release -> next release/main), never rewrite its history.
2. **Different branches, same count.** Two branches that each have 400 commits give the same code for different builds. Decide which branch is the "upload line" and ship only from it; keep side branches debug-only (or add an offset, see 5).
3. **Dirty tree.** Uncommitted changes do not change the count: two different builds can carry the same code. Commit before building anything you will upload, or add a `-dirty` suffix to `versionName` for local builds (never to the code).
4. **Shallow clones in CI.** `git rev-list --count` on a shallow clone returns a tiny number. Fetch full history: GitHub Actions `actions/checkout` with `fetch-depth: 0`; GitLab `GIT_DEPTH: 0`; Bitrise/Jenkins: unshallow (`git fetch --unshallow`). Make the fallback loud in CI (fail the release job if the count is suspiciously low) instead of silently shipping `1`.
5. **Migrating an existing app** whose last uploaded code was N: the commit count may be smaller than N. Add a constant offset once: `versionCode = gitCommitCount + OFFSET` with `OFFSET = N - currentCount + margin`, document it in a comment, and never change it afterwards.
6. **Limits.** versionCode max is 2,100,000,000. If you need per-ABI or per-flavor codes (split APKs), reserve digits (e.g. `abiIndex * 1_000_000 + count`) and keep the scheme documented.
7. **Playing with several flavors/modules.** Keep the computation in one shared place (root `buildSrc`/convention plugin or a top-level `val`) so flavors cannot drift.
8. **No tags needed.** Alternatives exist (CI build number, `git describe --tags`); use them only if commits are squashed on merge or history is rewritten by policy. Mixing schemes mid-life breaks rule 1.

## Task: set it up
1. Find the existing version lines (`grep -rn "versionCode\|versionName" --include=*.gradle*`, also `gradle.properties`, `libs.versions.toml`, CI files, fastlane).
2. Decide `<major>.<minor>` from the current store version name; compute the offset if the last uploaded code is higher than the commit count (rule 5).
3. Replace hard-coded values with the snippet; add the `RELEASE_LINE` field if the app reports versions anywhere.
4. Remove any other place that writes the version (scripts, manifests, CI sed edits).
5. Make CI fetch full history (rule 4).
6. Tell the owner the release routine: commit, build the release bundle from the upload branch, upload. Bigger release: change `appVersionMajorMinor`, commit.

## Task: verify
- Print: `./gradlew :app:assembleRelease` then `aapt2 dump badging app/build/outputs/apk/release/*.apk | grep -E "versionCode|versionName"` (or `apkanalyzer manifest version-code|version-name <apk>`; for a bundle `bundletool dump manifest`). Compare with `git rev-list --count HEAD`.
- Build twice without committing: code must be the same; after one empty commit it must be +1.
- In CI, check the number is the same as on your machine for the same commit.

## Task: fix "version code already used" / "must be higher"
Find the highest code the store has (Play Console > App bundle explorer, or the error message), compare with `git rev-list --count HEAD`, find out why it dropped (rebase, squash, other branch, shallow CI clone), and fix with an offset (rule 5) or by building from the right branch. Never reuse or lower a code that was uploaded.

## Task: show / use the version
- In the app: `BuildConfig.VERSION_NAME` / `VERSION_CODE` (or `PackageManager` for library modules); show it in Settings > About.
- In analytics and crash tools: send `app_version` (the name) and the release line; the code is already recorded by the platform. Do not parse the version string to find the release line; use the `RELEASE_LINE` field.
- In release notes / "what's new" logic compare release lines, not codes.
