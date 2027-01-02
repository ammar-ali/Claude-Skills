---
name: release-build-and-notes
description: Prepare an Android release from code to ready-to-upload files: confirm branch and version, build the signed App Bundle with the right flags, inspect the merged manifest and permissions, smoke-test the R8 build, write store release notes in every language, and say exactly where the files are. Use when asked to "create the release", "build the bundle", "release notes and bundle". Never uploads or publishes.
---

# Release build and notes

**Never upload, publish, push tags or change a rollout.** Produce files and a checklist; the owner uploads.

1. **State:** current branch, clean tree, last release reference (tag or store version), versionCode/versionName rules of the project (for example versionCode = git commit count; check it is higher than the live one), unpushed commits. Fix or report before building.
2. **Flags:** ask which build: normal release or ads-live (`-PADS_LIVE=true`, only if ads exist and real ids are in `~/.gradle/gradle.properties`). Never put keys on the command line in chat; print ids masked.
3. **Build:** `./gradlew clean bundleRelease [-PADS_LIVE=true]` (apk with `assembleRelease` only if asked). Report the output path (`app/build/outputs/bundle/release/app-release.aab`), size, versionCode/Name, signing config used (never print passwords). Say if the bundle is unsigned.
4. **Inspect:** merged release manifest for permissions (compare to the previous release: new, removed, `AD_ID` present if ads/advertising ID declared), `targetSdk`, exported components; mapping file location for R8 and that crash tooling uploads it.
5. **Smoke test the release build** on the owner-approved emulator only (never the owner's phone): install, start, onboarding, main flows touched by this release, 0 FATAL in logcat, key SDKs initialise (WorkManager/Room under R8). Uninstall and close the emulator after.
6. **Release notes:** use the release-notes skill: only what is in this build, user language, per-language character limit (Play 500), keep product terms consistent with the app strings, mark non-English "needs native review", write to the project's notes file and any per-locale changelog folders. No mention of ads or Pro in feature lines if the owner has a copy rule.
7. **Checklist for the owner:** Play Console forms that must match this build (ads, advertising ID, Data safety, permissions), Remote Config parameters, website/privacy policy to publish with it, rollout percentage suggestion, what to watch after (crash-free, ANR, ad failures, purchase failures).
8. Append a PROGRESS entry (what was built, paths, checks, what is NOT verified).

Common mistakes: building from the wrong branch; versionCode not higher than live; a stale AAB older than the last commit; testing on the owner's phone; notes that promise things not in the build.
