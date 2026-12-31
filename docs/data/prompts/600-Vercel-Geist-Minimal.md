# THEME: Vercel Geist Minimal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Developer Infrastructure; extreme minimalism, shadow-as-border, Geist Sans, compressed typography, pure white canvas with dark terminal block
- brand: Invent short name for fictional developer-infrastructure/deployment platform; specific English copy; no lorem ipsum

## TOKENS
- light: `--primary:#171717`; `--primary-hover:#333333`; `--secondary:#4d4d4d`; `--bg-primary:#ffffff` (mandatory theme exception, never `#fefefe`); `--bg-secondary:#fafafa`; `--bg-tertiary:#ebebeb`; `--text-primary:#171717`; `--text-secondary:#4d4d4d`; `--text-success:#0a72ef` (Develop Blue doubles as success); `--text-error:#cc3d33` (darkened Ship Red for 4.5:1 on white); `--border-default:rgba(0,0,0,0.08)`; `--border-error:rgba(204,61,51,0.6)`; `--border-success:rgba(10,114,239,0.5)`; workflow accents (icons/pill badges/small accents only, never body text; darken if small text fails AA: Ship `#cc3d33`, Preview `#b01570`, Develop `#0859b8`): `--accent-ship:#ff5b4f` (`--accent-ship-tint:rgba(255,91,79,0.08)`), `--accent-preview:#de1d8d` (`--accent-preview-tint:rgba(222,29,141,0.08)`), `--accent-develop:#0a72ef` (`--accent-develop-tint:rgba(10,114,239,0.08)`)
- dark: Mandatory override despite source marking "not recommended"; `--bg-primary:#0a0a0a`; `--bg-secondary:#111111`; `--bg-tertiary:#1a1a1a`; `--text-primary:#fafafa`; `--text-secondary:#a1a1a1`; `--primary:#fafafa`; `--primary-hover:#e0e0e0`; `--text-success:#4d94ff`; `--text-error:#ff7a70`; `--shadow-border:0 0 0 1px rgba(255,255,255,0.12)`; dark `--shadow-md` flips ring to white `0.12` and highlight to `inset 0 1px 0 rgba(255,255,255,0.06)`; accent tints deepen to `rgba(...,0.15)`
- shape: `--shadow-border:0 0 0 1px rgba(0,0,0,0.08)` replaces ALL traditional `border:` rules; `--shadow-sm:0 1px 2px rgba(0,0,0,0.05)`; `--shadow-md:0 0 0 1px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.04), 0 8px 24px rgba(0,0,0,0.06), inset 0 1px 0 rgba(255,255,255,0.8)`; `--shadow-md-hover:0 0 0 1px rgba(0,0,0,0.12), 0 2px 4px rgba(0,0,0,0.05), 0 16px 32px rgba(0,0,0,0.08), inset 0 1px 0 rgba(255,255,255,0.8)`; `--radius-sm:6px` (buttons/inputs); `--radius-md:8px` (cards); `--radius-lg:16px`; `--radius-pill:9999px` (badges); `--spacing-gap:1.5rem`; centered `max-width:1080px`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.16, 1, 0.3, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Geist', sans-serif` (400 body, 500 UI, 600 headings); `--font-mono:'Geist Mono', monospace` (terminal/numeral accents); global `font-feature-settings:'liga'` on `body`
- scale: `--tracking-display:-0.06em` (`-2.88px` @ `48px`); `--tracking-h2:-0.04em` (`-2.4px` @ `48px`); `--tracking-body:-0.011em`; hero `<h1>` Geist 600 `clamp()` up to ~56px
- icons: Google Material Symbols Outlined (`rocket_launch`, `visibility`, `bolt`, `code`, `check`, `close`, `error`, `expand_more`, `arrow_forward`, `light_mode`, `dark_mode`, `progress_activity`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--radius-sm` (6px), Geist 500; `.btn--primary` bg `--primary`, text `--bg-primary` (inverts in dark); `.btn--secondary` transparent + `--shadow-border`, hover `--bg-secondary`; double focus ring `0 0 0 2px var(--bg-primary), 0 0 0 4px var(--accent-develop)`; `.btn--danger` `#cc3d33` + white text (light), `#ff5b4f` + `#171717` text (dark); `.btn--loading` spinning `progress_activity`
- card: `--radius-md` (8px), `--shadow-md` stack, hover `translateY(-2px)` + `--shadow-md-hover`
- other: Tailwind CSS CDN allowed ONLY for layout utilities (flex, grid, spacing, breakpoints) while BEM classes in `style.css` handle all themed components; `.input-group` uses `--shadow-border` rings (focus Develop Blue, valid `--border-success` + `check`, invalid `--border-error` + `error`) + light-on-dark inverse variant for Final CTA; no modal required

## SECTIONS
- header: sticky; wordmark (Geist 600, tight tracking; pure-CSS triangle mark allowed), anchors (Features, How It Works, Pricing, FAQ), theme toggle, compact `.btn--primary`; bottom hairline via `box-shadow` (`0 1px 0` ring color), never `border`
- hero: Develop Blue tinted pill badge (`--radius-pill`) + `bolt`; display `<h1>` (`--tracking-display`); `--text-secondary` subheadline; primary + secondary CTAs; CSS-only Geist Mono terminal card (`#171717` dark block on white canvas, CSS traffic-light dots, `--shadow-md`, no images)
- features: `--bg-secondary`; 3 cards with Material Symbol inside `--radius-pill` tinted badge: Develop Blue (`bolt`), Preview Pink (`visibility`), Ship Red (`rocket_launch`)
- how_it_works: `--bg-primary`; 3 steps with Geist Mono numerals `01 / 02 / 03`, titles, descriptions
- testimonials: `--bg-secondary`; 3 cards with quote, CSS-generated initials avatar circle (`--bg-tertiary`, Geist 500), name + role
- pricing: `--bg-primary`; 3 tiers: Hobby (free, secondary), Pro ("Most Popular" Develop Blue pill badge, `--shadow-md-hover`, primary), Enterprise (secondary); `check` icons
- faq: `--bg-secondary`; centered `max-width:720px`; 5-6 items (`grid-template-rows: 0fr -> 1fr`, rotating `expand_more`)
- cta: inverted full-bleed band (bg `--primary` light; `#111111` + white ring dark; paired light text); compressed headline + inverse email `.input-group` -> loading -> success (`check` + `aria-live`)
- footer: top hairline shadow; wordmark + one-line tagline; 4 columns (Product, Company, Resources, Legal); copyright row

## DO / DONT
- do: replace ALL component outlines and hairlines with `box-shadow` rings (`--shadow-border`); enforce `#ffffff` light `--bg-primary` and mandatory dark mode override
- dont: never use CSS `border:` for component outlines; never substitute `#fefefe` for `#ffffff`; never use pure workflow hues (`#ff5b4f`, `#de1d8d`, `#0a72ef`) on small text without contrast-safe darkening
