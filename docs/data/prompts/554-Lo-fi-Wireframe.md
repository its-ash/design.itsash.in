# THEME: Lo-fi Wireframe
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2015-present wireframe aesthetic; grey boxes, placeholder lines, X'd-out images, Balsamiq sketch strokes, deliberately unfinished honesty; neutral, structural, playful; wireframe look is the finished product
- brand: "Sketchframe" rapid lo-fi wireframing tool; self-aware honest wireframe English copy (e.g. "A headline goes here - make it count"); zero lorem ipsum

## TOKENS
- light: `--color-bg: #fafafa`; `--color-surface: #fefefe` (overrides source `#ffffff`); `--color-surface-strong: #f0f0f0`; `--color-surface-hover: #e6e6e6`; `--color-surface-active: #dedede`; `--color-border: #9a9a9a`; `--color-text: #333333`; `--color-text-muted: #7a7a7a`; `--color-primary: #6b6b6b`; `--color-accent: #ff5a36`; `--color-placeholder: #cfcfcf`; `--text-success: #2e7d32`; `--text-error: #c62828`; canonical aliases `--primary: var(--color-primary)`, `--secondary: var(--color-surface-strong)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--border-default: var(--color-border)`, `--border-success: var(--text-success)`, `--border-error: var(--text-error)`
- dark: `.dark` + `:root:not(.light):not(.dark)` `@media (prefers-color-scheme: dark)` (`localStorage` key `lofi-theme`); `--color-bg: #1b1b1b`; `--color-surface: #232323`; `--color-surface-strong: #2e2e2e`; `--color-surface-hover: #3a3a3a`; `--color-surface-active: #444444`; `--color-border: #6f6f6f`; `--color-text: #eaeaea`; `--color-text-muted: #a9a9a9`; `--color-primary: #9c9c9c`; `--color-accent: #ff6b4a`; `--color-placeholder: #4a4a4a`; `--text-success: #86d98f`; `--text-error: #ff8f85`
- shape: `--radius-sm: 2px`; `--radius-md: 3px`; `--radius-lg: 4px`; `--radius-pill: 999px`; `--shadow-sm: none`; `--shadow-md: none`; `--shadow-sketch: 3px 3px 0 var(--color-border)` (only permitted shadow: hard offset, zero blur); `--dashed-outline: 1.5px dashed var(--color-border)`; `--x-image-pattern: repeating-linear-gradient(45deg, var(--color-placeholder) 0 1px, transparent 1px 12px), repeating-linear-gradient(-45deg, var(--color-placeholder) 0 1px, transparent 1px 12px)`; `--space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px; --space-6: 24px; --space-8: 32px; --space-12: 48px; --space-16: 64px; --space-24: 96px`; `--spacing-gap: var(--space-4)`; `--z-dropdown: 100; --z-modal: 200; --z-toast: 300`; container `width: min(100% - 2 * var(--space-6), 1120px)`
- motion: `--ease-standard: ease`; `--transition-fast: 120ms var(--ease-standard)`; `--transition-normal: 200ms var(--ease-standard)`; `--sketch-jitter: rotate(-0.2deg)`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans` & `--font-display`: `'Balsamiq Sans', 'Helvetica Neue', Arial, sans-serif` (Google Fonts 400, 700, italic; overrides source Helvetica/Arial); `--font-mono`: `'Space Mono', 'Courier New', ui-monospace, monospace` (Google Fonts; section annotations like `[ 02 - FEATURES ]`, "IMG" tags, prices)
- scale: `--text-xs: 0.75rem`; `--text-sm: 0.875rem`; `--text-base: 1rem`; `--text-lg: 1.125rem`; `--text-xl: 1.375rem`; `--text-2xl: 1.75rem`; `--text-3xl: 2.25rem`; `--text-4xl: 3rem`; `--text-5xl: 4rem`; fluid sizing via `clamp()`
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `menu`, `check`, `error`, `star`); zero inline SVGs, zero `<img>` elements (all imagery is CSS `--x-image-pattern`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost`, `.btn-danger`; dashed border, `--color-surface-strong` bg, hover `--color-surface-hover`, `:focus-visible` `2px solid var(--color-accent)` (`2px` offset), active `scale(0.97)`; `.btn--primary` uses `--color-text` bg + `#ffffff` text in light and inverts under `.dark` (`color: var(--color-bg)`); `.is-loading` shows 16px `2px dashed var(--color-border)` rotating spinner; `.is-success`/`.is-error` switch dashed to solid `--border-success`/`--border-error` + `check`/`error` icon
- card: `.card` with `--color-surface`, `--dashed-outline`, `--radius-md`, alternating `nth-child` `--sketch-jitter` (+-0.2-0.3deg); `::before` flex-centered `--font-mono` "IMG" X-pattern block; hover `translateY(-2px)` + border-color emphasis; `:focus-within` solidifies border; `.skeleton` shimmer keyframes on hero image (~600ms JS removal); `.empty-state` dashed frame
- other: BEM naming throughout; `.input-group` (dashed-to-solid `--color-accent` focus, valid `--border-success` + `check`, invalid `--border-error` + `error`); `.placeholder-line` (`--color-placeholder`, pill radius, width modifiers, `aria-hidden="true"`); `.faq__item`/`.faq__question` (`grid-template-rows: 0fr -> 1fr` with `--transition-normal`); `.img-frame`; `.badge`

