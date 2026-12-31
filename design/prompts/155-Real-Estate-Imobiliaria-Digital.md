# THEME: Real Estate - Imobiliária Digital
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: luxury, elegant, sophisticated 2020s real estate aesthetic; gold and beige property search, filters, and curated listings
- brand: "Imobiliária Digital" with all user-facing copy in polished English (e.g., "Find Your Dream Home", "3,000+ curated listings", "Book a Viewing")

## TOKENS
- light: default and primary `:root` palette; `--primary:#C9A84C` (gold); `--secondary:#333333`; `--bg-primary:#FAFAF5`; `--bg-secondary:#F5F0E8` (beige); `--text-primary:#333333`; `--text-secondary:#8B8680` (warm grey); `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`; use `#fefefe` instead of `#ffffff` for near-white surfaces; light surfaces pair with `#333333`/`#1A1A1A` text, dark surfaces (footer `#1A1A1A`) pair with `#F5F0E8`/`#FFFFFF` text
- dark: light-only luxury design; omit theme toggle (provide `@media (prefers-color-scheme: dark)` tokens only as graceful fallback if a toggle is added)
- shape: `--radius-sm:6px`; `--radius-md:8px`; `--radius-lg:16px`; `--shadow-sm`; `--shadow-md:0 4px 15px rgba(0,0,0,0.08)`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (serif headings, card titles; `--font-heading`) + `Inter` (body; `--font-base`)
- scale: fluid `clamp()` typography; breakpoints ~480px, 768px, 1024px
- icons: Google Material Symbols only (`location_on`, stars, accordion chevrons, social icons)

## COMPONENT OVERRIDES
- btn: `.btn--primary` gold `#C9A84C` bg with `#1A1A1A` text (contrast-checked); `.btn--ghost`; `.btn--danger` distinct if used; gold focus ring via `box-shadow`
- card: `.card` property card with photo (`<img>` + descriptive `alt`), `Playfair Display` title, Material `location_on` + location, gold price, "View Details" CTA; `--bg-secondary` surface, `--radius-md`, `--shadow-md`, subtle gold top-edge accent border; `:focus-within` gold highlight
- other: `::before`/`::after` thin gold/beige gradient lines as section dividers; Hero `.input-group` search filter bar with gold focus ring and `aria-live` feedback

## SECTIONS
- header: semantic navigation header (no theme toggle)
- hero: headline, subheadline, home-search filter bar (location input, property type select, price range select, gold search CTA), trust indicators
- features: 3 cards (Verified Listings, Smart Search Filters, Expert Agents) with Material icons
- how_it_works: 3 numbered steps connected by gold divider lines
- testimonials: 3 realistic client quotes with name/role and gold Material star icons
- pricing: 3 tiers; middle tier visually featured with gold border and "Most Popular" badge
- faq: 5-6 questions in `<details>`/`<summary>` or ARIA accordion with rotating Material chevron icon
- cta: full-width gold/beige section with primary CTA button
- footer: charcoal `#1A1A1A` background, light text (`#F5F0E8`/`#FFFFFF`), secondary link columns, Material social icons, copyright

## DO / DONT
- do: enforce strict BEM naming (`.hero__title`, `.card__price`, `.pricing__tier--featured`); pair `#C9A84C` gold button fills with `#1A1A1A` text
- dont: place gold `#C9A84C` small text on white/light surfaces (reserve gold for accents, borders, large headings, or dark-text buttons); use `#ffffff` where `#fefefe` is specified
