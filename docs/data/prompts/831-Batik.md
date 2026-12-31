# THEME: Batik
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: heritage Javanese artisan textile craft; hand-drawn tulis batik, natural indigo dyeing, court patterns; warm cloth-day and deep night-cloth palettes; CSS-only textures (`--crackle-veins`, `--motif-border`, `--kawung-dots`), no external images
- brand: fictional artisan batik house ("Tulis House"); polished English artisan/heritage copy; no lorem ipsum

## TOKENS
- light: default "cloth day" (`:root`); `--bg-primary:#f3e6cd` (natural cloth ground); `--bg-secondary:#faf1de`; `--bg-raised:#e7d3ab`; `--text-primary:#2b1c12`; `--text-secondary:#6b5335` (muted brown); `--primary:#2c4a6e` (indigo dye); `--secondary:#b5501f` (rust accent); `--accent-ochre:#c68a2e` (ornament/border/badge only); `--indigo-deep:#1c3350`; `--on-primary:#faf1de`; `--on-secondary:#faf1de`; `--text-success:#3f6b34`; `--text-error:#a93226`; `--border-default:#e7d3ab`; `--border-success:#3f6b34`; `--border-error:#a93226`; `--shadow-sm:0 4px 12px rgba(43,28,18,0.14)`; `--shadow-md:0 10px 26px rgba(43,28,18,0.18)`; `--crackle-veins:repeating-conic-gradient(from 20deg at 30% 40%, rgba(43,28,18,0.05) 0deg 4deg, transparent 4deg 26deg)`; `--motif-border:repeating-linear-gradient(90deg, #2c4a6e 0 6px, #c68a2e 6px 8px, transparent 8px 22px)`; `--kawung-dots:repeating-radial-gradient(circle at 12px 12px, rgba(44,74,110,0.18) 0 3px, transparent 3px 24px)`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark) { :root:not(.light) }` "night cloth"; `--bg-primary:#131b29`; `--bg-secondary:#1b2a41`; `--bg-raised:#243655`; `--text-primary:#f3e6cd`; `--text-secondary:#c9ab7e`; `--primary:#8fb0d9` (lightened indigo, dark text on it); `--secondary:#d96b33`; `--accent-ochre:#d99a3c`; `--indigo-deep:#0d1522`; `--on-primary:#131b29`; `--on-secondary:#131b29` (contrast pairing flips); `--text-success:#9ac48a`; `--text-error:#e8836b`; `--border-default:#3a5170`; `--border-success:#9ac48a`; `--border-error:#e8836b`; `--shadow-sm:0 4px 12px rgba(0,0,0,0.45)`; `--shadow-md:0 10px 26px rgba(0,0,0,0.55)`; `--crackle-veins:repeating-conic-gradient(from 20deg at 30% 40%, rgba(243,230,205,0.05) 0deg 4deg, transparent 4deg 26deg)`
- shape: `--radius-sm:6px`; `--radius-md:14px`; `--radius-lg:26px`; `--radius-pill:999px`; `--spacing-gap:24px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:0.15s`; `--transition-normal:0.25s`; `--ease-standard:cubic-bezier(0.33, 0.0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Cormorant Garamond', system-ui, serif` (400, 500, 600 + italics); `--font-display:'Marcellus', 'Cormorant Garamond', serif` (400, all headings)
- scale: fluid sizing via `clamp()`
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); glyphs: `dark_mode`, `light_mode`, `gesture`, `water_drop`, `workspace_premium`, `format_quote`, `star`, `check`, `chevron_right`, `error`

## COMPONENT OVERRIDES
- btn: `.btn--primary` text uses `--on-primary` (flips in dark mode); hover adds `--shadow-sm` + `translateY(-1px)`; focus-visible `outline:2px solid var(--primary); outline-offset:3px`; `.is-loading` uses CSS spinner or rotating Material Symbol
- card: `.card` uses `--bg-secondary`, `--crackle-veins` texture, 4px accent top border, `--shadow-md`, `--radius-lg`
- other: clean vanilla CSS (no Tailwind), BEM (`.card__title`, `.btn--primary`); base classes `.nav`, `.btn`, `.card`, `.input`, `.badge`; newsletter `.input` valid state pairs `--border-success` + `check` icon, invalid pairs `--border-error` + `--text-error` + `error` icon; no modal in scope

## SECTIONS
- header: sticky `.nav`; Marcellus wordmark "Tulis House" linking to top; links (Features, How It Works, Testimonials, Pricing, FAQ); 44x44px theme toggle with both `dark_mode`/`light_mode` icons; primary CTA "View Cloth" -> `#pricing`; 3px `--motif-border` bottom stripe; hamburger <768px
- hero: eyebrow `.badge` ("Hand-drawn in wax · Dyed in indigo"); `--font-display` `<h1>`; lede; `.btn--primary` "Explore the Collection" + `.btn` ghost "Book a Workshop" -> `#how-it-works`; right decorative pure-CSS panel (`--kawung-dots`, `--crackle-veins`, ochre/indigo gradients, `--motif-border` frame)
- features: 3 `.card`s with circular ochre-ringed icons (`gesture`, `water_drop`, `workspace_premium`), `<h3>`, copy on hand-drawn craft, natural dye, court heritage patterns
- how_it_works: 3 flex steps with large `--radius-pill` number badges (`01`, `02`, `03`), symbols, `<h3>`s ("Draw the Wax", "Crackle & Dye", "Boil & Reveal"), connected on wide screens by `--motif-border` divider line
- testimonials: 3 cards with `format_quote` icon, English quote, 5 `star` icons (with `aria-label`), initials avatar (flex circle, indigo ground, `--on-primary` text), name + role
- pricing: 3 `.card`s: "Kawung - Single Cloth · $68", featured "Parang - Atelier Bundle · $145" (scaled up, accent top border, `.badge` "Most Popular", `.btn--primary`), "Tulis Commission - from $320" (`.btn`); `check` feature lists
- faq: 5 native `<details>/<summary>` items; custom flex summary (question + `chevron_right` rotating 90deg on `[open]`), no default marker, `:focus-visible` ring
- cta: full-width panel (`--indigo-deep` ground, `--crackle-veins` overlay, `--motif-border` top & bottom stripes), `<h2>`, copy, newsletter email form driving submit loading -> success + `aria-live="polite"` `.form-status`
- footer: `--motif-border` top divider; flex columns (brand blurb, Shop, Studio, Follow with Material Symbol social links); bottom bar with copyright + Privacy, Terms, Shipping links

## DO / DONT
- do: flip `--on-primary`/`--on-secondary` across themes; validate >=4.5:1 body contrast in both modes; use Flexbox with `flex: 1 1 280px` wrap (no CSS Grid)
- dont: never use `--accent-ochre` (`#c68a2e`) for body/paragraph text (ornaments/borders/badges only); no Tailwind; no external images or inline SVGs; no modals
