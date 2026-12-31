# THEME: Stencil & Tablet
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Archival mid-century field manual / museum exhibit guide; ruled grid lines, mono index codes (`SEC. 01`), catalog-card panels, stencil-cut uppercase display headlines, six-color earth palette, subtle lift + hard-offset stamp shadows
- brand: "Stencil & Tablet Field Kit" (archival paper tablet + steel stencil set for designers, archivists, field researchers); confident mid-century catalog English voice (e.g., "Printed to last. Built to travel."); no lorem ipsum

## TOKENS
- light: `--bg-primary: #F4EFE0` (Paper; `#F0E8D0` alt panel only e.g. hero backdrop texture); `--bg-secondary: #E2DCC9` (Bone); `--text-primary: #3A2A18` (aged ink); `--text-secondary: #6E5C43`; `--primary: #A06A3C` (Sienna); `--secondary: #2D7E73` (Teal); `--text-success: #1F5A50`; `--text-error: #A2305F`; `--border-default: #C7B99B`; `--border-success: #2D7E73`; `--border-error: #C73B7A`; raw palette accents (large type >=24px / >=19px bold, borders, fills, icons; all 6 earth colors must appear): `--ink: #0A0A0A`, `--bone: #E2DCC9`, `--paper: #F4EFE0`, `--sienna: #A06A3C`, `--rust: #A04820`, `--ochre: #C08820`, `--orange: #EE7A2E`, `--teal: #2D7E73`, `--magenta: #C73B7A`
- dark: "night archive" (`.dark` + `prefers-color-scheme: dark` fallback, `localStorage`): `--bg-primary: #17130D`; `--bg-secondary: #262016`; `--text-primary: #F4EFE0`; `--text-secondary: #B9AC8F`; `--primary: #C98F5C`; `--secondary: #4FB3A5`; `--text-success: #57BAA9`; `--text-error: #E57BA8`; `--border-default: #453927`; `--border-success: #4FB3A5`; `--border-error: #E57BA8`; `--sienna: #C98F5C`; `--rust: #C2603A`; `--ochre: #D2A63E`; `--orange: #F09552`; `--teal: #4FB3A5`; `--magenta: #E57BA8`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (print-sharp, no pill shapes); `--shadow-sm: 0 1px 2px rgba(58,42,24,0.12)`; `--shadow-md: 0 8px 20px rgba(58,42,24,0.16)`; `--shadow-stamp: 4px 4px 0 var(--ink)` (dark: `4px 4px 0 var(--rust)`, near-black sm/md shadows); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 200ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Bowlby One', sans-serif` (hero display); `--font-stencil: 'Anton', 'Allerta Stencil', sans-serif` (stencil-cut section headings; `'Allerta Stencil'` substitutes local `'Stencil'`); `--font-base: 'Archivo', sans-serif` (body); `--font-mono: 'Space Mono', monospace` (index codes/labels)
- scale: uppercase + `letter-spacing: 0.1em` on display headlines, eyebrows, buttons, labels only (never paragraphs); fluid `clamp()` scale
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined">`); `light_mode`, `dark_mode`, `menu`, `close`, `format_quote`, `check`, `expand_more`

## COMPONENT OVERRIDES
- btn: uppercase, `--radius-sm`; `.btn` Ink fill + Paper text; `.btn--outline`; `.btn--accent` Sienna or Orange fill + Ink text (large/bold only); `.btn--ghost`; `.btn--danger` magenta family (distinct in both themes); hover brightness/`--shadow-md` shift (200-250ms)
- card: `.card` `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`, mono index-code header; hover `translateY(-2px)` + `--shadow-md` (250ms); `align-items: stretch` allowed on card/tier rows for equal heights
- other: Tailwind Play CDN for layout utilities only (no color utilities) + BEM; ruled grid backgrounds via `repeating-linear-gradient` (1px `--border-default`, ~36px cells) in Hero & Final CTA; double-rule section dividers; mono index prefix on every section header (`SEC. 01`); reusable "Plan details" modal on pricing cards (opening fade+scale, ~400ms skeleton loading, success/error feedback, closing animation, `rgba(10,10,10,0.7)` backdrop, `--z-modal`)

## SECTIONS
- header: sticky, ruled bottom border; wordmark `STENCIL & TABLET` (`--font-stencil`), nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`aria-label="Toggle dark mode"`), mobile `menu` panel (`--z-dropdown`)
- hero: ruled-grid backdrop + CSS pseudo-element registration-mark corner accents; mono eyebrow `FIELD MANUAL - VOL. 01 / EST. 1958`; Bowlby One uppercase headline ("TOOLS FOR THE FIELD.") with `--shadow-stamp`; 1-sentence subcopy; `.btn` "Get the Field Kit" + `.btn--outline` "See How It Works" (full-width on mobile); mono index strip ("FIG. 01 - SIX EARTH COLORS / ARCHIVAL PAPER / BUILT TO TRAVEL")
- features: `SEC. 01 - FEATURES`; 3 `.card`s with mono index (`FIG. 01/02/03`), Material icon in accent chip (1 per card: Sienna, Teal, Orange), Anton heading, 2 sentences copy
- how_it_works: `SEC. 02`; 3 steps with large mono/orange numerals (`01 02 03`), icon, Anton heading, copy; desktop ruled connecting line, mobile stack
- testimonials: `SEC. 03`; 3 catalog-card quotes (`format_quote`), Archivo italic quote, name, `--text-secondary` role, mono registration tag (e.g., `REG. NO. 0117`)
- pricing: `SEC. 04`; 3 tiers ("Scout", "Surveyor", "Expedition"); middle tier featured (2px `--ochre` border + `"STANDARD ISSUE"` tag + `--shadow-md`); large Anton price, billing note, teal `check` list, CTA, "Plan details" modal trigger
- faq: `SEC. 05`; 5-6 field-manual accordion items (paper weight, stencil care, shipping, returns, institutional orders)
- cta: `SEC. 06`; inverted panel with ruled-grid texture (light: Ink bg + Bone text; dark: Bone bg + Ink text via tokens); stencil headline ("ISSUE YOURS TODAY."), supporting copy, `.input-group` email capture (teal border + `check` valid state)
- footer: double-rule top border; wordmark + mono tagline; 3 link groups (Kit, Support, Company); bottom copyright + mono credit ("Printed in the field."); no duplicate theme toggle

## DO / DONT
- do: surface all 6 earth palette colors on the page; restrict `letter-spacing: 0.1em` + uppercase to display/eyebrows/buttons/labels; use `#fefefe` only if near-white is required
- dont: never use `#ffffff`, pill radii, Tailwind color classes, inline SVGs, or uppercase paragraph copy
