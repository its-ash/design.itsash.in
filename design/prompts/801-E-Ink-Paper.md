# THEME: E-Ink / Paper
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Matte, high-contrast monochrome, calm "slow tech" (2020s digital well-being); printed document on matte stock with hairline 1px rules, zero gradients/glow/decorative shadows; elevation via 1px borders and full inversion
- brand: Invent one coherent fictional English slow-tech reading product (e.g., distraction-free e-ink tablet or reading app); original copy, no lorem ipsum

## TOKENS
- light: Default; `--primary: #1A1A1A`; `--secondary: #4A4A4A`; `--bg-primary: #FDFBF7`; `--bg-secondary: #F5F5F5`; `--text-primary: #1A1A1A`; `--text-secondary: #4A4A4A`; `--accent: #FFFF00` (Highlighter Yellow); `--text-success: #1F6E43` (grading pen); `--text-error: #B3261E` (editing pen); `--border-default: #E0E0E0`; `--border-success: #1F6E43`; `--border-error: #B3261E`
- dark: Strict inversion (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, `.dark` overrides); `--bg-primary: #1A1A1A`; `--bg-secondary: #242424`; `--text-primary: #FDFBF7`; `--text-secondary: #B8B8B8`; `--primary: #FDFBF7`; `--secondary: #B8B8B8`; `--border-default: #3D3D3D`; lighten pen tokens for >=4.5:1 on `#1A1A1A` (success `~#8FD3A8`, error `~#F0A69B`); set `color-scheme`; `--accent` (`#FFFF00`) keeps black text
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px` (max 4px everywhere); `--shadow-sm: none`; `--shadow-md: 0 2px 0 var(--border-default)`; `--spacing-gap: 1.5rem` (0.25rem scale); `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--z-noise` for grain; `.container` max-width ~72rem
- motion: `--transition-fast: 0ms`; `--transition-normal: 0ms`; `--ease-standard: steps(1, end)`; keep `transition: var(--transition-normal)` on state changes (0ms instant e-ink snap); `scroll-behavior: auto` (instant jump); `@media (prefers-reduced-motion: reduce)` sets `animation: none !important` (stops `steps()` blinks)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Newsreader` -> `--font-base: "Newsreader", Georgia, serif` (body, headings); `IBM Plex Mono` -> `--font-mono: "IBM Plex Mono", monospace` (labels, buttons, nav, numbers, small print)
- scale: Body line-height 1.6-1.7; tight `clamp()` headings; uppercase mono labels with letter-spacing; prose measure ~65-75ch
- icons: Google Material Symbols Outlined (`material-symbols-outlined`); glyphs: `light_mode`, `dark_mode`, `menu`, `hourglass_empty`, `check_circle`, `error`, `add`, `remove`, `close`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--solid`, `.btn--outline`, `.btn--danger`; mono uppercase label, `1px solid var(--primary)`, transparent bg, `--text-primary`, `--radius-md`; hover: instant inversion (`background: var(--primary); color: var(--bg-primary)`); focus-visible: `2px solid var(--primary)` + 3px offset; `.is-loading`: `hourglass_empty` with `steps(2)` blink or static "Sending..."; `.btn--danger`: `1px solid var(--text-error)` + `--text-error` text, hover inverts to error bg + light text
- card: `.card`, `.card--featured`, `.card--skeleton`, `.card--empty`; `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`; interactive hover: instant `border-color: var(--primary)` + `translateY(-2px)`; focus-within: `border-color: var(--primary)`; `.card--skeleton`: `steps()` blink between two greys; `.card--featured`: inverted (`--primary` bg, `--bg-primary` text, `--primary` border) + yellow `<mark>` badge
- other: Clean custom CSS (`@layer reset, tokens, base, layout, components, utilities`), strict BEM (`.hl`/`<mark>`, no value-based names like `.text-yellow`); `.input-group` uses `align-items: stretch` exception, read-only uses dashed border; FAQ uses native `<details>`/`<summary>` (zero JS, zero height animation, `add` swaps to `remove` via `[open]` in CSS); `body::before` grain overlay (`fixed; inset: 0; pointer-events: none; z-index: var(--z-noise)`) using SVG `feTurbulence` data-URI `background-image` defined ONLY in `style.css` (opacity ~0.04 light, ~0.06 dark); non-hero images must use `filter: grayscale(1)`

## SECTIONS
- header: Sticky; wordmark, anchor nav (Features, How It Works, Pricing, FAQ), theme toggle, compact CTA; `1px solid var(--border-default)` bottom rule; collapses to `menu` below breakpoint
- hero: Purely typographic (no photos); mono eyebrow, large serif `h1` with yellow `<mark>` on key phrase, subcopy (65-75ch), `.btn--solid` + `.btn--outline`
- features: `h2` + 3 `.card`s with Material Symbol, serif title, left-aligned prose (`flex-start` exception)
- how_it_works: 3 numbered steps (`01 / 02 / 03` in mono) joined by 1px rules, vertical stack on mobile
- testimonials: Serif `<blockquote>` cards with large CSS `content` quote marks, mono attribution (name + role), <=1 yellow `<mark>` phrase per quote
- pricing: 3 tiers; middle tier `.card--featured` (inverted) with highlighted badge ("Most highlighted"); `.btn` per tier
- faq: 6+ native `<details>` items with `1px solid var(--border-default)` dividers
- cta: Large serif statement + `.input-group` email capture with instant loading/success/error `aria-live` flow
- footer: 1px `border-top`, secondary link columns, mono small print, copyright
- extra: Full-width `1px solid var(--border-default)` "page turn" divider and numbered mono eyebrow ("01 - Features") on every section

## DO / DONT
- do: Restrict `--accent` (`#FFFF00`) to `<mark>`/`.hl` behind `--text-primary` (hero phrase, featured badge, <=1 phrase per quote); restrict pen ink tokens to validation/feedback; retain `0ms` transition declarations
- dont: Never use `#ffffff`; never use gradients, glows, or decorative shadows; never exceed 4px radius; never use `--accent` as text/border on light bg; never put inline SVG in HTML; never use smooth animations, smooth scroll, or JS for FAQ
