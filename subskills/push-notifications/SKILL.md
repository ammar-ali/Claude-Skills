---
name: push-notifications
description: Design, implement, write copy for, test and review push notifications (FCM/APNs or any provider) for mobile apps, including notification channels, permission prompts, targeting, localization, deep links, frequency, analytics and store-policy compliance. Use when asked to add push to an app, write a push campaign, fix notifications not arriving, or review notification behaviour. Never sends anything itself.
---

# Push notifications: general rules

## 0. Safety rule: a send is outward-facing
Writing, scheduling and testing code is fine. **Actually sending a push to real users is irreversible and public**: prepare the campaign (copy, audience, time, deep link, dry-run output) and stop; the owner confirms and presses Send. Never send to production audiences, never send "just to test" to real users; test with your own device token or a test topic/segment.

## 1. Decide whether push is the right tool
Push is for things that are timely, relevant and wanted by the person: a result they waited for, a reminder they set, a transaction, a security event, an update they asked about. It is a poor tool for generic promotion and re-engagement spam: it trains people to disable notifications or uninstall. Ask: what does the person gain right now? If the answer is only "we want them back", reconsider or lower the frequency.

## 2. Types and what to use for each
- **Local notifications** (scheduled by the app on the device: reminders, timers, finished background work): no server, no token, no consent beyond notification permission. Prefer these when the app knows the moment.
- **Remote notifications** (server-triggered, via FCM/APNs/other): campaigns, news, transactional events, cross-device messages.
- **Data messages vs notification messages (FCM):** a *notification* message is displayed by the system when the app is in the background (little control, limited custom handling); a *data* message always reaches the app code, which builds the notification itself (full control: channel, localisation, actions, suppression rules). Use data messages when the app must decide what to show; use notification messages for simple one-way announcements.
- **Topics / segments / tokens:** topics for broad groups (language, platform, app version, opt-in category); tokens for one device or a short list (testing, transactional); server-side segments or conditions for combinations. Never put personal data in a topic name.

## 3. Android implementation checklist
1. **Permission:** Android 13+ (API 33) requires the runtime `POST_NOTIFICATIONS` permission. Ask in context (after the person sees the value), not on first launch; handle denial gracefully, and never ask again in a loop; offer a way to open the system notification settings.
2. **Channels (API 26+):** every notification belongs to a channel; create channels at startup, one per user-meaningful category (e.g. results, reminders, news), with sensible default importance. Users control channels; importance cannot be raised by the app after creation (changing it needs a new channel id). Ongoing/foreground-service notifications get their own low-importance channel.
3. **Token handling:** read the registration token, send it to your backend only if a backend needs it, refresh on `onNewToken`; delete it on logout/account deletion; tokens go stale (handle "unregistered" responses by pruning them).
4. **Message handling:** keep `onMessageReceived` fast and crash-free (it has seconds of execution time); parse defensively; unknown fields are ignored; never trust payload data for security-sensitive actions.
5. **Content:** small icon (monochrome), title, short text, optional big text/image, tap action (PendingIntent with `FLAG_IMMUTABLE`), at most 2-3 actions. Set the correct `TaskStackBuilder`/back stack so back goes somewhere sensible.
6. **Deep links:** one tap opens the exact screen the text promises; handle the app being killed, in background, or foreground; validate the link target; fall back to home if the target no longer exists; log when it fell back.
7. **Grouping and dedupe:** stable notification ids or tags so updates replace instead of stacking; group related items; cancel notifications that became obsolete.
8. **Doze/OEM battery limits:** high-priority FCM only for time-critical messages (quota is enforced); some OEMs kill background apps and delay delivery. Do not promise exact delivery times.
9. **iOS notes:** APNs permission prompt (can be asked once, "provisional" option for quiet delivery), notification service extension for rich content, `apns-collapse-id`, background push is throttled.

## 4. Campaign design
- **Audience:** define who and why: language, app version (do not announce a feature to versions that lack it), platform, plan, activity, opt-in category. Exclude people who just did the action, recently received a push, or opted out. Test the audience size before sending.
- **Frequency:** set caps (e.g. max 1 promotional push per week per person, none within 24 h of another); transactional pushes are exempt. Respect quiet hours in the person's time zone (no sends at night local time); prefer sending by local time or at a time of day when the audience is active.
- **Copy:** title <= ~40 characters and body <= ~100 so nothing is cut on small screens (Android shows less when collapsed); lead with the benefit or the fact, concrete over clever; one idea, one action; no ALL CAPS, no clickbait, no fake urgency, no false claims (e.g. "your phone is infected"), no emoji spam. Honest about what happens on tap. Never include sensitive data in the text (it shows on lock screens) unless the lock-screen visibility is set to private.
- **Localization:** one version per supported language, chosen by the app's language/locale; translate meaning, check length per language; do not send untranslated English to other languages; mark unreviewed translations for the owner.
- **Experiments:** change one variable (copy, time, audience); define the success metric first (opens, a downstream action), send to a random split, read it after enough time.
- **Content calendar:** keep a log of every campaign (date, audience, copy, link, result) so repeats and fatigue are visible.

## 5. Analytics for push
Track the funnel with the project's analytics rules: **sent** (server count) -> **delivered/received** (app-side event, optional) -> **opened** (tap event with campaign id, has_link, language) -> **action completed**. Add a campaign id to the payload and to the open event. Do not log message text, tokens or personal data in analytics. Watch: open rate, opt-out/disable rate after sends, uninstall rate near sends, permission-grant rate, and delivery failures (invalid/unregistered tokens).

## 6. Policy and legal (check before building campaigns)
- Respect the platform permission and system settings; do not trick people into enabling notifications; no notifications that imitate system alerts, other apps, or ads shown outside the app in ways the store forbids.
- Marketing pushes may need consent depending on region (EU/UK ePrivacy/GDPR, CAN-SPAM-like rules, local telecom rules). Transactional/security messages differ from marketing. Offer an in-app way to turn categories off and honour it.
- No deceptive, misleading or abusive content; no pushes that only advertise other apps from the same publisher in ways the store restricts; follow the store's notification and spam policies.
- The privacy policy and store data forms must mention push tokens/IDs and the push provider.

## 7. Task: add push to an app
Confirm provider and whether a backend exists; add the SDK; create channels; implement permission flow in context; token registration and refresh; data/notification handling; deep links; analytics events; settings screen (categories on/off, link to system settings); unit-test payload parsing and routing logic; document the payload format; give the owner a way to send a test to their own device only.

## 8. Task: write a campaign
Output a ready-to-review brief: goal, audience and exclusions (with size), send time and time zone logic, per-language title/body (with character counts), deep link, payload (campaign id), success metric, risks. Do not send.

## 9. Task: debug "notifications do not arrive"
Check in this order: permission granted (API 33+) and app notifications enabled in system settings; channel not blocked or silenced; Do Not Disturb / focus modes; token valid and current (compare the device's token with the one the server uses; look for "unregistered"); message type (notification vs data) and payload fields; priority; battery optimisation / OEM autostart limits; app force-stopped (no pushes until reopened); network and Google Play services present; server errors in the send response; app code not crashing or discarding the message in the handler. Reproduce with a single-token test send to your own device and read the provider's response.

## 10. Task: review notification behaviour
Look for: prompting for permission at launch; one channel for everything; no way to opt out of categories; notifications with no deep link or wrong target; stacking duplicates; sensitive text on the lock screen; high frequency; untranslated copy; stale tokens never pruned; foreground-service notifications that stay forever; missing analytics for opens; copy that over-promises. Report with file:line and rank by user harm.
