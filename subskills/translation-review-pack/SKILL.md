---
name: translation-review-pack
description: Build a review pack so a native speaker can check machine-made translations of an app and its store listing: per-language files with source and translation side by side, context notes, length limits, and a way to return fixes that can be applied safely. Use when translations were drafted by Claude and need native review, or before a release in new languages.
---

# Translation review pack

1. **Scope:** list the strings to review: the new or changed ones since the last reviewed release (diff `strings.xml` per locale against the reviewed tag/commit), plus store text and release notes. Do not ask reviewers to re-read thousands of unchanged lines.
2. **Pack per language** (`translation-review/<locale>.csv`, UTF-8 with BOM for Excel, or a Google Sheet-ready CSV): columns `key, English source, current translation, screen/context, max length, placeholders, reviewer correction, comment`. Context = where it appears (button, title, toast, notification), tone, and what `%1$s`/`%d` stand for. Mark plurals and gendered strings.
3. **Rules to include for the reviewer:** keep placeholders and line breaks, keep product and feature names as in the app, formal/informal choice (state it), RTL notes for Arabic/Hebrew, length limits (store title 30, short description 80, release notes 500).
4. **Automatic checks before sending:** placeholder parity with the source, same number of plural forms, no untranslated English left, length over limit, mixed scripts, trailing spaces, apostrophe escaping in Android XML (`\'`), HTML tags balanced.
5. **Return path:** reviewer fills `reviewer correction`; a script reads the CSV, applies only changed rows to the right `values-xx/strings.xml` (and listing files), keeps formatting, then re-runs the checks and a build. Show a diff summary to the owner before committing. Record who reviewed which language and when in a `translation-review/STATUS.md`; until then keep marking "needs native review" in release notes and PROGRESS.
6. Never claim a language is reviewed unless a human reviewer confirmed it.

Common mistakes: sending the whole file; losing placeholders in edits; Excel mangling encoding; forgetting store text and release notes; marking languages reviewed without confirmation.
