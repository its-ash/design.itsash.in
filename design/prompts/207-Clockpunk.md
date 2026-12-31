# THEME: Clockpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clockpunk, Renaissance workshop, da Vinci mechanisms, brass automata, gears, springs; engraved-atelier voice
- brand: Fictional clockwork-automation platform (e.g. "Cogsmith: wind your workflows like brass automata"); original English copy; no lorem ipsum

## TOKENS
- light: derived aged parchment; `--bg-primary: #f2e6cc`; `--bg-secondary: #e9d9b6`; elevated surface `#e0cba4`; `--text-primary: #2c1e0f`; `--text-secondary: #5c452a`; `--primary: #8a6a35`; `--secondary: #4c7050`; `--text-success: #3f6b45`; `--text-error: #a63d2f`; `--border-default: #8a6a35`; `--border-success: #4c7050`; `--border-error: #a63d2f`; walnut-tinted shadows at 0.12-0.2 opacity; `--brass-gradient: linear-gradient(180deg, #d8b968 0%, #b08d4f 45%, #8a6a35 100%)` (`#2c1e0f` label text passes contrast in both modes); `--gear-ring: 3px dashed var(--primary)`
- dark: canonical default (`:root` / `.dark`, `localStorage` key `clockpunk-theme`, fallback `prefers-color-scheme` then dark); `--bg-primary: #3b2b1a`; `--bg-secondary: #4f3a24`; elevated surface `#61472c`; `--text-primary: #f2e6cc`; `--text-secondary: #cbb489`; `--primary: #b08d4f`; `--secondary: #7a9e7e`; `--text-success: #9cc4a0`; `--text-error: #e0876b`; `--border-default: #b08d4f`; `--border-success: #7a9e7e`; `--border-error: #e0876b`; black shadows at 0.4-0.5 opacity; near-white fallback `#fefefe` (never `#ffffff`)
- shape: `--radius-sm: 2px`; `--radius-md: 6px`; `--radius-lg: 12px`; `--radius-pill: 999px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; container `max-width: 72rem`; CSS `@layer`: tokens, base, components, utilities
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; slow gear rotation on hover; `prefers-reduced-motion` disables gear rotations, transforms, shimmer, smooth scrolling (opacity/color only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` (400/500/600/700 + italics) as `--font-base` and `--font-display` (italic headings); `Courier Prime` (400/700) as `--font-mono` for da Vinci marginalia (e.g. "Fig. I: Escapement Assembly")
- scale: fluid `clamp()`, hero display approx `2.5rem-4rem`
- icons: Google Material Symbols Outlined (`settings`, `precision_manufacturing`, `schedule`, `history_edu`, `build`, `arrow_forward`, `check`, `close`, `menu`, `expand_more`, `star`, `mail`, `light_mode`, `dark_mode`, `progress_activity`, `error`)

## COMPONENT OVERRIDES
- btn: pill radius; `.btn--primary` uses `--brass-gradient`, `#2c1e0f` text, solid `#6e5327` border; default `.btn` uses `--bg-secondary`-family surface + `--gear-ring` border; `.btn--ghost`, `.btn--danger` (madder-red family in both modes); hover `transform: rotate(-1deg)` + `--shadow-md`; active `rotate(0deg) scale(0.97)`; focus-visible `2px solid var(--secondary)`, `outline-offset: 2px`; `.is-loading` rotates `progress_activity`; pricing CTAs demo loading >=800ms -> success + toast
- card: `--bg-secondary`, `1px` `--border-default`, `--radius-lg`, `--shadow-md`; italic `--font-display` titles; hover `translateY(-2px)` + `--shadow-lg`; focus-within shifts border to `--secondary`; define `.card--skeleton` shimmer and `.card--empty`
- other: `.input-group` focus verdigris ring (`box-shadow: 0 0 0 3px` accent tint); decorative CSS-only gear clusters (concentric `--gear-ring` dashed circles + `settings` icons); subtle wood/parchment texture via CSS gradients only

## SECTIONS
- header: sticky nav; italic display serif brand; anchor links (`--gear-ring` accent on active/hovered link); theme toggle (`light_mode`/`dark_mode`); `.btn--primary` CTA; mobile `menu` overlay at `--z-dropdown`
- hero: `--brass-gradient` badge; large italic display headline; supporting copy; `.btn--primary` + `.btn--ghost`; decorative CSS gear cluster; Courier Prime annotation line
- features: 3 `.card`s, Material icon inside `--gear-ring` circle, italic title, copy
- how_it_works: 3 steps connected by CSS dashed brass line; Roman-numeral or mono `01/02/03` annotations; `--gear-ring` number medallion, title, copy
- testimonials: 3 quote cards; italic display-serif quotes; `star` icons; name + role in mono; hover elevation
- pricing: 3 tiers; middle tier featured with `--brass-gradient` border, "Masterwork" badge, `--shadow-lg` (never scale alone); `check` lists; each CTA runs loading >=800ms -> success + toast
- faq: 5-6 accordion items in `.card`-style panel; `expand_more` rotates 180deg
- cta: full-bleed band on elevated surface (`#61472c` / `#e0cba4`) with `--gear-ring` framing; headline; email `.input-group` + `.btn--primary`; toast + button success state
- footer: brand blurb; secondary columns (About, Workshop, Compendium, Contact, Privacy, Terms); social row of Material icons; dynamic year copyright; closing mono annotation

## DO / DONT
- do: default to dark walnut/brass mode with derived aged-parchment light mode; place Courier Prime marginalia in hero, steps, footer
- dont: no `#ffffff` background (use `#f2e6cc` or `#fefefe`); no images, raw inline SVGs, local icon files, or emoji-as-icons; never feature pricing tier via scale alone
