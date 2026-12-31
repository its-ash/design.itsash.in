# THEME: Utilitarian (Industrial Design & Military Signage)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: industrial design and military signage; essential, function-over-form, stark, typography-driven, information-dense; zero ornament (no gradients, no rounded corners, no shadows, no photos or illustrations)
- brand: terse industrial-signage English voice (imperative, technical, zero marketing fluff); text wordmark only; functional wayfinding section bars `SEC/01 // HERO`..`SEC/08`; no lorem ipsum

## TOKENS
- light: `:root` (sanctioned exception: Pure White `#FFFFFF` allowed as true-white signage surface): `--primary:#000000`; `--secondary:#666666`; `--bg-primary:#FFFFFF`; `--bg-secondary:#CCCCCC`; `--text-primary:#000000`; `--text-secondary:#666666`; `--text-success:#003366` (confirmation coded as info-blue); `--text-error:#CC0000`; `--border-default:#000000`; `--border-error:#CC0000`; `--border-success:#003366`; `--signal-yellow:#FFD700` (warning/attention/featured); `--signal-red:#CC0000` (alert/error/destructive); `--industrial-blue:#003366` (info/links/confirmation); `--dark-grey:#333333`; `--light-grey:#CCCCCC`; `--grid-line:#000000`
- dark: `.dark` + `@media (prefers-color-scheme: dark)`: `--bg-primary:#000000`; `--bg-secondary:#333333`; `--text-primary:#FFFFFF`; `--text-secondary:#CCCCCC`; `--primary:#FFFFFF`; `--border-default:#FFFFFF`; `--grid-line:#FFFFFF`; `--signal-yellow:#FFD700` unchanged; `--text-error:#FF5555` (lightened red for AA on black; solid `#CC0000` fills keep white text); `--text-success:#6699CC` (lightened info-blue for AA on black); `localStorage` key `theme`
- shape: `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px`; `--shadow-sm:none`; `--shadow-md:none`; `--spacing-gap:8px`; base padding unit `8px`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; 12-col CSS Grid macro-layout (`grid-template-columns:repeat(12,1fr); gap:1px`) with `--grid-line` container bg + `--bg-primary` cells exposing 1px hairline lines at all breakpoints (collapses e.g. `repeat(2,1fr)` or 1-col below 768px)
- motion: `--transition-fast:60ms`; `--transition-normal:100ms`; `--ease-standard:linear` (mechanical); NO animations except functional state changes <=100ms; skeleton uses stepped opacity blink (`steps()`, no gradient shimmer); `prefers-reduced-motion: reduce` sets transitions to 0ms and disables blink/spinner rotation (fallback to text status + `aria-busy`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'IBM Plex Mono', 'Courier New', monospace` (400/500/700); monospace everywhere, zero secondary or sans-serif fonts
- scale: base `14px`, `line-height:1.4`; H1 `32px-48px`; labels, headings, nav, buttons, CTAs `text-transform:uppercase`; body copy sentence case for 14px legibility
- icons: Google Material Symbols (Outlined) for functional state indicators only (`close`, `check`, `error`, `expand_more`, `dark_mode`/`light_mode`); monospace text glyphs (`+`, `-`, `->`, `[X]`) permitted as typography; zero inline SVGs, local files, or emoji

## COMPONENT OVERRIDES
- btn: uppercase, 1px solid border, `border-radius:0`, `padding:8px 16px`; `.btn--primary` solid `--primary` + inverted text; `.btn--secondary` transparent + 1px `--border-default`; `.btn--danger` solid `#CC0000` + white text (or red border + `#FF5555` in dark); `.btn--info`; `.btn--warning` `--signal-yellow` fill + black text; hover fill/text inversion (black<->white); focus-visible `2px solid var(--industrial-blue)` (lightened in dark), offset 2px; loading monochrome 1px-bordered rotating square spinner; success/error paired with "OK"/"ERROR" text
- card: grid cell or flex col, `--bg-primary`/`--bg-secondary`, 1px `--border-default`, `border-radius:0`, `box-shadow:none`, 8px padding; hover border 1px->2px, header-strip inversion, or `translateY(-2px)`; focus-within border shifts to info-blue / 2px; loading stepped `steps()` blink (never gradient shimmer)
- other: Tailwind CSS via `@layer`/`@apply` inside semantic BEM classes only (`.btn`, `.card`, `.input-group`, `.grid-12`, `.cell`, `.section-label`, `.faq__item`, `.pricing-card--featured`); `.input-group` uses `align-items:stretch`, focus 2px solid info-blue outline (no glow), valid `--border-success` + "OK"/`check`, invalid `--border-error` + text + icon; `.modal` solid `rgba(0,0,0,0.7)` backdrop, `--bg-primary` + 1px border, <=100ms opacity transition only

## SECTIONS
- header: sticky, 1px bottom border, text wordmark left, uppercase nav links (FEATURES / PROCESS / PRICING / FAQ) with hover inversion, signage toggle (`THEME: LIGHT`/`THEME: DARK` or Material Symbol) right; skip-link Safety Yellow bar + black text
- hero: `SEC/01 // HERO` inverted bar; left 7-8 cols: metadata strip (REF/date/version), uppercase H1 (32-48px), 1 sentence-case subline, `.btn--primary` + `.btn--secondary`; right 4-5 cols: dense "SYSTEM STATUS" panel (`STATUS: OPERATIONAL` in info-blue, `UPTIME: 99.99%`, `BUILD: V2.4.1`, `REGION: EU-WEST`)
- features: `SEC/02 // ...`; three 4-col `.card` cells (`F-01`..`F-03`), 1 functional Material Symbol, uppercase title, dense description, `READ MORE ->`
- how_it_works: `SEC/03 // ...`; three 4-col cells (`STEP 01`..`03`), uppercase title, sentence-case copy, separated by 1px grid lines
- testimonials: `SEC/04 // ...`; 3 record/log-style entries (1 or 2 per row -> 1 on mobile): sentence-case quote, uppercase metadata row (`NAME: / ROLE: / CO: / REF:`), 1px separators
- pricing: `SEC/05 // ...`; three 4-col `.card` cells: uppercase tier, large monospace price + `/MO`, `[+]`/`[-]` feature notation, CTA; middle tier featured with Safety Yellow header bar or 2px yellow border + `RECOMMENDED` text tag + `.btn--warning` (others `.btn--secondary`)
- faq: `SEC/06 // ...`; 5-6 full-width `.faq__item` rows with 1px dividers, `Q-01` index, uppercase `<button>` question, `+`/`-` glyph or `expand_more`
- cta: `SEC/07 // ...`; full-width inverted panel (black bg/white text in light, inverted in dark) + 4px solid `--signal-yellow` left border; uppercase headline, 1 sentence-case line, `.input-group` + `.btn--primary` state machine
- footer: `SEC/08 // ...`; grid cells: wordmark/colophon + 3-4 uppercase link columns (PRODUCT, COMPANY, RESOURCES, LEGAL, 4->2->1 collapse); bottom `--bg-secondary`/inverted strip with copyright + `SYSTEM STATUS: OPERATIONAL` (info-blue)

## DO / DONT
- do: enforce 12-col 1px-gap `--grid-line` macro layout; uppercase labels/headings/buttons and sentence-case 14px body; pair every signal color with text/icon/notation (`[+]`, `[-]`, `OK`, `ERROR`, `RECOMMENDED`); keep all transitions <=100ms linear
- dont: use any `border-radius`, `box-shadow`, gradient, gradient shimmer, photograph, illustration, sans-serif font, inline SVG, emoji, or decorative animation
