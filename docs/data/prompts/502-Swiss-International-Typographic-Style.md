# THEME: Swiss / International Typographic Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s-1960s Basel & Zurich schools (Josef Müller-Brockmann, Armin Hofmann); mathematical 12-column grid, 8px baseline rhythm, rigorous alignment; flush-left ragged-right text everywhere; objective neutral tone (short declarative sentences, no hyperbole, no exclamation marks); hierarchy via size and weight only; generous whitespace; grayscale photography over illustration; Müller-Brockmann concert poster discipline; red accent used sparingly
- brand: invent 1 coherent neutral product concept (e.g. grid layout tool "GRID"); concise objective English copy; no lorem ipsum

## TOKENS
- light: `:root` (`#ffffff` explicit Swiss exception for `--bg-primary` only; all other near-white surfaces use `#fefefe`); `--bg-primary: #ffffff`; `--bg-secondary: #f2f2f2`; `--primary: #e2001a`; `--primary-contrast: #ffffff`; `--secondary: #000000`; `--text-primary: #111111`; `--text-secondary: #555555`; `--text-success: #1a7f37`; `--text-error: #e2001a`; `--border-default: #111111`; `--border-success: #1a7f37`; `--border-error: #e2001a`; `--color-grid: #d9d9d9` (grid rules); rewire hardcoded `#ffffff` in `.btn--primary` and `.badge` to `var(--primary-contrast)`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)`; `--bg-primary: #111111`; `--bg-secondary: #1e1e1e`; `--text-primary: #fefefe`; `--text-secondary: #a6a6a6`; `--primary: #ff4d5e` (brightened for >=4.5:1 on dark); `--primary-contrast: #111111`; `--secondary: #fefefe`; `--border-default: #fefefe`; `--color-grid: #3a3a3a`; `--text-success: #4ade80`; `--text-error: #ff4d5e`; matching `--border-success`/`--border-error`; `rgba(0,0,0,0.5)`-based hover/overlay shadows
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--radius-pill: 0px` (sharp corners everywhere, rounding forbidden); `--shadow-none: none` (resting default); `--shadow-sm: 0 1px 2px rgba(17,17,17,0.08)` and `--shadow-md: 0 4px 16px rgba(17,17,17,0.14)` (hover/overlay only); `--spacing-gap: 16px`; retain `--space-1`..`--space-16`, `--baseline: 8px`, `--columns: 12`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; 2px solid borders
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400, 500, 700, 900) as grotesque stand-in for Helvetica/Akzidenz-Grotesk; `--font-sans` / `--font-display`: `'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif`
- scale: modular scale `--text-xs`..`--text-5xl` (ratio 1.333); hero `clamp()` around `--text-5xl`; `text-align: left` everywhere (justification forbidden); uppercase + tracking for small labels only; no italics, no decorative fonts
- icons: Google Material Symbols Outlined, monochrome `color: currentColor`, used sparingly (`progress`, `expand_more`, `check`, `error`, `close`, theme toggle)

## COMPONENT OVERRIDES
- btn: 700 weight, 2px solid border, 0px radius; `.btn--primary` (`var(--primary)` bg, `var(--primary-contrast)` text), `.btn--secondary`, `.btn--danger`; hover `translateY(-1px)` + `brightness(0.96)` or `--shadow-sm`; `:focus-visible` 2px solid `var(--primary)` offset 2px; active `scale(0.97)`; `.btn--loading` rotating `progress` icon
- card: `--bg-secondary`, 2px solid `var(--border-default)`, 0px radius, padding `var(--space-6)`; hover `--shadow-md` and/or `translateY(-2px)`; focus-within border highlights `var(--primary)`; `.card--skeleton` grayscale shimmer
- other: clean custom CSS in `style.css` organized via `@layer tokens, base, layout, components, utilities` (no framework); 12-col CSS Grid macro layout (`repeat(12, 1fr)`, `gap: var(--spacing-gap)`) + flexbox components; BEM exclusively; seeded grayscale `picsum.photos` photography (`.../seed/swiss1/800/600`) with `filter: grayscale(1) contrast(1.05)` + descriptive English `alt`; `.input` focus uses 2px `var(--primary)` outline offset 2px

## SECTIONS
- header: sticky, 2px bottom border (subtle backdrop blur permitted), wordmark, anchor links, theme toggle, CTA; inline collapsible mobile nav preferred over overlay modal
- hero: oversized flush-left `--text-5xl` `clamp()` headline, single red accent element, short objective subcopy, primary + secondary CTA, grayscale photograph
- features: 3 cards in 3-col grid (span 4 of 12 each), 1 Material Symbol per card
- how_it_works: 3 steps with oversized numerals `01 / 02 / 03` (red accent permitted)
- testimonials: 3 objective quotes with small muted attributions
- pricing: 3 tiers; middle tier visually featured via red border or badge
- faq: 5-6 item accordion (`<button class="faq__trigger">`, `expand_more` rotating `180deg`, `role="region"`)
- cta: large declarative statement + email `.input-group`
- footer: 2px top border, secondary link columns, small muted type, legal line

## DO / DONT
- do: enforce 12-col grid, 8px baseline rhythm, flush-left ragged-right type, and objective exclamation-free English copy; rewire `#ffffff` in `.btn--primary`/`.badge` to `var(--primary-contrast)`; use grayscale `picsum.photos` images
- dont: use rounded corners (`>0px`), gradients, illustrations, emoji art, italics, text justification, or resting drop shadows
