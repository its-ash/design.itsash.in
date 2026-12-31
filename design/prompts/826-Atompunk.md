# THEME: Atompunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Atomic-age retrofuturism (1945-1965 Populuxe revived 1998-present); Googie curves, boomerang radii (one round corner, one sharp), starbursts, atoms/rockets, teal + orange + chrome + Formica cream, mid-century ad optimism (The Jetsons, Fallout UI energy, space-race consumer futurism)
- brand: Invent a coherent fictional product with original English copy in confident space-race ad-speak; no lorem ipsum

## TOKENS
- light: `--bg-primary: #f7ecd2` (Formica cream); `--bg-secondary: #fefefe` (exception over pure `#ffffff`); `--bg-strong: #fdd9a5`; `--primary: #e0692b` (atomic orange); `--secondary: #1c8c8c` (teal); `--text-primary: #14262b`; `--text-secondary: #3d5a61`; `--border-default: #1c3f4a`; `--chrome: #9fb4b8`; author `--text-success`/`--text-error`/`--border-success`/`--border-error` with >=4.5:1 contrast; keep aliases `--color-bg`, `--color-surface`, `--color-surface-strong`, `--color-border`, `--color-text`, `--color-text-muted`, `--color-primary`, `--color-accent`, `--color-chrome` as `var()` refs; primary btn text `#fff8ec` on `#e0692b`; gradients `--starburst` (radial teal + orange), `--chrome-stripe` (white -> chrome -> white vertical)
- dark: Author under `.dark` and `@media (prefers-color-scheme: dark)` (deep teal night): `--bg-primary: #0e1f26`; `--bg-secondary: #16323c`; `--text-primary: #f7ecd2`; `--text-secondary: #9fb4b8`; `--primary: #f0854a`; `--secondary: #2fb3b3`; `--border-default: #3d5a61`; plus brighter success/error tokens; `localStorage` key `atompunk-theme`
- shape: Googie boomerang radii `--radius-sm: 4px`, `--radius-md: 40px 4px 40px 4px`, `--radius-lg: 60px 8px 60px 8px`, `--radius-pill: 999px`; `--shadow-sm: 0 2px 6px rgba(20,38,43,0.2)`, `--shadow-md: 0 6px 16px rgba(20,38,43,0.24)`, `--shadow-lg: 0 14px 30px rgba(20,38,43,0.28)`; `--spacing-gap: 24px`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96); `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard: cubic-bezier(0.34, 1.4, 0.64, 1)` (bouncy atomic ease)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `'Poppins'` (`--font-base`) + `'Archivo Black'` or `'Righteous'` (`--font-display`); keep `'Century Gothic'`, `'Futura'`, `'Trend Sans'`, `'Bank Gothic'` as local fallbacks after webfonts
- scale: `--text-xs`..`--text-5xl`; fluid display type via `clamp()`
- icons: Google Material Symbols Rounded only (`rocket_launch`, `atom`, `bolt`, `auto_awesome`, `star`, `science`, `satellite_alt`, `public`, `arrow_forward`, `check_circle`, `cancel`, `expand_more`, `light_mode`, `dark_mode`, `menu`, `close`, `format_quote`)

## COMPONENT OVERRIDES
- btn: Boomerang `--radius-md`; `3px` `--border-default` border; hover `translateY(-2px) scale(1.02)` + `--shadow-md`; `:focus-visible` `3px` `--secondary` outline with `2px` offset; active resets transform to `scale(1)`; `--primary` uses light cream `#fff8ec` text; `.btn--danger` distinct in both themes
- card: Boomerang `--radius-lg`; `3px` border; `--shadow-md`; `--bg-secondary`; starburst `::after` overlay at ~12% opacity; thin `--chrome-stripe` Formica-counter top cap; hover `translateY(-2px)` + `--shadow-lg`
- other: Tailwind utilities allowed ONLY for layout scaffolding (flex, spacing, grid) bound to CSS vars, visual identity via `.nav`, `.btn`, `.card`, `.input-group`, `.badge` in `style.css`; input focus teal border + `0 0 0 3px rgba(28,140,140,0.25)` ring; `.is-valid` (`check_circle`), `.is-invalid` (`cancel` + `--text-error`)

## SECTIONS
- header: Sticky `.nav` with text or CSS starburst logo (no img/SVG), section links, `light_mode`/`dark_mode` toggle, primary CTA; `--chrome-stripe` top cap via `::before`; hamburger (`menu`/`close`) `<768px` at `--z-dropdown`
- hero: Display-font headline, supporting copy, `.badge` pill, primary + secondary CTAs; CSS-only starburst/atom-orbit/boomerang motifs (`aria-hidden`); low-opacity `--starburst` backdrop
- features: 3 `.card` items in responsive grid; circular teal/chrome icon chip with distinct Material Symbol, display-font title, copy
- how_it_works: 3 steps numbered `01`/`02`/`03` in boomerang-radius badges; dashed CSS "orbit line" connector (repositioned/hidden mobile); icon + text per step
- testimonials: 3 quote cards (`<figure>`/`<blockquote>`/`<figcaption>`); 5x `star` icons + sr-only "Rated 5 of 5"; chrome-gradient avatar circles with initials (no external images)
- pricing: 3 tiers; middle `.card--featured` (`--bg-strong`, thicker border, "Most Popular" `.badge`, `.btn--primary`; default `.btn` elsewhere); display-font prices; `check_circle` lists
- faq: 5-6 English Q&As in `<details>`/`<summary>` (or ARIA button); `expand_more` rotates 180deg on `[open]`
- cta: Full-bleed `--starburst` backdrop, headline, email form with `.btn--primary` loading -> success ("Welcome aboard, space cadet!" style) via `aria-live`
- footer: Columns (Product, Company, Resources, Legal), social icon buttons with `aria-label`, copyright, `--chrome-stripe` divider, `<nav aria-label="Footer">`

## DO / DONT
- do: Keep local retro font fallbacks after Google Fonts; extend `prefers-reduced-motion` block to cover every animated element (not just `.btn`)
- dont: Inline SVGs, non-Google icon fonts, local icon files, external images, pure `#ffffff` bg, raw hex in Tailwind utilities, lorem ipsum
