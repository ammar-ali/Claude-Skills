---
name: play-store-listing
description: Write, check and localize a Google Play store listing: title, short and full description, screenshots, feature graphic, icon, categories, declarations (Data safety, VPN/accessibility/sensitive permissions), policy-safe wording, and per-language limits. Use when asked to write or improve a listing, prepare screenshots and graphics, check a listing against Play policy, or fill Play Console forms. Never publishes or edits the Console itself.
---

# Google Play store listing

**Safety rule:** prepare text, images and form answers as files; the owner enters them in Play Console and presses publish. Do not claim something is live unless it was checked.

## 1. Fields and limits (check the Console for current values)
| Field | Limit | Notes |
|---|---|---|
| App name | 30 characters | No emoji/ALL CAPS gimmicks, no price or "best/#1/free" claims, no unrelated keywords |
| Short description | 80 | The hook; shown on the page top |
| Full description | 4,000 | Searchable text; plain text, no repetition spam |
| What's new | 500 | per release (see release-notes skill) |
| Icon | 512x512 PNG, 32-bit, up to 1 MB | no ranking badges, no misleading marks |
| Feature graphic | 1024x500 PNG/JPG | keep key content central; no tiny text; no store-badge claims |
| Phone screenshots | 2-8; 16:9 to 9:16, 320-3840 px per side | show the real app UI |
| 7"/10" tablet screenshots | up to 8 each | needed to appear well on tablets |
| TV / Wear / Chromebook | per form factor | extra assets e.g. TV banner 1280x720 |
| Promo video | YouTube URL | optional |

## 2. Writing the text
- **Structure of the full description:** first lines = who it is for and the main benefit (this part shows before "Read more"); then 4-8 feature blocks with short headings; then privacy/permissions explanation if the app uses sensitive permissions; then trial/price/cancel facts if there is a subscription; then support contact. Natural keywords where a person would use them; no keyword stuffing, no competitor names, no unrelated trending terms.
- **Truthful:** only features that are in the released build; claims must be provable ("scan and remove duplicate photos", not "the fastest cleaner"). No "ads-free"/"free" if there is a trial or in-app purchase without saying so; mention subscription terms clearly. No fake testimonials, awards or rankings, no performance promises that the platform does not allow (e.g. "boost RAM x2", "kills viruses" without being a real antivirus).
- **Sensitive-permission apps** (VPN, accessibility, usage access, all-files access, SMS, background location): explain in plain words what the permission is used for, and what data is or is not collected; mirror the in-app disclosure and the Console declaration.
- **Tone:** simple words, short sentences, same facts in every language; the same product terms as in the app.
- **Count characters** after writing each language; keep a small margin; German/Russian often overflow.

## 3. Graphics
- Screenshots from the **real app** at final UI (dark/light consistent), with a short headline per image (one idea, large text, safe margins); order by value: first 3 images sell the app; show the paywall/pricing only truthfully; no device frames that hide UI; no personal data (accounts, real names) in captures (see android-emulator-testing for clean captures and demo data).
- One set per language when text is in the image; re-capture after UI or wording changes (stale screenshots are a common policy and trust problem).
- Feature graphic: product name/mark + one line; icon style consistent with the app icon.
- Provide tablet sets when the app supports tablets; TV banner for Android TV.

## 4. Declarations and policy (Console)
- **Data safety** and **privacy policy URL**: must match the app and policy (see privacy-policy skill).
- **App content:** target audience and children (if children are in scope, Families policy applies), content rating questionnaire, ads declaration, app access instructions with test credentials, government/news/health/finance declarations as applicable, advertising ID declaration.
- **Permissions declarations:** for VPN service, accessibility, all-files access, SMS/call log, usage access, exact alarms, full-screen intents, foreground service types: each has a form/video/justification and an in-app prominent disclosure; the listing must not contradict it. A short demo video (e.g. under 90 s, app opened and the sensitive capability shown, captions if unclear) is often requested.
- **Policies that commonly cause rejection:** misleading claims, deceptive behaviour, impersonation (names/logos of other brands), spam/repetitive content, metadata with keyword stuffing or irrelevant terms, undisclosed data collection, subscription terms not clear, unsupported "cleaner/booster/antivirus" claims, copyright/trademark use, ads that look like system notifications.
- Developer account status: personal accounts created recently may need a closed test with testers for a number of days before production; check the current requirement in the Console.

## 5. Localization
Write the English listing first; translate (see the localization skill); list languages by review status; check per-language limits; set a default language that matches the main audience; use custom store listings only when the audience differs.

## 6. Task: write or improve a listing
Inputs: features actually released, target users, constraints (subscription, permissions), existing listing and its metrics if available. Output files: per language `title`, `short_description`, `full_description`, screenshot headlines, character counts, a list of claims with where each is proven in the app, and the declaration answers. Then a checklist for the owner.

## 7. Task: audit a listing
Compare listing vs app vs policy vs Console forms. Flag unsupported claims, stale screenshots, keyword stuffing, missing subscription terms, missing permission explanation, over-limit text, inconsistent translations, trademark use. Rank by rejection risk.
