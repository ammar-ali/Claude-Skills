---
name: anr-triage
description: Analyse an Android ANR (Application Not Responding) report or thread dump, find what the main thread was doing, decide whether it is app code, an SDK, or a slow/overloaded device, and make the smallest safe fix. Use when the user pastes an ANR trace, asks why the app freezes, or after a Play Console ANR-rate warning.
---

# ANR triage

An ANR is the main thread unable to serve input or a broadcast in time (input 5 s, broadcast 10 s foreground, service 20 s). One thread-dump sample is a clue, not proof: say how confident you are.

## 1. Read the dump
1. Find the **"main" thread** and its state first: `Blocked` (waiting on a lock; find who holds it), `Waiting`/`Timed Waiting` (sleeping or waiting on a future/binder: a sync call on main), `Native` (inside a syscall, often GC/IO/binder), `Runnable` (busy or just caught running). Note the top 5 frames and the first frame from the app's own package.
2. Check other threads: who holds the lock the main thread waits for; a binder call to another process (Play services, system server); GC threads (`HeapTaskDaemon`) or file IO under load.
3. Note device facts: Android version, low-end or TV box (vendor GPU libs), time of day, cold start vs foreground (ANR during `ContentProvider` install or `Application.onCreate` is a start-up ANR).

## 2. Classify
| Pattern | Usual cause | Fix direction |
|---|---|---|
| Main in app code (db, file, network, `Thread.sleep`, `runBlocking`, `commit()`) | App work on main | Move off main, async, timeouts |
| Main `Blocked` on a lock held by a background thread | Lock contention | Shorten critical section, different lock |
| Main waiting on Play services / binder (`BaseGmsClient`, `getContentProvider`) | Slow system process | Avoid sync calls at start-up, defer SDK calls, move to background |
| Main in `Application.onCreate` / SDK init providers (Firebase, ML Kit, ads) | Heavy cold start | Defer non-critical init (post-start background), lazy init, Baseline Profile |
| Main `Runnable` in framework drawing/layout code, no app frame | Too many views (non-recycled long lists, many progress bars), overloaded device | Bound the view count, recycle, simplify layouts |
| Main `Native` waiting on ART lock/GC in provider install | Memory-starved low-end phone | Little app-level fix; reduce memory and start-up work, watch rates |
| BroadcastReceiver / Service start | Work in `onReceive`/`onStartCommand` | `goAsync`, WorkManager, foreground service on time |

## 3. Fix (smallest change that removes the main-thread work)
Defer, don't delete: schedule non-critical start-up work on a background executor a couple of seconds after start; keep what the first screen needs. Keep behaviour the same and note trade-offs (for example analytics properties arriving 2 s later). Add a unit test for any new pure logic. Compile, run on the emulator (0 FATAL, work still registers), and write a PROGRESS entry with cause, change, checks and a **"NOT proven"** line: ANRs cannot be reproduced reliably here.

## 4. Report
Cause (with confidence), evidence (frames quoted briefly), what changed, what could not be fixed in app code (say so, do not invent a fix), what to watch in Play Console (ANR rate per device, Android version, screen, cluster), next ideas ranked by lever: Baseline Profile, defer SDK init, lazy ML Kit, view-count limits.

## Common mistakes
Blaming the last app frame when the main thread is merely `Runnable`; "fixing" with larger timeouts; moving work to a background thread but still joining it on main; claiming a fix is proven; changing visible behaviour without telling the owner.
