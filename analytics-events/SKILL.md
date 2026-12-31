---
name: analytics-events
description: General rules for designing, adding, reviewing, documenting and analyzing product analytics events and their properties, for any app or project and any tool (Mixpanel, Firebase Analytics, Amplitude, PostHog, custom). Use when asked to add or change an analytics event or property, audit tracking, write or update an event catalogue, or answer a question from event data (funnels, failures, retention).
---

# Analytics events: tool-independent rules

These rules do not depend on a repo, product or vendor. Before applying them, read the project's own tracking code and event catalogue (if any) and follow its existing names; only fill gaps with the rules below. Terms: **event** = something that happened; **property** (Firebase: parameter) = detail on one event; **user property** = detail about the person/device that sticks to later events; **super property** (Mixpanel) = a property auto-attached to every event, same as the "common properties" below.

## 1. Start from the question
An event exists to answer a question (Did they finish setup? Where does the funnel drop? Why did it fail?). Write the question first. If an existing event or property already answers it, extend that instead of adding a new one. Do not track "everything just in case".

## 2. Naming
- One style everywhere, lower snake_case (`checkout_completed`), `object_action` with the action in past tense or a clear state (`report_saved`, `permission_denied`). Check the vendor's name limits and reserved names (Firebase: 40 chars, reserved `firebase_`/`ga_`/`google_` prefixes, automatic events such as `screen_view`, `first_open`; Mixpanel names are case sensitive and `$`-prefixed ones are reserved).
- Same thing, same name on every platform and every app. Never rename a live event: add the new one, keep the old until reports are migrated, record it in the catalogue.
- Property names: lower snake_case, same meaning = same name everywhere (`source`, `reason`, `result`, `plan`, `duration_ms`, `count`). Units go in the name: `_ms`, `_s`, `_mb`, `_pct`, `_micros`.
- Booleans are real booleans; numbers are numbers (not strings) so they can be summed and averaged.

## 3. Properties
- Low-cardinality strings from a fixed, documented set (an enum). Never free text, never raw IDs, never an unbounded value (URLs, file names, search text, stack traces). If the set can grow, bucket it (`under_1mb`, `1_to_10mb`).
- Respect vendor limits (Firebase: 25 properties per event, values up to 100 characters, 25 user properties, 500 event names; Mixpanel and others have their own); budget them, and spend them on properties that answer a question.
- Null/unknown values are omitted, not sent as the string "null" or "unknown" unless "unknown" is a real category.
- Counts and sizes: send the number; where exactness could identify a person, send a bucket.

## 4. Common (super) properties: add once, centrally
Attach these in ONE place in the code (the logging wrapper, a Mixpanel `registerSuperProperties`, a Firebase wrapper that merges maps), never at each call site:
`app_version`/`release_line`, `build_type` (debug|release: filter debug out of reports), `platform`/`device_class`, `is_paying`/plan, `screen` (where the person was), `network` (wifi|cellular|offline|other), `session_s` (seconds since the session started), `days_since_install`, `session_count`, `language`. An event's own value wins over a common one. Add more only if a question needs them.

## 5. User properties (who the person is)
Slowly changing facts: plan, tier, install source (store|sideload), device class, RAM class, OEM, language, permission state, feature flags/experiment group. Set them at start and whenever they change, not on every event. Registered/defined in the tool (see section 11).

## 6. Funnels and state machines
Every "started" event needs its exits: `x_started` -> `x_completed` | `x_cancelled` | `x_failed` (+ `x_pending` if it can wait). Include `attempt` (1 for the first try in the same visit) and `duration_ms` on the exit events so drop-off and slowness can both be measured. Typical funnel names: `onboarding_step`, `permission_requested/granted/denied`, `paywall_viewed -> plan_selected -> purchase_started -> purchase_completed|cancelled|failed|pending`, `restore_*`, `subscription_status_changed`.

## 7. Money events
`purchase_completed` must carry the price in whole currency units (`value`) with a `currency` code, plus the plan/product id and `price_micros` if the store gives it; only completed purchases get `value` (never started/cancelled/failed). Firebase/Google Ads revenue reports need the standard `value` + `currency` names; Mixpanel revenue needs the amount in a numeric property. Say which price (store price before tax/fees) in the catalogue.

