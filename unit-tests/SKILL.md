---
name: unit-tests
description: Write, review, fix or run unit tests for any codebase (examples for Android/Kotlin with JUnit, plus notes for JS/TS and Python). Use when asked to add tests, test a function or class, raise coverage on logic that matters, fix a flaky or failing test, or decide what is worth testing. Teaches what to test, how to structure tests, how to make code testable, and how to verify the tests really test something.
---

# Unit tests: general rules

## 1. What deserves a unit test
Test **logic that can be wrong and costs something when it is**: calculations, parsing and formatting, state machines and rules (who sees what, when something is allowed), data mapping/merging, limits and bucketing, input validation, retry/backoff, date and time rules, money. Pure functions first (input -> output, no setup).
Do not unit-test: framework or library behaviour, getters/setters, trivial delegation, layouts and styling, generated code. Test those through an integration/UI test only when a bug there is costly.
If the question is "does it work on a device or with a real network or store", a unit test cannot answer it; say so and propose an instrumented/integration check instead of faking confidence.

## 2. Structure
- One behaviour per test. Name says the behaviour and the case, in plain words: `anExpiredCouponIsRejected`, `empty_input_returns_no_items`. A failing name should tell what broke.
- Arrange / Act / Assert, visibly separated. One reason to fail.
- Cover: the normal case, each boundary (0, 1, max, max+1, empty, null/missing, negative), each branch of the rule, each documented error, and the bug that was just fixed (regression test written first, seen failing, then fixed).
- Table-style loops over cases are fine when each case reports its own input in the failure message.
- No logic (if/for) in the assertion path that can hide a failure; no assertions inside `try` that swallow them.
- Assert on outcomes the caller sees (return values, resulting state, emitted events), not on private fields or call order, unless the order is the requirement. Do not copy the implementation into the test (it then always passes).

## 3. Isolation and determinism
- Tests never depend on each other, on order, on the network, the real clock, the time zone, the locale, randomness, files outside a temp dir, or a shared mutable singleton. Inject them: pass a clock/`now`, a random seed, a repository, a settings object; reset singletons in setup/teardown.
- Time: pass the time in or use a fake clock; never `sleep`. Async: use the framework's test dispatcher/scheduler (coroutines `runTest`, JS fake timers, `pytest-asyncio`) and wait for conditions, not durations.
- Flaky test = bug. Find the shared state or the real clock; do not add retries or sleeps.
- Fakes beat mocks: a small in-memory fake of an interface keeps tests readable. Mock only the boundary you do not own (network, store SDK, system services); never mock the class under test; do not verify every call.

## 4. Make code testable (small refactors that pay off)
Move decisions out of UI/framework classes into plain functions or small classes that take plain inputs and return plain outputs (`fun merge(common, params)`, `fun choosePlan(offered)`), then test those. Keep Android/OS types (`Context`, `Activity`, `View`) at the edges. Constructor-inject dependencies with defaults. Prefer `internal`/package-visible helpers over widening public API; test through the helper.

## 5. Running and speed
- Unit tests run on the dev machine/JVM, in seconds, with one command; keep them that way. Slow or device-bound tests belong in a separate instrumented/integration suite.
- Android: local tests in `src/test`, run `./gradlew :app:testDebugUnitTest` (one class: `--tests "pkg.ClassName"`, one test: `--tests "pkg.ClassName.method"`). Dependencies: `testImplementation("junit:junit:4.13.2")`; Robolectric only when real Android classes are needed (it is slower; prefer plain JVM tests); `android.jar` stubs such as `org.json` return defaults in unit tests, so add the real `org.json` test dependency if you parse JSON. `kotlinx-coroutines-test` for suspend code. Use `-q`/`--info` to see failures; reports are in `app/build/reports/tests/`.
- JS/TS: Jest/Vitest (`npx vitest run path`), fake timers, no real network (msw or injected client). Python: pytest (`pytest path::test_name -x`), fixtures for setup, `tmp_path` for files, `freezegun`/an injected clock.
- Use the project's existing framework and style; do not introduce a second one.

## 6. Task: add tests for existing code
1. Read the code and existing tests (find the test folder and a similar test to copy style from).
2. List the behaviours and edge cases as test names first; confirm they matter (section 1).
3. Write the tests; run them; every new test must pass.
4. **Prove they can fail**: temporarily break the code (flip a condition, change a constant) and confirm the relevant test goes red, then restore. A test that cannot fail is worthless.
5. Report: what is covered, what is deliberately not, anything the tests revealed as a bug (do not silently "fix" the test to match a bug).

## 7. Task: fix a failing or flaky test
Run it alone and with the whole suite (order dependence shows up only in the suite). Decide whether the code or the test is wrong by reading the intended behaviour, not by making the assertion match the output. For flakiness look for shared state, real time, random, concurrency, unsorted collections/maps, environment (locale, time zone, file system). Never fix by `@Ignore`, sleeps, loosened assertions or retries without telling the owner and writing down why.

## 8. Task: review tests
Check: tests that cannot fail (no assertion, assertion on a mock that was just set up, asserting the same expression both sides); duplicated implementation in expected values; over-mocking; order or time dependence; missing boundaries and error paths; names that do not say the behaviour; huge setup that hides the point; tests that need the network or a device. Report with file:line, ranked by how likely a real bug slips through.

## 9. Test data and secrets
Use small invented data. No real personal data, tokens, keys or production URLs in tests. Keep fixtures next to the tests, minimal, and readable.

## 10. Reporting
Say exactly what you ran and what happened: "ran N tests, N passed" or the failures with output. If tests were not run (no JDK, slow device suite), say that instead of implying they passed.
