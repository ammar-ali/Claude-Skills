---
name: code-review
description: Review Android/Kotlin (and general) code changes for correctness, lifecycle and threading bugs, resource leaks, security and privacy problems, architecture violations, test gaps and maintainability. Use when asked to review a diff, PR, file or module, or to self-check a change before commit. Reports findings with evidence; changes code only when asked.
---

# Code review checklist (Android-focused)

## 1. How to review
1. Read the **intent** first (task, commit message, issue). A correct implementation of the wrong thing is still wrong.
2. Read the **diff** and the surrounding code (callers, tests, the whole function), not only changed lines.
3. Build a short model: what changed, what could break, who calls it.
4. Findings must be **concrete**: file:line, what goes wrong, a scenario (inputs/state -> wrong result), and a suggested fix. Separate: **must fix** (bugs, security, data loss), **should fix** (maintainability, tests), **nit** (style). Do not pad with opinions; do not invent problems; say "not verified" when you did not run it.
5. Run what you can: build, unit tests, lint; state results honestly.

## 2. Correctness
Off-by-one and boundary values; null/empty/zero; integer overflow (sizes in bytes, counts, money in floats); time zones, DST, clock changes, locale-specific formatting/parsing; sorting stability; equality (`==` vs `===`, data class mutation); mutable shared collections; default parameter pitfalls; wrong operator precedence; inverted conditions; missing `else`/`when` branches; swallowed exceptions; `runCatching` catching `CancellationException`; silent fallbacks that hide failures.

## 3. Android lifecycle and UI
Views/binding used after `onDestroyView`; Activity/Fragment/Context captured by long-lived objects (leaks); coroutines launched in the wrong scope (`GlobalScope`, Activity scope for work that must survive); flows collected without `repeatOnLifecycle`; one-shot events stored as state (replay after rotation); state lost on rotation/process death; dialogs/fragment transactions after `onSaveInstanceState`; broadcast receivers/listeners not unregistered; `ViewHolder` doing I/O or leaking click listeners; `notifyDataSetChanged` on big lists instead of `DiffUtil`; heavy work in `onCreate`/`onBindViewHolder`; wrong thread for UI; configChanges hacks; missing back handling; touch targets and accessibility labels.

## 4. Threading and performance
I/O or heavy CPU on the main thread; blocking calls (`runBlocking`, `Thread.sleep`, `SharedPreferences.commit()` on main); unbounded loops/retries; N+1 queries; loading whole files/bitmaps into memory (OOM); repeated allocations in hot paths; unnecessary wake-ups (alarms, services); missing cancellation; unbatched database writes; non-debounced search; large Bundles (`TransactionTooLargeException`). Do not demand micro-optimizations without evidence.

## 5. Security and privacy
Secrets/keys in code or logs (a secret API key must never ship); logging personal data, tokens or URLs; cleartext HTTP; trusting user/Intent input (validate, avoid exported components without permission, `PendingIntent` mutability flags, implicit intents carrying data); WebView JS bridges and file access; SQL built by string concatenation; insecure storage of tokens (use encrypted storage/Keystore); disabled certificate validation; permissions broader than needed; data sent to third parties not disclosed in the privacy policy; analytics events with personal data (see analytics-events skill).

## 6. Architecture and design (see android-architecture skill)
Logic in UI classes; ViewModel holding Context/Views; repository leaking DTOs/entities; singletons with hidden state; duplicated rules; god classes; wrong layer for a dependency; new global state; pass-through abstractions; public API wider than needed; naming that lies.

## 7. Tests
New logic has unit tests for normal, boundary and error cases; bug fixes have a regression test; tests assert behaviour (can fail), are deterministic (no real clock/network), and avoid over-mocking (see unit-tests skill). Note what is untestable as written and why.

## 8. Resources, build and release impact
Strings in resources (and translated or with a fallback); plurals/placeholders correct; no hard-coded colors/dimensions that break dark mode or RTL; manifest changes (new permissions, exported components, services) are intentional and declared in policy docs; dependency additions justified (size, license, maintenance); R8 keep rules for new reflection; no debug code or test endpoints in release paths; version/DB migration present when schemas change (Room migration tested); backward compatibility with older app data.

## 9. Output format
```
Summary: <1-3 lines: verdict + biggest risks>
Must fix
1. path/File.kt:123 - <problem>. Scenario: <steps -> wrong result>. Fix: <suggestion>.
Should fix
...
Nits
...
Verified: <build/tests run and results>   Not verified: <what you could not check>
```
If nothing is wrong, say so plainly and list what you checked. Do not edit files unless asked to apply fixes; when applying, change only what the finding requires and re-run tests.
