# THEME: Acid Graphics / Acid Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Y2K acid, melted chrome type, distorted 3D blobs, toxic greens/purples/chrome, trippy warped compositions, 90s rave/underground energy (2019-present)
- brand: English rave-flyer copy: short punchy uppercase display lines, mono eyebrow labels, techno vocabulary ("warp", "melt", "signal", "overload"); real copy everywhere, zero lorem ipsum

## TOKENS
- light: `:root.light` / `.light` on `<html>`; `--bg-primary: #f2ffe8` (acid-wash mint, never `#ffffff`); `--bg-secondary: #fefefe`; `--bg-tertiary: #e4f7cf`; `--text-primary: #0a0510`; `--text-secondary: rgba(10, 5, 16, 0.68)`; `--text-success: #2f7d00`; `--text-error: #d6006b`; `--border-default: rgba(85, 135, 11, 0.38)`; `--border-strong: #6b9900`; `--border-error: #d6006b`; `--border-success: #2f7d00`; softened neon shadows (e.g., `--shadow-sm: 0 2px 10px rgba(85, 135, 11, 0.15)`); `#ccff00`, `#ff2ee0`, `#7cff2e` restricted to fills/gradients/decorative surfaces paired with `#0a0510` dark text
- dark: Flagship default (`:root`); `--bg-primary: #0a0510`; `--bg-secondary: #1a0f2e`; `--bg-tertiary: #2a1a45`; `--primary: #ccff00` (acid chrome green); `--secondary: #ff2ee0` (magenta); `--accent-toxic: #7cff2e`; `--text-primary: #eafff0`; `--text-secondary: rgba(234, 255, 240, 0.68)`; `--text-success: #7cff2e`; `--text-error: #ff4d8f`; `--border-default: rgba(204, 255, 0, 0.35)`; `--border-strong: #ccff00`; `--border-error: #ff4d8f`; `--border-success: #7cff2e`; `--shadow-sm: 0 2px 10px rgba(204, 255, 0, 0.18)`; `--shadow-md: 0 8px 28px rgba(255, 46, 224, 0.25), 0 0 0 1px rgba(204, 255, 0, 0.15)`; `--shadow-lg: 0 18px 48px rgba(124, 255, 46, 0.22), 0 0 0 1px rgba(255, 46, 224, 0.2)`; `--bg-image: radial-gradient(140% 100% at 10% -10%, #2a1a45 0%, #0a0510 55%, #150826 100%)` (fixed)
- shape: `--radius-sm: 4px`; `--radius-md: 10px`; `--radius-lg: 18px`; `--radius-pill: 999px`; `--spacing-gap: 24px` (`--space-1: 4px` to `--space-24: 96px`); `--z-dropdown: 100`; `--z-sticky: 200`; `--z-modal: 300`; `--z-toast: 400`; `--chrome-gradient: linear-gradient(120deg, #eafff0 0%, #ccff00 22%, #ff2ee0 50%, #7cff2e 74%, #eafff0 100%)`; `--warp: skewY(-1.4deg) rotate(-0.6deg)`
- motion: `--transition-fast: 140ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(0.6, 0, 0.2, 1.4)`; `--ease-entrance: cubic-bezier(0.2, 1.4, 0.4, 1)`; `--ease-exit: cubic-bezier(0.6, 0, 1, 1)`; global `prefers-reduced-motion: reduce` disables blob morphing, marquee, shimmer, gradient drift, spinner rotation (use static indicator), and warp animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` -> `--font-base`; `Archivo Black` -> `--font-display` (substitutes unavailable "Chrome" face); `JetBrains Mono` -> `--font-mono` (eyebrows, prices, meta)
- scale: Fluid `clamp()` `--text-xs` (0.75rem) to `--text-5xl` (4rem); melted chrome type uses `var(--chrome-gradient)` + `background-clip: text; color: transparent;` (`-webkit-` prefix + solid `--text-primary` fallback) + `filter: drop-shadow(...)` + optional slow `background-position` drift
- icons: Google Material Symbols Rounded; glyphs: `dark_mode`, `light_mode`, `progress_activity`, `check`, `error`, `bolt`, `blur_on`, `graphic_eq`, `format_quote`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (chrome gradient bg, `#0a0510` text, 2px dark border, `--radius-md`), `.btn--ghost` (`--bg-tertiary` bg, `--border-strong` border, `--text-primary`), `.btn--danger` (`--text-error`/`--border-error`, distinct in both themes); hover: `transform: var(--warp) translateY(-2px)` + `--shadow-md`; focus-visible: 3px `--secondary` outline + 3px offset; loading: spinning `progress_activity` (static under reduced motion)
- card: `--bg-secondary`, `--radius-lg`, `--shadow-md`, double-background chrome border (`background: linear-gradient(var(--bg-secondary), var(--bg-secondary)) padding-box, var(--chrome-gradient) border-box; border: 2px solid transparent;`), `transform: var(--warp)` on featured/raised cards only inside overflow-clipped wrappers; hover: `translateY(-2px)` + `--shadow-lg`; focus-within border/glow; `.card--skeleton` shimmer; empty state pattern
- other: Clean custom CSS (tokens -> base/reset -> layout -> components -> sections -> utilities), strict BEM; Flexbox everywhere with `body { overflow-x: clip }` and `overflow: hidden` around warped panels (zero horizontal scroll from 360px up); input focus ring `0 0 0 3px rgba(255, 46, 224, 0.35)` (dark) + light equivalent; FAQ uses `grid-template-rows: 0fr -> 1fr` + 180deg rotating chevron

