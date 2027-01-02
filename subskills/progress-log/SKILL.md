---
name: progress-log
description: Keep a dated PROGRESS.md in an app repo, appended after every piece of work, so any later session can continue without re-asking. Use at the end of every task in a project that has (or should have) a PROGRESS.md, and when asked to "update progress", "write what we did", or to resume a project.
---

# Progress log

**Rule:** after each piece of work, append one dated entry to the repo's `PROGRESS.md` (create it if missing). Do it unasked. Commit it with the work.

## Entry format (append at the end, never rewrite history)
```
- YYYY-MM-DD (branch): TITLE. What changed and why (files or areas, not a diff). Decisions the owner made (quote the choice). Checks run and results (build, unit tests, emulator, lint) with the honest outcome. NOT verified: what was not tested. Next steps or open questions.
```
Keep it plain, specific and short: facts a stranger needs next month. Use absolute dates (convert "today", "tomorrow"). Name branches, commit ids and file paths. No secrets, keys, personal data, or full ids (mask them).

## At the start of a session on an existing project
Read the last ~10 entries and the top "current state / next steps" section if there is one before changing anything; trust code over the log if they disagree, and say so.

## Keep the top of the file useful
Maintain a short "Current state" block (branch per release line, what is live, what is pending upload, open decisions). Update it, do not just append below it.

## Common mistakes
Writing marketing text; claiming "verified" for untested things; leaving out owner decisions; logging secrets; forgetting entries after small fixes; rewriting old entries.
