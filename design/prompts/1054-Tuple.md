# THEME: Tuple
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp developer-tool SaaS; warm zinc-50 canvas, 1px hairline borders, DM Mono uppercase accent eyebrows, single dark rhythm-reset band, macOS window chrome screenshots
- brand: invent fictional brand name, product, and English copy; never use "Tuple", its logo, trademarks, or product names

## TOKENS
- light: `--bg-primary:#fafafa` (`--color-zinc-50`, never `#ffffff`), `--bg-secondary:#fefefe` (`--color-white`), `--bg-wash:#f4f4f5` (`--color-zinc-100`); `--text-primary:#27272a` (`--color-zinc-800`), `--text-secondary:#71717a` (`--color-zinc-500`), `--text-muted:#a1a1aa` (`--color-zinc-400`); `--border-default:#e4e4e7` (`--color-zinc-200`), `--border-muted:#d4d4d8` (`--color-zinc-300`), `--border-emphasized:#52525b` (`--color-zinc-600`); `--color-iris:#6a5ed9` (primary CTA fill only); decorative accents `--color-cobalt:#3f71d4`, `--color-coral:#db5434`, `--color-sprout:#1bb152`, `--color-emerald:#16a34a`, `--color-mint:#22c55e`, `--color-lime:#4ade80`, `--color-saffron:#ffb929`, `--color-mint-wash:#dcfce7`, `--color-saffron-wash:#fdc75c`; status `--text-success`/`--border-success:#1bb152`, `--text-error`/`--border-error:#ef4444` (`--color-crimson`)
- dark: `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-dark:#18181b` (`--color-zinc-900`, also used for 1 dark band/page), `--bg-dark-card:#27272a` (`--color-zinc-800`), `--border-emphasized:#3f3f46` (`--color-zinc-700` on dark card), `--text-on-dark:#fefefe`
- shape: max-width 1200px centered; section gap 64-96px; card pad 16-24px; `--spacing-gap:16px`, element gap 8-16px; `--radius-sm:4px`, `--radius-md:8px` (inputs, nav items, screenshot frames), `--radius-lg:12px` (buttons, cards, screenshot frames), `--radius-xl:16px` (16-24px oversized feature cards/decorative frames only), `--radius-pill:9999px` (pills); `--shadow-subtle:0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.1)`, `--shadow-bordered:0 0 0 1px rgba(0,0,0,0.05), 0 1px 2px rgba(0,0,0,0.05)`, `--shadow-elevated:0 25px 50px -12px rgba(0,0,0,0.25)` (hero-level only), `--shadow-sticky-nav:0 0 0 1px rgba(0,0,0,0.05), 0 20px 25px -5px rgba(0,0,0,0.1), 0 8px 10px -6px rgba(0,0,0,0.1)`, `--shadow-heavy-outline:0 0 0 1px rgba(0,0,0,0.75)`
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:2000`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter Variable', 'Inter', sans-serif` (400,500,600,700, OpenType `"cv05","cv06","ss01"`); `--font-mono:'DM Mono', 'JetBrains Mono', monospace` (400,500, OpenType `"ss03","ss04","ss05"`, JetBrains Mono fallback)
- scale: hero headline 48-60px, weight 700, `#27272a`, lh 1.0-1.14, centered; section eyebrow DM Mono 11-13px weight 500, tracking 0.05-0.1em, uppercase, green/blue/orange accent; pill tag Inter/DM Mono 12-13px; footer Inter 13-14px `#71717a`
- icons: Google Material Symbols; dark card file-tree/folder icons in `#3f71d4` blue / `#1bb152` green

## COMPONENT OVERRIDES
- btn: 12px radius; primary CTA uses `--color-iris:#6a5ed9` fill exclusively
- card: light feature card `#fefefe`/`#f4f4f5` bg, 1px `#e4e4e7` border, 8-12px radius, 16-24px pad, optional `--shadow-subtle`/`--shadow-bordered` (no heavy shadows); dark feature card `#27272a` bg, 1px `#3f3f46` border, 12px radius, blue/green file-tree/folder icons
- other: inputs/nav items 8px radius; pill tag 9999px radius, 4px 12px pad; product screenshots in 8-12px rounded frames (never full-bleed) with macOS window chrome and colorful gradient wallpapers

## SECTIONS
- header: sticky on scroll with `--shadow-sticky-nav`, height 56-64px, white/transparent bg, 1px `#e4e4e7` bottom border; logo left, links center/right, `#6a5ed9` CTA right
- hero: centered headline (48-60px, 700, `#27272a`) + subtitle + `#6a5ed9` CTA, `--shadow-elevated` reserved for hero elevation, macOS-chrome screenshot frame; optional partner logo strip desaturated to `#71717a`, 48-80px gaps, under DM Mono eyebrow
- features: DM Mono uppercase accent eyebrow; 3 cards, left-aligned copy; page hosts max 1 dark `#18181b` band sparingly for rhythm reset and technical UI
- how_it_works: 3 steps, DM Mono eyebrow, left-aligned step descriptions
- testimonials: centered section intro, left-aligned copy, `#fefefe` cards with 1px `#e4e4e7` border
- pricing: 3 tiers, `#fefefe` cards, `#6a5ed9` primary CTA
- faq: expandable list, `#fefefe` surface, 1px `#e4e4e7` borders
- cta: centered final CTA block with DM Mono eyebrow and `#6a5ed9` button
- footer: `#f4f4f5` bg, 1px `#e4e4e7` top border, centered logo above multi-column link grid, Inter 13-14px `#71717a`

## DO / DONT
- do: reserve `#6a5ed9` solely for primary CTA button fill; give every section a DM Mono uppercase eyebrow in green/blue/orange; center only hero and section intros while left-aligning body/features; max 1 gradient/color-wash per section; keep exact token values
- dont: never use `#6a5ed9` for icons, headings, or decoration; never use `#3f71d4`/`#db5434`/`#1bb152` as button fills; never mix Inter and DM Mono in the same sentence/label; never introduce accents outside violet/blue/orange/green; never put heavy shadows on standard cards or radius >12px except 16-24px oversized frames
