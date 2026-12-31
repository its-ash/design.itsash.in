# THEME: Manrope Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typography-driven monochrome black/white SaaS; Manrope SemiBold display type, -4% tracking, 90% leading, strictly left-aligned text everywhere, flat solid backgrounds; zero photography, zero gradients, zero decorative imagery.
- brand: Fictional contemporary SaaS in typography/branding/UI-tooling (e.g., type-scaling and brand-typography toolkit for product teams); confident clarity-first English copy; no lorem ipsum; footer `href="#"` allowed only for unspecified targets with meaningful link text.

## TOKENS
- light: `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #f4f4f4`; `--text-primary: #000000`; `--text-secondary: #555555`; `--primary: #000000`; `--secondary: #fefefe`; `--border-default: #e4e4e4`; `--text-success: #16a34a`; `--text-error: #dc2626`; matching `--border-success` / `--border-error`.
- dark: `--bg-primary: #0a0a0a`; `--bg-secondary: #161616`; `--text-primary: #fefefe`; `--text-secondary: #a3a3a3`; `--primary: #fefefe`; `--secondary: #0a0a0a`; `--border-default: #2a2a2a`; `--text-success: #4ade80`; `--text-error: #f87171`; matching `--border-success` / `--border-error`.
- shape: `--radius-sm: 6px`, `--radius-md: 12px`, `--radius-lg: 20px`; `--shadow-sm`, `--shadow-md` (subtle monochrome shadows only); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; smooth anchor scroll (`prefers-reduced-motion` disables/reduces motion).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` Manrope `400;500;600;700;800` bound to `--font-base: 'Manrope', sans-serif`; `--tracking-display: -0.04em`; `--tracking-body: 0em`; `--leading-display: 0.9`; `--leading-body: 1.6`.
- scale: Hero `clamp(3rem, 9vw, 7.5rem)`; section titles `clamp(2.25rem, 5vw, 4rem)`; card titles `1.5rem`; body `1rem-1.125rem`; captions `0.875rem`. All headings: weight `600`, `-0.04em` tracking, `0.9` line-height, `text-align: left`. Body: weight `400-500`, `1.6` line-height, `0` tracking.
- icons: Google Material Symbols (Rounded or Outlined) exclusively; `light_mode`/`dark_mode` toggle, mobile `menu`, validation `check`/`error`, pricing `check`, FAQ chevron, feature & footer social icons.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (solid `--primary`, contrasting text), `.btn--secondary` (transparent/`--secondary`, 1px `--border-default`), `.btn-danger`; Manrope 600.
- card: `.card` with `--bg-secondary`, 1px `--border-default`, `--radius-md`, subtle `--shadow-sm`, `translateY(-2px)` hover.
- other: Tailwind CSS (`@layer components` / `@apply` mapping to CSS vars, no hardcoded hex in component rules); BEM (`block__element--modifier`); sticky header gains solid bg + bottom border on scroll.

## SECTIONS
- header: sticky; Manrope 800 wordmark with tight tracking, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA; mobile `menu` opens centered overlay modal (`--z-modal`).
- hero: 2D isolated text on solid `--bg-primary`; massive left-aligned Manrope 600 headline (`clamp(3rem, 9vw, 7.5rem)`, `-0.04em`, `0.9` leading) centered vertically in viewport; short subheadline (`--text-secondary`, `max-width: 34ch`), primary + secondary buttons, optional single stat row; no imagery.
- features: 3 cards (3 cols -> 1 mobile), each with 1 Material Symbol, Manrope 600 title, 2-3 line description.
- how_it_works: 3 steps (3 cols -> 1 mobile), left-aligned oversized typographic numerals `01 / 02 / 03` (Manrope 600, tight tracking, `--text-secondary`), step title + description.
- testimonials: 3 quote cards with slightly enlarged Manrope 500 quote, monogram initials inside bordered circle avatar, name + role.
- pricing: Monthly/Annual toggle (`aria-pressed`, `aria-live` price updates, annual shows savings); 3 tiers with `check` feature lists + CTAs; middle tier elevated with solid `--primary` bg, inverted text, and "Popular" label.
- faq: 5-6 accordion items, first item may default open, rotating chevron.
- cta: full-width solid inverted band (`--primary` bg, inverted text), large Manrope 600 statement, 1 inverted primary button.
- footer: 4 link columns (Product, Company, Resources, Legal), newsletter `.input-group`, Material Symbol social icons, dynamic copyright year.

## DO / DONT
- do: strictly left-align all text across the entire page; enforce inverted contrast pairing on middle pricing tier and final CTA band in both themes.
- dont: center-align any text anywhere; use any photography, raster images, gradients, decorative imagery, raw inline SVGs, or emoji; hardcode hex values inside component rules; use `alert()` for form feedback.
