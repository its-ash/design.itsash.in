# THEME: Maracatu Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage tech landing page art-directed by Pernambuco Maracatu percussion culture; rhythmic, bold, energetic; "Afro-Brazilian Tradition, Digitized"; alternating large/small blocks like a percussion line, drum-beat pulses, banner/flag shapes, 3px ornamental gold borders
- brand: English copy (proper nouns Maracatu, Pernambuco, baque allowed); real product, features, steps, realistic testimonials, 3 pricing tiers, 5-6 FAQs

## TOKENS
- dark: default in `:root`; `--primary:#C41E3A` (Intense Red); `--secondary:#DAA520` (Imperial Gold); `--accent-royal:#002FA7`; `--accent-purple:#6A0DAD`; `--accent-green:#009B3A`; `--accent-orange:#FF4500`; `--bg-primary:#0D0D0D`; `--bg-secondary:#1A1618`; `--text-primary:#FFFFFF`; `--text-secondary` (light warm gray `>=4.5:1`); `--text-success`/`--border-success:#009B3A`; `--text-error`/`--border-error:#FF4500`; `--border-default` (translucent gold); `--border-gold:#DAA520`; `--border-gold-width:3px`
- light: `[data-theme="light"]` / `.light` on `<html>`; `--bg-primary:#F6EEDD` (warm ivory/cream, never pure white); `--bg-secondary:#FEFEFE`; `--text-primary:#141414`; `--text-secondary` (warm dark gray `>=4.5:1`); darkened `--text-error` orange (`>=4.5:1`); translucent near-black `--border-default`; saturated brand hues kept; `localStorage` key `maracatu-tech-theme`, **defaults to dark on first visit** (overrides `prefers-color-scheme` fallback)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-glow:0 0 20px rgba(218,165,32,0.3)`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast` (fixed theme toggle uses highest); breakpoints `~480/768/1024px`
- motion: `--transition-fast` (`~150ms`), `--transition-normal` (`~300ms`), `--ease-standard`, `--pulse-duration:2s`; `.pulse` concentric circles/dots `2s ease-in-out infinite` with staggered `0s`/`0.5s`/`1s` delays; `prefers-reduced-motion` disables pulse, transform, height animations, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-heading:'Bebas Neue','Oswald',sans-serif`; `--font-body:'Roboto',sans-serif`
- scale: `--tracking-wide:0.15em`; headings, eyebrows, buttons, badges, labels uppercase `--font-heading` + `0.15em` tracking; body paragraphs normal sentence-case `--font-body` (never all-caps)
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `check_circle`, opening-quote, rotating `45deg` add/close/plus, social icons)

## COMPONENT OVERRIDES
- btn: uppercase `--font-heading` + `--tracking-wide`; `.btn--primary` (`#C41E3A` bg, `#FFFFFF` text), `.btn--gold` (`#DAA520` bg, `#0D0D0D` text), `.btn--outline` (transparent, 3px gold border; gold text on dark, near-black on light); hover brightness + `--shadow-glow`; distinct gold `focus-visible` ring; `.is-loading` -> `.is-success`/`.is-error` lifecycle with `aria-live="polite"`
- card: `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; `.card--gold` 3px `--border-gold` + `--shadow-glow`; hover lift + glow (desktop pointers only); `.card--skeleton` + `.card--empty` CSS defined even if unused
- other: `.theme-toggle` fixed top-right, highest z-index, circular `>=44px`, 3px gold border, hover glow, `dark_mode`/`light_mode`; `.pattern-tribal--zigzag` & `.pattern-tribal--rays` (`repeating-linear-gradient`/`repeating-conic-gradient`, low opacity); `.rhythm-strip` repeating-gradient divider; `clip-path` banner/flag ribbons; CSS cross-hatch/fabric texture; visually hidden `aria-live="polite"` region

## SECTIONS
- header: none (fixed `.theme-toggle` top-right + skip link to `main`); each section opens with gold uppercase eyebrow, Bebas Neue `h2`, short Roboto intro
- hero: full-viewport dark stage (`min-height`), `--bg-primary` + low-opacity tribal pattern + radial gold/red glow; eyebrow, oversized Bebas Neue `h1` (`clamp(3rem,...,6rem)`, one gold/gradient-highlighted keyword), Roboto subheadline, `.btn--primary` + `.btn--outline`; `.pulse` drums, `clip-path` ribbons, 3px gold frames; closes with `.rhythm-strip`
- features: 3 `.card`s with 3px gold-bordered Material Symbol badges; desktop rhythmic staggered vertical offsets or wider center card (mobile stacked)
- how_it_works: steps `01`/`02`/`03` with oversized gold Bebas Neue numerals, `h3` + copy; desktop horizontal alternating alignment connected by dashed gold line (mobile vertical with left line)
- testimonials: 3 `.card`s with opening-quote Material Symbol, quote, gold-bordered CSS initials avatar, name + role; desktop staggered/offset (mobile stacked)
- pricing: 3 `.card`s; middle `.card--gold` ("Most Popular" uppercase gold badge + dark text, 3px gold border, `--shadow-glow`); Bebas Neue price + billing period, `check_circle` list, CTA (featured `.btn--gold`/`.btn--primary`, others `.btn--outline`) running `default -> .is-loading -> .is-success -> revert`
- faq: 5-6 `.faq__item` accordions inside a gold-bordered container; trigger symbol rotates `45deg`; `grid-template-rows:0fr->1fr`
- cta: full-width deep-red -> royal-blue (optional purple midpoint) gradient + tribal pattern + 3px gold top/bottom borders; Bebas Neue headline, subline, `.btn--gold` running loading -> success lifecycle
- footer: `--bg-primary` + top `.rhythm-strip`; 4 desktop columns (brand + 3 `<nav aria-label>` link groups: Product, Company, Support); gold-bordered circular Material Symbol social links (`aria-label`); dynamic copyright year + small print

## DO / DONT
- do: hand-authored custom CSS in `style.css` (or `@layer`/`@apply` mapped to tokens); white text on red/blue/gold surfaces; dark-first on initial load; BEM throughout
- dont: add forms, inputs, modals, destructive actions, external libs, or analytics; red text on black for body copy; all-caps body copy; inline CSS/scripts/SVGs, local icons, emojis, images, lorem ipsum
