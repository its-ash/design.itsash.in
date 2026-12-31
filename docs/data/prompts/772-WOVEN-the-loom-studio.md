# THEME: WOVEN - the loom studio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm glassmorphism, 2020s digital; frosted translucent glass panels over softly blurred gradient field (cream, taupe, amber) + subtle woven-grid texture motif; artisanal yet digital, editorial serif display, generous whitespace, soft neumorphic depth on small controls; CSS Grid macro layouts + Flexbox component internals
- brand: WOVEN - the loom studio, artisanal weaving studio; warm, tactile, confident English copy; no external images (CSS gradient circle avatars w/ initials, CSS warp/weft artwork); footer social links as styled text labels ("Instagram", "Pinterest", etc.) since Material Symbols has no brand glyphs

## TOKENS
- light: primary/default; palette espresso `#1f1610`, cream `#e8dcc8`, amber `#d49a4a`, taupe `#a08c6e`, light cream `#f2e6d0`, dark espresso `#2c1f14`; `--primary:#d49a4a` (actions/accents, pairs w/ espresso text, NEVER text on cream); `--secondary:#a08c6e` (decorative/borders); `--bg-primary:#f2e6d0` (never pure white; `#fefefe` only if near-white needed); `--bg-secondary:#e8dcc8`; `--text-primary:#1f1610`; `--text-secondary`: darkened taupe from `#a08c6e` (e.g. `#6e5c46`, AA on cream); `--text-success`: warm green (e.g. `#3e7a52`); `--text-error`: terracotta red (e.g. `#b3452e`); `--border-default:rgba(31,22,16,0.14)`; `--border-success`/`--border-error`: tinted variants; `--glass-bg:rgba(254,254,254,0.45)`; `--glass-border:rgba(255,255,255,0.55)`; `--glass-highlight:rgba(255,255,255,0.6)`; `--glass-blur:18px`; `--neu-light`, `--neu-dark`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`/`.light` on `<html>`; `--bg-primary:#1f1610`; `--bg-secondary:#2c1f14`; `--text-primary:#f2e6d0`; `--text-secondary`: lightened taupe passing AA on espresso; `--primary:#d49a4a` (pops on dark); `--glass-bg:rgba(44,31,20,0.42)`; `--glass-border:rgba(232,220,200,0.14)`; invert `--neu-light`/`--neu-dark` direction/intensity
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; `aspect-ratio` on floating warp/weft panel
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; never animate `backdrop-filter` blur value itself

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Fraunces'` (serif 400-700 incl. italic); `--font-base:'Inter'` (400-600)
- scale: fluid sizing across viewports
- icons: Material Symbols Rounded (`<span class="material-symbols-rounded">`); glyphs: `texture`, `eco`, `gesture`, `star`, `check`, `expand_more`, `light_mode`, `dark_mode`, `menu`, `close`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (amber `#d49a4a` surface, espresso `#1f1610` text), `.btn--glass` (frosted translucent surface, glass border, backdrop blur), `.btn--ghost` (text-style link); amber focus ring; active `scale(0.97)`; loading `progress_activity`
- card: `.glass-card` (`--glass-bg`, `backdrop-filter: blur(var(--glass-blur)) saturate(140%)` w/ `-webkit-` prefix, `--glass-border`, inner top highlight, `--radius-lg`, `--shadow-md`); `@supports not (backdrop-filter: blur(1px))` solid fallback; hover `translateY(-2px)` + elevation shift; `focus-within` amber border highlight
- other: CSS Grid for macro layouts (hero, feature/pricing/step/testimonial grids, footer cols) + Flexbox internals (`align-items:center` default); neumorphic dual-shadow extrusion (`--neu-light`/`--neu-dark`) on chips, badges, toggles; BEM naming; no modals in scope

## SECTIONS
- header: sticky frosted glass bar; Fraunces "WOVEN" wordmark; links Features, How It Works, Testimonials, Pricing, FAQ; theme toggle (`light_mode`/`dark_mode`); primary CTA "Book a Session"; mobile `menu`/`close` toggling glass sheet
- hero: Grid composition (`min-height` ~90vh); eyebrow, `h1`, lede, dual CTAs (primary "Book Your First Session" + glass secondary to `#pricing`); bg: layered soft radial gradient orbs (amber, taupe, cream) + woven-grid texture (`repeating-linear-gradient`); 1 floating glass panel w/ abstract CSS warp/weft line composition (`aspect-ratio`)
- features: Grid `3 -> 1`; 3 glass cards w/ neumorphic icon chips (`texture`, `eco`, `gesture`), `h3`, copy: heritage craft technique, small-batch natural materials, guided loom workshops
- how_it_works: Grid `3 -> 1`; numbered neumorphic badges (`01`/`02`/`03`) w/ icons: Warp the Loom -> Weave the Pattern -> Finish & Take Home
- testimonials: Grid `3 -> 1` (optional 2-col stage); 3 glass cards: quote, `star` rating icons, CSS gradient circle avatar w/ initials, name + role
- pricing: Grid `3 -> 1`; Drop-In Session, Studio Membership (`.pricing-card--featured`: amber accent border, "Most Popular" glass badge, elevated shadow/scale), Atelier Intensive; price, `check` list, `.btn`
- faq: 4-6 accordion items (skill levels, materials included, booking/cancellation, taking pieces home, gift sessions); `expand_more` rotates 180deg; `grid-template-rows: 0fr -> 1fr`
- cta: wide glass panel over richest gradient area; `h2`, supporting copy, email `.input-group` (amber focus ring, `check` valid icon, error state)
- footer: espresso-toned band (adapts in dark mode); wordmark + short blurb; 3 Grid columns (`<nav aria-label="Footer">`): Studio (About, Classes, Journal), Support (Contact, FAQs, Care Guide), Legal (Privacy, Terms); styled-text social links; dynamic copyright year; back-to-top anchor

## DO / DONT
- do: include `<meta name="color-scheme" content="light dark">`; cap simultaneous `backdrop-filter` surfaces; provide `@supports not (backdrop-filter: blur(1px))` solid fallback
- dont: use amber `#d49a4a` as text on cream surfaces; animate `backdrop-filter` blur values; add modals or inline SVG brand social icons
