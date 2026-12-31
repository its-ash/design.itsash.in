# THEME: Terrazzo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2018-era graphic revival of ancient Venetian composite flooring; speckled multicolor chip pattern composited on a solid warm ground; playful, tactile, retro-modern
- brand: Invent one coherent fictional product/brand fitting terrazzo's tactile, interior-design heritage (e.g., surface-materials studio, design toolkit, playful productivity product); realistic English marketing copy, zero lorem ipsum

## TOKENS
- light: `:root` default; `--primary: #e2574c`; `--secondary: #2f9e8f`; `--bg-primary: #f7f3ec`; `--bg-secondary: #fefefe` (normalized from `#ffffff`; never `#ffffff` as bg); `--bg-secondary-strong: #efe8db`; `--text-primary: #221f1a`; `--text-secondary: #5c564a`; `--text-success` darkened AA green from `#2f9e8f` (e.g. `#1e7f70`); `--text-error` red visually distinct from `--primary` (e.g. `#b3261e`); `--border-default: #e0d6c2`; `--border-error` matching error red; `--border-success: #2f9e8f`; terrazzo tokens: `--color-chip-a: #f2b705`, `--color-chip-b: #7c5cff`, `--color-chip-c: #2f9e8f`, `--color-chip-d: #e2574c`, `--terrazzo-chips` (6 layered radial gradients from ref), `--terrazzo-size: 140px 140px`; alias any ref `--color-*` tokens to semantic vars (e.g. `--color-surface: var(--bg-secondary)`)
- dark: `.dark` on `<html>`; `--bg-primary: #1b1915`; `--bg-secondary: #262219`; `--bg-secondary-strong: #2e2a20`; `--text-primary: #f4efe4`; `--text-secondary: #b5ac9c`; `--border-default: #3d3830`; brightened `--primary: #ec6a5f`, `--secondary: #3fb3a3`; lighten/desaturate chip vars or override `--terrazzo-chips` inside `.dark` so chip pattern stays perceptible; `localStorage` + `prefers-color-scheme` fallback before first paint
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 22px`; `--radius-pill: 999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg` per ref; `--space-*` scale + `--spacing-gap: 24px`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.25s`; `--ease-standard: cubic-bezier(0.34, 1.4, 0.64, 1)` (playful spring overshoot)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`<link>`): Poppins (`--font-base`/`--font-sans`), plus Nunito and Fraunces (`--font-display` may pair Poppins/Fraunces for hero headlines)
- scale: `--text-*` scale with `clamp()` where needed
- icons: Google Material Symbols (Rounded axis with `FILL`/`wght` axes configured); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn` pill radius, `.btn--primary`, `.btn--secondary`, `.btn--danger` (distinct from primary in both themes); hover `translateY(-2px)` + `--shadow-md`; `:focus-visible` ring via `--secondary`; active `scale(0.97)`
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-md`; hover elevation / `translateY(-2px)`; `:focus-within` border highlight
- other: signature terrazzo texture `background: var(--terrazzo-chips), var(--bg-secondary); background-size: var(--terrazzo-size)` applied to nav, highlighted pricing card, badges (smaller `60px 60px`), and hero/CTA panels (never behind body text at full strength); clean custom CSS in `style.css` + BEM (`.nav`, `.btn`, `.card`, `.input`, `.badge`), no CSS framework; FAQ `<button aria-expanded>` + `role="region"` (`grid-template-rows: 0fr -> 1fr`, rotating chevron)

## SECTIONS
- header: sticky pill-shaped `.nav` with terrazzo texture, logo, section anchor links, sun/moon theme toggle (`aria-pressed`, dynamic `aria-label`), primary CTA; mobile menu button + dropdown panel (`--z-dropdown`)
- hero: badge (`60px 60px` chips), display headline, subhead, primary + secondary CTAs, terrazzo-textured visual panel, 2-3 proof stats
- features: 3 cards with Material Symbol on chip-colored tile (rotate chip-a/b/c), title, description
- how_it_works: 3 numbered steps with chip-colored markers + desktop connector line (stacked mobile)
- testimonials: 3 quote cards with initials avatars on chip-colored circles, name, role, star rating (icon + accessible text label)
- pricing: 3 tiers; middle tier highlighted with terrazzo chip "Most Popular" badge, check icon lists, per-tier CTA
- faq: 5-6 button-driven accordion items
- cta: terrazzo-textured panel with headline, email capture `.input-group` (valid/invalid/feedback states), privacy microcopy
- footer: grouped secondary link columns (Product, Company, Resources, Legal), Material Symbol social icons, copyright

## DO / DONT
- do: apply `--terrazzo-chips` layered radial gradients as signature texture on nav, badges (`60px 60px`), highlighted pricing tier, and hero/CTA panels; validate contrast in both light and dark modes (including chip legibility)
- dont: place full-strength terrazzo pattern behind body text; use `#ffffff` as background; use images/sprites for chips; mix CSS naming conventions
