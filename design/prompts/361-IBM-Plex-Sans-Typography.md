# THEME: IBM Plex Sans Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate, engineered humanist sans, technical precision, Contemporary Web; category: Typography-Driven (type, whitespace, hairline rules, two-color palette carry entire design; zero photography, illustrations, decorative gradients)
- brand: Invent one concise, credible brand name in precise, technical, corporate English; no lorem ipsum (structural `href="#"` placeholders allowed in footer where no real target exists)

## TOKENS
- light: `--primary:#ffffff` (inverted type & controls on teal); `--secondary:#09524f` (brand teal); `--accent:#09524f`; `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#f1f4f3`; `--text-primary:#0c1f1e`; `--text-secondary:#4a6360`; `--text-success:#0e7a43`; `--text-error:#c0392b`; `--border-default:#d9e2e0`; `--border-success:#0e7a43`; `--border-error:#c0392b`
- dark: Under `@media (prefers-color-scheme: dark)` and `html.dark` (plus `html.light` to override dark system preference; `localStorage` key `theme`, applied at very top of `script.js`): `--accent:#45b8b2`; `--bg-primary:#061514`; `--bg-secondary:#0c2b28`; `--text-primary:#fefefe`; `--text-secondary:#9db5b2`; `--text-success:#57c98a`; `--text-error:#ff8a7d`; `--border-default:#1e3d3a`; `--border-success:#57c98a`; `--border-error:#ff8a7d`; `--shadow-sm:0 1px 2px rgba(0,0,0,.5)`; `--shadow-md:0 10px 28px rgba(0,0,0,.6)`. Brand-teal bands (`#09524F` + white type) and inverted testimonial cards (`#fefefe` + dark teal-ink) remain theme-constant in light AND dark mode
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:16px`; `--shadow-sm:0 1px 2px rgba(12,31,30,.08)`; `--shadow-md:0 10px 28px rgba(12,31,30,.14)`; `--spacing-gap:1.5rem`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(.2, 0, .2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300` (sticky header sits below `--z-dropdown`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'IBM Plex Sans', sans-serif` (weights 300, 400, 500, 600, 700 via Google Fonts); optional **IBM Plex Mono** (400, 500) ONLY for micro-labels, step numerals, and pricing figures
- scale: Display headings (hero, section titles, prices, step numerals): `letter-spacing:-0.03em; line-height:0.9`, strictly left-aligned (never centered); Hero `clamp(2.75rem, 9vw, 7.5rem)`, block ~50-60% viewport width; Body `line-height:1.6`, max `letter-spacing:-0.01em`; Eyebrows uppercase, `+0.08em` tracking
- icons: Google Material Symbols (Outlined) via stylesheet; `expand_more` (FAQ), `check` (pricing/valid), `dark_mode`/`light_mode`; zero inline SVGs, local files, emojis, icon images

## COMPONENT OVERRIDES
- btn: `.btn` `font-weight:600`, `--radius-md`; `.btn--primary` (`--secondary` fill / white text on light; inverted `--primary` fill / `--secondary` text on teal bands); `.btn--secondary` 1px outlined transparent; `.btn--danger` (`--text-error`/`--border-error`, theme-safe); focus ring via `--accent`
- card: `.card` `--bg-secondary`, 1px `--border-default` hairline, `--radius-md`, `--shadow-sm`, `gap:var(--spacing-gap)`; only `.card--interactive` (pricing) lifts on hover (`translateY(-2px)` + `--shadow-md` + accent border) & highlights on `:focus-within`; static cards (Features, Testimonials) have NO hover-lift; `.card--featured` teal accent border or teal header band + "Most popular" badge; `.skeleton`/`.skeleton__line`/`.skeleton__box` & `.card--empty` defined
- other: Tailwind CSS Play CDN (`<script src="https://cdn.tailwindcss.com">`) for layout/spacing/responsive utilities only with token-bound arbitrary values (e.g. `bg-[var(--bg-primary)]`), **NO inline `tailwind.config`** (zero inline JS or `onclick`/`onsubmit` attributes); strict BEM custom classes; `.input-group` with `<p class="input-group__feedback" aria-live="polite">`; `.accordion__trigger`/`.accordion__panel` (`grid-template-rows:0fr->1fr`)

## SECTIONS
- header: Sticky, `--bg-primary` + hairline bottom border; tight-tracked wordmark; anchor nav (Features, How It Works, Pricing, FAQ) hidden below 768px (footer duplicates links, no hamburger required); theme toggle; compact `.btn--primary`
- hero: Brand-teal band (`#09524F`, `min-height:90vh`, flex-centered); uppercase eyebrow (white 80% opacity), 2D isolated `#FFFFFF` headline (~50-60% viewport width, `-0.03em`, `0.9` leading, left-aligned), subcopy (max 46ch, white 78% opacity, `1.6` leading), inverted `.btn--primary` + white `.btn--secondary`, optional CSS-only hairline rules / coordinate microcopy
- features: Light band (`--bg-primary`); eyebrow + left-aligned `h2` + lede; 3 static `.card`s (Material Symbol in tile, `h3`, copy), column -> row >=768px (`align-items:stretch`)
- how_it_works: Light band; 3 steps with oversized `01 / 02 / 03` numerals (Plex Sans 700 or Plex Mono, `--accent`) + title + copy; column -> row >=768px with CSS pseudo-element hairline connector on desktop
- testimonials: Brand-teal band; 3 theme-constant inverted `.card` quotes (`#fefefe` surface, dark teal-ink text), oversized `::before` quote mark, CSS monogram circle (initials, teal fill, white text) + name + role; column -> row >=992px
- pricing: Light band; 3 `.card--interactive` equal-height tiers (middle `.card--featured`), large tight-tracked numerals (Plex Mono allowed), `check` list, `.btn--primary` on featured / `.btn--secondary` on others anchoring to `#final-cta`; column -> row >=992px
- faq: Light band; left-aligned ~48rem measure; 5-6 `.accordion` items
- cta: Brand-teal band; white display headline, supporting line, `.input-group` email capture with inverted `.btn--primary` (loading -> success/error), privacy microcopy
- footer: Brand-teal band; wordmark + blurb; 2-3 columns of secondary links (`href="#"` allowed if no on-page target); bottom copyright + "Back to top"

## DO / DONT
- do: Alternate light bands (`Features`, `How It Works`, `Pricing`, `FAQ`) with theme-constant `#09524F` teal bands (`Hero`, `Testimonials`, `Final CTA`, `Footer`); left-align all headings (`-0.03em`, `0.9` leading)
- dont: Do NOT introduce modals, dialogs, or popups; do NOT add inline `<script>` (including `tailwind.config`), inline `onclick`/`onsubmit`, hover-lift on static cards, or photography/gradients
