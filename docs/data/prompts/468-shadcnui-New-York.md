# THEME: shadcn/ui (New York)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: neutral, refined developer-favorite polish (Vercel/Cal.com aesthetic, 2023-present); subtle 1px borders, two-layer focus rings, small radius, muted zinc/slate palette.
- brand: coherent fictional developer-focused SaaS product (deployment, analytics, or scheduling); English marketing copy; styled text wordmarks for logos; initial-based circle avatars; CSS-only visuals.

## TOKENS
- light: `--color-bg: #ffffff`; `--color-surface: #ffffff`; `--color-surface-strong: #f4f4f5`; `--color-border: #e4e4e7`; `--color-text: #09090b`; `--color-text-muted: #71717a`; `--color-primary: #18181b`; `--color-primary-fg: #fafafa`; `--color-primary-hover`; `--color-surface-active`; `--color-accent: #2563eb`; `--color-accent-text: #1d4ed8` (small text); `--color-ring: #a1a1aa`; aliases `--primary: var(--color-primary)`, `--secondary: var(--color-surface-strong)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface-strong)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--border-default: var(--color-border)`, `--text-success: #15803d`, `--text-error: #dc2626`, `--border-success: #15803d`, `--border-error: #dc2626`; danger btn `#dc2626` bg + `#ffffff` text. Exception: `#ffffff` explicitly permitted in light mode for this theme only.
- dark: (`@media (prefers-color-scheme: dark)` & `.dark` on `<html>`): `--color-bg: #09090b`; `--color-surface: #09090b`; `--color-surface-strong: #27272a`; `--color-border: #27272a`; `--color-text: #fafafa`; `--color-text-muted: #a1a1aa`; `--color-primary: #fafafa`; `--color-primary-fg: #18181b`; `--color-primary-hover: #e4e4e7`; `--color-accent: #60a5fa`; `--color-accent-text: #60a5fa`; `--color-ring: #a1a1aa`; `--text-success: #4ade80`; `--text-error: #f87171`; `--border-success: #4ade80`; `--border-error: #f87171`; matching hover/active surface shades; danger btn `#ef4444` bg + `#09090b` text.
- shape: `--radius-sm: 0.375rem`; `--radius-md: 0.5rem`; `--radius-lg: 0.75rem`; `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`; 1px `--border-default`; two-layer ring (`--ring-offset`, `--ring`); `--spacing-gap: 1rem`; container max-width ~1152px; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 150ms` (hovers); `--transition-normal: 200ms` (panels); `--ease-standard: cubic-bezier(0.16, 1, 0.3, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Geist` and `Geist Mono` with `Inter` fallback (`preconnect`), bound to `--font-sans`, `--font-mono`, `--font-base: var(--font-sans)`.
- scale: fluid `clamp()` typography; `:root` text-size and space scales; button font-weight 500; single `h1`, logical heading order.
- icons: Google Material Symbols (Outlined) exclusively (theme sun/moon toggle, feature tile glyphs, check icons, rotating FAQ chevron, valid/error input icons, empty-state icon, modal close, optional animated loading icon).

## COMPONENT OVERRIDES
- btn: `.btn` uses `--radius-md`, 1px `--border-default`, `--shadow-sm`, weight 500; variants `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger`; hover shifts bg (`--color-primary-hover` or `--bg-secondary`) + `--shadow-md`; `:focus-visible` two-layer `box-shadow: var(--ring-offset), var(--ring)`; active `scale(0.97)` + `--color-surface-active`; `.is-loading` uses CSS border spinner or animated Material Symbol; `.btn--success`/`.btn--error` temporary feedback states.
- card: `.card` uses `--color-surface`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, `--space-6` padding; interactive hover `--shadow-md` + `translateY(-2px)`; `.skeleton` CSS gradient shimmer over `--bg-secondary`; `.empty-state` centered flex with Material Symbol inside a tile.
- other: `.badge`, `.nav`, `.input-group` + `.input` (focus uses two-layer ring + `--color-ring` border); newsletter submit ~800ms loading -> inline confirmation via `aria-live="polite"`; BEM (`block__element--modifier`) everywhere; Tailwind optional for layout utilities mapped to CSS vars, or `@layer`/`@apply`; one minimal inline `<head>` theme bootstrap script (<=6 lines) permitted to prevent FOUC.

## SECTIONS
- header: sticky `.nav` with wordmark + Material Symbol, section anchor links, theme toggle (`aria-pressed`, `aria-label`, sun/moon icons), primary CTA; mobile collapses into accessible hamburger disclosure panel at `--z-dropdown` (focus to first link on open, back to trigger on close).
- hero: announcement `.badge`, headline, subheadline, primary + secondary CTAs, trust row (muted text wordmarks), CSS-built browser-chrome product mockup assembled from `.card`, `.badge`, `.input` primitives showing `.skeleton` shimmer for ~600ms on first load.
- features: 3 `.card`s in flex-wrap row, each with Material Symbol inside a `--bg-secondary` tile, title, description.
- how_it_works: 3 steps numbered `01`/`02`/`03`, horizontal on desktop, vertical on mobile, visually connected.
- testimonials: 3 quote cards with initial-based circle avatars, quote, name, role.
- pricing: 3 tiers; middle tier emphasized with "Most popular" badge; per-tier feature lists with check icons and CTAs; accessible monthly/annual segmented toggle updating prices inside an `aria-live` region.
- faq: native `<details>`/`<summary>` accordion with rotating chevron Material Symbol; optional JS for single-open item.
- cta: full-width band on `--bg-secondary` with headline and email-capture form demonstrating all input states.
- footer: brand block, 4 columns (Product, Company, Resources, Legal), copyright line; link to on-page anchors where matching section exists, else `href="#"`.

## DO / DONT
- do: enforce light/dark contrast pairing (>=4.5:1; accent small text `#1d4ed8` light / `#60a5fa` dark); refactor any hardcoded hex from reference `.btn--primary`/`.btn:active` into CSS vars; default flex containers to `align-items: center` unless justified in CSS comment (e.g., stacked card text `flex-start`).
- dont: use `#ffffff` in dark mode; use raw inline SVGs, local icon files, external images, raw Tailwind hex utilities, or lorem ipsum; mix BEM with another naming convention.
