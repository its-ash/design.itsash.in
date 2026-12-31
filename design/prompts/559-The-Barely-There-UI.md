# THEME: The Barely-There UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: ultra-minimal, opacity-driven, data-focused, AI-native technical minimalism (2025-2026, OpenAI/Perplexity inspired); cognitive reduction via white-space architecture and mathematical geometric precision
- brand: single coherent fictional AI product (e.g., AI answer engine or analytics copilot); terse, technical, confident English copy with concrete metrics ("1.2ms median latency", "99.98% uptime"); no lorem ipsum

## TOKENS
- light: `--bg-primary: #FFFFFF` (explicit pure-white override); `--bg-secondary: #F5F5F5`; `--primary`/`--text-primary: #000000`; neutral `#808080`, medium `#BDBDBD`, dark `#424242`; opacity ladder `--opacity-heading: 1`, `--opacity-body: 0.87`, `--opacity-secondary: 0.7`, `--opacity-tertiary: 0.6`, `--text-tertiary` (ink 70%), `--text-quaternary` (ink 60%); `--border-default`: 1px hairline ink ~10% opacity; `--text-success`/`--text-error` resolve to ink (monochrome); all opacity tiers verified >=4.5:1 (60% black on `#FFFFFF` ~5.7:1)
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--bg-primary: #000000`; `--bg-secondary: #0A0A0A`; `#FFFFFF` ink across same opacity ladder (60% white on `#000000` ~7.4:1); hairlines switch to white at low opacity
- shape: `--radius-sm: 0`, `--radius-md: 0`, `--radius-lg: 0` (zero radius everywhere); `--shadow-sm: none`, `--shadow-md: none` (zero shadows); container `max-width: 1200px; margin: 0 auto`; section padding `4rem` desktop (`1.5rem-2rem` mobile); `--spacing-gap: 3rem` (`2rem` mobile); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard`; 300ms opacity/color/bg/border transitions; `prefers-reduced-motion` disables transforms, chart draw-ins, and spinner rotation

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', system-ui, sans-serif` (Google Fonts weights 100, 200, 300 only; strictly single typeface)
- scale: H1 `clamp(2.5rem, 6vw, 5rem)` weight 100-200; `letter-spacing: -0.02em; line-height: 1.6`; `font-variant-numeric: tabular-nums` on all metrics, prices, and chart labels
- icons: Google Material Symbols Outlined (variable weight 100-300); glyphs: `light_mode`, `dark_mode`, `progress`, `check_circle`, `error`, `check`, `expand_more`; inline SVG forbidden for icons, allowed ONLY for functional data visualizations (line charts, sparklines, axes)

## COMPONENT OVERRIDES
- btn: `border-radius: 0`, `font-weight: 300`, `letter-spacing: -0.02em`, `transition: var(--transition-normal)`; `.btn-primary` solid ink (black/white light, inverted dark); `.btn-secondary` transparent + 1px hairline at 60% ink (60%->100% hover); `.btn-danger` inverted solid fill + warning icon (monochrome fill inversion, never color alone); focus `outline: 1px solid` full-opacity ink + `outline-offset: 2px`; active `scale(0.97)`; loading uses 1px rotating hairline-circle CSS spinner (no gradient) or `progress`; success/error uses `check_circle`/`error` + text label
- card: `background: var(--bg-secondary)`, no shadow, no radius, padding `2-3rem`, hairline border only where structurally required; hover `translateY(-2px)` and/or hairline opacity shift; focus-within hairline opacity `10% -> 40%`; skeleton uses opacity pulse keyframes (`4% <-> 8%`, zero gradients); empty state uses thin Material Symbol + 60%-opacity guidance
- other: `.input-group` label (70%, weight 300), transparent input with 1px bottom hairline (30% -> 100% ink on focus, 300ms), valid (`check` 70%), invalid (`error` 100% + `aria-live="polite"` text); optional modal uses centered flex, 40-60% ink backdrop, Material close icon, 300ms CSS open/close; hand-authored `style.css` BEM allowed (`.card__title`, `.card--featured`); single minimal pre-paint inline `<script>` in `<head>` allowed for theme flash prevention; charts require 1px strokes, 4-6% ink gridlines, 60% axis labels, IntersectionObserver draw-in

## SECTIONS
- header: minimal height, optional low-opacity bottom hairline; lowercase wordmark (weight 200, 100%); inline nav links (70% -> 100% hover, 300ms); `light_mode`/`dark_mode` toggle
- hero: H1 (`clamp(2.5rem, 6vw, 5rem)`, weight 100-200, 100%); subcopy (87%, max-width ~60ch); `.btn-primary` + `.btn-secondary`; functional inline-SVG chart (latency trend or accuracy curve) + 60% caption; 2-3 metric readouts (value 100% weight 200 `tabular-nums`, label 60%)
- features: 3 `.card`s (row -> col <768px); thin Material Symbol (70%), H3 (100%, weight 200), body (87%), and 1 micro-visualization (sparkline, minimal bar trio, or single large stat)
- how_it_works: 3 steps (row -> col); oversized numerals `01 / 02 / 03` (60% opacity, weight 100), titles (100%), descriptions (87%), separated by hairline rules or whitespace
- testimonials: 3 quotes; large quote text (87%, weight 200), attribution name (70%), role (60%), optional metric (100%); hairline separators
- pricing: 3 tiers; middle `.card--featured` uses inverted fill (ink bg, opposite-polarity text); tier name (70%), price (100%, weight 100, `tabular-nums`), `check` list (70%), CTA (`.btn-primary` featured, `.btn-secondary` others); optional keyboard billing toggle (`aria-pressed`, 300ms)
- faq: full-width `<button>` + `role="region"`; question (100%, weight 300), answer (87%); `expand_more` rotates 300ms; CSS `grid-template-rows: 0fr -> 1fr`; hairline dividers
- cta: statement H2 (weight 100-200, 100%), supporting line (87%), inline email `.input-group` (row -> col) + `.btn-primary`, swaps to confirmation + `check_circle` on submit
- footer: top hairline rule, wordmark (100%), secondary link groups (Product, Company, Resources, Legal at 70% -> 100% hover, 300ms), copyright + minimal legal text (60%)

## DO / DONT
- do: create hierarchy solely via opacity (100%/87%/70%/60%); keep 0px radius and `none` shadows; pair monochrome states with Material Symbols + text; animate chart draw-in on scroll
- dont: use gradients, shadows, decorative borders, photos, raster images, illustrations, a second typeface, or inline SVG for icons
