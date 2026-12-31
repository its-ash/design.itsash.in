# THEME: Dreampunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Oneiric, retrofuturist, hazy, ethereal, liminal otherworldly calm; dreamlike, calm, evocative English copy (no lorem ipsum).
- brand: Cohesive Dreampunk product/brand with evocative, tranquil copy.

## TOKENS
- dark: Default theme. `--color-bg`: `#171b2e`; `--bg-fog`: layered radial gradients (`#33407a`, `#1f5f66`) over `#171b2e` (`background-attachment: fixed`); `--color-surface`; `--color-surface-strong`; `--fog-fill` (gradient); `--color-border` (soft); `--color-text`; `--color-text-muted`; `--color-primary`; `--color-accent`; `--text-success`: `#9df0e0`; `--text-error`: soft dark-readable red (e.g. `#ff8fa3`); `@supports not (backdrop-filter)` fallback: `background: #232a4a`.
- light: `@media (prefers-color-scheme: light)` + `.light` override; hazy pale-indigo background (never pure white; `#fefefe` only where near-white required), `--color-text`: `#1c2340`, preserving foggy gradient signature; map standard aliases (`--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) with AA contrast pairing.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-pill`; `--shadow-sm`, `--shadow-md`, `--shadow-lg` (soft glows); `--blur-backdrop` (`backdrop-filter: blur(var(--blur-backdrop))`); `--space-1`..`--space-24`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--ease-standard`, `--transition-fast`, `--transition-normal`; card hover `translateY(-2px)` + deeper glow shadow; button hover `translateY(-1px)` + glow shadow; optional slow CSS-animated blurred fog drift on hero; disabled under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-sans`: `'Nunito Sans'`; `--font-display`: `'Quicksand'`; `--font-mono` (Google Fonts mandatory).
- scale: `--text-xs`..`--text-5xl`; hero display heading `--text-4xl`/`--text-5xl`.
- icons: Google Material Symbols only.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`; glow shadow + `translateY(-1px)` on hover; `scale(0.97)` active; CSS spinner loading; `--text-success`/`--text-error` feedback states.
- card: `.card` indistinct blurred fog panel (`backdrop-filter: blur(var(--blur-backdrop))` + `--fog-fill` + soft `--color-border`, `#232a4a` fallback); hover `translateY(-2px)` + deeper `--shadow-md`/`lg`; `:focus-within` border highlight; CSS shimmer skeleton; empty state with Material Symbol + guidance.
- other: `.nav`, `.input` (label, error container, `aria-live="polite"`), `.badge`; Tailwind mapped to CSS vars or custom CSS with `@layer`/`@apply`; BEM naming throughout.

## SECTIONS
- header: Pill-shaped `.nav` fog bar with logo, links, visible theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme`), `.btn--primary` CTA.
- hero: Quicksand display heading (`--text-4xl`/`--text-5xl`), subcopy, primary + secondary CTA buttons, ambient fog glow (optional slow CSS fog drift).
- features: 3 `.card` fog panels with Material Symbols icons, headings, copy.
- how_it_works: 3 numbered steps with connecting visual rhythm.
- testimonials: 3 quote cards with attribution.
- pricing: 3 tiers; middle tier visually elevated (`--color-surface-strong`, `--shadow-lg`, "Most popular" `.badge`).
- faq: Accessible accordion (`<details>`/`<summary>` or ARIA custom) with animated open/close.
- cta: Centered fog panel with heading, `.btn--primary`, optional newsletter input.
- footer: Secondary links, copyright, small badge row.

## DO / DONT
- do: Keep dark mode (`#171b2e`) as default; validate both light and dark modes; enforce Flexbox `align-items: center` default; provide `@supports not (backdrop-filter)` `#232a4a` fallback.
- dont: No hard edges, no grain, no pure white in light mode (`#fefefe` max), no inline SVGs, no local icon files, no inline CSS/JS, no lorem ipsum.
