# THEME: GRID: A Conference on Structure
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s Swiss Modernism / International Typographic Style; visible 12-col grid, 1px hairline rules, oversized uppercase type, ink on warm paper, disciplined Swiss red accents, subtle neumorphic dual shadows, restrained gradients; light default (dark mandatory)
- brand: fictional design conference "GRID - a conference on structure"; invent realistic consistent English details (Swiss city venue, dates, speaker names, prices); zero lorem ipsum

## TOKENS
- light: `--primary:#111111` (ink: primary buttons, headings, rules); `--secondary:#555555` (graphite); `--accent:#E32219` (Swiss red fills/highlights/badges, paper/white text); `--accent-text:#C51E16` (AA body-size red text); `--bg-primary:#F7F7F5` (warm paper); `--bg-secondary:#FEFEFE` (raised cards, never `#ffffff`); `--text-primary:#111111`; `--text-secondary:#555555`; `--text-success:#1B7A3D`; `--text-error:#B3261E`; `--border-default:rgba(17,17,17,0.25)`; `--border-error:#B3261E`; `--border-success:#1B7A3D`; `--neu-highlight:rgba(255,255,255,0.85)`; `--neu-shade:rgba(17,17,17,0.12)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1050`; `--z-toast:1100`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` fallback (`.dark` wins), key `grid-theme`; `--primary:#F7F7F5` (inverted primary btn: paper fill, ink text); `--secondary:#B9B9B3`; `--accent:#E32219` (fills only, paper/white text); `--accent-text:#FF6A5E`; `--bg-primary:#111111`; `--bg-secondary:#1E1E1C`; `--text-primary:#F7F7F5`; `--text-secondary:#A6A6A0` (never `#555`); `--text-success:#5CB870`; `--text-error:#FF7A70`; `--border-default:rgba(247,247,245,0.22)`; `--neu-highlight:rgba(255,255,255,0.06)`; `--neu-shade:rgba(0,0,0,0.55)`
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px` (near-square Swiss corners); `--shadow-sm` and `--shadow-md` built from dual neumorphic shadows (`8px 8px 16px var(--neu-shade), -8px -8px 16px var(--neu-highlight)`); 1px hairline `--border-default`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; all animations, shimmers, transforms, and smooth scrolling disabled under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'` (400, 500, 700); `--font-display:'Archivo'` (700, 800, 900); Tailwind CSS CDN with inline config extending colors/fonts/shadows from `var(--...)` tokens + BEM component classes in `style.css`
- scale: uppercase eyebrows/labels tracking `0.15em`; oversized display tracking `-0.03em`; fluid hero `clamp(2.75rem, 8vw, 7rem)`
- icons: Google Material Symbols (Outlined) only; signature glyphs: `light_mode`, `dark_mode`, `progress`, `check_circle`, `format_quote`, `check`, `add`; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` (ink fill / inverted in dark), `.btn--accent` (red fill, white text in both), `.btn--secondary` (1px outlined ghost), `.btn--danger` (distinct red destructive); red hover darkens toward `#A8180F`; `.btn--loading` uses spinning `progress` icon
- card: neumorphic `--bg-secondary` + `--shadow-sm` + 1px `--border-default` hairline, grid-placed; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` shifts border to `--accent`; `.card--skeleton` shimmer; `.empty-state`
- other: CSS Grid required for macro layout (12-col section grid, card grids, step rows, footer cols), Flexbox (`align-items:center`) for intra-component alignment; `.input-group` uses inset/pressed neumorphic shadow + `check_circle`/error icon; no modals in build; `scroll-margin-top` on anchored sections

## SECTIONS
- header: sticky slim bar (`z < --z-dropdown`), translucent paper bg, 1px bottom hairline; wordmark `GRID.` (red period); anchor nav (Program, Speakers, Tickets, FAQ); theme toggle (`light_mode`/`dark_mode` swapped via CSS `display` rules, no DOM text swap)
- hero: full-viewport 12-col grid; faint CSS `background-image` 12-col hairline grid overlay (lower opacity in dark) + pseudo-element crosshair `+` registration marks; dates/venue eyebrow, oversized uppercase H1 (`STRUCTURE IS THE MESSAGE` or equiv), red accent rule, supporting sentence, `.btn--accent` "Get tickets" + `.btn--secondary` "View program", hairline-divided stats row (speakers/stages/days)
- features: eyebrow `01 - Why attend.`; 3 neumorphic cards (3-col -> 1-col), Material Symbol, uppercase title, 2-sentence copy
- how_it_works: eyebrow `02 - How it works.`; 3 grid-aligned steps with oversized outlined numerals `01`/`02`/`03` (Register -> Build your schedule -> Join in person) connected by hairline rules
- testimonials: eyebrow `03 - Voices.`; 3 quote cards with `format_quote`, quote, name, role, year
- pricing: eyebrow `04 - Tickets.`; 3 neumorphic tiers (Early Bird / Standard / Team, 3-col -> 1-col); middle `.card--featured` with red top bar + "Most popular" badge; `check` lists; CTAs secondary / accent / primary
- faq: eyebrow `05 - Questions.`; 5-6 native `<details name="faq">` exclusive accordion cards; `<summary>` `add` icon rotates 45deg on `[open]`
- cta: full-width band with sole bold gradient `linear-gradient(135deg, #E32219, #A8180F)` + AA paper display text; newsletter email form (`aria-live="polite"`, `.btn--loading`, `check_circle` confirmation)
- footer: inverted ink band in light (`--bg-secondary` in dark), paper text; multi-col grid: wordmark + tagline, 2 secondary link cols (Program, Venue & Travel, Code of Conduct, Contact), social icon buttons (`aria-label`), copyright + `Designed on a 12-column grid.`

## DO / DONT
- do: generate all hairline rules, crosshair `+` marks, grid overlays, and red accent bars with CSS pseudo-elements or `background-image`; use `--accent-text` for body-size red text
- dont: never use `#ffffff` or `#555` on dark ink; never add empty decorative HTML elements or modals; never hardcode raw hex in component rules
