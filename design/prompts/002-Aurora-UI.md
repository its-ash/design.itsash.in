# THEME: Aurora UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Ethereal, Gradient, Premium, Animated; Glass & Soft UI category; dark mode is hero mode
- brand: English on-theme marketing copy across all sections; zero lorem ipsum

## TOKENS
- light: `--bg-primary` soft atmospheric near-white (`#fefefe` blended with faint aurora tint, e.g. `#f7f5ff`, never pure `#ffffff`); `--primary`, `--secondary`, `--bg-secondary` (translucent glass), `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; aurora palette `--aurora-blue:#0080FF`, `--aurora-magenta:#FF1493`, `--aurora-cyan:#00FFFF`, plus purple & orange/yellow stops for complementary pairs (`blue<->orange`, `purple<->yellow`); `.aurora-blob` uses `mix-blend-mode:multiply`
- dark: hero mode; deep atmospheric near-black navy bg (e.g. `#0a0e1a`) with luminous flowing aurora gradients; `.aurora-blob` uses `mix-blend-mode:screen` and `filter:saturate(1.2)`; tokens under `@media (prefers-color-scheme: dark)` and `.dark`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--glass-blur` (frosted glass `backdrop-filter:blur(...)`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS (CDN/build) or custom CSS with `@layer`/`@apply` mapped to vars + `.btn`, `.card`, `.input-group`, `.section`, `.aurora-bg`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; continuous `@keyframes` 8-12s gradient position shifts & hue drift (`background-size:200% 200%`, `radial-gradient` + `conic-gradient` blue->purple->pink->teal); freeze or drastically reduce under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-heading` (e.g. `Poppins`), `--font-base` (e.g. `Inter`) via Google Fonts `<link>`/`@import`
- scale: fluid `clamp()` sizing across headings and body
- icons: Google Material Symbols only (sun/moon theme toggle, feature icons, modal close)

## COMPONENT OVERRIDES
- btn: primary uses blue->magenta gradient fill; secondary uses frosted glass; `.btn-danger` distinct in both themes
- card: frosted glass (`--bg-secondary` + `--glass-blur` `backdrop-filter:blur(...)`, subtle `--border-default`, soft glow on hover `translateY(-2px)`); CSS shimmer skeleton
- other: `.aurora-blob` layered translucent gradient blobs; FAQ uses `<details>`/`<summary>` or ARIA accordion (or modal if used); FAQ search & newsletter inputs in footer/CTA

## SECTIONS
- header: frosted glass nav + visible Material Symbols sun/moon theme toggle (`aria-pressed`, `aria-label`)
- hero: full-viewport animated aurora mesh-gradient (`radial-gradient` + `conic-gradient`), headline + subheadline, gradient primary CTA + secondary glass button, subtle scroll indicator
- features: 3 glass cards with Material Symbol icon, title, description, hover lift
- how_it_works: 3 numbered steps in flex row (stack on mobile), visually connected by gradient line or arrow icons
- testimonials: 3 quote cards with gradient-filled initials circle avatar placeholder, quote, attribution
- pricing: 3 tiers (Free, Pro, Enterprise); Pro highlighted & elevated with "Most Popular" badge and strongest aurora gradient treatment
- faq: accessible animated accordion (`<details>`/`<summary>` or ARIA)
- cta: full-width gradient band, headline, primary button (optional newsletter signup)
- footer: secondary links (About, Privacy, Terms, Contact, Social), theme toggle, copyright, newsletter signup

## DO / DONT
- do: treat dark mode as hero mode (`#0a0e1a`-like navy + `mix-blend-mode:screen`); freeze/reduce 8-12s aurora animations on `prefers-reduced-motion`
- dont: never use pure `#ffffff` in light mode; never use raw inline SVGs or local icon files
