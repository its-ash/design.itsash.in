# THEME: Pop Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s-60s Pop Art comic-strip; loud, iconic, elevates everyday objects; saturated primaries, 3-4px black outlines, hard offset shadows, Ben-Day halftone dots, speech bubbles, Warhol repetitive grids, sharp corners
- brand: coherent fictional brand; English punchy comic-strip copy with exclamations ("POW!", "BAM!", "WOW!")

## TOKENS
- light: `:root` `--primary:#FF0000` (Pop Red), `--secondary:#FFFF00` (Pop Yellow), `--accent-blue:#0000FF` (Pop Blue), `--accent-pink:#FF69B4` (Hot Pink), `--accent-orange:#FF8C00` (Bright Orange), `--accent-lime:#32CD32` (Lime Green), `--ink:#000000` (outlines/shadows/text); `--bg-primary:#FFFF00` (always carries Ben-Day dot overlay), `--bg-secondary:#FEFEFE` (cards/speech bubbles; never `#FFFFFF`), `--bg-band-red:#FF0000`, `--bg-band-blue:#0000FF`, `--bg-band-dark:#000000` (footer); `--text-primary:#000000` (on yellow/near-white), `--text-secondary:#262626`, `--text-on-red:#FFFFFF` (large/bold display text only, AA large-text), `--text-on-blue:#FFFF00` (display headings on blue; body on blue `#FFFFFF`), `--text-success:#1E7A1E` (darkened lime, AA on light), `--text-error:#CC0000` (darkened red, AA on light); `--border-default:#000000`, `--border-error:#FF0000`, `--border-success:#32CD32`; black surfaces pair with `#FFFFFF`/`#FFFF00` text
- dark: `.dark` + `@media (prefers-color-scheme: dark)` "neon on black" variant; `--bg-primary:#0A0A0A`, `--bg-secondary:#1C1C1C`, `--text-primary:#FEFEFE`, `--text-secondary:#D9D9D9`, `--text-success:#32CD32`, `--text-error:#FF5252`; `--border-default` and all hard shadows flip to `#FEFEFE` (white outlines/shadows on black); saturated accent tokens and `--bg-band-*` section bands + text pairings stay unchanged; persistence key `popart-theme`
- shape: `--outline-weight:4px`; `--radius-sm:0px`, `--radius-md:0px`, `--radius-lg:0px` (sharp corners ONLY everywhere; speech-bubble tails via pseudo-elements or `clip-path` polygons); `--shadow-sm:4px 4px 0 var(--ink)`, `--shadow-md:6px 6px 0 var(--ink)`, `--shadow-lg:8px 8px 0 var(--ink)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:120ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.34, 1.56, 0.64, 1)` (pop overshoot); `pop-in` keyframe (`scale(0.6) -> scale(1.05) -> scale(1)` + fade) staggered on hero load and scroll via IntersectionObserver (`.is-visible`); `prefers-reduced-motion` disables transform/scale animations and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'Bangers', cursive` (weight 700, uppercase, generous letter-spacing; display-only for headings/buttons/badges/nav/prices), `--font-base:'Archivo', sans-serif` (bold weights, sentence case for body copy)
- scale: fluid `clamp()` display sizing on hero headline; Archivo bold for quotes/labels
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `menu`, `expand_more`, `close`, `check_circle`, `error`, `star`); zero inline SVGs/emojis; comic starburst badges ("POW!", "MOST POPULAR!") built via `clip-path` polygons + Bangers text

## COMPONENT OVERRIDES
- btn: `.btn` Bangers uppercase, `border:var(--outline-weight) solid var(--border-default)`, `box-shadow:var(--shadow-md)`, `border-radius:0`; variants `.btn--primary` (red/white), `.btn--secondary` (yellow/black), `.btn--blue` (blue/yellow), `.btn--ghost` (transparent/black border), `.btn--danger` (black bg, red border, warning icon); hover comic lift `translate(-2px,-2px)` + `--shadow-lg`; active `scale(0.97)` + shadow `2px 2px 0`; `:focus-visible` `3px dashed` outline, `3px` offset (`#0000FF` light / `#FFFF00` dark)
- card: `.card` `--bg-secondary`, `--outline-weight` black border, `--shadow-md`, `border-radius:0`; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` highlights `--border-default -> --primary`; `.card--skeleton` shimmer over Ben-Day-tinted blocks; `.card--empty` Material icon inside starburst
- other: Ben-Day dots via `radial-gradient` + `background-size` (e.g. `radial-gradient(circle, rgba(255,0,0,.30) 2px, transparent 2.6px)` at `16px 16px`): `.ben-day--red`, `.ben-day--blue`, `.ben-day--pink`, `.ben-day--black` (on yellow), `.ben-day--dark` (subtle white dots on dark); `.speech-bubble` (4px border, hard shadow, pseudo-element/`clip-path` tail); `.input-group` `--outline-weight` border, `--bg-secondary` fill, bold Archivo; modal panel styled as giant speech bubble; `.faq__question` `grid-template-rows:0fr -> 1fr`

## SECTIONS
- header: sticky; comic logo (Bangers in bordered box or starburst), anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), `.theme-toggle`, `.btn--primary` "GET STARTED"; bottom `--outline-weight` black border + hard shadow; mobile `menu` hamburger flex-column nav
- hero: red band with Ben-Day dots; giant Bangers `clamp()` headline (`--text-on-red`), "POW!" `clip-path` starburst badge, speech-bubble subheadline, dual CTAs (`.btn--primary` + `.btn--secondary`), Warhol-style 2x2 repetitive mosaic (ONLY permitted CSS Grid): 4 identical cells with color-rotated accents (red/blue/yellow/pink), 4px black borders, `filter:saturate(1.5)`, staggered `pop-in` on load
- features: yellow band with black Ben-Day dots; Bangers heading + thick black underline bar; 3 centered flex-col `.card`s with Material Symbol inside color-rotated starburst, Bangers title, Archivo body
- how_it_works: blue band with white Ben-Day dots; 3 numbered comic panels with huge Bangers numerals in starbursts (1/2/3), speech-bubble descriptions (`--text-on-blue` headings, `#FFFFFF` body), dashed connector lines on desktop (hidden on mobile vertical stack)
- testimonials: yellow band with pink Ben-Day dots; 3 `.speech-bubble` quotes (4px border, hard shadow, pseudo-element tail), Archivo bold quote, Bangers name, initials avatar in 4px-bordered colored circle, Material `star` ratings + text rating ("5/5")
- pricing: `#FEFEFE` band with red Ben-Day dots; 3 `.card--pricing` tiers, comic tier names, Bangers prices, `check_circle` (lime) / `cancel` icons; middle `.card--featured` elevated (red bg, `--text-on-red` display text, larger shadow, `clip-path` starburst "MOST POPULAR!") + `.btn--primary`; others use `.btn--secondary`/`.btn--ghost`
- faq: yellow band; 5-6 real Q&As via accordion
- cta: red band with white Ben-Day dots; giant Bangers headline, speech-bubble support line, newsletter `.input-group` (email + `.btn--primary` "SIGN ME UP!") with `aria-live` flash ("You're on the list - BAM!")
- footer: black band (`#000000`) in both themes; logo, secondary link groups (Product/Company/Support), social Material Symbol icon buttons (44x44px, `aria-label`), copyright small print in white/yellow

## DO / DONT
- do: apply `filter:saturate(1.5)` only to hero visual/mosaic containers; wrap text over Ben-Day dots inside solid-fill containers; use Tailwind Play CDN for structural utilities only mapped to CSS variables; use BEM exclusively
- dont: never use `border-radius` > `0px`; never use `#FFFFFF` as page or card bg (reserve for text on red/blue and small chips); never place body copy directly on red/blue bands or set long-form copy in Bangers; never use CSS Grid outside the Hero 2x2 Warhol mosaic; never use Tailwind color utilities (`bg-red-500`) or inline SVGs
