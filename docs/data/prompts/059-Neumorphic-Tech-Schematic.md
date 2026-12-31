# THEME: Neumorphic Tech Schematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: sleek matte soft-UI neumorphism on `#F4F6F8` with diffuse ambient lighting and hub-and-spoke schematic flow motifs; professional, informative, structured
- brand: English copy throughout; consistent single naming convention (BEM or fixed utility set including `.neu-out`, `.neu-in`)

## TOKENS
- light: `--primary:#EB5757; --secondary; --bg-primary:#F4F6F8; --bg-secondary (use #fefefe where near-white needed, never pure #FFFFFF bg); --text-primary:#2C2C2C; --text-secondary; --text-success; --text-error; --border-default; --border-error; --border-success; --shadow-light:#FFFFFF; --shadow-dark:#D1D9E6; --flow-line:#EB5757; --shadow-out:10px 10px 20px var(--shadow-dark), -10px -10px 20px var(--shadow-light); --shadow-in` (inset variant); `--shadow-out-sm; --shadow-in-sm`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` inverting neumorphic shadows (darker base with subtle light/dark shadow pair) while keeping `#EB5757` schematic accent with adjusted contrast
- shape: `--radius-sm; --radius-md; --radius-lg:20px` (soft circular/rounded >= `--radius-lg`); `--radius-pill; --shadow-sm; --shadow-md; --spacing-gap; --z-dropdown; --z-modal; --z-toast`
- motion: `--transition-fast; --transition-normal; --ease-standard`; interactive neumorphic hover lift (`translateY(-2px)` + softened shadow) and inward inset press on `:active`; respect `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Roboto` bound to `--font-base`
- scale: fluid `clamp()` sizing with standard readable hierarchy
- icons: Google Material Symbols exclusively (hub, flow arrows, checkmarks, close, chevrons)

## COMPONENT OVERRIDES
- btn: `.neu-out` elevation; hover lifts (`translateY(-2px)` + shadow shift); active presses inward (`scale(0.97)` + `--shadow-in` inset press); `.btn-danger` visually distinct in both themes
- card: `--bg-secondary`, subtle borders, neumorphic `--shadow-out` elevation; hover `translateY(-2px)`/elevation shift; active/selected items (e.g. expanded FAQ, active pricing tier) use inset shadow (`--shadow-in`)
- other: `.neu-out` and `.neu-in` utility classes; inputs use neumorphic inset (`--shadow-in`) fields

## SECTIONS
- header: nav links collapsing to stacked/scrollable menu on mobile + theme toggle (`aria-pressed`, `aria-label`)
- hero: central circular neumorphic ring hub with CSS-only spoke connectors radiating to smaller circular nodes via thin `--flow-line` (`#EB5757`) lines (pseudo-elements, borders, or gradients; zero SVG)
- features: 3 neumorphic cards
- how_it_works: 3 connected schematic nodes along a `--flow-line` connector; flow line shortens and reorients vertically on mobile
- testimonials: included with realistic professional English copy
- pricing: 3 tiers; recommended tier visually distinct via inset neumorphic pressed treatment (`--shadow-in`) plus accent border (never color alone)
- faq: CSS-animated accordion items with inset shadow active treatment and `aria-expanded` triggers
- cta: final CTA band with English copy
- footer: secondary links

## DO / DONT
- do: build all hub spokes and flow lines purely with CSS pseudo-elements, borders, or gradients
- dont: use `#FFFFFF` as a background fill; use inline SVGs or local icon files; communicate recommended pricing or form state by color alone
