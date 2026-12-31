# THEME: Islamic Geometric
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; girih tilework, geometric arabesque, measured star-and-polygon tessellations (Darb-i Imam shrine to Alhambra, 8th century to present); ink, lapis, turquoise, warm parchment; symmetry and repetition as structural rhythm; shadow and blur effects (tile elevation shadows, backdrop blur on sticky nav); reverent, precise, scholarly-yet-warm tone.
- brand: **GIRIH** ("The Geometry of Heritage"), digital archive and academy celebrating Islamic geometric artistry.

## TOKENS
- light: Default on `:root` (warm parchment); `--color-bg: #f6eddb`; `--color-surface: #fffaf0`; `--color-surface-2: #e6d9be`; `--color-text: #173a3a`; `--color-text-muted: #49625e`; `--color-primary: #066c72`; `--color-accent: #c69332`; `--color-lapis: #214f87`; `--color-primary-deep: #066c72` (constant primary button fill with `#fffaf0` text); `--color-success: #2e6b52`; `--color-error: #a63d3d`; `--text-success`, `--text-error`, `--border-success`, `--border-error`.
- dark: `html.dark` + `@media (prefers-color-scheme: dark)` (ink night); `--color-bg: #0e2424`; `--color-surface: #14302f`; `--color-surface-2: #1d403e`; `--color-text: #f2ead9`; `--color-text-muted: #b4c2bc`; `--color-primary: #2fa3a8` (lifted turquoise for text/icons); `--color-accent: #d9a84e` (luminous gold); `--color-lapis: #8fb0e0`; `--color-success: #7fbf9f`; `--color-error: #e08a8a`; `--shadow-tile: 0 1px 0 rgba(255,250,240,.06) inset, 0 6px 18px rgba(0,0,0,.45)`; `--shadow-md: 0 6px 18px rgba(0,0,0,.45)`; `localStorage` key `girih-theme`; primary buttons retain `--color-primary-deep` (`#066c72`) + `#fffaf0` text in both themes.
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px`; `--radius-pill: 999px` (crisp tile edges); `--shadow-tile: 0 1px 0 #fffaf0 inset, 0 6px 18px rgba(23,58,58,.14)`; `--shadow-inlay: 0 0 0 2px #c69332 inset`; `--shadow-sm: 0 2px 6px rgba(23,58,58,.10)`; `--shadow-md: 0 6px 18px rgba(23,58,58,.14)`; `--space-1` (4px) .. `--space-24` (96px); `--spacing-gap: var(--space-4)`; `.wrap` `max-width: 1120px`; `--star-grid: conic-gradient(from 30deg at 50% 50%, #066c72 0 30deg, transparent 31deg 60deg, #c69332 61deg 90deg, transparent 91deg 120deg, #214f87 121deg 150deg, transparent 151deg 180deg)`.
- motion: `--transition-fast: 160ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(.2,.7,.2,1)`; `--z-nav: 100`; `--z-dropdown: 200`; `--z-modal: 300`; `--z-toast: 400`; `prefers-reduced-motion: reduce` sets near-zero durations.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: "Marcellus", Georgia, serif`; `--font-sans: "Inter", Arial, Helvetica, sans-serif` (400/500/700); `--font-mono: ui-monospace, monospace` (Google Fonts loaded; Arial/Georgia remain system fallbacks only).
- scale: `--text-xs: .75rem` .. `--text-5xl: 4rem` with `clamp()` fluid headings.
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); glyphs: `auto_awesome`, `menu_book`, `grid_on`, `architecture`, `school`, `history_edu`, `format_quote`, `star`, `check`, `expand_more`, `mail`, `arrow_forward`, `dark_mode`, `light_mode`, `menu`, `close`, `public`.

## COMPONENT OVERRIDES
- btn: Clean custom CSS (no framework); `.btn--primary` uses `--color-primary-deep` (`#066c72`) + `#fffaf0` text in both themes; hover lifts `translateY(-2px)` + gold accent; `:focus-visible` `outline: 3px solid var(--color-accent); outline-offset: 3px`; active `scale(.97)`.
- card: `--color-surface` bg, `1px solid var(--color-primary)` border, `--shadow-tile` elevation; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` highlights with accent / `--shadow-inlay`.
- other: Pure CSS gradient ornament utilities (`.medallion` via `--star-grid`, `.band` via `repeating-linear-gradient`, `.lattice` via `radial-gradient`), behind content (`aria-hidden="true"`, non-interactive); FAQ accordion uses `<button aria-expanded aria-controls>` + CSS `grid-template-rows: 0fr -> 1fr` + rotating `expand_more`; breakpoints ~620px and ~960px; toast on subscribe success.

## SECTIONS
- header: Sticky `.nav` with backdrop blur; brand "GIRIH" + tagline; links (Archive, Studio, Courses, Pricing, FAQ); theme toggle; mobile disclosure menu.
- hero: Badge ("8th century - today"); display headline ("The Geometry of Heritage, Open to Everyone"); lead copy on digitized Islamic geometric art archive; `.btn--primary` ("Explore the Archive") + `.btn--ghost` ("See How It Works"); decorative star medallion (`--star-grid`) + girih band divider.
- features: 3 `.card`s: Pattern Archive (12,000+ high-res scans), Tessellation Studio (trace constructions step by step), Scholar-Led Courses (historians of Islamic art); each with Material icon inside a medallion, title, description.
- how_it_works: 3 steps: 01 Create a free profile -> 02 Explore and trace patterns in the Studio -> 03 Save, export, and share your studies; numbered medallion markers with connecting rule.
- testimonials: 3 quotes (curator, architect, pattern designer) with names/roles and five-star `star` ratings.
- pricing: 3 tiers: Visitor (Free), Scholar ($9/mo, featured with "Most Chosen" badge), Institution ($49/mo); `check` icon feature lists + 1 CTA per tier.
- faq: 5-6 items (What is girih?, Public domain scans?, Commercial use?, Student discounts?, Studio differences?, Institutional licensing?).
- cta: Newsletter signup ("One pattern, carefully explained, every Friday.") with `.input-group` email input, subscribe button, loading/success/error states, toast.
- footer: Brand blurb, link columns (Explore, Collections, Legal: Privacy/Terms/Accessibility), social/contact Material icons, copyright line.

## DO / DONT
- do: Build all ornament (star medallions, girih bands, lattices) purely with CSS gradients (`conic-gradient`, `repeating-linear-gradient`, `radial-gradient`); validate WCAG AA contrast in both themes; use `#fefefe` (never `#ffffff`) if near-white is ever needed.
- dont: Never use SVGs or images for ornament or icons; never use `#ffffff` as a background; never leave decorative ornaments without `aria-hidden="true"`.
