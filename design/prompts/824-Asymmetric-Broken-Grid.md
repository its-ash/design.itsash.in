# THEME: Asymmetric / Broken Grid (OFFSET)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2017-present editorial, expressive Awwwards agency & fashion lookbook aesthetic; intentional off-grid tension, overlapping elements, layered z-depth, diagonal flow, hard offset shadows with zero blur, sharp 0px corners, slight +/-1.5deg rotations
- brand: **OFFSET** (fictional editorial-layout tool for designers and creative teams); confident editorial English copy, uppercase tracked mono kickers, sentence-case body; no lorem ipsum

## TOKENS
- light: (`:root`, `:root.light`): `--color-bg: #f5f4f0`; `--color-surface: #fefefe` (never `#ffffff`); `--color-surface-strong: #101010`; `--color-border: #101010`; `--color-text: #101010`; `--color-text-muted: #55534c`; `--color-primary: #ff3d1a`; `--color-accent: #1a1aff`; `--text-success: #0e7a44`; `--text-error: #c0180c`; `--border-success: #0e7a44`; `--border-error: #c0180c`; semantic aliases `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`; `--shadow-sm: 4px 4px 0 rgba(16,16,16,0.9)`; `--shadow-md: 8px 8px 0 rgba(16,16,16,0.9)`; `--shadow-lg: 14px 14px 0 rgba(16,16,16,0.9)`
- dark: (`:root.dark` & `@media (prefers-color-scheme: dark) { :root:not(.light) }`, key `theme`): `--color-bg: #101010`; `--color-surface: #1a1a19`; `--color-surface-strong: #f5f4f0`; `--color-border: #f5f4f0`; `--color-text: #f5f4f0`; `--color-text-muted: #a6a29a`; `--color-primary: #ff3d1a`; `--color-accent: #6f6fff`; `--text-success: #58c98b`; `--text-error: #ff6b5e`; `--border-success: #58c98b`; `--border-error: #ff6b5e`; `--shadow-sm: 4px 4px 0 rgba(245,244,240,0.9)`; `--shadow-md: 8px 8px 0 rgba(245,244,240,0.9)`; `--shadow-lg: 14px 14px 0 rgba(245,244,240,0.9)`
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--radius-pill: 999px` (pills for badges only); `--space-1: 4px`; `--space-2: 8px`; `--space-3: 12px`; `--space-4: 16px`; `--space-6: 24px`; `--space-8: 32px`; `--space-12: 48px`; `--space-16: 64px`; `--space-24: 96px`; `--spacing-gap: 24px`; `--tilt-1: rotate(-1.4deg)`; `--tilt-2: rotate(1.1deg)`; `--overlap: -14px`; 2-3px solid borders
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.7, 0, 0.3, 1)`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; reduced-motion removes all tilts, transitions, spinner/icon rotation, and scroll-reveal animation

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo` (400-900, `--font-sans: 'Archivo', 'Helvetica Neue', Arial, sans-serif`, `--font-base`, `--font-display`, substitutes proprietary Neue Haas Grotesk) and `JetBrains Mono` (`--font-mono: 'JetBrains Mono', ui-monospace, monospace`)
- scale: `--text-xs: 0.75rem`; `--text-sm: 0.875rem`; `--text-base: 1rem`; `--text-lg: 1.125rem`; `--text-xl: 1.375rem`; `--text-2xl: 1.75rem`; `--text-3xl: 2.25rem`; `--text-4xl: 3rem`; `--text-5xl: 4rem`; hero `clamp(2.5rem, 8vw, var(--text-5xl))` uppercase tight leading
- icons: Google Material Symbols Outlined (`arrow_forward`, `dark_mode`, `light_mode`, `expand_more`, `check`, `error`); zero SVGs or local icons; optional photography via `https://picsum.photos/seed/<seed>/<w>/<h>` with CSS grayscale/contrast filter

