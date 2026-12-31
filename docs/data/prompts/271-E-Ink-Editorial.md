# THEME: E-Ink Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial; near-monochrome charcoal-on-warm-e-paper editorial system (e-reader interfaces, newsroom dashboards, long-form reading); quiet, precise, reading-first hierarchy, crisp 1px hairlines, mono uppercase labels, flat surfaces, zero decorative shadows, zero transparency, zero blur, zero raster images.
- brand: Invent one coherent premium product (suggested: **"Folio"**, subscription reading platform built for e-paper displays); restrained, confident English copy (no lorem ipsum).

## TOKENS
- light: Default on `:root`. `--bg-primary`: `#e7e5dc` (warm e-paper); `--bg-secondary`: `#f2f0e7`; `--bg-inset`: `#d5d3ca`; `--primary`: `#22221f`; `--secondary`: `#59574f`; `--text-primary`: `#22221f`; `--text-secondary`: `#62615b`; `--text-on-primary`: `#f2f0e7`; `--text-success`: `#3f5a46`; `--text-error`: `#6f3b34`; `--border-default`: `#22221f`; `--border-soft`: `#62615b`; `--border-success`: `#3f5a46`; `--border-error`: `#6f3b34`.
- dark: `@media (prefers-color-scheme: dark) { :root:not(.light) }` + `.dark` override (`localStorage` key `"theme"`). `--bg-primary`: `#171613`; `--bg-secondary`: `#201f1c`; `--bg-inset`: `#121110`; `--primary`: `#f2f0e7`; `--secondary`: `#b9b6ab`; `--text-primary`: `#eceae1`; `--text-secondary`: `#a3a097`; `--text-on-primary`: `#1c1b18`; `--text-success`: `#9db3a0`; `--text-error`: `#c9968d`; `--border-default`: `#eceae1`; `--border-soft`: `#5a5850`; `--border-success`: `#9db3a0`; `--border-error`: `#c9968d`.
- shape: `--radius-sm: 0`, `--radius-md: 0`, `--radius-lg: 0` (flat e-paper sharp corners), `--radius-pill: 999px` (badge chips only); `--shadow-sm: none`, `--shadow-md: none`; `--spacing-gap: 1rem`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 1000`; `--dither`: `repeating-linear-gradient(45deg, rgba(34,34,31,.045) 0 1px, transparent 1px 4px)` (dark: `rgba(242,240,231,.05)`) on fixed `body::before` with `pointer-events: none`.
- motion: `--transition-fast: 120ms`, `--transition-normal: 200ms`, `--ease-standard: cubic-bezier(.2,.8,.2,1)`; disabled under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `'Newsreader'` (serif headlines, pull quotes); `--font-base`: `'Inter'` (body/UI); `--font-mono`: `'IBM Plex Mono'` (eyebrow labels, badges, step numbers, prices, legal lines); Google Fonts `preconnect` + `<link>`; Georgia/Arial/Courier New retained only as stack fallbacks.
- scale: `--text-xs`..`--text-5xl` (0.75rem-4rem); hero `h1` fluid `clamp()` between `--text-3xl` and `--text-5xl`.
- icons: Google Material Symbols Outlined only; signature section header pattern = mono uppercase letter-spaced eyebrow above serif heading, separated by double hairline rule (two 1px lines, 3-4px apart).

## COMPONENT OVERRIDES
- btn: `.btn` (`--bg-inset`, `1px solid var(--border-default)`, `--font-base` 700 `--text-sm`); `.btn--primary` (`--primary` + `--text-on-primary`), `.btn--ghost` (transparent + `currentColor` hairline), `.btn--danger` (oxide border + `--text-error`); hover shifts surface tone only (no shadows); focus `outline: 3px solid var(--secondary); outline-offset: 3px`; `.is-loading` swaps label for rotating `progress` icon.
- card: `.card` (`--bg-secondary`, `1px solid var(--border-default)`, `align-items: flex-start`); interactive hover thickens border to 2px or shifts to `--secondary` + surface tone step; `:focus-within` border `--secondary`; `.card--skeleton` e-ink refresh (`--bg-inset` blocks with subtle opacity pulse, no glossy shimmer); `.card--empty` centered Material Symbol + hairline frame.
- other: Pure Flexbox everywhere (`align-items: center` default; documented exceptions: `.card` content `flex-start`, card rows `stretch`; `.grid` primitive re-expressed as `flex-wrap: wrap` with `flex: 1 1 240px` children, no CSS Grid); custom CSS with strict BEM (no framework); `.input-group` (3px `--secondary` focus ring, `--border-success`/`--border-error` + icon + text).

## SECTIONS
- header: Sticky `.nav` (`--bg-secondary`, bottom hairline); serif wordmark; anchor links (`--text-secondary`, underline hover); theme toggle (`dark_mode`/`light_mode`); `.btn--primary` CTA; below 640px hide/wrap links keeping wordmark, toggle, CTA visible.
- hero: `--bg-primary` + dither; mono eyebrow (e.g. "ISSUE Nº 01 - DIGITAL EDITION"); fluid serif `h1`; muted subcopy (~60ch); `.btn--primary` + `.btn--ghost`; below, hairline-framed specimen strip of 3 mono product stats; no images.
- features: Section header pattern; flex row of 3 `.card`s (Material Symbol in hairline square chip, mono label, serif `h3`, muted paragraph).
- how_it_works: 3 steps with mono number ("01"), serif title, muted text, joined by hairline rules (horizontal desktop, left vertical rail mobile).
- testimonials: 2-3 editorial pull quotes: large serif italic quote, top hairline rule, mono attribution (`--text-secondary`), hairline-bordered initial chips (no photos).
- pricing: 3 tiers; middle tier inverted (`--primary` bg + `--text-on-primary` text); mono plan label, serif price + "/month", Material Symbol `check` (included) & `remove` (not included) for non-color meaning, `.btn--primary` middle / `.btn--ghost` others, mono fine print.
- faq: 5-6 questions (billing, devices, offline reading, cancellation, gifting) with `.accordion__trigger` + `add` icon rotating 45deg to `close`, hairline separators; NO modals/popups.
- cta: Inverted band (`--primary` bg, `--text-on-primary` text, `currentColor` button borders); serif headline, short copy, `.input-group` email capture (~1.2s `.is-loading` -> `aria-live` check/error feedback).
- footer: `--bg-secondary`, top hairline; wordmark + tagline, 3 secondary columns (Product, Company, Legal; 3-4 links each), mono legal line with dynamic year.

## DO / DONT
- do: Validate both light and dark modes across 320-640px and desktop (contrast, hairlines, inverted pricing/CTA blocks, dither overlay); pair every state with icon, text, or shape.
- dont: Zero decorative shadows, zero `backdrop-filter`, zero blur, zero rgba fills (except `--dither`), zero glossy shimmer, zero CSS Grid, zero modals/popups, zero raster images/photos, zero inline SVGs/emoji/lorem ipsum.
