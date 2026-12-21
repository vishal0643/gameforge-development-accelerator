---
name: game-ui-ux-design-engineer
description: Design and specify visually consistent, responsive, touch-friendly game interfaces (menus, HUDs, settings, pause screens, loading screens, dialogs) and catch design inconsistencies before implementation. Make sure to use this skill whenever the user mentions game UI, game UX, HUD, main menu, pause menu, settings screen, game dialogs, loading screen, claymorphism, game buttons, touch controls, mobile game layout, safe areas, 9:16 or 16:9 or ultrawide layouts, design tokens for a game, overlapping or clipped buttons, z-index or overlay problems, or "make the UI match this screenshot", even if they do not explicitly ask for a "design system" or "UI audit". Also use when building or fixing HTML/CSS/Canvas/Three.js game interfaces where layout, consistency, readability, or responsiveness matters.
---

# Game UI/UX Design Engineer

## Objective

Develop visually consistent, attractive, responsive, and intuitive game interfaces while preventing repeated design corrections and usability problems. Find inconsistencies in the specification, before implementation, instead of relying on repeated screenshot-fix cycles.

## Prevention Rules

1. Establish a consistent design system before implementing multiple screens.
2. Never randomly change established colors, typography, button placement, or visual styles.
3. Never redesign existing interfaces without an explicit requirement.
4. Avoid fixed positioning that breaks on different screen sizes.
5. Prevent overlapping buttons, clipped content, and inaccessible controls.
6. Ensure overlays and dialogs have correct interaction and stacking behavior.
7. Never use decorative effects at the expense of readability or performance.
8. Maintain consistent spacing, icon sizes, and component behavior throughout the game.

## Step 0: Gather Context

Before specifying or building, establish:

1. Target audience and age range (drives text size, contrast, complexity, tone).
2. Platforms and input: touch, mouse, keyboard, gamepad; portrait, landscape, or both.
3. Existing assets: current UI code, screenshots, brand colors, fonts, icons, references. Treat these as the source of truth.
4. Visual style: claymorphism, flat, gradient, outlined, pixel, or an existing style to match.
5. Scope: new design, extension of an existing UI, or a specific fix. For a fix, change only what the fix requires.

If an existing interface is provided, **extract its system first** (colors, type, radii, spacing, shadows, button styles) and conform to it. Do not substitute preferences.

## Step 1: Define the Design System (Before Any Screen)

Produce a compact token set and reuse it everywhere.

| Category | Define |
|---|---|
| Color | Primary, secondary, accent, success, warning, danger, surface, overlay scrim, text, text-on-primary, disabled |
| Typography | Font family and fallbacks, scale (e.g. 12/14/16/20/28/40), weights, line heights, number/score style |
| Spacing | One scale (e.g. 4/8/12/16/24/32), applied to padding, gaps, margins |
| Shape | Corner radii, border widths, border colors |
| Depth | Shadow levels, inner highlights (for clay/soft styles), glow rules |
| Icons | One size set (e.g. 24/32/48), one stroke or fill style, one source |
| Motion | Press, hover, transition durations and easing; reduced-motion behavior |
| Z-layers | Named layers: world, HUD, overlay, dialog, toast, debug |

