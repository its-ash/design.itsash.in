# THEME: GRAVITY - Type Specimen Instrument
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s web brutalism; printed type specimen sheet on web; exposed 12-col structural grids, 2px ink borders, oversized display type, monospace metadata, hard offset shadows, raw numeric indices (`01, 02, 03`), paper-and-ink contrast
- brand: GRAVITY type specimen instrument (load typefaces, tune variable axes, inspect kerning, export proofs); confident, technical, utilitarian typographic copy; Light default, Dark mandatory; hand-authored CSS (Tailwind allowed via `@layer`/`@apply`) + BEM exclusively (`block__element--modifier`)

## TOKENS
- light: `--primary:#191713; --secondary:#6b665c; --bg-primary:#EFEBE3; --bg-secondary:#EAE5DB; --text-primary:#191713; --text-secondary:#6b665c; --text-success:#3E5635; --text-error:#B0301F; --border-default:#191713; --border-subtle:#a39d8f; --border-success:#3E5635; --border-error:#B0301F; --accent:#D23C28; --accent-contrast:#EFEBE3; --gradient-paper:#EFEBE3 -> #EAE5DB; --gradient-ink:#191713 -> #34302A; --gradient-accent:135deg, #D23C28 -> #191713`
- dark: `--primary:#EFEBE3; --secondary:#a39d8f; --bg-primary:#191713; --bg-secondary:#26221C; --text-primary:#EFEBE3; --text-secondary:#a39d8f; --text-success:#9DB58A; --text-error:#E8604C; --border-default:#EFEBE3; --border-subtle:#6b665c; --border-success:#9DB58A; --border-error:#E8604C; --accent:#D23C28; --accent-contrast:#EFEBE3`
- shape: `--radius-sm:2px; --radius-md:4px; --radius-lg:9999px; --shadow-sm; --shadow-md` (soft ink-tinted); `--shadow-text:4px 4px 0 var(--accent); --shadow-hard:6px 6px 0 var(--primary); --spacing-gap:clamp(1rem, 3vw, 1.5rem); --z-dropdown:100; --z-modal:1000; --z-toast:1100`
- motion: `--transition-fast:120ms; --transition-normal:250ms; --ease-standard:cubic-bezier(0.2, 0, 0.2, 1)`; hard-shadow collapse on hover/active; `prefers-reduced-motion: reduce` disables transforms, spinners, shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `"Archivo Black"` -> `--font-display`; `"Archivo"` (400/500/700) -> `--font-base`; `"Space Mono"` (400/700) -> `--font-mono`
- scale: fluid `clamp()`; hero `<h1>` `clamp(3.5rem, 12vw, 9rem)` with `--shadow-text`; shared section header: 2px top rule, mono index (`"01 - FEATURES"`), `<h2>` in `--font-display`
- icons: Google Material Symbols (Outlined) exclusively (`light_mode`, `dark_mode`, `format_quote`, `check`, `add`); zero inline SVGs

## COMPONENT OVERRIDES
- btn: 2px solid `var(--border-default)`, square corners, `Space Mono` 700 uppercase wide tracking; `.btn--primary` (ink fill, paper text, `--shadow-hard`), `.btn--ghost` (transparent, ink border), `.btn--accent` (`--gradient-accent` fill, `--accent-contrast` text), `.btn--danger` (error border + accent fill); hover collapses hard shadow (`6px -> 3px`); `:focus-visible` 3px `var(--accent)` outline, 2px offset; active `scale(0.97)` + `translate(2px, 2px)`
- card: 2px `var(--border-default)`, `var(--bg-secondary)`, square corners; hover `translateY(-2px)` + `--shadow-md`/`--shadow-hard`; focus-within border -> `var(--accent)`; `.card--skeleton` sweeps `--gradient-paper`; `.card--empty` Material icon in bordered tile + sentence; variants `.card--feature`, `.card--pricing`, `.card--pricing--featured`, `.card--testimonial`
- other: `.input-group` mono uppercase label, 2px border input (`--radius-sm`), 2px `var(--accent)` focus ring; macro scaffold 12-col CSS Grid (~1200px max-width, `repeat(auto-fit, minmax(...))`, 3->1 <768px) while micro internals use Flexbox; omit modal unless fully functional

## SECTIONS
- header: sticky flex row; "GRAVITY" (`--font-display`) + mono descriptor, mono uppercase nav links with hover underline, theme toggle (`light_mode`/`dark_mode`), collapses <768px into disclosure menu (`--z-dropdown`)
- hero: ~90vh grid, `--gradient-paper` + optional `repeating-linear-gradient` grid (`aria-hidden="true"`); mono eyebrow `"TYPE SPECIMEN INSTRUMENT - N° 001"`; `<h1>` "GRAVITY" with `--shadow-text`; subhead; `.btn--primary` "Start typesetting" (`#pricing`) + `.btn--ghost` "See how it works" (`#how-it-works`); below: specimen strip of `aspect-ratio: 1/1` 2px-bordered glyph tiles (`Aa`, `Gg`, `Rr`, `Ag`, `&`, `№`), hover inverts tile, one filled `--gradient-accent`
- features: `"01 - FEATURES"`, 3 `.card--feature` (`F.01/F.02/F.03`): Live variable axes, Kerning inspection (vermilion pair overlays), Instant proofs
- how_it_works: `"02 - PROCESS"`, 3 steps joined by 2px desktop rules, oversized display numeral with `--gradient-ink` `background-clip: text` (`@supports` fallback): Load a face, Set the axes, Export the proof (PDF, PNG, CSS tokens); hover nudges numeral or adds accent rule
- testimonials: `"03 - FIELD NOTES"`, 3 `.card--testimonial` with oversized vermilion quote mark (or `format_quote`), quote, `aspect-ratio: 1/1` circular (`50%`) `--gradient-ink` monogram avatar tile with paper initials, bold name + mono `--text-secondary` role
- pricing: `"04 - PRICING"`, 3 `.card--pricing`: Specimen ($0, 3 typefaces, watermarked proofs), Studio ($19/mo, `.card--pricing--featured` with 2px accent border, `--shadow-hard`, mono `--radius-lg` `"MOST USED"` pill, `.btn--accent`), Foundry ($79/mo, unlimited faces, API, white-label); `check` icons in `--text-success`
- faq: `"05 - FAQ"`, 5-6 `<details class="faq__item">`/`<summary>` rows, mono question, `add` icon rotating 45deg on `[open]`, divider borders
- cta: full-bleed `var(--gradient-ink)` inverted block; `<h2>` gradient text (`#EFEBE3` -> `#a39d8f`, `background-clip: text` + fallback); `"Work email"` `.input-group` + `.btn--accent` "Get early access" -> loading -> `.btn--success` + `"Proof queued. Check your inbox."`
- footer: 2px top rule; grid with brand block (wordmark, one-liner, social icon buttons) + 3 mono link columns (Product, Resources, Company); bottom bar `© [year] GRAVITY Type Specimen Instrument` + `"Set in Archivo & Space Mono"`; optional clipped `"GRAVITY"` watermark (`aria-hidden="true"`)

## DO / DONT
- do: include Grid, Flexbox, transitions, transforms, gradients, text-shadows, border-radius, aspect-ratio; keep any extra derived neutrals in the warm-gray family (`#26221C`, `#34302A`); use `#fefefe` only if brighter light surface is required
- dont: use `#ffffff`; add ornamental decoration; ship a non-functional modal shell
