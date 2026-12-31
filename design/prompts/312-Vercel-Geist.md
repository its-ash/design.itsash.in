# THEME: Vercel Geist
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2023-present Vercel Geist; developer-premium minimalism, Swiss grid discipline, high-contrast black/white, tight grid, flat-platform aesthetic, subtle radial gradient + grain texture, 1px hairline borders on every surface edge.
- brand: coherent fictional developer platform (invent product name, keep terminology consistent across all sections); confident developer-premium English copy; zero lorem ipsum.

## TOKENS
- light: `.light` and `@media (prefers-color-scheme: light) { :root:not(.dark) }`; `color-scheme: light`; `--color-bg: #fefefe` (never `#ffffff`); `--color-surface: #fafafa`; `--color-surface-strong: #f4f4f4`; `--color-border: #eaeaea`; `--color-text: #0a0a0a`; `--color-text-muted: #666666`; `--color-primary: #0a0a0a`; `--color-accent: #0072f5`; `--color-accent-text: #0059d6`; `--color-success: #0c8a50`; `--color-error: #ee0000`; softened shadows `rgba(0,0,0,0.06 / 0.10 / 0.16)`; grain opacity ~0.25.
- dark: default `:root`; `color-scheme: dark`; `--color-bg: #0a0a0a`; `--color-surface: #111111`; `--color-surface-strong: #191919`; `--color-border: #2a2a2a`; `--color-text: #fafafa`; `--color-text-muted: #a1a1a1`; `--color-primary: #fafafa`; `--color-accent: #0072f5`; `--color-accent-text: #3291ff` (>=4.5:1 on dark); `--color-success: #0cce6b`; `--color-error: #ff4d4f`; semantic aliases (both themes): `--primary: var(--color-primary)`; `--secondary: var(--color-accent)`; `--bg-primary: var(--color-bg)`; `--bg-secondary: var(--color-surface)`; `--text-primary: var(--color-text)`; `--text-secondary: var(--color-text-muted)`; `--text-success: var(--color-success)`; `--text-error: var(--color-error)`; `--border-default: var(--color-border)`; `--border-error: var(--color-error)`; `--border-success: var(--color-success)`.
- shape: `.container` max-width 1120px with `--space-6` side padding, `--space-24` section rhythm; `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 12px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,.5)`; `--shadow-md: 0 4px 16px rgba(0,0,0,.55)`; `--shadow-lg: 0 12px 32px rgba(0,0,0,.6)`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px), `--spacing-gap: 16px`; `--hairline: 1px solid var(--color-border)` on nav/cards/buttons/inputs/footer/section dividers; `--grain-image` SVG data-URI faint body texture; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.16,1,0.3,1)`; optional subtle IntersectionObserver fade-up (visible without JS, disabled under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Geist` + `Geist Mono` via `<link>`; `--font-sans` / `--font-display: 'Geist', system-ui, sans-serif`; `--font-mono: 'Geist Mono', ui-monospace, monospace`.
- scale: `--text-xs`..`--text-5xl` fluid via `clamp()`; tight tracking on `Geist` display headings; `Geist Mono` uppercase letter-spaced eyebrows/micro-labels, step numbers (`01`/`02`/`03`), prices, email `.input`, initials avatars, footer status.
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined">`); theme toggle `dark_mode`/`light_mode`; spinner `progress_activity`; FAQ `expand_more`; pricing `check`; `--grain-image` SVG data-URI is the single permitted SVG.

## COMPONENT OVERRIDES
- btn: `.btn` surface bg, `--hairline`, `--radius-md`, weight 500; hover `--color-surface-strong`, border `#3a3a3a` (dark) / `#d4d4d4` (light); `.btn--primary` inverts per theme (dark: `#fafafa` bg / `#0a0a0a` text; light: `#0a0a0a` bg / `#fafafa` text); `.btn--ghost` (transparent, hairline on hover); `.btn--sm`; `.btn--danger` visually distinct in both themes; `.btn--loading` (`progress_activity` or CSS border spinner, reduced-motion static "Loading..." or opacity pulse); `.btn--success` / `.btn--error`.
- card: `.card` (`--color-surface`, `--hairline`, `--radius-lg`, `--shadow-sm`, `--space-6` padding); hover `translateY(-2px)` + `--shadow-md` + border shift; `:focus-within` `--color-accent`; `.card--featured` (middle pricing tier, accent border, "Most popular" `.badge`, slight elevation, distinct in both themes); `.card--skeleton` (surface-strong shimmer); `.card--empty` (centered Material Symbol + 1-line guidance).
- other: `.input` in `Geist Mono`, focus ring `0 0 0 3px rgba(0,114,245,0.28)`, `.input-group__error` `aria-live="polite"`, ~1s simulated submit loading -> success/error; native `<details>`/`<summary>` FAQ with CSS `grid-template-rows: 0fr -> 1fr` (`--transition-normal`) + 180deg `expand_more`; theme resolution `localStorage` (`"geist-theme"`) -> `prefers-color-scheme` -> dark default via `.light`/`.dark` on `<html>`; BEM (`style.css` banners: tokens -> base -> layout -> components -> sections -> states -> media queries).

## SECTIONS
- header: sticky solid `--color-bg`, `--hairline` bottom, `--z-dropdown`; wordmark (`Geist` 600), anchor links (Features, How It Works, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`), "Get started" `.btn--primary`; mobile collapse/wrap without overflow; `scroll-margin-top` on sections.
- hero: mono uppercase eyebrow `.badge`, `h1` at `--text-5xl` clamped tight tracking, muted subheadline, `.btn--primary` + `.btn--ghost`, single restrained radial accent gradient (<=10% opacity) behind headline over body grain, optional terminal-style `Geist Mono` snippet card.
- features: 3 `.card`s in responsive grid (3 -> 1 cols); Material Symbol icon, `h3`, description.
- how_it_works: 3 steps with `Geist Mono` numbers (`01`/`02`/`03`), titles, short copy, connected by hairline rules; horizontal desktop, vertical mobile.
- testimonials: 3 quote `.card`s; quotation, initials-circle avatar (`--color-surface-strong`, `Geist Mono` initials; if photo used, only `https://picsum.photos` with explicit width/height), name, role/company.
- pricing: 3 tiers; tier name, `Geist Mono` price, feature list with `check` icons, CTA per tier; middle tier `.card--featured` + "Most popular" `.badge`.
- faq: 5-6 native `<details>`/`<summary>` disclosure items with real product Q&As.
- cta: full-bleed panel (`--color-surface`, `--hairline`, grain), headline, email `.input-group` + submit `.btn--primary`.
- footer: 3-4 secondary link columns (Product, Resources, Company, Legal), `--hairline` top, copyright with current year, small `Geist Mono` status line.

## DO / DONT
- do: enforce dark-first + `.light` + `prefers-color-scheme` parity; repeat `--hairline` + `--grain-image` across all surfaces; use `--color-accent-text` for accent text on backgrounds; invert `.btn--primary` per theme.
- dont: use `#ffffff` in light mode; add modals, toasts, or extra overlays not in the section plan; mix BEM with raw arbitrary Tailwind values; use inline SVGs other than `--grain-image`.
