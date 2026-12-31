# THEME: Kintsugi
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage (15th-century-present Japanese golden joinery / Muromachi chawan tea bowl atmosphere); dark matte ceramic/glaze base, luminous gold seam lines marking every join, division, or repair, slightly irregular hand-drawn seam paths, warm charcoal-and-gold palette only
- brand: heritage/cultural English copy centered on golden joinery, repair as beauty, and wabi-sabi; no lorem ipsum

## TOKENS
- dark: **default presentation**; `--color-bg: #1c1a18` (`--bg-primary`); `--color-surface: #262320` (`--bg-secondary`); `--color-surface-2: #322d28`; `--color-text: #f0e6d2` (`--text-primary`); `--color-text-muted: #b8ab94` (`--text-secondary`); `--color-primary: #d4a53d`; `--color-accent: #8a6a3a`; `--color-seam: #f0c04d`; `--color-lacquer: #100e0c`; `--text-success` muted gold-tinted green & `--text-error` desaturated lacquer red (AA on dark); `--seam-gradient: linear-gradient(90deg, transparent, var(--color-seam) 15%, var(--color-primary) 50%, var(--color-seam) 85%, transparent)`; `--glaze-sheen: radial-gradient(circle at 25% 0%, rgba(240,230,210,0.06), transparent 55%)`; `--bg-image`; gold-filled `--color-seam` elements pair exclusively with `--color-lacquer` text
- light: mandatory (`@media (prefers-color-scheme: light)` + `.light` class); near-white `#fefefe` / warm parchment `#f4ecdd` tones (never `#ffffff`) with charcoal `#262320` text, keeping charcoal-and-gold mood and AA contrast
- shape: `--radius-sm: 3px`; `--radius-md: 10px`; `--radius-lg: 18px`; `--radius-pill: 999px`; `--shadow-seam-glow: 0 0 10px rgba(240,192,77,0.45)`; `--shadow-vessel: 0 10px 26px rgba(0,0,0,0.5)`; `--shadow-sm`/`--shadow-md` derived from these; `--space-1`..`--space-24`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: .15s`; `--transition-normal: .25s`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; wrap motion in `@media (prefers-reduced-motion: reduce)`

## TYPOGRAPHY & ICONS
- fonts: `Shippori Mincho` (`--font-display`, display headings) + `Noto Serif JP` (`--font-base`, body) via Google Fonts `<link>`
- scale: `--text-*` fluid scale
- icons: Google Material Symbols only; raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: signature `::after` gold seam underline (`--seam-gradient`), opacity -> 1 + `--shadow-seam-glow` on hover; `:focus-visible` `outline: 2px solid var(--color-seam); outline-offset: 3px`; active `scale(0.97)` with glow removed; `[data-loading]` disables pointer events + animated Material Symbol spinner without resizing; disabled `opacity: .45`, no glow; `.btn--primary` lacquer `#100e0c` bg, seam-gold `#f0c04d` text, gold border, resting seam glow; `.btn--danger` / `.btn-danger` distinct in both themes
- card: `--color-surface` bg + `--glaze-sheen` overlay, `--radius-lg`, `--shadow-vessel`, signature rotated gold seam `::before` line (`rotate(8deg)` or slightly varied irregular angle per card); hover `translateY(-2px)` + intensified seam glow; `:focus-within` gold border highlight; shimmer skeleton class + empty state (Material Symbol + guidance)
- other: Tailwind CSS (CDN/build) or clean custom CSS mapped to tokens; `.nav` bottom `border-image` using `--seam-gradient`; `.input` focus seam-gold bottom border + `box-shadow: 0 2px 0 0 var(--color-seam)`; `--seam-gradient` dividers between sections; `<details>`/`<summary>` FAQ cards with seam-line dividers (optional modal at `--z-modal` if pricing details added)

## SECTIONS
- header: nav with `--seam-gradient` bottom `border-image`, visible sun/moon Material Symbol theme toggle (`aria-pressed`, `aria-label`), `localStorage` persistence + `prefers-color-scheme` fallback
- hero: dark charcoal ceramic + `--glaze-sheen` backdrop, `Shippori Mincho` display title, golden-joinery copy, primary + secondary CTAs
- features: 3 cards with irregular rotated gold seams (`::before`) + `--glaze-sheen`; justify `align-items: flex-start` for card body text where needed
- how_it_works: 3 steps joined/separated by gold seam lines
- testimonials: ceramic cards with gold seam joins + quotes
- pricing: 3 tier cards; `--glaze-sheen` surfaces, gold-highlighted featured tier
- faq: `<details>`/`<summary>` cards with seam-line dividers
- cta: `--glaze-sheen` panel with newsletter `.input` signup + `.btn--primary`
- footer: secondary links, `--seam-gradient` top divider, newsletter/meta links

## DO / DONT
- do: default to dark charcoal ceramic mode; pair dark bgs with `#f0e6d2`/`#b8ab94` text and gold `#f0c04d` fills with `#100e0c` lacquer text; apply `--glaze-sheen` to large surfaces; keep single deferred `script.js`
- dont: use `#ffffff` in light mode; break charcoal-and-gold palette; use inline SVGs, inline `style="..."`, or inline `<script>`
