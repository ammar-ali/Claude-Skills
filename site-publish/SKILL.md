---
name: site-publish
description: Update an app's website and privacy policy from the app repo and stage the change in the separate website repo, ready for the owner to push. Use when a release changes data handling, ads, permissions, pricing or store claims, or when asked to update the privacy policy / landing page / app-ads.txt. Commits locally only; never pushes or deploys.
---

# Site and privacy policy publish

1. **Find the truth:** what changed in the app (data collected, SDKs, ads, permissions, purchases, contact email, claims like "no ads"). Use the privacy-policy skill for policy wording and align Data safety notes.
2. **Edit in the app repo first** (`web/privacy.html`, `web/index.html`, `web/app-ads.txt`): accurate, plain language, same contact email everywhere, no claim the build cannot back; remove outdated claims in meta description, Open Graph text, chips, FAQ and footer (search for "no ads", "ad-free", "free forever", old emails, old dates). Update "last updated".
3. **Stage in the website repo:** confirm the site copy equals the previous app-repo version (diff) so nothing unreviewed is overwritten; copy the changed files into the app's folder in the site repo; check relative links and images; `app-ads.txt` lives at the domain root, one line per publisher: `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`.
4. **Commit locally** in each repo (site repo identity per the owner's convention). **Do not push**: pushing may auto-deploy. Tell the owner: publish together with the release (the policy URL must be live and correct before the store form says so).
5. **Verify after the owner pushes:** fetch the live URLs (HTTP 200, new text present, `app-ads.txt` reachable, no old claims), and that the in-app policy link and the store listing point to it.
6. PROGRESS entry with commit ids and what is pending the push.

Common mistakes: policy published after the release that needs it; leaving "no ads" on the landing page; overwriting site edits the app repo never had; pushing without asking.
