# THEME: Victorian Steampunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Ornate, mechanical, adventurous; 19th-century Industrial Revolution fantasy of brass, gears, leather, gaslight, and intricate machinery; authentic Victorian voice ("Forge your legend", "Gentlefolk, behold...")
- brand: Victorian steampunk product/service; real themed English copy; light default ("Parchment & Brass") + full dark mode ("Gaslamp Night")

## TOKENS
- light: Parchment & Brass (default `:root`); `--primary: #B5A642` (Brass); `--secondary: #5C0000` (Rich Mahogany); `--bg-primary: #F5DEB3` (Parchment); `--bg-secondary: #FFFFF0` (Ivory, never `#ffffff`; `#fefefe` if whiter needed); `--text-primary: #5C0000`; `--text-secondary: #704214` (Sepia); `--text-success: #006B6B` (darkened Deep Teal); `--text-error: #A62A1E` (Victorian crimson, distinct from mahogany); `--border-default: #B5A642`; `--border-success: #008080`; `--border-error: #A62A1E`; `--accent-copper: #B87333`; `--accent-teal: #008080`; `--accent-orange: #D46A00` (gas-lamp glow); `--accent-ivory: #FFFFF0`
- dark: Gaslamp Night (`@media (prefers-color-scheme: dark)` + `.dark` class precedence); `--bg-primary: #1C110B` (sepia-charcoal); `--bg-secondary: #2A1A10` (raised leather/wood); `--text-primary: #F5DEB3`; `--text-secondary: #C9A96A` (aged brass); `--primary: #D9C766` (brightened brass); `--text-success: #3EC1C1`; `--text-error: #E5735F`; borders shift to brass/copper
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sharp ornate corners); `--shadow-sm: 0 2px 6px rgba(60,30,10,0.35)`; `--shadow-md: 0 0 10px rgba(0,0,0,0.5)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes gear-rotate` `20s linear infinite` (meshed gears `animation-direction: reverse`); `prefers-reduced-motion: reduce` disables gear rotation, 3D tilts, shimmer, glow pulsing

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'IM Fell English', serif` (headings/display) + optional `'IM Fell English SC'` (small-caps eyebrow labels); `--font-base: 'Crimson Text', serif` (body)
- scale: fluid `clamp()` scale; light-mode display headings use `text-shadow: 1px 1px 0 var(--accent-ivory)` (inverted/removed in dark mode)
- icons: Google Material Symbols (Outlined) only; glyphs: `settings`, `cog`, `mail`, `public`, `share`, `expand_more`, `check`, `dark_mode`, `light_mode`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (brass fill, mahogany text), `.btn--secondary` (copper outline), `.btn--danger` (oxblood fill, distinct in both themes); loading renders rotating brass ring or animated gear icon
- card: `.card` with `--bg-secondary` (ivory/leather), ornate double brass frames (`border` + `outline` with `outline-offset` or inset `box-shadow`), optional gentle 3D tilt on hover
- other: CSS-only parchment & leather textures via layered `radial-gradient` / `repeating-linear-gradient` / `repeating-conic-gradient` (do NOT reference `parchment-texture.jpg`); pure-CSS gears (`repeating-conic-gradient` teeth) or Material Symbols; gaslamp halo `box-shadow: 0 0 24px rgba(212,106,0,0.45)` + radial light pools; schematic `::before` `repeating-linear-gradient` overlays (`pointer-events: none`); `html { background-color: var(--bg-primary); }` + synchronous theme init in `script.js`; hand-written CSS + strict BEM

## SECTIONS
- header: sticky brass-bordered bar; text logo + small gear icon; anchor links; theme toggle; mobile accessible disclosure (`aria-expanded`, `aria-controls`)
- hero: full-viewport stage with `perspective: 1000px` + `transform-style: preserve-3d` layered `translateZ`/tilt; counter-rotating gear cluster; gaslamp radial glow behind headline; schematic grid overlay; IM Fell English H1 with vintage `text-shadow`; adventuring hook paragraph; primary brass CTA + secondary copper outline CTA
- features: eyebrow label, headline, intro; 3 `.card`s each with gear-shaped icon medallion (Material Symbol inside CSS brass cog), title (precision engineering, imaginative craft, adventurous spirit), supporting copy
- how_it_works: 3 steps joined by dashed brass "conveyor" line (horizontal desktop, vertical mobile); rotating gear medallion with step number, short title, 1-sentence description
- testimonials: 3 ornate brass-framed cards on sepia-tinted band; CSS-only circular monogram medallion avatar (IM Fell English initials), oversized decorative quotation mark, quote, name, title/role
- pricing: 3 tiers (Apprentice, Artisan, Grand Artificer); middle tier emphasized (elevated, brighter brass frame, "Most Distinguished" ribbon badge); price, Material check feature list, CTA; optional keyboard-accessible Monthly/Annual toggle (`aria-pressed`, `aria-live`)
- faq: 5-6 button-based accordion items (one open at a time, rotating chevron, `grid-template-rows` / `max-height` CSS transition)
- cta: full-width band (mahogany light mode / gaslamp-night with orange lamp glow dark mode); headline, sentence, email `.input-group` with loading/success/error + `aria-live`
- footer: brass double-rule top border; 3-4 secondary link columns (Product, Company, Resources, Legal), generic Material Symbol icons (`mail`, `public`, `share`), copyright

## DO / DONT
- do: synthesize parchment & leather textures purely in CSS; counter-rotate meshed gears; invert/remove light-mode `text-shadow` in dark mode; apply theme synchronously in deferred `script.js`
- dont: reference `parchment-texture.jpg` or any local image/icon file; use `#ffffff` or inline SVGs; use large border-radii; run gear rotation or 3D tilts under `prefers-reduced-motion`
