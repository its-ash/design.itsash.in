# THEME: Heynds
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat, hairline-divided editorial minimalism; warm snow canvas (`#fffafa`) lit by a single vivid ember orange (`#f53900`) as the sole chromatic color, tiny crisp radii (`4px`/`8px`/`12px`), static radiating background lines, and Geist typography
- brand: invent fictional brand name, product, and English copy; never use "Heynds", its logo, trademarks, or product names

## TOKENS
- light: `--color-ember-orange: #f53900`; `--color-peach-wash: #ffe0d6`; `--color-snow-canvas: #fffafa`; `--color-ink-black: #040101`; `--color-fog-gray: #827e7e`; `--color-smoke-gray: #4d4b4b`; `--color-ash-border: #e5e5e5`; `--color-pebble-gray: #c0bcbc`; semantic `--primary: var(--color-ember-orange)`, `--bg-primary: var(--color-snow-canvas)`, `--bg-secondary: #fefefe` (never pure `#ffffff`), `--text-primary: var(--color-ink-black)`, `--text-secondary: var(--color-fog-gray)`, `--border-default: var(--color-ash-border)`, plus `--secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: invert canvas to dark surface with light text under `@media (prefers-color-scheme: dark)` and `.dark`; preserve `#f53900` legibility; shift `--color-peach-wash` to a deep tinted surface
- shape: strict non-mixed radii: `--radius-sm: 4px` (buttons, form controls), `--radius-md: 8px` (cards, video frame), `--radius-lg: 12px` (panels), `9999px` (badges, icon circles); single shadow layer only: `--shadow-sm: rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`, `--shadow-md: rgba(0, 0, 0, 0.05) 0px 1px 2px 0px`; spacing `8, 16, 24, 32, 40, 48, 64, 80, 112, 128, 240` (`--spacing-8` to `--spacing-240`), `--spacing-gap: 24px`, card padding `40px`, section gap `80-112px`, max-width `1200px`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 2000`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Geist', 'Inter', sans-serif` (Google Fonts Geist, Inter fallback; weights 400, 500, 600, 700)
- scale: `--text-caption: 12px` (lh `1.4`); `--text-body-sm: 14px` (lh `1.4`); `--text-body: 16px` (lh `1.4`); `--text-subheading: 20px` (lh `1.33`); `--text-heading-sm: 24px` (lh `1.25`); `--text-heading: 32px` (lh `1.25`); `--text-heading-lg: 40px` (lh `1.11`); `--text-display: 64px` (lh `1.0`); section accent headlines `40-48px` (500); hero/display headlines `40-80px` (600-700, lh `1.0-1.11`, centered)
- icons: Google Material Symbols/Icons only (sparkle, arrow, chevron, `16px` platform/Apple-style icon, social/status)

## COMPONENT OVERRIDES
- btn: Primary Filled (`--color-ember-orange` bg, `--color-snow-canvas` text, `4px` radius, `16px 24px` padding, optional right-arrow icon); Secondary Ghost (transparent, `1px` Ember Orange border, Ember text, `4px` radius, `16px 24px` padding, optional sparkle icon)
- card: Feature Cards (borderless on Snow Canvas, leading Ember icon inside `40px` `9999px`-radius Peach Wash circle, Ember Geist 500 `18px` title, Ink Black Geist 400 `16px` lh `1.4` description, 3-col grid `24px` gap)
- other: Pill Announcement Badge (`--color-peach-wash` bg, Ember text, Geist 500 `14px`, `9999px` radius, `8px 16px` padding, leading Ember sparkle icon); Avatar Social Proof Stack (4-5 overlapping `32px` circular avatars, centered, bold `14px` Ink Black line + `14px` Fog Gray subline); Availability Badge (`16px` Ink Black platform icon centered above `14px` Fog Gray "Available on:" label); Embedded Product Video (`16:9`, `8px` radius, `1px` Ash Border, `--shadow-sm`, bottom-right PiP presenter overlay); Section Headline with Accent Line (2 stacked centered `40-48px` Geist 500 lines: line 1 Ink Black, line 2 Ember with trailing sparkle icon, plus `16px` Ink Black subheadline); Static Radiating Line Pattern (thin pale-orange/peach-wash lines radiating from central point behind hero and FAQ, static)

## SECTIONS
- header: logo left; language selector + theme toggle + filled CTA right; `40px` vertical padding
- hero: static radiating line bg; centered stack: Pill Announcement Badge, two-tone `64px` Geist 600 display headline (line 1 Ember, line 2 Ink Black, lh `1.0`), `16px` Ink Black subhead (`max-width: 640px`), Primary + Ghost button pair, Avatar Social Proof Stack, Availability Badge, Embedded `16:9` Product Video with PiP presenter
- features: Section Headline with Accent Line ("The Interface" / "Instant AI" pattern) + 3-col borderless Feature Card grid
- how_it_works: 3 numbered steps (icon + title + description)
- testimonials: quote cards with quote, name, role
- pricing: 3 tiers, card per tier, highlighted middle tier
- faq: static radiating line bg; single-column accordion rows, `1px` Ash Border bottom hairlines, no bg fill change, chevron rotates `180deg` on open
- cta: centered headline + button
- footer: logo, secondary links, copyright

## DO / DONT
- do: restrict Ember Orange to primary CTA, outlined action borders, icon accents, and accent headline words; keep strict radius families (`4px` controls, `8px` cards/video, `12px` panels, `9999px` badges/icon circles); use `1px` Ash Border hairlines instead of heavy dividers; keep Peach Wash to small badges/icon circles; maintain `80-112px` section gaps and `24px` element gaps
- dont: no second chromatic color; no gradients (flat color + single `1px 2px` shadow layer only); no large drop shadows, glows, or 3D elevation; no Snow Canvas cards on Snow Canvas without borderless treatment or `1px` hairline; no Ember Orange on body paragraphs; no `0px` corners (min `4px`); no Ink Black for secondary text when Fog Gray applies
