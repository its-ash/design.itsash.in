# THEME: Vellum
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Quiet, intellectual, scholarly 2010s editorial; deep navy canvas, warm-yellow italic Cormorant display type, dusty teal used sparingly (borders, icons, max 1 accent per section), 1px hairlines, generous whitespace, faint gold/teal radial glows
- brand: "Vellum" (fictional scholarly reading & writing studio); quiet literary English voice (e.g., "A quieter place to read, write, and think."); no lorem ipsum

## TOKENS
- dark: single canonical palette (`:root` mirrored in `@media (prefers-color-scheme: dark)`): `--bg-primary: #1c2644` (deep navy); `--bg-secondary: #2a3870` (surface); `--bg-alt: #343f80` (elevated/hover/featured); `--primary: #E8D85C` (warm yellow: display, primary btn, links); `--primary-deep: #d4a830` (deep gold body >=6.5:1); `--secondary: #3a7878` (deep dusty teal: borders, rules, quiet chips); `--teal-muted: #7A9A90` (meta/icons >=1rem weight 500 only, 4.9:1); `--text-primary: #d4a830`; `--text-secondary: #7A9A90`; `--text-display: #E8D85C`; `--text-on-primary: #1c2644`; `--text-success: #8FD694`; `--text-error: #FF9B9B`; `--border-default: rgba(122, 154, 144, 0.35)`; `--border-strong: rgba(122, 154, 144, 0.6)`; `--border-success: #8FD694`; `--border-error: #E06C6C`; `--glow-gold: 0 0 48px rgba(232, 216, 92, 0.07)`; `--glow-teal: 0 0 48px rgba(122, 154, 144, 0.10)`
- light: none by design (dark-canvas-only exception; no light palette, no theme toggle, no `localStorage`)
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 0 2px 12px rgba(10, 16, 38, 0.35)`; `--shadow-md: 0 8px 32px rgba(10, 16, 38, 0.45)`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 8vw, 8rem)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(0.25, 0.46, 0.45, 0.94)`; global hover feedback `opacity: 0.8` at 200ms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Cormorant Garamond', serif` & `--font-base: 'Cormorant Garamond', serif` (400, 500, 600, upright & italic)
- scale: display italic weight 500-600 in `--text-display` (`h1` `clamp(2.75rem, 6vw, 4.5rem)`); body upright `>= 1.125rem`, `line-height: 1.7`, `letter-spacing: 0.02em`; eyebrows `0.875rem` uppercase `letter-spacing: 0.18em` `--teal-muted`
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined">`); `menu`, `close`, `auto_stories`, `edit_note`, `history_edu`, `check`, `expand_more`, `error`

## COMPONENT OVERRIDES
- btn: `.btn--primary` `--primary` bg + `--text-on-primary`; `.btn--secondary` transparent, `1px solid var(--secondary)`, gold text; `.btn--ghost`; `.btn--danger` distinct error-tinted on navy; hover `opacity: 0.8` (200ms) + subtle `--glow-gold`; focus `2px solid var(--primary)`, `3px` offset
- card: `.card` `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + `--border-strong`; `.skeleton` teal-tinted shimmer + `.card--empty` (`auto_stories` icon) defined in CSS
- other: hand-written CSS in `style.css` + BEM (Flexbox default, CSS Grid allowed only for card/tier columns); FAQ accordion (`.accordion__trigger` + `.accordion__panel`, `grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg); omit modals

## SECTIONS
- header: sticky `--bg-primary` + bottom hairline; italic "Vellum" wordmark; underline-on-hover links (Features, How It Works, Pricing, FAQ); primary CTA; mobile `menu`/`close` under 960px
- hero: eyebrow; italic gold `h1` `clamp(2.75rem, 6vw, 4.5rem)`; `--text-primary` subcopy; primary + secondary outlined CTAs; faint `--glow-gold` CSS radial gradient; optional oversized italic decorative glyph via `::before`
- features: 3->1 col grid; 3 `.card`s with `auto_stories`, `edit_note`, `history_edu` icons, `h3`, 1-paragraph copy
- how_it_works: 3 steps (`01`, `02`, `03`) as large italic teal numerals; desktop hairline connector rule; title + short copy; 3->1 col
- testimonials: 3 italic Cormorant display quotes; oversized `"` via CSS `::before`; `--teal-muted` small-caps attributions; 3->1 col
- pricing: 3 tiers: Reader (`$0`, secondary CTA), Scholar (`$12/mo`, featured: `--bg-alt` + `--glow-gold` + "Most chosen" badge, primary CTA), Institution (`$29/seat`); teal `check` lists
- faq: 5-6 authored questions in `.accordion` (offline reading, exports, privacy, cancellation, student discount)
- cta: centered italic gold headline, 1 supporting line, inline-flex newsletter form (-> column on mobile) with `.btn--error`/`.btn--loading`/`.btn--success` + `aria-live`
- footer: top hairline; italic wordmark + 1-line blurb; 3 link groups (Product, Company, Legal) with `align-items: flex-start`; copyright line

## DO / DONT
- do: mirror `:root` inside `@media (prefers-color-scheme: dark)`; keep `--teal-muted` text `>= 1rem` weight 500 or large/meta only; enforce `>= 4.5:1` contrast everywhere
- dont: never make display type teal (`#3a7878` is structural only); never use long-form copy in `--teal-muted`; never add a light mode toggle, modals, inline SVGs, or magic hex values outside `:root`
