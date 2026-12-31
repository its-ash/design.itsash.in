# THEME: Adobe Spectrum
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: clean, structured enterprise design system; generous `--space-24` section rhythm with compact `--space-2`/`--space-3`/`--space-4` component density; English copy
- brand: Adobe Spectrum; real on-theme copy only (no lorem ipsum)

## TOKENS
- light: `--color-bg: #ffffff` (`#fefefe` near-white option); `--color-surface: #f8f8f8`; `--color-surface-strong: #eaeaea`; `--color-border: #d5d5d5`; `--color-text: #1f1f1f`; `--color-text-muted: #5a5a5a`; `--color-primary: #1473e6`; `--color-accent: #9256d9`; `--color-negative: #e34850`; aliases `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `--shadow-focus-ring: 0 0 0 2px #ffffff, 0 0 0 4px var(--color-primary)` (alias `--focus-ring`); light bg pairs with `--color-text`, dark bg with `#fff`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`: `--color-bg: #1d1d1d`; `--color-surface: #262626`; `--color-surface-strong: #333333`; `--color-border: #444444`; `--color-text: #f5f5f5`; `--color-text-muted: #a8a8a8`; `--color-primary: #1473e6` (verify contrast); focus-ring inner gap `#1d1d1d`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--space-1`..`--space-24`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--ease-standard: cubic-bezier(0.15, 0, 0.15, 1)`; `--transition-fast: .13s`; `--transition-normal: .25s`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Source Sans Pro` via `<link>`; `--font-sans` & `--font-display`: `'Adobe Clean', 'Source Sans Pro', system-ui, sans-serif` (keep `'Adobe Clean'` first)
- scale: `--text-xs`..`--text-5xl`; `--text-sm` bold buttons; medium/large density
- icons: Google Material Symbols only; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--radius-pill`, min 44x44px, `gap: 0.5rem`, bold `--text-sm`; hover `--color-surface-strong`, active `#dedede`, focus-visible `--focus-ring`, disabled `opacity: .45`; `.btn--primary`, `.btn--danger` (`--color-negative`)
- card: `--color-bg`, `--radius-md`, `--shadow-sm`, 1px `--color-border`, `--space-6` padding; feature cards hover `--shadow-md` + `translateY(-2px)`, `:focus-within` border highlight
- other: `.input` (`--focus-ring` on focus; `--color-negative` + error icon on invalid), `.badge`, `.nav` (`--focus-ring` on active); BEM modifiers only; flex containers default `align-items: center` unless justified in CSS comment

## SECTIONS
- header: `.nav` with dark-mode toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: headline + primary CTA
- features: 3 feature cards
- how_it_works: 3 steps
- testimonials: quotes with author names and roles
- pricing: 3 tiers with per-tier CTAs; middle tier highlighted via `.badge` ("Most popular") in `--color-primary`; optional pricing detail modal (`--z-modal`)
- faq: FAQ search input group + animated accordion
- cta: final CTA with newsletter input group
- footer: 4 secondary columns (`Product`, `Company`, `Resources`, `Legal`) + copyright

## DO / DONT
- do: apply two-color `--focus-ring` (`#ffffff` light / `#1d1d1d` dark inner gap + `--color-primary` outer) on buttons, inputs, active nav; verify light/dark WCAG contrast; pair Material Symbols/text with state colors
- dont: use raw inline SVGs or local icon files; mix CSS naming conventions; use lorem ipsum; remove `'Adobe Clean'` from font stack
