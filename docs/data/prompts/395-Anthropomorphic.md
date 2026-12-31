# THEME: Anthropomorphic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Whimsical, character-driven, playful, vintage storybook (Victorian illustration -> modern mascot design)
- brand: Coherent fictional animal-run brand (e.g., woodland goods company or storybook club); charming, warm English storybook voice; zero lorem ipsum; zero images or SVGs (CSS shapes + Material Symbols only)

## TOKENS
- light: "Storybook Morning" (default): `--bg-primary: #FFF5E1` (Soft Cream); `--bg-secondary: #FEFEFE` (never `#ffffff`); `--text-primary: #5C3D2E` (Forest Brown); `--text-secondary: #8A6D57` (muted brown); `--primary: #E8A840` (Warm Honey, borders/fills/accents only, never text on cream); `--secondary: #87CEEB` (Sky Blue, focus rings/accents); `--border-default: #E8A840`; `--text-success`/`--border-success: #6B8E4E` (Leaf Green); `--text-error`/`--border-error: #C7442E` (warm brick red); rotating secondary accents `--accent-pink: #F5C6C6`, `--accent-green: #6B8E4E`, `--accent-orange: #E87040`, `--accent-lavender: #B8A9D4`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` guarded with `:not(.light)`: `--bg-primary: #2B1F17`; `--bg-secondary: #3A2A1F`; `--text-primary: #FFF5E1`; `--text-secondary: #D9C3AC`; `--text-success`/`--border-success: #9BC178`; `--text-error`/`--border-error: #F2937B`; `--shadow-sm: 4px 4px 0 rgba(0,0,0,0.35)`, `--shadow-md: 6px 6px 0 rgba(0,0,0,0.45)`
- shape: `--radius-sm: 20px`, `--radius-md: 24px`, `--radius-lg: 30px` (plus asymmetric hand-drawn radii e.g. `24px 28px 22px 26px`); hard-offset sticker shadows `--shadow-sm: 4px 4px 0 rgba(92,61,46,0.15)`, `--shadow-md: 6px 6px 0 rgba(92,61,46,0.22)` (never blurry); 2px solid Honey borders; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy); `--transition-fast: 150ms ease-out`, `--transition-normal: 300ms var(--ease-standard)`; gentle looping `translateY(+/-6px)` float on hero mascot elements; staggered bounce-in entrances; disable transforms/floats/bounces under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Nunito` (400/600/700/800/900) -> `--font-base: 'Nunito', sans-serif`
- scale: Fluid `clamp()` sizing; headings Nunito 800-900 (`h1` 900); buttons Nunito 700
- icons: Google Material Symbols Rounded (`FILL 1` for character accents) via Google Fonts; CSS-only mascots built from rounded face circles + pseudo-element ear circles + `pets`, `cruelty_free`, `flutter_dash`, `sentiment_satisfied` symbols + floating leaf/star/heart badges; zero SVG, images, or emojis

## COMPONENT OVERRIDES
- btn: `.btn` `--radius-md`, Nunito 700; `.btn--primary` (Honey fill, Forest Brown text ~4.7:1, 2px border, `--shadow-sm`); `.btn--secondary` (cream fill, Honey border); `.btn--ghost`; `.btn--danger` (brick/coral); sticker-lift hover `translateY(-2px)` + `--shadow-md`; `:focus-visible` `3px solid var(--secondary)` 2px offset; active `scale(0.97)`; `.btn--loading` rotating border circle; `.btn--success`/`.btn--error` with `check_circle`/`error`
- card: `.card` `--bg-secondary`, `2px solid var(--border-default)`, asymmetric hand-drawn border-radius (`24px 28px 22px 26px`), `--shadow-sm`; hover `translateY(-2px)` up to `-4px` + `rotate(-0.5deg)` + `--shadow-md` bouncy ease; `:focus-within` shifts border to `var(--secondary)`; `.card--skeleton` shimmer; `.card--empty` Material Symbol + guidance
- other: `.input-group` (`--radius-sm`, 2px borders, 44px min height, `.is-valid`/`check_circle`, `.is-invalid`/`error` + `aria-describedby` `<p>`); pricing modal (fixed `rgba(92,61,46,0.5)` backdrop, `--bg-secondary`, asymmetric `--radius-lg`, 2px Honey border, `--shadow-md`, `scale(0.9)->1` bouncy ease, `.modal--loading`); FAQ `grid-template-rows: 0fr -> 1fr` + 180deg chevron; scalloped section edges via `repeating radial-gradient` dividers; handcrafted framework-free custom CSS (if Tailwind used, map via `@layer`/`@apply` to token classes)

## SECTIONS
- header: Sticky translucent `--bg-primary` + `blur(8px)`, 2px Honey bottom border; Material Symbol in Honey circle + brand name, anchor nav, `light_mode`/`dark_mode` toggle (`aria-live` announcement), primary CTA, mobile `menu`/`close` panel (`--z-dropdown`); `scroll-margin-top` matching header height
- hero: Warm gradient bg (honey-tinted cream -> soft peach light; deep brown -> warm umber dark) + scalloped bottom edge; 2-col flex (copy left, CSS mascot scene right in large asymmetric-radius card + 2-3 floating symbol badges); eyebrow badge, `h1` (900), subcopy, `.btn--primary` + `.btn--secondary`, trust row (paw avatars + "Loved by 10,000 woodland friends" + filled `star`s)
- features: Eyebrow + `h2` + copy; 3 `.card`s (`flex: 1 1 280px`) rotating Sky Blue / Blush Pink / Leaf Green accents, Material Symbol in accent badge, `h3`, 2-3 lines copy
- how_it_works: 3 steps in flex row -> col; numbered Honey badges (`1`/`2`/`3`, brown numerals), Material Symbol, `h3`, copy, connected by 3px dashed Honey "forest path" (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards rendering `.card--skeleton` shimmer briefly on first load before revealing content (zero layout shift); filled `star` rating, quote, accent circle avatar + character symbol/initials + name & role (e.g., "Barnaby the Badger - Village Baker")
- pricing: 3 tiers: "Acorn" (starter), "Honeycomb" (featured: thicker Honey border, "Most Popular" ribbon badge, `--shadow-md`, slight desktop scale, `.btn--primary`), "Grand Oak" (premium); `check_circle` feature lists + "View details" trigger opening pricing modal
- faq: 5-6 storybook Q&As in max-width ~760px container
- cta: Full-width warm gradient banner with scalloped top & bottom edges, decorative corner symbols, `h2`, copy, email `.input-group` + `.btn--primary` (~800ms loading -> green `check_circle` + "Welcome to the club!" `aria-live`), microcopy "No spam - only postcards."
- footer: Forest Brown surface (light) / elevated brown (dark) with cream text; brand + tagline, 3 link columns (Company: About, Careers, Contact; Resources: Help Center, Storybook, Community; Legal: Privacy, Terms), social Material Symbols, JS-injected copyright year

## DO / DONT
- do: Use hard-offset sticker shadows, asymmetric radii, bouncy `cubic-bezier(0.34,1.56,0.64,1)`, scalloped `radial-gradient` dividers, and pre-paint theme init
- dont: Never use Warm Honey `#E8A840` as text on cream backgrounds; never use `#ffffff` or blurry shadows; never use SVGs, images, or emojis
