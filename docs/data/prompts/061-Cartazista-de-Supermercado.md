# THEME: Supermarket Cartazista
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: contemporary Brazilian popular-retail sign-painter ("Cartazista") Retro & Pop aesthetic; handmade vernacular lettering, fluorescent neon fills, price-tag ribbons, thick marker borders, hard offset shadows, dense promotional layouts, paper-poster textures; loud playful "supermarket barker" voice (short ALL-CAPS headlines, exclamation marks, price-forward copy)
- brand: "PosterPop" (online tool for small shop owners to design and print supermarket promotional posters); English copy only (translate retail cues: OFERTA -> SALE, PRECO -> PRICE, LEVE 3 -> 3 FOR)

## TOKENS
- light: default/primary presentation (required despite dark mode); `--primary:#FF6600; --accent-pink:#FF10F0; --accent-yellow:#FFFF00; --accent-green:#00FF00; --accent-magenta:#FF00FF; --secondary:#0066CC; --bg-primary:#FFFBEA; --bg-secondary:#FEFEFE; --text-primary:#0A0A0A; --text-secondary:#4A463C; --text-success:#0B7A0B; --text-error:#C40000; --border-default:#000000; --border-error:#C40000; --border-success:#0B7A0B; --ink:#000000; --shadow-hard:5px 5px 0 var(--ink); --shadow-hard-sm:3px 3px 0 var(--ink); --focus-ring:#000000`; neon fills (`#FFFF00`, `#00FF00`, `#FF6600`, `#FF10F0`) always carry black text/icons; neon text allowed only on black/dark surfaces
- dark: "neon on black" via `html.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary:#0A0A0A; --bg-secondary:#161616; --text-primary:#FEFEFE; --text-secondary:#C9C9C9; --ink:#FEFEFE; --border-default:#FEFEFE; --focus-ring:#FEFEFE`; hard shadows switch to `#FEFEFE` (or neon accent); neon fills keep black text; neon text legible on dark bg; lightened error/success text
- shape: `--radius-sm:0px; --radius-md:4px; --radius-lg:8px` (sharp-cornered; ribbons/starbursts use `clip-path`); CSS-only paper texture (layered `radial-gradient` speckles + `repeating-linear-gradient` fiber at 2-4% opacity on `--bg-primary` and dark bg); `--spacing-gap:1.5rem; --z-dropdown:100; --z-modal:1000; --z-toast:1100`
- motion: `--transition-fast:150ms; --transition-normal:250ms; --ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; keyframes for shimmer, `.ticker` marquee (`translateX`), spinner; reduced motion disables marquee, scroll reveals, rotations, and spinner motion

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Anton` (`--font-display`, `'Impact'` allowed only as system fallback after `'Anton'`), `Oswald` (`--font-base`, 400 body / 700 buttons), `Permanent Marker` (`--font-hand`)
- scale: headings/buttons/labels `text-transform: uppercase`; display >=48px `letter-spacing:-0.5px`; small-caps `letter-spacing:1-2px`; colored display text `text-shadow:2px 2px 0 rgba(0,0,0,0.2)`
- icons: Google Material Symbols exclusively (`local_offer`, `brush`, `print`, `star`, `check_circle`, `error`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `close`, `arrow_forward`, `shopping_bag`)

## COMPONENT OVERRIDES
- btn: 3-4px solid `var(--ink)` border, `box-shadow:var(--shadow-hard-sm)`, uppercase Oswald 700; `.btn--primary` (orange + black text), `.btn--secondary` (paper + black text), `.btn--accent` (yellow + black text), `.btn--danger` (`#FF0000` fill + white text, distinct in both themes); hover `translate(-2px,-2px)` + `5px 5px 0`; focus `3px solid var(--focus-ring)` offset `3px`; active `scale(0.97) translate(2px,2px)` + `1px 1px 0` stamp press
- card: 4px solid `var(--ink)`, `box-shadow:var(--shadow-hard)`; focus-within border shifts to neon accent; `.card--featured` stacked neon border + ribbon + elevation
- other: `.starburst` (`clip-path` polygon, neon `#FF10F0`/`#FFFF00` fill, simulated marker border via larger black pseudo-element or `drop-shadow`, black Anton text); `.ribbon` (notched `clip-path` price tag); `.tape` (semi-transparent rotated fita crepon corner strips); `.ticker` (continuous `translateX` loop, duplicated content `aria-hidden="true"`, pauses on hover/focus); `.accordion` (`grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg); offset neon rectangles + thick marker underline behind section headings

## SECTIONS
- header: sticky cream bar, 4px black bottom border, `z-index:var(--z-dropdown)`; Anton wordmark + small starburst dot; nav (Features, How It Works, Pricing, FAQ) with marker-underline hover; theme toggle; `.btn--primary` "GET STARTED"; mobile `menu` panel
- hero: 2-col flex; left: kicker ribbon ("LIMITED TIME!"), giant multi-line Anton `h1` with each line on its own neon block, subcopy, `.btn--primary` "START FREE" + `.btn--secondary` "SEE PRICING", Permanent Marker trust line ("No credit card needed!"); right: CSS cartaz poster mock (paper card, `.tape` corners, `.starburst` "50% OFF!", `.ribbon` "WAS $99 -> NOW $19", dense offer lines); `.ticker` marquee directly below
- features: 3 `.card`s; offset color-block heading; Material icon in neon square (black border, hard shadow), uppercase `h3`, copy, corner ribbon tag (Templates, Handmade Fonts, Print-Ready Export)
- how_it_works: 3 steps with giant Anton numerals (1, 2, 3) in neon squares, dashed CSS marker arrows (vertical rail on mobile); Pick a template -> Make it yours -> Print & sell
- testimonials: 3 `.card` taped paper notes with subtle `+-1.5deg` `:nth-child` rotation (overflow-guarded); 5 filled `star` icons; quote; name + role signed in Permanent Marker
- pricing: 3 `.card` tiers; middle `.card--featured` with "BEST DEAL!" `.starburst`, stacked neon border, `.btn--primary`; giant Anton price inside `.ribbon` tag; `check_circle` feature icons; others `.btn--secondary`
- faq: 5-6 `.accordion` items
- cta: full-bleed black banner with neon starbursts, huge Anton headline ("DON'T MISS OUT!"), email `.input-group` + `.btn--accent` button, secondary CTA button
- footer: black bg, cream text; brand + tagline; Product / Company / Support link columns pointing to real page anchors; Material social icons; copyright line

## DO / DONT
- do: apply stored `theme` as first statement in `script.js`; guard `body` with `overflow-x: clip` for rotated notes/tape
- dont: put yellow or green text on cream/white backgrounds; use `#ffffff` bg; use dead `href="#"` footer links without real anchors; use inline SVGs or raster poster images
