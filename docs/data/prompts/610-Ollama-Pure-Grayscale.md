# THEME: Ollama Pure Grayscale
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Radical Minimalism, Pure Grayscale, Pill Geometry, Zero Shadows, rounded display typography, developer-CLI monochrome aesthetic (2024-2026 Radical CLI Minimalism); extreme restraint (one clear idea per section; depth via bg shifts + 1px borders only); Tailwind `@layer`/`@apply` structure in `style.css` without loading Tailwind CDN script; BEM only
- brand: Developer-focused local LLM runner ("Ollama Pure Grayscale"); concise English copy on running LLMs locally (privacy, one-command simplicity, open-source models); NO Ollama llama logo/SVG (use lowercase text wordmark)

## TOKENS
- light: Default mode; `--primary:#000000`; `--secondary:#262626`; `--bg-primary:#fafafa` (Snow canvas; `#ffffff` reserved strictly for cards/surfaces); `--bg-secondary:#ffffff`; `--bg-inverse:#090909` (terminal, inverted bands); `--text-primary:#000000`; `--text-secondary:#737373` (Stone, AA on `#fafafa`/`#ffffff`); `--text-inverse:#fafafa`; `--text-success:#000000`; `--text-error:#000000`; `--border-default:#e5e5e5`; `--border-strong:#000000`; `--border-success:#000000`; `--border-error:#000000`
- dark: Mandatory despite source "not recommended" note (`.dark` + `prefers-color-scheme:dark`, `localStorage`); `--bg-primary:#090909`; `--bg-secondary:#262626`; `--bg-inverse:#fafafa`; `--text-primary:#fefefe`; `--text-secondary:#a3a3a3` (AA on `#090909`/`#262626`); `--border-default:#262626`; `--border-strong:#fefefe`; `--primary:#fefefe` (inverted fill with `#090909` text); `--secondary:#e5e5e5`; Final CTA & featured pricing flip to `#fafafa`/`#ffffff` with black text; terminal stays dark (`#262626` bg, `#737373` border in dark)
- shape: Binary radius system ONLY: `--radius-sm:12px`, `--radius-md:12px`, `--radius-lg:12px` (containers: cards, terminal, modal, FAQ items) and `--radius-pill:9999px` (ALL interactive elements: buttons, inputs, tags, badges, avatars, toggles, pills); `--shadow-sm:none`, `--shadow-md:none` (Zero-Shadow Exception: `box-shadow` forbidden everywhere); `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; CSS blinking cursor in terminal; shimmer `#e5e5e5`<->`#fafafa` (inverted in dark); `scroll-margin-top` + smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'SF Pro Rounded', 'Nunito', system-ui, sans-serif` (load `Nunito` 400/500/700 via Google Fonts, keep `'SF Pro Rounded'` first); `--font-mono`: `'JetBrains Mono', monospace` (400/500 for terminal/code)
- scale: Headlines `clamp(2.25rem, 5vw, 3rem)` (~48px), weight 500; body weight 400
- icons: Google Material Symbols (Rounded variable font) only; glyphs: `dark_mode`/`light_mode`, `shield`, `terminal`, `folder`, `check`, `error`, `close`, `expand_more`, trash icon for `.btn--danger`

## COMPONENT OVERRIDES
- btn: `--radius-pill`, weight 500, `--transition-fast`; `.btn--primary`: `--primary` fill, inverse text (hover `#262626` light / `#e5e5e5` dark); `.btn--secondary`: `--bg-secondary`, 1px `--border-default`, `--text-primary` (hover `--border-strong` + `#fafafa` bg); `.btn--ghost`: transparent, borderless (hover `#e5e5e5`/`#262626` bg); `:focus-visible`: `2px solid var(--border-strong)` `outline` with `2px` offset (NO `box-shadow`); `.btn--danger`: `#000000` fill/white text + trash icon + "Delete" label in light (`#fefefe` fill/black text in dark); loading swaps label for grayscale border spinner or animated icon; success/error swaps label to check/error icon + "Done"/"Failed"
- card: `--bg-secondary`, 1px `--border-default`, `12px` radius; multi-line text stacks permitted `align-items:flex-start`; hover shifts border toward `--border-strong` + bg `#fafafa` light / border `#737373` dark (NO `translateY`, NO shadow); `:focus-within` border becomes `--border-strong`
- other: `.input-group`: pill input (`--radius-pill`, 44px min-height, 1px `--border-default`, `--bg-secondary`); focused `2px --border-strong` outline; invalid uses `2px` `--border-error` border (vs 1px default) + error icon + message; read-only flat `#fafafa` bg, no ring; Download modal: `rgba(0,0,0,0.4)` backdrop, `12px` panel, 1px border, skeleton loading rows while "fetching" platforms

## SECTIONS
- header: Sticky, `--bg-primary`, 1px `--border-default` bottom; lowercase text wordmark (weight 500), anchor nav (Features, How It Works, Pricing, FAQ), pill theme toggle (`dark_mode`/`light_mode`), compact `.btn--primary`; mobile hides nav links (keeps wordmark + toggle + CTA, no hamburger)
- hero: Centered flex column; pill eyebrow tag ("Open source · Local-first", 1px border); 48px weight-500 headline ("Run large language models locally."); subhead (~52ch max, `--text-secondary`); dual pill CTAs ("Download" opening modal + "Read the docs"); terminal card: `12px` radius, `#090909` bg, 1px `#262626` border, `JetBrains Mono`, `$ ollama run llama3` + 2-3 output lines in `#a3a3a3` + blinking cursor
- features: 3 cards (3-col -> 1-col); 44px pill badge with `shield`, `terminal`, `folder` (privacy, one-command simplicity, open model library), weight-500 title, one sentence
- how_it_works: 3 steps (3-col -> 1-col); pill number badge (`1`/`2`/`3`, black fill/white numeral, inverted in dark), short title, one line (install -> pull -> run)
- testimonials: 3 cards (3-col -> 1-col); pill-circle initials avatar (black fill/white initials, inverted in dark), short quote, weight-500 name, `--text-secondary` role
- pricing: 3 tiers (3-col -> 1-col); middle tier highlighted by inversion (`#000000` fill/`#fafafa` text in light; `#ffffff`/`#090909` in dark) + pill "Most popular" tag; name, large weight-500 price, `check` list, inverted `.btn--primary` on featured / `.btn--secondary` on others
- faq: 4-6 items in ~720px centered column; `12px` container, 1px border, `<button>` trigger (`aria-expanded`, `aria-controls`), `expand_more` rotating 180deg, animated panel
- cta: Full-width `--bg-inverse` band, inverse text, headline, 1-line copy, email-capture `.input-group` (loading -> check icon + "You're on the list" via `aria-live`)
- footer: 1px top border; 2-3 columns secondary links (Product, Resources, Company), `--text-secondary` -> `--text-primary` hover; copyright line

## DO / DONT
- do: Pair every success/error/invalid state with Material Symbol + text label; verify contrast pairs (`#000000`/`#737373` on `#fafafa`/`#ffffff`; `#fafafa`/`#fefefe` on `#090909`; `#a3a3a3` on `#090909`/`#262626`)
- dont: Use `box-shadow` anywhere (including focus rings and hover); use chromatic color anywhere; use any `border-radius` besides `12px` and `9999px`; use `#ffffff` as page `--bg-primary`; include Ollama llama logo/SVG or Tailwind CDN script
