# THEME: Pink Script - After Hours
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nocturnal luxury, italic-serif, high-contrast, editorial (2020s design-studio era); magazine-cover terse, low copy density (<=25 words per section block), generous whitespace
- brand: invented coherent after-hours private creative studio/club (tone anchor: eyebrow "After hours, by invitation", headline "The night is *young*."); consistent across wordmark, hero, footer; English copy

## TOKENS
- dark ("Nocturne", default `:root`, `@media (prefers-color-scheme: dark)`, & `.dark`): `--bg-primary: #111111` (near-black canvas); `--bg-secondary: #E8E0D0` (pearl-cream panels); `--bg-ink: #060507` (header scrim, footer); `--text-primary: #F5EDF1`; `--text-secondary: #B7ABB4` (muted paper); `--text-on-paper: #060507`; `--text-on-accent: #060507`; `--primary: #ED3D8C` (hot pink); `--secondary: #FF66A8` (bright pink glows/hovers); `--pink-deep: #B81D67` (borders, pressed, gradients); `--text-success: #7FE0B0`; `--text-error: #FF9AA6`; `--border-default: rgba(245,237,241,0.14)`; `--border-success: #7FE0B0`; `--border-error: #FF9AA6`
- light ("Paper" variant, `html[data-theme="paper"]`): `--bg-primary: #F5EDF1`; `--bg-secondary: #FEFEFE` (never `#FFFFFF`); `--bg-ink: #F5EDF1`; `--text-primary: #060507`; `--text-secondary: #5C5461`; `--text-on-paper: #060507`; `--text-on-accent: #FEFEFE`; `--primary: #B81D67` (AA-safe deep pink); `--secondary: #ED3D8C`; `--pink-deep: #B81D67`; `--text-success: #1C7A50`; `--text-error: #C2183C`; `--border-default: rgba(6,5,7,0.16)`; `--border-success: #1C7A50`; `--border-error: #C2183C`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--spacing-gap: clamp(4rem, 8vw, 8rem)`; `--container: 72rem` (`width: min(100% - 2.5rem, var(--container))`); `--header-h`; `--z-dropdown: 20`; `--z-modal: 100`; `--z-toast: 200`; `--shadow-sm`; `--shadow-md`; `--shadow-glow: 0 0 48px rgba(237,61,140,0.22)`; editorial hairlines `border-bottom: 2px solid var(--primary)` (eyebrows, header underline, footer top border); canvas radial glow `radial-gradient(ellipse at 50% 0%, rgba(237,61,140,0.14), transparent 60%)` on Hero & Final CTA
- motion: `--transition-fast: 200ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; scroll reveal fade + 12px rise via IntersectionObserver, <=80ms stagger, 250ms (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Instrument Serif` (`font-style: italic`) -> `--font-display`; `Instrument Sans` (400, 500, 600) -> `--font-base`
- scale: hero h1 `clamp(3.25rem, 8vw, 7.5rem)`; section h2 `clamp(2.25rem, 5vw, 4rem)`; body `1rem`, line-height `1.6`; eyebrows uppercase, `0.75rem`, letter-spacing `0.14em`, `--text-secondary`; pink reserved for italic `<em>` display words, hairlines, and fills (never long-form body text)
- icons: Google Material Symbols Rounded (`FILL 0, wght 300, GRAD 0, opsz 24`); glyphs: `dark_mode`, `light_mode`, `menu`, `arrow_downward`, `check`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (pink fill + `--text-on-accent`), `.btn--ghost` (transparent, hairline border, hover -> pink border/text/glow), `.btn--paper` (for cream panels: ink fill + paper text), `.btn--danger` (crimson, distinct from brand pink in both modes); `:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; }`; active `scale(0.97)`
- card: `.card--paper` pearl-cream `--bg-secondary` "paper slide" panels on dark canvas with `--text-on-paper` text (surfaces flip per theme); hover `translateY(-2px)` + `--shadow-md` (or `--shadow-glow` on primary cards)
- other: Tailwind CSS utility engine via `@layer components` / `@apply` in `style.css` (fallback custom CSS if no build step), BEM-only classes in HTML; no modal on page; FAQ uses CSS grid-rows 250ms independent toggle (`expand_more` rotates 180deg); email capture ~900ms simulated loading -> check icon + confirmation without layout shift

## SECTIONS
- header: sticky; wordmark in `Instrument Serif` italic; links (Features, How It Works, Testimonials, Pricing, FAQ) with pink underline-grow hover; theme toggle (`aria-label` "Switch to Paper theme" / "Switch to Nocturne theme"); compact `.btn--primary` ("Request an invitation"); adds scrim + shadow after scroll
- hero: ~92vh flex-centered; radial pink canvas glow; eyebrow; h1 with one pink `<em>` accent word; <=16-word sub-line; `.btn--primary` + `.btn--ghost`; optional `arrow_downward` scroll cue
- features: eyebrow + italic h2; 3 `.card--paper` panels (1->3 cols): Material icon, serif italic title, 1-line sans body; hover lift + staggered reveal
- how_it_works: 3 steps with oversized `Instrument Serif` italic pink numerals `01 / 02 / 03`, sans step title + one-liner, connected by pseudo-element hairline (stacks vertically on mobile)
- testimonials: 3 large italic serif pull-quotes on cream cards (or 1 featured + 2 smaller), pink quotation mark accents, letterspaced sans caps attributions, subtle hover lift
- pricing: 3 `.card` tiers: italic serif name, large serif price + billing note, 3-4 features with `check` icons, CTA; middle tier featured (`--primary` fill, `--text-on-accent` text, "Most requested" badge, `--shadow-glow`); outer tiers use paper panels + `.btn--ghost`
- faq: eyebrow + italic h2; 4-5 items, answers <=30 words
- cta: full-bleed `--bg-ink` with radial pink glow; giant italic headline with pink accent; email `.input-group` + submit (inline desktop, stacked mobile)
- footer: `--bg-ink` full-bleed with `border-top: 2px solid var(--primary)`; wordmark + one-liner; 2-3 link columns (Explore / Company / Legal) in `nav[aria-label="Footer"]`; 44px Material icon social buttons; copyright

## DO / DONT
- do: default to dark Nocturne (`:root`) with on-palette Paper `#F5EDF1` light variant; maintain `clamp(4rem, 8vw, 8rem)` section rhythm and terse editorial copy
- dont: add a modal; use pink for long-form body text; let `.btn--danger` match brand pink; use `#FFFFFF`
