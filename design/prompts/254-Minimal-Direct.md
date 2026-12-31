# THEME: Minimal & Direct
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss; white-space heavy, maximum breathing room, essential content only, zero decorative elements, `no box-shadow` (clean borders only), fast load, direct messaging
- brand: direct minimal English product copy; zero lorem ipsum where real copy can be written

## TOKENS
- light: monochromatic primary; page bg `#fefefe` (never `#ffffff`); one single accent color reserved exclusively for primary CTA; black/dark-grey text; secondary colors only for critical CTAs, all supporting elements neutral; tokens: `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: mandatory under `@media (prefers-color-scheme: dark)` + `.dark` class; contrast-paired light text on dark bg; `localStorage` persistence + `prefers-color-scheme` fallback + visible toggle (`aria-pressed`/`aria-label`)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` defined as tokens but unused (`no box-shadow`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; single-column centered container `max-width: 680px; margin: 0 auto; padding: 4rem 2rem`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; minimal animations (`transition: var(--transition-normal)` on state changes + `scroll-behavior: smooth` only; zero parallax or heavy effects)

## TYPOGRAPHY & ICONS
- fonts: `--font-base` clean geometric sans (Inter or Poppins) via Google Fonts
- scale: body `font-size: 18-20px; line-height: 1.6`
- icons: Google Material Symbols/Icons only; zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: subtle hover brightness shift; only hero and final CTA buttons use the single accent color, all other buttons neutral (outline/text); `.btn-danger` visually distinct in both themes
- card: `--bg-secondary`, subtle clean `--border-default`, no `box-shadow`; hover `translateY(-2px)` or subtle border shift; `.skeleton` shimmer + empty-state fallback defined; recommended pricing tier highlighted via distinct border/accent + text label (not color alone)
- other: Tailwind CSS (or custom CSS via `@layer`/`@apply`) mapped to CSS variables + generic `.btn`/`.card`/`.section`; one consistent naming convention (BEM or fixed utility set, never mixed)

## SECTIONS
- header: minimal nav with theme toggle (`aria-pressed`/`aria-label`)
- hero: single-column (`max-width: 680px`), direct headline, minimal copy, primary CTA in reserved accent color
- features: 3 feature cards (neutral, clean borders, no shadows)
- how_it_works: 3 concise steps
- testimonials: minimal testimonial cards
- pricing: 3 tiers, recommended tier distinguished by border/accent + label
- faq: semantic `<details>`/`<summary>` (or `aria-expanded` accordion), CSS transition
- cta: final CTA using reserved accent button + email `.input-group`
- footer: secondary links

## DO / DONT
- do: maximize whitespace (`680px` single-column measure, `18-20px` body at `1.6` leading), use clean borders only, reserve the accent color strictly for hero and final CTA
- dont: render `box-shadow` anywhere, add decorative visuals/parallax/heavy animations, or use `#ffffff`
