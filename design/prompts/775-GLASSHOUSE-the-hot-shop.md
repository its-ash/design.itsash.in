# THEME: GLASSHOUSE - the hot shop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s digital; hot shop workshop where glass is blown at ~1,100C / 2,000F; frosted translucent glass surfaces w/ molten-glass orange `#ff9d42` furnace glow + neumorphic soft-shadow controls on warm canvas; light = primary default, dark = equally polished
- brand: GLASSHOUSE - the hot shop, glassblowing studio; publication-ready English glassblowing vocabulary (furnace, gather, blowpipe, marver, anneal, kiln); `href="#"` permitted ONLY for footer secondary link targets (labels real); no images or SVGs

## TOKENS
- light: default (`:root`); shared brand `--primary:#ff9d42` (molten glass), `--secondary:#a08c6e` (warm taupe), `--accent-ember:#e86a2e` (furnace ember); `--bg-primary:#e8dcc8` (warm cream, never `#ffffff`); `--bg-secondary:#d6c5a8`; `--text-primary:#241a12`; `--text-secondary:#6b5942` (AA darkened taupe); `--border-default:rgba(36,26,18,0.16)`; `--glass-bg:rgba(254,254,254,0.32)` (`254,254,254` never `255,255,255`); `--glass-border:rgba(254,254,254,0.55)`; `--glass-highlight:rgba(254,254,254,0.65)`; `--text-success:#1f7a53`; `--text-error:#b3261e`; `--border-success:var(--text-success)`; `--border-error:var(--text-error)`; `--focus-ring:#241a12`; `--blur-strength:18px`; `--glow-primary:0 0 34px rgba(255,157,66,0.45)`; `--shadow-sm:0 2px 10px rgba(36,26,18,0.10)`; `--shadow-md:0 14px 38px rgba(36,26,18,0.16)`
- dark: `.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }` (`localStorage` key `"glasshouse-theme"`); `--bg-primary:#0a0705`; `--bg-secondary:#241a12`; `--text-primary:#e8dcc8`; `--text-secondary:#c2ae8e`; `--border-default:rgba(232,220,200,0.16)`; `--text-success:#7fe0b4`; `--text-error:#ff8a7a`; `--focus-ring:#e8dcc8`; `--glass-bg:rgba(36,26,18,0.46)`; `--glass-border:rgba(232,220,200,0.18)`; `--glass-highlight:rgba(232,220,200,0.10)`; deeper dark shadows
- shape: `--radius-sm:10px`; `--radius-md:16px`; `--radius-lg:26px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:320ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` zeroes durations and disables float/shimmer/spin

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Sora', sans-serif` (headings); `--font-base:'Inter', sans-serif` (body)
- scale: fluid `clamp()`; hero `h1` `clamp(2.5rem, 6vw, 4.5rem)`
- icons: Material Symbols Rounded (`<link>` + `.icon` class `font-variation-settings: 'FILL' 1, 'wght' 500`); glyphs: `local_fire_department`, `groups`, `diamond`, `format_quote`, `star`, `check_circle`, `menu`, `close`, `light_mode`, `dark_mode`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` molten gradient `linear-gradient(135deg, #ff9d42, #e86a2e)` w/ `#241a12` bold text + `--glow-primary`; `.btn--glass`, `.btn--ghost`, `.btn--danger` (distinct red family); `:focus-visible` `2px solid var(--focus-ring)` `offset:3px`; active `scale(0.97)`; `.is-loading` `.btn__spinner` border-spinner preserving dimensions
- card: `.card` w/ `background:var(--glass-bg)`, `backdrop-filter:blur(var(--blur-strength))`, `1px solid var(--glass-border)`, `--radius-lg`, `var(--shadow-md), inset 0 1px 0 var(--glass-highlight)`; alpha `>=0.32` light / `>=0.46` dark + `@supports not (backdrop-filter: blur(1px))` opaque fallback; hover `translateY(-2px)` + glow shift; `focus-within` border highlight
- other: CSS `@layer` order `tokens -> base -> layout -> components -> utilities`; Flexbox ONLY (no CSS Grid), `align-items:center` default (commented exceptions: `stretch` card rows, `flex-start` icon+text stacks); neumorphic-glass `.input-group` (soft inset shadows, `--radius-md`, `--primary` focus glow); `.modal` booking dialog (Full name + Email, ~1.2s loading -> `check_circle` success panel + "Done" button); BEM naming

## SECTIONS
- header: `.site-header` sticky glass bar (`--glass-border` bottom edge); "GLASSHOUSE" + `local_fire_department` icon; links Features, Process, Reviews, Pricing, FAQ; theme toggle; "Book a Class" CTA (opens modal); mobile `menu`/`close` glass dropdown (`--z-dropdown`)
- hero: `.hero` near-full viewport, flex col centered; glass eyebrow pill; Sora `h1` ("Where fire becomes form."), subcopy; primary "Book the Hot Shop" (modal) + ghost "Browse classes" (`#pricing`); visual: frosted CSS-only "class card" mockup (class name, time, furnace icon, "Spots left" tag) floating over 2-3 `.glow-orb` elements (`#ff9d42`/`#e86a2e`/`#a08c6e`, `filter:blur(80px)`, float keyframe, `aria-hidden`, `pointer-events:none`)
- features: `.features` eyebrow, `h2`, lede; 3 glass cards: `local_fire_department` (furnace-hot learning), `groups` (six seats per bench), `diamond` (you keep what you blow)
- how_it_works: `.steps` 3 numbered glass cards ("01 Gather", "02 Shape & blow", "03 Anneal & take home") connected by `--primary`->`--accent-ember` gradient pseudo-element rule (hidden or vertical mobile)
- testimonials: `.testimonials` 3 glass cards: `format_quote`, blockquote, 5 `star` icons (`aria-label="Rated 5 out of 5 stars"`), glass initials-avatar + name + role
- pricing: `.pricing` 3 `.price-card` tiers w/ glassblowing names + prices; middle `.price-card--featured` ("Most Popular" pill, stronger glow, elevated transform); `check_circle` lists; ghost / primary / glass CTAs opening booking modal
- faq: `.faq` 4-6 native `<details class="faq__item">` / `<summary class="faq__summary">` pairs (experience needed, what to wear, age limits, annealing/take-home timing, gift cards), glass-styled, rotating chevron on `[open]`, CSS open animation
- cta: `.cta-final` full-bleed glass panel over molten gradient band; `h2`, copy, newsletter `.input-group` + primary "Claim your seat"
- footer: `.site-footer` brand + 1-line blurb; 3 secondary link lists (Explore / Studio / Company, real labels, `href="#"` ok); Material Symbols social row w/ `aria-label`; divider; copyright + small print

## DO / DONT
- do: restrict `backdrop-filter` to header, cards, and modal for performance; prevent horizontal scroll via `clamp()`, `min-width:0`, max-width container
- dont: use CSS Grid; use `255,255,255` or `#ffffff` (always `254,254,254` / `#fefefe`); put `backdrop-filter` on every DOM node
