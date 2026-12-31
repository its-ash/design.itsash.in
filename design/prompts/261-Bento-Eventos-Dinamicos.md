# THEME: Bento Eventos Dinâmicos
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dynamic, organized, engaging bento-grid event discovery and ticketing; 2026+ live experiences
- brand: Bento Eventos Dinâmicos; all user-facing copy in English

## TOKENS
- light: `--primary: #8A2BE2` (Vibrant Purple); `--secondary: #FF8C00` (Vibrant Orange); `--accent-lime: #32CD32`; `--accent-blue: #00BFFF`; `--accent-pink: #FF00CC`; `--bg-primary: #fefefe`; `--bg-secondary: #F0F0F0`; `--text-primary: #333333`; `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; pair light bg with dark text and vice versa
- dark: deep charcoal backgrounds derived from `#333333`; vibrant purple/orange/lime/blue/pink accents adjusted for WCAG contrast; selectors `@media (prefers-color-scheme: dark)` and `.dark`
- shape: `--radius-sm`; `--radius-md: 10px`; `--radius-lg`; `--shadow-sm`; `--shadow-md: 0 4px 10px rgba(0,0,0,0.08)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`; `--transition-normal: 0.4s ease-in-out`; `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `Montserrat` (headings and body) via Google Fonts `<link>`, bound to `--font-base`
- scale: `--font-base` hierarchy across hero headline, section titles, card titles, and body copy
- icons: Google Material Symbols only; minimalist category glyphs (`music`, `sports`, `arts`, `food`, `tech`, `comedy`), UI controls, stars, and social icons

## COMPONENT OVERRIDES
- btn: primary CTA uses `--primary` with white text; secondary CTA uses `--secondary`; `.btn-danger` visually distinct in light and dark themes
- card: `.card`, `.bento-event-card`, `.event-image`, `.event-detail-hover`; `--bg-secondary` or `--bg-primary` surfaces, `--radius-md`, `--shadow-sm`; hover shifts elevation + `translateY(-2px)` and reveals `.event-detail-hover` overlay (date, venue, price, "Get Tickets" link) via `var(--transition-normal)`
- other: Flexbox-first layout defaulting to `align-items: center` unless justified; custom CSS (optional Tailwind `@layer`/`@apply`) mapped to CSS variables with consistent BEM naming (e.g. `.bento-event-card__image`, `.bento-event-card--featured`)

## SECTIONS
- header: semantic nav with brand and visible theme toggle (`aria-pressed`, `aria-label`)
- hero: live-events headline, subheadline, primary CTA ("Explore Events") + secondary CTA, mini bento grid of 3-4 event teaser cards with category icons; collapses to single column on mobile
- features: 3 cards (Smart Discovery, Seamless Ticketing, Social Sharing) with Google Material Symbols
- how_it_works: 3 numbered steps with icons and connecting visual flow
- testimonials: 3 quotes with names/roles and star ratings via Google Material Symbols
- pricing: 3 tiers (Free, Pro, VIP); highlighted middle tier using `--primary`
- faq: 5-6 accordion items with relevant English event/ticketing copy
- cta: full-width vibrant gradient band (`#8A2BE2` purple to `#FF8C00` orange), white text, high-contrast button, optional newsletter signup
- footer: brand, secondary link columns (Discover, Company, Support), Google Material Symbols social icons, newsletter signup form, copyright

## DO / DONT
- do: write polished English copy for every section; collapse bento grid cleanly on tablet/mobile with zero horizontal overflow; switch themes without HTML restructuring
- dont: never use pure `#ffffff` for `--bg-primary`; never use raw inline SVGs or local icon files; never use lorem ipsum or mix BEM naming conventions
