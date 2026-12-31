# THEME: Brazilian Regional Symbols
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage online store of authentic Brazilian regional goods (2026+ Regional Appreciation); Authentic, Diverse, Crafted, Engaging; warm earthy paper-collage aesthetic w/ rotated color patches & regional mosaic
- brand: Suggested "Raizes" ("Authentic Brazilian Regional Goods"); all UI copy in English; Brazilian proper nouns (regions: Minas Gerais, Ceara, Pernambuco, Rio Grande do Sul; products: cachaca, rapadura; brand name) may stay in Portuguese w/ optional short English gloss

## TOKENS
- light: `--primary:#8B4513` (Earth Brown: headings, CTA band, footer); `--secondary:#6B8E23` (Olive Green: success borders, badges, foliage); `--accent:#CC5500` (Burnt Orange: CTAs, highlights, header `border-bottom`); `--accent-strong:#A94A00` (AA darkened burnt orange for small text/filled buttons); `--accent-sky:#87CEEB`; `--accent-coral:#FF6F61` (patches, danger borders); `--accent-ochre:#CC7722` (patches, badge fills for large text/icons only); `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#F5DEB3` (Sandy Beige: cards, alternating bands); `--text-primary:#8B4513`; `--text-secondary:#6E4A23`; `--text-on-primary:#F5DEB3`; `--text-on-accent:#fefefe`; `--text-success:#4E7A16`; `--text-error:#B33A2B`; `--border-default:#E8D5B0`; `--border-error:#FF6F61`; `--border-success:#6B8E23`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark`, `localStorage` key `theme`); `--primary:#8B4513` (large brand bands); `--secondary:#9DB85D`; `--accent:#E86A1F`; `--accent-strong:#E86A1F`; `--accent-sky:#87CEEB`; `--accent-coral:#FF8A7E`; `--accent-ochre:#E09A45`; `--bg-primary:#241A10` (deep coffee brown); `--bg-secondary:#332414` (dark clay); `--text-primary:#F5DEB3`; `--text-secondary:#D6C09A`; `--text-on-primary:#241A10`; `--text-on-accent:#241A10`; `--text-success:#A5C46B`; `--text-error:#FF8A7E`; `--border-default:#4A3623`; `--border-error:#FF8A7E`; `--border-success:#9DB85D` (verify AA on CTA band where `--primary` pairs w/ `--text-on-primary`)
- shape: `--radius-sm:6px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm:0 2px 10px rgba(139,69,19,0.14)`; `--shadow-md:0 10px 30px rgba(139,69,19,0.20)` (warm-tinted); `--spacing-gap:1.5rem`; `--header-height:4.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--ease-standard:ease-in-out`; `--transition-normal:all 0.7s var(--ease-standard)` (signature section reveals, mosaic assembly, accordion, modal); `--transition-fast:0.25s var(--ease-standard)` (hover/press); `scroll-padding-top:calc(var(--header-height) + 1rem)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Dancing Script', cursive` (400, 700: display headings, logo, large decorative numbers ONLY); `--font-base:'Poppins', sans-serif` (400, 500, 600, 700: body, buttons, form labels)
- scale: Hero H1 `clamp(2.5rem, 6vw, 4.5rem)`; fluid `clamp()` sizing; zero horizontal overflow >=320px (`overflow:clip` on collage patches)
- icons: Google Material Symbols (Rounded); ligatures: `storefront`, `restaurant`, `checkroom`, `palette`, `verified`, `local_shipping`, `format_quote`, `star`, `check`, `workspace_premium`, `expand_more`, `location_on`, `history_edu`, `close`, `menu`, `light_mode`, `dark_mode`, `send`

## COMPONENT OVERRIDES
- btn: primary fill `--accent-strong` / `--text-on-accent`; `.btn--outline` transparent, `--accent` border, `--text-primary` label; `.btn--danger` coral-red family distinct in both themes; pricing button ~1.2s spinner -> success check + inline `aria-live` confirmation
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; `.skeleton` shimmer on fixed `aspect-ratio` image containers; `.card--featured` w/ `--accent` border, "Most Popular" badge (`workspace_premium`), elevated shadow/scale
- other: Artisan Story `.modal` (`history_edu` header icon, `.modal--loading`); Tailwind Play CDN allowed for layout utilities only (no hardcoded hex values)

