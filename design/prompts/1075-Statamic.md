# THEME: Statamic Editorial Sunset
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial sunset; warm cream-blush canvas, light-weight serif display typography, dark ink + electric lime contrast
- brand: invent fictional brand, product, and English copy; never use "Statamic", logo, trademarks, or product names; BEM naming throughout

## TOKENS
- light: `--color-ink:#191a1b`; `--color-paper-white:#ffffff` (use `#fefefe` where near-white bg needed); `--color-warm-shell:#fdf1ef` (must appear in >=1 section); `--color-driftwood:#beb9b3`; `--color-smoke:#5e5a5a` (descriptions); `--color-graphite:#4e5154`; `--color-iron:#3f3f46`; `--color-mist:#cbd5e0`; `--color-electric-lime:#d4ff4c` (primary CTA text on `#191a1b`, small accents on dark fills only); `--color-lavender-whisper:#cbc2ea` (outline/border color only); `--color-lilac-mist:#d7e5fe`; `--color-blossom:#f5ddee`; `--color-plum-shadow:#4c305a`; `--color-dusk-gradient` & `--color-aurora-wash` (hero `#fdf1ef` top to soft pink bottom)
- dark: `@media (prefers-color-scheme:dark)` + `.dark` + `localStorage` toggle; dark surfaces pair with light text; distinct `.btn-danger` in both themes
- shape: spacing `--spacing-8` to `--spacing-208`, section-gap 64px, card-pad 16px, elem-gap 16px; radii: `--radius-sm:8px` (btns, small cards), `--radius-md:12px` (images), `--radius-lg:16px` (large cards), `--radius-pill:9999px` (pills, icon circles); shadows: `--shadow-sm` (barely-there 1-2px on btns), `--shadow-subtle`..`--shadow-subtle-5`, `--shadow-sm-2`, `--shadow-xl`, `--shadow-xl-2` (dual 1px border + 40px diffuse shadow on large cards); z-index: dropdown/modal/toast tokens
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Fraunces'` (p22-mackinac-pro substitute), weight 300-400 (never 600+), 60-96px (36-60px section heads), leading `1.0-1.2`, tracking `-0.05em`, `#191a1b`, italic for emphasis words; `--font-base:'Lexend'` 300-700, 12-36px; `--font-mono:'JetBrains Mono'` (code-saver substitute) 14px
- scale: hero display 80px Fraunces 300 tracking `-4px`; section heads 36-60px Fraunces; feature title Lexend 20px 600; body Lexend 16-18px 400; footer Lexend 14px 300/400; code/tech JetBrains Mono 14px
- icons: Google Material Symbols/Icons (in 9999px icon circles, check lists, avatars)

## COMPONENT OVERRIDES
- btn: Filled Primary `#191a1b` bg, `#d4ff4c` text, Lexend 16px 500, 8px radius, pad `12px 24px`, `--shadow-sm`; Ghost Outlined: transparent bg, 1.5px `#cbc2ea` border, `#191a1b` text, same sizing
- card: dual elevation (1px border + 40px diffuse shadow on large cards), 8px small / 16px large radius, 16px pad, `--bg-secondary`
- other: Inputs: lavender focus ring; Icon Circle: 9999px radius, lavender (`#cbc2ea`/`#d7e5fe`) or lime (`#d4ff4c` on dark) accent

## SECTIONS
- header: sticky nav bar, transparent over hero, white/`#fefefe` on scroll; includes theme toggle
- hero: full-bleed warm gradient (`#fdf1ef` top to soft pink bottom); centered max-w ~800px stack; 80px Fraunces 300 `#191a1b` tracking `-4px` with 1 italic emphasis word; Lexend 18px 400 subtext; side-by-side filled primary + ghost outlined CTAs + small developer-note ghost link below; partially clipped floating island illustrations (palm trees, toucan, clouds) at left/right edges
- features: 3 cards flex row (stack mobile), alternating `#fdf1ef`/white backgrounds, 64px gap; icon circle + Lexend 20px 600 title + Lexend 16px 400 `#5e5a5a` desc; 1px border + 40px diffuse shadow
- how_it_works: centered 36-60px Fraunces headline; 3 steps with numbered icon circles connected by horizontal line desktop / vertical mobile
- testimonials: `#fdf1ef` warm-shell section; 2-3 quote cards with Material avatar icon circle, name, role, Lexend quote
- pricing: 3 tiers flex row; display serif price, check-icon feature list, CTA; middle tier highlighted with `#191a1b` dark fill or `#cbc2ea` lavender border
- faq: accessible `<details>`/`<summary>` or toggle accordion; Lexend 16px 500 Q, Lexend 14px A
- cta: `#fdf1ef` warm-shell section; centered Fraunces headline, subtext, single filled primary CTA
- footer: dark `#191a1b` surface with light text (or `#fdf1ef`), multi-col link grid, logo, copyright, Lexend 14px 300/400, theme toggle

## DO / DONT
- do: include `#fdf1ef` in >=1 section; pair Fraunces 300-400 display with Lexend UI & JetBrains Mono 14px; enforce max 1 vivid color per surface; follow 8/12/16/9999px radius system
- dont: never use "Statamic" or trademarks; never use `#d4ff4c` lime on light backgrounds; never use `#cbc2ea` lavender as a bg fill (outline only); never use weight 600+ on Fraunces display headings; never break serif/sans pairing; never default near-white bg to `#ffffff` (use `#fefefe`)
