---
name: play-policy-audit
description: Audit an Android app against every Google Play policy area (User Data, Permissions, Ads, Monetization and billing, Deceptive behavior, Families, store listing, Target API, foreground services, VPN, accessibility, health, financial, AI content and more) and report per policy whether the app complies, is at risk, violates, or cannot be judged, with evidence from the code, manifest, listing and privacy policy. Use when asked to check Play policy compliance before a release, after a rejection or warning, or "is my app violating any Google policy". Reports only; never submits or changes Play Console.
---

# Google Play policy audit

**Be honest about limits.** Policies change and Google's reviewers decide, so the result is "no violation found / at risk / violation found / cannot tell", never "guaranteed compliant". Always read the CURRENT policy text first, do not rely on memory. This skill reports findings; it does not edit code or the Play Console unless the owner asks afterwards, and it never submits anything.

## 1. Load the current rules
1. Fetch the live policy center index and the pages for each area below (WebFetch on `support.google.com/googleplay/android-developer` policy pages, "Developer Program Policy", "Policy announcements" and the current "Target API level requirements"). Note the date fetched and the "effective from" dates of any upcoming changes.
2. If a page cannot be fetched, say so and mark those areas "checked from memory, verify".
3. Also read any warning or rejection text the owner pastes: it names the exact policy and takes priority.

## 2. Collect the evidence about the app (read, do not guess)
- **Manifest** (merged release manifest, `./gradlew :app:processReleaseMainManifest` output): permissions, services (foreground service types), receivers, exported components, intent filters, queries, `targetSdk`, `usesCleartextTraffic`, backup flags.
- **Dependencies and SDKs** (Gradle files, dependency report): ads, analytics, attribution, crash, payments, auth, ML, WebView, any SDK that collects data or uses sensitive permissions; check each SDK's own policy status (Google Play SDK Index).
- **Code behaviour** for each sensitive feature: what is collected, when, where it goes (network calls), what is shown to the user before (disclosure and consent), what happens if permission is denied.
- **Store listing** text, screenshots, icon, feature graphic, categories, contact details, in every language (playstore folder, Figma exports).
- **Privacy policy** (live URL and repo copy), **Data safety** answers, **declarations** (ads, advertising ID, target audience, app category forms, permissions declarations), release notes.
- **Monetization**: billing library version, products, subscriptions text, trial and cancellation disclosure, ads placement and formats.
- **Build facts**: versionCode/Name, 64-bit, target API vs the current deadline, App Bundle, signing (Play App Signing).

## 3. Policy areas to check (each gets a verdict)
For each area: the rule in one line (from the fetched text), the evidence, the verdict, the fix.
1. **User Data** (privacy policy present and linked in app and listing, accurate, covers all data; Data safety form matches real behaviour including SDKs; prominent disclosure and consent for personal or sensitive data; data minimisation; secure transmission; account deletion where accounts exist; advertising ID rules and `AD_ID` permission declaration; health data and Health Connect declarations).
2. **Permissions and APIs** (only what core functionality needs; sensitive permissions declarations: all files access `MANAGE_EXTERNAL_STORAGE`, SMS and call log, background location, photo and video permissions rules, `QUERY_ALL_PACKAGES`, usage access, exact alarms, full-screen intent, accessibility, VPN, overlay; each justified in code and listing).
3. **Foreground services and background work** (declared type, permission, user-visible purpose, Play Console declaration, timeouts).
4. **Ads** (ad formats and placement, no ads that mimic system UI or content, no ads on lock screen or notifications, no accidental clicks, interstitials not on launch or before exit, no ads inside private screens, rewarded ads optional and clearly explained, families-certified SDKs for child-directed apps, ad SDKs match Data safety, consent form (UMP) where required, test ads in testing).
5. **Monetization and billing** (Play Billing for digital goods, no steering to outside payments unless allowed by region programs, subscription terms clear before purchase: price, period, trial, how to cancel; no deceptive paywall, no hidden costs, restore purchases; refund text).
6. **Deceptive behavior and impersonation** (no misleading claims such as fake virus warnings or fake "boost", metadata matches function, no hidden features, no mimicking other apps or brands, no fake reviews or incentivised ratings, in-app rating prompts via the Play API only).
7. **Device and network abuse, malware and mobile unwanted software** (no unexpected behaviour changes, no auto-updating outside Play, no dynamic code loading from outside, no interference with other apps or ads, clear uninstall).
8. **Spam, minimum functionality and quality** (app works, not a webview wrapper of a site without function, not a duplicate, listing not keyword stuffed, notifications not spammy).
9. **Store listing and promotion** (title 30 chars, no emoji or price or performance claims in title, no "best/#1", no misleading screenshots, accurate descriptions, no competitor names, graphics without store badges, app promotion not through spam).
10. **Restricted content** (UGC moderation and reporting, hate, violence, sexual, gambling, illegal activities, dangerous products, health misinformation, AI-generated content rules and reporting, financial services, VPN apps, Health apps declarations).
11. **Families and children** (if the audience includes under 13: Families policy, certified ad SDKs, no personal data from children, target audience form consistent with content and listing).
12. **Intellectual property** (no copyrighted content, brand names, open-source licences honoured, trademarks in listing).
13. **Target API and technical requirements** (target API meets the current deadline, 64-bit, App Bundle, size limits, `versionCode` increases, Play Integrity use if claimed, Android 15+ edge to edge and 16 KB page size if required at the time).
14. **App access and testing** (App content "app access" instructions if login is needed, demo account that works, no geo or device blocks hiding functionality from reviewers).
15. **Developer account and data requests** (developer contact details accurate and reachable, support email works, account type requirements such as closed testing for new personal accounts).
16. **Region and programme rules** (EU DSA trader status, UK and EEA consent, India/Brazil/other country-specific declarations the owner may need, tax or payment profile) flag as "owner to confirm".

## 4. Verdicts
Per area: **OK** (checked, no issue found), **RISK** (could be rejected: ambiguous text, missing disclosure, unknown SDK behaviour), **VIOLATION** (clear conflict with the rule), **UNKNOWN** (cannot be judged from the repo, needs Play Console or owner info), **N/A**. Every verdict cites evidence (`file:line`, manifest entry, listing text, policy page and quote under 15 words) and, for RISK and VIOLATION, the smallest fix plus who does it (code, listing, Play Console form, owner).

## 5. Report
1. Summary: counts per verdict, the top 3 blockers, and the date and sources of the policy text used.
2. Table: area, verdict, evidence, fix.
3. Detail sections for every RISK and VIOLATION.
4. Console checklist: which forms must match the code (Data safety, Ads, Advertising ID, target audience, permissions declarations, app access).
5. Open questions for the owner and the UNKNOWN items.
6. Save to `playstore/policy-audit-<date>.md` in the repo. Do not paste secrets (keys, ids) into it.
Then offer: fix the code findings, update the privacy policy (privacy-policy skill), update the listing (play-store-listing skill), or re-run after fixes.

## 6. Common mistakes
Answering from memory of old policies; trusting the Data safety form instead of the SDKs actually bundled; missing a permission added by a library in the merged manifest; ignoring the listing and screenshots; calling an app "compliant" instead of "no violation found"; forgetting region-specific and account-level requirements; changing code or console without being asked.
