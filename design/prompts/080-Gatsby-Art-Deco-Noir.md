# THEME: Gatsby Art Deco Noir
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Roaring 20s, Great Gatsby, black-and-gold luxury, sophisticated, opulent, dramatic noir chiaroscuro, geometric patterns, ornate borders, polished gold-leaf text, sunburst/fan motifs
- brand: "The Gilded Hour", an exclusive private members' club; luxury-editorial English copy across all sections; no lorem ipsum

## TOKENS
- light: none (Dark-Only native theme: omit light palette, theme toggle, `localStorage` persistence, and OS scheme token swaps; render identically dark under both `prefers-color-scheme`)
- dark: `:root` native noir; `--primary: #D4AF37` (metallic gold); `--secondary: #C5A059` (gold foil); `--bg-primary: #050507` (noir backdrop); `--bg-secondary: #101010` (velvet black); `--text-primary: #F2E6CF` (cream); `--text-secondary: #C5A059` (gold foil); `--text-success: #9CBF8B` (champagne jade); `--text-error: #D96459` (softened crimson); `--border-default: #D4AF37` (2px ornate frames); `--border-subtle: rgba(212, 175, 55, 0.35)`; `--border-error: #D96459`; `--border-success: #9CBF8B`; `--champagne: #F7E7CE`; `--gradient-noir: linear-gradient(135deg, #050507 0%, #101010 100%)`; `--gradient-gold: linear-gradient(135deg, #F7E7CE 0%, #D4AF37 38%, #C5A059 62%, #D4AF37 100%)`; contrast: dark bg pairs with `--text-primary`/`--text-secondary`/`--champagne`, metallic gold pairs only with `#050507`
- shape: `--radius-sm: 0` (sharp art deco corners; never exceed `--radius-lg`); `--radius-md: 2px`; `--radius-lg: 4px`; `--shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.55)`; `--shadow-md: 0 12px 40px rgba(0, 0, 0, 0.65), 0 0 28px rgba(212, 175, 55, 0.14)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Playfair Display', Georgia, serif`; `--font-display: 'Playfair Display', Georgia, serif` (weights 400-900, italic); `--font-label: 'Jost', sans-serif` (uppercase, letter-spaced eyebrows/nav/buttons); gold-leaf text via `background: var(--gradient-gold); -webkit-background-clip: text; background-clip: text; color: transparent` with solid `--primary` fallback
- scale: hero `h1` `clamp(2.75rem, 6vw, 5.5rem)`, body subcopy max ~60ch
- icons: Google Material Symbols (Outlined) exclusively; features `diamond`/`wine_bar`/`nightlife`, rating `star`, pricing `check`, accordion `expand_more`, mobile nav `menu`/`close`, loading `progress_activity`, feedback `check`/`error`, footer `mail`/`forum`/`rss_feed`/`share`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-gold` fill, `#050507` text), `.btn--outline` (transparent, `2px solid var(--border-default)`, gold text), `.btn--danger` (crimson `--text-error`); `--font-label` uppercase tracked; hover adds `--shadow-md` gold glow + `::after` metallic sheen sweep (disabled under reduced motion); focus `outline: 2px solid var(--primary); outline-offset: 3px`; states `.is-loading`, `.is-success`, `.is-error`
- card: `.card` on `--bg-secondary`; `2px solid var(--border-default)` on ornate cards (features, featured pricing) or `1px solid var(--border-subtle)` on quieter cards (testimonials); `--radius-md`; hover `translateY(-2px)` + `--shadow-md` + brighter border; `.skeleton` shimmer + `.card--empty` defined
- other: clean custom CSS in `@layer tokens, base, layout, components, utilities`; BEM naming with `.is-*` transient states (`.is-open`, `.is-invalid`, `.is-loading`, `.is-scrolled`); all deco motifs (sunburst rays, fan patterns, diamond nodes, stepped frames, chevron dividers) built in pure CSS (`repeating-conic-gradient`, `conic-gradient`, `repeating-linear-gradient`, pseudo-elements, rotated squares, `clip-path`, decorative `aria-hidden="true"` spans/divs); smooth scroll + `scroll-padding-top` guarded by reduced motion; no modal

## SECTIONS
- header: fixed `--z-dropdown`, transparent at top, gains `rgba(5,5,7,0.92)` + `1px solid var(--border-subtle)` bottom edge on `.is-scrolled`; gradient-gold "The Gilded Hour" left, `--font-label` nav with `::after` `scaleX(0->1)` gold underline, `.btn--outline` CTA right; <768px collapses behind `menu`/`close` drawer
- hero: `min-height: 100svh` centered; body `--gradient-noir` + top-center `radial-gradient` gold glow + subtle `repeating-conic-gradient` sunburst fan + chiaroscuro edge vignette; inset double-line gold frame (`2px solid var(--border-default)` outer, `1px solid var(--border-subtle)` inner) with rotated-square corner diamonds; tracked gold eyebrow with flanking gradient lines, `h1` with gold-leaf phrase, `--text-secondary` subcopy, `.btn--primary` "Request an Invitation" + `.btn--outline` "Explore the Club", bouncing scroll cue
- features: `.section-head` (gold eyebrow, `h2` with gold-leaf word, subcopy); 3 `.card` items with gold Material icons inside rotated-45deg diamond frames (icon counter-rotated)
- how_it_works: 3 `.step` items with Roman numerals `I` / `II` / `III` in `--font-display` inside gold circles/diamonds, joined on desktop by horizontal gold gradient connector with central diamond nodes (`::after`) and vertical line on mobile
- testimonials: 3 `.card--quote` items with oversized `::before` gold `"` glyph, 5 filled `star` icons + sr-only "Rated 5 out of 5", italic `--font-display` quote, era-flavored fictional names in gold `--font-label` caps + role
- pricing: 3 `.card--pricing` tiers: The Salon, The Speakeasy (featured: `2px solid var(--border-default)` + gradient-gold border, "Most Popular" `--gradient-gold` badge with `#050507` text, `.btn--primary`), The Penthouse; other CTAs `.btn--outline`; large `--font-display` champagne-gradient price + `/month`, gold `check` lists, footnote below grid
- faq: centered max ~800px column, 5-6 items (`1px solid var(--border-subtle)`); single-open accordion (`grid-template-rows: 0fr -> 1fr`), `expand_more` rotates 180deg
- cta: full-bleed band with `repeating-conic-gradient` sunburst rays, radial gold glow, ornate double-line top/bottom borders + chevron strip; `.input-group` email capture -> `.is-invalid` error or `.is-loading` (~900ms) -> `.is-success` "Your invitation request has been received."
- footer: `repeating-linear-gradient` chevron/diamond top border + `1px solid var(--border-subtle)`; brand column + Material social buttons + 2-3 link columns (Club, Company, Legal) hovering to `--champagne` + underline; dynamic JS copyright year + era closing line

## DO / DONT
- do: enforce identical dark-only rendering under both OS color schemes; clip decorative glows against horizontal overflow; pair `--gradient-gold`/`--primary` fills exclusively with `#050507` text; disable transforms, sheens, bounces, and ray animations under `prefers-reduced-motion: reduce`
- dont: add a light palette, theme toggle, or `localStorage` switch; use `#ffffff` (if near-white ever needed, use `#fefefe`); use inline SVGs, images, or local icon files; exceed `--radius-lg` (`4px`)
