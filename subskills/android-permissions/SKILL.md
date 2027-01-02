---
name: android-permissions
description: Design permission flows and Play-policy compliance for Android apps: runtime permissions, special access (all files, usage access, notification, overlay, exact alarm), VPN/accessibility/foreground-service rules, in-app disclosure, rationale and denial handling, and manifest review. Use when asked to add or change a permission, fix a permission flow, justify a sensitive permission for Play, or audit manifest permissions.
---

# Android permissions

## 1. Principles
Ask for the **least** permission, as **late** as possible (when the person triggers the feature), with a **plain explanation** before the system dialog, and make the app **useful without it** where possible. Never request a permission "just in case". Re-check permission state every time the feature runs (users revoke in Settings). Only declare in the manifest what the code uses; every extra permission is a store-review and trust cost and must appear in the privacy policy and Data safety answers where data is accessed.

## 2. Kinds
- **Normal** (granted at install): internet, network state, vibrate, etc. No prompt.
- **Dangerous / runtime** (prompt): camera, microphone, location (coarse/fine, background separately), contacts, photos/video/audio (granular media permissions on Android 13+), notifications (`POST_NOTIFICATIONS`, Android 13+), nearby devices, calendar, phone, SMS (heavily restricted by Play).
- **Special access** (a Settings screen, not a dialog): all-files access (`MANAGE_EXTERNAL_STORAGE`), usage access, display over other apps, notification listener, accessibility service, device admin, exact alarms, battery-optimisation exemption, VPN consent (`VpnService.prepare` system dialog), install unknown apps, write settings.
- **Signature/privileged:** not available to normal apps; if a feature needs one, use the system's own screen instead.

## 3. Runtime flow (pattern)
1. Check state: `ContextCompat.checkSelfPermission` (or the special-access API).
2. If granted -> run the feature.
3. If not -> show an **in-context rationale** (why, what the feature does with it, what is not collected) -> launch the request with the Activity Result API (`registerForActivityResult(RequestPermission())`).
4. **Denied once:** keep the feature in a clear "needs permission" state with a retry button; **denied with "don't ask again"** (`shouldShowRequestPermissionRationale` is false after a denial): send the person to the app's settings screen (`Settings.ACTION_APPLICATION_DETAILS_SETTINGS`), do not loop the dialog.
5. **Special access:** open the right Settings intent, explain on return, re-check in `onResume`.
6. Test: grant, deny, deny-forever, revoke while the app is running, process death, first run vs upgrade, work profile, tablet/TV (some permissions are absent).
Keep the permission logic in one helper/ViewModel path, with unit-testable decisions (which rationale, which state) separate from the Activity calls.

## 4. Play policy hot spots
- **All-files access** (`MANAGE_EXTERNAL_STORAGE`): allowed only for core file-management/backup/antivirus/document-management style functionality; requires a Console declaration and justification; prefer scoped storage, the media permissions or the photo picker when possible.
- **Photos/videos:** use the system **photo picker** instead of broad media permissions where it fits (no permission needed); Play restricts broad photo/video access to core use cases.
- **VPN service:** for apps whose core function is a VPN/tunnel; declaration form, prominent in-app disclosure before the system consent, encryption requirements, no traffic manipulation for ads or monetization, accurate store text. A local DNS/firewall filter must still follow the declaration and be described honestly.
- **Accessibility service:** only for real accessibility needs or limited exceptions; declaration form and disclosure; no scraping or acting on behalf of the user without clear purpose.
- **SMS/call log, background location, usage access, exact alarms, full-screen intents, query-all-packages, foreground service types:** each has its own restricted-permission declaration; use `<queries>` for package visibility instead of `QUERY_ALL_PACKAGES` when possible; pick the exact foreground-service type and justify it.
- **Notifications:** ask in context on Android 13+, not at first launch; create channels (see push-notifications skill).
- **Prominent disclosure:** a full-screen/dialog explanation shown **before** the permission request, naming the data and purpose, with an explicit accept action; must not be only in a policy link or buried in settings. It must match the listing, the privacy policy and the Data safety form.

## 5. Task: add a permission
State the user-visible feature that needs it; check for a no-permission alternative (picker, system UI, `ACTION_*` intent, scoped storage); declare it in the manifest with `maxSdkVersion`/`required="false"` features where right; implement the flow (section 3); write the rationale text (localized); update privacy policy, Data safety and the store listing; test the matrix; add analytics for granted/denied (no personal data).

## 6. Task: audit permissions
Merge-manifest (`aapt2 dump badging` or the merged manifest report) and list each permission with: where it is used in code (grep the API), why, whether it can be removed or replaced, whether it needs a Play declaration, and whether the policy and Data safety mention it. Flag permissions that come from libraries and can be removed with `tools:node="remove"`. Flag dangerous ones requested at launch, missing denial handling, missing disclosure, and exported components without protection.
