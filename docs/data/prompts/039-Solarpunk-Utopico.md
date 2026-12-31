# THEME: Utopian Solarpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: optimistic, green, futuristic-organic near-future sustainable utopia; sunlit garden city feel; Daylight Garden (light) / Night Garden (dark)
- brand: invent optimistic English brand (e.g. "Evergrow"); all copy, comments, labels, and BEM class names in English

## TOKENS
- light: Daylight Garden: `--primary: #2D6A4F` (Verdant Green); `--secondary: #FFB703` (Solar Gold); `--accent-sky: #219EBC`; `--accent-lavender: #C7B8EA`; `--bg-primary: #FFF8E7` (Warm White, never `#ffffff`; stark fallback `#fefefe`); `--bg-secondary: #F2F8E8` (Pale Botanical); `--text-primary: #1B4332`; `--text-secondary: #6B4226`; `--text-success: #2D6A4F`; `--text-error: #C1440E` (Terracotta); `--border-default: #52B788` (Moss); `--border-success: #52B788`; `--border-error: #C1440E`; `--gradient-sky: linear-gradient(180deg, #87CEEB, #FFF8E7)`; `--glass-bg: rgba(255,248,231,0.6)`
- dark: Night Garden (mandatory override despite source "Dark: No"): `--primary: #52B788`; `--secondary: #FFB703`; `--accent-sky: #6FC6E5`; `--accent-lavender: #C7B8EA`; `--bg-primary: #0C2016`; `--bg-secondary: #143524`; `--text-primary: #FFF8E7`; `--text-secondary: #A9C6AE`; `--text-success: #52B788`; `--text-error: #FF9E6B`; `--border-default: #3E7A5A`; `--border-success: #52B788`; `--border-error: #FF9E6B`; `--gradient-sky: linear-gradient(180deg, #0F2B3D, #0C2016)`; `--glass-bg: rgba(20,53,36,0.55)`
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 20px` (20px+ curved glass panels); `--spacing-gap: 1.5rem`; `--shadow-sm: 0 4px 12px rgba(45,106,79,0.10)`; `--shadow-md: 0 8px 24px rgba(45,106,79,0.15)`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`; 2px `--border-default` organic vine borders with `::before`/`::after` flourishes; subtle `repeating-radial-gradient` living-architecture section textures
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes solar-pulse` (4s ease-in-out infinite); `@keyframes leaf-drift` (8-10 `span.leaf` particles); reduced-motion disables `solar-pulse`, leaf drift, shimmer, smooth scroll, accordion animation

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'Nunito', sans-serif` (400, 600, 700, 800, 900) for headings and body
- scale: fluid `clamp()` headings; breakpoints ~640px, 768px, 1024px
- icons: Google Material Symbols Rounded: `eco`, `solar_power`, `recycling`, `volunteer_activism`, `energy_savings_leaf`, `water_drop`, `check_circle`, `expand_more`, `close`, `format_quote`, `light_mode`, `dark_mode`, `spa`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Verdant Green bg, Warm White text); `.btn--secondary` (Solar Gold bg, dark `--text-primary` text); `.btn--ghost` (transparent, 2px Moss border); `.btn--danger` (Terracotta bg, white text)
- card: `.card` (`--bg-secondary`, 2px `--border-default`, `--radius-lg`, `--shadow-sm`, hover `--shadow-md`/`translateY(-2px)`, `:focus-within` highlights border to Solar Gold); BEM exclusively; custom CSS organized with `@layer reset, base, components, utilities`
- other: curved glass panels (`backdrop-filter: blur(8px)`, `var(--glass-bg)`, `border-radius: 20px+`); Join modal (name + email, ~1.2s loading spinner -> `check_circle` success or field errors)

## SECTIONS
- header: `eco` in Moss circle + wordmark, anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, compact `.btn--primary`; becomes curved glass panel on scroll; mobile hamburger at `--z-dropdown`
- hero: near-full-viewport over `var(--gradient-sky)` + `background-blend-mode: overlay`; pulsing CSS radial Solar Gold sun disc (`solar-pulse`); 8-10 CSS/Material Symbol `span.leaf` particles (`aria-hidden="true"`); curved glass panel with eyebrow, H1, subhead, `.btn--primary` "Join the Community" (opens modal) + `.btn--ghost` "Explore How It Works"
- features: eyebrow + H2 + lede; 3 `.card--feature` (Moss circle icon badge with `solar_power`/`recycling`/`volunteer_activism`, H3, paragraph)
- how_it_works: 3 `.step` items connected by CSS vine (gradient line + leaf nodes; vertical vine mobile); gold 01/02/03 badges, Material Symbol, H3, description
- testimonials: 3 `.card--testimonial` (`format_quote`, quote, CSS avatar circle on Moss/Gold/Lavender backgrounds with initials, name, role)
- pricing: 3 tiers: "Seedling" (free), "Grove" (featured: Solar Gold "Most Popular" pill, `--shadow-md`, slight desktop elevation, `.btn--primary`), "Canopy"; `check_circle` lists; non-featured `.btn--ghost`; all CTAs show loading state then open Join modal
- faq: 5-6 `<details>`/`<summary>` items inside curved glass or vine-bordered panel; `expand_more` rotation
- cta: full-width `var(--gradient-sky)` panel with curved glass card; H2, copy, `.btn--primary` "Join the Community" opening modal
- footer: deep-green (`--primary` bg + Warm White text in light; `--bg-secondary` in dark); flex-wrap brand + 3 link groups (Community: About, Events, Volunteer; Resources: Guides, Blog, FAQ; Company: Contact, Privacy, Terms), Material Symbol social row, dynamic year copyright
- extra: "Join the Community" modal (`role="dialog"`, `aria-modal="true"`, blurred backdrop, `--z-modal`, `close` button, name+email `.input-group`, 1.2s simulated submit, `aria-live` feedback)

## DO / DONT
- do: always pair Solar Gold, Sky Blue, and Moss backgrounds with dark `--text-primary`; craft all botanical motifs (leaves, vines, sun) purely in CSS or Material Symbols
- dont: never use `#ffffff` or place white text on Solar Gold; never use inline SVGs or local icon files; never mix BEM with other naming conventions