## 8. Failures and errors
Failure events carry `reason` (a fixed token set, e.g. `no_package`, `network`, `store_<code>`, `not_configured`, `exception`), an optional numeric/short `error_code`, and optionally a short `error` text (<= 80 chars, no personal data). For errors the app survives, use one generic `app_error` event (`feature`, `stage`, `error_type`) with rate limiting (e.g. once per feature+stage per 10 minutes) so one broken loop cannot flood the data. Report the same to the crash tool as a non-fatal when one is used.

## 9. Privacy (non-negotiable)
Never send: names, emails, phone numbers, addresses, precise location, advertising IDs, user-typed text, contents of messages/files, URLs or domains the person visited, installed-app names, health or other sensitive-category data. Check the product's privacy policy and the store's data-safety form match what the events contain. Do not add analytics before required consent where the law or the platform demands it. Prefer an allowlist in code (a list of permitted events and properties that rejects everything else in debug builds).

## 10. Adding an event: the checklist
1. State the question the event answers.
2. Search the code and catalogue for an existing event/property that does.
3. Choose name, properties (types, allowed values, units) and the single place in code where the thing really happens (avoid UI callbacks that can fire twice on rotation/re-render; guard duplicates).
4. Check limits, privacy, and that common properties come from the central place.
5. Implement through the project's logging wrapper (never call the vendor SDK ad hoc).
6. Add a unit test for the allowlist/merge/bucketing logic where the project has one.
7. Update the event catalogue in the same change (section 12).
8. Verify live in a debug build with the tool's debug view (Firebase DebugView, Mixpanel Live View) or logged output, then report exactly what was seen. Never claim "it arrives in the tool" without having seen it.
9. Tell the owner what has to be registered or enabled in the tool's console (section 11).

## 11. Registering in the tool
- **Firebase:** custom properties only show in standard reports after they are registered as custom dimensions (event-scoped strings, user-scoped properties) or custom metrics (numbers such as `*_ms`), and only from the day they are registered. BigQuery export contains everything regardless. Mark key events (e.g. purchase) as key events.
- **Mixpanel:** events and properties appear automatically; set display names/descriptions in Lexicon, hide or drop junk, and mark user profile properties. Check data volume/plan limits.
- **Others:** do the equivalent (schema, taxonomy, governance step).
The agent usually cannot do this from code; list the exact names for the owner to register.

## 12. The event catalogue (documentation)
Keep one file in the repo (e.g. `ANALYTICS.md`) that mirrors the code: tables for common properties, user properties, each event with its properties and allowed values, funnels, a "how to read a failure" section, the registration list, and dated change notes. Update it in the same commit as the code. Never document an event that is not in the code, and never leave a code event undocumented.

## 13. Reviewing / auditing tracking
Check: naming drift and duplicates; events that bypass the central wrapper (no common properties); free text, IDs or personal data; unbounded or high-cardinality values; numbers sent as strings; funnel starts without exits; double firing; properties not registered; catalogue vs code mismatch; debug traffic not filterable; limits exceeded. Report findings with file and line, ranked by risk; change code only when asked.

## 14. Analyzing event data
- State the question, the time window and the filter first (exclude debug builds and known test devices/internal users).
- Always show both **events and distinct users**: a few devices repeating the same failure look like a big problem when they are not.
- Funnels: count distinct users per step in order within a window; report step-to-step conversion and the biggest drop.
- Failures: group by `reason` x app version x platform/OS x country x device class; look at which version introduced it and whether older versions lack the property (missing property = old build, not "no problem").
- Retention: first-seen day per user, then share active on D1/D7/D30; note the data window (exports usually start when they were switched on).
- Revenue: only completed purchases; note currency mixing.
- Say what the data cannot tell (missing properties, sampling, delayed exports) and do not guess who individual users are. Do not put personal details into queries or requests to outside services.
- Query recipes by tool are in `queries.md` in this folder.
