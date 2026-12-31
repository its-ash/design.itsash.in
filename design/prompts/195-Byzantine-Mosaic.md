# THEME: Byzantine Mosaic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 4th-15th century Cultural & Heritage; San Vitale / Hagia Sophia apse aesthetic; gold-ground shimmer, geometric tessellated borders, jewel tones (sapphire, emerald, ruby), hieratic frontal rigidity, warm luminous gold glow
- brand: English heritage-appropriate copy in a reverent voice (e.g., "Crafted in the tradition of the Eastern Roman Empire", "A treasury of glass and gold"); no placeholders for defined sections

## TOKENS
- dark: (default theme, deep sapphire night) `--primary: #d4af37` (gold); `--secondary: #7a1f3d` (ruby accent); `--bg-primary: #0d1b3d`; `--bg-secondary: #142a5c`; `--text-primary: #f5e6b8` (parchment gold); `--text-secondary: #c9b57a`; `--text-success: #7fd6a4`; `--text-error: #ff8f8f`; `--border-default: #caa036` (gold-ground); `--border-error: #ff8f8f`; `--border-success: #7fd6a4`; extended: `--color-surface-2: #1c3a7a`, `--color-emerald-tile: #1f6b4a`, `--color-gold-ground: #caa036`; signature effects: `--tesserae-gradient: linear-gradient(135deg, #caa036 0%, #d4af37 20%, #b8860b 40%, #d4af37 60%, #caa036 80%, #b8860b 100%)`, `--tile-grid: repeating-linear-gradient(45deg, rgba(0,0,0,0.12) 0 2px, transparent 2px 8px)`
- light: (`.light` class + `@media (prefers-color-scheme: light)` fallback) luminous gold-ground interpretation: `--bg-primary: #f2e3b3`; `--bg-secondary: #e8d49a`; `--text-primary: #1a2a4a`; `--text-secondary: #4a3d1a`; jewel accents retained; `#fefefe` only if near-white needed (never `#ffffff`)
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 0 2px 0 rgba(0,0,0,0.35)`; `--shadow-md: 0 0 20px rgba(212,175,55,0.40), 0 8px 20px rgba(0,0,0,0.45)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; layered `repeating-linear-gradient` tessellated borders or `.card::before` inset frame
- motion: `--transition-fast: .15s var(--ease-standard)`; `--transition-normal: .25s var(--ease-standard)`; `--ease-standard: cubic-bezier(0.3, 0, 0.2, 1)`; slow subtle `background-position` shimmer on gold-ground surfaces

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Cinzel', 'Cormorant Garamond', serif` (headings, wide letter-spacing evoking inscribed Greek capitals); `--font-base: 'Cormorant Garamond', serif` (body, generous line-height); Google Fonts `<link>`
- scale: hero display up to `--text-5xl` in Cinzel; italic Cormorant for testimonial quotes
- icons: Google Material Symbols (`menu`, `person`, `check`, `expand_more`, theme toggle icons)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--tesserae-gradient` gold surface paired with `#12100a` near-black text); hover glow-lift (`--shadow-md`), `:focus-visible` gold outline, `:active` `scale(0.97)`, CSS-only dimension-stable spinner, disabled `opacity: 0.45`
- card: `.card` with `::before` tessellated inset frame; hover `translateY(-2px)` + gold glow; `:focus-within` border highlight; `.card--skeleton` shimmer class
- other: plain semantic CSS (no framework), BEM (`.nav`, `.btn`, `.btn--primary`, `.card`, `.card__title`, `.input`, `.badge`, `.pricing__tier`, `.faq__item`, `.toast`); `.toast` (`--z-toast`, success/error variants, `aria-live="assertive"`)

## SECTIONS
- header: sticky `.nav`, sapphire surface, gold bottom border, `--tile-grid` texture, Cinzel logo wordmark, links, theme toggle, primary CTA; mobile `menu` hamburger flex-column dropdown
- hero: full-viewport `--tesserae-gradient` + `--tile-grid` slow shimmer field, geometric tessellated border frame, Cinzel `h1` (up to `--text-5xl`), muted gold subheadline, `.btn--primary` + `.btn`, subtle badge ("Est. Constantinople, 4th c." style)
- features: 3 `.card`s alternating sapphire (`--color-surface-2`), emerald (`--color-emerald-tile`), and ruby (`--secondary`) accents on borders/icons/badges; Material Symbol icon in circular gold medallion
- how_it_works: 3 steps with Cinzel Roman numerals (`I`, `II`, `III`) connected by gold tessellated rule; bordered panels with icon + copy
- testimonials: 3 rigid, frontal, symmetrical, centered figures (no rotation, formal hieratic composition): circular gold-ringed Material `person` medallion (no photos), name, role, italic Cormorant `blockquote`
- pricing: 3 `.pricing__tier` cards; middle `.pricing__tier--featured` with gold tesserae gradient border and slight elevation; Cinzel prices, Material `check` feature lists, CTA button
- faq: native `<details>`/`<summary>` (zero JS) styled as tessellated-border panels with rotating Material `expand_more` chevron
- cta: gold-ground shimmer panel mirroring Hero, centered flex, headline + `.btn--primary` + optional email `.input` with `.toast` feedback
- footer: sapphire surface, gold top border, multi-column secondary links, small print

## DO / DONT
- do: pair dark sapphire with `--text-primary`/`--text-secondary`, and gold-gradient surfaces with `#12100a`; keep testimonial figures frontal, centered, and unrotated; disable all animations under `prefers-reduced-motion`
- dont: no CSS framework; no JS for FAQ accordion; no JS beyond theme toggle, mobile nav, form validation, and toast; no pure `#ffffff`; no photos in Testimonials
