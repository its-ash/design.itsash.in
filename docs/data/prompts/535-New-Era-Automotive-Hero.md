# THEME: New Era Automotive Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Automotive Premium; dark-first cinematic video, giant decorative typography, top/bottom gradient overlays, luxury and performance motion.
- brand: Coherent automotive-premium marketing brand in English copy.

## TOKENS
- light: Coherent light variant via `.dark`/toggle (`localStorage`, `prefers-color-scheme` fallback); near-white `#fefefe` (never `#ffffff` as page bg); light surfaces pair with `#010101` text.
- dark: Primary default theme; `--primary:#010101`; `--bg-primary:#010101`; `--bg-secondary:#272835`; `--text-primary:#FFFFFF`; `--text-secondary:#EEEFF2`; soft white `#FBFBFD`; light gray `#EEEFF2`; subtle shadow `rgba(0,0,0,0.1)`; overlay `rgba(0,0,0,0.3)`; `--secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS logo rotation animation; `prefers-reduced-motion` disables logo spinner, video autoplay motion fallback, and heavy animations.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-base`, body/UI) and `Bebas Neue` (display/decorative hero text, taglines).
- scale: Giant decorative hero text (`Bebas Neue`, 75% width, ~15% from top); bottom-right tagline `Bebas Neue` 64px desktop (scaled responsively).
- icons: Google Material Symbols only (nav cart, footer social); no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Primary CTA (`Shop Now`) uses white button token (`bg-white`) with `#010101` dark text, `rounded-lg`, ~80px horizontal padding on desktop hero (scaled down on mobile); `.btn-danger` distinct in both themes.
- card: `--bg-secondary` surface, subtle borders, elevation tokens.
- other: Tailwind CSS or `@layer`/`@apply` mapped to tokens; one consistent naming convention (BEM or fixed utility set).

## SECTIONS
- header: Flex row with CSS spinning logo, rounded Cart button (Material Symbols cart icon + label, `rounded-lg`, white bg, dark text), and theme toggle.
- hero: Full-viewport royalty-free public CDN automotive video (`object-fit:cover`, `min-height:600px`, `max-height:965px`, dark poster/gradient fallback); top and bottom 260px `linear-gradient` overlays from `rgba(0,0,0,0.3)` to `transparent`; giant centered `Bebas Neue` decorative text (~15% top, 75% width) with vertical gradient fill (white 83% opacity fading to 12% opacity); bottom CTA flex row (left: paragraph + `Shop Now` white button; right: 64px `Bebas Neue` tagline; stacks on mobile).
- features: 3 cards.
- how_it_works: 3 steps.
- testimonials: 3 cards with initials-in-styled-circle avatar placeholders (no external images), name, role, quote.
- pricing: 3 tiers with visually highlighted middle tier and full-state CTA buttons.
- faq: Accessible accordion (`<details>`/`<summary>` or ARIA `button`/`region`).
- cta: Final CTA (with optional FAQ contact/newsletter form).
- footer: Secondary links in flex columns, Material Symbols social icons, copyright line.

## DO / DONT
- do: Pair `#010101`/`#272835` dark bgs with `#FFFFFF`/`#FBFBFD`/`#EEEFF2` text, and light surfaces/buttons with `#010101` text; use `#fefefe` for near-white.
- dont: Pure `#ffffff` as page bg; local video or icon files; inline SVGs; skipping `prefers-reduced-motion` fallback for video/spinner.
