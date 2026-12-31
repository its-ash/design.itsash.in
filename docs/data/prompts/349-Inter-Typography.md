# THEME: Inter Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Strictly typography-driven and monochrome; flat 2D aesthetic with solid backgrounds, minimal elevation, tight tracking (`-0.06em`), 90% leading, extreme weight contrast (100-900); all display text strictly left-aligned; **dark mode is the reference treatment** (white type on solid black), light mode is exact inverse.
- brand: Landing page promoting the **Inter typeface** ("the interface typeface"); fixed 9-section copy specified below; no extra sections.

## TOKENS
- light: Default on `:root` (`<meta name="color-scheme" content="light dark">`); `--primary: #fefefe` (adjusted from `#FFFFFF` per no-pure-white surface rule); `--secondary: #000000`; `--bg-primary: #fefefe`; `--bg-secondary: #f5f5f5`; `--text-primary: #000000`; `--text-secondary: #5f5f5f`; `--surface-inverted: #000000`; `--text-inverted: #fefefe`; `--border-default: #e4e4e4`; `--border-inverted: #3d3d3d`; `--text-success: #1a7f37`; `--text-error: #d1242f`; `--border-success: #1a7f37`; `--border-error: #d1242f`; `localStorage` key `inter-theme` (`light`/`dark`), live `prefers-color-scheme` listener when unset.
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` on `:root:not(.light)`; `--bg-primary: #000000`; `--bg-secondary: #111111`; `--text-primary: #ffffff`; `--text-secondary: #a3a3a3`; `--surface-inverted: #fefefe`; `--text-inverted: #000000`; `--border-default: #262626`; `--border-inverted: #cccccc`; `--text-success: #4cc38a`; `--text-error: #ff7a7a`; `--border-success: #4cc38a`; `--border-error: #ff7a7a`; `--shadow-sm: 0 1px 2px rgba(0,0,0,.6)`; `--shadow-md: 0 8px 24px rgba(0,0,0,.6)`.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,.08)`; `--shadow-md: 0 8px 24px rgba(0,0,0,.12)`; `--spacing-gap: 1.5rem`; `.container` (`width: min(100% - 3rem, 72rem); margin-inline: auto`).
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(.4, 0, .2, 1)`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100` (defined even though unused); `scroll-behavior: smooth` only inside `prefers-reduced-motion: no-preference`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (Google Fonts variable `Inter:ital,wght@0,100..900;1,100..900&display=swap`).
- scale: `--tracking-display: -0.06em`; `--leading-display: 0.9`; `--leading-body: 1.6`; Display (H1 `clamp(3.25rem, 9vw, 7.5rem)`, H2s, CTA): Inter 800-900, `var(--tracking-display)`, `var(--leading-display)`, strictly left-aligned; Body: Inter 400, `var(--leading-body)`, normal tracking; Eyebrows: `0.75rem`, weight 600, uppercase, `letter-spacing: 0.08em`, `--text-secondary`; `::selection { background: var(--surface-inverted); color: var(--text-inverted); }`.
- icons: Google Material Symbols Outlined (`opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200&display=block`); glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `arrow_forward`, `monitor`, `text_increase`, `translate`, `format_quote`, `check`, `expand_more`, `check_circle`, `error`.

## COMPONENT OVERRIDES
- btn: Clean custom CSS using `@layer` (reset, base, components, utilities; NO Tailwind/Bootstrap/build tools); `.btn--primary` (`--surface-inverted` bg, `--text-inverted` text), `.btn--secondary` (transparent, `1px --border-default`, `--text-primary` text); Inter 600, `--radius-md`; `:focus-visible` `outline: 2px solid var(--text-primary); outline-offset: 3px`; active `scale(0.97)`; `.is-loading` (`::before` border spinner); `.is-success` / `.is-error`.
- card: Flex column with `align-items: flex-start` (justified exception for left-aligned text), `--bg-primary` surface, `1px --border-default`, `--radius-lg`, `gap: var(--spacing-gap)`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border `--text-primary`.
- other: `.input-group` uses `type="email"` + `novalidate`, `check`/`error` icons; FAQ uses native `<details>`/`<summary>` (no JS needed, `expand_more` rotates 180deg via `[open]`, `1px --border-default` separators); theme toggle keeps both `dark_mode` and `light_mode` spans in DOM and swaps visibility via CSS; Flexbox only (no CSS grid; breakpoints `48em`/`64em`).

## SECTIONS
- header: Sticky; wordmark "Inter" (700, tight tracking); anchors (Features, How it works, Pricing, FAQ); theme toggle; mobile menu (`menu`/`close`, Esc/outside-click closes & returns focus). Sections alternate `--bg-primary` / `--bg-secondary` with `scroll-margin-top`.
- hero: Full-viewport solid `--bg-primary` (black in dark mode, `#fefefe` in light); 2D isolated strictly left-aligned text block centered as a block (~50% desktop width, 100% mobile); Eyebrow "INTER - THE INTERFACE TYPEFACE"; H1 "Designed for the screen." (Inter 900); subcopy on 28 styles, weights 100-900, 1 variable file; meta "SIL Open Font License · Latin, Cyrillic & Greek · Weights 100-900"; CTAs "Download Inter" (`arrow_forward`) + "Explore the family".
- features: "Everything a workhorse needs."; 3 `.card`s: `monitor` "Tuned for screens", `text_increase` "A weight for every voice", `translate` "Speaks your language" (2,000+ glyphs).
- how_it_works: "From download to production in three steps."; 3 columns with oversized numerals `01 / 02 / 03` in Inter 200 at display scale: "Pick your format", "Drop it in", "Ship it everywhere".
- testimonials: "Teams set it and forget it."; 3 quote cards with `format_quote`, quote, name (600), role (`--text-secondary`): Maya K. (Product Designer), Daniel R. (Design Systems Lead), Priya S. (Front-End Engineer).
- pricing: "Free for makers. Priced for teams."; 3 tiers: Personal ($0 / forever, "Download free"), Team ($49 / one-time, featured with `2px --text-primary` border + inverted badge "Most popular", "Get Team license"), Enterprise (Custom, "Talk to us"); `check` feature lists.
- faq: "Questions, answered."; 6 `<details>` items (OFL 1.1 free use, commercial use, download contents, variable fonts, languages, self-hosting).
- cta: `--bg-secondary` bordered panel; "Set it in Inter." + inbox updates subline; `.input-group` ("Email address", `you@company.com`) + "Get updates" (~800ms simulated loading -> `.is-success` `check_circle` + "You're in" / "Check your inbox to confirm.", or error "Please enter a valid email address.").
- footer: Wordmark "Inter" + tagline; 3 link groups: Product (Features, How it works, Pricing, FAQ), Resources (Specimen, GitHub, Changelog), Project (Contact, Privacy, License); "© 2025 The Inter Project - available under the SIL Open Font License." + "Back to top".

## DO / DONT
- do: Use Flexbox exclusively (never CSS grid); use native `<details>`/`<summary>` for FAQ; keep both theme toggle icons in DOM and swap via CSS.
- dont: No photos, illustrations, images, SVGs, videos, gradients, or textures anywhere; no modals, popups, or toasts; no inline scripts, inline styles, `element.style.*`, or CSS frameworks/CDNs beyond Google Fonts; no extra sections beyond the 9 specified.
