# THEME: Genway (Atmospheric Lavender)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: airy, serene editorial-SaaS minimalism; 60% whitespace overall, deep indigo display typography, atmospheric lavender gradient washes, soft violet-tinted card depth
- brand: fictional brand, product, and copy; forbid "Genway", its logo, trademarks, or product names; consistent BEM or fixed utility naming; English copy

## TOKENS
- light: default theme; `--primary: #0a0449` (Deep Indigo); `--secondary: #706e87` (Slate Lavender); `--bg-primary: #ffffff` (`#fefefe` where near-white needed); `--bg-secondary: #f7f6fd` (Lavender Mist); `--text-primary: #0a0449`; `--text-secondary: #706e87`; `--text-success: #2e7d32`; `--text-error: #c62828`; `--border-default: rgba(10, 1, 99, 0.08)`; `--border-error: #c62828`; `--border-success: #2e7d32`; gradient washes `#e2e0f9` -> `#cfccf5`; Two-Tone heading muted line `#a89fc7` (Soft Mauve) or `#706e87`; vivid `#6b5ee0` only as gradient endpoint or accent fill/text (never solid surface fills)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` override preserving light/dark contrast pairings
- shape: `--radius-sm: 8px` (compact cards, outline btns); `--radius-md: 12px` (feature/pricing cards); `--radius-lg: 32px` (hero content cards); `200px` circle/pill (step badges, quote chips); `--shadow-sm: rgba(4, 0, 41, 0.1) 0px 1px 8px 0px inset`; `--shadow-md: rgba(10, 1, 99, 0.4) 0px 8px 16px -10px` (elevated cards only, no shadow on flat light surfaces); borders max `1px`; `--spacing-gap: 8px`; card padding `32px` (`24-32px`); section gaps `96px`; inner max-width `1200px`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 2000`
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Geist', 'Inter', sans-serif` (Google Fonts; substitute Inter if Geist unavailable)
- scale: display `88px` Bold (`#0a0449`, `-3.52px` tracking, `0.9` lh, max 2 lines; allowed `56-88px`, display lh `<=1.0`); Two-Tone heading `36-56px` (line 1 `#a89fc7`/`#706e87`, line 2 `#0a0449` Bold); step title `20-24px` SemiBold; card title `16-20px` SemiBold; hero subhead `16-18px` Regular (`#706e87`, `1.5` lh, max-w ~600px); nav logo `16px` SemiBold; nav links/body/chips `14px` Regular (`#706e87`)
- icons: Google Material Symbols only (no inline SVGs/local icon files)

## COMPONENT OVERRIDES
- btn: Outline Action Button (`8px` radius, `1px` `#706e87` border, transparent fill, `14px` SemiBold `#0a0449`, `10px 20px` padding, no shadow); primary action button on hero/CTA; `.btn-danger` distinct in both themes
- card: Feature/Pricing cards (`#ffffff`/`#f7f6fd` bg, `12px` radius, `1px` `rgba(10,1,99,0.08)` or transparent border, `24-32px` padding, no shadow on flat light surfaces, `--shadow-md` violet-tinted shadow for elevated pricing tier); hero content cards `32px` radius
- other: Quote Chips (`200px` pill radius, `#f7f6fd`/`#ffffff` fill, `8-12px` v / `12-16px` h pad, `14px` Regular `#706e87`, no border/shadow); Step Badges (`200px` circle, `48-56px` diameter, white text on translucent white/lavender fill)

## SECTIONS
- header: minimal transparent bar (~64px h, max-w `1200px`, no bg/shadow/border); left `#0a0449` `16px` SemiBold logo; right 3 links (About, Blog, Login) in `#706e87` `14px` Regular
- hero: vertically split; top half `#ffffff` whitespace with centered `88px` Bold `#0a0449` H1 + `16-18px` `#706e87` subhead; bottom half transitions into `#e2e0f9 -> #cfccf5` violet gradient wash filling viewport with centered white-on-violet content
- features: 3 cards on light surface (`#ffffff`/`#f7f6fd`, `12px` radius, `1px` hairline, no shadow, `#0a0449` `16-20px` SemiBold title, `#706e87` `14px` Regular body)
- how_it_works: 3 numbered steps (`01`/`02`/`03`) floating on gradient wash (`32px` gap, centered, no card border/bg); `48-56px` circle badge, `20-24px` SemiBold white title, `14px` white at 80% opacity body
- testimonials: Two-Tone section heading (`36-56px` `#a89fc7`/`#706e87` + `#0a0449` Bold) + row of 2-3 pill quote chips
- pricing: 3 tiers (`12px` radius, hairline border, elevated tier uses `--shadow-md`, secondary uses Outline Action Button)
- faq: accordion or stacked Q&A; questions `#0a0449` SemiBold, answers `#706e87` Regular, hairline dividers
- cta: centered on gradient wash or `#ffffff` with lavender radial glow; `56-88px` display H1 + subhead + primary action button
- footer: minimal secondary links + logo in `#706e87` on `#ffffff`/`#f7f6fd`; no heavy borders

## DO / DONT
- do: use `#0a0449` for headlines/primary text; `#706e87` for body (never pure gray); violet-tinted `--shadow-md` on elevated cards; `60%` whitespace overall, `96px` section gaps; `8px`/`32px` anchor card radii (`12px` feature/pricing)
- dont: separate blue/teal accents (indigo is the brand color); neutral gray shadows; display headlines `<56px` or `>88px`; display lh `>1.0`; solid `#6b5ee0` fills; borders `>1px`; `#000000` pure black text