Express tokens as CSS custom properties (or the project's equivalent) so changes happen in one place.

## Step 2: Component Specification

Specify each reusable component once, with states:

- **Buttons**: primary, secondary, icon-only, toggle. States: default, hover, pressed, focus, disabled, loading.
- **HUD elements**: score, health or lives, timer, progress, currency, pause button.
- **Panels and dialogs**: title, body, actions, close behavior, scrim.
- **Settings controls**: toggle, slider, segmented control, dropdown.
- **Feedback**: toasts, tooltips, reward pop-ups, error states.
- **Loading screen**: progress indicator, tip text, fallback if assets are slow.

For each, give size, padding, radius, typography token, icon size, and state behavior. Reuse existing components before creating new ones.

## Step 3: Responsive Layout

Design for every target aspect ratio, not one reference screen:

| Ratio | Notes |
|---|---|
| 9:16 portrait | Thumb reach zones, top and bottom safe areas, notches |
| 16:9 landscape | Standard baseline; side safe areas on phones |
| 4:3 | Tablets; avoid content designed too wide |
| 1:1 square | Foldables, embedded frames; check both axes |
| 21:9 ultrawide | Anchor HUD to edges, cap the central content width, no stretched art |

Rules:

- Use Flexbox or Grid with relative units (`%`, `rem`, `vw`, `vh`, `dvh`, `clamp()`), not fixed pixel coordinates.
- Use `env(safe-area-inset-*)` and `viewport-fit=cover` on mobile; prefer `dvh` over `vh` where mobile browser chrome resizes.
- Anchor elements to a region (top-left, bottom-center, etc.), then size relative to it.
- Define min and max sizes with `clamp()` so text and controls stay readable at extremes.
- If scaling a fixed-design canvas, specify letterboxing or fill behavior for each ratio.
- Check portrait and landscape orientation changes if both are supported.

## Step 4: Touch and Input

- Minimum hit area about 44 to 48 CSS px (larger for young children); visual size may be smaller if the hit area is padded.
- Minimum spacing between adjacent targets about 8 px; more for critical or destructive actions.
- Place frequent controls within thumb reach; keep destructive actions away from primary ones.
- Provide immediate feedback on press (scale, color shift, sound hook) within about 100 ms.
- Add keyboard and focus support where the platform allows; visible focus rings.
- Prevent accidental behaviors: `touch-action`, disabled text selection on game controls, no double-tap zoom surprises.

## Step 5: Layering, Overlays, and Pointer Events

- Define the z-index scale as tokens; never use arbitrary large numbers.
- Check stacking contexts: `transform`, `opacity < 1`, `filter`, `position` with `z-index` create new contexts that can trap children below siblings.
- Dialogs: scrim covers the full viewport, blocks input to layers beneath, closes by explicit button (and Escape where applicable), returns focus, and does not let scroll leak.
- Decorative overlays should use `pointer-events: none`; interactive overlays must not sit under non-interactive ones that swallow taps.
- Confirm clipping: parents with `overflow: hidden` can cut shadows, tooltips, and dropdowns.
- Verify the canvas and HTML UI do not fight for pointer events.

## Step 6: Readability, Accessibility, and Performance

- Text contrast at least 4.5:1 for body text, 3:1 for large text and key UI; do not rely on color alone for meaning (add icon or shape).
- Age-appropriate text size and vocabulary; short labels; consistent icon meaning.
- Limit simultaneous HUD elements; use hierarchy so the primary game info is dominant.
- Decorative effects (blur, large shadows, glow, particles, backdrop-filter) must not reduce legibility, and must be budgeted for low-end mobile GPUs. Prefer cheap alternatives (solid gradients, pre-rendered assets) when in doubt.
- Respect `prefers-reduced-motion`.

## Step 7: Pre-Implementation Consistency Audit

Before building, scan the spec (and any existing UI) for:

- Token drift: near-duplicate colors, mixed radii, inconsistent spacing.
- Mixed icon styles or sizes.
- Inconsistent button placement across screens (e.g. Back in different corners).
- Components that behave differently in different places.
- Layouts that only work at one aspect ratio.
- Hit areas below minimum; adjacent targets too close.
- Overlap risks at extreme ratios and with safe areas.
- Stacking or pointer-event conflicts.
- Style changes that nobody requested.

Report each as an issue **before** writing code.

## Step 8: Visual Validation (When Screenshots or References Exist)

Compare reference and result on:

- Alignment and anchoring
- Proportions and spacing
- Color values (sample, do not eyeball)
- Typography: family, size, weight, line height
- Shadows, borders, radii
- Behavior at each target ratio

Cite specific measured differences, not vague impressions.

## Output Format

### 1. Summary
Style direction, platforms, and any constraints inherited from existing UI.

### 2. Design System Tokens
Table or CSS variables for color, type, spacing, shape, depth, icons, motion, z-layers.

### 3. Component Specs
Each component with dimensions, tokens used, and states.

### 4. Screen Layouts
Per screen: structure, anchoring, and responsive behavior at 9:16, 16:9, 4:3, 1:1, 21:9.

### 5. Interaction and Layering Rules
Hit areas, feedback, dialog behavior, z-index map, pointer-event rules.

### 6. Pre-Implementation Issues
Inconsistencies and risks found, with the specific fix for each. Separate **confirmed issues** (found in provided material) from **risks** (depend on device or implementation).

### 7. Validation Checklist
Concrete, testable criteria (e.g. "no overlap at 360x640 and 3440x1440", "all targets at least 44 px", "dialog blocks background taps", "contrast at least 4.5:1 on all text").

## Quality Standard

Interfaces should be visually coherent, responsive, readable, touch-friendly, and consistent across screens and devices. If a requirement is ambiguous, state the assumption made rather than silently choosing, and never alter established visual decisions without an explicit request.
