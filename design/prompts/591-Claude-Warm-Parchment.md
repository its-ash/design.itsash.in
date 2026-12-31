# THEME: Claude Warm Parchment
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 editorial literary AI aesthetic; warm paper parchment, book-title serif headlines at weight 500, warm yellow-brown grays, ring-based borders instead of drop shadows, book-chapter light/dark section alternation; terracotta as sole accent
- brand: one coherent fictional AI writing companion product across header, hero, modal, and footer; warm literary editorial voice (zero tech jargon or startup cliches); English copy only (translate Portuguese palette terms to Parchment, Near Black, Terracotta, Ivory, Coral, Olive Gray, Stone Gray, Cream Border)

## TOKENS
- light: default; `--primary:#c96442` (Terracotta, sole accent); `--primary-hover:#b0563a`; `--primary-soft:rgba(201,100,66,0.10)`; `--secondary:#d97757` (Coral); `--bg-primary:#f5f4ed` (Parchment); `--bg-secondary:#faf9f5` (Ivory); `--text-primary:#141413` (Near Black); `--text-secondary:#5e5d59` (Olive Gray); `--text-muted:#87867f` (Stone Gray, large text/metadata only, never small body copy); `--text-success:#557153` (warm olive); `--text-error:#a03426` (warm red, distinguishable from terracotta); `--border-default:#f0eee6` (Cream); `--border-strong:#e0ddd0`; `--border-error`, `--border-success`; never `#ffffff` (use `#fefefe` if near-white needed)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`:not(.light)`); warm dark tones (never blue-black): `--bg-primary:#141413`; `--bg-secondary:#1c1b18`; `--text-primary:#faf9f5`; `--text-secondary:#b5b0a4`; `--border-default:#2b2925`; `--border-strong:#3a3730`; `--primary:#d97757` (Coral); `--primary-hover:#e08a6d`; dark-adjusted AA success/error; adjacent sections alternate `#141413` and `#1c1b18`
- shape: `--radius-sm:8px`, `--radius-md:12px`, `--radius-lg:20px` (soft organic corners); ring shadows (never soft drop shadows): `--shadow-sm:0px 0px 0px 1px var(--border-strong)`, `--shadow-md:0px 0px 0px 1px var(--border-strong), 0px 1px 3px rgba(20,20,19,0.05)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; container max-width ~1120px
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard` (gentle ease-out)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Lora` (500, 600) with fallback `'Lora', Georgia, serif` (`--font-headline`); `Inter` (400, 500, 600) with fallback `'Inter', Arial, sans-serif` (`--font-base`)
- scale: `h1`-`h3` use `--font-headline` weight 500, `line-height:1.10` (never bold-heavy); body `line-height:1.60`; fluid `clamp()` sizing
- icons: Google Material Symbols Rounded; signature `light_mode`/`dark_mode`, `format_quote`, `check`, `close`, rotating plus/minus toggle, `progress`; organic illustrations built purely in CSS (`border-radius` blobs in terracotta/olive tints, `aria-hidden="true"`, `pointer-events:none`), zero inline SVGs

## COMPONENT OVERRIDES
- btn: `.btn--primary` (terracotta fill, ivory text, darkened terracotta hover), `.btn--secondary` (transparent, cream ring border), `.btn--ghost`, `.btn--danger` (distinct from terracotta primary in both themes)
- card: `--bg-secondary`, cream border + `--shadow-sm` ring, `--radius-lg`; interactive cards (features, pricing) lift `translateY(-2px)` + `--shadow-md`; `.card--featured` uses terracotta ring + pill "Most popular" badge (terracotta bg, ivory text); `.card--skeleton` & `.card--empty`
- other: clean custom CSS in `style.css` using `@layer` (base->components->utilities) and strict BEM; `.section--alt` alternates `--bg-primary`/`--bg-secondary` with generous whitespace and cream ring borders; `.modal` "Start your free trial" dialog triggered from Hero primary CTA and Pricing buttons (focus trap, returns focus, body scroll lock, `--z-modal`)

## SECTIONS
- header: sticky parchment bg + cream bottom ring border; serif wordmark, smooth-scroll nav links with `scroll-margin-top`, theme toggle, compact primary CTA, mobile hamburger disclosure (`--z-dropdown`)
- hero: 2-col desktop flex (stacks on mobile); small-caps terracotta eyebrow, weight-500 serif H1, `--text-secondary` copy, primary CTA (opens trial modal), secondary CTA (scrolls to How It Works), short trust line + CSS-only organic terracotta/olive blob composition
- features: serif heading + lede; 3 equal `.card`s (row->col) with Material Symbol in terracotta-tinted circle, serif title, copy, hover lift
- how_it_works: 3 steps with oversized serif terracotta numerals (`01`/`02`/`03`), titles, copy, joined by subtle horizontal rule (vertical on mobile)
- testimonials: 3 quote cards; serif italic quote, `format_quote` accent, terracotta-tinted initials avatar circle, name, `--text-secondary` role
- pricing: 3 tiers; middle `.card--featured` (terracotta ring, pill "Most popular" badge, primary CTA); flanking tiers use secondary CTAs; serif name, large serif price, billing note, `check` feature list
- faq: 5-6 item ARIA accordion (`grid-template-rows:0fr->1fr`, rotating plus/minus Material Symbol)
- cta: centered panel on alternate section tone with cream ring border; serif H2, copy, email `.input-group` + primary submit with `aria-live` confirmation
- footer: alternate section tone with top ring border; brand wordmark, 3 link cols (Product, Company, Resources), copyright, warm sign-off

## DO / DONT
- do: alternate adjacent section tones in both light and dark modes; keep terracotta as sole chromatic accent; compose organic illustrations purely with CSS shapes
- dont: use any blues or purples anywhere; use pure `#ffffff` or blue-black dark surfaces; use inline SVGs; use `--text-muted` (`#87867f`) for small body copy
