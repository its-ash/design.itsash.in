# THEME: GOV.UK Design System (GDS)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: GDS (2012-present); radically clear, task-focused, black on white, zero decoration, content & usability only; flat design: 0px border-radius everywhere, zero blurred shadows (hard 2px bottom offsets only), signature 3px yellow focus outline + black inset shadow
- brand: 1 plausible public-sector digital service; GOV.UK plain-English copy (short sentences, active voice, second person, zero jargon, zero marketing fluff); left-aligned content everywhere

## TOKENS
- light: `--color-bg: #ffffff` (explicit exception: GOV.UK canonically mandates `#ffffff`; `#fefefe` only if auxiliary near-white needed); `--color-surface: #f3f2f1`; `--color-surface-strong: #ebeae9`; `--color-border: #0b0c0c`; `--color-text: #0b0c0c`; `--color-text-muted: #505a5f`; `--color-primary: #00703c`; `--color-accent: #1d70b8`; `--color-focus: #ffdd00`; `--color-error: #d4351c`; link hover `#003078`; aliases: `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success: #00703c`, `--text-error: #d4351c`, `--border-default`, `--border-error`, `--border-success: #00703c`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` + `localStorage` + 1 minimal inline pre-paint `<script>` in `<head>`; `--color-bg: #0b0c0c`; `--color-surface: #1d1f21`; `--color-surface-strong: #2a2d30`; `--color-border: #f3f2f1`; `--color-text: #ffffff`; `--color-text-muted: #b1b4b6`; lightened `--color-accent` (e.g., `#7fb2e5`) for links/text; lightened `--color-error` (e.g., `#f15b4a`); `--color-primary: #00703c` (white label); `--color-focus: #ffdd00`; black header & footer separated from `#0b0c0c` page bg via 10px header bottom border & footer top border
- shape: `--radius-sm/md/lg/pill: 0px`; `--shadow-sm/md/lg: 0 2px 0 #002d18` (hard offset, no blur); GDS 5px spacing scale (`--space-1: 5px`, `--space-2: 10px`, `--space-3: 15px`, `--space-4: 20px`, `--space-6: 30px`, `--space-8: 40px`, `--space-12: 50px`, `--space-16: 60px`, `--space-24: 80px`, `--spacing-gap: var(--space-4)`); container max-width 1140px with 15px side gutters; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; `--focus-ring: 3px solid var(--color-focus)`; `--focus-shadow: 0 0 0 3px #0b0c0c`
- motion: `--transition-fast: 0.1s`, `--transition-normal: 0.2s`, `--ease-standard: ease-in-out`; keep durations `<= 0.2s`; instant toggle under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans: 'Inter', 'GDS Transport', 'Helvetica Neue', Arial, sans-serif` (Google Fonts Inter 400/700 as GDS Transport stand-in); `--font-display: var(--font-sans)`; `--font-mono: ui-monospace, monospace`
- scale: `--text-xs: 0.75rem` to `--text-5xl: 3.75rem`; body `--text-base: 1.1875rem` (19px), `line-height: 1.4`; bold (700) undecorated headings; links underlined by default (`#1d70b8`, hover `#003078`, lightened in dark)
- icons: Google Material Symbols (Outlined); used sparingly and functionally only (FAQ chevrons, form error/success, pricing check marks, theme toggle)

## COMPONENT OVERRIDES
- css_arch: hand-written custom CSS only (no Tailwind); BEM + base classes `.btn`, `.card`, `.input`, `.badge`, `.nav`
- btn: `#00703c` bg, white text, 2px transparent border, `0 2px 0 #002d18` hard shadow, 19px 400; hover `#005a30`; focus-visible inverts (`outline: 3px solid #ffdd00; box-shadow: 0 0 0 3px #0b0c0c; background: #ffdd00; color: #0b0c0c`); active removes shadow + `translateY(2px)`; `.btn--secondary` `#6f777b` grey + white text + darker grey hard offset; `.btn--danger` `#d4351c` + white text + darker red hard offset
- card: white bg, `5px solid var(--color-accent)` left border, `20px 30px` padding, 0 radius, no soft shadow; hover restrained flat feedback (left border -> `--color-primary` or bg -> `--color-surface`)
- other: `.input` (2px solid black border, 0 radius, 19px; invalid: `4px solid var(--border-error)` + bold red error prefixed by visually-hidden `"Error:"`); FAQ `<button>` triggers (`aria-expanded`/`aria-controls`) separated by 2px black borders, bold text, rotating Material chevron, instant under reduced motion

## SECTIONS
- header: black bar (`#0b0c0c`, white links, `border-bottom: 10px solid var(--color-accent)`), plain-text service wordmark, anchor nav links, theme toggle (`aria-pressed` + yellow/black focus)
- hero: GOV.UK phase banner: solid `"BETA"` tag (bold white on `#6f777b`) + `"This is a new service - your feedback will help us improve it."` + underlined feedback link; H1 `--text-4xl`/`--text-5xl` bold; lead `--text-xl` (`--text-secondary`); 1 `.btn--primary` + 1 secondary underlined link; zero decorative imagery/gradients/illustrations
- features: heading + 3 `.card`s (row->col); bold heading, plain-English copy, `<= 1` functional Material icon
- how_it_works: semantic `<ol>`, large bold step numerals (`--color-accent` or `--color-primary`), step title, short description; row->col
- testimonials: 3 GOV.UK inset-text quotes (`--color-surface` bg, 5px solid left border, slightly larger text, `--text-secondary` attribution); row->col
- pricing: 3 bordered panels (`2px solid --border-default`, 0 radius, no soft shadow, `align-items: stretch` equal height); middle tier featured (`5px` top border in `--color-primary` + `"Most popular"` `.badge` + `.btn--primary`, others `.btn--secondary`); name, large bold price, check-icon list
- faq: 5-6 realistic Q&As accordion (`<button>` triggers) + closing underlined link to contact route
- cta: full-width `--color-surface` band, heading, supporting sentence, email form (`Error:` prefix pattern, loading -> success/error `aria-live`)
- footer: black bg, white text, top border (separates in dark mode), grouped secondary links (yellow/black focus), copyright/licence-style line

## DO / DONT
- do: use `#ffffff` as light `--color-bg`; keep all radii `0px` and shadows hard `2px` bottom offsets; apply yellow/black focus-visible inversion on buttons, links, and triggers; left-align all content; include single minimal pre-paint `<script>` in `<head>`
- dont: add blurred drop shadows, rounded corners, decorative icons/gradients/illustrations, Tailwind CSS, or center-aligned prose
