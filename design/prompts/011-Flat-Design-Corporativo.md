# THEME: Flat Design Corporativo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate SaaS Flat Design; sharp corners, solid colors, zero gradients, zero glassmorphism, clean grid-based layout, clear typographic weight hierarchy
- brand: realistic corporate SaaS product; English copy only

## TOKENS
- light: `--primary:#007BFF`; `--secondary:#343A40`; `--bg-primary:#F8F9FA`; `--bg-secondary:#FFFFFF` (`#FFFFFF` reserved for button text & elevated card surfaces; use `#fefefe` elsewhere when near-white needed); `--text-primary:#343A40`; `--text-secondary:#6C757D`; `--text-success:#28A745`; `--text-error:#DC3545`; `--text-warning:#FFC107`; `--text-info:#17A2B8`; `--border-default:#DEE2E6`; `--border-success:#28A745`; `--border-error:#DC3545`
- dark: mandatory override via `@media (prefers-color-scheme: dark)` + `.dark`; dark bgs `#1E2226`, `#252A30` paired with light text `#F8F9FA`, `#ADB5BD`; `--primary:#3D9BFF`
- shape: `--radius-sm:2px`; `--radius-md:4px` (4px max for flat discipline); `--radius-lg:6px`; `--shadow-sm:0 2px 4px rgba(0,0,0,0.1)`; `--shadow-md:0 4px 8px rgba(0,0,0,0.12)`; container `max-width:1120px`; breakpoints `1024px`, `768px`, `480px`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:0.15s ease-out`; `--transition-normal:0.2s ease-out`; `--ease-standard:ease-out`; disable transforms/shimmer under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Lato',sans-serif`; Google Fonts **Lato** (400, 700, 900)
- scale: clear hierarchy driven by Lato weights 400, 700, 900
- icons: Google Material Symbols exclusively (features, steps, FAQ chevrons, footer socials, theme toggle, pricing checks)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (`background:var(--primary); color:#FFFFFF`), `.btn-secondary` (ghost), `.btn-danger`; focus 2px outline in `--primary`; `.is-loading` CSS spinner; `:disabled` `opacity:0.5; filter:grayscale(0.5)`
- card: `.card` on `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; `.skeleton` shimmer defined in CSS (not required on load)
- other: plain CSS (Tailwind-style conventions allowed if mapped to CSS variables) with consistent generic classes (`.btn`, `.btn-primary`, `.card`, `.section`, `.container`) or BEM, never mixed; modal skipped unless demanded; optional footer newsletter `.input-group`

## SECTIONS
- header: sticky; logo (text + Material icon), nav links, theme toggle, `.btn-primary` CTA; CSS-driven keyboard-operable mobile hamburger menu
- hero: flat solid `--primary` background block or split layout; headline, subheadline, `.btn-primary` + `.btn-secondary` ghost CTAs, trust indicators row with Material icons
- features: exactly 3 cards (icon, title, description) with `--bg-secondary`, `--shadow-sm`, `--radius-md`, `1px` `--border-default`
- how_it_works: 3 numbered steps in flex row with connector styling, icon + title + text
- testimonials: 3 quote cards with initials in a flat colored circle avatar, quote, name/role
- pricing: 3 tiers: Basic, Pro (highlighted with `--primary` border + "Most Popular" badge), Enterprise; Material check icons list, price, CTA
- faq: `<details>`/`<summary>` accordion (no JS needed), styled chevron rotating on `[open]`
- cta: full-width `--primary` band with headline + button
- footer: brand blurb; columns (Product, Company, Legal); Material Symbols social icons; copyright bar; optional newsletter signup

## DO / DONT
- do: enforce flat discipline (sharp corners `<=4px` on cards, solid colors, crisp 1px borders, Lato 400/700/900 hierarchy); implement FAQ via `<details>`/`<summary>`
- dont: use gradients, glassmorphism, inline SVGs, local icon files, or extra sections/placeholders beyond the 9 specified
