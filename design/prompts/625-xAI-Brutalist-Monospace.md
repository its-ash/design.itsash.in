# THEME: xAI Brutalist Monospace
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Terminal Brutalism ("terminal luxury"); dark brutalist, monospace display, zero shadows, dim-on-hover, sharp corners
- brand: fictional frontier-AI inference platform (API access to AI models); terse, technical, confident, terminal-inspired English copy; no photography

## TOKENS
- dark: canonical default in `:root`: `--bg-primary: #1f2228` (warm blue-black); `--bg-secondary: rgba(255,255,255,0.03)`; `--bg-tertiary: rgba(255,255,255,0.05)`; `--primary: #ffffff`; `--secondary: transparent`; `--text-primary: #ffffff` (100%); `--text-secondary: rgba(255,255,255,0.7)` (70%); `--text-muted: rgba(255,255,255,0.5)` (50% floor for secondary text); `--text-faint: rgba(255,255,255,0.3)` (30% decorative only); `--text-success: rgb(74,222,128)`; `--text-error: rgb(248,113,113)`; `--border-success: rgb(74,222,128)`; `--border-error: rgb(248,113,113)`; `--border-default: rgba(255,255,255,0.1)`; `--border-active: rgba(255,255,255,0.2)`; `--focus-ring: rgb(59,130,246)` (Ring Blue for focus + critical accents only)
- light: `.light` class (spec marks Not Recommended): `--bg-primary: #fefefe` (never `#ffffff`); `--text-primary: #1f2228`; black opacity hierarchy 100/70/50/30; borders `rgba(0,0,0,0.1)` / `rgba(0,0,0,0.2)`; darkened success/error tokens for contrast; preserves 0px radius, zero shadows, dim-on-hover
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--shadow-sm: none`; `--shadow-md: none`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables cursor blink, shimmer, spinner rotation, transform effects

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Geist Mono', 'JetBrains Mono', 'IBM Plex Mono', monospace`; `--font-base: 'Geist', 'Inter', sans-serif` (Google Fonts)
- scale: display headlines `--font-display` weight 300, extreme fluid `clamp()` (72px+ up to 320px on ultra-wide, hero `clamp(48px, 11vw, 320px)`, `line-height: 0.95`, `overflow-wrap` safe); body `--font-base` 16px/1.5 weight 400; buttons/small labels uppercase monospace `letter-spacing: 1.4px`
- icons: Google Material Symbols (Outlined) exclusively (`dark_mode`/`light_mode`, `add`/`remove` or `expand_more`, `check`, `format_quote`)

## COMPONENT OVERRIDES
- btn: 0px radius, no shadow, uppercase monospace `letter-spacing: 1.4px`; `.btn--primary` `var(--primary)` fill + `#1f2228` text; `.btn--secondary` transparent + `1px solid var(--border-default)` + white text; `.btn-danger` error red border + text; hover DIMS to `opacity: 0.5` (bordered variants also shift `--border-default` -> `--border-active`); focus `2px` sharp `var(--focus-ring)` outline + offset; active `scale(0.97)`; `.is-loading` rotating `1px`-bordered square (0px radius, no shadow) or animated Material Symbol
- card: `align-items: flex-start` (justified exception for text-heavy cards); `background: var(--bg-secondary)`; `1px solid var(--border-default)`; 0px radius, no shadow; hover/focus-within border -> `var(--border-active)` (+ optional `translateY(-2px)`, never shadow); skeleton CSS opacity-pulse on `var(--bg-tertiary)` blocks (no gradients)
- other: `.input-group` `var(--bg-tertiary)`, `1px solid var(--border-default)`, 0px radius, monospace text, min 44px height; FAQ `<button aria-expanded aria-controls>` + `role="region"` panels divided by `1px solid var(--border-default)` with rotating expand symbol; Tailwind CDN utilities or `@layer`/`@apply` mapped to tokens with BEM classes

## SECTIONS
- header: minimal fixed chrome (`var(--bg-primary)`, `border-bottom: 1px solid var(--border-default)`, no shadow); monospace wordmark + uppercase monospace anchor links (`FEATURES`, `HOW IT WORKS`, `PRICING`, `FAQ`, `letter-spacing: 1.4px`, dim-on-hover) + theme toggle
- hero: full-viewport (`min-height: 90vh`) centered flex col; `clamp(48px, 11vw, 320px)` weight-300 display headline + blinking CSS block terminal cursor; optional small 50% mono status line (`STATUS: ONLINE`); 16-18px/1.5 70% sans subheadline (max ~60ch); `.btn--primary` ("START BUILDING") + `.btn--secondary` ("VIEW PRICING" -> pricing)
- features: reusable section header (`// FEATURES` 50% mono label + fluid mono display h2); 3 cards (col on mobile); Material icon (70%) + uppercase mono title + 70% sans body
- how_it_works: 3 steps connected by `1px` `var(--border-default)` horizontal rules on desktop (col on mobile); oversized weight-300 mono `01`/`02`/`03` at 30% (`aria-hidden="true"`) + 100% `<h3>` title + 70% sans description
- testimonials: 3 quote cards; optional 30% `format_quote` icon; 70% sans quote + 100% uppercase mono author + 50% mono role/company
- pricing: 3 tiers (Developer / Pro / Enterprise); middle tier featured with `1px solid var(--border-active)` + uppercase mono `MOST POPULAR` tag (no shadow); 56-72px weight-300 `--font-display` price + 50% billing label + `check` icons with 70% features + `.btn--primary` on featured / `.btn--secondary` on others
- faq: centered max-width ~800px; 100% monospace question row + right expand icon; 70% sans answer; `1px solid var(--border-default)` dividers
- cta: full-width `border-top: 1px solid var(--border-default)`, centered; `clamp(40px, 6vw, 96px)` weight-300 mono headline; inline `.input-group` + `.btn--primary` ("GET ACCESS") with loading -> `aria-live` check confirmation
- footer: `border-top: 1px solid var(--border-default)`; mono wordmark + `PRODUCT`/`COMPANY`/`RESOURCES`/`LEGAL` link groups in 50% mono dimming to 30% on hover (in-page anchors where matching, else `#`); 30% decorative mono copyright/small print

## DO / DONT
- do: apply dim-on-hover (`opacity: 0.5` across buttons, links, nav; 50% -> 30% on footer links); keep 30% opacity strictly decorative; use opacity borders (`0.1`/`0.2`) as the sole depth system
- dont: add any `box-shadow` anywhere, use `border-radius > 0px`, use `#ffffff` as light-mode background, add photography, or add sections beyond the fixed header + 8 specified sections
