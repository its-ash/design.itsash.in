# THEME: Trust & Authority
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: trust-focused corporate/SaaS landing page; authoritative, compliance-driven, calm enterprise credibility
- brand: compliance automation & enterprise security SaaS platform; realistic English copy only (no lorem ipsum)

## TOKENS
- light: `--bg-primary: #f7f9fc` (professional off-white, never pure white); `--bg-secondary: #fefefe` (near-white surface); `--bg-highlight` (metric showcase cards); `--primary` (professional blue); `--secondary` (slate grey); `--text-primary`, `--text-secondary` (dark text paired to light bg); `--text-success`, `--text-error`; `--border-default`, `--border-success`, `--border-error`; `--accent-gold`, `--accent-silver` (certification badges)
- dark: deep navy `--bg-primary` / `--bg-secondary` paired with high-contrast light `--text-primary` / `--text-secondary`; swapped via variables only (`@media (prefers-color-scheme: dark)` + `.dark`)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast` (prevents sticky nav, theme toggle, FAQ accordion overlap)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `transition: var(--transition-normal)` on state changes; disable metric pulse & scroll reveal under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `Inter` for body bound to `--font-base`; confident display weight for headings
- scale: strong display heading hierarchy paired with crisp corporate body copy; tabular/clear numeric readability for uptime & client metrics
- icons: Google Material Symbols exclusively; signature glyphs: shield, lock, verified/checkmark, award

## COMPONENT OVERRIDES
- btn: `.btn` (`display: flex; align-items: center; justify-content: center; gap: 0.5rem; min-height: 44px; min-width: 44px`); `.btn-danger` visually distinct in both themes
- card: `.card`, `.metric-card` (uses `--bg-highlight`), `.pricing-tier`; `--bg-secondary` surface, subtle border & shadow; hover `translateY(-2px)`
- other: `.badge` certification chips (GDPR, SOC 2, ISO 27001) with subtle lift hover + `--accent-gold` / `--accent-silver` glow; `.faq-item` accordion (`aria-expanded`, `aria-controls`); guarantee badges & expert credential chips; before/after comparison column styled with `--text-success` for "after"

## SECTIONS
- header: sticky nav; visible dark-mode toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: headline, subheadline, primary CTA, secondary CTA, trust badge row (compliance logos: GDPR, SOC 2, ISO 27001), supporting metric
- features: 3 cards in flex row (collapses to column on mobile); each with Google Material Symbol icon, title, description
- how_it_works: 3 numbered steps in flex row -> column on mobile
- testimonials: 3+ cards with quote, name, role, expert credential badge; paired with case-study metric cards (`99.99% uptime`, `500+ enterprise clients`) featuring gentle pulse + IntersectionObserver count-up/fade-in reveal
- pricing: 3 tiers (`.pricing-tier`), middle tier highlighted ("Most Popular"), each with CTA button; optional pricing comparison modal
- faq: accessible accordion (`.faq-item`), 5+ real questions; optional FAQ search input or detail modal
- cta: final email capture form with label, input, and dedicated `aria-live` error/feedback container
- footer: secondary link groups (Product, Company, Legal, Compliance), copyright, shield/lock security badges
- extra: certificate carousel (scrollable awards/recognition badge strip with ARIA labels and keyboard controls); before/after comparison block using `--text-success`

## DO / DONT
- do: use Tailwind CDN or `@layer`/`@apply` custom CSS mapped to tokens and consistent BEM or fixed utility classes (`.btn`, `.card`, `.badge`, `.metric-card`, `.pricing-tier`, `.faq-item`); default flex containers to `align-items: center` (comment exceptions); animate stat reveal with IntersectionObserver
- dont: use pure `#ffffff` background in light mode; use raw inline SVGs or local icon files; mix naming conventions; leave placeholder/lorem ipsum copy; run pulse animations when `prefers-reduced-motion` is set
