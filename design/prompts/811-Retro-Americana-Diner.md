# THEME: Retro Americana / Diner
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s revival, diner, rockabilly, chrome, red vinyl, checkerboard floors, neon signage, cherry red, cream, turquoise, nostalgic, wholesome, kitsch, Route 66 roadside soda-pop Americana
- brand: wholesome 1950s diner Americana copy ("made to order", "since 1957", "served with a smile", "Est. 1957"); English only; no external images (CSS monogram circles, CSS patterns, Material icons only); no modals

## TOKENS
- light: `--color-bg:#fdf6e3`; `--color-surface:#ffffff` (explicit spec exception; any new near-white surface must use `#fefefe`, never `#ffffff`); `--color-surface-strong:#fff8ea`; `--color-border:#1a1a1a`; `--color-text:#1a1a1a`; `--color-text-muted:#5c5346`; `--color-primary:#d62828`; `--color-accent:#1fb6b0`; `--color-chrome:#c9ccd1`; semantic aliases `--primary:var(--color-primary)`, `--secondary:var(--color-accent)`, `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--border-default:var(--color-border)`; feedback `--text-success:#2f7d32`, `--text-error:#b3261e`, `--border-success:#2f7d32`, `--border-error:#b3261e`; contrast pairs: `#d62828` bg -> `#fdf6e3` text, `#1fb6b0` bg -> `#06231f` text; extras: `--checker:repeating-linear-gradient(45deg,#1a1a1a 0 10px,#fdf6e3 10px 20px)`, `--chrome-edge:linear-gradient(180deg,#f4f4f4,#b8bcc2 50%,#f4f4f4)`
- dark: "diner at night" via `@media (prefers-color-scheme:dark)` and `.dark` (`localStorage` key `diner-theme`): `--color-bg:#161210`; `--color-surface:#201913`; `--color-surface-strong:#2a2119`; `--color-border:#f2e6c9`; `--color-text:#fdf6e3`; `--color-text-muted:#cdc2a5`; `--color-primary:#e8433f`; `--color-accent:#2fd6cf`; `--color-chrome:#d9dce2`; flip `--checker` to cream-on-dark stripes; bump shadow offsets to `rgba(0,0,0,0.85)`; intensify `--shadow-neon`; brighten success/error tokens for >=4.5:1
- shape: `--radius-sm:4px`; `--radius-md:10px`; `--radius-lg:18px`; `--radius-pill:999px`; hard-offset "chrome bumper" zero-blur shadows `--shadow-sm:0 2px 0 rgba(26,26,26,0.9)`, `--shadow-md:0 4px 0 rgba(26,26,26,0.9)`, `--shadow-lg:0 8px 0 rgba(26,26,26,0.9)`; `--shadow-neon:0 0 6px rgba(31,182,176,0.7), 0 0 16px rgba(31,182,176,0.4)`; space `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`, `--spacing-gap:var(--space-6)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)`; `--transition-fast:120ms var(--ease-standard)`; `--transition-normal:240ms var(--ease-standard)`; disable transforms, shimmer, reveals, and neon flicker under `prefers-reduced-motion:reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Pacifico` -> `--font-display:'Pacifico','Brush Script MT',cursive`; `Alfa Slab One` -> `--font-slab:'Alfa Slab One','Rockwell',serif` (all section headlines); condensed Google sans (e.g. `Archivo Narrow` or `Roboto Condensed`) as lead face of `--font-sans` preserving `'Helvetica Neue',Arial,sans-serif`; `--font-mono:'Courier New',monospace` (decorative menu-board prices exception); script + bold slab pairing on all headlines
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; fluid `clamp()` display sizes
- icons: Google Material Symbols Rounded via `<link>`; glyphs: `local_cafe`, `lunch_dining`, `icecream`, `bolt`, `loyalty`, `star`, `check`, `error`, `expand_more`, `dark_mode`, `light_mode`, `progress`, `alternate_email`, `share`, `photo_camera`

## COMPONENT OVERRIDES
- btn: `--radius-pill`, 3px border, bumper shadow; hover `translate(-2px,-2px)` + grown bumper shadow; active resets translate + `--shadow-sm`; focus-visible 3px accent outline + 3px offset; `.btn--primary` cherry `#d62828` with cream text; define `.btn--danger`, `.btn--success`, `.btn--error`
- card: `--color-surface`, 3px border, bumper shadow, `--checker` bottom edge trim; hover `translateY(-2px)` + shadow step up; `.card--skeleton` shimmer; `.empty-state` with Material icon
- other: `.badge` with `--shadow-neon`; `.input` focus uses accent border + `--shadow-neon`; native `<details>/<summary>` pure-CSS FAQ accordion (slab summary, `expand_more` rotates 180deg on `[open]`, zero JS); `.nav` sticky top with 8px `--checker` top edge; Tailwind permitted only via `@layer`/`@apply` mapped back to base BEM blocks (`.nav`, `.btn`, `.card`, `.input`, `.badge`)

## SECTIONS
- header: sticky top (`--z-dropdown`), 8px `--checker` top trim, `--font-display` logo with `--chrome-edge` text effect, anchors (Features, How It Works, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`)
- hero: centered flex column, `.badge` ("Est. 1957"), script `<h1>` with layered neon `text-shadow` (stronger in dark; never on body), slab sub-headline, short copy, `.btn--primary` ("Pull Up a Stool") + secondary `.btn`, `aria-hidden` `--checker` floor strip and `--chrome-edge` sign panel
- features: 3 `.card`s, Material icon inside `--chrome-edge` circle (`local_cafe`, `lunch_dining`, `icecream`), slab title, 2-3 lines copy, `--checker` bottom trim
- how_it_works: 3 steps with numbered `--chrome-edge` circle badges (3px border), slab titles, short copy, CSS dashed "Route 66" connector line (`aria-hidden`; vertical or hidden on mobile)
- testimonials: 3 quote cards, 5 `star` icons (`aria-hidden` + sr-only "Rated 5 out of 5 stars"), quote, CSS monogram avatar circle, name + role, `--checker` trim
- pricing: 3 `.card` tiers; middle tier `--color-primary` bg + cream text + `.badge` "Most Popular" + cream `.btn` (`.btn--primary` on outer tiers); prices in `--font-mono` menu-board style; `check` icon feature lists
- faq: 4-6 diner Q&As (hours, reservations, parking, menu options) via native `<details>/<summary>`
- cta: neon-framed panel (`--color-surface-strong`, `--checker` trim, neon border glow in dark), slab headline + script accent word, newsletter `.input-group` + `.btn--primary` ("You're on the guest list!" on simulated success)
- footer: `--checker` top trim, script logo, wrapping centered flex row (About, Menu, Locations, Careers, Privacy, Terms), Material icon social links (`alternate_email`, `share`, `photo_camera` with `aria-label`), 50s flair muted copyright

## DO / DONT
- do: repeat all 5 signature moves (`--checker` trim on nav top/card bottoms/dividers/footer top, hard-offset bumper shadows, `--shadow-neon` glow, script + slab headline pairing, `--chrome-edge` on logo + sign panel); alternate `--color-bg` / `--color-surface-strong` section backgrounds; implement checker trims via valid CSS (`border-image`, pseudo-elements, or `aria-hidden` trim elements)
- dont: add modals/popups; put neon `text-shadow` on body copy; use invalid CSS `border-top-image`/`border-bottom-image`; use `#ffffff` for any newly introduced surface (use `#fefefe`)