## SECTIONS
- header: Sticky `--bg-secondary` + `backdrop-filter: blur`, pseudo-element chrome-gradient bottom edge, display wordmark, 3-4 links (Features, How It Works, Pricing, FAQ), theme toggle, `.btn--primary`; links wrap cleanly on mobile
- hero: Chrome-gradient `.badge` pill ("SYSTEM ONLINE" style), uppercase `--text-5xl` melted-chrome `h1`, `--text-secondary` subcopy, `.btn--primary` + `.btn--ghost`, mono stat strip, CSS-only distorted 3D blob cluster (`aria-hidden="true"`, clipped, radial gradients in `--secondary`/`--accent-toxic`/purple, morphing `border-radius` keyframes, `filter: blur()`, `mix-blend-mode: screen` dark / normal tints light); optional keyword marquee ("MELT / WARP / TOXIC / CHROME", pause on hover/focus)
- features: Mono eyebrow + `h2`; 3 cards with `bolt`, `blur_on`, `graphic_eq`, title, copy, link triggering `:focus-within`
- how_it_works: 3 steps in desktop flex row (dashed connector pseudo-element), mobile column; chrome-gradient numbered badges with dark numerals, icon + title + 1 sentence
- testimonials: 3 quote cards with chrome-gradient circle + dark-initials monogram avatars (no external images), `format_quote`, quote, mono name + role
- pricing: 3 tiers; middle `.card--featured` with "MOST TOXIC" chrome badge, stronger border/glow, slight desktop scale; 4-5 `check` bullets, mono price, `.btn--primary` on featured
- faq: 5-6 authentic Q&As in accessible disclosure accordion
- cta: Full-width warped panel (`var(--warp)` inside overflow-clipped wrapper), melted-chrome `h2`, 1-line pitch, `.btn--primary` + newsletter form
- footer: Brand block, 3 link columns (Product, Company, Legal; 4-5 labels each), Material Symbol social row (`aria-label` + visible focus), copyright + mono sign-off

## DO / DONT
- do: Use double-background `padding-box`/`border-box` for rounded chrome borders; wrap warped panels in `overflow: hidden` + `body { overflow-x: clip }`; default to dark and validate light toggle + persistence + 360px/768px/1024px zero overflow
- dont: Never use `#ffffff`; never use `border-image` with `border-radius`; never use `#ccff00`/`#ff2ee0`/`#7cff2e` as text color or thin borders on light backgrounds; never use `<img>` for avatars or inline SVGs
