# THEME: ALIGNE
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: High-contrast editorial fashion atelier; full-bleed natural-light urban photography (~70% viewport), sharp 0px geometry, uppercase monospace chrome, wide-tracked condensed display headings
- brand: Invent fictional brand name, product, and English copy; never use "ALIGNE" or any real brand name, logo, trademark, or product name

## TOKENS
- light: `--color-warm-charcoal: #24170f` (`--primary`, `--border-default`, `--text-secondary`, dark bands, nav/footer on light); `--color-soft-black: #151515` (`--text-primary`, body, headings, general borders, links); `--color-pure-white: #ffffff` (card surfaces, text on dark bands, spec canvas; use `#fefefe` where near-white canvas needed); `--color-ash-gray: #ececec` (`--secondary`, `--bg-secondary` alternating sections); `--color-signal-blue: #0073ff` (badge borders/text only); semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`; pair light bg with dark text, `#24170f` with `#ffffff`
- dark: swap `--bg-primary` to `#24170f`, `--text-primary` to `#ffffff`, `--border-default` to `#ffffff`; keep `--color-signal-blue` (`#0073ff`) unchanged
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--shadow-sm: none`; `--shadow-md: rgba(0,0,0,0.15) 0px 2px 10px 0px`; `--spacing-gap: 20px`; spacing scale 4, 8, 12, 16, 20, 24, 32, 36, 40, 56, 60, 80, 100px; max-width 1200px, section gap 64px, card padding 20px, element gap 20px; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'JetBrains Mono', 'IBM Plex Mono', 'Space Mono', monospace` (GT America Mono substitute); `--font-display: 'Bebas Neue', 'Oswald', 'Barlow Condensed', sans-serif` (Nimbus Sans Extended substitute); uppercase for all UI text; Tailwind CSS (`@layer`/`@apply`) or clean CSS mapping to tokens
- scale: `--text-caption` 10px (lh 1.6, ls 0.93px); `--text-body` 14px (lh 1.7, ls 0.88px); `--text-heading-sm` 24px (lh 1.28, ls 0.24px); `--text-heading` 40px (lh 1.13, ls 4px); `--text-display` 60px (lh 1.07, ls 7.98px)
- icons: Google Material Symbols/Icons; tiny monochrome white product silhouettes on dark category banners; Instagram icon `#ffffff` ~20px; quick-add `+` glyph `#151515` ~16px

## COMPONENT OVERRIDES
- btn: Primary CTA filled `#24170f` bg, `#ffffff` text, 0px radius, 17px 40px padding, mono 12px weight 500, ls 0.067em, uppercase, no shadow; Ghost Outline transparent bg, 1px `#ffffff` border, `#ffffff` text, 0px radius, 17px 40px padding, same typography (on dark imagery)
- card: Product Card full-bleed photo (0px radius, no border, no card chrome), name mono 12px weight 500 `#151515`, inline 'NEW IN' badge, price mono 12px weight 400 `#151515`, bottom-right `+` glyph (no bg/border); Feature Card image + title + description, sharp edges, no shadow/radius; Instagram Grid Card full-bleed square/portrait 0px radius, `#ffffff` Instagram icon ~20px bottom-left, no text/border
- other: Section Header two-tier (mono 10px ls 0.093em `#151515` uppercase eyebrow over display 40px weight 700 ls 4px `#151515`); 'NEW IN' badge 1px `#0073ff` border, `#0073ff` text, 0px radius, 5px 10px padding, mono 10px weight 500 ls 0.093em uppercase

## SECTIONS
- header: transparent top nav bar over hero; logo mark far left; nav links far right (SHOP, DISCOVER, currency selector, LOGIN, CART with count) in mono 11px weight 500, ls 0.071em, uppercase; `#ffffff` on dark hero / `#151515` on light sections
- hero: full-bleed editorial photo spanning viewport width; centered overlay headline in `--font-display` 60px weight 700, ls 8px, `#ffffff`, uppercase; ghost outline button below; no gradients or overlays
- features: 3 cards with image, title, description; sharp 0px edges, no shadow
- how_it_works: 3 steps with number, title, description; monospace labels
- testimonials: flat quote cards with author name and role, no shadow
- pricing: 3 tiers with feature lists and CTA buttons; middle tier highlighted with `#24170f` warm charcoal border
- faq: accordion questions with smooth CSS expand/collapse transitions
- cta: dark `#24170f` band with headline and primary CTA button
- footer: `#ffffff` background, 3-column link layout (EXPLORE, CUSTOMER CARE, FOLLOW) plus copyright; column title display 16px weight 700, ls 1.6px, `#151515`, uppercase; links mono 12px weight 400, `#151515`, 8px row gap
- extra: Category Split Banner (`#24170f` bg, 2 large side-by-side images with centered small white product silhouette icon on each); Instagram Grid Card strip

## DO / DONT
- do: 0px radius on all components; display font ls >=4px at 40px+; monospace for all body, nav, button, badge, price; `#24170f` filled primary CTA with `#ffffff` text; reserve `#0073ff` strictly for 'NEW IN' badge borders/text; full-bleed high-contrast natural-light urban photography (~70% viewport); uppercase UI text
- dont: no radius >0px; no sans-serif body font; no button colors beyond `#24170f` filled or transparent/white-border ghost; no tracking <0.01em on monospace body; no `#0073ff` on anything larger than a badge; no card shadows, floating panels, elevated modals, gradients, overlays, lifestyle staging props, text on product photos, or decorative illustrations
