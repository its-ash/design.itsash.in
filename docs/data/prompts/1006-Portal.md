# THEME: Portal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Serene atmospheric software showcase; dusk-sky gradient hero over CSS landscape silhouette fading into `#f7f7f7` canvas, Playfair Display serif editorial headings paired with tight Inter UI, `5px` `#f7f7f7` glow-ring elevation instead of drop shadows, and single `#007aff` signal blue accent.
- brand: Invent fictional brand, product, and realistic concise English copy; never use "Portal", its logo, trademarks, or product names; Tailwind CDN utilities + `@layer components` in `style.css` (do NOT mix BEM alongside Tailwind).

## TOKENS
- light: `--color-signal-blue`: `#007aff` (`--primary`, `--text-success`, `--border-success`); `--color-ink-black`: `#000000` (`--text-primary`, `--border-strong`); `--color-graphite`: `#3e3e3e` (`--secondary`, `--text-secondary`); `--color-smoke`: `#636363` (`--text-muted`); `--color-paper-white`: `#ffffff` (`--bg-secondary`); `--color-ash-mist`: `#f7f7f7` (`--bg-primary`, `--border-default`); `--color-dusk-gradient`: `linear-gradient(180deg, #4a7ff2 0%, #7b7ed8 30%, #c98ab5 65%, #e8a87c 100%)`; `--text-error`/`--border-error`: `#ff3b30`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; near-black neutral canvas, slightly lighter dark cards, light text, softer muted text, subtle borders, adapted glow rings; `#007aff` accent hue unchanged.
- shape: max-width `1200px`; `--section-gap: clamp(80px, 10vw, 120px)`; card pad `20px`; `--spacing-gap: 10px`; spacing `4,5,6,8,10,12,14,16,20,24,36,40,45,60,80,100px`; radius `--radius-sm: 16px`, `--radius-md: 22px`, `--radius-lg: 30px`, `--radius-nav: 22px`, `--radius-card: 24px`, `--radius-image: 32px`, `--radius-button: 50px`, `--radius-badge: 50px`; shadows `--shadow-subtle: rgb(247,247,247) 0px 0px 0px 5px` (primary card/mockup glow ring), `--shadow-subtle-4: rgb(247,247,247) 0px 0px 0px 1px`, filled buttons `inset 0 1px 0 0 #ffffff, 0 0 0 1px rgba(0,0,0,0.15), 0 3px 2px 0 rgba(0,0,0,0.06)`.
- motion: `--transition-fast: 150ms ease`, `--transition-normal: 200ms ease`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-nav: 900`, `--z-dropdown: 1000`, `--z-modal: 1040`, `--z-toast: 1080`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `--font-display: "Playfair Display", Georgia, serif` (400, Perfectly Nineties sub, headings `36-48px` lh `1.0` ONLY); `--font-body`/`--font-base`: `"Inter", -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif` (400/500/600); `--font-system: -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif`; OpenType features `"blwf", "cv03", "cv04", "cv09", "cv11"` on display and body.
- scale: `--text-micro: 10px`, `--text-caption: 12px`, `--text-body-sm: 14px`, `--text-body: 16px` (Inter body `14-16px`, lh `1.30-1.35`, tracking `-0.02em`), `--text-heading-sm: 18px`, `--text-heading: 36px`, `--text-display: 48px`.
- icons: Material Symbols Outlined only; no raw inline SVGs or local icons.

## COMPONENT OVERRIDES
- btn: Every button `50px` pill radius; Hero Pill (`#ffffff` bg, `#000000` text, `14px 24px` pad, Inter 600 `14-16px`, no border, hero only); Ghost Pill (transparent, `1.5px` border, `12px 22px` pad, Inter 500 `14-16px`, white on hero, black on light); Primary Action (`#007aff` bg, `#ffffff` text, Inter 600 `14-16px`, inset highlight shadow, all non-hero primary CTAs); `.btn--danger` (`#ff3b30` distinct in both themes).
- card: `#ffffff` bg, `22-30px` radius (`--radius-card: 24px`), `20px` pad, `0 0 0 5px #f7f7f7` glow ring instead of drop shadows.
- other: Floating Navigation Capsule (`22px` radius, `#ffffff` bg, `1px` border, `5px #f7f7f7` glow ring, `16-24px` margin, not full-width); "Most popular" pill badge (`50px` radius).

## SECTIONS
- header: Floating Navigation Capsule; left `40px` blue-to-violet gradient circle brand icon + Inter 600 `18px` `#000000` wordmark; right Inter 500 `14px` `#000000` links (`8px` h / `4px` v pad, hover opacity `0.6` `200ms`) + theme toggle.
- hero: Full-bleed `--color-dusk-gradient` bg; CSS-only shapes/gradients bottom landscape silhouette (no images/SVGs); Playfair Display 400 white headline (`48px` desktop / `36px` mobile, lh `1.0`), Inter 400 `16px` white/light body; Hero Pill + white-outline Ghost Pill; white `22-30px` device mockup card w/ `5px` glow ring showing fictional product UI (project cards + status badges) overlapping bottom silhouette.
- features: 3 cards (`3` col desktop, `2` tablet, `1` mobile), `22-30px` radius, `20px` pad, `5px` glow ring, Material Symbol icon, Inter 600 `16-18px` `#000000` title, Inter 400 `14-16px` `#3e3e3e` body.
- how_it_works: 3 flex steps with generous spacing (no dense grids), `#007aff` numbered circular badge, Inter 600 `16-18px` `#000000` title, Inter 400 `14-16px` `#3e3e3e` desc.
- testimonials: Stacked editorial quotes (not card grid), centered `640-720px` max-width column; Inter 400 `18px` `#3e3e3e` quote (lh `1.35`), Inter 500 `14px` `#000000` attribution + Inter 400 `14px` `#636363` role, Material Symbol avatar.
- pricing: 3 cards (`3` col desktop, `1` mobile), `22-30px` radius, `20px` pad, `5px` glow ring; middle tier highlighted w/ `#007aff` border or badge + "Most popular" `50px` pill; Inter 600 `36px` `#000000` price, Inter 400 `14px` `#636363` billing note, Material check features; Primary Action btn on highlighted tier, Ghost btn on others.
- faq: Single-column accordion (`720px` max-width) via native `<details>`/`<summary>`, Inter 500 `16px` `#000000` Q, Inter 400 `14px` `#3e3e3e` A.
- cta: Centered editorial block on `#f7f7f7` canvas; Playfair Display 400 `36px` `#000000` headline (lh `1.0`), Inter 400 `16px` `#3e3e3e` body, 1 Primary Action + 1 Ghost btn.
- footer: Wrapping flex row; brand mark, secondary links (Product, Pricing, FAQ, Contact, Privacy, Terms), copyright in Inter 400 `14px` `#636363`.

## DO / DONT
- do: Use Tailwind CDN utilities + `@layer components` in `style.css`; keep `#007aff` as sole functional accent (`#ff3b30` errors/danger only); use `5px #f7f7f7` glow ring instead of drop shadows; round cards/images to `22-30px` (`32px` img) and buttons to `50px`.
- dont: No BEM classes alongside Tailwind; no second chromatic accent; no Playfair Display on body/captions/buttons/labels; no sharp corners <16px on cards or <50px on buttons; no black text directly on chromatic/gradient backgrounds; no images/SVGs for hero landscape silhouette.
