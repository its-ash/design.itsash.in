# THEME: Luxury Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Haute Couture & Fashion Editorial; refined, calligraphic, script-based; typography IS the design (minimal to zero photography; oversized glyphs, numerals, hairline rules, calligraphic flourishes act as imagery)
- brand: Original English haute-couture editorial atelier/brand voice; no lorem ipsum

## TOKENS
- light: `--primary: #0A0A0A` (Jet Black); `--secondary: #D4AF37` (Champagne Gold); `--bg-primary: #FAF0E6` (Soft Ivory); `--bg-secondary: #fefefe` (never `#FFFFFF` on light backgrounds/cards); `--text-primary: #0A0A0A`; `--text-secondary: #333333` (Charcoal); `--text-success: #1B5E20`; `--text-error: #8E1B2F`; `--border-default: rgba(10,10,10,0.15)`; `--border-error: #8E1B2F`; `--border-success: #1B5E20`; `--gold-text: #8C6D1F` (mandatory accessible gold text token in light mode); theme extras: `--gold: #D4AF37`, `--burgundy: #4A0020` (Deep Burgundy), `--platinum: #E5E4E2`, `--blush: #F5E6E0`, `--ivory: #FAF0E6`, `--ink: #0A0A0A`, `--charcoal: #333333`
- dark: `--primary: #FAF0E6`; `--secondary: #D4AF37`; `--bg-primary: #0A0A0A` (Jet Black); `--bg-secondary: #333333` (or `#0A0A0A` with gold hairline borders); `--text-primary: #FAF0E6`; `--text-secondary: #E5E4E2` (Platinum); `--text-success: #81C784`; `--text-error: #E57373`; `--border-default: rgba(245,240,230,0.18)`; `--border-error: #E57373`; `--border-success: #81C784`; `--gold-text: #D4AF37` (~9.4:1 on dark); `#FFFFFF` reserved for dark-mode display text / high-key accents; set `html` bg in CSS per scheme to prevent flash; `localStorage` key `theme`
- shape: sharp couture edges `--radius-sm: 0px; --radius-md: 2px; --radius-lg: 4px`; `--shadow-sm: 0 2px 12px rgba(10,10,10,0.06)`; `--shadow-md: 0 12px 32px rgba(10,10,10,0.12)` (prefer gold hairlines over shadows in dark mode); `--spacing-gap: 1.5rem`; breakpoints 768px, 1024px; `--z-dropdown: 100; --z-modal: 1000; --z-toast: 2000`
- motion: `--transition-fast: 150ms; --transition-normal: 350ms; --ease-standard: cubic-bezier(0.19, 1, 0.22, 1)`; `IntersectionObserver` scroll-triggered reveals (`.is-visible`, fade + `translateY(24px -> 0)` + optional letter-spacing settle, visible without JS); CSS-only gold gradient shimmer sweep (`background-clip: text`) on hover; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Playfair Display', serif` (400-900 + italic); `--font-base: 'Cormorant', serif` (300-600 + italic); `--font-script: 'Great Vibes', cursive` (400, single overlapping accent words with ligatures only, never full sentences); `--font-label: 'Jost', sans-serif` (100-600, supplies 100-200 ultra-thin range)
- scale: display `clamp(3rem, 10vw, 12rem)` (8-12vw desktop), `line-height: 0.9-1.1`, `letter-spacing: -0.05em` to `-0.02em`, guarded with `max-width: 100%` + `overflow-wrap: break-word` (`overflow-x: clip` on `body` only as final guard); eyebrow labels `0.75-0.875rem`, uppercase, `letter-spacing: 0.2em-0.3em`; body `1.05-1.25rem`, `line-height: 1.6-1.8`; mandatory 100/200 ultra-thin vs 800/900 ultra-bold contrast per major section; outline typography (`-webkit-text-stroke: 1px var(--gold)`) at `>=3rem` only (`#0A0A0A` fill + gold stroke in light; transparent or `#FFFFFF` fill + gold stroke in dark)
- icons: Google Material Symbols only (`light_mode`/`dark_mode`, `close`, `check`, chevron); no inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `--font-label` uppercase `letter-spacing: 0.15em`; `.btn--primary` (solid ink + gold shimmer sweep hover), `.btn--outline` (`1px` gold border, transparent bg), `.btn--danger` (burgundy/crimson family, distinct in both themes), `.btn--ghost`; gold `:focus-visible` ring
- card: `1px var(--border-default)` hairline, `--radius-md`; hover `translateY(-2px)` + gold top hairline via `::before`; focus-within gold border; variants `.card--feature`, `.card--step`, `.card--testimonial`, `.card--pricing`, `.card--pricing--featured` (equal-height stretched flex cards permitted with CSS comment); define `.card--skeleton` shimmer + empty state
- other: `.input-group` with gold focus ring; `.modal` "Request a Private Consultation" at `--z-modal` with body scroll lock; Tailwind CDN for layout/spacing utilities only, strict BEM in `style.css`

## SECTIONS
- header: slim fixed bar; script or Playfair wordmark; anchor links (Features, Process, Testimonials, Pricing, FAQ, Contact) with gold shimmer hover + smooth scroll; theme toggle; mobile menu at `--z-dropdown`
- hero: `min-height: 100svh` (`100vh` fallback); eyebrow flanked by gold hairlines; stacked composition: line 1 Playfair 800/900, line 2 stroked outline word (`>=3rem`), line 3 Great Vibes overlapping via negative margin; Cormorant 300 subcopy; primary + outline CTAs; animated scroll cue; staggered load-in reveal
- features: reused header pattern (eyebrow + display title + lede); 3 `.card--feature` items with Material icon inside thin gold ring (or oversized decorative glyph), Playfair title, Cormorant copy
- how_it_works: 3 `.card--step` items with oversized Jost 100 numerals (~6-10vw, stroked or gold) connected by gold hairline (horizontal desktop, vertical mobile)
- testimonials: 3 `.card--testimonial` quotes with oversized decorative gold quotation glyph (`aria-hidden`), Cormorant italic quote, attribution, optional filled Material star rating with `aria-label` (static grid preferred)
- pricing: 3 `.card--pricing` tiers; middle `.card--pricing--featured` with 1-2px gold border, slight elevation/scale, label-style "Most Popular" badge, `.btn--primary` (others `.btn--outline`); `check` Material icons; optional billing toggle with `aria-pressed` group
- faq: 5-6 items (`<button aria-expanded aria-controls>` or `<details>/<summary>`) with rotating 180deg Material chevron + CSS `grid-template-rows: 0fr -> 1fr` animation
- cta: inverted band (light mode: `#0A0A0A` bg; dark mode: Deep Burgundy `#4A0020` bg; both with ivory/gold type); huge display line + script accent; email capture form (loading -> inline Material check success in `aria-live="polite"`); secondary button opens consultation modal
- footer: brand wordmark, link groups (Atelier, Support, Legal), social links (text or Material icons) with shimmer hover, dynamic JS copyright year, hairline top border

## DO / DONT
- do: restrict raw `#D4AF37` in light mode to borders, hairlines, `>=3rem` strokes, and large icons; use `--gold-text` (`#8C6D1F`) for readable light-mode gold text; mix 100/200 and 800/900 weights per section
- dont: use `#FFFFFF` for light backgrounds/cards, full sentences in Great Vibes, or small `<3rem` stroked outline text
