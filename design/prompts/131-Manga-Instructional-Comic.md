# THEME: Panel One - Manga Instructional Comic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Manga; energetic, expressive, narrative; monochrome ink-on-paper reading like comic pages (panels, speech bubbles, beta-flash speed lines, halftone screentones, impact bursts, chapter markers, SFX typography); confident, playful sensei English copy.
- brand: "Panel One" manga-drawing masterclass (Art & Illustration); color appears ONLY in functional success/error state tokens, never as decoration; no lorem ipsum.

## TOKENS
- light: "Paper" (default); `--primary: #000000`; `--secondary: #1A1A1A`; `--bg-primary: #fefefe` (overrides `#FFFFFF`); `--bg-secondary: #f5f5f5`; `--text-primary: #000000`; `--text-secondary: #444444`; `--text-success: #1E6B34`; `--text-error: #B3261E`; `--border-default: #000000`; `--border-error: #B3261E`; `--border-success: #1E6B34`; `--screentone: #CCCCCC`.
- dark: "Inverted Ink" (mandatory, overrides source "Dark Mode: not required"; `@media (prefers-color-scheme: dark)` + `.theme-dark` / `.theme-light` on `<html>`, `localStorage` key `panel-one-theme`, set `color-scheme`); `--primary: #fefefe`; `--bg-primary: #111111`; `--bg-secondary: #1c1c1c`; `--text-primary: #fefefe`; `--text-secondary: #c9c9c9`; `--border-default: #fefefe`; `--screentone: #4a4a4a`; `--text-success: #63D67A`; `--text-error: #FF7A70`; hard offset shadows flip to visible light ink (`#555555`).
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 28px` (speech bubbles); `--shadow-sm: 3px 3px 0 0 var(--primary)`; `--shadow-md: 6px 6px 0 0 var(--primary)` (hard offset shadows, no blur); `--panel-clip: polygon(0 0, 100% 0, 95% 100%, 5% 100%)`; 2-3px solid borders; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 2000`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Single Google Fonts link substituting non-Google "Manga Temple"; `--font-display: 'Bangers', 'Comic Neue', sans-serif`; `--font-body: 'Comic Neue', sans-serif` (400/700); `--font-sfx: 'Permanent Marker', cursive`.
- scale: fluid `clamp()` sizing; breakpoints 640/768/1024px.
- icons: Google Material Symbols (Outlined) only; `font-variation-settings: 'FILL' 1` for filled stars; glyphs: `light_mode`, `dark_mode`, `menu`, `progress`, `close`, `draw`, `grid_view`, `theater_comedy`, `star`, `check`, `check_circle`, `error`, `expand_more`, `mail`, `rss_feed`, `language`.

## COMPONENT OVERRIDES
- btn: 2px solid `--border-default`, `--shadow-sm`, uppercase letter-spaced display font; `.btn--primary` (ink fill, paper text), `.btn--secondary` (paper fill, ink border), `.btn--danger` (error-token fill/border, distinct in both themes); hover `--shadow-md` + 1px lift; focus `outline: 3px solid var(--primary); outline-offset: 2px`; active `scale(0.97)` + shadow collapse; `.is-loading` swaps label to spinning `progress` icon without resizing; `.btn--success` / `.btn--danger`.
- card: Manga panels (`--bg-secondary`, 2-3px solid border, `--shadow-sm`, optional `clip-path: var(--panel-clip)` on decorative variants); hover `translateY(-2px)` + `--shadow-md`; `.card--skeleton` shimmer; `.card--empty`.
- other: Tailwind Play CDN for layout utilities only (Tailwind color utilities forbidden) + BEM in `style.css` (`.panel`, `.panel__title`, `.btn`, `.card--featured`, `.faq__item`, `.is-loading`, `.is-open`); `.input-group` uses 2px black border, paper fill, 44px min height, `--radius-sm`, `0 0 0 3px var(--primary)` focus ring; "Join the Dojo" `.modal` (halftone backdrop, 3px border, `--shadow-md`, scale `0.95 -> 1` + fade); `--z-toast` toast component; CSS devices: beta-flash `repeating-conic-gradient` + radial `mask-image` speed lines, tiled 8-10px `radial-gradient` screentones, 10-point `clip-path` starburst bursts, speech bubbles with CSS tails.

