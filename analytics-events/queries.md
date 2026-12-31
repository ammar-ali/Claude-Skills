# Query recipes (generic)

## Firebase Analytics export in BigQuery
Daily tables `events_YYYYMMDD` (today appears the next day; streaming is off unless enabled). Replace `PROJECT`, `DATASET`.
Read a property: `(SELECT value.string_value FROM UNNEST(event_params) WHERE key="reason")`; numbers: `value.int_value` / `value.double_value`; if the type varies: `COALESCE(CAST(value.int_value AS STRING), value.string_value)`. User properties: `user_properties`. Other columns: `app_info.version`, `device.category`, `device.mobile_model_name`, `device.operating_system_version`, `geo.country`, `user_pseudo_id`, `event_date`.
Run: `bq query --project_id=PROJECT --use_legacy_sql=false --format=pretty '...'`

Event volume and users, first/last seen:
```sql
SELECT event_name, COUNT(*) n, COUNT(DISTINCT user_pseudo_id) users, MIN(event_date) first_day, MAX(event_date) last_day
FROM `PROJECT.DATASET.events_*` GROUP BY 1 ORDER BY n DESC
```
Properties an event carries:
```sql
SELECT ep.key, COUNT(*) n, ANY_VALUE(COALESCE(ep.value.string_value, CAST(ep.value.int_value AS STRING))) sample
FROM `PROJECT.DATASET.events_*`, UNNEST(event_params) ep WHERE event_name="EVENT" GROUP BY 1 ORDER BY 2 DESC
```
Daily funnel exits:
```sql
SELECT event_date, COUNTIF(event_name="x_started") started, COUNTIF(event_name="x_completed") completed,
  COUNTIF(event_name="x_failed") failed, COUNTIF(event_name="x_cancelled") cancelled
FROM `PROJECT.DATASET.events_*` GROUP BY 1 ORDER BY 1
```
Failures by reason and version, with distinct users:
```sql
SELECT (SELECT value.string_value FROM UNNEST(event_params) WHERE key="reason") reason, app_info.version ver,
  COUNT(*) n, COUNT(DISTINCT user_pseudo_id) users
FROM `PROJECT.DATASET.events_*` WHERE event_name="x_failed" GROUP BY 1,2 ORDER BY n DESC
```
Exclude debug traffic: add `AND (SELECT value.string_value FROM UNNEST(event_params) WHERE key="build_type") != "debug"`.
Retention: first day per user = MIN(event_date) over `first_open`; join to later days having any event; report D1/D7/D30 and the data window.

## Mixpanel
Use Insights (events per user), Funnels (ordered steps, conversion window), Retention and Flows in the UI, or the Query/Export API when scripted. Break down by the common properties; filter out `build_type = debug`. Check Lexicon for property types: a number sent as a string cannot be summed.

## Rules for any tool
Filter debug and internal traffic; show events and distinct users; state the window; compare versions; note properties that did not exist on old builds.
