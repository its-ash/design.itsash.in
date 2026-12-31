# THEME: Light Academia
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Light Academia (2020-present): warm creams, beige, soft gold, sage; sunlit libraries, linen, pastoral scholarship; serif typography; gentle, airy, hopeful, romantic learning
- brand: Invent a coherent scholarly product (e.g. reading-and-learning companion or digital study library); romantic, scholarly English copy (sunlit libraries, marginalia, pastoral learning), no lorem ipsum

## TOKENS
- light: `--color-bg:#f7f0e3`; `--color-surface:#fffdf7`; `--color-surface-strong:#efe4c9`; `--color-border:#d8c9a3`; `--color-text:#3b3226`; `--color-text-muted:#7a6d55`; `--color-primary:#a97142`; `--color-accent:#7c8b5f`; `--color-gold:#c9a24a`; `--bg-image` sunlit radial gold glow on page background; `--gold-rule` thin gold hairline rule; semantic aliases `--primary:var(--color-primary)`, `--secondary:var(--color-accent)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--text-success:#5f7047` (deep sage), `--text-error:#a4543f` (warm brick), `--border-default`, `--border-success`, `--border-error`; never pure `#ffffff` (use `#fefefe` if needed)
- dark: "Candlelit library" counterpart under both `@media (prefers-color-scheme: dark)` and `html.dark`: `--color-bg:#221c13`; `--color-surface:#2b2418`; `--color-surface-strong:#3b3120`; `--color-border:#554732`; `--color-text:#f1e9d6`; `--color-text-muted:#b5a789`; `--color-primary:#c9925e`; `--color-accent:#a3b384`; `--color-gold:#d4b56a`; deeper shadows; dimmer radial glow; filled primary button inverts to dark espresso text on lightened tan
- shape: Adopt canonical Light Academia radius, shadow, and space scales (`--space-24` airy vertical rhythm); `--spacing-gap`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--z-dropdown`; `--z-modal`; `--z-toast`; relax fixed `background-attachment` to `scroll` on small viewports for performance

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` with `preconnect`: **Lora** (body serif, `--font-sans`), **Playfair Display** (display serif, `--font-display`), **Cormorant Garamond** (alternate serif), **Courier Prime** (mono, `--font-mono`)
- scale: Canonical Light Academia text-size scale with fluid `clamp()` for hero/display sizes
- icons: Google Material Symbols (Outlined) only; sun/moon theme toggle, gold feature icons, sage check icons, decorative quotation marks (CSS or Material Symbol), accordion chevron, close icon; zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--color-primary` fill, cream text in light / dark espresso text in dark), `.btn--gold` (gold border emphasis), `.btn--danger` (distinct in both themes); hover: gold border + `--color-surface-strong` bg; `:focus-visible` 2px `--color-primary` outline, 2px offset
- card: `.card` `--color-surface`, 1px `--color-border`, `--radius-md`, `--shadow-sm`, gold hairline `::before` top rule; `.card--skeleton` shimmer; empty state with Material Symbol + guidance text
- other: Hand-written custom CSS ONLY (NO Tailwind or utility framework; layers: tokens -> base/reset -> components `.nav`, `.btn`, `.card`, `.input`, `.badge` -> page sections -> dark-mode overrides -> motion preferences; strict BEM); `.input` italic muted placeholder, gold focus ring via `color-mix()` with `rgba()` fallback, `.form-field__error`

## SECTIONS
- header: Sticky `.nav` with `.nav::after` gold hairline bottom rule; Playfair Display wordmark; anchor links (Features, How It Works, Testimonials, Pricing, FAQ) with gold hover underlines; theme toggle; `.btn--primary` CTA; collapses below ~768px
- hero: Full-width centered flex column over sunlit radial glow (`--bg-image`), airy `--space-24` rhythm; `.badge` (e.g. "Now enrolling - Autumn term"), fluid `clamp()` Playfair Display headline, Lora copy, `.btn--primary` + ghost `.btn`
- features: 3 `.card` items in flex row -> column on mobile; gold Material Symbol, serif title, Lora description
- how_it_works: 3 numbered steps with oversized gold serif numerals separated by gold hairline rules; vertical stack on mobile
- testimonials: 3 `.card` quotes in italic Lora with decorative gold quotation mark (CSS or Material Symbol), `--color-text-muted` attribution (name + role)
- pricing: 3 `.card` tiers; middle tier featured (`--color-surface-strong` bg, gold border, `.badge` "Most popular", slight elevation); sage check Material Symbols + CTA
- faq: Accessible 4-6 item accordion (real `<button>` + chevron + CSS-animated panel, NEVER a modal)
- cta: Full-bleed panel on `--color-surface-strong` with gold hairline rules, serif headline, `.input` + `.btn--primary` newsletter form
- footer: Gold hairline top rule; secondary link columns (Product, Company, Resources, Legal) in `--color-text-muted`, small print

## DO / DONT
- do: Repeat signature sunlit radial gold glow (`--bg-image`) and thin gold hairline rule (`--gold-rule`) under `.nav`, atop every `.card`, and beneath section headings; provide `rgba()` fallback for `color-mix()` focus ring; move focus to target heading on smooth anchor scroll
- dont: Do NOT use Tailwind or any utility framework; do NOT use `#ffffff` or turn FAQ into a modal
