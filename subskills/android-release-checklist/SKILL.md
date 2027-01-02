---
name: android-release-checklist
description: Step-by-step checklist to prepare, build, verify and roll out an Android app release to Google Play (version, signing, R8 mapping, App Bundle, testing tracks, Play Console declarations, staged rollout, post-release monitoring). Use when asked to ship, release, publish, prepare a build for Play, or check release readiness. Never uploads or publishes by itself.
---

# Android release checklist

**Safety rule:** building and checking locally is fine. Uploading to Play, starting or changing a rollout, replying to reviews or changing store pages is outward-facing: prepare everything and let the owner do or approve each of those steps.

## 1. Before building
1. **Branch and scope:** release from the agreed release branch; the working tree is clean (`git status`); fixes needed by the live release go to its branch first and are merged forward; features not meant for this release are not in the branch or are behind flags that are off.
2. **Version:** versionCode higher than any code ever uploaded (see the dynamic-app-version skill); versionName matches the release line; bump the hand-written major.minor only for a new line.
3. **Targets:** `targetSdk` meets Play's current requirement for new uploads (it rises every year; check the Play Console policy page, do not trust memory); `compileSdk` >= target; minSdk decision is deliberate.
4. **Dependencies:** no `-SNAPSHOT`/dynamic versions; security updates applied; no debug-only libraries in release (`debugImplementation` for them).
5. **Secrets and keys:** public SDK keys only in the app (a secret key such as `sk_` must never ship); API keys restricted by package name + SHA-1; no keys in git history; `google-services.json` present for release.
6. **Debug leftovers:** no debug logging of personal data, no test endpoints, no debug "unlock" paths in release (check `BuildConfig.DEBUG` guards), no `android:debuggable`, no `usesCleartextTraffic` without reason.
7. **Strings and content:** all strings translated or deliberately falling back; no placeholder text; store-visible names match.
8. **Policy alignment:** privacy policy and Data safety match what this version collects (see the privacy-policy skill); new permissions or sensitive APIs have their Play declaration and an in-app disclosure; ads/ID declarations current.

## 2. Build
1. Build the **release App Bundle** (`./gradlew :app:bundleRelease`), signed with the upload key; if Play App Signing is on, the upload key signs, Google re-signs. Keep the keystore and passwords backed up outside the repo (losing the upload key means a reset request to Google).
2. **R8/ProGuard:** release has `minifyEnabled` + `shrinkResources`; check keep rules for reflection users (serialization, Room, Firebase, Retrofit models, WorkManager workers). Smoke-test the **release** build, not only debug, because R8 breaks things debug never shows.
3. **Save the mapping file** (`app/build/outputs/mapping/release/mapping.txt`) for every shipped version; upload it to Play/Crashlytics so crashes are readable. Name or archive it by versionCode.
4. Check size and contents: bundle size vs previous, no accidental large assets or test data, 64-bit libraries present, 16 KB page-size compatibility for native libraries (required for new targets), `bundletool`/`apkanalyzer` to confirm versionCode/versionName/permissions.

## 3. Verify the release build
- Install the release build (via `bundletool build-apks --local-testing` or an internal test track) on a **clean install** and an **upgrade from the previous version** (data migration, settings, purchases survive).
- Walk the main flows: first run/onboarding, permissions prompts, core feature, purchase and restore (test accounts/license testers), notifications, widgets, deep links, rotation, dark mode, small phone, tablet/TV if supported, low-memory behaviour.
- Check the manifest merge result: no unexpected permissions or exported components (`aapt2 dump badging`, merged manifest).
- Run the unit tests and any instrumented smoke tests; state what was run and what was not.

## 4. Play Console (owner does this; you prepare the text)
- Release notes per language within the character limit (see the release-notes skill); store listing changes; screenshots if the UI changed.
- Content rating, target audience, Data safety, ads declaration, app access (test credentials), sensitive permission forms - unchanged or updated.
- Upload order: **internal testing** (fast checks) -> **closed/open testing** if required (new personal accounts need the closed test with the required testers and days before production access; check the current requirement) -> **production with a staged rollout** (e.g. 1-5%, then 20%, 50%, 100%), pausing on problems.
- Review the **pre-launch report** (crashes, accessibility, security warnings) before promoting.

## 5. After release
Watch for 24-72 h: crash-free rate and ANR rate (Play Console Android vitals, Crashlytics), new crash clusters by version, purchase funnel and failures, uninstall/rating changes, review text. Define a stop condition before rollout (e.g. crash-free users drops below the previous level, a new top crash) and the action (halt rollout, hotfix on the release branch, merge forward). Hotfix = new versionCode, same process, shorter checks.

## 6. Output of this skill
A short report: version, branch and commit, what was built and how (commands), what was verified on which device/OS, what was not verified, the open items for the owner in Play Console, and the stop condition for the rollout.
