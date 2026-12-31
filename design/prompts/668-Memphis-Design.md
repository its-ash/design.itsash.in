# THEME: Memphis Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s Postmodern; bold geometric shapes (triangles, squiggles, circles, zigzags), bright clashing colors, dotted textures, playful patterns, asymmetric layouts, tilted stickers, dashed/dotted borders
- brand: original, playful English copy for a plausible fictional creative/design tool or playful SaaS; no lorem ipsum

## TOKENS
- light: `--bg-primary: #FFF8E7` (warm cream, never `#ffffff`; `#fefefe` only where near-white surface required); `--bg-secondary`; `--text-primary: #1A1A2E` (deep navy-charcoal); `--primary: #FF71CE` (hot pink, dark `#1A1A2E` text); `--secondary: #FFCE5C` (yellow, dark `#1A1A2E` text); `--accent-teal: #86CCCA`; `--accent-blue: #6A7BB4` (light text on blue-purple and deep teal); `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--pattern-dot`, `--squiggle-color`, `--sticker-bg`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; `--bg-primary` deep navy (`#14141F` family); `--text-primary` light cream (`#FFF8E7` family); vibrant neon accents; hot pink/yellow buttons keep `#1A1A2E` text
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md` (hard-edged solid-color offset shadows encouraged); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; dashed/dotted borders on cards, badges, dividers
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard`; static tilts (`transform: rotate()` <=6deg alternating) may remain under reduced motion

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Archivo Black'`; `--font-base: 'Work Sans'`
- scale: fluid `clamp()` sizing; pure-CSS squiggle underline highlight under one Hero H1 word
- icons: Google Material Symbols Rounded; glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `check_circle`, `format_quote`, `check`, `expand_more` + person/feature glyphs; pure-CSS motifs only (triangles `clip-path: polygon()`, circles/semicircles `border-radius`, zigzags `repeating-linear-gradient`, dots `repeating radial-gradient`, squiggles via stacked radial-gradients/curved dashed pseudo-borders, sprinkles via multi-bg gradients); `mix-blend-mode` on decorative layers only (never text); rotated/oversized shapes inside `overflow: hidden` `aria-hidden` `pointer-events: none` layer

## COMPONENT OVERRIDES
- btn: `.btn--primary` (hot pink, `#1A1A2E` text), `.btn--secondary` (yellow, `#1A1A2E` text), `.btn--outline` (transparent, dashed `--border-default`), `.btn--danger` (red family, distinct in both themes); hover brightness/shadow shift (`--transition-fast`); active `scale(0.97)`
- card: `--bg-secondary`, `--border-default` (dashed variant allowed), `--shadow-sm`; hover `translateY(-2px)` + shadow shift; `.feature-card` geometric pure-CSS icon badge framing Material icon; testimonial cards alternating static `rotate(-1deg)` / `rotate(1deg)` + pure-CSS initial/person circle
- other: Tailwind CSS (`@layer`/`@apply`) or clean custom CSS mapped to tokens + strict BEM only (`.hero__title`, `.feature-card__icon`, `.btn--primary`, `.pricing-card--featured`); one "Start free trial" modal (`role="dialog"`, `--z-modal`, opened by Hero primary CTA, all Pricing btns, Final CTA, reflects selected tier; name + email validated); `.toast` (`--z-toast`, `role="status"`, auto-dismiss ~4s, success/error variants); native `<details>`/`<summary>` FAQ (`expand_more` rotates, dashed separators)

## SECTIONS
- header: sticky (`--z-dropdown`), pure-CSS geometric logo mark + wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, modal CTA; mobile `menu` flex col (`--z-dropdown`)
- hero: rotated dashed-border pill eyebrow sticker, display H1 (one word with pure-CSS squiggle underline), supporting copy, modal primary CTA + Features secondary CTA, clipped decorative cluster (triangle, circle, zigzag, dot grid, sprinkles in all 4 palette colors with `mix-blend-mode`)
- features: 3 `.feature-card`s (row -> col mobile, staggered offsets allowed): geometric badge + Material icon, title, playful copy
- how_it_works: 3 steps with `clip-path` geometric number badges connected by dashed pseudo-element line in row layout (hidden/vertical mobile)
- testimonials: 3 tilted quote cards (`format_quote`, pure-CSS avatar circle, name + role) over dotted-pattern background
- pricing: 3 tier cards, `check` feature lists, middle featured (accent bg or thick border, slightly larger, rotated real-text "MOST POPULAR" sticker); all CTAs open trial modal with tier reflected
- faq: 4-6 native `<details>`/`<summary>` items with dashed separators, distinct open styling
- cta: bold banner over clipped dots/zigzag CSS pattern; display headline, copy, email `.input-group` + submit (loading -> success -> `.toast`)
- footer: `--bg-secondary`, dashed top border, logo + tagline, Product/Company/Support `<nav>` groups, on-theme pill/text social links with `aria-label`, current year copyright, "Back to top" anchor

## DO / DONT
- do: clip rotated/oversized decorations inside `overflow: hidden` layers; keep tilts <=6deg; keep `#1A1A2E` text on pink/yellow buttons
- dont: no inline SVGs (recreate squiggles/triangles/confetti in CSS); no `mix-blend-mode` on text containers; no `#ffffff`; no emoji as icons; no invented brand SVGs
