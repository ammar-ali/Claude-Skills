---
name: play-console-forms
description: Turn the real behaviour of an Android app (manifest, SDKs, code, listing) into the exact answers for Google Play Console forms: Data safety, Ads, Advertising ID, target audience, app category and sensitive permission declarations, app access, and health/financial forms, as a checklist file for the owner to enter. Use before a release that changes data, ads, permissions or audience, or after a policy warning. Never submits anything.
---

# Play Console forms

The owner enters and submits the forms; this skill prepares answers and checks they match the build. Pair it with `play-policy-audit` for the full rules.

1. **Evidence:** merged release manifest permissions, dependency list (ads, analytics, crash, billing, auth, ML), network calls and what they send, privacy policy URL and text, listing text. Read current Play wording for each form before answering; forms change.
2. **Answer sheet** (`playstore/console-forms.md`), one section per form, each answer with its evidence (file or SDK):
   - **Data safety:** per data type (location, personal info, financial, health, messages, photos/videos, files/docs, app activity, web browsing, app info and performance, device or other IDs): collected? shared? purpose (functionality, analytics, advertising, fraud, account)? optional? processed ephemerally? Include SDKs (ads, analytics, crash reporting, billing provider). Encrypted in transit; deletion request method and link.
   - **Ads:** contains ads yes/no; **Advertising ID:** used yes/no and purposes; `AD_ID` permission present in every active artifact.
   - **Target audience and content:** age groups (avoid children groups unless Families policy is met), appeals to children check, content rating questionnaire answers.
   - **App category and contact details**, privacy policy URL, **app access** (demo login if needed), **news/government/financial/health** declarations if relevant.
   - **Sensitive permission declarations:** all files access, usage access, SMS/call log, accessibility, VPN, exact alarms, full-screen intent, photo/video: purpose text, in-app video demo steps, why alternatives (picker, MediaStore) are not enough.
   - **Foreground service types** declarations, **data deletion** page, **government/financial/health** only when applicable.
3. **Cross-check:** every answer vs the privacy policy and the code; flag mismatches (an SDK collecting data not declared, policy saying "no ads").
4. **Output:** the sheet plus "to do in Console" list in the order of the Console menu, and open questions for the owner. Mark answers that depend on the owner's business facts as **owner to confirm**.
5. Never claim a form is complete in the Console; say "prepared".

Common mistakes: answering from the privacy policy instead of the SDKs; forgetting the billing provider and crash SDK in Data safety; Advertising ID declared but `AD_ID` missing in an older artifact; child-directed age group by accident; inconsistent privacy policy.
