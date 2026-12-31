# THEME: Duotone
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Print heritage to 2015 web (Spotify 2015 identity / festival branding energy); high-contrast, punchy, brand-forward; one two-color gradient ramp (shadow -> primary -> highlight) reused across page background, primary button fill, badge fill, and surface washes.
- brand: Author real, punchy, brand-forward English copy across every section (no lorem ipsum).

## TOKENS
- dark: Default theme. `--color-bg` / `--bg-primary`: `#0e1f17`; `--color-surface` / `--bg-secondary`: `#133527`; `--color-surface-strong`: `#1a4732`; `--color-border` / `--border-default`: `#2fae74`; `--color-text` / `--text-primary`: `#eafff2`; `--color-text-muted` / `--text-secondary`: `#9fe3bd`; `--color-primary` / `--primary`: `#34d980`; `--color-accent` / `--secondary`: `#ff3e6c`; `--tone-shadow`: `#0e1f17`; `--tone-highlight`: `#ff3e6c`; `--duotone-ramp`: `linear-gradient(135deg, var(--tone-shadow) 0%, var(--color-primary) 55%, var(--tone-highlight) 130%)` (`background-attachment: fixed` on body); `--duotone-wash`: `linear-gradient(180deg, rgba(52,217,128,0.16), rgba(255,62,108,0.10))`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- light: Derived and validated light mode via `@media (prefers-color-scheme: dark)` / `.dark` switch: tinted near-white background fitting Duotone mood (e.g. `#fef7f2` or `#f2fbf5`; `#fefefe` instead of `#ffffff`), dark green text, adjusted ramp/wash opacities; primary button and badge keep dark `#0e1f17` text on `--duotone-ramp` in both themes.
- shape: `--radius-sm`: `4px`, `--radius-md`: `8px`, `--radius-lg`: `12px`, `--radius-pill`: `999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`: `cubic-bezier(0.2, 0, 0, 1)`; `prefers-reduced-motion` disables transforms and shimmer.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `'Poppins'` (or `'Archivo'`, substituting non-Google `Circular`/`Gotham` while preserving punchy bold condensed-display character); `--font-sans`: `'Inter'` (Google Fonts `<link>`).
- scale: Fluid mobile-first sizing.
- icons: Google Material Symbols only.

## COMPONENT OVERRIDES
- btn: `.btn` (`--color-surface-strong` + border); `.btn--primary` (`--duotone-ramp` fill + `#0e1f17` dark-on-gradient text in both modes); `.btn-danger` distinct in both themes; hover `translateY(-1px)` + shadow shift; active `scale(0.97)`.
- card: `.card` (`--color-surface` + `--duotone-wash` overlay, subtle border, `--shadow-md`); hover elevation/`translateY(-2px)`; `:focus-within` border highlight; CSS shimmer skeleton; empty state with Material Symbol + guidance.
- other: `.nav` with `--duotone-wash` overlay; `.badge` with `--duotone-ramp` fill + `#0e1f17` text; `.input` focus ring uses `--color-accent` with `color-mix` glow; Tailwind `@layer`/`@apply` or plain CSS mapped to tokens with BEM; CSS-only duotone imagery (`mix-blend-mode` gradient overlay or `filter` + gradient wash) on any photos/avatars.

## SECTIONS
- header: Nav with `--duotone-wash` overlay, visible theme toggle (`localStorage` + `prefers-color-scheme`), primary CTA.
- hero: `--duotone-ramp` backdrop, punchy display headline, subcopy, CTAs, CSS-only duotone-treated hero imagery.
- features: 3 `.card` panels with `--duotone-wash`, Material Symbols, copy.
- how_it_works: 3 steps collapsing to single column on mobile.
- testimonials: Quote cards with CSS-only duotone-treated avatars.
- pricing: 3 tiers; middle/recommended tier elevated (stronger border, `--duotone-ramp` badge with explicit text label, never color alone).
- faq: CSS-animated accordion (`Enter`/`Space` toggle + arrow-key navigation, `aria-expanded`/`aria-controls`); if modal used, focus-trapped centered flex overlay.
- cta: Final CTA with `.input` email capture exercising all states + `aria-live`.
- footer: Secondary links with real punchy labels.

## DO / DONT
- do: Treat dark palette as default and derive/validate full light mode; pair `#0e1f17` text on `--duotone-ramp` fills in both themes; apply CSS-only duotone treatment to all photos/avatars.
- dont: Never use pure white in light mode; never use pre-processed duotone image files; never use proprietary `Circular`/`Gotham` (use Poppins/Archivo + Inter); no inline SVGs, local icon files, inline CSS/JS, or lorem ipsum.
