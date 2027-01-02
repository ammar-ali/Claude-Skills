---
name: remote-config-flags
description: Add a Firebase Remote Config flag or number to an Android app safely: default value in code, clamping, a pure testable function, fetch interval, no crash when missing, analytics, and the exact console steps for the owner. Use when asked for a kill switch, an A/B value, a pacing number, "control it from remote config".
---

# Remote Config flags

1. **Define:** key (snake_case, stable), type (Boolean, Long, String), default, allowed range, who changes it and when, and what the app does when the value is missing or garbage (default and a safe fallback).
2. **Code:** keep all keys in one small object with `KEY_*` constants and `defaults()`; merge `defaults()` into the existing `setDefaultsAsync` call (do not call it twice, the second replaces the first); read with `runCatching { ... }.getOrDefault(default)`; **clamp** numbers in a pure function (`clean(raw)`) with unit tests (below range, above range, default). Fetch with `fetchAndActivate` at app start in the background; production min fetch interval 3600 s, 0 only for debuggable builds. A new value applies on the next launch (activate happens after fetch), say so.
3. **Behaviour:** a kill switch defaults to the safe-for-users state the owner chose (say which); never block the UI waiting for a fetch; never crash on a missing key.
4. **Telemetry:** if the value changes behaviour, log it as a user property or an event parameter so results can be split by value (no personal data).
5. **Tests:** unit tests for clamping and the decision function; run the app once on the emulator and confirm no `FirebaseRemoteConfig` error beyond "key not found yet".
6. **Owner steps (write them out, do not do them):** Firebase console, Remote Config, add parameter `<key>` (type, default value exactly as in code), optional conditions (percentage, country, version), Publish changes; Remote Config API must be enabled for the project; expected delay up to an hour; how to roll back (set the old value or delete the parameter).
7. Document the key in the project's catalogue (analytics or config doc) and append a PROGRESS entry.

Common mistakes: second `setDefaultsAsync` wiping earlier defaults; no clamping; default that turns a feature on for everyone unintentionally; assuming instant effect; forgetting to publish in the console.
