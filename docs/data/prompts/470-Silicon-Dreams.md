# THEME: Silicon Dreams
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark glossy tech futurism (2005-2012 Frutiger Metro / corporate keynote aesthetic) with circuitry grids, electric-blue glow, glass sheen, and HUD hints.
- brand: coherent fictional next-gen compute/cloud tech product; realistic corporate-futurist English marketing copy; initial-based circle avatars; no lorem ipsum.

## TOKENS
- dark: (default): `--color-bg: #050b14`; `--color-surface: #0d1b2a`; `--color-surface-strong: #132840`; `--color-border: #234a6b`; `--color-text: #eaf4ff`; `--color-text-muted: #8fb3d1`; `--color-primary: #2fb8ff`; `--color-accent: #6ee7ff`; `--color-glow: rgba(47,184,255,0.55)`; `--circuit-grid` (faint blue grid, 24px cells, `rgba(47,184,255,0.06)`); `--glass-sheen: linear-gradient(180deg, rgba(255,255,255,0.06), rgba(255,255,255,0) 40%)`; plus `--text-success` / `--text-error` tokens.
- light: mandatory companion light mode matching theme mood (cool near-white e.g. `#eef4fa` or `#fefefe`, never `#ffffff`), pairing light bg with dark text and dark bg with light text; implemented via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`/`<body>`; contrast validated in both modes.
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.4)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.5), 0 0 20px var(--color-glow)`; `--shadow-lg: 0 18px 44px rgba(0,0,0,0.55), 0 0 32px var(--color-glow)`; `--space-1`..`--space-24`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (e.g., `Inter` or `Chakra Petch` for Eurostile/Frutiger futurism) bound to `--font-sans: 'Frutiger', 'Segoe UI', system-ui, sans-serif`, `--font-display: 'Frutiger', 'Eurostile', 'Segoe UI', sans-serif`, `--font-mono: 'Consolas', ui-monospace, monospace`.
- scale: `--text-xs`..`--text-5xl` + fluid `clamp()`; `--font-mono` uppercase HUD labels/badges (e.g., `SYS.01 // FEATURES`); hero headline `text-shadow: 0 0 24px var(--color-glow)`.
- icons: Google Material Symbols exclusively (including animated rotating spinner for `.btn--loading` and modal close).

## COMPONENT OVERRIDES
- btn: `.btn` glossy `--glass-sheen` over `--color-surface-strong` + `--color-border`; `.btn--primary` uses `linear-gradient(180deg, #3fc4ff, #1782c4)`, dark text `#041220`, `--shadow-md` blue glow; `.btn--ghost`, `.btn-danger` (distinct both modes); hover `--shadow-md` glow lift + `translateY(-1px)`; `:focus-visible` `outline: 2px solid var(--color-accent); outline-offset: 2px`; active `scale(0.97)`; `.btn--loading` rotating Material Symbol spinner.
- card: `.card` `--color-surface` + `--glass-sheen`, `--radius-lg`, `1px solid --color-border`, `--shadow-md` glow, `--space-6` padding; hover `--shadow-lg` + `translateY(-2px)`; `:focus-within` highlights `--color-accent` border.
- other: signature `--circuit-grid` page background + electric-blue `--shadow-md`/`--shadow-lg` outer glow on raised surfaces (nav, cards, primary buttons, input focus) + `--glass-sheen` overlays on glossy panels; `.input` focus uses blue glow ring (`--shadow-md` + `--color-primary` border); `.badge`, `.nav`; Tailwind CDN or custom CSS `@layer`/`@apply` mapped back to tokens.

## SECTIONS
- header: raised `.nav` with glass sheen/glow, brand, anchor links, visible theme toggle (`aria-pressed`, `aria-label` "Switch to light mode" / "Switch to dark mode").
- hero: glow headline (`text-shadow: 0 0 24px var(--color-glow)`), subcopy, primary + secondary CTA, HUD-style decorative `--font-mono` elements.
- features: 3 `.card`s with Material Symbols icons and HUD section tag (`SYS.01 // FEATURES`).
- how_it_works: 3 numbered steps.
- testimonials: 3 quotes with avatars-as-initials.
- pricing: 3 tiers; middle tier highlighted as "recommended".
- faq: 5-6 items using `<details>`/`<summary>` or ARIA-compliant buttons (`aria-expanded`), CSS-animated open/close.
- cta: Final CTA band (email/action + optional centered modal/toast feedback at `--z-modal`/`--z-toast` with `aria-live`).
- footer: secondary links, legal, Material Symbol social icon links.

## DO / DONT
- do: repeat `--circuit-grid`, `--glass-sheen`, and `--shadow-md`/`--shadow-lg` electric-blue glow throughout; use `--font-mono` uppercase HUD labels; define and validate contrast in companion light mode.
- dont: use `#ffffff` in light mode; use raw inline SVGs, local icon files, emoji icons, inline `<script>` blocks, or mixed naming conventions.
