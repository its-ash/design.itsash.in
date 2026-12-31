# THEME: Mid-Century Modern
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1940s-1960s Mid-Century Modern & Space Age retro elegance (Eames-inspired): clean lines, organic curves, muted vibrant color, atomic starbursts.
- brand: coherent fictional atomic-era flavored brand; real English marketing copy across every section; CSS textures and starburst ornaments only.

## TOKENS
- light: (default): `--bg-primary: #FFF8DC` (cream; never `#ffffff`, `#fefefe` only if near-white needed); `--bg-secondary: #F7EDD3` (deeper cream for cards); `--primary: #D4A017` (mustard); `--secondary: #008080` (teal); `--accent: #CC5500` (burnt orange); `--olive: #6B8E23`; `--pink: #D4A0A0`; `--wood: #8B6914`; `--text-primary: #36454F` (charcoal); `--text-secondary: #5C6B74`; `--text-success: #3F6212`; `--text-error: #A93226`; `--border-default: #36454F`; `--border-error: #A93226`; `--border-success: #3F6212`. Explicit pairs: mustard -> charcoal text; teal -> cream text; burnt orange -> cream text (bold, uppercase, >=1rem).
- dark: (`@media (prefers-color-scheme: dark)` on `:root:not(.light)` & `.dark` on `<html>`, shared block): `--bg-primary: #212B32`; `--bg-secondary: #2B3740`; `--text-primary: #FFF8DC`; `--text-secondary: #C9C0A6`; `--primary: #E8B84B`; `--secondary: #45A8A8`; `--accent: #E8763E`; `--olive: #A3C168`; `--pink: #DDB3B3`; `--wood: #C79A57`; `--text-success: #A3C168`; `--text-error: #E8836E`; `--border-default: #F1E6C4`; `--border-error: #E8836E`; `--border-success: #A3C168`.
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px` (sharp corners everywhere; organic shapes strictly `border-radius: 50%` and `clip-path: ellipse()`, never rounded rectangles); `--shadow-sm: 0 2px 8px rgba(0,0,0,0.08)`, `--shadow-md: 0 6px 16px rgba(0,0,0,0.12)`; 2px solid `--border-default`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`.
- motion: `--transition-fast: 200ms`, `--transition-normal: 400ms`, `--ease-standard: cubic-bezier(0.25, 0.46, 0.45, 0.94)`; IntersectionObserver adds `.is-visible` for opacity + `translateY` slide-in (400ms) with ~80ms sibling stagger.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Josefin Sans` bound to `--font-base: 'Josefin Sans', sans-serif`.
- scale: headings uppercase, `letter-spacing: 0.08em`; body normal-case, `line-height: ~1.6`; burnt orange surfaces require bold uppercase >=1rem cream text.
- icons: Google Material Symbols (`light_mode`, `dark_mode`, `rocket_launch`, `palette`, `bolt`, `format_quote`, `star`, `check`, `expand_more`, social icons); exception: decorative atomic starburst inline SVGs are permitted ONLY if `aria-hidden`, `pointer-events: none`, and drawn with `currentColor`.

## COMPONENT OVERRIDES
- btn: `.btn` uppercase, `letter-spacing: 0.08em`, 2px solid border, 0px corners; `.btn--primary` (mustard/charcoal), `.btn--secondary` (teal/cream), `.btn--outline` (transparent, bordered), `.btn--danger` (distinct both modes); `:focus-visible` `outline` + `box-shadow` using `--primary`.
- card: `.card` on `--bg-secondary`, 2px solid `--border-default`, 0px corners, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` highlights border in mustard (`--primary`).
- other: 2px solid `--border-default` section dividers with optional rotated-diamond center ornament; low-opacity teal/mustard/dusty-pink color blocks tinting alternating sections; CSS-gradient retro dot-grid texture overlay (~5% opacity, no image files); tapered Eames-leg `clip-path: polygon()` trapezoid pseudo-elements under pricing cards and footer; Tailwind layout utilities only (never Tailwind default colors); restore `localStorage` theme as first statement of deferred `script.js`.

## SECTIONS
- header: sticky; brand wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), always-visible Material `light_mode`/`dark_mode` theme toggle; graceful mobile collapse.
- hero: uppercase headline, subcopy, `.btn--primary` + `.btn--outline` CTAs, atomic starburst SVG ornament, organic boomerang/kidney `clip-path: ellipse()` color block, retro dot-grid texture overlay; slide-in on load.
- features: 3 `.card`s with Material Symbols (e.g., `rocket_launch`, `palette`, `bolt`), uppercase title, descriptive copy.
- how_it_works: 3 numbered steps with `border-radius: 50%` circle badges (teal/mustard/orange), connected by thin 2px line on desktop, stacked vertically on mobile.
- testimonials: 3 cards with Material `format_quote`, quote copy, name + role, 5-star Material `star` ratings with visually-hidden "Rated 5 out of 5" text, dusty pink accents.
- pricing: 3 tiers with names, prices, 4-6 features (`check` icons), per-tier `.btn` variants, tapered trapezoid leg pseudo-elements; middle tier highlighted with burnt orange border, slight elevation, and starburst "POPULAR" badge.
- faq: 4-6 items; `<button>` (`aria-expanded`/`aria-controls`) + `role="region"` panel, rotating `expand_more` (180deg), CSS transitions.
- cta: bold teal color-block section, uppercase headline, supporting line, email-capture `.input-group` form with loading -> inline success feedback.
- footer: thin 2px top divider, tapered trapezoid leg detail, brand, secondary links (About, Contact, Privacy, Terms), Material Symbol social icons (`aria-label`), dynamic copyright year.

## DO / DONT
- do: verify WCAG AA contrast on every color-block pair in both modes; use `border-radius: 50%` or `clip-path: ellipse()` exclusively for organic shapes; build textures strictly via CSS gradients.
- dont: use rounded-rectangle border-radius (keep `--radius-*: 0px`); use `#ffffff`, Tailwind default colors, inline `<script>` blocks, or inline SVGs other than `aria-hidden` `currentColor` atomic starbursts.