## SECTIONS
- header: Sticky, paper bg, 3px solid bottom border, below `--z-modal`; wordmark "PANEL ONE" (display font) + small impact-burst accent; nav links (Features, Method, Pricing, FAQ); sun/moon toggle; `.btn--primary` "Start Lesson 1" (opens modal); below 768px collapses to `menu` icon + `--z-dropdown` column panel.
- hero: "CHAPTER 01: BEGIN" marker tag; H1 "LEARN MANGA. THE MANGA WAY."; speech-bubble subheadline ("A complete drawing masterclass taught entirely inside a comic. Read it. Trace it. Draw it."); `.btn--primary` "Start Lesson 1" (modal) + `.btn--secondary` "See the Method"; behind headline: beta-flash speed-line burst with clear center mask, rotated SFX "DRAW!!" (`aria-hidden="true"`), edge halftone strips; decorative panels may rotate <= 2deg (never text blocks).
- features: "CHAPTER 02: THE TOOLS"; 3 `.card` panels: "Ink & Line Control" (`draw`), "Paneling & Layout" (`grid_view`, middle card elevated `translateY(-6px)` on desktop), "Character Acting" (`theater_comedy`); icons in starburst `clip-path`.
- how_it_works: "CHAPTER 03: THE METHOD"; 3 step panels connected by dashed CSS border motion-guide line on desktop (stacked mobile): 1 "Study the Panel", 2 "Trace the Flow", 3 "Draw Your Own"; oversized burst number, title, body, "Sensei says:" speech-bubble tip.
- testimonials: "CHAPTER 04: STUDENT WORKS"; 3 speech-bubble cards (paper fill, `--radius-lg`, pseudo-element tails, 2px border) with filled 5-star ratings, quote, name + role ("Yuki T. - Webtoon Artist", "Marcus L. - Art Student", "Sana K. - Indie Illustrator"); staggered desktop offsets; initial ~600ms `.card--skeleton` shimmer before populating (`aria-live`, skipped under reduced motion).
- pricing: "CHAPTER 05: CHOOSE YOUR PATH"; 3 equal-height `.card` tiers (`align-items: stretch`, documented exception): "Rough Sketch" (Free, `.btn--secondary` "Start Free"), "Inked" ($12/mo, featured inverted ink fill + paper text, `--shadow-md`, starburst "MOST POPULAR" badge, high-contrast primary CTA), "Master Sensei" ($29/mo, `.btn--secondary` "Go Master"); Material `check` feature lists.
- faq: "CHAPTER 06: SENSEI ANSWERS"; 5-question accordion (beginner-friendly, materials, traditional vs digital, feedback, cancel anytime) with 180deg rotating `expand_more` chevron.
- cta: "FINAL CHAPTER: YOUR TURN"; full-width panel with dense speed-line burst; H2 "READY? PENCILS UP."; inline `.input-group` email + `.btn--primary` "Send Me Lesson 1"; success shows loading -> success state, toast "Lesson 01 is on its way!", and inline confirmation.
- footer: Inverted ink panel (flips in dark mode); Product (Lessons, Method, Pricing, FAQ) and Support (About, Community, Contact, Privacy, Terms) link columns; Material Symbol contact row (`mail`, `rss_feed`, `language`); copyright + SFX sign-off "~ TO BE CONTINUED ~".

## DO / DONT
- do: Build 100% of artwork in CSS (speed lines, halftones, bursts, speech tails); keep speed-line gradients static under `prefers-reduced-motion: reduce`; invert halftones, speed lines, shadows, and focus rings cleanly in dark mode.
- dont: Never use decorative color (color only in functional success/error tokens); never use `#FFFFFF` (use `#fefefe`); never use Tailwind color utilities, brand logo icons, inline SVGs, emoji-as-icons, or raster images; never rotate text blocks.
