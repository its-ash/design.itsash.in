# THEME: Grandmillennial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: "granny chic" / grandmacore (2019-present); chintz florals, ruffles, needlepoint, scalloped piecrust/doily edges, toile, warm traditional, ornate but cozy, nostalgic maximal comfort (House Beautiful reference)
- brand: one coherent fictional brand (e.g., heirloom tea blends, hand-embroidery kits, vintage-inspired home goods); warm nostalgic English voice ("grandma's parlor, minus the dust"); `href="#"` allowed only for footer/legal links with no destination; no lorem ipsum

## TOKENS
- light: default; `--primary: #b3435a` (rose chintz red); `--secondary: #4f7a5c` (sage green); `--bg-primary: #faf3e8` (warm cream); `--bg-secondary: #fffaf1` (card/surface; `#fefefe` only if near-white needed, never `#ffffff`); `--bg-tertiary: #f5e6d3` (strong surface / CTA band); `--text-primary: #3f2e22` (espresso brown); `--text-secondary: #6f5a45` (muted taupe); `--text-success: #4f7a5c`; `--text-error: #a83232` (brick red, distinct from `--primary`); `--border-default: #d8b892` (antique gold-tan); `--border-error: #a83232`; `--border-success: #4f7a5c`; `--on-primary: #fffaf1`; `--gold: #c8933f`; `--ditsy-dot-1: rgba(179,67,90,.18)`; `--ditsy-dot-2: rgba(79,122,92,.16)`; `--scallop-edge: radial-gradient(circle at 10px 0, transparent 9px, var(--bg-secondary) 9.5px) 0 0/20px 12px repeat-x`; `--ditsy-pattern: radial-gradient(var(--ditsy-dot-1) 1.4px, transparent 1.6px) 0 0/18px 18px, radial-gradient(var(--ditsy-dot-2) 1px, transparent 1.2px) 9px 9px/18px 18px`
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; `--primary: #d4627a`; `--secondary: #93b39c`; `--bg-primary: #2a211a`; `--bg-secondary: #342a20`; `--bg-tertiary: #403426`; `--text-primary: #f2e6d5`; `--text-secondary: #cdb69c`; `--text-success: #93b39c`; `--text-error: #e89191`; `--border-default: #7d664e`; `--border-error: #e89191`; `--border-success: #93b39c`; `--on-primary: #2a211a`; `--gold: #d9a959`; `--ditsy-dot-1: rgba(212,98,122,.22)`; `--ditsy-dot-2: rgba(147,179,156,.18)`; set `color-scheme` per theme; patterns re-resolve from variables
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 6px rgba(63,46,34,.12)`; `--shadow-md: 0 8px 18px rgba(63,46,34,.16)`; `--shadow-lg: 0 16px 34px rgba(63,46,34,.2)`; `--spacing-gap: 24px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Playfair Display', serif` (400/700 + italic); `--font-base: 'Libre Franklin', sans-serif` (300-700); Google Fonts `<link>` + `preconnect`
- scale: `--text-xs`..`--text-5xl` and `--space-1`..`--space-24`; fluid `clamp()` where helpful
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">`); glyphs: `local_florist`, `favorite`, `chair`, `emoji_food_beverage`, `content_cut`, `check`, `star`, `arrow_forward`, `menu`, `close`, `expand_more`, `light_mode`, `dark_mode`, `progress_activity`, `error`, `person`; no inline SVGs, local icon files, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--primary` bg, `--on-primary` text, >= 4.5:1 both themes), `.btn--secondary`, `.btn--ghost`, `.btn--danger`, `.btn--loading` (rotating `progress_activity` or border spinner), `.btn--success`, `.btn--error`; pill radius, 2px border; hover `translateY(-1px)` + `--shadow-md`; focus `outline: 2px solid var(--secondary); outline-offset: 2px`; active `scale(0.97)`
- card: `.card` with `background: var(--ditsy-pattern), var(--bg-secondary)`, 2px `--border-default` border, `--radius-lg`, `--shadow-md`, scalloped bottom edge via `::after` using `--scallop-edge`; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` border shifts to `--primary` or `--gold`; `.card--featured`, `.card--skeleton`, `.card--empty`; `.badge` gold pill (`--gold` bg, dark text, `--radius-pill`, bold small text)
- other: clean hand-written custom CSS (no Tailwind/frameworks), strict BEM (`block__element--modifier`); top of `style.css` comment: `/* Reference specification: references/00-flagship-implementation-specs/grandmillennial.md */`; `.input-group` focus border `--primary` + 3px primary ring (~20% alpha re-derived from tokens); ruffled section dividers (layered offset scallop gradients between major sections); needlepoint 2px dashed/repeating-gradient stitch dividers

## SECTIONS
- header: sticky `.nav` (`--bg-secondary`, 3px `--border-default` bottom border, `::after` `--scallop-edge`), `--font-display` wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` toggle, primary CTA to `#pricing`; mobile `<768px` collapses behind `menu` button (`--z-dropdown`, `Esc` close); `scroll-margin-top` on sections
- hero: `.badge` eyebrow, display headline, subcopy, 2 CTAs, CSS-only chintz/toile-style decorative vignette (layered gradients, no image files)
- features: 3 `.card`s
- how_it_works: 3 steps connected by needlepoint 2px dashed/repeating-gradient stitch line
- testimonials: 3 quote `.card`s; star ratings include visually hidden "Rated 5 out of 5" text
- pricing: 3 tiers; middle `.card--featured` with gold `.badge`, stronger shadow, distinct in both themes
- faq: 4-6 custom accessible accordions (`.faq-item__trigger`, `aria-expanded`, rotating `expand_more` 180deg, `role="region"` panel with smooth CSS height transition)
- cta: `--bg-tertiary` band with newsletter `.input-group` form (`script.js` email validation, loading -> check/"You're on the list" via `aria-live`, no `alert()`)
- footer: secondary link groups + copyright

## DO / DONT
- do: include exact top-of-CSS reference comment; keep `--scallop-edge` and `--ditsy-pattern` variable-driven so dark mode re-resolves patterns; validate AA contrast, dark patterns, keyboard, reduced-motion, 320px overflow, and theme persistence before delivery
- dont: use image files, inline SVGs, emoji icons, Tailwind/frameworks, pure `#ffffff`, or hardcoded light hex values inside pattern gradients
