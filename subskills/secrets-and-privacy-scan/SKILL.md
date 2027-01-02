---
name: secrets-and-privacy-scan
description: Scan a repo or folder before commit, push or publishing for secrets (API keys, tokens, keystores, passwords, ad and analytics ids) and personal or private details (emails, names, phone numbers, device ids, internal URLs). Use before any commit, push, GitHub publish, sharing of skills or docs, or when asked "is this safe to publish". Reports masked findings only.
---

# Secrets and privacy scan

Report only; do not delete, rewrite history, rotate keys or push. Print every finding **masked** (first 4 and last 2 characters) with file and line.

## 1. What to look for
- **Secrets:** `API_KEY`, `SECRET`, `TOKEN`, `PASSWORD`, `PRIVATE KEY`, `BEGIN ... PRIVATE KEY`, `AIza...` (Google), `goog_...` / `sk_` / `pk_live` (billing), `ghp_`/`github_pat_`, AWS `AKIA`, Slack tokens, JWTs, `.jks/.keystore/.p12/.pem/.env`, `google-services.json` and service-account JSON (flag; `google-services.json` is usually committed on purpose but confirm), `local.properties`, `gradle.properties` with credentials, signing passwords.
- **Ad and analytics ids:** AdMob `ca-app-pub-` ids that are real (sample ids `3940256099942544` are fine), publisher ids, Firebase/analytics ids, test-device hashes.
- **Personal:** owner's name and email, phone numbers, home paths (`/Users/<name>`), device serials, IPs, internal hostnames, customer data, screenshots showing personal data.
- **History:** `git log -p -S<pattern>` and `git log --all --diff-filter=D --name-only` for secrets removed from the tree but still in history.

## 2. How
1. `git status`, `git ls-files`, and `.gitignore` check: are keystores, `.env`, `local.properties`, build outputs ignored?
2. Grep the tracked files and the staged diff with the patterns above (and `gitleaks` or `trufflehog` if installed).
3. For a publish of a folder that is not yet a repo, scan the whole folder.
4. Decide per finding: **intended** (public by design such as a Firebase web key or sample ad id, say why), **must remove**, or **unsure, ask the owner**.

## 3. Report
Table: severity (secret, personal, info), file:line, masked value, intended or not, recommended action (remove, move to `~/.gradle/gradle.properties`, add to `.gitignore`, rotate the key because it is already in history). Overall verdict: "safe to publish", "safe after these fixes", or "not safe". If a secret is already pushed, tell the owner to **rotate it first**; deleting the commit is not enough.

Common mistakes: scanning only the last commit; printing the full secret in the report; treating a pushed secret as fixed after deleting the file; forgetting generated files and screenshots.
