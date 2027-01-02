---
name: new-android-app-blueprint
description: Master blueprint for starting a new Android app from scratch. Gives the fixed 22-step order of work and which skill to use at each step (research, business model, versioning, signing, Firebase, AdMob, RevenueCat, features, tests, Figma, events, website, privacy policy, release, Remote Config, localization, R8). Use at the start of any brand-new Android project, or when asked "what is the next step" on one.
---

# New Android app blueprint

Use when an Android project is started from scratch. Follow the steps **in order**. Before each step, load the skill named for it. After each step append a dated entry with `progress-log` (create PROGRESS.md at step 1). Stop at every "REVIEW STOP" and wait for the owner.

General rules for the whole project:
- Ask the owner with AskUserQuestion (options), never prose questions, whenever anything is unclear.
- Never use real ads while testing; never edit the Play Console, push the website, or send pushes yourself. The owner does those.
- Follow `git-branching` from the first commit (release branch per line, fix on release first).
- Run `secrets-and-privacy-scan` before any commit that is pushed or shared.
- No Claude co-author/attribution in commits, PRs or code unless the owner's rules say otherwise.

| # | Step | Skill / action | Notes |
|---|------|----------------|-------|
| 1 | Research | Ask the owner many questions (AskUserQuestion): idea, audience, competitors, features, platforms (phone/tablet/TV), countries, budget, monetization. Research competitors with the browser. | Write answers into PROGRESS.md. REVIEW STOP: summary of the research. |
| 2 | Business model | Decide free / ads / subscription / one-time / trial; what is free vs paid; price points. | Decides whether steps 6 and 7 apply. Owner approves. |
| 3 | Dynamic app version | `dynamic-app-version` | versionCode/Name from git, no manual edits. |
| 4 | Debug & Release variants + keystore | `android-release-checklist` (signing part), `android-architecture` (project setup) | Keystore and passwords never committed or printed; tell the owner where to keep the backup. |
| 5 | Firebase (Crashlytics + Analytics) | `crash-triage` (for setup checks), `analytics-events` (no events yet) | google-services.json handled per `secrets-and-privacy-scan`. |
| 6 | AdMob (only if business model uses ads) | `admob-ads-integration` | Test ads only. Consent (UMP) included. |
| 7 | RevenueCat (only if business model has purchases) | `in-app-purchases` | No real purchases; sandbox/test only. |
| 8 | All app functionality, basic UI only | `android-architecture`, `data-storage`, `android-permissions`, `push-notifications` (if needed) | Plain, unstyled screens, just enough to prove each feature works. Test on emulator with `android-emulator-testing`. |
| 9 | Unit tests | `unit-tests` | Cover logic that matters; run them and report honest results. |
| 10 | Wire features into the business model | `in-app-purchases`, `admob-ads-integration` | Exactly when and how the user pays or sees ads: paywall triggers, trial, locked features, restore. Confirm the rules with the owner. |
| 11 | Figma designs | `app-design-pipeline` (uses the figma skills) | Competitor look, tokens, components, screens light/dark, icon, feature graphic. |
| 12 | Wait for approval / enhancements | none | REVIEW STOP. Do not continue until the owner approves. Apply requested changes in Figma first. |
| 13 | Integrate Figma designs | `figma-to-android` | Replace the basic UI with the approved designs. |
| 14 | Test the UI, fix padding/margins/heights | `android-emulator-testing`, `accessibility-check` | Compare screenshots with Figma on small and normal phones, dark mode, large font, TV/tablet if supported. |
| 15 | Events with properties | `analytics-events` | Design, add, document. No personal or health data in properties. |
| 16 | Website, local only | `site-publish` | Build and stage locally; do not publish. |
| 17 | Website approval, then go live | REVIEW STOP | Show the local site. After approval, prepare the push for the owner; the owner pushes/publishes it. |
| 18 | Privacy policy (in app and on website) | `privacy-policy`, then `site-publish` | Must match what the code really does. Link in app, website and store. |
| 19 | Release checklist | `android-release-checklist`, `release-build-and-notes`, `play-store-listing`, `play-console-forms`, `play-policy-audit`, `release-notes` | Find anything that could go wrong before upload. Checklist files are for the owner to enter; never submit. |
| 20 | Remote Config review | `remote-config-flags` | Look for kill switches, ad pacing, paywall numbers, feature flags that should be remote. |
| 21 | Localization | `localization`, `translation-review-pack` | Strings, RTL, text length; also store listing. Native review flagged. |
| 22 | R8 optimization | `r8-proguard` | Last, then smoke-test the release build; upload mapping file. Re-run the critical parts of step 19 if the build changed. |

After step 22: final `play-policy-audit`, update PROGRESS.md "Current state", and give the owner the list of things only they can do (Play Console entries, website push, keystore backup).

## Order notes
- Do not start Figma (11) before the functionality and business rules (8 to 10) work; do not integrate UI (13) before approval (12).
- If something later changes data, ads, permissions or pricing, redo the affected pieces: `privacy-policy`, `play-console-forms`, `site-publish`.
- If the owner asks to skip or reorder a step, follow the owner, note it in PROGRESS.md.

## Support skills (use any time)
`code-review` (before merging), `crash-triage` / `anr-triage` (after release), `accessibility-check`, `ad-video-and-store-graphics` (store promo, after step 19), `git-branching`, `progress-log`.
