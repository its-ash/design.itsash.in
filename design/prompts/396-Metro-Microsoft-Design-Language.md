# THEME: Metro / Microsoft Design Language
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Windows Phone 7/8 & Windows 8 Start screen (2010-2017); Live Tiles grid, content over chrome, bold light-weight Segoe typography, edge-to-edge full-bleed planes, fast linear typographic motion, zero skeuomorphism
- brand: Coherent fictional productivity/workspace platform; real English copy; zero lorem ipsum; zero gradients, rounded corners, drop shadows, or decorative textures

## TOKENS
- dark: Canonical default (`:root`): `--color-bg: #0d0d0d` (`--bg-primary`); `--color-surface: #1a1a1a` (`--bg-secondary`); `--color-surface-strong: #262626`; `--color-border: #3a3a3a` (`--border-default`); `--color-text: #ffffff` (`--text-primary`); `--color-text-muted: #a6a6a6` (`--text-secondary`); `--color-primary: #2d89ef` (`--primary`); `--color-accent: #e51400` (`--secondary`, `--text-error`, `--border-error`); tile colors `--color-tile-purple: #6a00ff`, `--color-tile-green: #00a300` (`--text-success`, `--border-success`), `--color-tile-teal: #00aba9`; `--focus-ring: var(--color-text)`
- light: `html.light` (Windows Phone light theme, `localStorage` key `metro-theme`): `--color-bg: #fefefe` (never `#ffffff`); `--color-surface: #f4f4f4`; `--color-surface-strong: #e8e8e8`; `--color-border: #d6d6d6`; `--color-text: #0d0d0d`; `--color-text-muted: #595959`; tile/accent hues unchanged except darken `--text-success` (e.g. `#007800`) and `--text-error` (e.g. `#b80000`) for body AA contrast
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px`, `--radius-pill: 0px`; `--shadow-sm: none`, `--shadow-md: none`, `--shadow-lg: none`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`; `--tile-grid-gap: 2px` (`--spacing-gap`); `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--ease-standard: cubic-bezier(0.1, 0.9, 0.2, 1)` (fast, linear, no bounce, no parallax); `--transition-fast: 120ms`, `--transition-normal: 200ms`; fully disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Open Sans` (300/400/600/700) as loaded web fallback; `--font-sans: 'Segoe UI', 'Segoe UI Light', 'Open Sans', system-ui, sans-serif` (`--font-base`); `--font-display: 'Segoe UI Light', 'Segoe UI', 'Open Sans', system-ui, sans-serif`; `--font-mono: 'Consolas', ui-monospace, monospace`
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.5rem`, `--text-2xl: 2rem`, `--text-3xl: 2.75rem`, `--text-4xl: 3.5rem`, `--text-5xl: 5rem`; major headlines `--font-display` weight 300 `clamp()` up to `--text-5xl`; buttons/badges/eyebrows/nav uppercase + `letter-spacing: 0.04em`
- icons: Google Material Symbols Filled (`FILL@1`) via Google Fonts; zero inline SVG or local icon files

## COMPONENT OVERRIDES
- btn: Flat square tile; hover flat color swap (`.btn:hover` `--color-primary`; `.btn--primary:hover` `color-mix(in srgb, var(--color-primary) 85%, white)`) with zero shadow/scale; focus `outline: 2px solid var(--focus-ring); outline-offset: 2px`; active `color-mix(in srgb, var(--color-primary) 80%, black)`; `.btn--loading` rotating `progress_activity` glyph; disabled reverts bg to `--color-surface-strong` + grayscale; `.btn--success`/`.btn--error` flat bg swap (`--text-success`/`--text-error`) + white text; `.btn-danger` `--color-accent` tile + white text
- card: `.tile` extending `.card`: solid tile colors (`--color-tile-purple`, `--color-tile-teal`, `--color-tile-green`, `--color-surface-strong`), white text, `--space-6` padding, `gap: var(--tile-grid-gap)`, `0px` radius, `none` shadow; hover flat brightness via `color-mix(in srgb, <tile-color> 88%, white)` (no translateY); `:focus-within` `outline: 2px solid var(--focus-ring); outline-offset: -2px`; `.tile--skeleton` light shimmer overlay; `.tile--empty` `inbox` icon + guidance
- other: Metro underline `.input` (transparent bg, 2px bottom border swapping to `--color-primary` on focus without glow, `--border-success` + `check` when valid, `--border-error` + error icon/message when invalid); signup modal ("Get started" / plan selection, fade + 8px upward slide at 120ms, square `--color-surface-strong` + 1px `--border-default`, `close` button); flat FAQ accordion with `--border-default` bottom dividers + `add`/`remove` or `expand_more` icon; custom CSS extending `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge` (no Tailwind)

## SECTIONS
- header: Sticky edge-to-edge `.nav` (`--color-surface`, 1px bottom border), light uppercase wordmark, anchor links, `dark_mode`/`light_mode` toggle, `.btn--primary` CTA, skip link
- hero: Edge-to-edge ~80vh, left-aligned flex col; uppercase eyebrow, oversized weight-300 `--font-display` headline (`clamp()` -> `--text-5xl`), muted subhead, `.btn--primary` + `.btn`; beside/below decorative CSS Grid Live Tiles mosaic (4-6 solid tiles in `--color-primary`, purple, teal, green, accent, including one wide 2-col tile, `aria-hidden="true"`)
- features: 3 `.tile` cards (`--tile-grid-gap` gap) on `--color-tile-purple`, `--color-tile-teal`, `--color-tile-green` with white text, large filled Material Symbols (`bolt`, `widgets`, `security`), uppercase title, short copy
- how_it_works: 3 steps (flex row -> col) with giant `--font-display` `--text-5xl` weight-300 numerals (`1`, `2`, `3`) in `--color-primary`, uppercase title, muted copy, separated by flat 2px rules or tile gaps
- testimonials: 3 flat `.tile` blocks on `--color-surface-strong` with `format_quote` symbol, `--text-lg` quote, muted attribution
- pricing: 3 flat tiles; middle tier featured (`--color-primary` bg, white text, accent `.badge` "Most popular", first on mobile); uppercase name, oversized light price, `check` lists, CTA opening signup modal
- faq: 5-6 questions in flat accordion with `--border-default` bottom dividers (no rounded cards)
- cta: Full-bleed `--color-primary` band with white text, oversized light headline, supporting line, white-border underline email input + solid white tile button with `--color-primary` text, inline loading -> success `aria-live` feedback
- footer: Edge-to-edge `--color-surface`, 1px top border; flex-wrap link columns (Product, Company, Support, Legal) with small uppercase muted headings, links hover-swapping to `--color-primary`, muted copyright

## DO / DONT
- do: Enforce `0px` radii and `none` shadows everywhere; use solid color planes and weight-300 oversized Segoe/Open Sans type for hierarchy; keep CSS Grid strictly for the hero Live Tiles mosaic exception
- dont: Never use rounded corners, drop shadows, gradients, bounce easing, parallax, or skeuomorphic textures; never use `#ffffff` as light-mode page background (`#fefefe`)
