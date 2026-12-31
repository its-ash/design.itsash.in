# THEME: Bento Grid
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Apple Design Language; modular, organized, compartmentalized "bento box" dashboard aesthetic with tidy rounded compartments, dedicated spaces, and subtle surface elevation
- brand: ONE coherent modular productivity/workspace SaaS identity in confident, concise Apple-tone English copy; zero lorem ipsum

## TOKENS
- light: `:root`: `--primary: #0071E3` (hover `#0077ED`); `--secondary: #1D1D1F` (inverted contrast blocks); `--bg-primary: #F5F5F7` (never pure white); `--bg-secondary: #FFFFFF` (explicit exception: `#FFFFFF` permitted ONLY on `--bg-secondary` compartment surfaces); `--text-primary: #1D1D1F`; `--text-secondary: #6E6E73` (WCAG AA adjusted; `#86868B` allowed only for large/decorative text); `--text-success: #34C759`; `--text-error: #FF3B30`; `--border-default: #E8E8ED`; `--border-success: #34C759`; `--border-error: #FF3B30`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (`color-scheme: dark` / `light`); `--primary: #0A84FF`; `--secondary: #F5F5F7`; `--bg-primary: #000000`; `--bg-secondary: #1D1D1F`; `--text-primary: #F5F5F7`; `--text-secondary: #86868B`; `--border-default: #2C2C2E`; success/error unchanged; black-based shadows
- shape: `--radius-sm: 12px` (buttons/inputs); `--radius-md: 16px`; `--radius-lg: 20px` (compartments); `--shadow-sm: 0 2px 8px rgba(0,0,0,0.04)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.08)`; `--spacing-gap: 16px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`. Lattice exception: CSS Grid permitted ONLY for bento section lattices (`display: grid; grid-template-columns: repeat(4, 1fr); grid-auto-rows: minmax(200px, auto); gap: var(--spacing-gap)`), collapsing to 2 cols at 640-1023px (2-wide cells full-width) and 1 col <640px (`grid-auto-rows: auto`); Flexbox for everything inside/between compartments
- motion: `--transition-fast: 200ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables lifts, shimmer, chevron rotation, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400/500/600/700) bound to `--font-base: 'Inter', -apple-system, 'Segoe UI', sans-serif`
- scale: fluid headings via `clamp()`; body ~16px with `line-height >= 1.5`
- icons: Google Material Symbols Outlined only (`light_mode`, `dark_mode`, `check_circle`, chevrons, etc.); zero inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn` (`.btn--primary`, `--secondary`, `--danger`); `--radius-sm` (12px); hover brightness/shadow shift (`#0071E3` -> `#0077ED`); focus `outline: 2px solid var(--primary); outline-offset: 2px`; active `scale(0.97)`; `.btn--loading`, `.btn--success`, `.btn--error`
- card: `.card` compartments; `--bg-secondary`, `padding: 24px`, `--radius-lg` (20px), `1px solid var(--border-default)`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` (200ms); `:focus-within` border `--primary`; `.card--skeleton` shimmer + `.card--empty` classes defined in CSS even if not mounted
- other: BEM classes (`.bento__cell--2x2`, `.btn--primary`, `.input-group__error`, `.card--skeleton`); consume all visual values via `var(--...)` (no hardcoded hex/px inside component rules beyond token blocks and grid metrics)

## SECTIONS
- header: minimal sticky translucent bar + `backdrop-filter: blur()`, `--z-dropdown`, brand wordmark or Material Symbol + name, theme toggle, small `.btn--primary` "Get started" anchor
- hero: 4x2 bento lattice: one 2x2 flagship cell (eyebrow, clamp `h1`, subcopy, `.btn--primary` + `.btn--secondary`) + one 1x2 CSS-only visual cell (radial-gradient field or oversized Material Symbols, no images) + two 1x1 stat cells (large metric + label)
- features: 3 cards spanning 2x1 + 1x1 + 1x1 (or mirrored); tinted rounded Material Symbol icon chip, title, 1-2 line description
- how_it_works: 3 steps spanning 1x1 + 2x1 + 1x1; numbered badge (`01`/`02`/`03`), Material Symbol, title, description; reading order stays 1->3 at every breakpoint
- testimonials: 2-row lattice (4 total): one featured 2x2 quote + one 2x1 quote + two 1x1 quotes; quote, name, role, CSS initials-circle avatar (no external images), optional Material Symbol stars
- pricing: dedicated 3-column bento row (`16px` gap); tier name, price, check-icon feature list, CTA; middle tier "Most Popular" with badge, `--primary` border, stronger shadow, `.btn--primary` (flanking tiers `.btn--secondary`), non-color cue distinct in both themes
- faq: full-width compartment with internal 2-col flex layout (heading + blurb | accordion of >=5 Q&As), collapsing to 1 col on mobile
- cta: full-width auto-inverting compartment (`background: var(--secondary); color: var(--bg-primary)`); `h2`, supporting copy, email `.input-group` + `.btn--primary` submit
- footer: brand + tagline block + 3-4 wrapping flex link columns (Product, Company, Resources, Legal), bottom bar with copyright + legal links

## DO / DONT
- do: vary compartment spans (1x1, 2x1, 1x2, 2x2) in every lattice; keep `--bg-primary: #F5F5F7` in light mode and restrict `#FFFFFF` strictly to `--bg-secondary`; consume all tokens via `var(--...)`
- dont: let any section collapse into flat identical boxes, use `#FFFFFF` on `--bg-primary` or body text on `#86868B` in light mode, use external images, or mix CSS naming conventions
