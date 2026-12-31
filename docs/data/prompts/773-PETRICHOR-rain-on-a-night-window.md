# THEME: PETRICHOR - rain on a night window
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s digital; monsoon mood, water droplets on glass, diffused city light through a wet window; signature effects: blur, translucent glass surfaces, hover feedback, `text-shadow` glow in night mode
- brand: PETRICHOR, coherent ambient rain/focus-sleep companion narrative; original English copy; no external images or SVGs; all tints/shades derived via `rgba()` blends of 6 palette colors (`#05070c`, `#2a3350`, `#5a7ac9`, `#7a8699`, `#c9d2e8`, `#dfe8ff`) plus semantic success/error

## TOKENS
- light: default ("monsoon daylight through wet glass"); `--primary:#5a7ac9`; `--secondary:#2a3350` (deep navy primary btn surface); `--bg-primary:#dfe8ff` (soft rain-light, not pure white); `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#2a3350`; `--text-secondary:#7a8699` (large/weighted meta only; blend darker toward `#2a3350` for small copy); `--text-success:#2e7d63`; `--text-error:#c2455a`; `--border-default:rgba(122,134,153,0.30)`; `--border-success:rgba(46,125,99,0.55)`; `--border-error:rgba(194,69,90,0.55)`; `--glass-bg:rgba(254,254,254,0.40)`; `--glass-border:rgba(201,210,232,0.55)`; `--shadow-text:0 2px 16px rgba(90,122,201,0.18)`; `--shadow-sm:0 2px 12px rgba(5,7,12,0.08)`; `--shadow-md:0 14px 36px rgba(5,7,12,0.16)`
- dark: `.dark` on `<html>` (native "rain on a night window" mood, equal polish); `--bg-primary:#05070c`; `--bg-secondary:#2a3350`; `--text-primary:#dfe8ff`; `--text-secondary:#c9d2e8`; `--text-success:#7fd8b4`; `--text-error:#ff9099`; `--border-default:rgba(223,232,255,0.18)`; `--glass-bg:rgba(42,51,80,0.38)`; `--glass-border:rgba(223,232,255,0.14)`; `--shadow-sm:0 2px 12px rgba(0,0,0,0.45)`; `--shadow-md:0 14px 36px rgba(0,0,0,0.55)`; `--shadow-text:0 4px 28px rgba(90,122,201,0.35)`
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--spacing-gap:1.5rem`; `--z-header:90`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:140ms`; `--transition-normal:280ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Outfit', sans-serif` (headings); `--font-base:'Inter', sans-serif` (body)
- scale: fluid `clamp()`; hero `h1` carries `text-shadow: var(--shadow-text)`
- icons: Material Symbols Outlined; glyphs: `water_drop`, `rainy`, `air`, `waves`, `bolt`, `format_quote`, `expand_more`, `arrow_forward`, `check_circle`, `error`, `light_mode`, `dark_mode`, `menu`, `close`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` deep navy `var(--secondary)` w/ `#dfe8ff` text in both themes; `.btn--secondary` ghost glass (`var(--glass-bg)`, `var(--glass-border)`, `var(--text-primary)`); `.btn--danger` via `--text-error`/`--border-error`; focus-visible `box-shadow: 0 0 0 3px rgba(90, 122, 201, 0.45)` + offset outline; active `scale(0.97)`
- card: `.glass` recipe (`var(--glass-bg)`, `backdrop-filter: blur(16px) saturate(150%)`, `1px solid var(--glass-border)`, `--radius-lg`, `--shadow-sm`) + `@supports not (backdrop-filter: blur(1px))` opaque fallback; hover `translateY(-2px)`, `--shadow-md`, brighter `--glass-border`, `filter: brightness(1.05)`; `focus-within` border toward `--primary`
- other: Flexbox layout (`align-items:center` default; exceptions: `.input-group` col stretch, `.card` body/footer cols `flex-start`, nav `space-between`); BEM naming anchored on `.btn`, `.card`, `.input-group`, `.glass`; conditional modal (e.g. plan-details) if implemented

## SECTIONS
- header: sticky `.glass` (`--z-header`); "Petrichor" wordmark; anchor links; theme toggle (`light_mode`/`dark_mode` swapped via CSS classes); mobile `menu`/`close` glass dropdown (`--z-dropdown`, `<768px`)
- hero: large `.glass` panel over atmospheric bg; `h1` w/ `--shadow-text`, subhead, `.btn--primary` + `.btn--secondary` (`arrow_forward`)
- features: 3 `.card` glass cards w/ frosted icon circles (`water_drop`, `air`, `rainy`), `h3`, 1 benefit paragraph each
- how_it_works: 3 numbered steps (`01 / 02 / 03` badges in glass circles), top-aligned, vertical mobile stack; optional subtle CSS pseudo-element connector line
- testimonials: 3 glass cards: `format_quote`, quote, name + role, monogram initials circle
- pricing: 3 tiers w/ themed names (Drizzle / Monsoon / Tempest); price, `check_circle` list, CTA; middle tier `.card--featured` w/ accent border, elevation, "Most popular" badge
- faq: 5 themed questions; `grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg rotation
- cta: full-width `.glass` panel; `h2`, 1 line copy, email `.input-group` (`check_circle` valid, `error` invalid)
- footer: secondary link columns (Product / Company / Legal), brand, copyright
- extra: Atmosphere Layer (`pointer-events:none`, `aria-hidden="true"`): layered bg wash (`#c9d2e8`/`#2a3350` light; `#05070c`->`#2a3350` dark) + 2-3 heavily blurred radial gradient "city light" orbs (`#5a7ac9`, `#7a8699`) + optional slow diagonal `repeating-linear-gradient` rain streaks (disabled under `prefers-reduced-motion`)

## DO / DONT
- do: derive all tints/shades via `rgba()` of the 6 palette colors; darken `#7a8699` toward `#2a3350` for small secondary text on `#dfe8ff`; use `#fefefe` for near-white
- dont: introduce foreign hues beyond palette + semantic success/error; use `#ffffff`; skip `prefers-reduced-motion` disablement on rain streaks/orb drift
