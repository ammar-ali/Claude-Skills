---
name: android-emulator-testing
description: Run, drive and capture Android apps on emulators and devices with adb: choosing and starting the emulator, building and installing, granting permissions, driving the UI (taps, text, uiautomator), taking screenshots and screen recordings, testing locales/themes/sizes, reading logcat, and cleaning up. Use when asked to test on an emulator, reproduce a bug, capture screenshots or a demo video, or verify a change in the running app.
---

# Android emulator and device testing with adb

## 1. Housekeeping rules
- Know which devices are running (`adb devices`) and **only touch the one you intend to** (`adb -s <serial> ...`); never act on a device or emulator you did not start unless asked, and never kill one you did not start.
- Start emulators you need, use the port the owner prefers (`emulator -avd <name> -port <even number>`; serial = `emulator-<port>`), and **close what you started** when done (`adb -s <serial> emu kill`). Verify with `adb devices` afterwards (it can still list a dying emulator for a moment).
- Paths: `adb` is in `$ANDROID_HOME/platform-tools` (macOS default `~/Library/Android/sdk/platform-tools`), `emulator` in `.../emulator`. Add both to `PATH` in the command if `adb` is not found. In zsh, do not store `adb -s x` in a variable and call it; use a function or full commands.
- Do not use real accounts, real personal data or real purchases on test devices unless the owner says so.

## 2. Start and prepare
```bash
emulator -list-avds
emulator -avd <name> -port 5558 -no-snapshot-save &        # background; wait for boot:
adb -s emulator-5558 wait-for-device
until [ "$(adb -s emulator-5558 shell getprop sys.boot_completed | tr -d '\r')" = 1 ]; do sleep 3; done
```
- Use a phone image for phone tests, a tablet or TV image for those form factors (TV: D-pad navigation, no touch); pick the API level you need (test the minimum, a middle, and the latest).
- Animations off for scripted tests: `settings put global window_animation_scale 0` (same for `transition_animation_scale`, `animator_duration_scale`); turn back on for screen recordings that should look normal.
- Network: check `adb shell ping -c1 8.8.8.8`; if Wi-Fi is off use `svc wifi enable` and `svc data enable`; a VPN app can change connectivity.

## 3. Build and install
`./gradlew :app:assembleDebug` (use the JDK the project requires; set `JAVA_HOME` for that one command), then `adb -s <serial> install -r app/build/outputs/apk/debug/*.apk`. For a release smoke test install the release build (R8 breaks things debug does not). Launch: `adb shell am start -n <package>/<Activity>`. Reset to first run: `adb shell pm clear <package>` (also resets runtime permissions granted through the app flow; system-level grants such as a VPN consent may remain: `cmd appops set --user 0 <package> ACTIVATE_VPN default`).
Permissions: `adb shell pm grant <package> android.permission.POST_NOTIFICATIONS`, `pm revoke ...`; special access via `appops set` (e.g. `MANAGE_EXTERNAL_STORAGE allow`) or open the settings screen.

## 4. Driving the UI
- Look first: take a screenshot (`adb exec-out screencap -p > file.png`) and read it, or dump the hierarchy (`adb shell uiautomator dump /sdcard/u.xml` then `cat`) to find elements by text and bounds (`text="..."`, `bounds="[l,t][r,b]"`); tap the centre: `adb shell input tap x y`. Coordinates are in device pixels, not the reduced size of a displayed screenshot (scale up if the viewer shrank it).
- Other input: `input swipe x1 y1 x2 y2 ms`, `input text 'hello'` (spaces as `%s`), `input keyevent KEYCODE_BACK|HOME|ENTER|DPAD_CENTER`. System dialogs (permission, VPN consent) may not appear in uiautomator dumps: tap by coordinates from a screenshot.
- Intents: open deep links and system screens directly: `am start -a android.intent.action.VIEW -d <url>`, `am start -a android.settings.SETTINGS`, `cmd statusbar expand-notifications`.
- Prefer waiting for a condition (element appears) over fixed sleeps; if a screen has a continuous animation that blocks uiautomator, turn animation scales to 0 or navigate by position.
- Locale / theme / size: `cmd uimode night yes|no`, `settings put system font_scale 1.3`, `wm size 1080x1920`/`wm density 420` (reset with `wm size reset`), `cmd locale set-app-locales <package> --locales de` (Android 13+), or the app's own language picker.
- Clean status bar for screenshots: `settings put global sysui_demo_allowed 1` then `am broadcast -a com.android.systemui.demo -e command enter`, `-e command clock -e hhmm 0941`, `-e command battery -e level 100 -e plugged false`, `-e command network -e wifi show -e level 4`, `-e command notifications -e visible false`; exit with `-e command exit`.

## 5. Capturing
- Screenshot: `adb exec-out screencap -p > shot.png`.
- Screen recording: `adb shell screenrecord --size 720x1606 --bit-rate 6000000 --time-limit 120 /sdcard/v.mp4` (max 180 s per file; stop early with `pkill -2 screenrecord`; then `adb pull /sdcard/v.mp4`). Recorded time can start a second or so after you start the command; align captions by checking frames (`ffmpeg -vf fps=1/4,tile=...` contact sheet).
- Review what you captured before handing it over: look at frames for personal data (accounts, emails in notifications, device names in settings lists), wrong states, test leftovers.
- Seed believable demo data with invented names only (no real data) for store screenshots.

## 6. Reading logs and state
`adb logcat -d -s <TAG>`, `adb logcat --pid=$(adb shell pidof <package>)`; clear with `adb logcat -c`; crash: `adb logcat -b crash -d`; app data for debug builds: `adb shell run-as <package> cat shared_prefs/x.xml`; connectivity: `adb shell dumpsys connectivity`; package info: `dumpsys package <package>`; permission/appops: `cmd appops get <package>`; ANR/traces in `/data/anr` (not readable on non-root, use bugreport).

## 7. What emulators can and cannot tell you
Good for: logic, layouts, navigation, permissions flows, locales, sizes, regression checks. Not reliable for: battery, thermals, real network quality, Play Billing and many Google-account features (use a device with Play and license testers), camera/sensors/biometrics fidelity, OEM-specific behaviour, performance numbers. Say what you did **not** verify instead of implying device-level confidence. Security software on the host Mac can break TLS inside the emulator (certificate errors): test encrypted network features on a real device.

## 8. Task: verify a change
Build, install, `pm clear` if first-run matters, perform the user path with screenshots at each step, test one error/empty state, rotation, dark mode and one non-English or RTL language if text changed, read logcat for exceptions, then report: what was checked, what was seen (with the screenshots), what was not checked, and close the emulator you started.

## 9. Task: reproduce a bug
Get exact steps, version, device/OS, locale, account/data state; reproduce on the closest emulator; capture logcat with the failure; reduce to minimal steps; write a failing unit test if the cause is in logic; report the cause with evidence.
