---
name: ad-video-and-store-graphics
description: Create repeatable promo videos, ad creatives and store graphics for an app from real emulator captures: storyboard, captions, aspect ratios, music, localization, exports with ffmpeg/PIL, and ad-platform rules. Use when asked to make an app ad or demo video, store screenshots with headlines, a feature graphic, review/permission demo videos, or image/video sets in several sizes and languages.
---

# App ad videos and store graphics

## 1. Principles
- **Show the real product** early (first 2-3 seconds): real captures of the real app, not mock-ups that overpromise. Honest claims only; no fake metrics, fake reviews, or features that are not shipped.
- One message per asset. Hook (0-3 s) -> value shown in use -> result -> call to action. Captions on screen (most viewers watch muted).
- Reuse one pipeline: captures -> storyboard -> compose -> export, so a new language or size is a re-run, not rework.
- No personal data in captures; demo data with invented names; clean status bar (see android-emulator-testing).
- Check the content against store and ad-platform policy (no misleading UI, no hidden costs, no impersonation, subscription terms visible when pricing is shown, no prohibited claims such as virus removal or "boosts speed by X%" unless true and allowed).

## 2. Asset types and sizes
| Asset | Size | Notes |
|---|---|---|
| Play phone screenshots | 1080x1920 (9:16), 2-8 images | headline + real screen |
| Play feature graphic | 1024x500 | brand, one line, central safe area |
| Play 7"/10" tablet screenshots | e.g. 1200x1920 / 1600x2560 portrait | real tablet captures |
| TV banner / TV screenshots | 1280x720 / 1920x1080 | TV UI captures |
| Promo video (Play) | YouTube link, <= 30-120 s | landscape or vertical |
| Short vertical ad | 1080x1920, 6-30 s | Reels/Shorts/Stories style |
| Square / landscape ad | 1080x1080, 1920x1080 | feed placements |
| Review/permission demo video | <= 90 s, any ratio, captions | show app opened, the sensitive capability in use, explain with captions or voice-over |
Check the current specs of each ad platform before delivering (sizes, length, file size, safe zones change).

## 3. Pipeline
1. **Storyboard:** list scenes with duration, what is on screen, caption text, and which capture it needs; total length within the target. Write captions as short benefit statements, not feature jargon.
2. **Capture** each scene on an emulator/device: animations normal for recordings, clean status bar, final language/theme, realistic seeded data; record with `adb shell screenrecord` (max 180 s) and take PNG stills for images. Review frames for personal data and glitches.
3. **Compose:**
   - Images: Python **PIL** to place the capture in a frame, add headline text with a bundled font (check licenses; use fonts covering the script for each language), gradient/solid background; export PNG.
   - Video: **ffmpeg** to trim, scale/pad to the target ratio, overlay captions (render caption PNGs with PIL and use the `overlay` filter with `enable='between(t,a,b)'` if the ffmpeg build lacks `drawtext`), concatenate scenes, add music, encode H.264 + AAC, `-pix_fmt yuv420p`, `-movflags +faststart`.
   - Timing: recorded video can lag the script by about a second; align captions by looking at frames (contact sheet: `ffmpeg -vf fps=1/4,scale=180:-1,tile=11x2 -frames:v 1 sheet.png`).
4. **Audio:** music bed that you own or generate (synthesized) or licensed with proof; no copyrighted tracks; keep the level low under voice-over; silent version for muted playback; voice-over only if its text is reviewed.
5. **Localize:** translate captions/headlines (see localization skill), check text fit and RTL, re-capture screens in that language when the UI text appears in the shot.
6. **Export sets:** names that say what they are (`appname_ad_9x16_en.mp4`), a folder per language/size, a manifest of files, and keep source captures + storyboard so assets can be regenerated after a UI change.
7. **Verify:** play every file; check caption timing, text overflow, safe zones (leave margins for UI overlays on social platforms), file size limits, no personal data, claims true, subscription/price info correct.

## 4. Store screenshots specifically
First 3 images carry the value proposition; headline max ~6 words, large, high contrast; real UI; consistent style across the set; localized sets; update when UI or wording changes; keep a script that re-captures and recomposes all languages. Order screenshots to tell a story (problem -> action -> result -> trust/privacy -> upgrade).

## 5. Ad copy and testing
Several creatives per concept (different hooks, sizes, languages); keep claims within platform policy; measure with the platform's metrics and your own funnel (install -> first action -> purchase); refresh creatives when performance decays; keep a log of concepts, assets, dates and results. Do not launch, spend budget or publish ads yourself: prepare the files and a brief and let the owner upload and approve.

## 6. Task: make a video
Ask for: goal, audience, length, platforms, languages, key claims, the app version to capture. Deliver: storyboard, captures, final files per size/language, the caption text, and a list of claims with their proof in the app, plus open questions. State exactly what was verified and what was not.

## 7. Task: refresh assets after an update
Re-run captures for changed screens only, recompose, diff the new images against the old (so unchanged ones are not redone), re-export, and list which store/ad assets are now stale and must be re-uploaded.
