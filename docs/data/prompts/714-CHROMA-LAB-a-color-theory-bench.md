# THEME: CHROMA LAB: A Color Theory Bench
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Scientific, 2020s Contemporary; scientific specimen sheet / laboratory bench aesthetic with blueprint grid lines and monospace specimen tags (`SPECIMEN 01 - SUBTRACTIVE MIX`, `DeltaE < 2.0`, `CONTRAST: PASS`); keywords: color, mixer, scientific, animated, gradient, blur, grid-layout; effects: Blur, Gradients, Hover Effects; CSS techniques: CSS Grid, Flexbox, Blend Modes, CSS Filters, Keyframes, Transitions, Transforms, Gradients, Box Shadows, Border Radius, Aspect Ratio; CSS stack: clean custom CSS (tokens -> base/reset -> layout -> components -> utilities), no CSS-in-JS.
- brand: CHROMA LAB; scientific bench for mixing, measuring, and shipping accessible color; real English copy, no lorem ipsum; default mode: Light (Dark mandatory); `localStorage` key: `chroma-lab-theme`.

## TOKENS
- light: `:root`; `--primary: #2F6BFF` (surfaces, glows, gradients); `--primary-strong: #1F55E0` (AA-safe links & filled buttons with white text >=4.5:1); `--secondary: #8B887F` (borders, decorative, or >=24px / 18.66px bold text only); `--bg-primary: #F5F4F0` (warm paper); `--bg-secondary: #FFFFFF` (permitted only for card/surface fills, never page bg; other near-whites `#fefefe`); `--bg-tertiary: #ECEBE4` (inset wells, specimen strips); `--text-primary: #1C1B18`; `--text-secondary: #6B685F` (darkened `#8B887F` for >=4.5:1 body copy); `--text-success: #15803D`; `--text-error: #B42318`; `--border-default: #E3E1D8`; `--border-success: #15803D`; `--border-error: #B42318`; constant specimen hues: `--spec-red: #FF5252`, `--spec-yellow: #FFD43B`, `--spec-blue: #2F6BFF`; `--mix-blend: multiply`; soft low-spread lab `--shadow-sm` / `--shadow-md`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--bg-primary: #1C1B18`; `--bg-secondary: #26241E`; `--bg-tertiary: #2E2C26`; `--text-primary: #F5F4F0`; `--text-secondary: #A9A59A`; `--border-default: #3B3931`; `--primary: #2F6BFF`; `--primary-strong: #7DA2FF` (pair with `#1C1B18` button text); `--text-success: #4ADE80`; `--text-error: #FF8073`; matching `--border-success`/`--border-error`; elevated dark shadows; `--mix-blend: screen`.
- shape: `--radius-sm: 4px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--spacing-gap: 1.5rem`; `.container` max-width `~1160px`; `--z-header: 50`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; IntersectionObserver `.is-visible` guarded by `.js` class + `prefers-reduced-motion` (disables drift, lift, shimmer; keeps instant state changes).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Space Grotesk` (600/700, `--font-display`), `Inter` (400/500/600, `--font-base`), `IBM Plex Mono` (400/500, `--font-mono` for specimen labels, step numbers, data, prices).
- scale: fluid `clamp()` typography and spacing.
- icons: Google Material Symbols (Outlined); glyphs: `science`, `tune`, `visibility`, `palette`, `format_quote`, `check`, `light_mode`, `dark_mode`, `error`.

## COMPONENT OVERRIDES
- btn: `.btn--primary` filled with `--primary-strong` and theme-paired text; `.btn--ghost` bordered transparent; `.btn-danger` distinct in both themes; `.is-loading` keeps fixed `min-width` so button dimensions never distort.
- card: `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + shadow shift; swatches/avatars intensify via `filter: saturate()`/`hue-rotate()`; `.card--skeleton` + empty state defined.
- other: Blueprint background grid behind hero (low-opacity repeating `linear-gradient` of `--border-default`); hero mixer artwork: 3 blurred circles (`filter: blur(48px)`, 14-20s alternating drift/orbit keyframes, `aspect-ratio`, `--spec-red`/`--spec-yellow`/`--spec-blue`, `mix-blend-mode: var(--mix-blend)`) with pinned mono labels; no modal required (if added, standard centered flex/`--z-modal`).

## SECTIONS
- header: sticky `backdrop-filter: blur()` + translucent `--bg-primary` (`@supports` solid fallback); "CHROMA LAB" wordmark + `science` icon, smooth-scroll links (Features, Process, Pricing, FAQ), theme toggle, "Open the Bench" CTA; mobile collapses to hamburger disclosure (`aria-expanded`/`aria-controls`, `--z-dropdown`, Esc close).
- hero: 2-col Grid -> 1-col mobile over blueprint grid; left: mono eyebrow, H1 ("Color theory, put to the test.") with `background-clip: text` gradient phrase, subcopy, "Open the Bench" `.btn--primary` + "See the method" `.btn--ghost`, mono stats row ("16.7M mixable values · WCAG-checked output · Zero image assets"); right: 3-circle subtractive/additive mixer visual.
- features: 3 `.card` blocks: "Spectral Mixer" (`tune`), "Contrast Lab" (`visibility`), "Gamut Mapper" (`palette`), each with `<h3>`, body copy, "Learn more ->" link, thin top-edge gradient swatch strip.
- how_it_works: 3 steps ("01 Load your swatches", "02 Run the mix", "03 Export the evidence") with large `--font-mono` numerals, stepping spectrum specimen swatches, 1-sentence copy, horizontal gradient progress line (fills downward on mobile).
- testimonials: 3 quote cards: `format_quote`, 1-2 sentence quote, gradient-initials avatar circle (from specimen hues), name + role.
- pricing: Monthly/Annual toggle (`role="switch"`, `aria-checked`, "save 20%" mono note, `aria-live="polite"`); 3 tiers: Bench (Free), Lab (featured: gradient border, `--shadow-md`, scaled/elevated, mono "MOST TESTED" badge), Studio (teams); `check` lists.
- faq: 5 Q&As (color spaces, WCAG guarantees, export formats, browser support, refunds); `<button>` (`aria-expanded`, `aria-controls`) + `role="region"` (`aria-labelledby`), rotating chevron, `grid-template-rows` or `max-height` transition.
- cta: full-width band over blurred gradient blobs; H2 ("Put your palette on the bench."); email `.input-group` with ~900ms simulated loading -> success/error in `aria-live`.
- footer: Grid: brand column (wordmark, one-liner, Material social buttons with `aria-label`s) + 3 columns: Product (Features, Pricing, Changelog, Roadmap), Resources (Color docs, Contrast guide, API), Company (About, Contact, Privacy); bottom bar: copyright, mono tag ("Built on the visible spectrum"), theme-mode note.

## DO / DONT
- do: use CSS Grid for macro layouts and Flexbox (`align-items: center` default) for component internals; restrict raw `#8B887F` to borders, decorative elements, or >=24px / 18.66px bold text; include `@supports` solid fallback for header blur.
- dont: use `#FFFFFF` as page background (only `#F5F4F0` in light, `#FFFFFF` strictly for `--bg-secondary`); use inline SVGs, external/local images, or CSS-in-JS.
