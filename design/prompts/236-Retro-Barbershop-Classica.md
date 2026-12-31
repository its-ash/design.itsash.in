# THEME: Retro Barbershop Clássica
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1920s-1940s classic retro barbershop; masculine, authentic, refined, welcoming; category Retro & Pop
- brand: English copy only (example: "The Classic Blade, Barbershop & Shave Parlor", "Since 1923"); no lorem ipsum

## TOKENS
- light: `--primary: #800020` (Burgundy); `--secondary: #006400` (Bottle Green); `--bg-primary: #F5F5DC` (Cream); `--bg-secondary: #FFFFFF` (`#fefefe` near-white); `--text-primary: #4A2C2A` (Dark Brown); `--text-secondary: #36454F` (Lead Gray); `--accent-gold: #B8860B` (Aged Gold); `--accent-navy: #000080`; `--border-default: #B8860B`; `--text-success`, `--text-error`, `--border-error`, `--border-success`; pair `#F5F5DC` bg with `#4A2C2A` text and `#4A2C2A` bg with `#F5F5DC` text
- dark: `--bg-primary: #2b1a17` (deep leather brown); `--text-primary: #F5F5DC` (Cream); keep burgundy, gold, and brown accents distinguishable and accessible
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; 2px solid `#B8860B` borders, double-border frames, ornamental title dividers
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS `::after` gradient shine sweep on hover; curtain/film-roll scroll reveals via CSS transitions + `IntersectionObserver`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: "Bebas Neue"` (letter-spaced uppercase headings, `text-shadow: 1px 1px 2px rgba(0,0,0,0.2)`); `--font-base: "Playfair Display"` (serif body/headings); `--font-script: "Great Vibes"` (script accents, eyebrows like "Since 1923")
- scale: uppercase display headings in Bebas Neue; script eyebrows in Great Vibes; serif body in Playfair Display
- icons: Google Material Symbols only (`content_cut`, `face`, `schedule`, `star`, `verified`); CSS-drawn barber pole stripes and scissors or Material Symbols compositions

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-gold`, `.btn-danger` (distinct in light and dark, e.g. "Decline" in pricing); hover `::after` shine sweep + brightness shift; gold focus ring; active `transform: scale(0.97)`
- card: `.card` with cream/white bg, 2px solid `#B8860B` border, `--shadow-sm`; hover `translateY(-2px)` + shadow shift + `::after` shine sweep
- other: `.leather-texture-bg` and `.wood-texture-bg` CSS-only repeating gradients/noise; `.section-title` with ornamental dividers and double-border frames; `.input-group` with gold outline focus ring; FAQ accordion with rotating gold chevron

## SECTIONS
- header: barbershop brand mark, nav links, and theme toggle
- hero: "Since 1923" script eyebrow, letter-spaced Bebas Neue display heading with subtle text-shadow, CSS-drawn barber pole stripes/scissors or Material Symbols composition
- features: 3 cards with gold borders, shine sweep, and `content_cut`, `face`, `schedule` icons
- how_it_works: 3 numbered grooming/booking steps stacking to 1 column on small viewports
- testimonials: patron reviews in English with `star` and `verified` Material Symbols
- pricing: 3 tiers ("The Trim", "The Classic Cut", "The Full Gentleman") with highlighted "Most Popular" middle tier and `.btn-danger` option
- faq: keyboard-operable accordion with animated open/close, rotating gold chevron, and contact `.input-group`
- cta: final email capture/booking section with textured background and gold button
- footer: secondary links (Services, About, Book Appointment, Contact) and Material Symbols social icons

## DO / DONT
- do: build `.leather-texture-bg`, `.wood-texture-bg`, and vintage barber ornaments purely with CSS and Material Symbols; maintain cream/dark-brown contrast pairings; write real English copy
- dont: use external image files, raw inline SVGs, local icon files, or lorem ipsum
