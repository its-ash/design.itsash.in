# THEME: AFTERHOURS: MIAMI 1986
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s vaporwave/retro-wave revival; neon sunset over synthwave grid, chrome type, after-hours Miami heat
- brand: "AFTERHOURS", exclusive after-dark club experience; confident, nostalgic, neon-lit English copy (hero hook spirit: "The night never ends; it just changes frequency")

## TOKENS
- light: default "Sunset Boulevard"; warm sunset bg family `#FFF4E9` to `#FFEAF2` (gradients allowed; `#fefefe` only for elevated surfaces if needed); text `#1A0B34` (deep purple); `--primary:#FF2E88` (hot pink), `--secondary:#19E3D2` (neon teal), `--accent-sunset:#FF8A3D` (sunset orange), `--accent-violet:#6C2BD9` (electric violet) for accents/glows/borders/large display only
- dark: "After Hours" (toggled + `prefers-color-scheme: dark`); deep space gradient bg `#1A0B34` -> `#0B0618`; light text `#F5EFFF` family; intensified neon glows
- shape: source defines `--radius-sm/md/lg`, `--shadow-sm/md`, `--spacing-gap`, `--z-dropdown/modal/toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; rAF-throttled scroll parallax; CSS-only sun/grid/marquee/tilt effects gated by `prefers-reduced-motion` (tilt also disabled on coarse pointers)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-display`: `Monoton`, `Audiowide`, or `Righteous`; `--font-base`: `Outfit` or `Inter`
- scale: `background-clip: text` chrome/neon gradient + neon `text-shadow` glow on display headings; body >=4.5:1, large >=3:1 contrast in both modes
- icons: Google Material Symbols (rounded variable font) only; `light_mode`/`dark_mode` toggle, `check_circle` checklists, rotating 180deg FAQ chevron, gradient-badge feature glyphs, social icons

## COMPONENT OVERRIDES
- btn: primary gradient-filled (`#FF2E88`/`#FF8A3D`/`#6C2BD9`), secondary ghost/outline; `.btn-danger` distinct in both Light and Dark
- card: frosted glass (`backdrop-filter: blur()`) over gradient haze; hover `translateY(-2px)`, intensified neon glow, subtle `perspective` tilt; `:focus-within` border highlight; featured tier elevated with neon gradient border glow
- other: gradient monogram circle avatars (initials only); animated neon link underlines (`background-size` or `::after` width transition); inline `.input-group` email capture

## SECTIONS
- header: sticky; "AFTERHOURS" wordmark, section anchor links, Material `light_mode`/`dark_mode` toggle (`aria-pressed`, `aria-label`), primary CTA
- hero: `100svh` full-viewport; gradient sky, blurred haze orbs, `1:1` sun disc (`radial-gradient(#FF8A3D,#FF2E88)`, blurred `box-shadow` glow, `mix-blend-mode: screen/overlay`), perspective-tilted synthwave `repeating-linear-gradient` grid (`background-position` keyframes + `mask-image` edge fades), rAF scroll parallax on sun/grid, chrome-neon headline, subheadline, dual CTAs, bottom `translateX` neon marquee (`aria-hidden="true"` repetitions)
- features: 3 equal-height frosted-glass `.card` items; Material Symbol in gradient badge, title, copy
- how_it_works: 3 steps; large gradient-chrome numerals (`01`/`02`/`03`), animated dashed desktop connector collapsing vertical on mobile; IntersectionObserver `.is-visible` staggered scroll-reveal
- testimonials: responsive quote card grid; gradient monogram initial avatars, Material Symbol ratings paired with visible text, neon hover glow
- pricing: 3 tiers; elevated middle featured tier with neon gradient border glow and "MOST POPULAR" text+icon badge; tier name, price, `check_circle` list, full-width CTA (featured gradient, others outline); optional monthly/annual toggle (`aria-pressed`, `aria-live="polite"` price announcement)
- faq: semantic accordion (`aria-expanded`/`aria-controls` or `details`/`summary`), 180deg Material chevron, CSS `grid-template-rows: 0fr -> 1fr` transition
- cta: full-bleed sunset gradient band with intensified glow; headline + inline `.input-group` email capture (label, input, error container) + loading->inline success state in `aria-live="polite"` region
- footer: themed columns (`Events`, `Club`, `Legal`, `Social` via Material Symbols), "AFTERHOURS" wordmark, current-year copyright, animated neon link underlines

## DO / DONT
- do: ship Light "Sunset Boulevard" default with full Dark "After Hours" parity; clip blurred/glowing overflow (`overflow-x: hidden` or `overflow: clip`); disable ambient grid/marquee/parallax/tilt under `prefers-reduced-motion` and tilt on coarse pointers; author full on-theme English copy
- dont: never use pure white `#ffffff` for Light bg or neon hues (`#FF2E88`, `#19E3D2`, `#FF8A3D`) as body-text color on light bg; never use inline SVGs, local icon files, external avatar URLs, or lorem ipsum; never communicate ratings, badges, or states by color alone
