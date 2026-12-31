# THEME: AI for Business
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Brutalist editorial showroom; warm neutral `#e5e5e5` canvas, flat zero-shadow geometry, oversized condensed uppercase display type, stark black/white contrast with mint and voltage-yellow micro-accents.
- brand: Invent fictional AI-for-business brand, product, and copy; never use "Dayos", its logo, trademarks, or product names; strict BEM naming convention throughout.

## TOKENS
- light: `--color-carbon-black`: `#000000` (`--primary`, `--text-primary`); `--color-paper-white`: `#ffffff` (`--bg-secondary`); `--color-warm-canvas`: `#e5e5e5` (`--bg-primary`, never pure white page bg; use `#fefefe` where near-white needed); `--color-mist-gray`: `#f3f3f3`; `--color-ash`: `#c6c6c6` (`--border-default`); `--color-smoke`: `#979797`; `--color-slate`: `#444444` (`--secondary`, `--text-secondary`); `--color-graphite`: `#2f2f2f`; `--color-mint-chip`: `#d1ffca` (`--text-success`, `--border-success`); `--color-voltage-yellow`: `#fff100`; `--text-error`/`--border-error`: `#ff3b30`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; background `#1a1a1a`, cards `#2a2a2a`, text `#f5f5f5`, inverted `#000000` blocks unchanged, `#d1ffca` mint & `#fff100` yellow accents unchanged.
- shape: max-width `1200px` centered; section gap `80px`; card pad `24px`; element gap `16-24px` (`--spacing-gap: 1.5rem`); spacing `--spacing-8: 0.5rem`, `--spacing-16: 1rem`, `--spacing-24: 1.5rem`, `--spacing-40: 2.5rem`, `--spacing-64: 4rem`, `--spacing-80: 5rem`, `--spacing-96: 6rem`; radius `--radius-sm: 0.25rem`, `--radius-md: 0.5rem`, `--radius-lg: 2rem`, `--radius-xl: 3rem`, `--radius-pill: 4rem`; `--shadow-sm: none`, `--shadow-md: none` (flat by design, zero shadows).
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `--font-base: 'Inter', sans-serif` (SuisseIntl sub); `--font-display: 'Anton', sans-serif` (SuisseIntlCond sub, display sizes >=48px only); `--font-mono: 'JetBrains Mono', monospace` (SuisseIntlMono sub).
- scale: `--text-caption: 0.75rem` (12px/1.6/-0.03em); `--text-body-sm: 0.875rem` (14px/1.3/-0.011em); `--text-body: 1rem` (16px/1.25); `--text-subheading: 1.125rem` (18px/1.33); `--text-subheading-lg: 1.25rem` (20px/1.2); `--text-heading-sm: 1.75rem` (28px/1.3/-0.03em); `--text-heading: 2.5rem` (40px/1.1/-0.02em); `--text-heading-lg: 3rem` (48px/0.9/-0.03em); `--text-display: 5rem` (80px/0.9/-0.03em); `--text-display-xl: 8.125rem` (130px/0.9/-0.03em).
- icons: Google Material Symbols only; no inline SVGs or local icons.

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`#000000` bg, `#ffffff` text, `8px` radius, `16px 24px` pad, Inter `16px`/500); `.btn-secondary` (transparent, `1.5px solid #444444`, `#444444` text, `4px` radius, `16px` h pad); `.btn-text` (no bg/border, `#000000` text, `0-4px` radius, underline on hover).
- card: `.card` (`#ffffff` bg, `24-32px` radius, no shadow, no border, `24px` pad); `.card-inverted` (`#000000` bg, `32px` radius, `#ffffff` text, no shadow); `.card-top-arc` (`64px 64px 0 0` radius).
- other: Mint Tag (`#d1ffca` bg, `#000000` text, `64px` radius, `8px 16px` pad, `12px` JetBrains Mono 400); Voltage Highlight (`#fff100` bg or text on select email links/micro-accents); Nav Pill (`#ffffff` bg, `48px` radius floating capsule, `8rem` height, Inter `16px` 500 `#444444` links, `24px` gap).

## SECTIONS
- header: `8rem` height centered floating `#ffffff` Nav Pill (`48px` radius), Inter `16px` 500 `#444444` links (`24px` gap) + theme toggle.
- hero: 50/50 split on `#e5e5e5` canvas; left `130px` Anton 700 uppercase `#000000` headline (lh `0.9`, tracking `-3.9px`) + filled black "Schedule a Demo" button; right 3D product render placeholder (textured cubes with brand labels).
- features: 3 `.card`s on `#e5e5e5` (`#ffffff` bg, `32px` radius, `24px` pad), Mint Tag above `40px` Inter 450 uppercase `#000000` heading, `16px` `#444444` body.
- how_it_works: 3 steps with `12px` JetBrains Mono step numbers, `40px` Inter 450 uppercase headings, `16px` `#444444` body.
- testimonials: Standard cards (quote, author, role) with `.card-inverted` on one testimonial for contrast.
- pricing: 3 standard tier cards; highlight one with `.card-inverted` or Mint Tag "Popular"; buttons per tier.
- faq: Accordion via `<details>`/`<summary>` or flex containers, styled via CSS classes.
- cta: Inverted full-width `#000000` band, `80px` v pad, `80px` Anton 700 uppercase `#ffffff` headline, `16px` `#979797` body, filled white or outlined button.
- footer: Compact dark band, secondary links, JetBrains Mono metadata labels.

## DO / DONT
- do: Use `#e5e5e5` warm canvas (`#fefefe` for unspecified near-white); use Tailwind CDN or `@layer`/`@apply` + strict BEM; rely on surface contrast instead of card borders; keep all headings uppercase; use Anton only at display sizes >=48px.
- dont: No box-shadows (flat design); no pure `#ffffff` page background; no subtle gray borders on cards; no mixed-case headings; no Anton below 48px; no display heading line-height >0.95; no chromatic large surface fills (mint/yellow accent-only); no inline SVGs.