## COMPONENT OVERRIDES
- btn: `.btn` 2px solid `--color-border`, `--shadow-sm`, `transform: var(--tilt-1)`, bold `--text-base`, `0px` radius; `.btn--primary` `--color-primary` bg with `#101010` text in both modes; hover `translate(-2px,-2px) var(--tilt-1)` + `--shadow-md`; focus-visible `3px solid var(--color-accent)` (3px offset); active `translate(0,0) scale(0.97) var(--tilt-1)` + `--shadow-sm`
- card: `.card` `--color-surface`, `3px solid var(--color-border)`, `--shadow-md`, `--space-6` padding, `transform: var(--tilt-2)`; `.card:nth-of-type(2n)` uses `var(--tilt-1)` + `margin-top: var(--overlap)`; hover `translate(-2px,-2px) var(--tilt-2)` + `--shadow-lg`; focus-within shifts border to `--color-accent`; `.card--inverted` uses `--color-surface-strong` with paired inverted text; `.card--skeleton` & `.card--empty` defined
- other: `.input` focus `border-color: var(--color-accent); box-shadow: 4px 4px 0 rgba(26,26,255,0.4)` (mode-aware accent); Tailwind CDN permitted for layout utilities (`@layer` order: tokens, base, components, utilities); strict BEM; `overflow-x: clip` on `body`

## SECTIONS
- header: sticky `.nav`, `border-bottom: 3px solid var(--color-border)`, `transform: skewX(-1deg)`, OFFSET wordmark, 3-4 anchor links, theme toggle, `.btn--primary` CTA
- hero: off-center diagonal composition; tilted `--radius-pill` mono kicker badge (`--tilt-1`), oversized uppercase `<h1>`, muted sentence, `.btn--primary` + `.btn` cluster; 3px-bordered `--shadow-lg` grayscale `picsum` media block (`--tilt-1`) overlapping headline via negative margin and `--z-*` without covering text/controls
- features: tilted mono index label ("01 - FEATURES"), 3 `.card--feature` in flex row with alternating tilts and staggered vertical offsets (diagonal descent), Material icon in 2px-bordered square chip, bold title, muted copy (mobile: single col, subtle tilts, no overlaps)
- how_it_works: diagonal staircase (progressive `margin-top` on steps 2 & 3), tilted mono number badges (`01`, `02`, `03`), title, copy, directional arrow Material icon (offsets reset on mobile)
- testimonials: overlapping cluster where 1 large `.card--inverted` pull-quote overlaps 2 smaller tilted `.card--testimonial` cards via negative margins + z-tokens; mono attributions, optional small grayscale avatars with 2px borders
- pricing: 3 `.card--pricing` tiers (Free `$0`, Studio `$16/mo`, Team `$39/mo`) with display price, mono period, check-icon feature list, CTA; middle tier uses `.card--inverted` + tilted pill badge "MOST POPULAR" (`--color-primary` bg, `#101010` text), `--shadow-lg`, slight negative translate overlap
- faq: off-center constrained container, tilted mono section label, 6 `<details>`/`<summary>` items (2px borders, mono numbering, `expand_more` rotating 180deg)
- cta: full-bleed `.card--inverted` panel (`--color-surface-strong` + paired inverted text), oversized display headline, supporting line, email `.input` + `.btn--primary` (~1.2s loading simulation -> success), mono microcopy ("No credit card · Cancel anytime"), 1-2 tilted decorative border/shadow elements
- footer: inverted continuation or `--color-bg` with 3px top border, brand wordmark + one-liner, 3 link columns (Product, Company, Legal), Material icon social links with `aria-label`, mono copyright line

## DO / DONT
- do: invert `--color-surface-strong` and its text per mode; use `#101010` ink on `--color-primary` fills, white on light `--color-accent`, `#101010` on dark `--color-accent`; keep tilts within +/-1.5deg and remove negative-margin overlaps on mobile (<768px)
- dont: build symmetric centered stacks; overlap interactive controls or readable text; use `#ffffff`; use SVGs or local icons; cause horizontal scroll at 320px
