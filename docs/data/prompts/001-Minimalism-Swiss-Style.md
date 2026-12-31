# THEME: Minimalism & Swiss Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s International Typographic Style; clean, geometric, functional, grid-based, generous white space, high contrast, flat (no shadows, gradients, or ornament)
- brand: 1 coherent fictional product with consistent name/terminology; English copy; short, declarative, confident, functional voice; zero marketing fluff

## TOKENS
- light: `--primary:#000000` (buttons, inverted bands, rules); `--secondary:#B38B6D` (taupe accent, borders, large display numerals, black-text-only bg); `--bg-primary:#F5F1E8` (warm beige page bg, never `#ffffff`); `--bg-secondary:#fefefe`; `--text-primary:#000000`; `--text-secondary:#595959` (`#808080` only for display >=24px or decorative labels); `--text-success:#1F6E43`; `--text-error:#A93226`; `--border-default:#000000`; `--border-subtle:rgba(0,0,0,0.12)`; `--border-success:#1F6E43`; `--border-error:#A93226`; `color-scheme:light`; inverted surfaces use `background:var(--primary); color:var(--bg-primary)` (muted copy >=0.75 opacity, >=4.5:1)
- dark: `@media (prefers-color-scheme: dark)` on `:root:not(.light)` and `:root.dark`: `--primary:#F5F1E8`; `--bg-primary:#0A0A0A`; `--bg-secondary:#1A1A18`; `--text-primary:#F5F1E8`; `--text-secondary:#B8B3A8`; `--text-success:#6EE7A0`; `--text-error:#F87171`; `--border-default:#F5F1E8`; `--border-subtle:rgba(245,241,232,0.15)`; `--border-success:#6EE7A0`; `--border-error:#F87171`; `color-scheme:dark`
- shape: `--radius-sm:0; --radius-md:0; --radius-lg:0`; `--shadow-sm:none; --shadow-md:none` (if unavoidable, hard offset `4px 4px 0 0 var(--primary)`, zero blur); `--spacing-gap:2rem`; `--container-max:1200px`; `--z-header:50; --z-dropdown:100; --z-modal:200; --z-toast:300`; custom CSS `@layer (tokens, base, layout, components, utilities)` replacing Tailwind; macro CSS Grid (`.container` `padding-inline:clamp(1.25rem,5vw,2.5rem)`, multi-card `1fr` -> 3 cols at >=768px); section `padding-block:clamp(4rem,10vw,7.5rem)` + `1px solid var(--border-default)` separator rule
- motion: `--transition-fast:150ms; --transition-normal:200ms` (hover 200-250ms); `--ease-standard:cubic-bezier(0.2,0,0,1)`; optional IntersectionObserver section reveals (opacity + 12px translate), disabled under reduced motion

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter','Helvetica Neue',Helvetica,Arial,sans-serif`; Google Fonts Inter weights `400;500;700;800`, `preconnect`, `display=swap`
- scale: hero display `clamp(2.75rem,6vw,5rem)`, leading `1.05`, weight `800`, tracking `-0.03em`; H2 `clamp(2rem,4vw,3rem)`, weight `700`; eyebrow `0.8125rem`, uppercase, tracking `0.15em`, weight `500`; body `1rem-1.125rem`, leading `1.65`
- icons: Google Material Symbols Outlined subset via `icon_names`: `dark_mode`, `light_mode`, `menu`, `close`, `check`, `expand_more`, `error`, `format_quote`, `arrow_upward`, `arrow_forward`, `progress`

## COMPONENT OVERRIDES
- btn: `border-radius:0`, weight 500; `.btn--primary` bg `--primary`, color `--bg-primary`, hover shifts to `--secondary` with black text; `.btn--secondary` transparent, `1px solid var(--border-default)`, hover inverts to bg `--primary` + `--bg-primary`; `.btn--inverted` bg `--bg-primary`, text `--primary` (`:focus-visible` outline `--bg-primary`); `.btn--loading` rotating `progress` icon or CSS border spinner
- card: `bg:--bg-secondary`, `1px solid var(--border-default)`, `border-radius:0`, `padding:2rem`, no shadow; hover `translateY(-2px)` + `border-color:var(--secondary)` (flat); `.card--skeleton` opacity-pulse keyframe (no gradients)
- other: `.faq__question` + `.faq__answer` (`grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg); `.input-group` focus ring `2px var(--secondary)`, 800-1200ms simulated submit -> `.btn--success` (`check` + "Subscribed"); nav/footer links expand flat pseudo-element underline on hover

## SECTIONS
- header: sticky (`bg:--bg-primary`, bottom 1px border, `--z-header`), text wordmark, anchor links (Features, How It Works, Pricing, FAQ), 44x44 theme toggle (`dark_mode`/`light_mode`), compact CTA; mobile `menu` panel with Esc close & focus return; anchor targets set `scroll-margin-top`
- hero: eyebrow, display H1, 1-line subcopy, CTA row (`.btn--primary` + underlined text link), 3-stat row with hairline dividers; purely typographic + 1 geometric CSS accent (solid square or circle in `--primary`/`--secondary`), no raster images
- features: eyebrow + H2, 3-col grid of cards with 32px Material Symbol, H3, functional copy
- how_it_works: 3-col grid, oversized numerals `01 / 02 / 03` in `--secondary` display weight, H3, copy, hairline top rule per step
- testimonials: 3 quote cards, monochrome (no photos), typographic quote mark or `format_quote`, quote, attribution (`name - role`) above hairline
- pricing: 3-tier grid (tier name, large price numeral, `check` feature list, CTA); middle `.card--featured` inverted (`bg:--primary`, foreground `--bg-primary`, `.btn--inverted`, uppercase "Most popular" tag)
- faq: section header + 5-6 accordion items
- cta: full-bleed inverted band (`bg:--primary`, foreground `--bg-primary`), display headline, short support line, email capture form with `.btn--inverted`, 1-line privacy microcopy
- footer: brand block + 1-line desc, 3 link cols (Product, Company, Legal); bottom bar `© 2025 <Product>`, Privacy, Terms, "Back to top" (`arrow_upward`); text links only, no brand/social icons

## DO / DONT
- do: use CSS Grid for Swiss macro scaffolding & 1px section horizontal rules; pair `--primary` bg with `--bg-primary` text for auto-inversion; subset Material Symbols via `icon_names`; include `<meta name="color-scheme" content="light dark">`
- dont: never use `#FFFFFF` as page bg (only as typographic/border accent); never use gradients, soft shadows, or raster images; never put white text on `#B38B6D` or use `#B38B6D` for light-bg body copy; never use brand/social icons
