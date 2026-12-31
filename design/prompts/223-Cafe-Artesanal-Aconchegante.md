# THEME: Cozy Artisanal Coffee Shop (Nature & Organic)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Local Charm; handmade, cozy, rustic, authentic, warm, inviting, local, friendly; coffee bean & bread CSS illustrations, chalkboard typography, wood & burlap (jute) textures, dashed stamp borders, "visual aroma" steam hover micro-interactions, curved organic transitions
- brand: English copy only (zero Portuguese); fictional English artisanal coffee shop & bakery (e.g. "Ember & Crumb - Artisanal Coffee & Bakery")

## TOKENS
- light: ENFORCED DEFAULT (client Light-Mode-only art direction); `--primary:#6F4E37` (Coffee Brown); `--secondary:#FFDAB9` (Peach); `--bg-primary:#FFFDD0` (Cream Beige); `--bg-secondary:#FEFEFE` (never `#FFFFFF` on surfaces); `--text-primary:#6F4E37`; `--text-secondary:#55606C` (darkened Slate Gray for AA on cream; raw `#708090` large/decorative only); `--text-success:#2E7D4F` (AA deep green; raw `#98FB98` fill w/ dark text only); `--text-error:#DC143C`; `--border-default:#D2B48C`; `--border-error:#DC143C`; `--border-success:#2E7D4F`; `--accent-peach:#FFDAB9`; `--accent-sky:#87CEEB`; `--accent-mint:#98FB98`; `--accent-cherry:#DC143C`; `--accent-slate:#708090`; `--chalkboard-bg:#35404D`; `--chalk-text:#FFFDD0`
- dark: automatic `@media (prefers-color-scheme: dark)` + `.dark` fallback tokens ONLY (visible toggle omitted per client Light-Mode-only override); `--bg-primary:#241C16`; `--bg-secondary:#322921`; `--text-primary:#FFFDD0`; `--text-secondary:#D8C8AA`; `--primary:#D2B48C`; `--text-success:#98FB98`; `--text-error:#FF8A96`; `--border-default:#6B5443`; `--border-error:#FF8A96`; `--border-success:#98FB98`; deeper brown shadow alphas
- shape: `--radius-sm:6px`; `--radius-md:14px`; `--radius-lg:28px`; `--radius-organic:255px 15px 225px 15px / 15px 225px 15px 255px`; `--shadow-sm:0 2px 6px rgba(111,78,55,0.12)`; `--shadow-md:0 10px 28px rgba(111,78,55,0.18)` (warm brown-tinted); `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:0.25s ease-in-out` (buttons/links/inputs); `--transition-normal:0.7s ease-in-out` (section reveals, ambient & aroma steam effects); `--ease-standard:ease-in-out`; no `transition: all`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Caveat", cursive` (headings, chalkboard panels, short decorative copy, CTAs >=1.25rem; never body/small labels); `--font-base:"Nunito", sans-serif` (body, UI labels, semibold buttons)
- scale: fluid `clamp()` typography
- icons: Google Material Symbols only (`coffee`, `bakery_dining`, `breakfast_dining`, `local_cafe`, `emoji_food_beverage`, `storefront`, `favorite`, `star`, `check_circle`, `help`, `arrow_forward`, `close`, `shopping_basket`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary` (dashed tan stamp border), `.btn--danger` (`#DC143C` Cherry Red); `--radius-organic` or `--radius-md`; hover warm brightness + `--shadow-md` + rising steam wisp; focus `outline:3px solid var(--accent-cherry)` w/ offset; loading rotating dashed ring or symbol
- card: `--bg-secondary`, `2px dashed var(--border-default)` stamp border, `--radius-organic`, `--shadow-sm`, hover `translateY(-2px)` + "visual aroma" translucent rising steam wisps via `::before`/`::after`; focus-within `--primary` border; skeleton neutral beige shimmer
- other: Tailwind CDN layout utilities permitted + `@layer components` w/ `@apply` in `style.css`; mandatory verbatim utility classes `.coffee-illustration`, `.chalkboard-text`, `.jute-texture-bg` alongside BEM

## SECTIONS
- header: cream translucent w/ backdrop-blur, Caveat logo, anchor nav, `.btn--primary` CTA; mobile hamburger dropdown at `--z-dropdown`
- hero: 2-col desktop (copy + `.coffee-illustration`), stacked mobile; `.chalkboard-text` Caveat headline on `--chalkboard-bg` (chalk-dust speckle + dashed chalk frame, e.g. `"Freshly Baked. Slowly Brewed. Locally Loved."`), Nunito subcopy, `.btn--primary` + dashed stamp secondary CTA, rotated `"Baked Fresh Daily"` dashed cherry stamp badge, 3 inline Material Symbol trust mini-stats; `.coffee-illustration` pure-CSS cup (rounded body, pseudo-element handle, saucer) + animated steam wisps
- features: 3 `.card`s ("Handmade Every Morning", "Locally Roasted Beans", "A Cozy Corner for Everyone"); stamped Material Symbol circle, Caveat title, Nunito copy, aroma hover
- how_it_works: 3 steps (01/02/03) connected by dashed stamp line (`storefront` -> `bakery_dining` -> `favorite`; "Choose Your Treat", "We Handcraft It Fresh", "Sip, Savor, Stay Awhile")
- testimonials: 3 quote `.card`s; `star` ratings (`aria-label`), quote, CSS-initials circular avatars (peach/mint/sky fills w/ dark text), name + descriptor; static grid (or pause-controlled carousel w/ `aria-live="polite"`)
- pricing: 3 USD tiers ("Corner Regular", "The Morning Ritual", "The Family Table"); middle tier featured (`--primary` fill + cream text, `"Most Loved"` cherry stamp badge, subtle scale/lift, inverted `.btn`), `check_circle` feature lists
- faq: 5-6 English Q&As (bean sourcing, gluten-free, hours, reservations, loyalty); `grid-template-rows: 0fr`/`1fr` smooth height; dashed stamp borders + one chalkboard-panel question for variety
- cta: full-width warm panel (peach-to-cream gradient or `.jute-texture-bg`), Caveat headline, newsletter `.input-group` + `"Reserve a Table"` button opening modal ("Reserve a Cozy Table": coffee-brown backdrop, focus trap, `role="dialog"`, `aria-modal="true"`)
- footer: pure-CSS wood-grain bg (layered vertical `repeating-linear-gradient` bands in coffee browns), brand block, 3 link columns (Explore: Menu/Our Story/Locations; Support: Contact/Careers/FAQ; Legal: Privacy/Terms), social Material Symbols, copyright
- extra: `.jute-texture-bg` (two crossed 45deg/-45deg `repeating-linear-gradient` burlap weaves at very low alpha); curved/wavy organic section dividers from `border-radius` ellipses or layered radial gradients + low-alpha warm accent washes; IntersectionObserver `.is-visible` scroll reveals

## DO / DONT
- do: art-direct all textures/illustrations for Light Mode default; allow `#FFFFFF` ONLY inside pure-CSS illustrations (steam, chalk highlights); keep `.coffee-illustration`, `.chalkboard-text`, `.jute-texture-bg` verbatim as block utilities
- dont: render a visible dark-mode toggle; include any Portuguese copy; use `#FFFFFF` for page/section/card surfaces; use `transition: all`, inline SVGs, or external images
