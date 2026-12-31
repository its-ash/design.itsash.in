# THEME: Bold & Energetic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: modern digital poster (2015+); impactful, dynamic, high-energy, geometric, expressive, contrast-driven, youth-culture event style; dark slate is the default visual identity; sections alternate visual weight (dark slate -> purple/mint -> dark slate) for poster rhythm
- brand: bold, punchy English event/youth-culture copy; hero must spotlight a prominent event-style date or key message in vivid orange; no lorem ipsum

## TOKENS
- dark: default theme (`@media (prefers-color-scheme: dark)` / `.dark`); 60/30/10 balance: `--bg-primary: #2F3640` (dark slate ~60% ground); `--primary: #6C5CE7` (deep purple) + `--secondary: #55E6C1` (soft mint, together ~30% dynamic blocks, shapes, supporting type); `--accent: #FF7675` (vivid orange ~10% single critical message per viewport); define `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with full contrast
- light: light poster reinterpretation preserving 60/30/10 balance and contrast; warm-tinted near-white ground `#fefefe` (never `#ffffff`) or light slate tint, dark slate text, purple/mint blocks, orange accents
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 200ms`; `--transition-normal: 240ms`; `--ease-standard: ease`; all state transitions within 200-260ms; GPU-accelerated diagonal/geometric CSS transforms (`translate3d(0,0,0)`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts bold expressive display (`Poppins`, `Archivo Black`, or `Space Grotesk`) for `--font-display`; clean sans (`Inter`) for `--font-base`
- scale: mandatory oversized poster headlines `--display-size: clamp(2.2rem, 6vw, 5rem)`; base `font-size: clamp(1rem, 1.2vw, 1.2rem)`
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (orange `#FF7675` CTA), `.btn-accent`, `.btn-ghost` (purple/mint secondary CTAs), `.btn-danger` (visually distinct in both themes); hover brightness/shadow shift; active `scale(0.97)`; Google Icon spinner on loading
- card: `--bg-secondary` + shadow tokens; CSS-only diagonal clips and offset geometric blocks in purple/mint encouraged; hover elevation or `translateY(-2px)`; pricing middle tier visually elevated (larger, accent border, "Most Popular" badge); downgrade/destructive actions use `.btn-danger`
- other: `.input-group` wraps label, input, error container; accordion uses `<details>`/`<summary>` or ARIA custom widget with 200-260ms chevron rotation

## SECTIONS
- header: sticky header recommended with consistent sitewide theme toggle
- hero: oversized `clamp(2.2rem, 6vw, 5rem)` poster headline, prominent event-style date or key message in `#FF7675`, orange primary CTA + purple/mint secondary CTA, dynamic geometric/diagonal composition
- features: 3 cards with geometric CSS accents in alternating poster-weight band
- how_it_works: 3 steps collapsing to single column on small viewports
- testimonials: cards styled in dark/purple/mint poster blocks
- pricing: 3 tiers; elevated middle tier (larger, accent border, "Most Popular" badge); `.btn-danger` for downgrade/destructive paths
- faq: accordion + optional FAQ search input; 200-260ms expand/collapse and chevron rotation
- cta: Final CTA with newsletter signup input + orange primary CTA
- footer: secondary links (About, Contact, Privacy, Terms, Social) + consistent theme toggle access

## DO / DONT
- do: enforce 60/30/10 (`#2F3640` / `#6C5CE7`+`#55E6C1` / `#FF7675`), alternate section visual weights, use `#fefefe` instead of `#ffffff`, keep transitions 200-260ms
- dont: place `#55E6C1` text on `#FF7675` backgrounds or similar low-contrast combinations; mix naming conventions
