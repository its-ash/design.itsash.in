# THEME: FinTech Financial Platform
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s FinTech; premium, dark, trustworthy; dark obsidian/charcoal surfaces with gold accents, minimalist data visualizations, subtle gold hover glows, modern dashboard aesthetic.
- brand: Premium English FinTech brand with realistic financial copy; zero lorem ipsum.

## TOKENS
- dark: Default primary theme (`:root`); `--primary:#FFD700` (Gold); `--secondary:#C9A84C` (Soft Gold); `--bg-primary:#1A1A1A` (Dark Grey); `--bg-secondary:#000000` (Black); `--bg-elevated:#333333` (Charcoal); `--text-primary:#FFFFFF`; `--text-secondary:#C9C9C9`; `--text-success`; `--text-error`; `--border-default:rgba(255,215,0,0.15)`; `--border-error`; `--border-success`.
- light: Alternate mode via `.light` and/or `@media (prefers-color-scheme: light)`; use `#fefefe` (never pure `#ffffff`) for near-white surfaces paired with dark text tokens; maintain WCAG AA contrast on gold accents.
- shape: `--radius-sm:6px`; `--radius-md:8px`; `--radius-lg:16px`; `--shadow-sm`; `--shadow-md`; `--glow-gold:0 0 15px rgba(255,215,0,0.2)`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`.
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; scroll-triggered Hero incremental number counters (`@keyframes counter-increment` style, `aria-live` final value announcement); disable glow pulses, counters, and transforms under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` via Google Fonts `<link>`.
- scale: Large bold hero headline, medium section headings, body text min 16px.
- icons: Google Material Symbols exclusively (security shield, chart, credit card, transaction arrows, checkmarks, FAQ chevrons). Exception: Hero's minimalist chart visualization may use CSS-only bars/gradients/animated widths or one CSS-styled `<svg>` chart, never ad-hoc inline SVG UI icons.

## COMPONENT OVERRIDES
- btn: `.btn-primary` (gold `--primary` fill, dark text), `.btn-outline` (gold border on dark), `.btn-ghost`, `.btn-danger` (distinct in both themes); hover applies `--glow-gold` + slight brightness shift.
- card: `--bg-elevated` or `#1A1A1A` over `#000000`, `--border-default`, `--radius-md`; hover applies `--glow-gold` + `translateY(-2px)`; middle `.pricing-card` visually elevated (gold border, glow, "Most Popular" badge) and distinct in both themes.
- other: Gold focus outline ring on inputs; consistent BEM naming (`.hero__title`, `.pricing-card__badge`, `.faq-item--open`), Tailwind utilities allowed if mapped to CSS vars/semantic classes; dark blurred backdrop overlay for modals (FAQ / "Talk to Sales").

## SECTIONS
- header: Brand mark, anchor nav, sun/moon theme toggle (`aria-pressed`, `aria-label`, `localStorage`).
- hero: Bold headline, subcopy, primary/outline CTAs, minimalist CSS/chart visualization, scroll-triggered animated number counters (transactions processed, AUM, active users) with `aria-live` final value.
- features: 3 cards with Material Symbols icons and FinTech copy.
- how_it_works: 3 steps in responsive flex layout.
- testimonials: 3 realistic quotes with names and roles.
- pricing: 3 tiers with feature lists, highlighted middle "Most Popular" tier, and "Talk to Sales" modal trigger if applicable.
- faq: Accessible accordion (`aria-expanded`, `aria-controls`) + optional FAQ search input.
- cta: Final CTA with email `.input-group` (gold focus ring, `aria-live` validation).
- footer: Secondary link columns (Product, Company, Legal, Social) and theme toggle.

## DO / DONT
- do: Keep dark mode (`#1A1A1A`/`#000000` + `#FFD700`) as primary default while supporting `.light` (`#fefefe`); verify WCAG AA contrast for gold pairings in both themes.
- dont: Never place gold text on gold backgrounds; never use `#ffffff` in light mode; never replace Material Symbols with ad-hoc inline SVG icons; never use inline CSS or lorem ipsum.
