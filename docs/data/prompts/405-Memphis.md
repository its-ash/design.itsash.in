# THEME: Memphis
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s Memphis Group; vibrant, geometric, bold, postmodern, playful, anti-minimalist; sharp corners, 3px borders, hard zero-blur offset shadows, rotated badges & floating CSS geometry
- brand: energetic, fun, bold English voice; coherent fictional brand (product name, tagline, features, personas, plans, FAQs); no lorem ipsum

## TOKENS
- light: `--primary:#FF1493` (hot pink); `--secondary:#0066FF` (electric blue); `--accent-yellow:#FFD700`; `--accent-red:#FF3333`; `--mint:#00E5A0`; `--coral:#FF7F50`; `--purple:#9B59B6`; `--turquoise:#1ABC9C`; `--bg-primary:#FEFEFE` (never `#FFFFFF`, w/ CSS pattern overlays); `--bg-secondary`; `--text-primary`; `--text-secondary`; `--text-success` (mapped to `--mint`); `--text-error` (mapped to `--accent-red`); `--border-default` (3px solid via `--border-color`), `--border-error`, `--border-success`. Contrast: `#FF1493`, `#FFD700`, `#00E5A0`, `#FF7F50`, `#FF3333` fills pair w/ near-black `#111111`-family text; `#0066FF` pairs w/ white text; never yellow text on light bg or white text on pink/yellow body copy
- dark: full reskin under `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; deep navy/purple bg (`#16162A`-family), light text (`#FEFEFE`-family), borders & `--shadow-color` flip to bright accent colors so shapes pop; header toggle (`dark_mode`/`light_mode`)
- shape: `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px` (sharp corners); `--radius-circle:50%` (circles, icon tiles, avatar dots); `--shadow-sm:4px 4px 0 var(--shadow-color)`; `--shadow-md:8px 8px 0 var(--shadow-color)` (`--shadow-color` near-black light / bright accent dark; zero blur); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; `--rotate-decor:6deg`; `--rotate-hover:3deg`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard`; scroll pop-ins (`scale(0.9) rotate(-4deg) -> scale(1) rotate(0)` overshoot ease via `.is-visible` + `IntersectionObserver`); staggered float/wobble on decor; 5-15deg hover rotation on geometric decor (buttons/cards cap at 3deg); disable all under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poppins` (`400;600;700;800;900`) bound to `--font-base:'Poppins', sans-serif`
- scale: headings/display `700-900` (hero `900` w/ per-word accent color classes); body `400/600`
- icons: Google Material Symbols (Rounded) for all UI icons (`dark_mode`, `light_mode`, `menu`, `star`, `check`, `check_circle`, `error`, `expand_more`, `progress`/`sync`, social); decorative squiggles/zigzags via CSS-only gradients/`border-image`/`clip-path:polygon()` or SVG data-URIs in `style.css` (never inline `<svg>` in HTML)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--outline`, `.btn--danger` (`#FF3333` + near-black text, distinct in both themes); `3px` solid border, `--shadow-sm`, `0px` radius, `700+` text; hover `translate(-2px,-2px)`, `--shadow-md`, `rotate(var(--rotate-hover))`; active `scale(0.97)` + shadow collapses to `0` (stamp effect); loading CSS spinner or rotating `progress`/`sync` icon; success flips to mint w/ `check_circle`
- card: `.card` flexbox column, `--bg-secondary`, `3px` solid border, `--shadow-sm`, `--radius-md` (`0px`); hover `translateY(-2px)` + up to `3deg` tilt + `--shadow-md` (corner decor rotates 5-15deg); `:focus-within` border shifts to `--secondary`; CSS shimmer skeleton + empty fallback (large Material Symbol + text)
- other: `.input-group` w/ thick focus ring, valid mint border + `check_circle`, invalid `--border-error` + red helper + `error`; FAQ `.accordion__item` w/ `expand_more` 180deg rotation & `grid-template-rows:0fr -> 1fr`; decorative shapes `aria-hidden="true"`, `pointer-events:none`, clipped via `overflow:hidden` on decorated sections

## SECTIONS
- header: sticky; two-tone Poppins 900 wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, mobile `menu` hamburger -> keyboard-accessible slide-down panel
- hero: CSS `radial-gradient` dot pattern + scattered triangles (`clip-path:polygon()`), circles (`50%`), zigzag strips & squiggles (`aria-hidden`); oversized Poppins 900 headline w/ per-word accent classes, subheadline, `.btn--primary` + `.btn--outline`, rotated sticker badge; staggered pop-in
- features: heading w/ squiggle underline; 3 `.card`s each w/ rotated colored Material Symbol tile (pink/blue/yellow accents), title, description
- how_it_works: 3 numbered circles (thick borders, alternating accents) connected by dashed/zigzag CSS line; stacked on mobile
- testimonials: 3 cards w/ alternating accent borders, 5 Material `star` icons (`aria-label="Rated 5 out of 5"`), quote, CSS accent circle avatar w/ bold initials (no images), name, role
- pricing: 3 `.card`s; middle tier highlighted w/ rotated hot-pink "MOST POPULAR" sticker badge, distinct bg, slight scale/elevation, `.btn--primary` (others `.btn--outline`), `check` icon feature lists
- faq: 5-6 Q&A accordion items, thick borders, chevron rotation, animated CSS expansion
- cta: full-width bold band (electric blue or hot pink w/ subtle pattern + paired contrast text), headline, email capture form (~1s simulated loading -> `aria-live` success)
- footer: contrasting band; brand + tagline, 2-3 secondary link columns (Product/Company/Support), Material Symbol social buttons w/ focus rings, copyright; link hover accent shift + underline

## DO / DONT
- do: Tailwind (`@layer`/`@apply` mapped to vars) or clean custom CSS; BEM exclusively (`block__element--modifier`); clip absolute decor w/ `overflow:hidden`
- dont: soft/blurred drop shadows; rounded corners on buttons/cards; raw inline `<svg>` in HTML; `#FFFFFF`; external images for avatars/shapes; raw hex in markup/utilities; mixing naming conventions
