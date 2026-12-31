# THEME: Delicate Rococo (Rococo Delicado)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 18th-century French Rococo; ornate, playful, elegant; pastel Versailles salon with gilded scrollwork, shell motifs, floral garlands, ornate mirror frames, whimsical flourishes
- brand: "Atelier Céleste - A Rococo Illustration House" (exact name); boutique Art & Illustration studio; polished English copy in-character, zero lorem ipsum

## TOKENS
- light: `--primary: #FADADD` (Pastel Pink); `--secondary: #B0E0E6` (Powder Blue); `--accent-gold: #FFD700` (Gilded Gold); `--accent-mint: #98FF98` (Mint Green, surfaces/badges ONLY, never text); `--accent-lavender: #E6E6FA` (Lavender); `--bg-primary: #FFFDD0` (Cream canvas); `--bg-secondary: #FEFEFE` (near-white cards, never `#ffffff`); `--bg-tertiary: #E6E6FA` (alternate panels); `--text-primary: #5C4033` (Warm cocoa); `--text-secondary: #7A5C49` (Soft cocoa); `--text-success: #2E7D4F` (Deep leaf green); `--text-error: #B3453F` (Dusty crimson); `--border-default: #FFD700` (Gilded 1px hairlines); `--border-success: #2E7D4F`; `--border-error: #B3453F`; emboss token (`text-shadow: 1px 1px 0 #FFFFFF`) on display headings over pastel panels
- dark: "Candlelit Salon" fallback defined under `@media (prefers-color-scheme: dark)` and `.dark` hook (deep plum/umber surfaces, champagne-cream text, retained gilded accents); EXCEPTION: client spec marks dark mode unsupported, so render NO theme toggle, do NOT persist theme choice, light Rococo palette is canonical, dark tokens activate only via system preference
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm: 0 2px 6px rgba(92, 64, 51, 0.08)`; `--shadow-md: 0 4px 8px rgba(0, 0, 0, 0.1)`; `--shadow-lg: 0 10px 24px rgba(92, 64, 51, 0.16)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-playful: cubic-bezier(0.34, 1.56, 0.64, 1)` (gentle overshoot); `@keyframes shimmer-effect` (3s infinite soft gold light sweep on gold borders, badges, featured pricing frame); gentle float/drift on ornaments + scroll fade-up reveals (off under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Great Vibes', cursive`; `--font-base: 'Cormorant Garamond', serif`; `--font-ui: 'Montserrat', sans-serif`; custom CSS + strict BEM recommended
- scale: `Great Vibes` ONLY for hero headline, section titles, drop caps, large numerals (>=24px, never body/buttons/nav); `Cormorant Garamond` body >=17px, line-height 1.6-1.75; `Montserrat` letter-spaced small-caps for eyebrows, buttons, nav, badges, form labels
- icons: Google Material Symbols Rounded; signature glyphs: `menu`, `close`, `check`, `star`, `expand_more`, `mail`, `error`

## COMPONENT OVERRIDES
- btn: Montserrat small-caps label; `.btn-primary` gilded gold gradient + cocoa text (`#5C4033`); `.btn-outline` transparent + gold hairline + cocoa text; `.btn-danger` dusty crimson (`#B3453F`) distinct on cream; hover brightness lift + `--shadow-md`; focus two-tone ring (cocoa outline + `--accent-gold` halo); active `scale(0.97)` with `--ease-playful`; loading CSS gilded border spinner
- card: `.card` `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + brightened gold border; variants `.card--tint-pink` / `--tint-blue` / `--tint-lavender`, `.card--mirror` (double gold borders + inset `box-shadow` rings), `.card--featured` (gilded gradient frame, `--shadow-lg`, elevation)
- other: `.input-group` focus gold ring, valid `--border-success` + `check`, invalid `--border-error` + crimson helper + `error`; "Commission Inquiry" modal (`--z-modal`, `--transition-normal`); FAQ chevron rotates 180deg (`grid-template-rows`, `--transition-normal`); CSS-only decorative motifs (layered `radial-gradient`/`conic-gradient` florals, `repeating-linear-gradient` gilded pinstripes, pseudo-element border-radius gold scrollwork arcs, fan-shaped shell dividers; if `floral-rococo.png` referenced, layer with `background-blend-mode: soft-light` over complete CSS-gradient floral fallback)

## SECTIONS
- header: sticky cream translucency + gold hairline bottom border; Great Vibes wordmark, Montserrat nav links; no theme toggle; mobile menu (`menu`/`close`, `--z-dropdown`)
- hero: asymmetric 2-part layout: offset Great Vibes headline with emboss shadow, eyebrow, 1-line promise, `.btn-primary` "Commission an Artwork" (-> Pricing) + `.btn-outline` "Browse the Atelier" (-> Features); opposite ornate-mirror-framed showcase panel (CSS-drawn frame around gradient canvas, drifting flourishes, shimmer); CSS fan-shaped shell-motif divider below
- features: 3 cards ("The Atelier's Graces": Custom Illustration, Gilded Portraiture, Pattern & Ornament Design); Material Symbol inside gilded circular medallion, title, 2-3 lines copy; rotating pastel tints (pink/blue/lavender); middle card vertically staggered (+/-12-20px)
- how_it_works: 3 steps (Consultation, Sketch & Approval, Gilded Delivery); gilded numbered medallions (01/02/03) joined by dotted gold garland; horizontal desktop / vertical mobile; playful flourishes between steps
- testimonials: 3 ornate mirror-frame cards on rotating pastel tints; oversized Great Vibes quotation mark; small-caps client name + role; gold `star` icons + textual/visually-hidden rating
- pricing: 3 tiers: Petite Commission (from $180, `.btn-outline`), Grand Portrait (from $450, featured: gilded gradient frame, `--shadow-lg`, elevation, "Most Cherished" shimmer badge, `.btn-primary`), Royal Patron (by consultation, `.btn-outline`); gold `check` feature lists; CTAs open "Commission Inquiry" modal (no payment logic)
- faq: 5-6 questions (commissions, timelines, formats, revisions, licensing) with gold hairline separators
- cta: full-width pastel-gradient band with CSS floral pattern; Great Vibes headline; `.input-group` "Join the Salon" email capture + large `.btn-primary` opening inquiry modal
- footer: lavender or cream surface with gilded scrollwork top border; brand blurb + small CSS scrollwork flourish; primary section links + secondary links (About the Atelier, Journal, Privacy, Terms, Contact); Material Symbol social icons; copyright
- extra: asymmetry via staggered offsets (+/-12-20px), rotated ornaments (+/-2-3deg), edge-bleeding decorations while keeping text cleanly aligned; abstract cherubic playfulness via drifting pastel orbs, dotted garland arcs, gilded flourishes

## DO / DONT
- do: pair every pastel/gold/cream surface with cocoa text (`--text-primary` / `--text-secondary`, >=4.5:1); draw all rococo ornaments in CSS; reserve Great Vibes for >=24px display; omit theme toggle
- dont: place white or pastel text on pastel backgrounds; use `#98FF98` mint for text (decoration only); use `#ffffff`; depend on `floral-rococo.png`; use literal cherub illustrations, inline SVGs, emoji, or ragged text alignment
