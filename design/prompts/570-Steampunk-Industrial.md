# THEME: Steampunk Industrial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Mechanical, Victorian, ornate, industrial, adventure; brass gears, copper piping, Victorian machinery, weathered metal, steam-powered clockwork
- brand: Invented English-only steampunk brand/product (e.g., `The Aetherworks Engine`); dark mode is the default cosmic-void mood; light mode is "daylight workshop" (weathered paper, aged brass)

## TOKENS
- light: "Daylight Workshop"; weathered-paper background (e.g., `#f4e9d8`, or `#fefefe` where near-white needed; never `#ffffff`) paired with dark text tokens and aged brass borders
- dark: Default mood (`@media (prefers-color-scheme: dark)` & `.dark`); `--primary: #CD7F32` (bronze); `--secondary: #B87333` (copper); `--bg-primary: #0D1B33` (dark navy); `--bg-secondary: #1A0F1F` (deep purple); `--text-primary` (light high-contrast); `--text-secondary: #8B7355` (warm brown); `--text-success`; `--text-error`; `--border-default: #4A3C28` (aged brass); `--border-error`; `--border-success`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` (metallic depth via layered box-shadows + warm bronze glows); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; `filter: sepia()` for aged imagery/texture layers
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS `@keyframes rotate` for gears; clockwork tick pulse on section dividers; CSS-only steam particle drift (blurred animated pseudo-elements); `prefers-reduced-motion` disables gear rotation and steam drift

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Victorian heading serif (e.g., `Cinzel` or `Playfair Display`) + industrial serif/sans body (e.g., `Crimson Text` or `Roboto Slab`) bound to `--font-base`
- scale: Fluid typography; high-contrast Victorian display headings paired with readable industrial body text
- icons: Google Material Symbols only (e.g., `settings` rotated via CSS keyframes for gears, social icons, UI controls)

## COMPONENT OVERRIDES
- btn: Brass-colored border, metallic gradient or `box-shadow` depth; hover brass shimmer (brightness/glow shift); warm-bronze focus ring; loading spinner via CSS-animated Material icon; `.btn-danger` distinct in both modes
- card: `--bg-secondary`, aged-brass border, metallic `--shadow-md`; hover `translateY(-2px)` + brass shimmer on border
- other: Reusable `.gear` and `.pipe` classes; forms present in both Final CTA and Footer newsletter

## SECTIONS
- header: Sticky nav, brand title, anchor links, theme toggle, CTA
- hero: Headline, subcopy, dual CTAs, animated rotating Material gear cluster background, CSS steam drift
- features: 3 cards, each with rotating Material `settings` gear icon, title, description
- how_it_works: 3 numbered clockwork steps joined by `.pipe` / track styling
- testimonials: 3 quotes with initials or Material icon avatars, names, roles
- pricing: 3 tiers; middle tier highlighted as `Most Popular` with distinct brass treatment; feature list + CTA
- faq: Accessible accordion (`<details>`/`<summary>` or ARIA accordion)
- cta: Full-width band with email form + `aria-live` feedback
- footer: Brand blurb, secondary link columns, newsletter form, Material Symbol social icons, copyright

## DO / DONT
- do: Use Material `settings` + `@keyframes rotate` for gears and pseudo-elements for steam drift; in Edit Mode modify only CSS for existing classes with zero new HTML or behavioral JS
- dont: Use `#ffffff` in light mode, inline SVGs, local icon files, or mixed naming conventions