## SECTIONS
- header: sticky `.nav`; logo (small X'd sketch box + "Sketchframe" wordmark), anchor links (Features, How It Works, Pricing, FAQ), Material theme toggle (`dark_mode`/`light_mode`), `.btn--primary` ("Start sketching"); <768px `menu` hamburger toggles dashed dropdown at `--z-dropdown`, closes on `Esc`/link click
- hero: mono badge ("WORK IN PROGRESS - SHIP ANYWAY"), honest `<h1>`, subheadline, `.btn--primary` "Start sketching" + `.btn--ghost` "See how it works", large `.img-frame` (`--x-image-pattern` over `--color-surface-strong`, dashed border, corner mono label "IMG - hero illustration 1200x600", `role="img"`, starts `.skeleton`), 2-3 decorative `aria-hidden` `.placeholder-line` bars
- features: mono annotation `[ 02 - FEATURES ]`; 3 `.card`s (drag-and-drop blocks, honest feedback loops, ship-the-sketch exports) with Material icons, `<h3>`, description
- how_it_works: 3 steps with `--font-mono` numbered sketch badges (`01`/`02`/`03`), Material icons, titles, descriptions; connected by dashed CSS line (horizontal desktop, hidden/vertical mobile)
- testimonials: 3 cards with circular X'd `.avatar` (`--x-image-pattern`, `border-radius: 50%`), quote, muted name + role, 5 Material `star` icons
- pricing: 3 tiers: Free (`$0`), Studio (`$12/mo`, highlighted "MOST POPULAR" `.badge`, `--shadow-sketch`, solid border), Team (`$29/mo`); mono prices, 4-5 `check` icon features, per-tier `.btn` CTA; stacks on mobile
- faq: 5-6 Sketchframe `.faq__item` accordion items (`<button class="faq__question">` + `<div role="region">`)
- cta: centered flex column, headline, email `.input-group` + `.btn--primary` submit (loading -> `.is-success` + `aria-live` confirmation), muted small print
- footer: brand block + tagline ("Made with honest placeholders"), 3 link columns (Product, Company, Resources), Material Symbol social links, copyright

## DO / DONT
- do: validate both light and dark modes for X-pattern and dashed-border visibility; use `--color-accent` for borders/focus/large text; put mono annotation labels on every section header; allow only hard-offset `--shadow-sketch`
- dont: use blur shadows, `<img>` tags, inline SVGs, lorem ipsum, or hardcoded hex outside `:root`/`.dark`
