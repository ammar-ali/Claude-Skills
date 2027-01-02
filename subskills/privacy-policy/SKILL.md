---
name: privacy-policy
description: Write, update, audit or align a privacy policy (and the matching store data-safety / app-privacy forms) for a mobile app or website, based on what the code actually does. Use when asked to create or change a privacy policy, answer Google Play Data safety or Apple privacy labels, check whether the policy matches the app, or review what data an SDK collects. Not legal advice.
---

# Privacy policy: write it from the code, keep it true

A privacy policy is a promise. The most common failure is a policy that says less (or something different) than the app does. Work in this order: **find out what the app really does -> write it in plain words -> make the store forms say the same -> keep all three in sync.** This skill gives structure and checks; it is not legal advice. For anything touching children, health, finance, biometrics, precise location, or a regulated market, recommend review by a qualified lawyer and say so plainly.

## 1. Build the data inventory first (from the code, not from memory)
Search the project and list, for every item: **what** data, **why**, **where it goes** (stays on device / our server / a third party), **how long**, **whether it identifies the person**, and **whether it is optional**.
- Dependencies and SDKs: read `build.gradle*`, `Podfile`, `package.json`, manifests. For each SDK note what it collects and whether it is on by default (analytics, crash reporting, ads, attribution, A/B testing/remote config, push, payments/subscriptions, maps, social login, error tracking, WebView).
- Permissions: `AndroidManifest.xml` (`<uses-permission>`, special accesses such as VPN service, accessibility, usage access, all-files access, notification listener, camera, microphone, location, contacts, photos), `Info.plist` usage strings. Each sensitive permission needs a plain-language reason.
- Network calls: every host the app contacts and what it sends (grep for URLs, HTTP clients, SDK keys). Include downloads (lists, config) that reveal the device's IP address to the server.
- Local storage: databases, preferences, files, logs, caches, clipboard, backups. Data that never leaves the device is still worth stating (it is a trust point) but it is not "collected" in store-form terms.
- Identifiers: advertising ID, install ID/app-instance ID, device ID, account ID, push token, IP address.
- Account and payments: who processes payments, what the app receives back, whether any email/user ID exists.
- Children: is the app directed to children or likely to be used by them?
Write the inventory into a short table before drafting anything; it is the source for the policy and the forms. Mark unknowns as questions to the owner, do not guess.

## 2. Structure of the policy (use these headings, plain language, short sentences)
1. **Who we are and how to contact us**: legal name or individual developer name, contact email that is monitored (and postal address if the law/market requires one).
2. **Summary** (3-6 lines in plain words: what we collect, what we never collect, who we share with).
3. **What we collect and why**: table or list by category with purpose and legal basis (GDPR bases: contract, legitimate interest, consent) where the law applies.
4. **What stays on your device**: data processed locally and never sent to us.
5. **Who receives data** (each named third party or category: analytics, crash reporting, payments, ads, hosting), what they get, and a link to their policy. Say if data is sold or shared for advertising (most apps: "we do not sell personal data").
6. **Permissions** the app asks for and exactly what each is used for.
7. **Retention**: how long each kind is kept and how it is deleted.
8. **Your choices and rights**: how to turn analytics/crash reporting/ads personalization off, how to delete data, how to ask for access/deletion/correction; GDPR (EEA/UK), CCPA/CPRA (California), other regional rights; response time.
9. **Children**: not directed to children under 13 (16 in some regions) / what happens if data from a child is found; if the app IS for children, stop and get specialist advice (COPPA, GDPR-K, Play Families policy).
10. **International transfers and security**: where processors are located, safeguards, encryption in transit, "no system is perfectly secure".
11. **Changes to this policy**: how people are told, with an **effective date** at the top.
12. **Contact** (repeat).
Keep it readable: a person should understand it in two minutes. No copy-pasted legal boilerplate that contradicts the app. Do not claim "we never collect anything" while an SDK collects an install ID.

## 3. Truthfulness rules (what you may and may not write)
- Only state "we do not collect X" after checking code AND every SDK for X. Anonymous != non-personal: install IDs, advertising IDs and IP addresses are personal data under GDPR.
- If an SDK collects something by default (analytics, crash reports, an install ID), the policy must say so, even if you do not use that data.
- "No account" / "no data leaves your phone" are strong claims: verify every network call before using them; downloading a file still reveals an IP address to that server.
- Describe third parties by role and name them; link their policies. If a feature sends names/queries to a chosen provider, say who and what.
- Do not describe features that are not built; do not omit features that are.
- Never invent company details, registration numbers, addresses or legal claims. Leave a clearly marked placeholder and ask the owner.

## 4. Store forms must match the policy
- **Google Play, Data safety:** declare every data type collected or shared (including by SDKs), whether it is optional, processed ephemerally, encrypted in transit, deletable on request, and the purpose. Data processed only on device and never sent off it is not "collected". The policy URL must be public, a working HTML page (not a PDF, not behind login, not geo-blocked), name the app/developer, and be linked inside the app too. Sensitive permissions and APIs (VPN service, accessibility, all-files, SMS/call log, background location) have their own declaration forms and a prominent in-app disclosure; the policy must be consistent with them. Account-deletion requirements apply if the app has accounts.
- **Apple, App Privacy labels + ATT:** data linked to the user, used for tracking, not linked; the tracking prompt is needed only for cross-app tracking. Privacy manifest entries for required-reason APIs and listed SDKs.
- Answer each form field from the inventory table, then compare the three artefacts (code, policy, form) line by line.

## 5. Consent and controls in the app
Where law or store policy requires it (EEA/UK/some states): ask before non-essential analytics, ads personalisation or tracking, with a way to refuse and change the choice later. First-run disclosure must be shown before the data is collected. A settings screen link to the policy and a working data-deletion/opt-out path are expected. Do not pre-tick consent.

## 6. Hosting and format
Publish as a plain HTML page on a stable HTTPS URL the owner controls, with the effective date and a version history or "last updated" line, readable on mobile, in the app's main languages if the store listing is localised (translations must say the same thing; mark unreviewed machine drafts as such). Keep the source of the page in the repo, change it in the same commit as the feature that changes the data handling.

## 7. Task: write a new policy
1. Build the inventory (section 1); ask the owner for what code cannot show (contact, legal entity, where servers are, account/deletion process, target audience).
2. Draft with the structure in section 2, in the owner's tone, plain words.
3. Fill the store forms' answers from the same inventory and list them for the owner.
4. Produce a checklist of what the owner must do outside the code (publish URL, set the Play Console/App Store fields, add the in-app link, configure SDK consent/opt-out).
5. State clearly: draft for review, not legal advice; list assumptions and open questions.

## 8. Task: update or audit an existing policy
Diff the current code against the policy: new SDKs, new permissions, new endpoints, new features, new countries; changed retention; changed purposes. List every mismatch with the code location and the sentence it contradicts, ranked by risk (undisclosed collection and sensitive data first). Propose the exact new wording and the form changes, bump the effective date, and add a change note.

## 9. Red flags to raise immediately
Advertising ID or tracking SDK without disclosure/consent; analytics events that contain personal data, URLs, typed text or health data; secrets or tokens in the app; data sent over HTTP; collecting data from children; sending browsing history, contacts, photos or files off the device; a policy that is a PDF, unreachable or without a contact; claims ("never", "no data", "anonymous") the code does not support; health, biometric or precise-location data without explicit consent and a lawyer's review.
