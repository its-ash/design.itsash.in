# THEME: Generative Intelligence
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Futuristic, minimalist, intelligent Dark Tech & Cyber (2026+ AGI era) for developers and API builders; English copy only; ASCII/English class names, CSS variables, and file names.
- brand: Invent one fictional generative-AI product name and use consistently across hero, features, pricing, and footer; no lorem ipsum.

## TOKENS
- light: `--primary: #00A67E` (AI teal); `--secondary: #800080` (purple); `--bg-primary: #fefefe` (never `#FFFFFF` for surfaces; `#FFFFFF` only for text/icons on dark surfaces); `--bg-secondary: #F0F0F0`; `--text-primary: #202124`; `--text-secondary: #5F6368`; `--text-success: #188038`; `--text-error: #D93025`; `--border-default: #DADCE0`; `--border-error: #D93025`; `--border-success: #188038`; `--accent-cyan: #00FFFF`; `--accent-green: #00FF00`; `--glow-primary: 0 0 24px rgba(0,166,126,0.35)`; `--gradient-surface: linear-gradient(to bottom, #F8F8F8, #fefefe)`.
- dark: Both `@media (prefers-color-scheme: dark)` and `.dark` class (class wins, `localStorage` key `theme`); `--primary: #00C796`; `--secondary: #A855F7`; `--bg-primary: #0D0F12`; `--bg-secondary: #202124`; `--text-primary: #F0F0F0`; `--text-secondary: #9AA0A6`; `--text-success: #5BBB7B`; `--text-error: #F28B82`; `--border-default: #3C4043`; `--border-error: #F28B82`; `--border-success: #5BBB7B`; raised shadow alphas, stronger `--glow-primary`, dark `--gradient-surface` (deep near-black gradient with faint teal radial glow).
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 16px`; 1px `--border-default`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.1)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.12)`; `--spacing-gap: 1rem`; `--z-header: 90`, `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`.
- motion: `--transition-fast: 150ms ease-in-out`; `--transition-normal: 300ms ease-in-out`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; explicit transitioned properties only (never `transition: all`); wrap all `@keyframes` in `@media (prefers-reduced-motion: no-preference)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts with `preconnect`; `--font-base: 'Inter'`; `--font-mono: 'JetBrains Mono'` or `'Roboto Mono'` (code-generation demo and inline code).
- scale: fluid `clamp()` typography.
- icons: Google Material Symbols (Outlined) only; glyphs: `dark_mode`, `light_mode`, `neuro` or `auto_awesome` (logo), check icons, 5-star ratings, FAQ chevron, social icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (teal fill + `--glow-primary` on hover + soft pulse), `.btn--secondary` (ghost/outline), `.btn--danger`; `.is-loading` (border spinner or animated icon; thinking dots in CTA submit).
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`, hover `--shadow-md` + `translateY(-2px)`, `:focus-within` `--primary` border + soft glow); `.card--loading` (shimmer skeleton on hero demo panel); `.card--empty`; `.card--featured` (middle pricing tier: teal gradient/glow border, "Most popular" badge, slightly elevated desktop scale).
- other: Pure CSS in `@layer` blocks (`tokens`, `base`, `layout`, `components`, `effects`) with BEM naming; mandatory exact effect classes `.ai-generation-animation` and `.neural-network-visualization`; FAQ animates via `grid-template-rows: 0fr -> 1fr` (single-open in `script.js`); Final CTA `.input-group` replaces form with `aria-live` confirmation on success.

## SECTIONS
- header: Sticky, blurred translucent `backdrop-filter`, bottom border; logo with `neuro` or `auto_awesome` icon; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; "Get API Access" `.btn--primary`; hamburger + `--z-dropdown` below 768px.
- hero: Over `--gradient-surface`; announcement badge, H1 + AGI-era reasoning subheadline, dual CTAs ("Start Building" primary, "Read the Docs" secondary); `.ai-generation-animation` terminal panel (may keep fixed dark surface + light text in both themes as documented exception; animated gradient border; `steps()` or JS loop typing + blinking caret + completion shimmer; static accessible equivalent); `.neural-network-visualization` background (CSS pulsing dots + gradient lines or `<canvas>`, low opacity, `aria-hidden="true"`, static under reduced motion).
- features: 3 cards (advanced reasoning, developer-first API, safe/ethical AI) with glowing Material Symbol icon tiles.
- how_it_works: 3 numbered steps (`01` / `02` / `03`: get API key -> send prompt -> stream tokens) connected by animated flowing dashed data-flow line (`background-position` keyframes on repeating gradient; horizontal desktop, vertical mobile).
- testimonials: 3 quote cards with 5-star Material rating, initials-avatar circle, realistic fictional names/roles/companies.
- pricing: 3 tiers: Developer (free) / Scale (monthly price, `.card--featured` "Most popular") / Enterprise (custom), each with check-icon feature list and CTA.
- faq: 5-6 single-open accordion items (model, API, pricing, data privacy, AI safety).
- cta: Full-width gradient band with teal glow, headline, `.input-group` email capture + submit button (thinking dots loading -> success check or error), reassurance micro-copy.
- footer: Brand + tagline, 3-4 secondary link columns (Product, Company, Resources, Legal), Material Symbol social icons, copyright line.

## DO / DONT
- do: Keep `--accent-cyan` and `--accent-green` decorative only (glows, gradient stops, data-flow lines, dark terminal/code accents); use `scroll-margin-top` for sticky header.
- dont: Never use `--accent-cyan`/`--accent-green` for body text on light backgrounds; never use `transition: all`; no inline SVGs, local icons, emoji-as-icons, modals, toasts, carousels, or chat widgets.
