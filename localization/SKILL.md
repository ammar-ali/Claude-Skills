---
name: localization
description: Plan and carry out localization of an app, store listing or website into many languages: string resources, plurals and placeholders, right-to-left layouts, text length, translation drafts and review flags, and checking translated screens. Use when asked to translate, add a language, fix translation or layout problems, or keep translations in sync. Works for Android (strings.xml) and other platforms.
---

# Localization

## 1. Principles
- **Source of truth:** one source language (usually English). Every user-visible string lives in resources, never in code or layouts; translations are files derived from it.
- **Translate meaning, not words:** keep the same facts, tone and button semantics; keep legal/privacy and policy-sensitive text accurate (have it reviewed by a human who knows the language).
- **Be honest about quality:** machine or AI drafts are drafts. Mark them "needs native review" for the owner; never claim a translation was reviewed.
- **Consistency:** one translation per product term (glossary); the same term in the app, store listing and notes. Search the existing translations for a term before inventing one.

## 2. Android resources
- `res/values/strings.xml` = source; `res/values-<lang>[-r<REGION>]/strings.xml` per language (`values-es`, `values-pt-rBR`, `values-in` for Indonesian in older tooling, `values-b+sr+Latn` style for scripts). Use `translatable="false"` for names, URLs, codes.
- **Placeholders:** keep every `%1$s`, `%d` and positional order markers; use numbered placeholders when word order can change (`%1$s ... %2$s`). Never concatenate translated fragments; one full sentence per string.
- **Plurals:** use `<plurals>` with all the quantity categories the language needs (Arabic has zero/one/two/few/many/other; Russian one/few/many/other); never `"%d item(s)"`.
- **Escaping:** apostrophes `\'`, ampersands `&amp;`, `<` as `&lt;`; leading/trailing spaces and `\n` preserved; HTML spans only where the source has them.
- **Formatting:** numbers, dates, currency, units and sizes through `NumberFormat`, `DateFormat`, `Formatter` with the locale; never hand-built. Lists and names ordering differ by language.
- **Per-app language:** use AppCompat per-app locales / `LocaleManager` and declare `locales_config.xml`; keep an in-app picker showing each language in its own name.
- **Missing strings:** run lint (`MissingTranslation`, `ExtraTranslation`, `StringFormatMatches`, `PluralsCandidate`) and fix, do not suppress.
- Keep a simple pipeline when there are many strings: export source strings to a file (`name|text`), translate, build the `values-xx` files with a script that checks missing names and placeholder equality, commit both. Never hand-edit generated files without updating the source of the pipeline.

## 3. Layout and text length
- Text length changes: German, Russian, Finnish and Indonesian are often 30-40% longer; Chinese/Japanese shorter but taller. Never fixed-width buttons; allow wrapping or `autoSize`; test with long languages.
- **RTL (Arabic, Hebrew, Persian, Urdu):** `android:supportsRtl="true"`, use `start/end` instead of `left/right`, mirror icons that imply direction (arrows, chevrons, back), do not mirror images/charts that are not directional, numbers stay LTR inside RTL text, test every screen mirrored (including charts and progress bars).
- Fonts must cover the scripts (Devanagari, Arabic, CJK); check line height so diacritics are not cut.
- Do not embed text in images; if store screenshots contain text, produce one image set per language.

## 4. Store listings and other text
Per language: title (Google Play 30 characters), short description (80), full description (4,000), "What's new" (500), keywords for the App Store. Count characters in the final language, not the English; leave margin. Keep claims identical to the English (no extra promises); keep legal terms (trial, price, cancel) accurate; do not translate brand names. Screenshots and feature graphics per language when they contain text.

## 5. Workflow
1. **Scope:** list languages, what gets translated (app, store, website, notifications, push campaigns), who reviews each.
2. **Freeze the source** text for the release; new source text after freeze goes to the next release.
3. **Extract/diff** the new or changed source strings since the last release (so only the delta is translated).
4. **Translate** with the glossary and context (where the string appears, character limit, whether it is a button/title/error). Provide screenshots or descriptions for ambiguous strings.
5. **Validate automatically:** same keys as source, same placeholders and counts, plurals complete, no leftover source language, within length limits, no HTML breakage, valid XML.
6. **Look at it:** run the app per language (set locale with `adb shell cmd locale set-app-locales <pkg> --locales xx` on newer Android, or the in-app picker) and capture the key screens; check truncation, overlaps, RTL mirroring, font coverage, numbers/dates.
7. **Review flags:** give the owner a list: languages by review status (machine draft, reviewed), strings that are legally sensitive, and any term choices that need a decision.

## 6. Task: add a new language
Add the language to the resource folders and `locales_config.xml`, the in-app picker, store listing set and release-notes set; translate everything; run validation; screenshot key screens; list review needs. Do not enable a language in the picker if its translation is incomplete.

## 7. Task: audit translations
Report per language: missing/extra keys, placeholder mismatches, plural problems, untranslated English, inconsistent glossary terms, over-length store texts, layout problems seen in screenshots, hard-coded strings in code/layouts (grep for text literals), date/number formatting done by hand.
