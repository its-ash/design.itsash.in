# THEME: Soft UI Evolution
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glass & Soft UI ("Soft UI Evolution": accessibility-first soft UI, pastel-tinted surfaces, soft multi-layer shadows softer than flat & clearer than pure neumorphism, always-visible 1px borders, subtle glass accents, 200-300ms motion, WCAG AA+)
- brand: one coherent fictional pastel-themed productivity/design SaaS; realistic English marketing copy; no lorem ipsum

## TOKENS
- light: DEFAULT in `:root`; `--primary`: `#1F6FB2` (ink blue), `--primary-pastel`: `#87CEEB` (decorative only); `--secondary`: `#B8436B` (ink pink), `--secondary-pastel`: `#FFB6C1`; `--accent-green-pastel`: `#90EE90` paired with `--text-success`: `#1E7A34`; `--bg-primary`: `#F4F8FC` (never `#ffffff`), `--bg-secondary`: `#FEFEFE`; `--text-primary`: `#22303C`, `--text-secondary`: `#52616F`; `--text-error`: `#B3261E`; `--border-default`: `#D9E4EF`, `--border-error`: `#E0655B`, `--border-success`: `#4C9E68`; `--glass-bg`: `rgba(254,254,254,0.68)`, `--glass-border`: `rgba(255,255,255,0.55)`
- dark: `.dark` on `<html>` & `@media (prefers-color-scheme: dark)` scoped `:root:not(.light)`; `--bg-primary`: `#0F1724`, `--bg-secondary`: `#1A2536`; `--text-primary`: `#E9F0F8`, `--text-secondary`: `#9DAEC2`; `--primary`: `#7EC8F0`, `--secondary`: `#F5A8B8`; `--text-success`: `#7EDC8F`, `--text-error`: `#FF9B8E`; `--border-default`: `rgba(233,240,248,0.16)` (brightened error/success borders); `--glass-bg`: `rgba(15,23,36,0.68)`, `--glass-border`: `rgba(233,240,248,0.12)`; `localStorage` key `soft-ui-theme`
- shape: `--radius-sm`: `8px`, `--radius-md`: `10px`, `--radius-lg`: `12px`, `--radius-pill`: `999px` (buttons/badges/chips); `--shadow-sm`: `0 2px 4px rgba(30,45,62,0.06), 0 1px 2px rgba(30,45,62,0.04)`, `--shadow-md`: `0 2px 4px rgba(30,45,62,0.06), 0 10px 28px rgba(30,45,62,0.10)` (dark: `0 2px 4px rgba(0,0,0,0.4), 0 10px 28px rgba(0,0,0,0.5)`); `--glass-blur`: `14px`; `--spacing-gap`: `1.25rem`, `--spacing-section`: `clamp(4rem, 8vw, 7rem)`; every elevated surface pairs 1px `--border-default` + soft multi-layer shadow
- motion: `--transition-fast`: `200ms`, `--transition-normal`: `300ms`, `--ease-standard`: `cubic-bezier(0.4, 0, 0.2, 1)`; `--z-header`: `100`, `--z-dropdown`: `150`, `--z-modal`: `200`, `--z-toast`: `300`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Nunito (600-800 -> `--font-display`) + Inter (400-600 -> `--font-base`)
- scale: body >= 16px, fluid `clamp()` type scale
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `check_circle`, `progress`, stars, chevrons); filled variant via CSS class (`font-variation-settings: 'FILL' 1`); zero inline SVGs, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (light: `--primary` bg + white text; dark: pastel fill + dark ink text), `.btn--secondary`, `.btn--ghost`, `.btn--danger` (if destructive/reset control exists); pill radius, font-weight 600, `outline: 2px solid var(--primary); outline-offset: 2px`
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`); hover `translateY(-2px)` + `--shadow-md` over `--transition-fast` (Features & Testimonials); focus-within shifts border to `--primary`; `.skeleton` shimmer disabled under reduced motion; custom CSS `@layer` (`tokens, base, layout, components, utilities`) + BEM
- other: glass applied ONLY to sticky header, hero decorative orbs, and Final CTA accents (never text containers without solid fallback); omit modal unless genuinely needed

## SECTIONS
- header: sticky glass (`@supports (backdrop-filter)` solid `--bg-secondary` fallback); logo (Material Symbol + wordmark), anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`soft-ui-theme`), compact primary CTA; <=768px hamburger panel (focus enters on open, returns on close)
- hero: `h1`, subheadline, 2 CTAs (`.btn--primary` "Get started free" -> `#pricing`, `.btn--ghost` "See how it works" -> `#how-it-works`), trust row (filled stars + social-proof line); CSS-only blurred pastel radial-gradient orbs (blue/pink/green) + 1 glass mockup card (`aria-hidden="true"`)
- features: 3 `.card`s; icon chip rotating soft blue/pink/green pastel tints with dark ink Material Symbols, `h3`, 1-2 sentence copy; hover lift
- how_it_works: 3 steps (01/02/03 badges + Material Symbol + title + copy); subtle desktop connector line (hidden mobile); optional staggered IntersectionObserver reveal
- testimonials: 3 `.card`s; 5 filled stars, quote, pastel-fill initial avatar circle with dark ink, name + role
- pricing: 3 tiers (name, monthly price, `check` list, CTA); middle tier featured ("Most popular" pastel badge + dark ink, stronger border/shadow, slight desktop elevation, `.btn--primary`; others `.btn--secondary`); optional accessible `role="switch"` monthly/annual toggle with `aria-live`
- faq: 5-6 ARIA accordion items (`<button aria-expanded aria-controls>` + region, rotating chevron, smooth height animation, first item open by default)
- cta: full-width panel with soft pastel gradient wash + glass accents, `h2`, copy, email `.input-group` (blur/submit validation -> ~1s `.is-loading` -> `.is-success` + delay reset) + `.btn--primary`
- footer: brand block (logo + 1-line tagline), 3 link cols (Product, Company, Legal), Material Symbol social icons, copyright line

## DO / DONT
- do: enforce evolved depth (1px `--border-default` + soft multi-layer shadow, not pure neumorphism); keep raw pastels (`#87CEEB`, `#FFB6C1`, `#90EE90`) to fills/washes/chips/badges with dark ink (and dark-mode accent text only if >= 4.5:1); scope `@media (prefers-color-scheme: dark)` to `:root:not(.light)`
- dont: use raw pastels as text on light backgrounds; use glass on text containers without solid fallback; use `#ffffff`; use emoji as icons or inline SVGs
