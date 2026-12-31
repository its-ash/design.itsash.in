# THEME: SpaceX Cinematic Void
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-only 100vh aerospace void (2024-2026); full-viewport monochrome photography fading into `#000000`; universal CSS uppercase + positive tracking; industrial DIN type; single ghost pill button language; zero shadows, zero boxed cards
- brand: original fictional commercial spaceflight/orbital tech company; English copy (`<=3`-line paragraphs due to all-caps); never copy SpaceX assets, trademarks, or real copy

## TOKENS
- light: dark-only theme exception (map `@media (prefers-color-scheme: light)` to dark `:root`; no light palette, no theme toggle, no `localStorage` persistence); if any light surface ever introduced use `#fefefe` + dark text
- dark: `:root` canonical: `--primary:#f0f0fa` (Spectral White); `--secondary:rgba(240,240,250,0.65)`; `--bg-primary:#000000` (Space Black); `--bg-secondary:#0a0a10`; `--text-primary:#f0f0fa`; `--text-secondary:rgba(240,240,250,0.65)`; `--text-success:#4ade80`; `--text-error:#ff6b6b`; `--border-default:rgba(240,240,250,0.2)`; `--border-success:rgba(74,222,128,0.6)`; `--border-error:rgba(255,107,107,0.6)`; `--ghost-surface:rgba(240,240,250,0.1)`; `--ghost-surface-hover:rgba(240,240,250,0.2)`; `--ghost-border:rgba(240,240,250,0.35)`; `--overlay:rgba(0,0,0,0.5)`; `--white-100:#ffffff` (accent/emphasis only)
- shape: `--radius-sm:0`; `--radius-md:0`; `--radius-lg:32px` (reserved for ghost button language + featured pricing tier exception only; `.btn--loading` spinner exempt `50%`); `--shadow-sm:none`; `--shadow-md:none` (hard constraint: zero `box-shadow` or `text-shadow` anywhere); `--spacing-gap:1.5rem`; `.container` `max-width:72rem; padding-inline:clamp(1.25rem,5vw,3rem)`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.16,1,0.3,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; CSS `@layer reset, base, layout, components`; `overflow-x:clip` + `scroll-padding-top:5rem` on `html`; IntersectionObserver `.reveal` gated behind `.js` class so visible without JS

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Barlow` (`400;500;600;700`, `--font-base:'D-DIN','Barlow',Arial,Verdana,sans-serif`; Barlow substitutes locally-absent D-DIN); `text-transform:uppercase` on `body` (never hardcode caps in HTML)
- scale: `--tracking-display:0.96px`; `--tracking-nav:1.17px`; `--tracking-body:0.96px`; `--lh-display:1.00`; `--lh-body:1.6`; hero `h1` `clamp(2.25rem,6vw,3rem)` (48px max), 700, `max-width:20ch`; scene `h2` `clamp(1.75rem,4vw,2.5rem)`, 700; kicker `0.75rem`
- icons: Google Material Symbols Outlined (`rocket_launch`, `satellite_alt`, `public`, `bolt`, `precision_manufacturing`, `shield`, `check`, `add`, `close`, `menu`, `format_quote`, `keyboard_arrow_down`, `arrow_forward`, `check_circle`, `error`)

## COMPONENT OVERRIDES
- btn: single `.btn` ghost style reused for all CTAs: `0.95rem 2.25rem`, `--ghost-surface`, `1px solid var(--ghost-border)`, `--radius-lg` (32px), 600, `0.9rem`, `--tracking-nav`; hover `--ghost-surface-hover`, border `rgba(240,240,250,0.6)`, `--white-100`; `:focus-visible` `outline:2px solid var(--primary); outline-offset:3px` (never `box-shadow`); active `scale(0.97)`; `.btn--loading` fixed `min-width` + `50%` spinner `::after`; `.btn--success`/`.btn--error` + `aria-live`
- card: ZERO-CARD rule (no boxes/surfaces/shadows on features, steps, testimonials, outer pricing tiers); only featured middle pricing tier reuses ghost surface + border + 32px radius
- other: `.scene` (`min-height:100vh`/`100svh`, `padding-block:clamp(6rem,12vh,9rem)`), `.scene--media::before` `linear-gradient(180deg, var(--overlay) 0%, rgba(0,0,0,0.35) 50%, #000000 100%)` over `https://picsum.photos/seed/<unique-seed>/1920/1080?grayscale`; excluded components: NO forms, inputs, modals, toasts, carousels, search, or auth

## SECTIONS
- header: fixed top, transparent gaining bottom hairline on scroll (`--z-dropdown`); 700 tracked wordmark; `0.8rem` nav links (`--text-secondary` -> `--white-100` underline offset); mobile `menu` opens centered full-viewport overlay (`gap:2rem`, `1.25rem` links, body scroll lock, focus return)
- hero: `.scene--media`; kicker, `h1` (`20ch`), `--text-secondary` subline (`60ch`), single ghost CTA, bottom-center scroll cue ("SCROLL" + `keyboard_arrow_down`, gentle bounce, `aria-hidden`)
- features: void scene; 3 containerless columns in `.feature-grid` (`align-items:stretch` for full-height `1px solid var(--border-default)` left hairlines, top hairlines mobile); `01`/`02`/`03` numeral, Material icon, `h3`, short paragraph
- how_it_works: `.scene--media`; 3 steps with hairline dividers, huge numerals `clamp(3rem,6vw,4.5rem)` 700 low-opacity spectral, title, description
- testimonials: `.scene--media`; 3 containerless quotes with hairline dividers, `format_quote` icon, `1.05-1.25rem` 500 quote, 600 author, `--text-secondary` role
- pricing: void scene; 3 `stretch` columns: outer tiers containerless with hairlines (`clamp(2rem,4vw,3rem)` 700 price, `check` list, ghost CTA -> `#cta`); middle featured tier uses ghost surface/border/`32px` radius + "RECOMMENDED" (`0.7rem`) badge
- faq: void scene; 5-6 native `<details class="faq-item">` with `summary` (`padding-block:1.5rem`, rotating `add` icon, hairline top borders + bottom on last item) and `[open]` fade/slide answer
- cta: `.scene--media`, centered column, hero-scale headline, 1 support line, larger ghost button + `arrow_forward`
- footer: compact auto-height exception (not 100vh), `border-top:1px solid var(--border-default)`; wordmark + 2-3 link cols (`0.75rem` `--tracking-nav`) + bottom bar with JS year + legal links

## DO / DONT
- do: use BEM (`.scene`, `.scene--media`, `.btn--loading`); rely on overlay gradient for photo contrast; keep `script.js` strictly to mobile menu, IntersectionObserver `.reveal` (with reduced-motion guard), and footer year
- dont: never use `box-shadow` or `text-shadow`, light mode or theme toggle, boxed feature/testimonial cards, uppercase HTML source text, or non-requested forms/inputs/modals/toasts/carousels
