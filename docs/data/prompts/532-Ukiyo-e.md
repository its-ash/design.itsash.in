# THEME: Ukiyo-e
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1603-1868 Edo-period Japan woodblock-print aesthetic; flat warm washi-cream fields bounded by 2.5px sumi-ink key-lines (`--keyline`), hard zero-blur offset shadows, `16x16px` vermillion hanko seal-stamp squares, Prussian/wave blue Mt Fuji & Great Wave CSS motifs, asymmetric balance, generous `ma` negative space, <=4% fixed paper-grain overlay, 1px diagonal "misregistration" shift on card hover
- brand: fictional "Floating World Press", an online woodblock-print atelier offering courses and limited-edition prints; polished original English copy; no lorem ipsum

## TOKENS
- light: `--color-bg:#eee3c8`; `--color-surface:#f6ecd2`; `--color-surface-strong:#e6d7ac`; `--color-border:#1c1a15`; `--color-text:#1c1a15`; `--color-text-muted:#4a4736`; `--color-primary:#1d4e89` (Prussian blue); `--color-accent:#b23a2e` (vermillion); `--color-wave:#2f6f8f`; `--color-success:#3e6b4f`; `--color-error:#b23a2e`; system aliases `--primary:var(--color-primary)`, `--secondary:var(--color-accent)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--text-success:var(--color-success)`, `--text-error:var(--color-error)`, `--border-default:var(--color-border)`, `--border-success:var(--color-success)`, `--border-error:var(--color-error)`; never pure white (`#fefefe` only if unavoidable)
- dark: `.dark` and `@media (prefers-color-scheme:dark) { :root:not(.light) { ... } }` "night print" palette: `--color-bg:#14181d` (deep sumi-ink indigo); `--color-surface:#1c222a`; `--color-surface-strong:#262e38`; `--color-border:#e8ddc2` (inverted cream key-line); `--color-text:#eee3c8`; `--color-text-muted:#b3a88e`; `--color-primary:#4a7fb5` (lifted Prussian blue); `--color-accent:#d95c4a` (lifted vermillion); `--color-wave:#5f9cba`; `--color-success:#7fae8a`; `--color-error:#d95c4a`; `--shadow-sm:2px 2px 0 rgba(0,0,0,0.45)`; `--shadow-md:4px 4px 0 rgba(0,0,0,0.5)`; `--shadow-lg:6px 6px 0 rgba(0,0,0,0.55)`
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:2px`; `--radius-pill:999px`; `--shadow-sm:2px 2px 0 rgba(28,26,21,0.15)`; `--shadow-md:4px 4px 0 rgba(28,26,21,0.18)`; `--shadow-lg:6px 6px 0 rgba(28,26,21,0.22)`; `--spacing-gap:16px`; `--keyline:2.5px solid var(--color-border)`; `--seal-stamp:var(--color-accent)`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--ease-standard:cubic-bezier(0.2,0,0,1)`; `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:250ms var(--ease-standard)`; `prefers-reduced-motion` disables transforms, shimmer, spinner rotation, and accordion/toast motion

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`); `--font-base:'Zen Old Mincho','Noto Serif JP',Georgia,serif` (Zen Old Mincho 400-900, Noto Serif JP 400/700); `--font-display:'Zen Old Mincho','Shippori Mincho',serif` (Shippori Mincho 500/800, heavy weights for display headings)
- scale: fluid `clamp()` between `--text-*` steps; pure hand-authored CSS in `@layer` order `tokens` -> `base` -> `layout` -> `components` -> `sections` -> `utilities` (no Tailwind)
- icons: Google Material Symbols Rounded only (`dark_mode`/`light_mode`, `menu`, `close`, `brush`, `landscape`, `print`, `format_quote`, `check_circle`, `error`, `expand_more`)

## COMPONENT OVERRIDES
- btn: flat `--color-surface`, `border:var(--keyline)`, `box-shadow:var(--shadow-sm)`; hover `translate(-1px,-1px)` + `--shadow-md` (print lift); active `translate(1px,1px)` + `box-shadow:none` (pressed into paper); `.btn--loading` rotating vermillion seal-square spinner + "Working..."; `.btn--primary` Prussian blue + `#f6ecd2` cream text; `.btn--accent` vermillion + cream text; `.btn--ghost` transparent + keyline on hover; `.btn--danger` error fill
- card: flat `--color-surface`, `border:var(--keyline)`, `--shadow-md`, `--radius-md`, `16x16px` vermillion seal-stamp `.card::before` top-right; hover `--shadow-lg`, `translateY(-2px)`, + 1px diagonal inner-fill pseudo-element "misregistration" shift; focus-within border `--color-primary`; `.card--skeleton` shimmer; `.empty-state` centered Material icon + guidance text
- other: `.input` `--color-surface-strong`, `border:var(--keyline)`; mobile nav uses `role="dialog"` `aria-modal="true"` overlay (`--z-modal`) with `close` button, focus trap, scroll lock, `Esc`/backdrop close; `.toast` bottom `--z-toast` auto-dismiss ~4s

## SECTIONS
- header: sticky `.nav` with wordmark + `.nav::after` vermillion seal square, anchor links, theme toggle, primary CTA, mobile `menu` (<768px); global `body::after` fixed paper-grain overlay (repeating gradients <=4% opacity, `pointer-events:none`); CSS-only repeating radial-gradient scallop wave dividers (`--color-wave`/`--color-primary` on `--color-bg`) between major sections
- hero: asymmetric 60/40 flex (stacks mobile); left `.badge` ("Edo-period craft, modern studio"), `--text-5xl` `clamp()` headline, muted subcopy, `.btn--primary` "Browse the Collection" + `.btn--ghost` "Watch the Process", asymmetric 3-figure stat row, generous `ma` space; right `aria-hidden="true"` CSS-only Mt Fuji silhouette (Prussian blue `clip-path` polygon + cream snow cap) over layered Great Wave scallops
- features: 3 `.card`s (`brush`, `landscape`, `print`); middle card desktop vertical `translateY` stagger for asymmetry
- how_it_works: 3 steps (flex row -> column) connected by CSS wave/dashed line; vermillion seal-stamp square holding decorative kanji `一`/`二`/`三` (`aria-hidden="true"`) + visually-hidden "Step 1/2/3"
- testimonials: 3 `.card`s (`format_quote`), one offset asymmetrically; `script.js` shows ~900ms `.card--skeleton` shimmer on load then fades in real content (skipped under reduced motion)
- pricing: 3 tiers; middle "Studio" tier featured with vermillion seal badge "Most Popular", `--shadow-lg`, slight scale/offset, `.btn--primary` (flankers `.btn--ghost`), `check_circle` features, short footnote below row
- faq: 5-6 `<button>` (`aria-expanded`/`aria-controls`) accordion items with `expand_more` 180deg rotation + CSS `grid-template-rows:0fr->1fr`
- cta: full-width band with CSS wave-motif bg, display headline, email capture -> `.btn--loading` -> `.btn--success` + toast "You're on the list" or inline error
- footer: brand block (wordmark + seal square), 3 secondary link columns (Atelier/About, Process, Shipping & Care, Contact, Privacy, Terms), copyright, back-to-top link

## DO / DONT
- do: use strict BEM naming and `@layer` CSS architecture; ensure JS sets `.dark`/`.light` so `:not(.light)` media query never conflicts
- dont: use soft blurs, glassmorphism, color-to-color gradients, SVG assets/raw inline SVGs/emoji icons, Tailwind, or inline `<script>` tags
