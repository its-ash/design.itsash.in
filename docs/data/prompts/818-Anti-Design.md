# THEME: Anti-Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: claude-artisan/brutalist anti-design (2016-present); Balenciaga site experiments / art-fashion microsites; deliberate rule-breaking, ugly design, clashing system fonts, mis-registered double print-plate shadows, surface tilts (`--tilt-a`/`--tilt-b`), 0px corners, dashed focus outlines, abrupt `steps(1)` transitions
- brand: coherent fictional "deliberately unpolished" product/service in provocative, DIY-voice English copy; visual chaos lives strictly in `transform` decoration, never breaking usability, reading order, or flex flow

## TOKENS
- light: `:root`; `--color-bg: #ffe600`; `--color-surface: #ff00ff`; `--color-surface-strong: #00ffff`; `--color-border: #000000`; `--color-text: #000000`; `--color-text-muted: #1a1a1a`; `--color-primary: #0000ff`; `--color-accent: #ff0000`; `--text-success: #006400`; `--text-error: #b30000` (`#ff0000` reserved for borders/shadows/large display only); `--border-success: #006400`; `--border-error: #b30000`; `--focus-color: #0000ff`; `.input` uses `#fefefe` (never `#ffffff`); `#ff00ff`, `#00ffff`, and `#ffe600` always pair with `#000000` text
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; `--color-bg: #1a1a1a`; `--color-text: #ffffff`; `--color-text-muted: #d9d9d9`; `--color-border: #fefefe` (keep `#000000` on neon surfaces where contrast validates); `--focus-color: #ffff00`; `--text-success: #00ff00`; `--text-error: #ff4d4d`; neon surfaces keep `#000000` text pairing
- shape: `--radius-sm: 0px; --radius-md: 0px; --radius-lg: 0px; --radius-pill: 0px`; `--shadow-sm: 3px 3px 0 #ff0000`; `--shadow-md: 5px 5px 0 #0000ff, -3px -3px 0 #00ffff`; `--shadow-lg: 8px 8px 0 #ff0000, -5px -5px 0 #0000ff`; `--tilt-a: rotate(-1.6deg); --tilt-b: rotate(1.1deg)`; `--space-1`..`--space-24` (4px-96px), `--spacing-gap: var(--space-4)`; `--z-dropdown: 1000; --z-modal: 1100; --z-toast: 1200`; `overflow-x: clip` on `body`/`main`
- motion: `--transition-fast: 60ms; --transition-normal: 120ms; --ease-standard: steps(1)`; reduced motion disables marquee, shimmer, spin, and animated transforms (static tilts may remain; loading switches to static `"LOADING..."` text or opacity pulse)

## TYPOGRAPHY & ICONS
- fonts: deliberate clashing system-font stacks primary (`--font-sans: 'Times New Roman', Times, serif; --font-display: 'Comic Sans MS', 'Chalkboard SE', cursive; --font-mono: 'Courier New', monospace; --font-base: var(--font-sans)`) with Google Fonts `<link>` fallback faces appended inside those stacks
- scale: `--text-xs: 0.7rem; --text-sm: 0.9rem; --text-base: 1rem; --text-lg: 1.2rem; --text-xl: 1.6rem; --text-2xl: 2.1rem; --text-3xl: 2.8rem; --text-4xl: 3.6rem; --text-5xl: 4.8rem`
- icons: Google Material Symbols Rounded (`material-symbols-rounded`: `dark_mode`/`light_mode`, `progress`, `check`, `close`, `error`)

## COMPONENT OVERRIDES
- btn: bold `--font-display`, 3px solid border, `--shadow-sm`, `transform: var(--tilt-b)`, min 44x44px; hover bg `#d0d0d0` + `transform: rotate(0deg)` (straightens out); `:focus-visible { outline: 4px dashed var(--focus-color); outline-offset: 4px; }`; `:active { box-shadow: none; transform: translate(3px, 3px); }`; `.btn--danger` red border + validated red text in both themes
- card: `--bg-secondary` (`--color-surface-strong` on highlighted pricing) with `#000000` text, 3px border, `--shadow-lg`, alternating `--tilt-a`/`--tilt-b`; hover inverts/straightens tilt + grows shadow offsets (e.g., `9px 9px 0`, no blur); `:focus-within` border switches to dashed `--focus-color`; `.card--skeleton` uses hard-edged stepped `repeating-linear-gradient` shimmer; card rows may use `align-items: flex-start` (documented exception) so tilted unequal cards do not stretch
- other: `.nav` (`#00ffff` surface, 3px border, `--shadow-md`, `--tilt-a`, `z-index: var(--z-dropdown)`); `.input` (`bg: #fefefe`, italic `--text-secondary` placeholder, focus 4px dashed `--focus-color`); `.toast` fixed `role="status"`/`aria-live="polite"` at `--z-toast`, dismissible, ~4s auto-hide; optional explainer modal uses `steps(1)` transitions

## SECTIONS
- header: sticky `.nav` with clashing `--font-display` wordmark, section links, theme toggle button
- hero: oversized `--font-display` H1 (clamp to `--text-5xl`), `--font-mono` subline, tilted `.badge`, 2 CTAs (`.btn--primary` + `.btn`), broken decorative frame from surface colors + clashing shadows, CSS-animated marquee strip of repeated uppercase mono text (duplicate text `aria-hidden="true"`)
- features: 3 `.card--feature` items with Material Symbol, `<h3>`, copy, alternating tilts and shadow directions
- how_it_works: `<ol>` with 3 `<li>` steps; oversized `--font-display` numerals overlapping edges via `transform` only; `--font-mono` titles; DOM order 1 -> 2 -> 3
- testimonials: 3 `.card--testimonial` items with `<blockquote>` + `<cite>`, tilted `.badge` author chips, alternating tilts (define/demonstrate `.card--skeleton`)
- pricing: 3 tiers; middle tier `--surface-strong` bg + tilted `"MOST POPULAR"` `.badge`; huge clashing prices; check/close Material icons + text; per-tier CTA (`.btn--primary` on middle)
- faq: 5-6 DIY-voice Q&As, dashed borders, mono numbering, dashed focus ring
- cta: giant tilted display headline + `.input-group` email capture + `.toast` feedback
- footer: grouped secondary links (Product / Company / Legal), dashed underline focus style

## DO / DONT
- do: achieve misalignment strictly via `transform` tilts and offset double drop-shadows; keep inputs `#fefefe` and neon card text `#000000`
- dont: use `#ffffff` on inputs, use `#ff0000` for body-size error text on `#ffe600` (use `--text-error: #b30000`), add blurred shadows, or break flex/DOM order
