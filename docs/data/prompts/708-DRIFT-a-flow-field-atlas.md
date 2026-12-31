# THEME: DRIFT - a Flow Field Atlas
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital Glassmorphism; translucent frosted panels over a drifting flow-field cartographic canvas, soft shadows, generous radii; warm bone light default (dark mandatory)
- brand: "DRIFT - a flow field atlas", a digital instrument mapping currents, layers, drift, trajectories, and coordinates; original English copy, zero lorem ipsum, zero external images

## TOKENS
- light: `--primary:#101014`; `--secondary:#17171d`; `--accent:#FFB27A` (decorative fills/borders/on-dark text only, fails AA on light); `--accent-ink:#8C4F1B` (AA accent text/icons on light); `--bg-primary:#E9E4D8` (warm bone, never pure white); `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#101014`; `--text-secondary:#5F5A50`; `--text-success:#1E6B45`; `--text-error:#B3261E`; `--border-default:rgba(16,16,20,0.14)`; `--border-success:rgba(30,107,69,0.5)`; `--border-error:rgba(179,38,30,0.5)`; `--btn-primary-bg:#101014`; `--btn-primary-text:#E9E4D8`; `--glass-bg:rgba(254,254,254,0.42)`; `--glass-border:rgba(255,255,255,0.55)`; `--glass-blur:16px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` scoped `:root:not(.light)`, key `drift-theme`; `--bg-primary:#101014`; `--bg-secondary:#17171d`; `--text-primary:#E9E4D8`; `--text-secondary:#9A948A`; `--text-success:#7FC79B`; `--text-error:#FF9B8A`; `--border-default:rgba(233,228,216,0.14)`; `--accent-ink:#FFB27A`; `--btn-primary-bg:#E9E4D8`; `--btn-primary-text:#101014`; `--glass-bg:rgba(23,23,29,0.55)`; `--glass-border:rgba(233,228,216,0.12)`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.35)`; `--shadow-md:0 12px 32px rgba(0,0,0,0.5)`
- shape: `--radius-sm:10px`; `--radius-md:16px`; `--radius-lg:26px`; `--shadow-sm:0 2px 8px rgba(16,16,20,0.08)`; `--shadow-md:0 12px 32px rgba(16,16,20,0.14)`; `--spacing-gap:clamp(1rem, 2vw, 1.5rem)`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; slow 20-40s gradient orb drift loops; reduced motion kills orb drift, shimmer, transforms, and `scroll-behavior`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk', sans-serif` (600, 700); `--font-base:'Inter', sans-serif` (400, 500, 600); hand-authored BEM CSS in `style.css` (no Tailwind)
- scale: fluid `clamp()` typography and spacing; mobile-first breakpoints at `640px`, `960px`, `1200px`
- icons: Google Material Symbols (Rounded) via `<span class="material-symbols-rounded">`; signature glyphs: `explore`, `light_mode`, `dark_mode`, `arrow_forward`, `layers`, `blur_on`, `timeline`, `format_quote`, `check`, `expand_more`, `check_circle`, `error`, `menu`; zero inline SVGs, local icons, or emojis

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-md`); `.btn--primary` (`--btn-primary-bg`/`--btn-primary-text`); `.btn--ghost` (glass surface); `.btn--danger` (distinct error tint in both modes); hover `brightness(1.06)` + `--shadow-md`; focus `box-shadow:0 0 0 3px` accent-tinted ring; `.btn--loading` `1.25em` border/conic spinner
- card: `.glass` surface (`background:var(--glass-bg); backdrop-filter:blur(var(--glass-blur)) saturate(160%)` + `-webkit-`, `1px solid var(--glass-border)`, `--radius-lg`, `--shadow-sm`, `@supports` ~0.85 alpha solid fallback); `.card--interactive` hover `translateY(-2px)` + `--shadow-md`; `:focus-within` highlights `--accent` border; `.card--skeleton` + `.card--empty`
- other: Flexbox-only layout (`align-items:center` default; `.field` stacks and footer link cols use `stretch`); native `required` / `type="email"` preserved for no-JS resilience; no modals in scope

## SECTIONS
- header: sticky; transparent at scroll-top, gains `.nav--scrolled` glass blur at ~24px scroll; `DRIFT` wordmark + `explore` icon, anchor links, `light_mode`/`dark_mode` toggle (`aria-live` announcement), primary CTA; mobile `menu` button collapsible drawer (closes on link click and `Esc`)
- hero: full-viewport glass composition over animated flow-field background: 3-4 `aria-hidden` `pointer-events:none` radial gradient orbs (`#FFB27A`, `#9A948A`, `#E9E4D8`; deep glows on `#101014`/`#17171d` in dark) blurred 40-80px on 20-40s drift loops + faint atlas ring/grid texture; eyebrow, `<h1>`, subhead, `.btn--primary` "Open the atlas" (`arrow_forward`) + `.btn--ghost` CTA, up to 3 glass stat chips
- features: 3 `.card--interactive` glass cards with Material Symbols (`layers`, `blur_on`, `timeline`), `<h3>`, cartographic flow-field copy
- how_it_works: 3 numbered steps (`01`/`02`/`03`) in flex row with CSS pseudo-element connecting rule (stacks vertically on mobile)
- testimonials: 3 glass quote cards with `format_quote`, `<span>` initials avatars, quote, name, role; progressive-enhancement skeleton lifecycle: JS briefly renders `.card--skeleton` (`aria-busy="true"`), then swaps to content with polite `aria-live` announcement (immediate content without JS)
- pricing: 3 tiers: **Drift** (free), **Currents** (pro, `.card--featured` with accent border, elevation, "Most popular" text badge, `.btn--primary`), **Atlas** (team, `.btn--ghost`); `check` feature lists
- faq: 5 native `<details>`/`<summary>` glass rows with `expand_more` rotating 180deg on `[open]` (optional JS exclusive-open)
- cta: large glass panel with headline, `.input-group` email form (loading -> success/error `aria-live`), privacy microcopy
- footer: brand block (wordmark + 1-line description), 3 link cols (Product, Resources, Company), bottom bar with dynamically computed year + closing tagline

## DO / DONT
- do: position `.glass` panels over real animated flow-field orbs so `backdrop-filter` blur is visibly genuine; use `--accent-ink` for accent text/icons on light surfaces
- dont: never use Tailwind; never use `#FFB27A` for text on light backgrounds; never use pure `#ffffff`; never break no-JS content, FAQ, or native form validation
