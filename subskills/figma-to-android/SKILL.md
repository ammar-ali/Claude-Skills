---
name: figma-to-android
description: Turn Figma designs into Android XML layouts, styles, themes, drawables and design tokens, and keep design and code in sync (colors, typography, spacing, components, dark mode, RTL, adaptive icons). Use when asked to implement a Figma screen, convert a design to Android Views, extract tokens or assets from Figma, or compare a built screen with its design. Never edits the Figma file unless asked.
---

# Figma to Android (XML Views)

## 1. Workflow
1. **Identify the frame(s)** from the Figma link (file key and node id: in `figma.com/design/<fileKey>/...?node-id=1-2`, convert `-` to `:`). Read the design with the available Figma tools (design context, screenshot, variables/tokens) before writing any layout; look at a screenshot of the frame to see the intended result.
2. **Inventory:** list the screen's states (default, loading, empty, error, disabled, selected), variants (light/dark), form factors (phone/tablet/TV), and components reused elsewhere. Ask for missing states instead of inventing them.
3. **Map tokens first:** colors, text styles, spacing, radii, elevations to the app's theme (see section 2). Reuse existing project styles/components; add new ones only when the design introduces something new.
4. **Build the layout** (section 3), assets (section 4), then states and behaviour.
5. **Compare** against the design: screenshot the running app (see android-emulator-testing) at the same size and language, overlay or view side by side, list differences, fix, repeat. Check dark mode, long text, RTL and font scale.
Treat generated reference code from design tools as a *reference to adapt*, not final code: replace hard-coded values with tokens, replace absolute positioning with constraints, use the project's component classes.

## 2. Design tokens -> Android
- **Colors:** semantic names in `res/values/colors.xml` (`color_surface`, `color_text_primary`, `color_accent`), not raw hex in layouts; dark values in `res/values-night/colors.xml` (or a dark-only palette if the app is dark-only); use theme attributes (`?attr/colorSurface`) so one layout serves both modes. Keep alpha-based tints as named colors.
- **Typography:** text appearance styles (`TextAppearance.App.Title`, `Body`, `Caption`) with font family, size in `sp`, weight, line height, letter spacing; custom fonts in `res/font/`. Do not convert px to dp blindly: Figma frames are in dp-like units at 1x (a 360-wide frame = 360dp); text in `sp` so font scale works.
- **Spacing/radii/elevation:** a small dimension scale in `dimens.xml` (`space_4`, `space_8`, `space_16`, `radius_card`); shapes via `ShapeAppearance` styles; elevation vs shadow: Material elevation or drawn shadow assets only if the design demands it.
- **Components:** one style per component (buttons, chips, cards, list rows, toggles) with variants, defined once (`Widget.App.Button.Primary`) and used everywhere; custom views/ViewGroups for repeated composite components with a clear API.
- Keep a token table (Figma name -> Android resource) in the repo docs so both sides evolve together; when Figma variables change, update resources in one commit.

## 3. Layout rules
- **ConstraintLayout** for flat complex screens, `LinearLayout`/`FrameLayout` for simple ones, `RecyclerView` for any list or repeated rows, `NestedScrollView` for scrolling forms; avoid deep nesting and fixed sizes; `0dp` with constraints to fill; `wrap_content` for text; `minHeight` for touch targets (>= 48dp).
- Responsive: test 320-360dp-wide phones, large font, small heights, tablets (centre content with a max width, or use two panes); use `sw600dp` resource qualifiers only when the design differs.
- Use `start/end`, not `left/right`; mirror directional icons for RTL; long translated strings must wrap or ellipsize deliberately.
- Insets: edge-to-edge handling with `WindowInsetsCompat` (status/navigation bars, keyboard, display cutout); padding the content, not hard-coded bar heights.
- ViewBinding in code; IDs `snake_case` with a type prefix; no logic in XML except simple `visibility`/binding with the chosen approach.
- Accessibility: `contentDescription` for meaningful images, `importantForAccessibility="no"` for decoration, labels for inputs, focus order, contrast (see accessibility-check skill).

## 4. Assets
- **Icons/illustrations:** export as **SVG -> VectorDrawable** (Android Studio Vector Asset or `svg2vd`) for simple shapes; keep `tint` via theme colors so they work in dark mode (`app:tint="?attr/colorOnSurface"`); fix unsupported SVG features (filters, masks, gradients with complex stops) by simplifying in Figma or exporting a WebP.
- **Raster images/photos:** WebP at needed densities (or `drawable-nodpi` + scaled), not oversized PNGs; check file size.
- **App icon:** adaptive icon (foreground/background, monochrome for themed icons), 108dp canvas with the safe zone (66dp visible center); Play store icon 512x512 PNG separately.
- **Animations:** Lottie JSON from the designer or `MotionLayout`/property animations; respect the "remove animations" setting; keep files small.
- Name assets consistently (`ic_scan_24`, `img_empty_files`), one source of truth, no duplicates; delete unused ones.

## 5. States and behaviour
Implement every state the design shows (and tell the owner about states it does not); empty/error/loading placeholders; pressed/disabled/selected styles via selectors or Material states; focus states on TV/keyboard; transitions as designed; strings in resources and localized (see localization skill); no text baked into images.

## 6. Dark mode, themes, devices
Dark mode follows tokens, not inverted colors; check contrast in both; test status/navigation bar icon colors; if the app is single-theme by design, force it consistently (including the splash and notifications). For TV: larger text, 10-foot margins (overscan safe), D-pad focus order and clear focus indicators.

## 7. Task: implement a screen
Fetch design context + screenshot, list tokens/components/states, reuse or add styles, write the layout and adapter/view code, wire states from the ViewModel (see android-architecture skill), build, capture on an emulator, compare to the Figma screenshot, fix differences, report what matches, what differs (and why), and which states or assets were assumed.

## 8. Task: sync tokens / audit design vs code
List Figma variables/styles and the matching Android resources; find mismatches (hard-coded colors in layouts, text sizes not in the scale, one-off paddings), propose a token table and the minimal edits; do not change the Figma file without being asked.
