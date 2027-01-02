---
name: in-app-purchases
description: Set up, debug and test in-app purchases and subscriptions on Android with Google Play Billing, optionally through RevenueCat (offerings, entitlements, trials, restore, paywalls), including common failures such as no packages loaded, purchase not allowed, and pending payments. Use when asked to add monetization, fix purchases failing, test billing, or analyze purchase funnels. Never makes real purchases or changes store pricing itself.
---

# In-app purchases (Play Billing, with or without RevenueCat)

## 1. Concepts
- **Product types:** subscriptions (base plans + offers, e.g. a free trial or intro price), one-time products (lifetime/unlock), consumables. A subscription can have several base plans (monthly, yearly); trials and discounts are **offers** on a base plan.
- **Entitlement:** what the app checks ("is the user Pro?"). Check an entitlement/active state, never a product id scattered through the code, so products can change without app updates.
- **RevenueCat layer (if used):** products are imported from Play; an **offering** groups **packages** (annual, monthly, lifetime); an **entitlement** is attached to products; the SDK gives `CustomerInfo` and listens for changes (renewals, refunds, purchases on another device). The **public SDK key** (starts with the platform prefix, Android keys start `goog_`) goes in the app; a **secret key** (`sk_`) must never ship in an app.
- **Server truth:** the store/RevenueCat decides access; the app caches the last known state for offline use with a sensible expiry and re-checks on start and resume.

## 2. Setup checklist
1. Play Console: app created, merchant/payments profile set, products and base plans created and **active**, prices set, trial/intro offers configured (eligibility rules!), license testers added (Settings > License testing).
2. The app build must be **uploaded to a testing track** (at least internal) and installed from Play (or with `--local-testing`) for billing to work with real products; sideloaded/debug builds with a different signature often get "item unavailable".
3. RevenueCat dashboard: project + Play app with service-credentials, products synced, entitlement created and attached, an offering marked **current** that contains packages for the products, paywall/flow (optional).
4. App: add the SDK; configure once in `Application` with the public key; log in/identify only if the app has accounts; load offerings; show prices from the store (localized strings from the product, never hard-coded prices); buy with the Activity; handle every outcome (below); restore button; "Manage subscription" link; terms and privacy links on the paywall.
5. Backend notifications (optional but recommended): real-time developer notifications to RevenueCat/your server so renewals, grace periods and refunds update access.

## 3. Handling purchase outcomes (design every branch)
- **Success:** entitlement active -> unlock, thank the user, log `purchase_completed` with price/currency.
- **Cancelled by user:** quiet, no error toast; log as cancelled.
- **Pending** (slow payment methods, family approval): tell the user it will unlock when payment clears; do not unlock yet; entitlement arrives via the listener later.
- **Already owned:** restore silently and unlock, do not show an error.
- **Failure:** map the error to a short message and a retry; log a reason token + error code (see analytics-events skill). Never lose a paid purchase: on app start and resume, refresh customer info; acknowledge purchases (the SDK does it; raw Billing must within 3 days or Play refunds).
- **Trial and refunds:** access ends when the entitlement becomes inactive; stop paid features gracefully, not with a crash.

## 4. Common failures and what they mean
| Symptom / code | Likely cause | What to check |
|---|---|---|
| No offerings / "no_current_offering" | No offering set as current, or empty | Dashboard: current offering, packages attached |
| Offerings load but package missing ("no_package") | Product not in the offering, inactive in Play, wrong package type (identifier vs annual/monthly/lifetime), not yet propagated (can take hours) | Dashboard + Play Console base plan active, package type mapped to what the app asks for |
| `PurchaseNotAllowedError` ("not allowed to make the purchase") | Billing unavailable for this device/account: no Play account, restricted profile or work profile, emulator without Play, old Play version, region where Play billing is not allowed | Try another device/account; log installer and Play billing status as properties |
| `ProductNotAvailableForPurchaseError` / item unavailable | Product inactive, wrong app signature/track, country not enabled, tester not eligible | Install from a Play track; price available in the country |
| `StoreProblemError`, `NetworkError`, timeouts | Play services/network; transient | Retry with backoff; show a retry, not a dead end |
| Purchase succeeds but not unlocked | Entitlement not attached to that product, entitlement name mismatch, listener not applied | Compare `CustomerInfo.entitlements`; check the app uses the entitlement id |
| Works for you, fails for users | Test accounts vs real accounts, sideloaded APKs, countries, old app versions | Split failures by version, country, installer, Play status; count distinct users (see analytics-events) |
Many failures from a few repeating devices/versions are usually test devices or restricted accounts, not a product bug.

## 5. Testing
- License testers buy for free and subscriptions renew on a **fast schedule** (e.g. monthly = 5 min); use that to test renewal, expiry, cancel, grace period, refund.
- Test on a real device with Play: purchase, cancel mid-flow, restore on a second device, reinstall, offline start with a cached entitlement, trial start and trial end, upgrade/downgrade between plans, app update from the previous version.
- Unit-test the pure parts: plan selection, price formatting, "which plan to preselect", entitlement-to-state mapping, outcome-to-message mapping (see the unit-tests skill). Billing calls themselves are tested with fakes of the repository.
- Never test with real money in a way that charges a real customer; never change live pricing as part of a code task.

## 6. Paywall rules (policy and conversion)
Show the real price, billing period, trial length and that it renews, and how to cancel; no pre-selected hidden fees; no dark patterns (fake countdowns, hidden close button); a visible close; restore purchases; links to terms and privacy; localized price; do not block essential system functions behind a paywall in ways the store forbids. Track the funnel: paywall viewed -> plan selected -> purchase started -> completed | cancelled | failed | pending, with the source (which feature opened the paywall) and the plan.

## 7. Task: add purchases to an app
Confirm products/plans/offers with the owner; add SDK + key from config (never hard-code a secret); repository interface (`Billing`: `plans()`, `purchase(plan)`, `restore()`, `state: StateFlow<AccessState>`); ViewModel for the paywall; UI; analytics events; tests; a debug-only unlock path that cannot exist in release; documentation of the dashboard and Play Console steps the owner must do.

## 8. Task: debug a purchase problem
Collect: error code/reason, app version, device/OS, installer, country, whether prices loaded, offering/package ids, Play billing status. Reproduce on a licensed tester device; read the SDK debug log; compare dashboard and Play configuration with what the app asks for; check the table in section 4; report the cause with evidence and the fix, separating what is a configuration step for the owner from what is a code change.
