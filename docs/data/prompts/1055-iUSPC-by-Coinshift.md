# THEME: iUSPC (Midnight Trading Floor)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: midnight trading floor; near-black canvas with faint blue cast, flat surfaces divided by 1px hairline borders (zero standard card shadows), single ember red-orange glow/focus/live-dot accent, pill geometry
- brand: invent fictional brand name, product, and English copy; never use "iUSPC", "Coinshift", their logos, trademarks, or product names

## TOKENS
- light: overrides under `@media (prefers-color-scheme: light)` and `.light`; near-white `#fefefe` canvas (never pure white) paired with dark text
- dark: default theme (`@media (prefers-color-scheme: dark)` + `.dark`); `--color-abyss-ink:#020617` (canvas), `--color-deep-slate:#0a0e1a` (elevated surfaces), `--color-frost-white:#f1f5f9` (primary headline), `--color-cloud-gray:#e5e7eb` (body, hairlines), `--color-slate-mist:#64748b` (muted), `--color-graphite:#475569` (low-emphasis), `--color-steel-border:#353845` (outlined button borders), `--color-pale-mist:#cbd5e1`, `--color-ember-glow:#fa3812` (ambient warmth/focus/live-dot only, never filled button bg), `--color-ember-border:#651a15`, `--color-signal-green:#34d399` (live dot only); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: max-width 1200px centered full-bleed dark sections, 80px section gap, 32px card pad, 24px element gap; base 4px (`--spacing-*`: 4,8,12,16,20,24,32,40,48,64,80,96,112,144,160,240 px); `--radius-sm/md/lg`, nav/cards 8px, badges/buttons 9999px; `--shadow-sm:0 0 8px 0 rgba(250,56,18,0.15)`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (300,400,500,600)
- scale: `--text-caption`:11px/1.5/0.2px; `--text-body`:16px/1.63; `--text-body-lg`:18px/1.56; `--text-subheading`:20px/1.43; `--text-heading-sm`:24px/1.33; `--text-heading`:36px/1.2; `--text-heading-lg`:48px/1.11/-0.025em; `--text-display`:56px/1.08/-0.025em; eyebrow 10-12px Inter 500 uppercase tracking 0.200-0.300em in Cloud Gray/Slate Mist; two-tone headline 2 lines (Frost White then Slate Mist, weight 300, -0.025em at 48px)
- icons: Google Material Symbols; ghost CTA right arrow shifts to `#fa3812` on hover; 6px `#fa3812` dot in nav logo; 6px `#34d399` live dot carrying `--shadow-sm`

## COMPONENT OVERRIDES
- btn: Ghost CTA pill only (transparent fill, 1px `#353845` border, `#f1f5f9` Inter 500 14px, 9999px radius, 10px/20px pad, right arrow shifting to `#fa3812` on hover); hero variant 16px text, 12px/28px pad
- card: Tier/Feature card `#0a0e1a` bg, 1px `#e5e7eb` hairline border, 8px radius, 32px pad; Tier card left holds `#f1f5f9` 500 16px title + `#64748b` 12px subtitle, right holds transparent pill Live Status Badge (6px `#34d399` dot with `--shadow-sm` + "Live" `#e5e7eb` 12px 500)
- other: Two-Column Body Block (1200px max, 32px gap): left stacked `#64748b` 16px labels separated by 1px `#e5e7eb` hairlines, right `#e5e7eb` 16px/1.63 prose with optional 3px left `#fa3812` callout border

## SECTIONS
- header: full-width `#020617`, 1px bottom border (`#e5e7eb` 20% opacity); left 6px `#fa3812` dot + `#f1f5f9` 16px 500 wordmark; center `#e5e7eb` 14px 500 links; right 3 `#64748b` utility icons + ghost CTA
- hero: full-bleed `#020617` ambient bg (1px `#e5e7eb` 4-8% opacity perspective grid converging center-bottom + bottom-right conic `#fa3812` glow ~15% opacity, zero images); tracked eyebrow, two-tone headline, sub-headline, large ghost CTA; optional Trust Bar ("BACKED BY" 10px 0.300em tracking `#e5e7eb` 50% opacity + 5-7 monochrome 80-120px logos at 50% opacity, 48px gaps)
- features: 3 `#0a0e1a` cards with 1px `#e5e7eb` borders
- how_it_works: 3 steps (supports Two-Column Body Block with hairline-separated label list)
- testimonials: flat `#0a0e1a` cards, 1px hairlines, Frost White + Slate Mist hierarchy
- pricing: 3 Tier Cards with Live Status Badge
- faq: hairline-divided `#020617`/`#0a0e1a` accordion rows
- cta: centered eyebrow, two-tone headline, ghost CTA pill
- footer: full-width `#020617`, 1px `#e5e7eb` top hairline, secondary links

## DO / DONT
- do: default to dark theme (`#020617`); keep surfaces flat with 1px hairlines; limit `#fa3812` to ambient conic glow, focus, hover arrow, nav dot, or 3px callout border; pair light-mode override with `#fefefe`
- dont: never use `#fa3812` as filled button background; never place hero images; never apply standard drop shadows to cards
