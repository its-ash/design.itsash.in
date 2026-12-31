# THEME: Textile / Knit / Embroidery
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/texture`, craft heritage; warm tactile materiality, cozy, crafted; signature running-stitch dashed border + faint cross-hatch weave fill mandatory on every raised surface (cards, buttons, inputs, badges, panels)
- brand: small-batch knitwear studio in warm English craft-heritage voice (e.g. "Wren & Wool"); concrete copy, no lorem ipsum

## TOKENS
- light: `--color-bg:#efe6d8`; `--color-surface:#f7f1e6`; `--color-surface-strong:#ece0cd`; `--color-border:#c9b28c`; `--color-text:#3a2a20`; `--color-text-muted:#6b5744`; `--color-primary:#b5502f` (terracotta); `--color-accent:#4a6b4d` (sage); `--color-thread:#d9c299`; semantic aliases `--primary:var(--color-primary)`, `--secondary:var(--color-accent)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--text-success:#4a6b4d`, `--text-error:#a83226` (madder red), `--border-default:var(--color-border)`, `--border-success:#4a6b4d`, `--border-error:#a83226`; textures `--stitch-border:repeating-linear-gradient(90deg,var(--color-thread) 0 8px,transparent 8px 16px)`, `--weave-fill:repeating-linear-gradient(45deg,rgba(181,80,47,0.05) 0 6px,rgba(74,107,77,0.05) 6px 12px)`, `--stitch-dash:2px dashed var(--color-thread)`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme:dark) { :root:not(.light) }`, `localStorage` key `textile-theme`; warm espresso palette: `--color-bg:#221a12`; `--color-surface:#2c2218`; `--color-surface-strong:#382b1e`; `--color-border:#5c4830`; `--color-text:#f2e8d7`; `--color-text-muted:#c9b394`; `--color-primary:#d97e5b`; `--color-accent:#93b497`; `--color-thread:#d9c299`; `--text-success:#9dc3a1`; `--text-error:#f0a493`; `--border-success:#9dc3a1`; `--border-error:#f0a493`; `--shadow-sm:0 1px 3px rgba(0,0,0,0.40)`; `--shadow-md:0 4px 12px rgba(0,0,0,0.45)`; `--shadow-lg:0 10px 28px rgba(0,0,0,0.50)`; `--weave-fill:repeating-linear-gradient(45deg,rgba(217,126,91,0.08) 0 6px,rgba(147,180,151,0.08) 6px 12px)`; re-pair `.btn--primary` and `.badge` to dark text (e.g. `#2b160c` on `#d97e5b`)
- shape: `--radius-sm:6px`; `--radius-md:10px`; `--radius-lg:16px`; `--radius-pill:999px`; `--shadow-sm:0 1px 3px rgba(58,42,32,0.12)`; `--shadow-md:0 4px 12px rgba(58,42,32,0.16)`; `--shadow-lg:0 10px 28px rgba(58,42,32,0.20)`; `--space-1:4px`..`--space-24:96px`; `--spacing-gap:var(--space-6)`; `--z-dropdown:1000`; `--z-modal:1100` (reserved, no modal); `--z-toast:1200` (reserved)
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; `section { scroll-margin-top:5rem }`; disable transforms, animations, smooth scroll under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Fraunces` (`--font-display:'Fraunces','Georgia',serif`) for headlines, quotes, prices; `Quicksand` (`--font-sans:'Quicksand','Nunito',system-ui,sans-serif`) for body; `--font-mono:ui-monospace,monospace`; custom CSS only
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`
- icons: `Material Symbols Rounded` (`'FILL' 0,'wght' 500,'GRAD' 0,'opsz' 24`); `dark_mode`/`light_mode` (two CSS-toggled spans), `menu`, `star`, `gesture`, `spa`, `verified`, `check`, `error`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (terracotta + cream text + dashed lighter border; flips to `#2b160c` on `#d97e5b` in dark mode); `.btn--secondary` (surface + `--stitch-dash`); `.btn--danger` (`#a83226` light / `#f0a493` dark); `.btn--loading` rotating dashed-thread circle or animated Material symbol; focus `outline:2px solid var(--color-primary); outline-offset:3px`
- card: `--weave-fill` + `--stitch-border` + `--radius-lg` + `--shadow-md`; hover `translateY(-2px)` + `--shadow-lg` + stitch border shifts toward `--color-primary`; `.card--featured` accent stitch border + `--shadow-lg`; `.card--skeleton` & `.card--empty` defined in CSS
- other: `<details>`/`<summary>` FAQ accordion with `--stitch-dash` dividers, weave-fill when open, Quicksand 600 summary, rotating `expand_more`; zero modals; BEM throughout (`.nav__link`, `.hero__title`, `.card__icon`, `.pricing__card--featured`, `.faq__item`, `.footer__link`)

## SECTIONS
- header: sticky `.nav` with Fraunces wordmark, links (Features, How It Works, Testimonials, Pricing, FAQ), CSS-toggled theme button, "Shop Now" `.btn--primary` (anchors to Pricing); `<768px` collapses to `menu` dropdown (`--z-dropdown`)
- hero: 2-column flex: Left `.badge` ("Small-batch, Hand-finished"), Fraunces `h1` (e.g. "Knit by hand. Made to be lived in."), subcopy, "Shop the Collection" + "See How It's Made", trust line with `star` icons + text rating; Right pure-CSS woven visual (layered `repeating-linear-gradient` knit ribbing + `--weave-fill` cross-hatch + stitch-bordered `.card` yarn/stitch motif, no images/SVGs)
- features: 3 `.card`s with Material Symbol in stitched circular badge (`gesture` heritage patterns, `spa` natural fibers, `verified` stitched to last), Fraunces title, concrete copy
- how_it_works: 3 numbered stitched circles (embroidered-monogram feel) connected by `border-top:var(--stitch-dash)` (horizontal desktop, vertical mobile): Choose Your Pattern -> We Knit It by Hand -> It Ships with Care
- testimonials: 3 stitch-bordered cards with Fraunces italic quote, name + location, `star` icons + `"5/5"` text
- pricing: 3 tiers ("Starter Kit", "Maker's Club" `.card--featured` with "Most Loved" `.badge` & desktop elevation, "Atelier Custom"), Fraunces price, 4-5 `check` features, CTA
- faq: 5-6 `<details>`/`<summary>` Q&As (care, sizing, shipping, returns, fiber sourcing, gift wrapping)
- cta: full-width `--color-surface-strong` + `--weave-fill` + stitch border; newsletter form with full state machine (submit -> validate -> `.btn--loading` ~800ms -> `.btn--success` `aria-live` "You're on the list, first pattern lands Friday." or error)
- footer: flex column: brand blurb + social Material Symbols; link groups (Shop, Support, Company); bottom bar with current year + "Knitted slowly, shipped warmly."

## DO / DONT
- do: put running-stitch border + `--weave-fill` cross-hatch on every raised surface; preserve `--stitch-border`, `--weave-fill`, `--stitch-dash`; use `#fefefe` only if near-white is ever needed (canvas `#efe6d8`)
- dont: add modals, carousels, or scroll-reveal JS animations; use `#ffffff`, inline SVGs, emoji icons, or lorem ipsum; forget dark-mode text re-pairing on `.btn--primary`/`.badge`
