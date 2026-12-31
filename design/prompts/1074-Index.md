# THEME: Index (Twilight Summit Command Center)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nocturnal violet-tinted dark dashboard command center; 95/5 signal-vs-noise ratio, border-luminance elevation, high-density product UI
- brand: invent fictional brand, product, and English copy; never use "Index", logo, trademarks, or product names; BEM naming throughout

## TOKENS
- light: nocturnal by design (do not use light mode variants in UI; if fallback defined for completeness, use `#fefefe` instead of `#ffffff` with dark text)
- dark: luminance stack L0 `--color-abyss-black:#02030b` (modals, behind hero landscape) -> L1 `--color-midnight-indigo:#04061c` (canvas, hero, full-bleed) -> L2 `--color-slate-indigo:#0c0a2b` (panels, feature cards, dropdowns, window frames) -> L3 `--color-carbon-iris:#13151f` (table rows, list items, input wells) -> L4 `--color-twilight-plum:#2c2b52` (hover/active/selected rows); borders `--color-iris-border:#292a4d`, `--color-graphite:#202333`; `--color-steel:#353545`; text `--color-bone:#ffffff`, `--color-ash:#b4b4bb`, `--color-smoke:#9b9ba4`; functional accents (dots/tags/CTA only): `--color-ember-coral:linear-gradient(135deg, oklch(0.81 0.15 47.92) 0%, oklch(0.69 0.26 16.93) 100%)` (blocked/high-priority + sole CTA fill), `--color-electric-blue:#0067ff` (in-progress), `--color-arc-violet:#665eff` (planned), `--color-chartreuse:#ffff00` (done); glow ring `#c1ecf4`, `#8b7ee0`, `#9d6ddd`, `#c676e7`
- shape: spacing 4,8,12,16,20,24,32,36,48,60,72,200px; max-w 1200px; section-gap 64px; card-pad 12px (20px feature panels); elem-gap 8px (16px feature grid); radii: `--radius-nav:30px`, `--radius-pill:30px`, `--radius-button:30px`, `--radius-small:6px`, `--radius-card:12px`, `--radius-large-card:20px`, `--radius-feature-panel:24px`; borders always 1px (`#292a4d` or `#202333`); shadows: `--shadow-sm:oklch(0.2 0 0 / 0.4) 1px 2px 6px 0px`, `--shadow-md:oklch(0 0 0 / 0.1) 1px 1px 10px 0px` (macOS window), `--shadow-sm-2:oklch(0.89 0 0 / 0.18) 0px 1px 8px 0px`, `--shadow-xl-2:rgba(0,0,0,0.4) 0px 4px 40px 8px, rgba(0,0,0,0.8) 0px 0px 0px 0px`; z-index: dropdown 100, modal 200, toast 300
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-index:'Inter Tight','Geist',sans-serif` (display/titles); `--font-inter:'Inter',sans-serif` (`--font-base`); `--font-apple-system:-apple-system,BlinkMacSystemFont,sans-serif`; enable `'tnum'` OpenType figures on all number contexts; tracking strictly `0.0030em-0.0150em`
- scale: caption `11px/1.5` (`0.165px`); body `15px/1.6` (`0.225px`); subheading `18px/1.5` (`0.234px`); heading-sm `24px/1.3` (`0.216px`); heading `32px/1.2` (`0.192px`); heading-lg `42px/1.2` (`0.21px`); display `72px/1.2` (`0.216px`)
- icons: Google Material Symbols/Icons; status uses 6px/8px colored dots paired with text labels

## COMPONENT OVERRIDES
- btn: Coral CTA: 30px pill, `--color-ember-coral` gradient fill, `#ffffff` Index 15px 500, pad `8px 20px`, no border, MAX 1 per viewport; Ghost Nav Link: text-only, Inter 15px 500 `#b4b4bb` (`#ffffff` hover), pad `8px 12px`
- card: Feature Card: `#0c0a2b` bg, 1px `#292a4d` border, 20px radius, 20px pad, title Index 22px 600 `#ffffff`, body Inter 15px 400 `#9b9ba4`; embedded macOS window chrome (3 traffic-light dots, dark title bar, 12px radius, `--shadow-md`); Video Thumbnail Card: horizontal, 12px rounded ~120px thumb left with 40px white 20% opacity circle + triangle play overlay, Index 17px 600 `#ffffff` title, Inter 14px 400 `#9b9ba4` desc
- other: Status Tag Pill: 30px radius, `#2c2b52` 40% or `#0c0a2b` fill, 1px matching saturated border, 6px dot left, Inter 12px 500, pad `4px 10px`; Product Table Row: `#13151f` bg, 1px `#202333` bottom border, pad `8px 12px`, Inter 13px 500 `#ffffff`, ~36px height, 8px dot + 12px label; Hierarchy Tree Node: 12px radius, `#0c0a2b` bg, 1px category border, Inter 13px 500 `#ffffff` label + `#9b9ba4` right count, `#292a4d` connector lines; Announcement Badge: 30px radius, `#0c0a2b` 50% fill, 1px `#292a4d` border, Inter 13px 500 `#b4b4bb`, pad `4px 12px`; Inputs 30px radius

## SECTIONS
- header: Frosted Nav Bar floating above hero: `rgba(12,10,43,0.6)` with backdrop-blur, 30px radius, 1px `#292a4d` border, ~48px height, 8px h-pad; logo left, Inter 15px 500 `#b4b4bb` links center, Sign in + coral CTA pill right + theme toggle
- hero: full-viewport dusk mountain landscape CSS gradient/bg (deep violet, magenta, indigo, glowing horizon line) behind semi-transparent dark overlay + decorative Gradient CTA Glow Ring (70px `#c1ecf4` cyan blur, 26px `#8b7ee0` indigo ring, 52px `#9d6ddd` violet ring, 80px `#c676e7` magenta ring); announcement badge above centered 72px Index display headline; 1 coral CTA below
- features: 3-col grid, 16px gap; Slate Indigo Feature Cards with embedded macOS window product screens
- how_it_works: 3-step flow with numbered indicators, thin `#292a4d` connector lines, status dots
- testimonials: dark panel cards matching Feature Card style
- pricing: 3-col cards with status-dot feature lists & CTA; middle tier subtle 1px border emphasis (`#292a4d` or `#202333`)
- faq: CSS-transition accordion; Index/Inter questions, `#9b9ba4` Inter answers
- cta: centered headline + CTA (ensure max 1 coral CTA visible per viewport; use secondary treatment if hero CTA is visible)
- footer: minimal logo strip + `#b4b4bb` links (`#ffffff` hover) on dark canvas
- extra: Logo Strip (above features): single row customer wordmarks ~40px height, 48px gap, `#ffffff` 60% opacity, no dividers/bg; Product Demo Section (after how_it_works): full-width (max 1200px) macOS window frame with traffic-light dots

## DO / DONT
- do: enforce 95% dark violet neutrals + bone text; reserve coral gradient exclusively for primary CTA (max 1/viewport); keep all borders 1px (`#292a4d`/`#202333`); use 30px radius on all interactive elements & inputs, 12-20px on cards/panels; enable `'tnum'`; pair status dots with labels
- dont: never use "Index" or trademarks; never add light mode UI variants or non-stack bg colors; never use shadows for card elevation (border luminance only); never use 2px borders or 4px/8px card radii; never use 100% `#ffffff` for body <16px; never use blue/violet/chartreuse as button fills; never reuse mountain hero gradient elsewhere; never exceed `0.0030em-0.0150em` tracking
