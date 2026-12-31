---
name: accessibility-check
description: Check and improve Android app accessibility: TalkBack/screen reader labels and focus order, touch target size, color contrast, text scaling, motion, keyboard/D-pad and TV focus, right-to-left, and Play accessibility requirements. Use when asked to audit accessibility, fix a TalkBack issue, check contrast or font scaling, or make a screen accessible.
---

# Accessibility check (Android)

## 1. Principles
Everything a sighted touch user can do must be possible with a screen reader, a keyboard/D-pad or switch device, large text, and low vision settings. Accessibility is mostly **structure and labels**, not extra features; fixing it also improves tests and TV navigation.

## 2. Checklist
**Screen reader (TalkBack)**
- Every interactive element has a meaningful **name** (text or `contentDescription`), a **role** (button, checkbox, switch, tab: use proper widgets, or set `AccessibilityNodeInfo` roles/`accessibilityDelegate`/`stateDescription` on custom views), and a **state** (checked, selected, expanded, "3 of 5").
- Decorative images: `importantForAccessibility="no"`; informative images: a description of the information, not "image of ...". Icons-only buttons need labels. Do not include the control type in the label ("Settings button").
- Group related text into one focusable item (`android:screenReaderFocusable`, `focusable`, merged semantics) so a row reads as one announcement; avoid unlabeled, duplicate or off-screen focusable items.
- **Focus order** follows visual and logical order (`accessibilityTraversalBefore/After` only when needed); dialogs and bottom sheets trap focus; after a navigation, focus moves to the new screen's title/first element; closing a dialog returns focus to the trigger.
- Dynamic changes are announced politely (`accessibilityLiveRegion="polite"`, `announceForAccessibility` sparingly): errors, loaded results, timers (not every second).
- Custom actions for swipe-only gestures (`ViewCompat.addAccessibilityAction`); every gesture-only feature needs a button alternative.
- Text fields have labels (not only hints), error text linked, input types set; no placeholder-only labelling.
- Charts and custom drawing: provide a text summary or accessible description of the data.

**Touch and motor**
- Touch targets **at least 48x48dp** (use padding/`TouchDelegate`, not only a bigger icon); adequate spacing; no tiny close buttons; avoid precise gestures and timed actions; allow cancel/undo for destructive actions.

**Vision**
- **Contrast:** normal text >= 4.5:1, large text (>= 18sp or 14sp bold) and meaningful icons/borders >= 3:1, in light and dark themes and in every state (disabled excepted by convention but still readable); do not rely on color alone (add icon/text/pattern).
- **Text scaling:** sizes in `sp`; test at 130%, 200% (and display size large); layouts wrap or scroll, nothing truncated or overlapping, no fixed-height text containers.
- Respect the system **bold text**, **high contrast text**, **color correction**, and **remove animations** settings (`ValueAnimator.areAnimatorsEnabled()`, no essential info in motion; no flashing > 3 times per second).
- Dark theme must also be accessible (do not pure-invert).

**Keyboard / D-pad / TV / switch access**
- All controls reachable and operable by D-pad/Tab and Enter; a **visible focus indicator**; logical focus order; no focus traps; `nextFocus*` set where automatic order is wrong; long lists scroll with focus; TV uses leanback-style focus and large targets.

**Language and layout**
- Screen reader language follows content (`android:textLocale` for mixed content); RTL layouts mirror correctly (see localization skill); numbers and dates read naturally; abbreviations avoided or expanded in descriptions.

**Time and media**
- No time limits that cannot be extended; captions/transcripts for audio/video; auto-playing media can be stopped.

## 3. How to test
1. **Automated:** Android Lint accessibility checks; **Accessibility Scanner** app on the device (touch target, contrast, labels); Espresso `AccessibilityChecks.enable()` in instrumented tests; Compose/Views a11y test APIs.
2. **TalkBack walkthrough:** enable TalkBack (emulator image with Play services, or `adb shell settings put secure enabled_accessibility_services com.google.android.marvin.talkback/com.google.android.marvin.talkback.TalkBackService`), navigate with swipe right/left, double tap to activate; every screen from launch to the end of core flows; listen to what is announced and whether focus order makes sense.
3. **Text and display:** font scale 2.0 (`adb shell settings put system font_scale 2.0`), display size largest (`wm density`), landscape, small phone; dark mode; RTL (developer options "Force RTL" or an RTL locale).
4. **Keyboard/D-pad:** `adb shell input keyevent KEYCODE_DPAD_DOWN/UP/LEFT/RIGHT/CENTER`, Tab key with a hardware keyboard on the emulator; on a TV emulator use only D-pad.
5. **Switch Access / Voice Access** spot checks for core flows when time allows.
Record what was tested on which device; do not claim full compliance from automated checks alone (they find roughly a third of issues).

## 4. Fix patterns
- Missing label: set `android:contentDescription` (localized string) or associate a visible label with `android:labelFor`.
- Small target: wrap in a 48dp container (`minWidth/minHeight`) or `TouchDelegate`.
- Custom view: extend a standard widget, or implement `onInitializeAccessibilityNodeInfo` with role/state, and handle `performClick`.
- State change: use `stateDescription` ("On"/"Off") instead of changing the label.
- Contrast: adjust the token in the theme (see figma-to-android), not a one-off color.
- Grouping: make the row `focusable` and put a combined `contentDescription`, or `importantForAccessibility="noHideDescendants"` on the children.

## 5. Output of an audit
Per screen: issue, WCAG-style severity (blocker for core flow / major / minor), where (file:line or view id), user impact ("TalkBack reads 'unlabelled button'"), fix, and verification steps. Summarize by screen and by issue type, list what was tested and what was not, and give the top fixes to do first (core flows: onboarding, purchase, permissions, main feature).

## 6. Store and policy notes
Play's pre-launch report includes accessibility checks and warnings; review it before release. Accessibility *services* (apps that provide accessibility features) are a separate, restricted policy area (see android-permissions skill).
