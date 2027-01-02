---
name: app-design-pipeline
description: Run the full app design-to-store pipeline in Figma for any app: competitor research, design foundations (tokens, components), real screens (light/dark, phone/tablet/TV), logo and launcher icon, store feature graphic, then the store listing (text, screenshots, localized). Use when asked to design or redesign an app end to end, or to "run the whole design flow", for a new or existing Android/iOS app. Executes every step in order, with a review stop after each.
---

# App design pipeline: research, foundations, screens, logo, feature graphic, store listing

One run does all six phases in order. Each phase ends with an artifact in Figma (or a file) and a short **review stop**: show the result, ask the owner to approve or change it, and only then start the next phase. The Figma file is the source of truth; the owner may edit it between phases, so re-read it before building on it.

**Safety rules (all phases):** never publish, upload to a store, or send anything outward; never touch the owner's own devices or accounts; ask before deleting existing Figma pages or frames; use only the owner's own assets and brand; do not copy competitors' artwork, logos, screenshots or text, learn from them only. Ask questions with the question tool, one clear decision each. Keep a PROGRESS file in the app repo and append a dated entry after every phase.

## 0. Inputs to collect first (ask only what is missing)
App name and one-line purpose; platform(s) (phone, tablet, TV, wear); the code repo (screens already built? design-first?); target users and markets; languages for the store; existing brand (colors, logo, tone) or "fresh"; Figma file (reuse one if it exists, else create a new file and note its key); free vs paid model (affects what the listing may claim); hard constraints (no ads, offline-only, etc.).
Write these into the PROGRESS file as "Brief" so later phases and later sessions do not re-ask.

## Phase 1: Research
Goal: decide what to build and how it should feel, from evidence.
1. Pick 4 to 6 direct competitors from the store category (and 1 or 2 best-in-class apps from nearby categories). Read their store listings (title, short description, screenshots order, ratings) and, if the owner allows, install and use them.
2. Mine reviews: the top complaints (what to avoid or fix) and the top praise (what to match). Count themes, quote nothing at length.
3. Compare features, onboarding length, paywall style and permissions asked.
4. Output: a one-page research summary in the repo (`design/research.md`) and, in Figma, a "Research" page with a competitor grid and the key findings. End with: positioning sentence, 3 differentiators, 3 things to avoid, proposed palette direction and tone.
Review stop: owner approves positioning and direction.

## Phase 2: Foundations
Goal: a design system the screens are built from, never hard-coded values.
1. Figma Variables: a Color collection with **Light and Dark modes** (primary, on-primary, containers, surface levels, outline, error, success/tertiary; check text contrast AA), Spacing, Radius; give color variables Android code syntax (colorPrimary...) when the app is Android/Material 3.
2. Text styles (type scale), effect styles (elevation), grid and layout rules (dp, minimum 48 dp touch targets).
3. Components with variants and properties: buttons, chips, cards, list rows, top bar, bottom navigation, dialogs and sheets, progress, empty and error states, ad slot if the app has ads. Build once, place instances.
4. A "Foundations" page documenting tokens and a component sheet.
Review stop: owner approves palette, type and components.

## Phase 3: Screens
Goal: every real screen, built from the foundations.
1. Inventory the screens from the code (activities, fragments, nav graph) or from the brief; list them with states (loading, empty, error, locked, success) and keep the list in the repo.
2. Build the key flow first (onboarding, home, main task, result, paywall if any), then the rest. Use instances, variables and styles only; auto-layout everywhere; no flattened screenshots.
3. Provide Light and Dark; add Tablet and TV pages when the app supports them (rail or two-pane for tablet, D-pad focus and no touch-only features for TV).
4. Check every screen: long text and the longest language, large font scale, RTL if supported, contrast.
5. Do not change app code until the owner approves the designs; then implement with the figma-to-android skill, and compare built screens against the design.
Review stop: owner reviews and edits in Figma; re-read the file after.

## Phase 4: Logo and launcher icon
1. Explore 3 to 4 concepts from the research positioning (simple shape, one idea, readable at 48 px, works on light and dark and in monochrome). Show them side by side at large and small sizes, in the palette from Phase 2.
2. Owner picks one; refine it. Build as editable vectors in Figma.
3. Export: Android adaptive icon (foreground, background, monochrome) and the 512x512 store icon; iOS 1024 if needed. Keep safe zones. Verify on a real launcher or emulator.
Review stop: owner approves the logo.

## Phase 5: Feature graphic and promo art
1. Feature graphic 1024x500 (Google Play): one headline, the logo, one product visual, large safe margins (nothing important near edges). Promo or TV banners if the platform needs them.
2. Keep it honest: no claims the app cannot back, no store badges or "Editor's choice" lookalikes, no competitor names.
3. Export PNG/JPEG within the store file limits.
Review stop: owner approves.

## Phase 6: Store listing
Use the play-store-listing skill for rules and limits, then:
1. Text per language: title, short description, full description, plus the "what's new" (release-notes skill). Count characters per language. Do not mention ads or price details in feature text unless required; follow the owner's copy rules.
2. Screenshots: real device frames or clean frames, a headline per screenshot (benefit first, 4 to 8 shots, the strongest first), sized for phone, 7 and 10 inch tablet, TV; one set per language. Built in Figma from the real screens, never from fake UI. Mark any screenshot that shows an unbuilt feature.
3. Localization: translate from the final English, keep within limits, mark translations "needs native review".
4. Export screenshots and graphics to `playstore/` (or `~/Documents/Store-Listings/<app>/`), keep text in a plain file per language, and put the declarations checklist (Data safety, ads, permissions) from the privacy-policy skill beside it.
5. Never submit; the owner pastes and publishes. Report what is ready and what is not.
Review stop: owner approves; list open items (native review, missing languages).

## Closing
Append a PROGRESS entry per phase: what was made, where (Figma file key, page names, file paths), decisions the owner made, what is not done. Offer the next step (implement in code, run the ad-video skill, or release checklist).

## Common mistakes
Skipping research and copying a competitor's look; hard-coding colors instead of variables; only designing the happy path; designing screens the code cannot build; flattened screenshots instead of editable layers; screenshots in English only; claiming features or "no ads" that the build does not match; forgetting dark mode, tablet or TV; moving on without the owner's approval at a review stop.
