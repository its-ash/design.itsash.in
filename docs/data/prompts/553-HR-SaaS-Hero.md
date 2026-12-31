# THEME: HR SaaS Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 SaaS Minimalist White; `#FFFFFF` page canvas, vertically flipped soft background video with bottom white fade, heavy 290px editorial top spacing, Geist typography with one oversized Instrument Serif italic accent word, dark multi-layer CTA, pill email input, staggered fade+slide-up entrance
- brand: invented short neutral HR SaaS wordmark (Geist-set) with realistic English HR SaaS copy; Tailwind CSS + custom CSS `@layer` (BEM) + optional CDN Motion (`motion.dev`) for scroll reveals only; `localStorage` theme persistence

## TOKENS
- light: default (`--bg-primary: #FFFFFF` explicit page-canvas exception; all other near-white surfaces use `#fcfcfc` or `#fefefe`); `--primary: #1A1A1A`; `--secondary: #373a46`; `--bg-secondary: #fcfcfc`; `--text-primary: #1A1A1A`; `--text-secondary: #373a46`; `--text-success: #1a7f37`; `--text-error: #d1242f`; `--border-default: rgba(0, 0, 0, 0.08)`; `--border-error: #d1242f`; `--border-success: #1a7f37`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` (mandatory despite source marking dark "Not Recommended"): `--bg-primary: #0e0e10`; `--bg-secondary: #16161a`; `--text-primary: #f4f4f5`; `--text-secondary: #a1a1aa`; `--border-default: rgba(255,255,255,0.08)`; hero video gradient overlay fades into dark `--bg-primary`; `.btn--primary` inverts to white surface with black text and mirrored inner shadows
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--radius-pill: 40px` (email input + primary CTA); `--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.04)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.06)`; `--shadow-input: 0px 10px 40px 5px rgba(194, 194, 194, 0.25)`; `--shadow-btn: inset 0 1px 0 rgba(201, 201, 201, 0.08), inset 0 -2px 4px rgba(29, 29, 29, 0.24), 0px 10px 30px rgba(29, 29, 29, 0.24)`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(5rem, 10vw, 9rem)`; `--spacing-hero-top: clamp(7rem, 22vw, 290px)`; `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; hero staggered fade+slide-up (`opacity: 0->1`, `translateY(24px)->0`, ~80ms incremental `animation-delay`, ~600ms duration, `--ease-standard`); below-fold `IntersectionObserver` `.is-visible` (or CDN Motion for scroll reveals only); `prefers-reduced-motion` disables slide transforms (keeps opacity fades) and pauses hero video (showing poster)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`display=swap`) `--font-base: 'Geist', sans-serif` (400, 500, 600); `--font-accent: 'Instrument Serif', serif` (400, italic)
- scale: H1 `80px` desktop (`clamp(2.75rem, 6.5vw, 5rem)`), Geist 500, `letter-spacing: -0.04em`, `line-height: ~1.05`; single `<em class="hero__accent">` word in Instrument Serif italic `100px` desktop (`clamp(3.25rem, 8vw, 6.25rem)`), optically baseline-aligned; subcopy 18-20px Geist 400 max `~56ch`; max container `~1200px`, hero text column `~720-800px`
- icons: Google Material Symbols Rounded (`star` filled, `check`, `expand_more`, `progress`, `error`, sun/moon toggle, social icons)

## COMPONENT OVERRIDES
- btn: `.btn--primary` dark multi-layer pill (`--primary` bg, white text, `--radius-pill` 40px, `--shadow-btn`; inverts in dark mode); `.btn--secondary` white bg with `--border-default` and `--shadow-sm`
- card: `--bg-secondary` or white with `--border-default`, `--radius-lg` 24px, `--shadow-sm`; calm static feature cards allowed, interactive cards lift `translateY(-2px)`
- other: pill email input (`type="email"`, `border-radius: 40px`, `#fcfcfc`, `rgba(0,0,0,0.08)` border, `--shadow-input`, `min-height: 52px`, Geist 400) paired inline on desktop / stacked on mobile with `.btn--primary`; no modals required

## SECTIONS
- header: fixed (`--z-header`), minimal; Geist 600 wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, compact `.btn--primary` "Get started"; `white/80` backdrop blur, bottom border on scroll; mobile keeps wordmark + toggle + CTA
- hero: `padding-top: var(--spacing-hero-top)` (290px desktop); full-bleed `<video autoplay muted loop playsinline preload="metadata" poster aria-hidden="true" tabindex="-1">` showing light soft clouds/nature/organic shapes with `transform: scaleY(-1)` vertical flip (CSS off-white animated gradient fallback on failure); overlay `linear-gradient(to bottom, rgba(255,255,255,0) 26.4%, #FFFFFF 66.9%)` (fades into dark `--bg-primary` in dark mode); staggered stack: announcement badge pill, H1 with 1 `<em class="hero__accent">` italic serif word, subcopy, inline pill email `.input-group` + `.btn--primary`, social proof pill badge (5 filled `star` icons + e.g. "4.9/5 from 2,000+ HR teams")
- features: eyebrow + H2 + subcopy; 3-col -> 1-col `.card`s with Material Symbol soft tile, Geist 500 ~20px title, `--text-secondary` copy (hiring pipelines, onboarding automation, people analytics)
- how_it_works: 3 numbered steps (`01` / `02` / `03` or icon tiles), desktop row with optional `--border-default` hairline connector -> mobile stack
- testimonials: 3 quote `.card`s with star row, initials circle avatar (no external images), name, role, company
- pricing: 3 `.card--pricing` tiers with `check` feature lists; middle featured tier ("Most popular" badge, `--primary` border, `--shadow-md`, slight elevation, `.btn--primary`; others `.btn--secondary`)
- faq: 5-6 item single-open accordion (`expand_more` rotation, CSS `grid-template-rows` transition)
- cta: centered editorial band (`--bg-secondary` or top hairline), short headline (optional italic serif accent), subcopy, repeated email capture or `.btn--primary`
- footer: brand column (wordmark, tagline, Material/text social links) + 4 link groups (Product, Company, Resources, Legal; 4-6 links each); bottom bar `© 2025 [Brand]. All rights reserved.` + legal links

## DO / DONT
- do: preserve `transform: scaleY(-1)` on hero video, exact `26.4%` -> `66.9%` gradient overlay stops, `290px` desktop hero top padding, `40px` pill radius, `--shadow-btn`/`--shadow-input`, and single `100px` Instrument Serif italic accent word in H1
- dont: use `#FFFFFF` for non-page-canvas surfaces (use `#fcfcfc` or `#fefefe`); omit dark-mode inversion of hero gradient fade and primary CTA; add unrequested modals or inline SVGs
