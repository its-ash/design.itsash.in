# THEME: Graffiti
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1970s-present urban street-art culture; bright, gritty, spray-paint rebel energy with concrete/brick CSS textures, paint drip borders, tilted sticker badges, and splatter hover bursts; readable and semantic underneath
- brand: ONE coherent fictional digital street-art / creative rebel brand in punchy English street-art voice (uppercase headlines e.g. "MAKE YOUR MARK"); zero lorem ipsum, no "TBD" labels, no empty links

## TOKENS
- light: "Day Wall" (`:root`): `--primary: #FF2D2D` (Spray Red); `--secondary: #FFE600` (Electric Yellow); `--accent-neon: #39FF14` (Neon Green); `--accent-blue: #0080FF` (Spray Blue); `--accent-pink: #FF1493` (Hot Pink); `--accent-brick: #8B4513` (Brick Brown); `--bg-primary: #808080` (Concrete Grey + CSS noise texture, never pure white); `--bg-secondary: #fefefe` (card/sticker surfaces, never `#ffffff`); `--text-primary: #0D0D0D`; `--text-secondary: #3d3d3d`; `--text-success: #0e7a0c`; `--text-error: #b00000`; `--border-default: #0D0D0D`; `--border-error: #b00000`; `--border-success: #0e7a0c`; `--focus-ring: #0D0D0D`. Pre-validated pairs: `#0D0D0D` text on `#808080`, `#fefefe`, `#FFE600`, `#FF2D2D`, `#39FF14`, `#FF1493`; `#fefefe`/`#FFE600` text on `#0D0D0D`, `#1c1c1c`, `#8B4513`. Neon text rule: `#39FF14`, `#FFE600`, `#FF1493` as text ONLY on dark backgrounds (`#0D0D0D`/`#1c1c1c`/`#8B4513`), never on light/concrete surfaces
- dark: "Night Alley" (`.dark` class on `<html>` + `@media (prefers-color-scheme: dark)`): `--bg-primary: #0D0D0D`; `--bg-secondary: #1c1c1c`; `--text-primary: #fefefe`; `--text-secondary: #b8b8b8`; `--text-success: #39FF14`; `--text-error: #ff6b6b`; `--border-default: #fefefe`; `--border-error: #ff6b6b`; `--border-success: #39FF14`; `--focus-ring: #39FF14`; swap hard black shadows for neon glows (e.g. `0 0 14px rgba(57,255,20,0.35)`)
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 3px 3px 0 var(--border-default)`; `--shadow-md: 6px 6px 0 var(--border-default)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; `2-3px solid var(--border-default)` borders; `.tilt--left { transform: rotate(-2deg); }` and `.tilt--right { transform: rotate(3deg); }` on headings, stickers, badges, step numbers only (clamped against horizontal overflow); concrete/brick CSS gradients + layered noise or `feTurbulence` SVG data-URI in `style.css` `background-image`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; CSS keyframe splatter burst (pseudo-element dots scaling/fading) on button/card hover; `prefers-reduced-motion` disables splatter animations, rotations, and scroll effects

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Permanent Marker` (`cursive`) bound to `--font-display`; `Rubik` (400/500/700, `sans-serif`) bound to `--font-base`
- scale: fluid `clamp()` display type; headings, buttons, badges, prices in `Permanent Marker` with `text-transform: uppercase; letter-spacing: 0.05em; font-weight: 700` and `text-shadow: 3px 3px 0 #0D0D0D` (light) / neon glow (dark)
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `person`, `star`, `check`, `check_circle`, `error`, `progress`, `expand_more`, `close`); exception: inline SVG permitted EXCLUSIVELY for decorative drip borders and splatter shapes (`aria-hidden="true"`, `pointer-events: none`, `currentColor`/CSS vars), never for UI icons

## COMPONENT OVERRIDES
- btn: `.btn` (`.btn--primary`, `--secondary`, `--outline`, `--danger`); `Permanent Marker` uppercase, `var(--shadow-sm)`, slight tilt allowed; `#0D0D0D` text on `#FF2D2D`, `#FFE600`, `#FF1493` in both themes; `.btn--danger` Hot Pink `#FF1493` fill, thick black border, `#0D0D0D` text; hover triggers splatter burst + brightness/shadow shift; focus `outline: 3px solid var(--focus-ring); outline-offset: 2px`
- card: `.card` with `--bg-secondary`, `2-3px solid var(--border-default)`, `var(--shadow-sm)`; hover `translateY(-2px)` + elevation shift + splatter accent + top-edge drip SVG border revealed; `:focus-within` highlights border (e.g. Neon Green). Featured pricing `.card--featured`: `#FFE600` fill, `#0D0D0D` text, rotated "MOST POPULAR" sticker, thicker border, larger shadow
- other: `localStorage` key `graffiti-theme`; BEM throughout (`.hero__title`, `.card--featured`, `.btn--primary`, `.faq__item`, `.pricing__list`); Tailwind Play CDN allowed only as sole extra `<script>` if used

## SECTIONS
- header: sticky; tilted sticker-style `Permanent Marker` brand wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, mobile hamburger
- hero: full-viewport; giant tilted `Permanent Marker` `h1` (`letter-spacing: 0.05em`, `text-shadow: 3px 3px 0 #0D0D0D`), tagline, `.btn--primary` (Spray Red) + `.btn--secondary` (Electric Yellow), rotated sticker badges (e.g. "100% REBEL"), splatter shapes
- features: 3 cards; Material Symbol in neon badge, `Permanent Marker` title, Rubik body copy
- how_it_works: 3 steps; Brick Brown `#8B4513` CSS brick-pattern background with `#FFE600`/`#fefefe` text; tilted spray-can numbered badges connected by dashed "paint line", title + description
- testimonials: 3 staggered-rotation sticker-wall cards; quote, reviewer name + role, Material `person` or neon-circle initials, Material `star` rating
- pricing: 3 tiers; middle `.card--featured` (Electric Yellow, black text, rotated "MOST POPULAR" sticker, thicker border, larger shadow); name, price, 4-5 Material `check` features, CTA (primary on featured, outline on others)
- faq: 5-6 accordion items (`<details>`/`<summary>` or `button` + `aria-expanded`), `--transition-normal` height transition, rotating `expand_more`
- cta: `#0D0D0D` or `#FF2D2D` high-energy band, big `Permanent Marker` headline, email capture `.input-group` (Neon Green focus ring)
- footer: brand, link columns (Product / Company / Legal), Material Symbol social icons with `aria-label`, copyright

## DO / DONT
- do: keep `#0D0D0D` text on `#FF2D2D`, `#FFE600`, `#FF1493`, `#39FF14`; mark decorative drip/splatter SVGs `aria-hidden="true"` + `pointer-events: none`; use `#808080` + CSS noise as light `--bg-primary`
- dont: put neon text on light/concrete surfaces, tilt body paragraphs/inputs/footer links, use `#ffffff` (use `#fefefe`), use inline SVGs for UI icons, or allow rotated/splatter elements to overflow horizontally
