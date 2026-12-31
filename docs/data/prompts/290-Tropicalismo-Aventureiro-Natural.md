# THEME: Adventurous Natural Tropicalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Adventurous, natural, engaging, sustainable, vibrant; Brazilian ecotourism travel agency; 2026+ Sustainable Adventure
- brand: English copy only (translate Portuguese concepts e.g. "trilhas" to "trails", "expedições" to "expeditions"); active, invigorating, sustainability-forward tone; no lorem ipsum

## TOKENS
- light: `--primary`: `#2ECC40` (Emerald Green); `--primary-deep`: `#228B22` (text-safe green); `--secondary`: `#40E0D0` (Turquoise Blue); `--accent-sun`: `#FFD700` (Sun Yellow); `--accent-earth`: `#8B4513` (Earth Brown); `--accent-burnt`: `#CC5500` (Burnt Orange); `--accent-coral`: `#FF6F61` (Coral Red); `--bg-primary`: `#FAF5EA` (warm sand off-white, never `#FFFFFF`); `--bg-secondary`: `#FFFFFF` (permitted only on card/surface fills, otherwise `#fefefe`); `--bg-tertiary`: `#F5DEB3` (Sand Beige); `--text-primary`: `#1E3329`; `--text-secondary`: `#5C4326`; `--text-success`: `#1E7A34`; `--text-error`: `#C0392B`; `--border-default`: `rgba(139,69,19,0.28)`; `--border-success`: `#1E7A34`; `--border-error`: `#C0392B`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` key `theme-preference`); `--bg-primary`: `#0E211A`; `--bg-secondary`: `#163028`; `--bg-tertiary`: `#1F3D33`; `--text-primary`: `#F4F8EC`; `--text-secondary`: `#F5DEB3`; `--primary-deep`: `#7BE382`; `--text-success`: `#6FE87F`; `--text-error`: `#FF8A7A`; `--border-default`: `rgba(64,224,208,0.25)`; keep vibrant accents (`#2ECC40`, `#40E0D0`, `#FFD700`)
- shape: `--radius-sm: 6px`; `--radius-md: 10px`; `--radius-lg: 24px`; `--leaf-radius: 0 50% 0 50%`; `--shadow-sm`: `0 2px 6px rgba(0,0,0,0.08)`; `--shadow-md`: `0 6px 12px rgba(0,0,0,0.1)` (deepen opacity in dark mode); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 0.25s var(--ease-standard)`; `--transition-normal: 0.6s var(--ease-standard)`; `--ease-standard: ease-in-out` (apply to explicit properties, never `all`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `'Montserrat', sans-serif` (400/600/700/800/900)
- scale: 800/900 headlines, fluid `clamp()`, uppercase + letter-spaced eyebrows
- icons: Google Material Symbols (Rounded) only (`eco`, `hiking`, `groups`, `map`, `explore`, `forest`, `star`, `check_circle`, `expand_more`, `arrow_forward`, `menu`, `close`, `support_agent`, `light_mode`, `dark_mode`); emoji-as-icons and inline SVGs forbidden

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `#2ECC40` fill with deep jungle ink text (never white text on `#2ECC40`); `.btn--secondary`, `.btn--ghost`, `.btn--danger` (`#CC5500`/`#FF6F61`); focus ring `--secondary` (`#40E0D0`, 2px offset)
- card: `.card`, `.feature-card`, `.pricing-card`, `.testimonial-card` (`--bg-secondary`, `1px` `--border-default`, `--radius-md`, `--shadow-sm`); hover `translateY(-2px)` + `--shadow-md` + discovery effect
- other: Tailwind CSS (CDN) for layout utilities + CSS vars in `style.css` (`@layer`/`@apply`); BEM everywhere + exact required blocks `.landscape-hero`, `.leaf-mountain-element`, `.discovery-hover-effect`; `.leaf-mountain-element` uses `--leaf-radius` badges and mountain `clip-path` dividers; `.discovery-hover-effect` reveals hidden landscape details on hover, `:focus-within`, AND `:active` (touch)

## SECTIONS
- header: Fixed translucent (`backdrop-filter: blur`), leaf-icon logo + brand, anchor nav (Features, How It Works, Pricing, FAQ), theme toggle, "Book a Trip" CTA, mobile `menu`/`close` panel
- hero: `.landscape-hero` (`min-height: 100svh`), CSS-composed Brazilian landscape (turquoise->emerald sky gradient, Sun Yellow disc, clip-path mountain silhouettes in Earth Brown/deep greens, leaf foreground) + dark scrim >=4.5:1; eyebrow, `<h1>`, subcopy, CTAs ("Explore Our Tours" -> `#pricing`, ghost "How It Works" -> `#how-it-works`), discovery hover reveals landmark pins ("Amazon", "Pantanal", "Chapada Diamantina"), scroll-cue chevron
- features: 3 `.feature-card`s: "Sustainable Routes" (`eco`), "Local Expert Guides" (`hiking`), "Small-Group Immersion" (`groups`) with `.leaf-mountain-element` badge + hidden discovery detail line
- how_it_works: 3 steps: "Choose Your Trail" (`map`), "Plan with a Local Expert" (`support_agent`), "Embark & Explore" (`explore`), numbered leaf badges + dashed trail pseudo-element connector, staggered exploration reveal
- testimonials: 3 `.testimonial-card`s: 5 `star` icons (`aria-label="Rated 5 out of 5 stars"`), quote, pure-CSS leaf-shaped initials avatar (no external images), name + descriptor (e.g., "Marina, Wildlife Photographer")
- pricing: 3 `.pricing-card`s: "Explorer" (`$890/trip`), "Adventurer" (`$1,490/trip`, featured: Sun Yellow "Most Popular" badge, emphasized border/scale), "Expedition Leader" (`$2,890/trip`); `check_circle` lists, CTAs -> `#final-cta`
- faq: 5-6 `.faq-item`s (sustainability, group sizes, difficulty, best season, cancellation, inclusions)
- cta: `#final-cta` full-width emerald->turquoise gradient + mountain clip-path divider, `<h2>` "Ready for Your Next Expedition?", `.input-group` ("Get your free Brazil eco-itinerary") + primary button
- footer: `.site-footer` brand + mission; 2 link columns: "Company" (About Us, Sustainability, Contact), "Support" (FAQ, Privacy Policy, Terms of Service); Material social icons; dynamic copyright + tagline
- extra: `.section--explore` scroll-reveal (`scale(0.96)` + `opacity: 0` -> `.is-visible` `scale(1)` + `opacity: 1` over 0.6s with staggered delays; optional subtle hero parallax disabled under reduced motion); mountain `clip-path` dividers after hero and before Final CTA

## DO / DONT
- do: Prefer self-contained CSS-composed landscape scenes (CSS fallback if photos used); support mouse, keyboard, and touch for `.discovery-hover-effect`
- dont: Use `#2ECC40`, `#FFD700`, or `#FF6F61` as text on light backgrounds; use white text on `#2ECC40`; use pure white as page background; use emoji-as-icons or `transition: all`
