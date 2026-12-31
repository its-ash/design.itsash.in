# THEME: Tenor Sans Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typography-Driven; refined editorial sans for minimalist brands, narrow proportions, contemporary web; type is the ONLY visual material (zero photography, zero illustration, zero decorative imagery); hierarchy via scale (`clamp()`), case, tracking, leading, and color blocks only
- brand: invent 1 coherent minimalist brand (e.g., type foundry or editorial design tool); refined, confident, concise editorial English copy; no lorem ipsum

## TOKENS
- light: `--primary: #FFFFFF` (reserved ONLY for text on dark surfaces and oversized display text >= 48px on terracotta panels); `--secondary: #E67D54` (terracotta hero/CTA panels, buttons, highlights, oversized numerals); `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #F5EFE8` (warm paper); `--text-primary: #1C1714`; `--text-secondary: #6E6259`; `--accent-ink: #B84A22` (darkened AA terracotta for accent text on light); `--text-success: #2E7D4F`; `--text-error: #B3261E`; `--border-default: #E5DCD3`; `--border-success: #2E7D4F`; `--border-error: #B3261E`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` key `theme`, applied in first statements of `script.js`); `--bg-primary: #171210`; `--bg-secondary: #221B15`; `--text-primary: #F5F0EA`; `--text-secondary: #A89A8D`; `--border-default: #3B3129`; `--accent-ink: #F0A987`; keep `--secondary: #E67D54`; re-tuned success/error for AA
- shape: `--radius-sm: 4px`; `--radius-md: 10px`; `--radius-lg: 20px`; soft warm-tinted `--shadow-sm`, `--shadow-md`; `--spacing-gap: 1.5rem`; max-width ~1200px container; `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional `IntersectionObserver` fade-up only enhances (content visible without JS); `prefers-reduced-motion: reduce` disables transforms, animations, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `'Tenor Sans', sans-serif` (`--font-base`, Google Fonts `family=Tenor+Sans&display=swap` + `preconnect`); 1 family, single weight (400) across entire page; never fake hierarchy with `font-weight`
- scale: display (`>= 48px`) `--tracking-display: -0.04em`, `--leading-display: 0.9`, strictly left-aligned; body `line-height: 1.6; letter-spacing: 0` (never apply 0.9 leading to paragraphs); small labels/eyebrows uppercase with `0.12em`-`0.2em` tracking; hero `h1` `clamp(3rem, 9vw, 8rem)`
- icons: Google Material Symbols ligature stylesheet only (`menu`, `dark_mode`, `light_mode`, `check`, `expand_more`); no inline SVGs, local icon files, or emoji as icons

## COMPONENT OVERRIDES
- btn: uppercase label with positive tracking; primary `background: var(--secondary)` with dark ink `#1C1714` text (AA in both themes; hero primary CTA uses ink fill + white text, ghost uses ink border/text); secondary/ghost transparent + `--border-default`; focus `box-shadow` ring via `--accent-ink`; active `scale(0.97)`; loading CSS border-spinner (`aria-busy="true"`); `.btn-danger` distinct if destructive action added
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border highlight; `.card--featured` accent border + badge + elevation; `.skeleton` shimmer keyframes + empty state (Material Symbol + guidance)
- other: Tailwind CSS (CDN) or clean custom CSS via `@layer`/`@apply`; `.input-group` focus ring via `--accent-ink`, `novalidate` JS validation on submit & blur with custom messages in `aria-live="polite"`; `.faq__trigger` (`<h3><button aria-expanded aria-controls>`) + `role="region"` panels via pure CSS + rotating `expand_more`; `scroll-margin-top` on sections

## SECTIONS
- header: sticky; Tenor Sans wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), `dark_mode`/`light_mode` toggle, CTA; collapses <768px to `menu` hamburger + `--z-dropdown` drawer
- hero: full-height terracotta `#E67D54` panel (`min-height: 90vh`); signature 2D typographic composition: white `#FFFFFF` `h1` (`clamp(3rem, 9vw, 8rem)`), `-0.04em` tracking, `0.9` leading, strictly left-aligned, block centered and ~50% width; uppercase eyebrow; supporting copy & CTAs in dark ink `#1C1714` (ink-filled primary + ink-bordered ghost)
- features: eyebrow + display title + 3 cards in wrapping flex (`flex: 1 1 300px`), Material Symbol icon, title, copy
- how_it_works: 3 steps with oversized display numerals `01 / 02 / 03` in accent color, title + copy (row desktop, column mobile)
- testimonials: 2-3 quote cards; oversized typographic quotation mark as visual element, large Tenor Sans quote, name/role attribution
- pricing: 3 tier cards (equal-height `stretch` justified); middle tier featured; display-treated price, `check` feature list, 1 CTA per tier
- faq: 4-6 real Q&As in pure-CSS accordion
- cta: terracotta panel mirroring hero (white display headline >= 48px, ink body text); email capture form with loading -> success submit state
- footer: `--bg-secondary`; wordmark, 2-3 secondary link groups (real anchors where applicable, `href="#"` only for destination-less legal/meta), copyright, back-to-top link

## DO / DONT
- do: enforce intentional contrast exception ONLY for `#FFFFFF` on `#E67D54` (~2.8:1) oversized display text >= 48px in hero/final-CTA; use `#1C1714` for all body/buttons on terracotta and `--accent-ink` for accent text on light/dark bgs; use BEM (`.card--featured`, `.pricing__tier`, `.faq__trigger`)
- dont: add photos, illustrations, decorative imagery, inline SVGs, emoji icons, multiple fonts, or fake bold weights; apply `0.9` line-height to body copy; use `#ffffff` page bg
