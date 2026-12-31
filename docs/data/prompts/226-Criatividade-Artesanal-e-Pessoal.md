# THEME: Artisanal & Personal Creativity (Art & Illustration)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ "Digital Human Touch"; personal, creative, approachable, bespoke, authentic, friendly; CSS-only hand-drawn icon illustrations, journal typography, crumpled-paper textures, pencil-effect borders, progressive "drawing" hover micro-interactions, "sketch" section transitions
- brand: small-business creative consulting firm (e.g. `"The Sketchpad Studio"`); warm, first-person, jargon-free English copy like a note from a trusted creative friend

## TOKENS
- light: ENFORCED INITIAL DEFAULT on first visit (override `prefers-color-scheme`, per light-only brief); `--primary:#40E0D0` (Turquoise); `--secondary:#FFD700` (Mustard Yellow); `--accent-coral:#FF7F50`; `--accent-mint:#98FB98`; `--accent-lavender:#E6E6FA`; `--accent-tan:#D2B48C` (pencil tone); `--bg-primary:#FDFBF5` (warm paper white, never `#ffffff`; `#fefefe` if white needed); `--bg-secondary:#F0F0F0`; `--bg-accent:#E6E6FA` (alternating sections); `--text-primary:#333333`; `--text-secondary:#59544C`; `--text-success:#1F7A4D` (darkened mint; `#98FB98` decorative fill only); `--text-error:#B3261E` (darkened coral; `#FF7F50` decorative fill only); `--text-on-fill:#26221C` (ink on turquoise/mustard fills in both themes); `--border-default:#D2B48C` (`1px` dividers, `2px` pencil cards); `--border-success:#1F7A4D`; `--border-error:#B3261E`
- dark: opt-in via visible sun/moon toggle + `localStorage` + `.dark` / `@media (prefers-color-scheme: dark)`; `--bg-primary:#1E1B17` (dark kraft paper); `--bg-secondary:#292520`; `--bg-accent:#322E3A`; `--text-primary:#F7F3EA`; `--text-secondary:#CFC7B8`; `--border-default:#E3CDA4`; `--primary:#4DE5D4`; `--accent-coral:#FF8F66`; `--text-success:#6FD59A`; `--text-error:#FF8A7A`; shadows `rgba(0,0,0,0.4)`; fills keep `--text-on-fill`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:24px`; `--radius-sketch:255px 15px 225px 15px / 15px 225px 15px 255px`; `--radius-sketch-alt` (mirrored values, alternated on adjacent cards); `--shadow-sm`, `--shadow-md`, `--shadow-sketch:4px 4px 0 rgba(51,51,51,0.10)` (offset pencil shadow); `--spacing-gap:1rem`; `--spacing-section:4rem`; `--z-dropdown:10`; `--z-modal:50`; `--z-toast:60`
- motion: `--transition-fast:0.25s`; `--transition-normal:0.6s`; `--ease-standard:ease-in-out`; progressive drawing pseudo-elements (`transform: scaleX(0->1)` or `clip-path`); IntersectionObserver `.is-visible` staggered reveal (`opacity` + `translateY(12px)` + tiny rotation)

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Indie Flower',cursive` (h1-h3, buttons, step numbers, sticky notes, journal accents); `--font-base:'Nunito',sans-serif` (body copy 16-18px, `line-height:1.6`, `max-width:65ch`; pure cursive body forbidden)
- scale: fluid sizing; `max-width:72rem` centered container
- icons: Google Material Symbols (Rounded); hand-drawn look built solely via CSS (wobbly radii, sketch shadows, doodle underlines, paper textures) around Material Symbols; `auto_stories`, `brush`, `storefront`, `local_cafe`, `draw`, `trending_up`, `star`, `check`, sun/moon toggle

## COMPONENT OVERRIDES
- btn: Indie Flower label, `--radius-sketch`; `.btn--primary` (turquoise fill + `--text-on-fill`), `.btn--secondary` (paper fill + `2px` tan pencil border), `.btn--danger` (deep coral fill); hover progressive "drawing" underline/border `scale(0->1)` (`transform-origin:left`) + `--shadow-sketch` growth; focus dashed `2px` pencil ring in `--primary`
- card: `--bg-secondary` or paper fill, `2px` `--border-default` pencil border + `--radius-sketch` / `--radius-sketch-alt`, `--shadow-sketch`; hover `translateY(-2px)` + pseudo-element border draw + deeper shadow
- other: `@layer` (`reset`, `tokens`, `base`, `layout`, `components`, `utilities`); express `.hand-drawn-icon`, `.journal-text`, `.crumpled-paper-bg` as strict BEM modifiers (e.g. `.card__icon--hand-drawn`, `.hero__note--crumpled`)

## SECTIONS
- header: slim sticky header, Indie Flower wordmark (`"The Sketchpad Studio"`), anchor links (Features, How It Works, Pricing, FAQ), sun/moon toggle
- hero: kicker line, oversized Indie Flower H1 (e.g. `"Big ideas for small businesses - drawn by hand, made to stick."`) w/ self-drawing doodle underline on load, warm subcopy, `"Start a Project"` primary + `"See How It Works"` secondary, slightly rotated crumpled sticky-note quote card, CSS squiggle/star doodles, crumpled-paper bg
- features: 3 `.card`s: Brand Storytelling (`auto_stories`), Creative Direction (`brush`), Down-to-Earth Marketing (`storefront`); Material Symbol in sketch-circle, Indie Flower title, 2-3 friendly sentences, hover draw
- how_it_works: 3 steps: 01 `"Let's Chat"` (`local_cafe`), 02 `"We Sketch the Plan"` (`draw`), 03 `"You Watch It Grow"` (`trending_up`); journal numbers, CSS dashed pencil connector (hidden/vertical on mobile), staggered scroll reveal
- testimonials: 3 quotes from named small-business owners (Mara - Flour & Fern Bakery; Diego - Terra Cotta Pottery Studio; June - Dog-Eared Books); 5 `star` icons, hand-drawn quote mark, crumpled note-card styling w/ alternating +-1deg rotations
- pricing: 3 tiers: `"The Sketch"` ($290 one-time brand starter), `"The Masterpiece"` ($890/mo, featured w/ mustard `"Most Popular"` badge & elevated sketch border), `"The Bespoke"` (custom quote); `check` icon lists + per-tier CTA
- faq: 5-question accordion (who it's for, timelines, remote work, existing brands, payments)
- cta: journal sign-off headline (`"P.S. - your business deserves a story worth telling."`), email form (mint border + check on valid) + loading->success state
- footer: secondary links (About, Services, Work, Privacy Policy, Terms), social Material Symbols, dynamic copyright year, warm one-line sign-off
- extra: crumpled paper = layered low-opacity radial/`repeating-linear-gradient`; pencil borders = `2px` `--border-default` + `--radius-sketch` (+ optional offset second border via `box-shadow`)

## DO / DONT
- do: default to light mode on first visit (opt-in dark via toggle); alternate `--radius-sketch` / `--radius-sketch-alt` on adjacent cards; express brief utility classes as strict BEM modifiers
- dont: use `#ffffff`, pure cursive for body copy, raw `#98FB98`/`#FF7F50` for text, inline SVGs, image files, or `transition: all`
