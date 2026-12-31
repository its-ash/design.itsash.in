# THEME: Deconstructivism (Graphic)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s-1990s brutalist/deconstructed graphic aesthetic (Cranbrook Academy, Emigre magazine, Edward Fella / Katherine McCoy); grid rejected, overlapping/tilted/colliding panels, fragmented/exploded typography, ambiguous reading paths
- brand: coherent design-studio/tool brand; English-only real marketing copy; `style.css` header comment crediting `Deconstructivism (Graphic) | 1980s-1990s | Cranbrook / Emigre influence`

## TOKENS
- light: `--primary: #ff2d1f`; `--secondary: #1c3fff`; `--bg-primary: #f0efe9` (never pure white); `--bg-secondary: #ffffff` (use `#fefefe` where near-white surface is needed); `--surface-strong: #e6e3d8`; `--text-primary: #16151a`; `--text-secondary: #4a4854`; `--text-success: #0f6b3a`; `--text-error: #ff2d1f`; `--border-default: #16151a`; `--border-error: #ff2d1f`; `--border-success: #0f6b3a`
- dark: `@media (prefers-color-scheme: dark)` & `.dark`; `--bg-primary: #16151a`; `--bg-secondary: #1e1d24`; `--surface-strong: #26242e`; `--text-primary: #f0efe9`; `--text-secondary: #b8b5c0`; `--border-default: #f0efe9`; keep `--primary: #ff2d1f` & `--secondary: #1c3fff` (use `#ffffff` text on `--primary`); swap hard shadow color to `var(--text-primary)` or light border-shadow; validate >=4.5:1 body contrast in both light & dark modes
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--radius-pill: 999px` (`.badge` pill only); `--shadow-sm: 3px 3px 0 var(--border-default)`; `--shadow-md: 6px 6px 0 var(--border-default)`; `--shadow-lg: 10px 10px 0 var(--border-default)`; `--spacing-gap: 24px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--tilt-a: -1.4deg`; `--tilt-b: 1.1deg`; `--collide-offset: -8px` (clamp `--collide-offset` to `0` on mobile; breakpoints ~768/480px)
- motion: `--transition-fast: .15s cubic-bezier(0.4, 0, 0.2, 1)`; `--transition-normal: .25s cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; reduced-motion disables tilts, transitions, transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts equivalents for Franklin Gothic, Univers, OCR A Std: `--font-base: 'Archivo', 'Franklin Gothic', system-ui, sans-serif`; `--font-display: 'Archivo Black', 'Univers', system-ui, sans-serif`; `--font-mono: 'Space Mono', 'OCR A Std', ui-monospace, monospace`
- scale: fluid `clamp()`; hero display `--font-display` at `--text-5xl`, uppercase, tight leading; never rotate text smaller than `--text-lg`; body copy, labels, prices, FAQ answers remain aligned and unrotated
- icons: Google Material Symbols only (`dark_mode`/`light_mode`, quote/avatar icons)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`; tilted, hard 2px border & hard shadow; hover `transform: rotate(0deg) translate(-2px,-2px)` + `--shadow-md`; focus `outline: 3px solid var(--secondary); outline-offset: 2px`; active translates back to origin; disabled `transform: none`
- card: `.card` (Features, Testimonials, Pricing); tilted (`--tilt-a`/`--tilt-b`, alternating via `:nth-of-type(2n)`), hard border, `--shadow-md`, negative `--collide-offset` overlap; hover `translateY(-2px)` + shadow shift; `:focus-within` border `--secondary`
- other: custom CSS + strict BEM (`.nav`, `.input`, `.badge`, `.section__`, `.card__title`, `.pricing__tier--featured`); `.input` straightens to `rotate(0deg)` + accent border on focus; native `<details>/<summary>` for FAQ (no JS); `script.js` strictly theme toggle + `localStorage` persistence ONLY (no other behavioral JS)

## SECTIONS
- header: tilted nav surfaces, deconstructivist-styled theme toggle (`dark_mode`/`light_mode`)
- hero: fragmented/exploded headline split across lines/mixed sizes with one word rotated/offset (e.g. `--primary` red word overlapping black text), mono annotation line, `.btn--primary` + secondary `.btn`, rotated `.badge`, overlapping tilted `--surface-strong` & `--bg-secondary` background panels
- features: 3 alternating tilted `.card`s colliding via `--collide-offset`
- how_it_works: 3 steps with oversized `--font-mono` numerals (`01 /`, `02 /`, `03 /`), staggered/overlapping on desktop, vertical stack on mobile
- testimonials: tilted cards with Material Symbol quote/avatar icon & mono attribution
- pricing: 3 tilted tiers; featured tier inverted (dark bg, light text, `--primary` badge), still tilted and colliding
- faq: native `<details>/<summary>` styled as tilted bordered panels; open state shifts border to `--secondary` and rotates to `0deg`
- cta: newsletter `.input` + submit with full validation/error/success feedback
- footer: flex col mobile / row desktop, secondary links, mono legal line, optional repeat theme toggle

## DO / DONT
- do: keep `--primary` & `--secondary` as collision accents (1-2 elements per section, large fills only on primary CTA & featured pricing tier); guard horizontal overflow from tilt/negative margins
- dont: use blur, gradients, rounded corners (except `.badge` pill), non-Google primary fonts, behavioral JS beyond theme toggle, or rotated text `< --text-lg`
