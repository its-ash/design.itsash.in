# THEME: Constructivism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Russian Constructivism (1915-1930s: Rodchenko, El Lissitzky, Stenberg brothers); Art & Illustration poster aesthetic; bold diagonals, dynamic asymmetry, red/black/cream, heavy condensed uppercase type, geometric propaganda shapes, duotone photomontage, industrial and purposeful.
- brand: Original English copy in a Constructivist propaganda voice (short, imperative, confident, uppercase display headlines); zero lorem ipsum; `#` or in-page anchors permitted only for unspecified footer/legal destinations.

## TOKENS
- light: `--primary: #d7261e` (revolutionary red); `--secondary: #141414` (ink black); `--bg-primary: #f0ece1` (cream); `--bg-secondary: #fefefe` (near-white surface, replaces source `#ffffff`); `--text-primary: #141414`; `--text-secondary: #3a3a3a`; `--text-success: #2a6e4f`; `--text-error: #b31b1b`; `--border-default: #141414`; `--border-error: #b31b1b`; `--border-success: #2a6e4f`.
- dark: Mandatory despite source omission; `--primary: #e63a31`; `--secondary: #f0ece1` (inverts to cream); `--bg-primary: #141414`; `--bg-secondary: #1f1f1f`; `--text-primary: #f0ece1`; `--text-secondary: #cfc9bb`; `--text-success: #7ccb9c`; `--text-error: #ff7a70`; `--border-default: #f0ece1`; `--border-error: #ff7a70`; `--border-success: #7ccb9c`; `--shadow-sm: 3px 3px 0 var(--primary)`; `--shadow-md: 6px 6px 0 var(--primary)`. Red text on dark permitted only for large display type (>=24px or >=18.66px bold) and UI accents; body copy uses `--text-primary`.
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px` (sharp corners mandatory); `--shadow-sm: 3px 3px 0 var(--secondary)`; `--shadow-md: 6px 6px 0 var(--secondary)` (hard offset print-block shadows, replaces source `--shadow-none: none`, zero blur); `--diagonal: -15deg`; `--spacing-gap: 24px`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: linear` (mechanical, industrial easing).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Anton` (`--font-display: 'Anton', 'Oswald', sans-serif`, replaces unavailable 'Alternate Gothic'; uppercase, tight leading, oversized scale), `Oswald` (`--font-base: 'Oswald', sans-serif`; uppercase with letter-spacing for kickers/nav/buttons).
- scale: Fluid `clamp()` scale mapped from source `--text-*` steps.
- icons: Material Symbols (`light_mode`/`dark_mode`, `progress_activity`, `check`, `error`, `expand_more`, `close`); images only `https://picsum.photos/seed/<seed>/<w>/<h>` with descriptive seeds.

## COMPONENT OVERRIDES
- btn: Anton/Oswald bold uppercase, 2px border, 0px radius; hover shifts hard shadow and/or `brightness()`; focus `:focus-visible` `outline: 2px solid var(--primary); outline-offset: 2px`; active `scale(0.97)`; `.is-loading` rotates Material `progress_activity`; `.btn--danger` distinct from `.btn--primary` in both themes (e.g., solid black with red border in light, inverted in dark).
- card: `--bg-secondary`, 2px `--border-default`, 0px radius; hover shadow/transform shift + `translateY(-2px)`; `.card--skeleton` uses diagonal shimmer sweep animation; editorial card/step text blocks may use `align-items: flex-start` with CSS comment.
- other: `.wedge` skewed divider bands (`aria-hidden="true"`), `clip-path: polygon(...)` red wedges anchored to section corners, `transform: skewX(var(--diagonal))` badges/labels (counter-skew on text); CSS-only logo mark (red square + black bar); duotone photomontage wrapper (`background: var(--primary)` + `filter: grayscale(1) contrast(1.15)` + `mix-blend-mode: multiply`, adjusted for dark mode); geometric propaganda circles/triangles/bars (`aria-hidden="true"`); `.modal` (2px border, hard shadow, opening/open/loading/success/error/closing states, auto-close on success); `.toast` (`--z-toast`, auto-dismiss ~4s).

## SECTIONS
- header: Sticky `.nav`, `--bg-secondary`, 2px `--border-default` bottom; CSS logo mark + Anton wordmark; uppercase Oswald links (red underline offset hover); theme toggle; `.btn--primary` CTA; mobile hamburger dropdown at `--z-dropdown`.
- hero: ~90vh asymmetric two-column (stacked on mobile), large corner red wedge bg; left: `.badge` kicker, giant Anton headline with red-wedge pseudo-element behind one highlighted word, Oswald subcopy, `.btn--primary` + outline `.btn--secondary`; right: diagonally clipped duotone `picsum.photos` photomontage + CSS geometric shapes; sections use `overflow: clip` so diagonals never overflow horizontally at 320px+.
- features: Red kicker + Anton title; flex-wrap row (`flex: 1 1 300px`) of 3 `.card--feature` panels with Material Symbol inside red/black geometric block, `01/02/03` tag, Anton title, Oswald copy, 2px border.
- how_it_works: Oversized red Anton numerals (`01`/`02`/`03`), title, copy; diagonal red bar connectors (`aria-hidden`) on desktop; vertical timeline with left border on mobile.
- testimonials: 3 quote cards with slight static offsets/rotations (<=2deg) for asymmetry, oversized geometric quotation mark, duotone `picsum.photos` avatars, `figure`/`blockquote`/`figcaption` with name + role.
- pricing: 3 tiers; middle `.card--featured` with thick red border, hard shadow, rectangular `.badge` "MOST POPULAR"; Anton plan name, huge price + period, `check` Material Symbol list, CTA opening confirmation `.modal`.
- faq: 5-6 items (`button.faq__trigger` + `div.faq__panel`, rotating `expand_more` icon).
- cta: Full-bleed `--primary` red block with cream text (>=4.5:1 verified in both themes) cut by a black diagonal wedge; Anton headline + email `.input-group` triggering button loading -> success + `.toast`.
- footer: Black bg with cream text in light mode (near-black `#0e0e0e` in dark mode); brand + tagline, 3 link columns (Product / Company / Resources), Material Symbol social icons, copyright/legal bar, red underline hover.

## DO / DONT
- do: Keep all radii strictly `0px` and shadows hard-offset (`0` blur); contain diagonals with `overflow: clip`; use `linear` mechanical easing; restrict dark-mode red text to large display/UI accents.
- dont: Never round corners or use soft blurred shadows; never load 'Alternate Gothic' or local fonts; never use cream/black/red color alone for success/error without Material icon + text; never let decorative shapes intercept pointer events.
