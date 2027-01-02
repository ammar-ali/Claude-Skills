---
name: admob-ads-integration
description: Add or review AdMob ads in an Android app end to end: test-ads safety rule, consent (UMP), banner, native, interstitial, optional rewarded video, Pro/TV exclusions, Remote Config kill switch, RevenueCat ad tracking, ADS_TEST_DEVICES, app-ads.txt, privacy policy and Play declarations. Use when asked to add ads, fix ads not showing, prepare going live with ads, or check ads policy. Never shows or clicks real ads while testing.
---

# AdMob ads integration

**Hard rule (never weaken):** real ads only for real people. Every build shows Google's sample ad units unless ALL hold: a release built on purpose with `-PADS_LIVE=true` and the app's own real ids, not debuggable, installed from Google Play (`com.android.vending`), not an emulator, not Firebase Test Lab, device not in `ADS_TEST_DEVICES`. Keep this as one pure function (`AdSafety.liveAllowed`) with a unit test over every combination. Never click ads yourself. Never reuse another app's AdMob ids.

## 1. Decide first (ask the owner, one decision each)
Audience (free only; never Pro, never TV, never when billing is off); formats (banner, native, interstitial, rewarded); pacing (interstitial gap, default 240 s, Remote Config 60..3600); rewarded must be **optional** (AdMob policy) unless the owner accepts the risk in writing in chat; screens with no ads (onboarding, paywall, scans in progress, private screens such as vault, app lock, security checks); branch for the work.

## 2. Build in this order
1. **Gradle:** `play-services-ads`, the RevenueCat ad add-on (`purchases-admob`, same major as `purchases`), BuildConfig fields for ids (empty by default), `manifestPlaceholders["admobAppId"]` = Google sample app id; a release-only block that fills real ids from `~/.gradle/gradle.properties` only when `ADS_LIVE=true`. Real ids never in the repo.
2. **Manifest:** AdMob `APPLICATION_ID` meta-data; keep `AD_ID` (do not remove it); keep WorkManager/Room R8 rules.
3. **Safety + config:** `AdSafety`, `AdsConfig` (unit ids, test-device list, device-id log tag `ADS_TEST_DEVICES`), `AdEligibility` (pure rule + real Pro state), `AdFlags` (Remote Config `ads_enabled` default true, gap seconds), `InterstitialPolicy`.
4. **Consent:** UMP `requestConsentInfoUpdate` then `loadAndShowConsentFormIfRequired`; start `MobileAds` only after `canRequestAds()`; a Settings row "Ad privacy choices" only when privacy options are required; give callers an `onDenied` path so busy flags never stick.
5. **Formats:** banner into one existing slot, hidden until loaded; interstitial after a finished action, preloaded, never makes the user wait, expires after ~50 min; rewarded = optional video that grants ONE use of ONE one-shot feature for ~10 min; no app-open ads unless the owner asks. Track with the RevenueCat `loadAndTrack...` helpers when Purchases is configured.
6. **Analytics:** one event (`ad_result`: format, result, screen, code) documented in the analytics catalogue.
7. **Pro:** "Remove all ads" first in the Pro benefits in every design and language (not on TV). RevenueCat dashboard paywall text is the owner's step.
8. **Docs and policy:** privacy policy and site (AdMob, advertising ID, consent, opt-out, where ads never show), store copy without "no ads" claims, `app-ads.txt` on the developer domain with the publisher line, Play Console steps file (Ads = yes, Advertising ID, Data safety, audience adult).

## 3. Test (test ads only)
Unit tests (safety combinations, eligibility, gap clamp, reward grant expiry). Emulator: debug build shows the "Test Ad" banner; a Pro tester account correctly sees none (offer a debug-only "see as free" switch); release R8 build starts with 0 FATAL. Say plainly what was NOT verified (full-screen ad flow, consent in the EEA, TV, tablet, live ids).

## 4. Going live (owner steps, listed, not executed)
Create the AdMob app and units, put ids in `~/.gradle/gradle.properties`, create Remote Config params, build `bundleRelease -PADS_LIVE=true`, install from the Play internal track, read the device id from logcat tag `ADS_TEST_DEVICES`, set `ADS_TEST_DEVICES`, rebuild, upload, turn on impression-level revenue, staged rollout, watch ad failure codes and ANR rate.

## Common mistakes
Ids of another app; forgetting the Pro/TV exclusion; forcing rewarded video; asking consent after requesting ads; ad on the launch screen; "no ads" still in the listing or website; AD_ID removed; real ads on the owner's own phone.
