# THEME: The Barely-There UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: ultra-minimal, opacity-driven, data-focused, AI-native (2025-2026), Swiss/International Typographic Style; monochrome cognitive reduction, white-space architecture, zero decoration
- brand: single fictional AI-native product (e.g. AI analysis engine turning raw data into answers); concise, technical, confident English copy; no lorem ipsum, no emoji

## TOKENS
- light: `--primary:#000000`; `--secondary:#808080`; `--bg-primary:#FFFFFF` (explicit override of `#fefefe`); `--bg-secondary:#F5F5F5`; `--text-primary:rgba(0,0,0,1)` (headings); `--text-secondary:rgba(0,0,0,0.87)` (body); `--text-tertiary:rgba(0,0,0,0.70)`; `--text-muted:rgba(0,0,0,0.60)`; `--border-default:1px solid rgba(0,0,0,0.12)`; `#BDBDBD` disabled borders/dividers; `#808080` placeholders; includes `--text-success`, `--text-error`, `--border-success`, `--border-error`
- dark: `--primary:#FFFFFF`; `--bg-primary:#000000`; `--bg-secondary:#0A0A0A`; `--text-primary:rgba(255,255,255,1)`; `--text-secondary:rgba(255,255,255,0.87)`; `--text-tertiary:rgba(255,255,255,0.70)`; `--text-muted:rgba(255,255,255,0.60)`; `--border-default:1px solid rgba(255,255,255,0.14)`; `#424242` disabled borders/dividers
- shape: `--radius-sm:0`; `--radius-md:0`; `--radius-lg:0`; `--shadow-sm:none`; `--shadow-md:none`; global `border:none` except 1px `--border-default` structural hairlines; `--container-max:1200px`; `--spacing-section:4rem`; `--spacing-gap:3rem`; `--z-dropdown:10` (sticky header max, nothing exceeds), `--z-modal:100`, `--z-toast:200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:ease`; all state, theme, and chart transitions use `300ms ease`, opacity-driven

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', system-ui, sans-serif`; Google Fonts `Inter` weights `100, 200, 300` only (never heavier); `-webkit-font-smoothing:antialiased`
- scale: global `letter-spacing:-0.02em`; body `weight:300`, `line-height:1.6`; display `h1` `weight:100`, `clamp(2.75rem, 7vw, 5.5rem)`, `line-height:1.05-1.15`; headings `weight:100-200`; opacity hierarchy only (`1.0 / 0.87 / 0.70 / 0.60`)
- icons: Google Material Symbols Outlined (`FILL 0, wght 300, GRAD 0, opsz 24`), functional only (`dark_mode`, `light_mode`, `expand_more`, `check`, `check_circle`, `error`, `warning`/`delete`, `progress_activity`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` inverts via tokens (`--primary` fill, `--bg-primary` text); `.btn--secondary` transparent with `--border-default` hairline and `--text-secondary`; `.btn--danger` max-contrast solid fill plus `warning`/`delete` icon and label (never hue alone); `:focus-visible` uses `outline:1px solid var(--text-primary); outline-offset:3px` (no `box-shadow`); active `scale(0.97)`; radius `0`
- card: transparent or `--bg-secondary`, `--border-default` hairline, radius `0`, no shadow; hover raises border opacity (`0.12->0.25`) + `translateY(-2px)` (`300ms`); `:focus-within` full border opacity; loading uses opacity pulse (`0.3<->0.6`), never gradients; `.card--featured` uses solid `--primary` fill + `--bg-primary` text
- other: custom CSS in `style.css` + exclusive BEM (if Tailwind used, only `@layer`/`@apply` inside BEM, zero HTML utility classes); Flexbox `align-items:center` default (document `stretch` exception for equal-height card grids in CSS comment); `.container` `padding-inline:clamp(1.5rem, 5vw, 4rem)`; inputs use transparent bg, hairline border, radius `0`, `--text-muted` placeholder, `1px` `--text-primary` focus outline; FAQ uses `grid-rows:0fr->1fr` or `max-height` (`300ms`) + `expand_more` `180deg`; hero data chart built solely from `div`s + Flexbox (e.g. 24 proportional bars, hairline baseline, `--text-muted` min/max labels, `scaleY(0->1)` bottom-origin staggered `300ms`, `role="img"` + `aria-label` + paired weight-100 text readouts)

## SECTIONS
- header: sticky (`--z-dropdown`), solid `--bg-primary` + bottom hairline; weight-200 100% wordmark; anchor links (`Features`, `How It Works`, `Pricing`, `FAQ`) `--text-secondary` -> 100% hover (hidden `<768px`); `.theme-toggle` (`dark_mode`/`light_mode`); `scroll-padding-top`
- hero: 60% kicker; `h1` weight-100 `clamp(2.75rem, 7vw, 5.5rem)` at 100%; 87% subcopy (~34rem max-width); primary + ghost CTAs; pure-div Flexbox bar chart + 2-3 weight-100 metric readouts with 60% captions; staggered opacity fade-in (`0->1, 300ms`)
- features: 60% kicker + 100% `h2`; 3 `.card`s (row `>=768px`, col mobile), each with 1 Material Symbol, weight-200 100% title, 70% description
- how_it_works: 3 steps in flex row -> col mobile, connected by hairline rule; oversized `01 / 02 / 03` numerals (weight 100, 60%), 100% titles, 70% descriptions
- testimonials: 3 typography-only quotes (87% weight-300 quote, 70% name, 60% role/company) separated by hairlines; no avatars or star ratings
- pricing: monthly/annual segmented toggle (`aria-pressed`, `300ms` opacity crossfade, `aria-live="polite"`); 3 `.card` tiers (70% name, large weight-100 100% price, 70% feature list with small `check` glyphs, 60% annual savings note); middle `.card--featured` inverted (`--primary` bg, `--bg-primary` text) + `.btn--primary`, others `.btn--secondary`
- faq: 5-6 product questions via `h3 > button.faq__trigger` + `div.faq__panel[role="region"]`
- cta: centered 100% `h2`, 87% copy, `.input-group` email form + `.btn--primary` submit running Loading -> Success cycle with `aria-live`
- footer: top hairline; `Product`, `Company`, `Resources` groups (60% titles, 70%->100% links); bottom row with 60% copyright + "Back to top" anchor (`href="#"` only for unspecified external links)

## DO / DONT
- do: enforce opacity-only text hierarchy (`1/0.87/0.70/0.60`); verify 60% text passes WCAG AA in both modes; keep pure `#FFFFFF` light canvas and `#000000` dark canvas; pair pure-div chart with text readouts; use BEM exclusively
- dont: zero hue/accent colors; zero font weights >300; zero `border-radius`; zero `box-shadow`; zero gradients; zero inline SVGs, local icon files, canvas/chart libs, raster images, photos, avatars, star ratings, emojis, or modals; no `z-index` exceeding sticky header (`--z-dropdown:10`)
