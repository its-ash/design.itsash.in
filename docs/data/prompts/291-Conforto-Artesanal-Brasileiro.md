# THEME: Brazilian Artisanal Comfort
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm, authentic, crafted, cozy, inviting; handmade Brazilian furniture store inspired by Sérgio Rodrigues and the Campana Brothers; 2026+ Affective Design; Nature & Organic category
- brand: Proper noun may be Portuguese-inspired, all user-facing copy in English; realistic specific copy, no lorem ipsum

## TOKENS
- light: `--primary`: `#8B4513` (Wood Brown); `--secondary`: `#CC5500` (Burnt Orange); `--secondary-deep`: `#A34300` (accessible orange for small text/links or button states if `#CC5500` < 4.5:1); `--bg-primary`: `#FBF6EE` (warm cream; never `#FFFFFF`, near-white uses `#FFFDF8` or `#fefefe`); `--bg-secondary`: `#F5DEB3` (Straw Beige); `--text-primary`: `#3B2A1A` (espresso); `--text-secondary`: `#7A5C3E` (warm taupe); `--text-success`/`--border-success`: `#4E701D` (darkened olive; raw `#6B8E23` decorative only); `--text-error`/`--border-error`: `#A93226`; `--border-default`: `#D2B48C` (tan, always `1px solid`); `--accent-olive`: `#6B8E23`; `--accent-straw`: `#F5DEB3`; `--accent-deep-blue`: `#001F3F`; `--accent-concrete`: `#A9A9A9`; `--accent-ink`: `#14100C` (warm near-black, replaces `#000000`)
- dark: "Evening Workshop" under `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage`); `--primary`: `#CE8B4F`; `--secondary`: `#E8761F`; `--secondary-deep`: `#F09A52`; `--bg-primary`: `#1E1710`; `--bg-secondary`: `#2A2118`; `--text-primary`: `#F5DEB3`; `--text-secondary`: `#C9B896`; `--text-success`/`--border-success`: `#A9C46C`; `--text-error`/`--border-error`: `#E5837A`; `--border-default`: `#4A3A28`; accent hues adjusted for dark surfaces
- shape: `--radius-sm: 6px`; `--radius-md: 8px` (contained/interactive elements); `--radius-lg: 20px`; warm-tinted `--shadow-sm`/`--shadow-md` (`rgba(59,42,26,0.08/0.16)`); `--spacing-gap: 1.5rem` + section-padding token; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; pure-CSS procedural wood, leather, and straw textures via layered `repeating-linear-gradient`/`radial-gradient` (`.wood-texture-bg`, `.leather-accent`)
- motion: `--transition-fast: 0.25s ease-in-out`; `--transition-normal: 0.6s ease-in-out` (section-level); `--ease-standard: ease-in-out`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-display`: `"Playfair Display", serif` (600/700); `--font-base`: `"Nunito Sans", sans-serif` (400/600/700)
- scale: Robust serif display paired with organic sans-serif body; fluid responsive sizing
- icons: Google Material Symbols (Rounded); social links use text labels or available symbols (`alternate_email`, `call`), never inline SVG brand logos

## COMPONENT OVERRIDES
- btn: `.btn--primary` (burnt orange fill), `.btn--secondary` (wood-brown outline), `.btn--danger`, `.btn--ghost`; focus ring `--secondary`
- card: `.furniture-card-crafted` (required for Features, reused for Testimonials/Pricing); `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + texture-highlight micro-interaction (intensifies CSS wood-grain layer or fades in corner "material swatch" chip)
- other: Custom CSS in `style.css` (optional Tailwind `@layer` layout utilities only, zero hardcoded hex); BEM exclusively + required exact BEM blocks `.wood-texture-bg`, `.leather-accent`, `.furniture-card-crafted`; photographic placeholders via `https://picsum.photos/seed/<descriptive-seed>/<width>/<height>.jpg` with meaningful alt text

## SECTIONS
- header: Sticky, Playfair Display wordmark, nav (Features, Process, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` toggle, wood-texture bottom border, mobile `menu` panel (`--z-dropdown`)
- hero: Single `<h1>` + subheadline, burnt-orange primary CTA + outline secondary CTA, cozy furniture picsum photo, trust chips ("Solid hardwood · Full-grain leather · Made to order"), decorative `.wood-texture-bg` band, assembly reveal on load
- features: 3 `.furniture-card-crafted` cards (e.g., "Solid Hardwood", "Full-Grain Leather", "Woven Straw") with Material Symbol, 2-3 sentence copy, texture-highlight hover
- how_it_works: 3 numbered steps (01/02/03) with connecting rule (e.g., "Choose & Customize", "We Handcraft It", "White-Glove Delivery"), staggered assembly reveal
- testimonials: 3 quotes with picsum avatar, 5-star Material Symbol rating, quote, name + city (e.g., "Mariana C., São Paulo, Brazil")
- pricing: 3 equal-height flex tiers (e.g., "The Essential Piece", "The Signature Room", "The Heritage Home"), USD prices, feature lists, CTAs; middle tier badged "Most Loved" with distinct border/elevation
- faq: 5-6 accordion items (materials, lead time, delivery, care, returns) with rotating `expand_more`
- cta: Full-bleed `--accent-deep-blue` (`#001F3F`) band with straw (`#F5DEB3`) text (verify pairing in dark mode), headline, email `.input-group`
- footer: `--accent-deep-blue` bg, straw text, brand blurb, secondary link columns (About, Care Guide, Shipping & Delivery, Returns, Privacy, Terms), contact line, social links, copyright
- extra: "Assembly" reveal (`opacity: 0; translateY(24px);` optional `rotate(1deg)` -> IntersectionObserver `.is-visible` with staggered `transition-delay`; disabled under reduced motion)

## DO / DONT
- do: Render all wood, leather, and straw textures procedurally in pure CSS; verify `--secondary-deep` where `#CC5500` fails 4.5:1
- dont: Use `#FFFFFF` bg, `#000000` ink, raw `#6B8E23` as text, external image files for textures, inline SVGs, inline CSS, or lorem ipsum
