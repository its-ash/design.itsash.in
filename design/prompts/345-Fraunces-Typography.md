# THEME: Fraunces Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typography-Driven; premium, old-money, classic-editorial aesthetic (heritage, fintech, editorial); generous whitespace, oversized serif numerals, drop-cap or italic Fraunces accents.
- brand: Premium old-money editorial English copy ("A legacy of quiet confidence", "Built for those who think in decades"); real theme-appropriate copy in every section, zero lorem ipsum.

## TOKENS
- light: `--primary: #C4B773`; `--secondary: #114A34`; `--bg-primary` warm off-white fitting heritage mood (e.g., `#F7F3E8` or `#fefefe`, never `#ffffff`); plus `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: all light tokens overridden under `@media (prefers-color-scheme: dark)` and `.dark` with dark-bg/light-text contrast pairings enforced in both themes.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `prefers-reduced-motion` honored.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` Fraunces (`--font-base: 'Fraunces', serif`) for all display/headline text; complementary Google Font (e.g., Inter or Roboto) optional for body copy; `--tracking-tight: -0.02em`; `--leading-tight: 0.9`.
- scale: headings & hero text use `Fraunces`, `letter-spacing: -0.02em`, `line-height: 0.9`; hero headline strictly left-aligned at ~50% viewport-width scale; oversized serif numerals for How It Works; drop-cap or italic Fraunces accents in testimonials.
- icons: Google Material Symbols exclusively (theme toggle, FAQ chevron, form validation); no raw inline SVGs, local icon files, or emoji.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`.
- card: `.card` for Features, Pricing, Testimonials.
- other: `.input-group` used for FAQ search and newsletter signup (Final CTA/Footer); one consistent naming convention (BEM or fixed utility set, never mixed).

## SECTIONS
- header: navigation + visible theme toggle (`aria-pressed` / `aria-label`).
- hero: signature visual: isolated, strictly left-aligned large Fraunces headline (~50% viewport-width feel, `-0.02em` tracking, `0.9` leading) on solid `--secondary` (`#114A34`) background with `--primary` (`#C4B773`) text.
- features: 3 cards with editorial heritage framing.
- how_it_works: 3 steps featuring oversized Fraunces serif numerals.
- testimonials: quote cards with drop-cap or italic Fraunces accents.
- pricing: 3 tiers.
- faq: FAQ search input + accordion with rotating Material chevron.
- cta: Final CTA with newsletter signup input group.
- footer: secondary links + newsletter signup if placed here.

## DO / DONT
- do: apply `Fraunces`, `-0.02em` tracking, and `0.9` leading globally on all headings and hero display text; enforce light/dark contrast pairings.
- dont: use pure `#ffffff` light background; mix naming conventions; use raw inline SVGs, local icon files, or emoji icons.
