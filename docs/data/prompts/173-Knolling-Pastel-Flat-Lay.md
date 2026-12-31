# THEME: Knolling Pastel Flat Lay
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Organized, instructional, calm; overhead flat-lay photography aesthetic with pastel stationery, symmetrical grids, strict 90-degree alignment, matte paper stock, soft natural shadows
- brand: Fictional English flat-lay photography & workspace-organization product; BEM naming exclusively (`.hero`, `.hero__title`, `.card--featured`, `.faq__trigger`, `.faq__panel`); Tailwind utilities only inside `style.css` `@layer components` via `@apply` (never in HTML)

## TOKENS
- light: default; `--bg-primary: #F6D0D6` (pastel pink page bg); `--bg-secondary: #FEFEFE` (matte paper cards; never `#ffffff`); `--primary: #CBE4F0` (pastel blue actions/accents); `--secondary: #D0F0C0` (soft mint); `--accent-lavender: #E6E6FA`; `--shadow-tint: #00000020`; `--text-primary: #2D2D2D`; `--text-secondary: #6E6E6E`; `--text-success: #2E7D46`; `--text-error: #B3261E`; `--border-default: rgba(45,45,45,0.15)`; `--border-success` & `--border-error` matching AA text tokens; `--shadow-sm: 2px 2px 5px rgba(0,0,0,0.1)`; `--shadow-md: 4px 6px 14px rgba(0,0,0,0.14)`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark` class); deep plum-charcoal surfaces `--bg-primary: #241E22`, `--bg-secondary: #2E272B`, `--text-primary: #F5F0F1`, `--text-secondary: #C9C2C6`; pastel accents (`#CBE4F0`, `#D0F0C0`, `#E6E6FA`) retained and adjusted for WCAG AA light/dark contrast pairing
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (minimal rounding preserves 90deg knolling alignment); `--spacing-gap: 20px`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`: `'Lato', sans-serif` (weights 300, 400, 700) bound to `--font-base` on `body`
- scale: fluid sizing with strict symmetrical horizontal/vertical rhythm
- icons: Google Material Symbols Rounded; analog stationery (`edit`, `sticky_note_2`, `straighten`, `content_cut`, `print`, `photo_camera`, `palette`), tech (`keyboard`, `devices`, `cloud`, `folder`, `event`), and UI (`star`, `person`, `check`, `expand_more`, `close`, sun/moon); zero raster photography, external images, or inline SVGs

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#CBE4F0` pastel blue surface, `#2D2D2D` dark text); `.btn--secondary` (matte paper `--bg-secondary` surface, `--border-default`); `.btn--danger` (visually distinct muted red in both themes)
- card: `.card` on `--bg-secondary`, `--border-default`, `--shadow-sm`, `--radius-md`; hover `--shadow-md` and/or `translateY(-2px)`
- other: fixed top-right theme toggle (`z-index` between page content and `--z-modal`); signup `.modal` triggered by Hero & Final CTA "Get started" buttons; CSS Grid permitted exclusively for knolling object-tile grids (`grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); gap: 20px`)

## SECTIONS
- header: fixed top-right theme toggle (`z-index` < `--z-modal`, sun/moon icons)
- hero: 50/50 vertical background split down center (left `--bg-primary` pink `#F6D0D6`, right `--primary` blue `#CBE4F0` via `linear-gradient(90deg, ... 50%, ... 50%)` or pseudo-element; horizontal 50/50 split on mobile); left: eyebrow, single `<h1>`, supporting copy, `.btn--primary` + `.btn--secondary` ("Get started" opens modal); right: pure-CSS knolling object-tile CSS Grid (pastel tiles, Material Symbols, `--shadow-sm`, strict 90deg symmetrical alignment)
- features: 3 `.card` items; each with pastel icon tile rotating mint (`--secondary`) / lavender (`--accent-lavender`) / blue (`--primary`), Material Symbol, title, 1-sentence copy
- how_it_works: 3 numbered steps; `01` / `02` / `03` badges in pastel circles, step title + copy, optional CSS connector line collapsing on mobile, preserving symmetry
- testimonials: 3 cards with quote, `star` rating (+ accessible text label), pastel circle avatar with `person` Material Symbol (no photos), name + role
- pricing: 3 tiers (e.g., Starter / Studio / Pro); middle tier `.card--featured` with `--accent-lavender` (`#E6E6FA`) surface, "Most popular" badge, `--shadow-md`, subtle desktop emphasis; `check` feature list + `.btn`
- faq: accordion of >= 4 real questions; `<button class="faq__trigger">` (`aria-expanded`/`aria-controls`), rotating 180deg `expand_more` icon, CSS-animated `.faq__panel`
- cta: full-width `--secondary` mint (`#D0F0C0`) band; headline, supporting copy, email `.input-group` + `.btn--primary` with `aria-live` confirmation
- footer: brand block, 3 secondary link groups (Product / Company / Support with in-page anchors e.g., Features, Pricing, FAQ), Material Symbol social links, copyright; underline on hover/focus

## DO / DONT
- do: evoke overhead flat-lay look purely in CSS using pastel object tiles, 90deg symmetrical grids, matte paper surfaces, and `2px 2px 5px rgba(0,0,0,0.1)` shadows; use BEM exclusively and keep Tailwind utilities inside `@apply`
- dont: raster photography, external images, inline SVGs, `#ffffff`, CSS Grid on general layout containers, or Tailwind classes in HTML
