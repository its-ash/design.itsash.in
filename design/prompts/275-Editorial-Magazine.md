# THEME: Editorial / Magazine
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/minimal-organic`, Luxury & Editorial print heritage to web (The New York Times, Kinfolk, editorial portfolios); thin double-rule kickers, drop caps, oversized pull quotes, multi-column grids, large imagery with mono captions, reading-first rhythm, generous whitespace, restrained luxury finish
- brand: coherent fictional long-form digital magazine subscription; authentic English editorial voice (masthead, kickers, bylines, captions, pull quotes); seeded `https://picsum.photos/seed/<seed>/<w>/<h>` imagery w/ explicit `width`/`height`, descriptive `alt`, subtle CSS mood filter

## TOKENS
- light: `--color-bg: #faf7f2`; `--color-surface: #ffffff` (explicit exception retaining pure white surface); `--color-surface-strong: #f0ebe1`; `--color-border: #d8cfbe`; `--color-text: #211d17`; `--color-text-muted: #665c4a`; `--color-primary: #8a2a1e`; `--color-accent: #1e4f4a`; aliases: `--primary: var(--color-primary)`, `--secondary: var(--color-accent)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--text-success: #2f6b4f`, `--text-error: #b3261e`, `--border-default: var(--color-border)`, `--border-success: var(--text-success)`, `--border-error: var(--text-error)`
- dark: derived warm ink-and-paper theme via `.dark` and `@media (prefers-color-scheme: dark)` `:root:not(.light)`: `--color-bg: #16130e`, `--color-surface: #1f1a13`, `--color-surface-strong: #292217`, `--color-border: #463c2d`, `--color-text: #f2ede3`, `--color-text-muted: #b4a88f`, `--color-primary: #d06a4d` (lightened for text/borders; keep `#8a2a1e` for filled buttons w/ light text), `--color-accent: #7fb5ad`, `--text-success: #8fc7a6`, `--text-error: #e58877`; adjust shadow alpha for dark surfaces
- shape: `--radius-sm: 2px`, `--radius-md: 3px`, `--radius-lg: 4px`, `--radius-pill: 999px`; `--shadow-sm: 0 1px 3px rgba(33,29,23,0.08)`, `--shadow-md: 0 4px 14px rgba(33,29,23,0.10)`, `--shadow-lg: 0 12px 32px rgba(33,29,23,0.14)`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`, `--spacing-gap: var(--space-6)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; `--double-rule: linear-gradient(var(--color-border), var(--color-border)) top / 100% 1px no-repeat, linear-gradient(var(--color-border), var(--color-border)) bottom 3px / 100% 1px no-repeat`; container ~72rem, prose ~65ch
- motion: `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`, `--transition-fast: 150ms`, `--transition-normal: 300ms`; scroll-reveal progressive enhancement only (content fully visible without JS)

## TYPOGRAPHY & ICONS
- fonts: `--font-sans: 'Inter', 'Helvetica Neue', system-ui, sans-serif` (`--font-base`); `--font-display: 'Playfair Display', 'Georgia', serif` (400/700/900 + italic; `--dropcap-font`); `--font-mono: 'IBM Plex Mono', 'Courier New', ui-monospace, monospace` (Helvetica Neue / Courier New strictly fallbacks)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1.0625rem`, `--text-lg: 1.25rem`, `--text-xl: 1.5rem`, `--text-2xl: 2rem`, `--text-3xl: 2.75rem`, `--text-4xl: 3.75rem`, `--text-5xl: 5rem`; `clamp()` display scale
- icons: Google Material Symbols (Outlined); `dark_mode`, `light_mode`, `expand_more`, `check_circle`, `error`, `check`, `arrow_upward`, feature glyphs; render social links as mono uppercase text links (no brand glyphs)

## COMPONENT OVERRIDES
- btn: `.btn` outlined, inverts on hover, primary fill on active, `:focus-visible` `--color-primary` ring; `.btn--primary`, `.btn--loading`, `.btn--success`, `.btn--error`
- card: `.card` `--bg-secondary` (`--color-surface`) surface, `--radius-md`, `--shadow-sm`, `h3` carries `--double-rule`; `.card--featured` (`--color-surface-strong`, `--shadow-md`, `.badge` "Most Popular", `--color-primary` border emphasis); `.card--skeleton` shimmer & `.card--empty` defined
- other: `.nav` (`--double-rule` bg, mono uppercase, letter-spaced); `.input` (underline field, italic placeholder, primary underline on focus); `.badge` (accent pill, mono uppercase); `.faq__trigger` + `.faq__panel`; pure custom CSS (or Tailwind mapped strictly to tokens via `@layer`/`@apply`); no modal

## SECTIONS
- header: masthead w/ display-serif wordmark, mono issue number/date, `.nav` double-rule bracket w/ mono uppercase anchors, theme toggle, mobile "Menu" toggle (`<768px`, `--z-dropdown`); if sticky, surface bg + `--shadow-sm`
- hero: asymmetric spread (~55% text / ~45% image, stacks mobile); mono kicker ("Issue No. 12 - The Craft Issue"), Playfair `h1` (`clamp()` up to `--text-5xl`), lede w/ **drop cap** (`::first-letter`, `--dropcap-font`, float ~3.5em, `--color-primary`), mono byline row, `.btn--primary` + `.btn`, large `figure` w/ mono italic `figcaption`
- features: kicker + `h2` + standfirst; 3 `.card` grid (`repeat(3, 1fr)` -> 1 col mobile, equal height), Material icon or oversized serif numeral, `h3` w/ `--double-rule` underline, body copy, mono caption/link
- how_it_works: 3-col -> 1-col steps; oversized Playfair numerals (`01`/`02`/`03`) in `--color-primary`, mono step label, title, description, connected by thin `--color-border` rule
- testimonials: 2-3 pull quotes (`blockquote` w/ oversized serif open-quote via CSS `::before`, display serif italic `--text-lg`/`--text-xl`, mono uppercase attribution w/ em-dash separator, optional portrait w/ caption)
- pricing: Monthly/Annual billing toggle (`role="group"`, `aria-pressed`, `aria-live="polite"`); 3 tiers, middle `.card--featured` w/ `.badge` "Most Popular"; mono plan kicker, Playfair `--text-3xl` price, Material `check` list, `.btn--primary` on featured / `.btn` elsewhere, mono `--text-xs` fine print
- faq: kicker + `h2`; 4-6 items (optional 2-col desktop -> 1-col mobile), `expand_more` 180deg rotation
- cta: full-bleed `--color-surface-strong` band w/ `--double-rule` top divider; centered flex col, display-serif headline, email `.input-group` + `.btn--primary` submit w/ `aria-live`
- footer: wordmark repeat, 3-4 cols (About, Archive, Contact, Privacy, Terms, mono uppercase social text links) w/ `--double-rule` underlined mono headings, mono copyright, back-to-top anchor w/ `arrow_upward`

## DO / DONT
- do: retain `--color-surface: #ffffff` verbatim; apply `--double-rule` on nav, section dividers, and card `h3`s; keep `--space-16`/`--space-24` luxury rhythm
- dont: never use inline SVGs (including pull-quote marks or brand icons); never add a modal or use `alert()`; never use gaudy effects
