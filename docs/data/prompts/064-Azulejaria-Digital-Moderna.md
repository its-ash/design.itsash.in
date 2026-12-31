# THEME: Azulejaria Digital Moderna
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Brazilian Art & Technology; vibrant, geometric, modular, dynamic, artistic, heritage-meets-digital; collaborative digital art platform inspired by Brazilian modernist azulejo tilework (Cultural & Heritage)
- brand: English copy throughout (translate Portuguese concepts; Portuguese proper nouns permitted only as brand names); strictly BEM naming (`.btn--primary`, `.card--feature`, `.azulejo-grid__tile`) integrating canonical `.azulejo-grid`, `.geometric-module`, `.pattern-rotate-hover`

## TOKENS
- light: `--primary: #0047AB` (Cobalt Blue); `--secondary: #FFD700` (Sun Yellow); `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #F0F0F0` (Light Gray); `--text-primary: #000000`; `--text-secondary: #6C757D` (Medium Gray); `--text-success: #2ECC40` (Emerald Green); `--text-error: #FF6F61` (Coral Red); `--border-default: #E0E0E0`; `--border-error: #FF6F61`; `--border-success: #2ECC40`; `--accent-yellow: #FFD700`; `--accent-green: #2ECC40`; `--accent-coral: #FF6F61`
- dark: mandatory override of source light-only spec under `@media (prefers-color-scheme: dark)` and `.dark` (`localStorage` + header toggle): `--bg-primary: #0B1220`; `--bg-secondary: #16233D`; `--text-primary: #F0F0F0`; `--text-secondary: #A8B3C5`; `--primary: #4D8DFF` (lightened cobalt); `--border-default: #2A3A5C`; retain yellow/green/coral accents adjusted for WCAG AA 4.5:1 text contrast
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm`, `--shadow-md` (soft, cobalt-tinted); `1px solid #E0E0E0` baseline borders; `--spacing-gap`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 0.15s ease-in-out`, `--transition-normal: all 0.3s ease-in-out`, `--ease-standard: ease-in-out`; staggered Hero tile entrance; scroll "assembly" reveal via `IntersectionObserver` toggling a CSS class; `.pattern-rotate-hover` rotates tile and swaps pattern/color on hover; `prefers-reduced-motion` disables rotation and assembly animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (weights 400-800) bound to `--font-base: 'Inter', sans-serif`
- scale: headings heavier weights (600-800), tighter letter-spacing; body 400/500
- icons: Google Material Symbols only (Rounded style recommended; fulfills source "vector icons" rule; no inline SVGs)

## COMPONENT OVERRIDES
- btn: `.btn` BEM modifiers: `.btn--primary` (cobalt bg, white text), `.btn--secondary` (light bg, cobalt border + text), `.btn--danger` (coral `#FF6F61`, distinct in both themes), `.btn--loading`
- card: `.card` BEM modifiers (`.card--feature`, `.card--pricing`, `.card--testimonial`, `.card--highlight`, `.card--skeleton`); `.card--feature` swaps tile pattern/color on hover via `.pattern-rotate-hover`
- other: `.azulejo-grid` (CSS Grid permitted where true grid is semantically required), `.geometric-module` (individual tile), `.pattern-rotate-hover`; all azulejo tile patterns built exclusively with CSS gradients (`repeating-linear-gradient`, `conic-gradient`, `radial-gradient`)

## SECTIONS
- header: sticky flex row with geometric CSS logo mark + wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon theme toggle; mobile hamburger (`aria-expanded`) collapsing nav to column; subtle shadow on scroll
- hero: 2-part flex layout (copy + visual); headline + subheadline on composing collaborative azulejo art; primary CTA "Start Creating" + secondary CTA "Explore the Gallery"; visual: `.azulejo-grid` of `.geometric-module` CSS-gradient tiles (cobalt, yellow, green, coral) with staggered entrance and `.pattern-rotate-hover`; optional stats strip (artists, tiles composed, exhibitions)
- features: `.azulejo-grid` 3 cols to 1 col mobile; Material icon inside geometric tile badge, title, description: Modular Tile Canvas, Real-Time Collaboration, Living Heritage Pattern Library; hover swaps pattern/color + lift
- how_it_works: 3 numbered geometric modules (`01`/`02`/`03`) with connecting visual rhythm and staggered scroll assembly reveal: Choose Your Grid, Compose & Collaborate, Publish & Exhibit
- testimonials: 3 semantic `figure`/`blockquote`/`figcaption` quote cards; pure CSS geometric initial avatars (tile with initials, alternating accent colors, no photo assets); name + role (digital artist, museum curator, art educator)
- pricing: 3 equal-height tiers: Artist (Free), Collective (`.card--highlight` with "Most Popular" badge, accent border, slight elevation, `.btn--primary`), Institution (pro); monthly price + billing note, Material `check` feature list, `.btn--secondary` on non-featured tiers
- faq: 5-6 real Q&As (collaboration, licensing, heritage patterns, exporting artwork, teams/institutions) with rotating Material chevron
- cta: full-bleed cobalt band with subtle CSS azulejo pattern overlay + slowly rotating decorative `.geometric-module` tiles; headline + single high-contrast CTA (light text/button on dark cobalt)
- footer: multi-column: brand + tagline; secondary link groups (Platform, Company, Resources, Legal: About, Gallery, Pattern Library, Licensing, Press, Privacy, Terms); newsletter `.input-group` with validation + loading/success/error states; Material Symbol social links; copyright with current year

## DO / DONT
- do: build all azulejo patterns exclusively with pure CSS gradients; keep CSS Grid strictly for true grid layouts like `.azulejo-grid`; maintain strict BEM with canonical `.azulejo-grid`, `.geometric-module`, `.pattern-rotate-hover`
- dont: do not use `#ffffff` (always `#fefefe`); do not use external image assets for patterns or avatars; do not use inline SVGs; do not omit Dark Mode
