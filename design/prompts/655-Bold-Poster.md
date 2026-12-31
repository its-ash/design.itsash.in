# THEME: Bold Poster
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Design Studio Editorial Poster, High-Contrast, Manifesto, Typographic; loud magazine-cover slide rhythm, generous whitespace, minimal copy, 2px solid ink frames, single fire-engine red accent discipline
- brand: Fictional design-studio product in loud manifesto English voice; purely typographic with Shrikhand wordmark logo (zero raster images); Tailwind Play CDN or compiled build permitted with BEM-only classes in HTML (never scatter raw utility classes in markup)

## TOKENS
- light: `--primary:#D8000F` (fire-engine red); `--secondary:#1C1410` (ink); `--bg-primary:#FFFFFF` (explicit theme override for light canvas); `--bg-secondary:#F5F2EF` (all other near-white surfaces/cards/panels/inputs/footer, never `#ffffff`); `--text-primary:#1C1410`; `--text-secondary:#5C5148`; `--accent-lift:#D8000F`; `--text-success:#1E7A46`; `--border-success:#1E7A46`; `--text-error:#B00020`; `--border-error:#B00020`; `--border-default:#1C1410`; red text on `--bg-primary` only >=24px (or >=18.66px bold), on `--bg-secondary` display/icons/borders only
- dark: `@media (prefers-color-scheme: dark)` and `.dark` (class wins): `--primary:#D8000F` (fills only); `--secondary:#1C1410`; `--bg-primary:#1C1410`; `--bg-secondary:#251C16`; `--text-primary:#F5F2EF`; `--text-secondary:#B3A79D`; `--accent-lift:#FF4D42` (red for text/borders/icons on dark); `--text-success:#4CC38A`; `--border-success:#4CC38A`; `--text-error:#FF6B61`; `--border-error:#FF6B61`; `--border-default:#F5F2EF`
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px`; `2px solid var(--border-default)` editorial frames; subtle ink-tinted `--shadow-sm`/`--shadow-md` + optional `--shadow-hard:0.5rem 0.5rem 0 var(--secondary)` on card hover and highlighted pricing tier; `--spacing-gap:1.5rem`; `--section-gap:clamp(4rem,8vw,8rem)`; container `max-width:1200px`, `padding-inline:clamp(1.25rem,5vw,3rem)`; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:150ms` (ink<->red hover color shifts); `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.33,1,0.68,1)`; `prefers-reduced-motion: reduce` disables transitions, transforms, shimmer, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Shrikhand', cursive` (weight 400 ONLY, never apply faux bold or other weights); `--font-base:'Space Grotesk', sans-serif` (400/500/700)
- scale: hero `h1` `clamp(3rem,8vw,7rem)`, tracking `-0.02em`, lh `1.05`; `--display-size:clamp(2.25rem,5vw,4.5rem)` section headlines; body `1rem-1.125rem`, lh `1.6`; eyebrows `Space Grotesk` uppercase, tracking `0.2em`, `0.75rem`; high contrast between huge Shrikhand statements and tight letterspaced grotesque labels
- icons: Google Material Symbols Outlined only (zero inline SVGs, local icon fonts, or emoji); glyphs: `dark_mode`/`light_mode`, `menu`, `bolt`, `palette`, `auto_awesome`, `format_quote`, `check`, `add`, `close`, `arrow_upward`, `progress`, `error`

## COMPONENT OVERRIDES
- btn: Space Grotesk 700 uppercase (`0.08em`), `padding:1rem 2rem` (`.btn--sm` header, `.btn--lg` hero); `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (light: ink bg + red border, fills red on hover; dark: red fill + cream text + `--accent-lift` border); hover 150ms red<->ink shift; focus `outline:3px solid var(--accent-lift); outline-offset:3px`; active `scale(0.97)` + hard shadow collapse; `.is-loading` spinning `progress` icon
- card: `--bg-secondary`, `2px solid var(--border-default)`, `--radius-md`, red Shrikhand index numerals on Features/Steps; hover `translateY(-2px)` + elevation (`--shadow-hard` optional) + red numeral/icon accent; `:focus-within` border -> `var(--accent-lift)`; `.card--skeleton` shimmer; `.card--empty` Material icon + guidance text
- other: `.input-group` valid `--border-success`+`check`, invalid `--border-error`+`error` icon+`aria-live` text (never color alone since accent is red); `.modal` opened by Pricing "Full plan details" link (`role="dialog"`, `aria-modal="true"`, `--z-modal`, `close` button, Esc/backdrop close, focus trap, body scroll lock); FAQ ARIA accordion (`add` rotating 45deg, CSS height transition, red left rule/icon when open)

## SECTIONS
- header: sticky `--bg-primary`, `2px solid var(--border-default)` bottom border; Shrikhand wordmark; links (`#features`, `#how-it-works`, `#pricing`, `#faq`) 150ms red hover shift; `dark_mode`/`light_mode` toggle (`localStorage` key `theme`); `.btn--sm` CTA; mobile `menu` panel (`aria-expanded`, Esc closes)
- hero: full-height poster composition, centered flex col; uppercase eyebrow, Shrikhand `h1` at `--hero-size` with one `<span class="hero__accent">` red word, one short supporting line, `.btn--primary--lg` + `.btn--ghost--lg` (no feature lists)
- features: eyebrow + Shrikhand `h2` (`--display-size`); 3 `.card` row->col, each with Material icon (`bolt`, `palette`, `auto_awesome`), `h3`, one-line manifesto copy, red Shrikhand index numeral
- how_it_works: 3 steps with huge Shrikhand `01`/`02`/`03` numerals (red or ink with red accent), `h3`, one-line copy; connected by CSS 2px ink/red border rules (no SVG/images)
- testimonials: 1 featured magazine-cover pull-quote (Shrikhand, red `format_quote` icon) + 3-card row of shorter quotes with Shrikhand initials medallions in bordered circles + uppercase attributions (no photos/avatars)
- pricing: 3 `.card` tiers; middle highlighted (`2px solid var(--accent-lift)`, `--shadow-hard`, `scale(1.02)`, red "MOST POPULAR" badge with white text); uppercase name, Shrikhand price, `check` list, CTA (`.btn--primary` middle, `.btn--secondary` others) with ~1s `.is-loading` -> `.is-success` `aria-live` demo, plus "Full plan details" modal trigger
- faq: 6-item ARIA accordion (`add` rotates 45deg, red left rule/icon when expanded)
- cta: inverted ink poster band (`--secondary` bg, `--text-primary` cream text); massive Shrikhand manifesto statement with one red accent word; email `.input-group` + `.btn--primary` with validation and loading->success/error `aria-live` feedback
- footer: `--bg-secondary`; Shrikhand wordmark, 3 link columns (Product, Company, Legal), Material-icon social links, copyright, "Back to top" link with `arrow_upward` (150ms red hover shift)

## DO / DONT
- do: use fire-engine red sparingly (one headline accent word per section, buttons, active/expanded states, index numerals, one badge); pair huge Shrikhand 400 with tight uppercase Space Grotesk; use `#F5F2EF` or `#fefefe` for non-canvas light surfaces
- dont: apply faux bold or weights !=400 to Shrikhand; paint large zones red; use `#ffffff` outside `--bg-primary` light canvas; scatter raw Tailwind utilities in HTML; use raster images, inline SVGs, or emoji; communicate errors by color alone
