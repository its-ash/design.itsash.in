# THEME: Editorial Grid / Magazine
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial print-inspired magazine (2020s Editorial Digital); named-area asymmetric grid, editorial typography, pull quotes, drop caps, multi-column text, bylines, hairline dividers with oversized folio numerals, generous white space, sharp corners, high-contrast ink-on-paper surfaces.
- brand: Invent a fitting luxury-editorial brand name, headlines, bylines, testimonial names/roles, FAQ Q&A, pricing tiers/features; all English copy, no lorem ipsum; imagery allowed via `https://picsum.photos/seed/<seed>/<width>/<height>.jpg` with descriptive `alt` and `figcaption`.

## TOKENS
- light: `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #F4F1EC`; `--text-primary: #0A0A0A` (`#000000` permitted for text and max-contrast accents); `--text-secondary: #55524C`; `--primary: #9B1B30` (oxblood); `--secondary: #8A8578` (muted taupe); `--border-default: #E3DED6`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- dark: `--bg-primary: #0E0D0B`; `--bg-secondary: #171512`; `--text-primary: #F5F2EC`; `--text-secondary: #A8A29A`; `--primary: #D0627A` (brightened oxblood; verify >=4.5:1 or restrict to borders, underlines, and large display type); `--border-default: #2E2A25`; contrast pairing enforced in both modes.
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; `--shadow-sm`, `--shadow-md` (restrained; favor hairline rules); `--spacing-gap`, `--gap-sm`, `--gap-md`, `--gap-lg` (asymmetric section gaps); `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `scroll-behavior: smooth` + `scroll-margin-top`; IntersectionObserver `.is-visible` (content visible without JS); rAF `translateY` parallax on hero/section imagery; masked line-reveal/fade-up on hero headline; 3D `rotateY` page-flip testimonials (fade fallback under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` with `preconnect`: `--font-display: Fraunces`, `--font-base: Newsreader`, `--font-sans: Inter` (UI labels, buttons, nav).
- scale: fluid `clamp()` sizing (hero up to ~7rem), ~65-75ch body measure; drop caps via `::first-letter` on `.lede` (floated, ~3-4em `--font-display`, accent color); `column-count: 2` + `column-gap` + optional `column-rule: 1px solid var(--border-default)` (1 column `<640px`); `blockquote` pull quotes with `::before` oversized quote glyph + `cite`/`figcaption` byline.
- icons: Google Material Symbols (Outlined) exclusively; `dark_mode`/`light_mode`, `menu`/`close`, `check`, FAQ chevron, footer social icons.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (solid ink: black-on-paper light, paper-on-ink dark), `.btn--ghost` (outlined), `.btn--accent`, `.btn--danger`; uppercase letter-spaced sans label.
- card: `.card` with `--bg-secondary`/paper surface, hairline `--border-default`, `--shadow-sm`; feature cards staggered/offset on desktop asymmetric grid (never uniform equal-width row); pricing cards equal-height via `align-items: stretch`.
- other: CSS organized in `@layer tokens, base, layout, components, utilities`; macro sections use `display: grid` + `grid-template-areas` (redefined per breakpoint, single column on small viewports; explicit exception to Flexbox-only); Flexbox for component alignment; BEM (`block__element--modifier`); `.section--inverse` swaps `--bg-*`/`--text-*`; all images wrapped in `figure`/`figcaption`.

## SECTIONS
- header: sticky masthead wordmark in `--font-display`, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, mobile hamburger overlay (`menu`/`close`).
- hero: named-area asymmetric grid: oversized display headline (`clamp()` up to ~7rem), kicker eyebrow, byline, issue metadata (`Issue No. 01 - 2025`), drop-cap `.lede`, large `figure`/`figcaption` feature image (rAF parallax), `.btn--primary` + `.btn--ghost`.
- features: 3 editorial "departments" on asymmetric grid (e.g., 7/5 column split with offset rows); numeral or Material Symbol, title, measured body text, hairline divider.
- how_it_works: 3 steps with oversized display-serif folio numerals (`01`, `02`, `03`), step titles, descriptions, hairline dividers; vertical stack on mobile.
- testimonials: 3D `rotateY` page-flip carousel cycling 3 pull-quote `blockquote`s with oversized quote glyphs, italic display-serif quotes, `name - role` bylines, optional round avatars, prev/next controls, keyboard support, `aria-live`.
- pricing: 3-tier print-inspired rate card, equal-height grid, middle tier highlighted (accent border/fill, "Most Popular" tag), name, price, `check` feature list, CTA.
- faq: 5-6 Q&A accordion items with rotating chevron and `grid-template-rows: 0fr -> 1fr` expansion.
- cta: full-bleed `.section--inverse` ink band, large display-serif statement, newsletter `.input-group` + `.btn--primary` submit.
- footer: secondary link columns (Company, Resources, Legal), Material Symbol social icons, colophon ("Set in Fraunces & Newsreader"), dynamic copyright year.

## DO / DONT
- do: enforce >=4.5:1 body text contrast pairing in both themes; restrict accent to borders, underlines, and large display type where it fails 4.5:1 on a surface; wrap all imagery in `figure`/`figcaption`; ensure scroll-reveal content stays visible without JS.
- dont: use `#ffffff` bg; render feature cards as a uniform equal-width desktop row; replace native CSS (`::first-letter`, `column-count`, `grid-template-areas`) with Tailwind utility soup; use inline event handlers, raw SVGs, or emoji icons.
