# THEME: Analogue aF-1
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: luxury editorial print aesthetic; stark white canvas, Garamond serif whispers, single electric cobalt `#002fff` jolt reserved for primary action, 20-30px card/image radii, soft radial washes & film-strip photography
- brand: fictional brand, product, and English copy only; never use "Analogue aF-1" or real trademarks

## TOKENS
- light: `--color-cobalt-signal:#002fff` (`--primary`, primary btn fill only); `--color-pure-white:#fefefe` (`--bg-primary`, cards, btn text on cobalt); `--color-graphite:#171717` (`--secondary`, `--text-primary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`); `--color-carbon:#070707`; `--color-ink:#000000` (borders, icons, film-strip frame); `--color-fog:#ededed` (`--bg-secondary`, `--border-default`, card lift, inputs); `--color-mist:#b9b9b9` (wash/disabled); `--color-dove:#c3c3c3` (tertiary dividers); `--color-iron:#696969` (`--text-secondary`); `--color-cobalt-mist:radial-gradient(50% 75%, rgb(0, 54, 140) 0%, rgb(0, 79, 206) 10.68%, rgb(237, 237, 237) 100%)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); seamless inversion maintaining light/dark contrast pairing
- shape: `--radius-sm:10px`; `--radius-md:15px`; `--radius-lg:20px`; `--radius-xl:30px`; `--radius-pill:100px`; `--shadow-sm:none`; `--shadow-md:none`; `--shadow-inset-glow:inset 0 0 0 1px rgba(255,255,255,0.15)` (only allowed shadow); max-width `1200px`; section gap `50px`; card pad `20px`; `--spacing-gap:10px`; `--z-dropdown:10`, `--z-modal:100`, `--z-toast:1000`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `'Inter', sans-serif` (Graphik Medium substitute, weight 400 at all sizes); `--font-serif`: `'EB Garamond', serif` (ITC Garamond Std Light Narrow substitute, weight 400 only, never bold)
- scale: `--text-caption:11px`; `--text-body:15px`; `--text-heading-sm:22px`; `--text-heading:34px`; `--text-heading-lg:40px`; `--text-display:64px`; `--text-hero-display:150px`; tracking `-0.067em` at 150px, `-0.022em` at 40px, `-0.023em` at 30px, `-0.017em` at 17px/15px, `-0.018em` at 64px (`<= -0.018em` for all display >30px); line-heights `0.85, 0.90, 1.00, 1.20, 1.50`
- icons: Google Material Symbols only (globe, close, etc.)

## COMPONENT OVERRIDES
- btn: `.btn--primary` `#002fff` bg, `#ffffff` text, Inter 400 14px, `10px 20px` pad, `10px` radius, no border/shadow; `.btn--ghost` transparent, `#171717` text, 1px `#ededed` border (darkens to `#171717` hover), `10px` radius, `10px 20px` pad; neutral-scale feedback only
- card: `20px` radius cards, `30px` radius product imagery, shadow-free
- other: `.input--email` `#ffffff` bg, borderless, `#b9b9b9` Inter 14px placeholder, `15px 20px` pad, `15px` radius, inset white glow only, merges inline with primary btn into continuous pill

## SECTIONS
- header: top-center lowercase Inter `#000000` wordmark (no tagline/icon); top-right language selector (globe icon + 'English', Inter 12px, `#171717`)
- hero: full-bleed white canvas; centered 14px `#000000` wordmark; `150px` Inter `#ffffff` headline (tracking `-10px`) over `--color-cobalt-mist` radial wash; `#ededed` 14px sub; inline email input + cobalt 'Stay tuned' btn; centered product render in lower half
- features: 3 product detail cards (`#ededed` bg, `30px` radius, no border/shadow, centered renders) stacked vertically with `50px` gaps in left col of 2-col layout
- how_it_works: 3 numbered editorial steps, EB Garamond headings, Inter body, generous negative space
- testimonials: floating `20px`-radius square card, portrait photo with `#ffffff` serif name overlay
- pricing: 3 neutral-scale cards, middle tier highlighted with `#002fff` primary btn
- faq: CSS-animated flex accordion
- cta: full-bleed block with primary btn & supporting copy
- footer: secondary links, press logo strip (`#696969` logos separated by `1px` `#ededed` vertical dividers), globe + 'English' selector, centered wordmark
- extra: Film-Strip Editorial Section (full-bleed dark photo, black vertical film-perforation sprocket holes on left/right edges, centered EB Garamond 400 40px `#ffffff` tracking `-0.88px`, floating bottom-center `'Keep scrolling'` pill `#ffffff` 100px radius Inter 12px `#696969`); Pre-Order Action Card (right-aligned, Inter 34px `#171717` tracking `-1.02px` heading, 14px `#696969` sub, 22px `#171717` price, primary + ghost btns, 11px `#696969` payment note)

## DO / DONT
- do: use EB Garamond 400 at `40-64px` for editorial moments; Inter 400 exclusively; `50px` section gaps, `20px` card pad; neutral scale for all states; film-strip perforations on analog imagery
- dont: never apply `#002fff` to backgrounds, icons, text, tags, or secondary buttons (primary btn fill only); no drop shadows (only input inset white glow); no bold Garamond; no radii `<10px` on interactive elements; no warm colors, greens, oranges, or reds; no UI component gradients (atmospheric full-bleed washes only); no Garamond for functional UI text
