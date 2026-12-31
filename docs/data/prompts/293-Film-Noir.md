# THEME: Film Noir
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1940s-1950s postwar American crime cinema revival; high-contrast black, smoke, cream; Venetian-blind stripes, hard pools of light, blurred CSS smoke, sharp corners, hard offset shadows, editorial crime-file typography w/ red evidence marks (mood refs only: *The Third Man*, *Double Indemnity*, Saul Bass)
- brand: fictional product in English w/ accessible case-file voice; zero real trademarks or film titles in copy

## TOKENS
- light: ("Daylight Case File", `.light` on `<html>`, `@media (prefers-color-scheme: light)` fallback) `--bg-primary:#f5eedc` (aged cream, never `#ffffff`, `#fefefe` only if unavoidable); `--bg-secondary:#e8dfc9`; `--bg-tertiary:#ded3ba`; `--text-primary:#111111`; `--text-secondary:#4a453a`; `--primary:#111111`; `--secondary:#55503f`; `--accent:#a02b26`; `--text-success:#3e5c2e`; `--text-error:#a02b26`; `--border-default:rgba(17,17,17,.35)`; `--border-success`/`--border-error` derived from text tokens; `--shadow-md:8px 8px 0 rgba(17,17,17,.85)`; `--blind-stripes` ink-tinted at ~.07 alpha
- dark: (default in `:root`, canonical noir, localStorage key `film-noir-theme`) `--bg-primary:#111111`; `--bg-secondary:#1b1b1b`; `--bg-tertiary:#292929`; `--text-primary:#f5eedc`; `--text-secondary:#c9c0ac`; `--primary:#e8dfc9`; `--secondary:#78736a`; `--accent:#bb342f` (evidence red); `--text-success:#9db98a`; `--text-error:#e06058`; `--border-default:rgba(245,238,220,.3)`; `--border-success`/`--border-error` derived from text tokens; `--shadow-md:8px 8px 0 #050505`; `--blind-stripes` repeating-linear-gradient 145deg cream-tinted; `--spotlight` radial-gradient hard light pool
- shape: `--radius-sm:0`; `--radius-md:2px`; `--radius-lg:4px`; `--radius-pill:999px`; `--shadow-sm`: 1px theme-tinted ring; `--spacing-gap:16px` (optional `--space-*` scale); `--z-nav:5`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(.2,.8,.2,1)`; optional subtle spotlight flicker animation (disabled under reduced motion)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'`; `--font-display:'Playfair Display'`; `--font-mono:'Courier Prime'`; optional `'Special Elite'` for rubber-stamp labels ("CONFIDENTIAL", "EXHIBIT A"); replaces Arial/Georgia/'Courier New'
- scale: fluid `clamp()` up to `--text-5xl` (hero `h1` line-height ~1.05)
- icons: Google Material Symbols (Outlined variable font); `folder_off`, `progress_activity`, `close`, `expand_more`, `check`, sun/moon

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--accent` bg, cream text, uppercase, `letter-spacing:.08em`), `.btn--secondary` (`--bg-tertiary`, cream border), `.btn--ghost` (text link w/ red evidence-mark underline), `.btn--danger`; hover `translateY(-2px)` permitted; active `scale(0.97)` (overrides `translateY(0)`); focus `outline:3px solid var(--accent); outline-offset:3px`; loading `[aria-busy="true"]` CSS spinner or rotating `progress_activity`
- card: `--bg-secondary`, 1px `--border-default`, hard `--shadow-md`, `--radius-md`; `:focus-within` border `--accent`; `.card--skeleton`, `.card--empty` (`folder_off`)
- other: `.grid` rebuilt as wrapping flex row (`flex:1 1 260px`); BEM exclusively (`.nav__link`, `.btn--primary`, `.card--featured`, `.input-group__error`); Tailwind `@layer`/`@apply` or clean custom CSS mapped to CSS vars; modal required (`role="dialog"`, `--z-modal`, backdrop blur + solid fallback, `close` icon)

## SECTIONS
- header: sticky (`--z-nav`); `--font-display` wordmark w/ red evidence-mark period, `--text-secondary` -> `--text-primary` links, theme toggle, compact CTA
- hero: Saul Bass title (`--font-display` `clamp()` up to `--text-5xl`, one word w/ red evidence-mark underline), mono kicker ("CASE NO. 1947 - CONFIDENTIAL" style), muted subcopy, `.btn--primary` + `.btn--ghost`; fixed `body::before` `--blind-stripes` overlay (`pointer-events:none`), `--spotlight` pool, 1-2 blurred CSS smoke radial-gradients (`filter:blur()`, `aria-hidden`); content `z-index:1`
- features: 3 cards in wrapping flex row; mono `EXHIBIT A/B/C` label, Material icon, `--font-display` heading, muted copy
- how_it_works: 3 steps as case-file procedure; mono `STEP 01-03` in `--accent`, horizontal connecting rule (vertical mobile), icon + title + copy
- testimonials: 2-3 witness-statement quotes in `--font-mono`, oversized `::before` opening quote in `--font-display`, muted attribution, hard-shadow card
- pricing: 3 tiers in wrapping flex row; middle `.card--featured` (accent border, hard shadow, "MOST WANTED" badge w/ 4px accent left border); `--font-display` price + mono currency; `check` lists; featured `.btn--primary`, others `.btn--secondary`; "Read the fine print" opens typed case-file terms modal
- faq: 4-6 items under mono case-label header; `grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg, border/type shifts on open
- cta: full-bleed band w/ `--blind-stripes` + `--spotlight`, `--font-display` headline, `.input-group` (mono uppercase small `<label>`) email form -> loading -> "Case closed - watch your inbox"
- footer: wrapping flex link groups (Product, Company, Legal), red evidence divider, mono small print, "Back to top" smooth-scroll link

## DO / DONT
- do: enforce BEM throughout; include fine-print modal; keep sharp corners (`0`-`4px`) and hard offset shadows (`8px 8px 0`)
- dont: use `#ffffff`, system fonts from reference sheet, `translateY(0)` active state, real film titles/trademarks, or unmapped utilities
