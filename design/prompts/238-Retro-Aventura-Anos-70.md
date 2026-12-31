# THEME: 70s Retro Adventure
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1970s exploration travel blog; Retro & Pop; nostalgic, adventurous, earthy, vibrant, free-spirited, authentic, warm; warm earthy palette, rounded psychedelic type, vintage vignette photos, CSS fabric/wood textures, masking-tape borders, analog zoom hover, projector slide transitions
- brand: invented English 1970s-style travel blog (source spec was Portuguese; write all copy in original English 1970s travel voice; no lorem ipsum; seeded `https://picsum.photos` travel/landscape placeholders only)

## TOKENS
- light: default first-visit theme (overrides source "light-only" note while keeping dark mode functional): `--primary: #CC5500` (Burnt Orange); `--secondary: #6B8E23` (Olive Green); `--accent-mustard: #FFD700`; `--accent-turquoise: #40E0D0`; `--accent-brick: #CB4154` (Brick Red); `--bg-primary: #F5F5DC` (Beige); `--bg-secondary: #fefefe` (warm paper off-white; `#FFFFFF` allowed only as text on dark/saturated fills); `--text-primary: #8B4513` (Earth Brown); `--text-secondary`, `--text-success`, `--text-error`, `--border-default: #CC5500`, `--border-error`, `--border-success`; warm brown-tinted shadows (e.g. `rgba(139, 69, 19, 0.18)`)
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`: deep 70s den tones; dark walnut/umber bg (`#2B1D14` range), warm cream text (`#F5E9D7` range), brightened Burnt Orange / Mustard / Turquoise passing WCAG AA
- shape: `--radius-sm: 8px; --radius-md: 16px; --radius-lg: 24px`, pill buttons; `--border-width: 3px` (`3px solid #CC5500`); `--spacing-gap`, `max-width: 1200px` centered container; `--z-dropdown`, `--z-modal`, `--z-toast`; BEM + utilities `.vintage-filter`, `.psychedelic-font`, `.tape-border`
- motion: `--transition-fast: 150ms; --transition-normal: 300ms; --ease-standard`; analog zoom hover (`scale(1.05)`-`1.08` + sepia/contrast/brightness shift + deeper vignette); projector slide reveals (`IntersectionObserver` translateX/Y + brief brightness flicker; hero runs on load); wavy link underlines; all disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` or `@import`: `--font-display: 'Pacifico', cursive` (drives `.psychedelic-font` on headlines, wordmark, step numerals with `text-shadow: 1px 1px 2px rgba(0,0,0,0.1)`, optional gradient text if contrast holds); `--font-base: 'Quicksand'` or `'Comfortaa'` (rounded sans for body, buttons, UI labels)
- scale: fluid sizing; Burnt Orange on Beige >=24px or 19px bold only; <768px flex rows stack vertically
- icons: Google Material Symbols Rounded (variable font); `light_mode`/`dark_mode`, `menu`, `explore`, `photo_camera`, `hiking`, `person`, `star`, `check`, `expand_more`, close icon

## COMPONENT OVERRIDES
- btn: pill radius, `3px solid var(--border-default)` outlined, active `scale(0.97)`; `.btn--primary`, `.btn--secondary`, `.btn--outline`, `.btn--danger` (Brick Red `#CB4154`, distinct in both themes)
- card: `--bg-secondary`, warm brown shadow, hover `translateY(-2px)` + analog zoom on media, `.card--skeleton` warm shimmer, `.card--empty`
- other: `.vintage-filter` (`sepia(0.35) contrast(1.05) brightness(0.95) saturate(0.9)` + inset `box-shadow` or radial-gradient vignette); `.tape-border` (CSS pseudo-element semi-transparent beige/white tape strips, slight tilt, optional torn-edge gradient); CSS repeating-gradient fabric weave & wood grain textures; Tailwind CDN (mapped to CSS vars) or custom CSS `@layer`/`@apply`; projector-slide modal (Pricing/CTA) with focus trap

## SECTIONS
- header: sticky bar, `.psychedelic-font` wordmark, anchor links, theme toggle, mobile `menu`
- hero: `.psychedelic-font` headline + text-shadow, subheadline, `.btn--primary` + `.btn--outline`, large seeded `picsum.photos` photo with `.vintage-filter` + `.tape-border`, projector-slide entrance on load, optional CSS mustard "sticker" badge
- features: 3 cards (`explore`, `photo_camera`, `hiking`), CSS pseudo-element tape corners, analog-zoom hover on icon/media
- how_it_works: 3 steps numbered `01`/`02`/`03` (`.psychedelic-font` or mustard circles), CSS dashed "route line" connector, vertical on mobile
- testimonials: 3 quote cards, `person` or initial in tape-bordered circle, name + era descriptor, mustard `star` ratings
- pricing: 3 tiers (e.g. Hitchhiker, Wanderer, Nomad), `check` lists, CTA opens confirmation modal; middle tier elevated with mustard border + rotated "MOST POPULAR" tape sticker + analog zoom
- faq: 5-6 items, rotating `expand_more`, `grid-template-rows` or `max-height` transition
- cta: oversized `.psychedelic-font` statement, email `.input-group` (`aria-live`), CSS-only wood/fabric texture background band
- footer: secondary links (About, Destinations, Journal, Contact, Privacy, Terms), Material social icons, copyright line

## DO / DONT
- do: keep Earth Brown on Beige for body text; keep Mustard `#FFD700` strictly as fills/badges/tape with dark text on top; keep light mode as first-visit default
- dont: use Pacifico for long-form body copy; use Mustard Yellow as text on light backgrounds; use Burnt Orange for small body text on Beige; use external texture files or inline SVGs