## SECTIONS
- header: sticky; `background:var(--bg-primary)`; `color:var(--text-primary)`; `border-bottom:1px solid var(--accent)`; Dancing Script logo w/ `storefront`; anchor links, theme toggle, "Shop Now" -> `#pricing`; mobile `menu` panel (`--z-dropdown`)
- hero: 2-col flex; left: eyebrow chips ("Handcrafted · Origin-Verified · Brazilian"), Dancing Script H1, English subhead, dual CTAs ("Explore the Collection" primary -> `#features`, "Meet the Artisans" outline -> `#how-it-works`), trust row (5 `star` + "4.9 from 2,000+ reviews"); right: `.regional-mosaic` CSS Grid of 5-6 staggered `picsum.photos/seed/<unique-seed>/<w>/<h>.jpg` tiles, each w/ `.regional-icon` badge + origin caption revealed on hover/focus (always visible `@media (hover: none)`)
- features: 3 cards: Handmade Regional Foods (`restaurant`), Artisan Clothing & Textiles (`checkroom`), Heritage Crafts & Decor (`palette`); `.regional-icon` badge, Dancing Script title, hidden `.card__origin` strip sliding/fading in on hover/`:focus-within` (always visible on touch), "Read the story" button opening Story modal
- how_it_works: 3 steps w/ `01`/`02`/`03` burnt-orange circles, dashed pseudo-element connector (hidden mobile): 1. Artisans List Their Crafts (`storefront`), 2. We Verify Every Origin (`verified`), 3. Delivered to Your Door (`local_shipping`)
- testimonials: 3 `.card` quotes w/ `format_quote`, 5 `star` icons, picsum avatar, name, `location_on` region chip ("Recife, PE"); subtle +/-1deg `nth-child` rotation (hover straightens + lifts)
- pricing: 3 USD tiers: Taster (free / pay-per-item), Regional Box ($39/mo, `.card--featured`), Heritage Collector ($89/mo); `check` lists; outlined CTAs except featured primary CTA
- faq: 6 questions (origin verification, regions, shipping, food returns, artisan share, cooperative visits) via native `<details>/<summary>` w/ 180deg `expand_more` and CSS grid-rows `--transition-normal`
- cta: full-width `background:var(--primary)` w/ `--text-on-primary` (verify AA); Dancing Script headline, `.input-group` email signup ("Join the Circle" w/ `send` icon), secondary link "or browse the collection" -> `#features`
- footer: `var(--primary)` (light) / `var(--bg-secondary)` (dark); 4 cols: Brand, Shop (Foods, Textiles, Crafts, Regional Boxes), Company (About, Our Artisans, Blog, Careers), Support (FAQ, Shipping & Returns, Contact, Privacy, Terms); bottom bar "© 2026 Raizes: Made with pride across Brazil's five regions."
- extra: Signature classes required: `.regional-mosaic` (staggered tile entrance w/ per-tile `transition-delay`); `.regional-icon` (circular flex badge pinned to tiles/cards); `.collage-assembly-transition` (overlapping rotated color-patch dividers in earth brown, olive, burnt orange, sky, coral, ochre via `aria-hidden="true"`/pseudo-elements + `IntersectionObserver` `.is-visible` staggered `.assembly-item` reveals gated behind `.js` class)

## DO / DONT
- do: preserve BEM + the 3 mandated classes (`.regional-mosaic`, `.regional-icon`, `.collage-assembly-transition`); gate initial scroll-reveal opacity/offset behind `.js`; use `picsum.photos/seed/<unique-seed>/<w>/<h>.jpg` w/ `loading="lazy"` below fold
- dont: never use `#ffffff` (use `#fefefe`); never use Dancing Script for body text, buttons, or form labels; never hardcode hex colors in Tailwind utilities; never hide `.card__origin` or mosaic captions on touch (`@media (hover: none)`)
