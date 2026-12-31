# THEME: Midnight Garden Premium
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Natural Elegance & Deep Contrast (2020s Premium Botanical); dark-first deep navy (`#001F3F`) with vivid green accents (`#74C365`), layered translucent `rgba` panels, subtle interactive glow, crisp light-on-dark typography
- brand: fictional premium botanical brand; real English marketing copy only

## TOKENS
- light: `.light` class + `@media (prefers-color-scheme: light)` fallback; soft `#F6F7ED` (Praxeti White) / `#fefefe` surfaces, `#001F3F` text, `#00804C` (Book Green) accents; AA contrast-paired
- dark: default aesthetic via `.dark` / `:root`; `--primary: #001F3F` (Midnight Mirage); `--accent: #74C365` (Mantis Green); `--secondary-bg: #F6F7ED` (Praxeti White); `--spring-lime: #DBE64C`; `--book-green: #00804C`; `--nuit-blanche: #1E488F`; light text `#F6F7ED`; `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: `--radius-sm`, `--radius-md: 10px`, `--radius-lg`; `--shadow-sm`, `--shadow-md: 0 8px 32px rgba(0,31,63,0.4)`; `--spacing-gap`; fine 1px border `rgba(116,195,101,0.15)`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal: 0.3s cubic-bezier(0.4, 0, 0.2, 1)`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `DM Serif Display` (`--font-heading`) + `DM Sans` (`--font-body`)
- scale: semantic heading/body pairing driven by `--font-heading` and `--font-body`
- icons: Google Material Symbols exclusively; exception: decorative botanical SVG line-art permitted ONLY via inline SVG `<defs>`/paths using `currentColor` in a single reusable pattern/sprite block

## COMPONENT OVERRIDES
- btn: primary `#74C365` bg, `#001F3F` text, `--radius-md`; hover brightness shift + green glow `box-shadow: 0 0 20px rgba(116,195,101,0.35)`; focus ring using `--accent`; active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary` / translucent `rgba(0,31,63,0.6)` over layered backgrounds; `border: 1px solid rgba(116,195,101,0.15)`; `--shadow-md`; hover `translateY(-2px)` + glow shift
- other: Tailwind CSS (CDN/build via `@layer`/`@apply`) or custom CSS mapped to variables and `.btn`, `.card`, `.input-group`, `.section-title`; single consistent naming convention (BEM or fixed utility set)

## SECTIONS
- header: navbar with theme toggle (`aria-pressed`, `aria-label`, `localStorage` persistence)
- hero: headline, subheadline, dual CTA buttons, decorative botanical SVG art
- features: 3 cards with Material Symbols icons
- how_it_works: 3 numbered steps
- testimonials: >=3 entries (name, role, quote, avatar placeholder styling)
- pricing: 3 tiers; middle tier highlighted as "Most Popular"
- faq: >=5 questions (`<details>`/`<summary>` or ARIA accordion)
- cta: Final CTA with email capture form (`.input-group` + `aria-live="polite"`)
- footer: brand block, secondary link columns, legal row

## DO / DONT
- do: keep dark mode as default while delivering full `.light` mode; use `#fefefe` for near-white surfaces; isolate decorative botanical SVGs into one reusable `currentColor` sprite/pattern block
- dont: use pure white (`#ffffff`); use inline SVGs or local files for functional icons
