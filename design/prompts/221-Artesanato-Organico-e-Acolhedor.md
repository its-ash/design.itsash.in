# THEME: Organic & Cozy Handcraft
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nature & Organic (2026+ Artisanal Value); online artisan craft store (ceramics, textiles, woodwork, woven decor); natural CSS wood/linen textures, calligraphy display type, organic CSS-only imperfect illustrations, hand-finished borders, "handmade touch" hover micro-interactions, olive green & burnt orange accents, warm maker-note tone.
- brand: Invent a cozy artisan store name; complete authentic English copy for every section; zero lorem ipsum, zero placeholders.

## TOKENS
- light: `--primary: #6B8E23` (Olive Green); `--secondary: #CC5500` (Burnt Orange); `--primary-deep: #55701C` (deep olive fill with `#FEFEFE` text); `--secondary-deep: #A64B00` (deep burnt-orange fill with `#FEFEFE` text); `--bg-primary: #F5F5DC` (Beige, never `#FFFFFF` for large surfaces); `--bg-secondary: #FEFEFE`; `--text-primary: #333333`; `--text-secondary: #6B5B4E` (warm stone); `--text-success: #4E7A27` (deep olive); `--text-error: #B3402A` (brick red, distinct from Burnt Orange); `--border-default: #D2B48C` (tan); `--border-error: #B3402A`; `--border-success: #4E7A27`; decorative only (never body text): `--accent-sky: #87CEEB`, `--accent-rose: #E0BBE4`, `--accent-earth: #8B4513`, `--accent-stone: #A9A9A9`.
- dark: Mandatory warm espresso theme despite source omission (cold blue-black palettes forbidden): `--bg-primary: #241C14` (deep espresso); `--bg-secondary: #33291E`; `--text-primary: #F5EDDE` (warm cream); `--text-secondary: #C9B9A3`; `--primary: #A9C25E`; `--secondary: #F08A4B` (button fills flip to bright tokens paired with dark `--bg-primary` text); `--text-success: #9BC06A`; `--text-error: #E8836B`; `--border-default: #5C4A38`; deepen shadows and adjust decorative accents for dark surfaces.
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--radius-handmade: 255px 15px 225px 15px / 15px 225px 15px 255px`; `--shadow-sm: 0 2px 6px rgba(90,70,40,0.12)`; `--shadow-md: 0 10px 26px rgba(90,70,40,0.20)` (warm-tinted, never cold black); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`.
- motion: `--transition-fast: 0.25s ease-in-out`; `--transition-normal: 0.6s ease-in-out` (theme signature); `--ease-standard: ease-in-out`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (with `preconnect`): `Dancing Script` (`--font-display: "Dancing Script", cursive`; logo, hero headline, section titles, badge/eyebrow accents only, never long body text), `Nunito` (`--font-base: "Nunito", sans-serif`; body copy, buttons, forms, footer).
- scale: Fluid `clamp()` sizes; generous line-height `1.6-1.7`.
- icons: Material Symbols Rounded only; zero SVG illustrations (organic illustrations built purely in CSS).

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary-deep` fill, `#FEFEFE` text in light; flips in dark), `.btn--secondary` (`--secondary-deep` fill, `#FEFEFE` text), `.btn--ghost` (transparent, 2px dashed `--border-default`, `--text-primary` text), `.btn-danger` (distinct in both themes); hero primary CTA adds `.handmade-border`; hover "handmade touch": `translateY(-2px) rotate(-0.5deg)` + `--shadow-md`; focus `outline: 2px solid var(--primary); outline-offset: 3px`; active `scale(0.97)`.
- card: `--bg-secondary`, `1-2px solid var(--border-default)` (or `.handmade-border` + dashed stitch modifier), `--shadow-sm`, `--radius-lg`; hover `translateY(-2px) rotate(+-0.5deg)` alternating per card + `--shadow-md`; focus-within border shifts to `--primary`.
- other: Pure vanilla CSS only (no Tailwind/Bootstrap); BEM + exact 3-class utility set `.natural-texture-bg` (pure-CSS linen weave & wood grain via layered `repeating-linear-gradient`/`radial-gradient` at <=6% tint), `.organic-illustration` (pure-CSS uneven `border-radius` blobs e.g. `60% 40% 30% 70% / 60% 30% 70% 40%`, leaf shapes `border-radius: 0 70% 0 70%` + rotation, pseudo-elements, layered gradients), `.handmade-border` (`2px solid var(--border-default)` + `--radius-handmade` + dashed stitch modifier); organic CSS pseudo-element section dividers (oversized uneven `border-radius` curves) or gradual `--bg-primary` tone shifts; IntersectionObserver `.is-visible` fade + 12px staggered rise; omit modal unless brief-justified.

## SECTIONS
- header: Sticky on `--bg-primary`, `1px solid var(--border-default)` bottom; Dancing Script store logo, anchor links (`scroll-margin-top`), Material Symbol theme toggle, mobile `menu` dropdown (`--z-dropdown`).
- hero: Dancing Script headline, warm supporting copy, primary `.handmade-border` CTA + secondary CTA, CSS `.organic-illustration`, `.natural-texture-bg` background.
- features: 3 cards with alternating +-0.5deg hover rotation and handmade/stitched borders.
- how_it_works: 3 numbered steps.
- testimonials: 3 quote cards with ratings.
- pricing: 3 tiers; middle `.card--featured` with Burnt Orange border, slight elevation/scale, overlapping Dancing Script "Most Popular" badge.
- faq: 5-6 themed Q&As (materials, shipping, custom orders, care, returns) in CSS `grid-template-rows: 0fr -> 1fr` accordion with 180deg rotating `expand_more`.
- cta: Warm accent band with newsletter `.input-group` (valid `check_circle`, invalid `--text-error` + icon) resolving through loading to "You're on the list!" via `aria-live`.
- footer: Earth Brown (`--accent-earth`) bg in light mode / deepened espresso in dark mode, paired with cream text; secondary link columns (Shop, Support, Company), Material Symbol social icons, copyright.

## DO / DONT
- do: Write 100% vanilla CSS (zero frameworks); build all organic blobs/leaves/textures/dividers purely in CSS; transition explicit properties (`transform`, `box-shadow`, `border-color`, `background-color`, `color`) at `--transition-normal`; use warm espresso/cream in dark mode.
- dont: Never add Tailwind or Bootstrap; never use SVG illustrations or image files for textures; never use cold blue-black dark palettes or cold black shadows; never use `Dancing Script` for long body text or Sky/Rose/Stone accents for body text; never add unrequested modals or placeholders.
