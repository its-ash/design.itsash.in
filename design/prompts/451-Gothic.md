# THEME: Gothic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark, mysterious, cathedral-inspired grandeur; obsidian black, blood red, stone grey, bone white, pointed arches (`clip-path:polygon(...)`), intricate tracery, drifting fog layers, eerie red glow, 600ms dramatic pacing
- brand: invented mysterious, grand gothic brand name; real English copy throughout; blackletter brand name in sticky header

## TOKENS
- light: alternate "Candlelit" theme via toggle (`localStorage`); parchment `#E8E0D0` backgrounds (never `#ffffff`; `#fefefe` only if unavoidable), Obsidian `#0B0B0B` text, Blood Red and Tarnished Gold accents preserved, softened fog/glow
- dark: canonical default in `:root` (mirrored in `.dark` + `@media (prefers-color-scheme: dark)`); `--primary:#8B0000` (Blood Red fills only), `--primary-hover:#A81818`, `--secondary:#8B7355` (Tarnished Gold accents/focus), `--bg-primary:#0B0B0B` (Obsidian), `--bg-secondary:#1A0A1A` (fog gradient endpoint), `--bg-elevated:#141014` (card surface), `--bg-accent:#2D0A3E` (Deep Purple featured tier), `--bg-alt:#0D1B2A` (Midnight Blue band), `--text-primary:#E8E0D0` (Bone White), `--text-secondary:#A8A08C` (Aged Bone, >=4.5:1 on obsidian), `--text-success:#8FA876` (`#4A5A3A` borders only), `--text-error:#C65656` (`#8B0000` fills only), `--border-default:#5A5A5A` (Stone Grey borders/ornaments only, NEVER body text), `--border-error:#8B0000`, `--border-success:#6E7F55`
- shape: `--radius-sm:0`, `--radius-md:2px`, `--radius-lg:4px` (shape from `clip-path`, not rounding); `--shadow-sm:0 2px 8px rgba(0,0,0,.6)`, `--shadow-md:0 8px 24px rgba(0,0,0,.7)`, `--glow-red:0 0 30px rgba(139,0,0,.2)`, `--glow-red-strong:0 0 42px rgba(139,0,0,.45)`, `--glow-text:0 0 10px rgba(139,0,0,.3)` (display headings only); `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; arch `clip-path:polygon(50% 0%,60% 2%,70% 5%,79% 10%,87% 16%,93% 24%,97% 33%,100% 42%,100% 100%,0% 100%,0% 42%,3% 33%,7% 24%,13% 16%,21% 10%,30% 5%,40% 2%)`; arch borders via two nested clipped elements (outer Stone Grey, inner inset ~3px surface color); glows on clipped elements via `filter:drop-shadow(...)` or unclipped wrapper
- motion: `--transition-fast:300ms ease`, `--transition-normal:600ms ease`, `--ease-standard:ease`; transition explicit properties rather than `all`; `prefers-reduced-motion` disables fog drift, glow pulses, lifts, spinner rotation, smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display:'UnifrakturMaguntia',serif` (blackletter, ONLY hero `<h1>` and section `<h2>`s) and `--font-base:'Cinzel',serif` (body, nav, buttons, labels, inputs; small-caps/letter-spacing for eyebrows/nav)
- scale: fluid `clamp()`, strict `h1 -> h2 -> h3`
- icons: Google Material Symbols exclusively (`church`, `castle`, `shield`, `key`, `auto_stories`, `nights_stay`, `candlelight`, `skull`, `expand_more`, `check`, `dark_mode`, `light_mode`); decorative inline-SVG exception ONLY for tracery and gargoyle/ornament figures (prefer CSS `background-image` SVG data-URIs for tracery; never `style="..."` on SVG)

## COMPONENT OVERRIDES
- btn: Tailwind layout/spacing utilities + `@layer components` BEM classes (`.hero__title`, `.card--arch`, `.pricing__tier`, `.faq__item`, `.input-group__error`); Cinzel uppercase, sharp corners, 2px solid border; `.btn--primary` (`#8B0000` fill, `#E8E0D0` text), `.btn--ghost` (Stone Grey -> Tarnished Gold border), `.btn--danger` distinct in both themes; hover brightness + `--glow-red`; focus-visible 2px Tarnished Gold ring; active `scale(0.97)`
- card: `.card` `--bg-elevated`, 2px Stone Grey border, sharp corners; `.card--arch` pointed-arch `clip-path`; hover `translateY(-2px)` + `filter:drop-shadow(...)` eerie glow; focus-within Tarnished Gold border
- other: `.input-group` flex col `align-items:stretch`, valid moss border + Material `check`, invalid blood border + `--text-error`; `.arch-frame` nested double-clipped cathedral window frame; FAQ accordion rotating `expand_more` over 600ms; optional modal with 600ms open/close at `--z-modal`

## SECTIONS
- header: sticky Obsidian bar, Stone Grey bottom border + thin tracery strip, blackletter brand, Cinzel links with gold underline, theme toggle, mobile hamburger (`--z-dropdown`); `scroll-margin-top` on sections
- hero: ~100vh; fog `linear-gradient(to bottom, #0B0B0B, #1A0A1A)` + slow-drifting layered radial-gradient fog pseudo-elements (contained to avoid overflow); cathedral `.arch-frame` around blackletter `<h1>` (`--glow-text`), Cinzel subheading, primary + ghost CTAs, flanking gargoyle ornaments (inline-SVG exception, hidden/rescaled on mobile), scroll cue
- features: eyebrow + blackletter `<h2>`, 3 `.card--arch` cards in flex row, Material Symbol in Tarnished Gold-ringed medallion
- how_it_works: Midnight Blue band (`--bg-alt`), 3 steps numbered `I` / `II` / `III` in Tarnished Gold, CSS-bg tracery dividers
- testimonials: 3 quotes in cathedral window frames, gold quote ornament, name + role, static grid
- pricing: 3 tiers; middle `.card--featured` with Deep Purple tint (`--bg-accent`), Blood Red border, `--glow-red`, Tarnished Gold "Most Coveted" badge, Material `check` lists, 1 CTA per tier
- faq: 5-6 accessible accordion items
- cta: arch-framed panel over fog & glow, email `.input-group` + `.btn--primary` with `aria-live` feedback
- footer: brand, secondary link columns (Product / Company / Legal), Material Symbol social icons, copyright, Stone Grey top border with tracery pattern

## DO / DONT
- do: build arch borders with nested clipped elements and clipped glows with `filter:drop-shadow(...)`; contain fog layers inside sections; restrict `UnifrakturMaguntia` to `<h1>` and `<h2>`
- dont: use `#5A5A5A` Stone Grey or raw `#8B0000` for body text; put `text-shadow` glow on body/buttons/inputs; put `style="..."` on SVGs; mix conventions outside BEM
