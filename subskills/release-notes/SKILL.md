---
name: release-notes
description: Write release notes ("What's new", changelog, store update text, GitHub release) for an app or library from what actually changed in the code. Use when asked for release notes, a changelog entry, a Play Store/App Store "What's new", an update announcement, or translations of them. Works for any project.
---

# Release notes: from real changes, for real readers

## 1. Know the reader and the channel
- **Store "What's new" (Google Play, App Store):** read by users in seconds. Benefits in plain words, no jargon, no internal names. Limits: Google Play 500 characters per language (check the current limit in the console), App Store 4,000. Count characters of the final text per language, not of the English draft.
- **In-repo changelog (`CHANGELOG.md`, GitHub release):** read by developers and testers. Complete, grouped, may name modules and issue numbers.
- **Internal / tester notes:** known issues and what to test.
- **Push / in-app announcement:** one or two lines and a single call to action.
Ask which channel(s) and languages are wanted if it is not clear. One change list can feed all of them; write each in its own register.

## 2. Collect the facts, do not recall them
1. Find the range: last released version/tag (or the version the store shows) to the current commit. `git describe --tags --abbrev=0`, `git log <last>..HEAD --oneline --no-merges`, plus merge commits, PR titles, `PROGRESS`/progress notes and the issue tracker if the project has them. If there are no tags, ask the owner for the last released commit or version.
2. Read the diff for anything the commit message hides (new screens, permission changes, new strings, removed features, changed defaults, new dependencies, migrations).
3. Sort every change: **New** (features), **Improved**, **Fixed**, **Changed/Removed**, **Security/Privacy**, **Internal** (refactors, tests, build; leave out of store notes). Drop what a user cannot notice.
4. Only include what is in the build being released. Work on other branches, behind a feature flag that is off, or in an unreleased release line does not belong.
5. Verify each claim in the code or by running the app. A note that promises a fix that is not in the release is worse than no note.

## 3. Writing rules
- Lead with the biggest benefit for the user, one change per line, verbs first: "Scan your photos for duplicates", "Fixed the crash when opening Settings". Short sentences, plain words, concrete numbers only if true and measured.
- Say what the user gets, not how it was built. No class names, library names, ticket numbers or commit jargon in store notes.
- Honest: no superlatives you cannot back ("fastest", "best"), no vague filler ("bug fixes and performance improvements") unless that is truly all; if so, say what area ("Fixed several crashes on Android 14").
- Mention changes that need attention: new permissions and why, changed defaults, removed features, price or plan changes, minimum OS change, data/privacy changes (and make sure the privacy policy and store forms already match).
- Do not mention competitors, unreleased plans, internal codenames, or security vulnerabilities in detail before users can update.
- Consistent tense and tone across releases; match the app's voice. No emoji unless the app's brand uses them; never as the only structure.
- Keep a stable order: New, Improved, Fixed. Put the single most important item first.

## 4. Formats
**Store (plain text, bullets with "•" or "-"; no markdown):**
```
• Clean up duplicate photos in one tap
• Dark mode now follows your phone's setting
• Fixed a crash when opening Settings on Android 14
```
**Changelog (Keep a Changelog style):**
```
## [3.1.0] - 2026-01-15
### Added
- Duplicate photo finder (#212)
### Changed
- Dark mode follows the system setting by default
### Fixed
- Crash when opening Settings on Android 14 (#230)
```
Use the project's existing file and style first; newest on top; version and date in ISO format; link compare URLs if the project does.

## 5. Translations
Translate from the final English text, keep meaning and bullets identical, keep each translation within the store limit (count it), and keep product and feature names consistent with the app's own translated strings (search the app's resource files for the term). Mark machine-translated drafts as "needs native review" to the owner; do not claim they were reviewed. Right-to-left languages: keep bullets and numbers intact.

## 6. Task: write release notes
1. Ask (or infer from the repo) version, channel(s), languages, and the last release reference.
2. Collect and sort changes (section 2).
3. Draft the store text first (shortest), check the limit per language, then the changelog entry and any push/announcement lines.
4. List anything you excluded and why (internal, unreleased, unverified), and anything you could not verify.
5. If files exist for notes (e.g. `release-notes.txt`, `metadata/<locale>/changelogs/<versionCode>.txt`, `CHANGELOG.md`), write to them in the project's format; do not publish or upload anything.

## 7. Task: review existing notes
Check against the diff: claims not in the build, missing user-visible changes, missing permission/privacy/price changes, over the character limit, jargon, duplicated or contradictory lines, inconsistent translations, wrong version/date.

## 8. Common mistakes
Copying commit messages verbatim; promising features that are still behind a flag; forgetting a new permission or a removed feature; going over the Play limit in a longer language (German, Russian often overflow); identical text for months ("Bug fixes"); writing notes for the wrong version after a branch merge; leaking internal terms; not updating the privacy policy and store forms when the release changes data handling.
