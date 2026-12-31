---
name: git-branching
description: Branching, versioning and merging workflow for app releases with git: release branches per release line, fixes made on the live release first then merged forward, feature branches, hotfixes, merge direction, tags, and recovering from mistakes. Use when asked how to branch, where to commit a fix or feature, how to merge releases forward, create a release branch, or clean up git history safely. Never rewrites shared history or pushes without being asked.
---

# Git branching for app releases

**Safety rules:** do not push, force-push, delete remote branches, rewrite history of shared branches, or run destructive commands (`reset --hard`, `clean -fd`, `branch -D`) unless the owner asked; look at `git status` and `git log` first; commit only when asked; never commit secrets or build outputs.

## 1. The model: release lines
- `main`/`master`: the line that always contains everything that has shipped, plus fixes merged forward.
- `release/X.Y`: one branch per release line, created from the previous line when that line's scope is decided. The app's hand-written version base (major.minor) matches the branch (see dynamic-app-version).
- Only the **newest release line** takes new features. Older lines accept **fixes only**, and only those needed by builds still in review or live.
- `feature/<name>`: short-lived branches for a feature, from the line it will ship in; merged into that line when done; deleted after.
- `hotfix` = a fix branch/commit on the **live line**, shipped as a new build from that line.

## 2. Where does a change go?
1. Is it a **fix needed by the live (or in-review) release**? Commit it on that release branch first, ship from there, then **merge that branch forward** into every newer line and into main.
2. Is it a **new feature**? Commit on the newest release line (or a feature branch off it). Never on an older frozen line.
3. Is it an **experiment/spike**? A feature branch; do not merge unless adopted.
4. Unsure which line is live? Ask the owner (the store's live version name tells you the line).

Merge direction is always **older -> newer** (`release/1.0` into `release/2.0` into `main`), never newer into older, so fixes propagate and features do not leak backwards. Merge regularly (after each fix) to keep conflicts small.

## 3. Everyday commands
```bash
git status -sb && git log --oneline -10          # where am I, what changed
git switch release/2.0                           # work on the right line
git switch -c feature/dark-mode release/2.0      # feature from the line
git add -p                                       # stage deliberately
git commit -m "Fix crash when opening Settings"  # only when asked
git switch release/3.0 && git merge release/2.0  # merge a fix forward
git tag -a v2.0.412 -m "2.0 live build"          # tag what shipped (code or name)
```
Merge vs rebase: **merge** shared/release branches (keeps history and commit counts growing, which dynamic versionCodes rely on); rebase only your own unpushed feature branch to tidy it. Avoid squash-merging into release lines if versionCode is the commit count (it lowers the count and can break monotonic codes).

## 4. Commit hygiene
- One logical change per commit; message in the imperative, says what and why ("Fix purchase retry when plans load late"); reference the issue if the project does.
- Do not mix refactors with behaviour changes; do not commit generated files, `local.properties`, keystores, `google-services.json` if the project ignores it, or secrets. Check `git diff --staged` before committing.
- Follow the project's attribution rules for commit messages exactly (some projects forbid tool attribution lines, others require them).

## 5. Creating a new release line
1. Confirm with the owner that the previous line's scope is final.
2. `git switch release/<prev> && git switch -c release/<new>`; bump the version base constant; commit.
3. From now on features go to the new line; fixes for the old live line still go to the old branch and are merged forward.
4. Record the decision (a line in the progress/readme file).

## 6. Recovering from mistakes (safe first)
- Committed on the wrong branch (not pushed): `git switch <right-branch>`, `git cherry-pick <sha>`, then remove from the wrong one with `git reset --keep HEAD~1` only after confirming with the owner.
- Need to undo a pushed commit: `git revert <sha>` (a new commit), never rewrite shared history.
- Lost work: `git reflog` finds previous HEAD positions; branches/commits are rarely truly gone.
- Merge conflict: read both sides, keep intent of both, run build and tests, then commit the merge; abort with `git merge --abort` if unsure.
- Accidentally committed a secret: tell the owner immediately; **rotate the secret**; removing it from history is a separate, coordinated step.

## 7. Task: decide where to commit
State the branch you will use and why (live fix vs feature), show the current branch and status, and say what must be merged forward afterwards. Do the merge only when asked.

## 8. Task: audit a repo's branches
List branches with last commit date, ahead/behind versus the live line and main, unmerged fixes (commits on older lines not contained in newer ones: `git log newer..older`), stale feature branches, tags missing for shipped versions, and a suggested cleanup that the owner approves first.
