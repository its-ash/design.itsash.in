# THEME: Interactive Cursor Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2025+ Interactive Corporate & SaaS; playful surface, corporate-credible core; pointer treated as an expressive tool (dot+ring custom cursor, `data-cursor` morphing, magnetic pull, 8-12 node trail, `mix-blend-mode: difference`, press contraction, CSS click ripples)
- brand: coherent fictional English B2B SaaS product (name, tagline, features, pricing, testimonials, FAQ); zero lorem ipsum

## TOKENS
- light: off-white cool-gray `--bg-primary` (never `#ffffff`; use `#fefefe` where near-white needed); vivid SaaS `--primary` (e.g. electric indigo/violet) + complementary `--secondary`; standard semantic tokens (`--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`)
- dark: mandatory under `@media (prefers-color-scheme: dark)` + `.dark` class + `color-scheme` property; contrast-paired in both modes; `localStorage` + `prefers-color-scheme` fallback + sun/moon toggle; cursor remains visible in both modes via `--cursor-blend`
- shape: generous `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`, `--z-cursor:9999` (above all layers); cursor tokens: `--cursor-size`, `--cursor-ring-size`, `--cursor-hover-scale`, `--cursor-trail-color` (low-opacity `--primary`), `--cursor-blend:difference`, `--magnetic-radius`, `--magnetic-strength`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-display` characterful display face (e.g. Space Grotesk) for headings; `--font-base` readable body face (e.g. Inter) via Google Fonts
- scale: fluid sizing across responsive breakpoints
- icons: Google Material Symbols (Rounded or Outlined) for all UI, cursor morph states, theme toggle, and mobile menu; zero inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger`; generous border-radius; magnetic pull (8-12px cap within `--magnetic-radius`), `data-cursor` hover morph, click ripple + active `scale(0.97)`
- card: generous radius, hover elevation + `translateY(-2px)`, magnetic pull (8-12px cap) + `data-cursor="card"` morph with contextual icon/label
- other: Tailwind CSS (Play CDN or build) for layout utilities mapped to CSS variables + BEM for all custom components (`.card__title`, `.btn--primary`, `.cursor__ring`); progressive enhancement `.js` class on `<html>` gates scroll-reveal initial hidden states

## SECTIONS
- header: sticky translucent/blurred `--bg` header; logo, magnetic section anchors, theme toggle (`aria-pressed`), primary CTA, mobile Material menu
- hero: headline, subheadline, dual CTAs ("Start free trial" + "Watch demo" opening loading->demo modal with `data-cursor-label="Play"` morph), 2-3 trust stats, cursor-reactive visual (pointer-following spotlight/gradient or interactive repelling/attracting dot grid, reduced-motion safe)
- features: 3 cards with Material Symbol, title, description, hover lift, magnetic pull, `data-cursor="card"`
- how_it_works: 3 numbered steps connected by visual line; staggered scroll-reveal (IntersectionObserver toggles class, CSS animates)
- testimonials: 3 quotes with CSS initials circle or `person` Material icon, name, role, company, hover lift
- pricing: 3 tiers; Monthly/Yearly toggle (`aria-pressed`, `aria-live="polite"` price updates); middle tier highlighted "Most Popular" using `--primary` with contrast pairing; `check` lists, per-tier `.btn`
- faq: 4-6 accordion items (`details`/`summary` or ARIA button+region) with rotating expand/close Material Symbol
- cta: full-width `--primary` band (contrast-paired text), headline, email `.input-group` (validation, success check + message, error, `aria-live`)
- footer: secondary columns (Product, Company, Resources, Legal), Material Symbol social icons, JS dynamic year, optional repeated theme toggle
- extra: Interactive Cursor System (`position:fixed; top:0; left:0; pointer-events:none; aria-hidden="true"; z-index:var(--z-cursor)`, `translate3d` in single rAF loop): (1) dot + trailing ring + 8-12 trail nodes (`transform`/`opacity` only); (2) `cursor:none` ONLY inside `@media (hover: hover) and (pointer: fine)`; (3) fade to `opacity:0` on viewport leave; (4) `data-cursor="link|button|card|text|hidden"` + `data-cursor-label` ("Play"/"View"/"Open") CSS morphs (`--transition-fast`); (5) magnetic lerp (8-12px cap, elastic ease on leave, pointer-only, never keyboard); (6) white fill/stroke + `mix-blend-mode:difference`; (7) `mousedown` scale ~0.8 + CSS keyframe click ripple ring; (8) thin text bar or hide over inputs/textareas/selectable text preserving native caret; (9) completely disabled (restore native cursor, no trails/magnetic/morphs/ripples/reveals) on touch/coarse pointers, `prefers-reduced-motion: reduce`, or missing APIs

## DO / DONT
- do: keep keyboard focus rings completely independent of cursor system; gate `cursor:none` to `(hover: hover) and (pointer: fine)`; drive dot, ring, trail, and magnetic lerp in one rAF loop using `transform`/`opacity` only
- dont: suppress native cursor on touch or reduced-motion; displace elements on keyboard focus; use `#ffffff` on light canvas; mix naming conventions beyond BEM + layout Tailwind utilities
