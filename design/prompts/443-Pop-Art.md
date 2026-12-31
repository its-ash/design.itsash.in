# THEME: Pop Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s-60s Pop Art comic-strip aesthetic (Andy Warhol, Roy Lichtenstein); saturated primary colors, thick ink outlines, Ben-Day halftone dots, speech bubbles, Warhol repetitive grids, hard offset shadows, loud uppercase display type; never muted or pastel
- brand: original English copy with comic exclamations ("POW!", "BAM!", "WOW!"); zero lorem ipsum; placeholders permitted only for unspecified fields (e.g. sample email)

## TOKENS
- light: `--primary: #FF0000` (Pop Red); `--secondary: #0000FF` (Pop Blue); `--accent-yellow: #FFFF00`; `--accent-pink: #FF69B4`; `--accent-orange: #FF8C00`; `--accent-green: #32CD32`; `--bg-primary: #FEFEFE` (override: never `#FFFFFF`); `--bg-secondary: #FFFF00` (or `#FEFEFE` panels with halftone overlays); `--text-primary: #000000`; `--text-secondary: #333333`; `--outline: #000000`; `--hard-shadow: #000000`; `--dot-color: rgba(0,0,0,0.18)`; also `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`. Contrast pairing: `#000000` text on red, yellow, orange, green, `#FEFEFE`; `#FEFEFE` text on blue, pink, `#000000`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)`; near-black surfaces `--bg-primary: #0A0A0A` / `--bg-secondary: #141414`; `--text-primary: #FEFEFE`; `--text-secondary: #E6E6E6`; saturated accents stay vivid; comic ink flip: `--outline: #FEFEFE`, `--hard-shadow: #FEFEFE`, `--dot-color`: low-opacity light dot
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px` (sharp corners everywhere); borders `3-4px solid var(--outline)`; `--shadow-sm: 3px 3px 0 var(--hard-shadow)`, `--shadow-md: 6px 6px 0 var(--hard-shadow)` (zero blur); `--spacing-gap`, ascending `--z-dropdown`, `--z-modal`, `--z-toast`; Ben-Day dots: `radial-gradient(circle, var(--dot-color) 1.5px, transparent 1.5px)` at `background-size: 12px 12px`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (springy pop); scroll-triggered pop-in scale keyframes via `IntersectionObserver` adding `.is-visible` with staggered section delays; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Bangers` bound to `--font-display`; `Archivo` (400-900) bound to `--font-base`
- scale: fluid `clamp()` headings; `Bangers` always uppercase on `h1`-`h3`, buttons, badges, logo, FAQ questions, `.input-group` labels; `Archivo` sentence case on body copy, FAQ answers, inputs, footer links (uppercase only for short labels)
- icons: Google Material Symbols Outlined (bold weight) only: `dark_mode`, `light_mode`, `menu`, `star`, `check`, `error`, chevrons, feature/social/close icons

## COMPONENT OVERRIDES
- btn: `.btn` (`.btn--primary`, `--secondary`, `--accent`, `--danger`); Bangers or bold Archivo uppercase; `3-4px solid var(--outline)`, `border-radius: 0`, `6px 6px 0` shadow. Variants: primary = `#FF0000` + `#000000` text; secondary = `#0000FF` + `#FEFEFE` text; accent = `#FFFF00` + `#000000` text; danger = `#FF69B4` + `#000000` text (distinct from primary in both themes). Hover: `translate(-2px, -2px)`, shadow `8px 8px 0`. Active: `translate(2px, 2px)`, shadow `2px 2px 0`, `scale(0.97)`. Disabled: `opacity: 0.5`, grayscale
- card: `.card` (`.card--feature`, `.card--pricing`, `.card--featured`, `.card--testimonial`); `--bg-secondary` or `#FEFEFE` surface, `4px solid var(--outline)`, hard offset shadow, `border-radius: 0`. Hover: `translateY(-2px)` + shadow growth. Featured pricing `.card--featured`: Pop Yellow fill, thicker border, rotated "MOST POPULAR!" speech-bubble badge (distinct in dark mode). `.skeleton` halftone pulse shimmer allowed
- other: `.bubble` CSS-only speech bubbles with `::after` triangular tails, `3-4px solid var(--outline)`, halftone fills; `.input-group` `3px solid var(--outline)`, hard shadow, sharp corners, uppercase Bangers label, invalid state pairs `--border-error` with error icon + text (never red alone since primary is red); `.faq-item` thick comic borders, Bangers uppercase button; BEM throughout (`.hero__title`, `.card--featured`, `.btn--primary`, `.faq-item__button`)

## SECTIONS
- header: sticky top bar with thick bottom outline, Bangers logo, section anchor links, theme toggle, primary CTA; mobile `menu` button opening flex-column menu
- hero: full-viewport comic splash; Ben-Day halftone bg; giant Bangers `h1`; speech-bubble subheadline with CSS tail; `.btn--primary` + `.btn--secondary`; 2x2 Warhol repetitive grid cycling identical CSS-only art across red/yellow/blue/pink colorways with `filter: saturate(1.5)`; staggered pop-in animations
- features: 3 `.card--feature` cards; Material Symbol inside saturated sharp-cornered thick-outlined square cycling red/yellow/blue; Bangers title, short body copy
- how_it_works: 3 numbered Bangers badges (`1`, `2`, `3`) inside saturated squares, step titles + descriptions, connected by CSS dashed comic "action lines"; stacks vertically on mobile
- testimonials: 3 speech-bubble `.card--testimonial` cards (`::after` tails, halftone fills, thick outlines), 5-star Material Symbol rating, sentence-case quote, name/role
- pricing: 3 `.card--pricing` tiers in equal-height flex row (`align-items` stretch exception documented in CSS); middle `.card--featured` with rotated "MOST POPULAR!" badge; Bangers plan name, price, Material `check` feature list, CTA
- faq: 5-6 `.faq-item` accordion items; Bangers uppercase questions, Archivo sentence-case answers, rotating Material chevron
- cta: full-width saturated Pop Red or Pop Yellow band with halftone dots, giant Bangers headline, email `.input-group` + `.btn--primary`
- footer: `#000000` comic ink background in both themes; columns (Product, Company, Support, Legal), Material Symbol social icons, copyright, repeated theme toggle

## DO / DONT
- do: use `#FEFEFE` for white surfaces/text; restrict `filter: saturate(1.5)` to illustration/media containers; flip `--outline` and `--hard-shadow` to `#FEFEFE` in dark mode; pair error states with icon + text
- dont: use `#FFFFFF`, blurry drop shadows, rounded corners, pastel/muted colors, `saturate(1.5)` on text containers, inline SVGs, emoji icons, or red-only error indicators
