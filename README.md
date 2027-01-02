# Claude Skills

Generic, reusable Claude Code skills for Android app work: design pipeline, store listing, release checklist, policy audit, privacy policy, analytics, crash triage, localization, testing and more.

Install: copy any skill folder into `~/.claude/skills/` (each folder holds one `SKILL.md`).

## Layout
- `new-android-project/` is the master skill: the step-by-step order for a brand-new Android app and which sub-skill to use at each step.
- `subskills/` holds the individual skills the master skill points to (architecture, design pipeline, release, policy, analytics and so on).

Install the master skill and the sub-skills by copying their folders into `~/.claude/skills/` (copy the folders inside `subskills/`, not `subskills/` itself).
