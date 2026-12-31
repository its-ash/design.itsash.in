# THEME: Arctic Forsythia Premium
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Fresh Minimal & Luminous (2020s Scandinavian Minimal); airy, bright, spacious, crisp; generous white space, crisp 1px borders, luminous Forsythia yellow pops on cool neutrals, Mystic Mint card surfaces, minimal 2-4px blur shadows, smooth 250ms transitions
- brand: one coherent fictional premium SaaS product (e.g., work-management/analytics); English marketing copy; no external images or SVGs (pure CSS geometric visuals)

## TOKENS
- light: `:root`; `--primary: #FFC801` (Forsythia Yellow, primary CTA); `--on-primary: #172B36`; `--secondary: #FF9932` (Deep Saffron, secondary CTA); `--on-secondary: #172B36`; `--bg-primary: #F1F6F4` (Arctic Powder); `--bg-secondary: #D9E8E2` (Mystic Mint); `--bg-inverse: #114C5A` (Nocturnal Teal, Final CTA); `--bg-footer: #172B36` (Oceanic Noir); `--text-primary: #172B36`; `--text-heading: #114C5A`; `--text-secondary: #52707D`; `--text-success: #1E7A46`; `--text-error: #B3261E`; `--text-on-inverse: #F1F6F4`; `--text-on-inverse-muted: #CFE3DC`; `--border-default: rgba(17, 76, 90, 0.1)`; `--border-strong: rgba(17, 76, 90, 0.28)`; `--border-success: #1E7A46`; `--border-error: #B3261E`; `--focus-ring: #114C5A`; `#FEFEFE` for near-white surfaces (never `#FFFFFF`)
- dark: duplicated under `@media (prefers-color-scheme: dark) { :root:not(.light) }` and `:root.dark`; `--bg-primary: #172B36`; `--bg-secondary: #114C5A`; `--bg-footer: #0E1E28`; `--text-primary: #F1F6F4`; `--text-heading: #F1F6F4`; `--text-secondary: #A9C6BF`; `--text-success: #6FCF97`; `--text-error: #FF8A80`; `--border-default: rgba(217, 232, 226, 0.16)`; `--border-strong: rgba(217, 232, 226, 0.35)`; `--border-success: #6FCF97`; `--border-error: #FF8A80`; `--focus-ring: #FFC801`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.25)`; `--shadow-md: 0 4px 12px rgba(0,0,0,0.35)`; `--primary`, `--secondary`, `--on-*`, `--bg-inverse`, `--text-on-inverse*` unchanged
- shape: `--radius-sm: 6px`, `--radius-md: 8px`, `--radius-lg: 16px`, `--radius-pill: 999px`; light `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.04)`, `--shadow-md: 0 4px 12px rgba(23, 43, 54, 0.08)`; `--spacing-gap: 1.5rem`; `.container` max-width `1140px`, `padding-inline: clamp(1rem, 5vw, 2rem)`; `--z-header: 500`, `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms ease`, `--transition-normal: 250ms ease`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional `IntersectionObserver` scroll-reveal adding `.is-visible` (content visible without JS, disabled under reduced-motion)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400/500/600/700, `--font-base`) + `Outfit` (500/600/700/800, `--font-display`)
- scale: `h1` `clamp(2.25rem, 5vw, 3.5rem)`, `h2` `clamp(1.75rem, 3.5vw, 2.5rem)`, body `1rem`/1.6; slightly tight letter-spacing on display headings
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); filled variants (stars) via utility `font-variation-settings: 'FILL' 1`; `dark_mode`, `light_mode`, `menu`, `close`, `bolt`, `insights`, `shield`, `format_quote`, `star`, `check_circle`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn` `inline-flex`, pill radius, min-height 44px, `0.75rem 1.5rem`, weight 600; `.btn--primary` (`--primary`/`--on-primary`), `.btn--secondary` (`--secondary`/`--on-secondary`), `.btn--ghost` (1px `--border-strong`, `--text-heading`, hover `--bg-secondary`), `.btn--danger` (error tokens); `:focus-visible` `2px solid var(--focus-ring)` offset 2px; active `scale(0.97)`
- card: `.card` `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `clamp(1.5rem, 3vw, 2rem)` padding, `--shadow-sm`; hover `translateY(-2px)`, `--shadow-md`, `--border-strong`; focus-within border `--primary`; `.skeleton` shimmer keyframe + empty-state pattern
- other: hand-written custom CSS in `style.css` (no CSS framework); strict BEM (`block__element--modifier`); shared `.section-head` (small-caps `--text-heading` kicker, `h2`, centered `--text-secondary` intro)

## SECTIONS
- header: sticky (`--z-header`), semi-transparent `--bg-primary` + `blur(8px)`, 1px bottom border; `Outfit` 700 wordmark + yellow dot accent; links (Features, How It Works, Pricing, FAQ) with yellow hover underline and `scroll-margin-top`; 44x44px theme toggle (`aria-live="polite"` announcer) + `.btn--primary` "Get Started"; mobile `<768px` drawer (`--z-dropdown`)
- hero: 2-col flex `>=1024px`, stacked below; eyebrow pill (mint bg, teal text, uppercase, Material icon), `h1` with one word highlighted by CSS yellow marker gradient behind text, `--text-secondary` subheadline (`max-width: 36rem`), `.btn--primary` "Start Free Trial" + `.btn--ghost` "See How It Works", 3 compact stats ("10k+ teams", "99.9% uptime", "4.9 rating" with filled `star` icon); right visual: pure-CSS geometric dashboard cluster (rounded rects/circles in Mystic Mint, Forsythia Yellow, Nocturnal Teal + floating mini stat card, `aria-hidden`, simplified/hidden `<640px`)
- features: `.section-head` + 3 `.card`s (`flex: 1 1 260px`), 48px icon chip (`--radius-md`, `--primary` bg, `--on-primary` icon e.g. `bolt`, `insights`, `shield`), `h3`, description
- how_it_works: 3 steps with 1px horizontal/vertical pseudo-element connector line, `Outfit` yellow circle number badges (`01`/`02`/`03`, `--on-primary` text), Material icon, `h3`, copy
- testimonials: 3 `.card`s with yellow `format_quote`, 5 filled `star` icons (+ sr-only "Rated 5 out of 5"), quote, 1px divider, 44px initials avatar (`--bg-inverse`/`--text-on-inverse`), name (weight 600) + role (`--text-secondary`)
- pricing: 3 tiers with `check_circle` (success-colored) feature lists; middle "Pro" tier highlighted: absolute "Most Popular" yellow pill (`--on-primary`, 700) overlapping top border, `#FEFEFE` light / `#155064` lifted teal dark bg, 2px `--primary` border, `--shadow-md`, `translateY(-8px)` desktop, `.btn--primary` CTA (others `.btn--ghost`)
- faq: centered `max-width: 760px`, 5-6 Q&As; `h3 > button.faq__question` + rotating 180deg `expand_more`; `grid-template-rows: 0fr` to `1fr` CSS transition
- cta: full-bleed `--bg-inverse` (`#114C5A`) in both themes; `--text-on-inverse` heading + `--text-on-inverse-muted` subtext; decorative yellow circles via pseudo-elements (`aria-hidden`); `clamp(4rem, 8vw, 6rem)` padding; large `.btn--primary`
- footer: `--bg-footer` (`#172B36` light / `#0E1E28` dark), `--text-on-inverse*` in both themes; light logo variant, blurb, 44px Material social buttons, 2-3 link columns (Product, Company, Resources); bottom bar with dynamic year copyright + Privacy/Terms (hover `--primary` + underline)

## DO / DONT
- do: always pair `#FFC801`/`#FF9932` fills with `--on-primary`/`--on-secondary` (`#172B36`) dark text; use `#FEFEFE` for near-white surfaces; apply dark tokens under both `@media (prefers-color-scheme: dark) { :root:not(.light) }` and `:root.dark`
- dont: place white text on yellow or saffron; use `#FFFFFF`, CSS frameworks, inline SVGs, emojis, or external images
