# THEME: Acolorbright
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: achromatic editorial monolith; paper-white canvas, black-ink type, zero color, generous whitespace, serial numbered chapters
- brand: invent fictional brand name, product, and copy; never use "Acolorbright" or any real trademark; no lorem-ipsum-only copy where real labels are implied; BEM naming

## TOKENS
- light: default light-only system; `--color-ink-black:#1a1a1a`; `--color-charcoal:#262626`; `--color-graphite:#666666`; `--color-ash:#999999`; `--color-fog:#e6e6e6`; `--color-mist:#f2f2f2`; `--color-paper:#ffffff`; `--color-pure-black:#000000`; map `--primary:var(--color-ink-black)`, `--secondary:var(--color-graphite)`, `--bg-primary:var(--color-paper)`, `--bg-secondary:var(--color-mist)`, `--text-primary:var(--color-ink-black)`, `--text-secondary:var(--color-graphite)`, `--border-default:var(--color-fog)`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: declare token overrides under `@media (prefers-color-scheme: dark)` and `.dark` inverting paper and ink
- shape: `--radius-sm:8px` (buttons); `--radius-md:12px` (images); `--radius-lg:16px` (hamburger container); `--shadow-sm:none`; `--shadow-md:none` (shadowless); `--spacing-gap:16px`, `--spacing-8:8px`, `--spacing-16:16px`, `--spacing-24:24px`, `--spacing-32:32px`, `--spacing-64:64px`; `--z-dropdown:10`, `--z-modal:100`, `--z-toast:1000`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'RiformaLLWeb','Inter Tight',system-ui,sans-serif` (load Inter Tight from Google Fonts); `--font-arial:Arial,system-ui,sans-serif`; weight 400 only
- scale: `--text-caption:12px` (lh 1.2, ls -0.12px); `--text-body-sm:16px` (lh 1.25, ls -0.16px); `--text-body:18px` (lh 1.25, ls -0.18px); `--text-subheading:24px` (lh 1.15, ls -0.24px); `--text-heading:40px` (lh 1.1, ls -0.4px); `--text-display:64px` (lh 1.0, ls -0.64px); uniform tracking `-0.01em`
- icons: Google Material Symbols (hamburger, close, check, chevron); no icons in main UI beyond hamburger; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: filled dark (`#262626` bg, `#ffffff` text, 16px weight 400, padding 12px 6px, 8px radius, no border/shadow); outlined light (transparent bg, `1px solid #e6e6e6`, `#1a1a1a` text, 16px weight 400, padding 12px 6px, 8px radius)
- card: case study/feature card in 3-col grid: full-width image 12px radius zero padding, below: project name 16px weight 400 `#1a1a1a` + description 16px `#666666` with 12px gap, no border/shadow/bg; brand identity tile: full-bleed 12px-radius image IS the tile, title/caption follow
- other: numbered section heading (32px `#000000` circle, white numeral 1-5+ 18px weight 400, inline H2 40px weight 400 `#1a1a1a`, ls -0.4px, same baseline, no padding/border); list row alternating band (full-width, 8-16px vertical padding, `#f2f2f2` odd / `#ffffff` even, 16px weight 400 `#1a1a1a`, no borders); project caption block (16px `#1a1a1a` name, 16px `#666666` desc, 12px gap, no box)

## SECTIONS
- header: transparent bg, 32px horizontal padding; logo wordmark left 18px weight 400 `#1a1a1a`; right hamburger in 40px square `#ffffff` container, `1px solid #1a1a1a`, 16px radius
- hero: `padding-top:256px`, left-aligned, max-width ~720px; text only (no subhead/button); 40px weight 400 `#1a1a1a`, lh 1.10, ls -0.4px
- features: numbered chapter heading + 3 case study/feature cards in 3-col grid
- how_it_works: numbered chapter heading + 3 steps using flat alternating bands or unboxed rows
- testimonials: numbered chapter heading + typographic quotes without bordered/filled card boxes
- pricing: numbered chapter heading + 3 tiers with flat layout, outlined light / filled dark buttons
- faq: numbered chapter heading + alternating band list rows (`#f2f2f2` odd / `#ffffff` even)
- cta: numbered chapter heading + prompt + filled dark / outlined light buttons
- footer: `#ffffff` bg, 32-64px top margin, 32px horizontal padding, 16px `#666666` text, secondary links

## DO / DONT
- do: weight 400 only; `-0.01em` tracking everywhere; numbered `#000000` circle badges (1-5+) as chapter spine; 12px image radius, 8px button radius; photography as only color; 64px+ section gaps, 256px hero top padding; `#f2f2f2` only on alternating bands
- dont: no brand color/accent; no shadows or blur; no weight 600/700; no bordered/filled cards for body text; only 12/16/18/24/40/64px font sizes; no icons beyond hamburger; no `#000000` for large text/body (reserve for badges/SVG fills)
