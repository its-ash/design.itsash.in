# THEME: Brazilian Regional Symbols (Simbolos Regionais Brasileiros)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ regional appreciation; authentic, diverse, crafted, engaging; hand-pinned craft collage mosaic, origin-story hover reveals, warm sand/brown/olive/burnt-orange palette
- brand: Online store of authentic Brazilian regional products (handcrafted food, clothing, textiles, decor); 100% English copy (no lorem ipsum); Brazilian Portuguese terms allowed only as proper nouns with English descriptions (*acai*, *renda de bilro*, *chimarrao*, *cachaca artesanal*)

## TOKENS
- light: `:root`: `--primary: #8B4513` (Earth Brown); `--secondary: #6B8E23` (Olive Green); `--accent: #CC5500` (Burnt Orange); `--accent-sky: #87CEEB`; `--accent-coral: #FF6F61`; `--accent-ochre: #CC7722`; `--bg-primary: #F5DEB3` (Sand Beige canvas); `--bg-secondary: #FEFEFE` (cards, never `#FFFFFF`); `--text-primary: #3E2723`; `--text-secondary: #8B4513`; `--text-success: #556B2F` (AA on sand); `--text-error: #B03A2E` (AA on sand); `--border-default: rgba(139, 69, 19, 0.25)`; `--border-error: #B03A2E`; `--border-success: #556B2F`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark` + `localStorage` + Material toggle, overriding light-only source spec): `--bg-primary: #1E130C`; `--bg-secondary: #2A1B10`; `--text-primary: #F5DEB3`; `--text-secondary: #CFA97A`; `--text-success: #A3C255`; `--text-error: #FF6F61`; `--border-default: rgba(245, 222, 179, 0.2)`; keep `--primary` `#8B4513` fills (sand text passes AA), lighten primary-colored text/icons
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 0.2s` (hover/focus micro-interactions); `--transition-normal: 0.7s ease-in-out` (section/collage reveals); `--ease-standard: ease-in-out`; `.collage-assembly-transition` scroll reveals via IntersectionObserver `.is-visible`; reduced motion disables rotations, transforms, and scroll animations (opacity-only fallback)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Dancing Script` (`--font-display`: hero headline, section titles, brand wordmark, price figures ONLY); `Poppins` (`--font-base`: all body copy and UI)
- scale: fluid sizing; breakpoints 640/768/1024px
- icons: Google `Material Symbols`, every icon wrapped in `.regional-icon`; glyphs: `forest` (Amazon North), `wb_sunny` (Northeast sertao), `ac_unit` (South), `explore`, `local_shipping`, `inventory_2`, `star`, `check_circle`, `error`, `expand_more`, `progress_activity`, `menu`, `light_mode`, `dark_mode`, `language`, `mail`, `rss_feed`

## COMPONENT OVERRIDES
- btn: BEM `.btn`, `.btn--primary` (`#8B4513` fill + Sand `#F5DEB3` text), `.btn--secondary` (darkened olive `#556B2F` fill + `#FEFEFE` text), `.btn--accent` (`#CC5500` fill + `#FEFEFE` text), `.btn--danger` (`#FF6F61` fill + `#1E130C` text); loading rotates `progress_activity` icon
- card: `--bg-secondary`, `--border-default`, `--shadow-sm` -> `--shadow-md` on hover `translateY(-2px)`; `.card__origin` (region name + 1-line artisan story) revealed via opacity/transform on `:hover` AND `:focus-within`; `.card--pricing`; `.skeleton` shimmer & empty-state defined
- other: Tailwind CDN or custom CSS via `@layer`/`@apply` routing all colors through variables; BEM exclusively; `.regional-mosaic` (4-6 varied-span product tiles rotated `-2deg`/`1.5deg`, sand borders, seeded `https://picsum.photos/seed/<descriptive-seed>/<w>/<h>`, lift + origin label on hover/focus); `.regional-icon` circular flex badge; `.collage-assembly-transition` overlapping rotated strips in Earth Brown, Olive, Burnt Orange, Sky Blue between sections + 0.7s reveal

## SECTIONS
- header: sticky `#FEFEFE` (light) with `#8B4513` text, `border-bottom: 1px solid #CC5500`; Dancing Script wordmark; nav links with burnt-orange hover underline; theme toggle; hamburger (`menu` icon) opening `--z-dropdown` panel (`Esc` closable)
- hero: 2-col flex; left eyebrow badge with `.regional-icon`, Dancing Script `h1` ("From the Amazon to the Pampas - Authentic Brazil, Delivered"), subhead, `.btn--accent` "Shop Regional Crafts" + `.btn--secondary` "Explore the Regions", trust row (`5 regions · 120+ artisans`); right `.regional-mosaic`
- features: "Regional Treasures" 3 cards (North: acai & woven baskets; Northeast: ceramics & *renda de bilro* lace; South: wool ponchos & *chimarrao*) with `.regional-icon`, "Discover [Region]" link, and `.card__origin` hover/focus panel
- how_it_works: 3 steps (`01`/`02`/`03`) connected by dashed line (hidden mobile), icons `explore` -> `local_shipping` -> `inventory_2` ("Choose Your Region" -> "Artisans Craft & Pack" -> "Delivered with Its Story"), staggered scroll reveal
- testimonials: 3 cards with quote, 5 `star` icons, author, region/city, seeded `picsum.photos` avatar
- pricing: 3 `.card--pricing` tiers: "Sertao Box" ($29/mo), "Vale Dourado" ($59/mo, featured: Burnt Orange border, "Most Loved" badge, elevated shadow/scale, `.btn--accent`), "Heritage Collector" ($99/mo); Dancing Script prices, `check_circle` lists
- faq: 5-6 questions (shipping, fair-trade artisan payment, regions, customization, returns, cancellation)
- cta: full-bleed Earth Brown `#8B4513` band with Sand Beige `#F5DEB3` text in BOTH themes; Dancing Script headline ("Bring Brazil Home"), newsletter `.input-group` + `.btn--accent` + `aria-live`
- footer: Dancing Script wordmark + blurb, 4 secondary link groups (Shop, Regions, Company, Help; 12+ links total), Material social icons (`language`, `mail`, `rss_feed`), copyright

## DO / DONT
- do: implement `.regional-mosaic`, `.regional-icon`, `.collage-assembly-transition`, and `.card__origin`; build full dark mode despite light-only source spec
- dont: never use `Dancing Script` for body text, `#FFFFFF` backgrounds, hardcoded hexes in utilities, or color-only states
