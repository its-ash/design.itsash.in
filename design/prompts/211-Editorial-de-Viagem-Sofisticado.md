# THEME: Sophisticated Travel Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial, 2026+ Dream Journeys; visual luxury travel blog; aspirational, curated, exclusive; full-screen destination imagery, map & compass motifs, gold and navy accents
- brand: Fictional luxury travel editorial publication; original polished English copy; no lorem ipsum

## TOKENS
- light: default (`:root`); `--primary: #B8860B` (gold); `--secondary: #000080` (navy); `--bg-primary: #F5F5DC` (beige); `--bg-secondary: #fefefe` (never `#ffffff`); `--text-primary: #000000`; `--text-secondary` (muted ink); `--text-success`; `--text-error`; `--border-default: #D4AF37` (gold hairline); `--border-error`; `--border-success`; secondary accents used sparingly: `--accent-olive: #6B8E23`, `--accent-rose: #E0BBE4`, `--accent-gray: #E0E0E0`, `--accent-brown: #A52A2A`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; deep navy-black backgrounds (e.g. `#0c0c1d` / `#14142b`), warm ivory text, gold accents preserved; destructive `.btn--danger` driven by `--accent-brown` / `--text-error`
- shape: subtle editorial `--radius-sm`, `--radius-md`, `--radius-lg`; soft warm-tinted `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS or custom CSS with `@layer`/`@apply`; verbatim hooks: `.hero-parallax`, `.destination-card-hover`, `.map-decor`
- motion: `--transition-fast`, `--transition-normal`, `--transition-slow: 0.6s ease-in-out` (section & parallax transitions), `--ease-standard`; never `transition: all` (explicit properties only); IntersectionObserver scroll-reveal fade/rise; parallax via CSS bg positioning or `rAF` scroll transform; `prefers-reduced-motion` disables parallax, transforms, shimmer, reveals

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (or `Cormorant Garamond`) bound to `--font-serif` (only permit `Georgia, serif` as fallback); `Inter` (or `Source Sans 3`) bound to `--font-base`
- scale: base body `line-height: 1.6`; fluid sizing; generous whitespace on `--spacing-gap` rhythm
- icons: Google Material Symbols (`explore`, `public`, `map`, `travel_explore`, `flight`, `location_on`, `star`, `check`, `close`, `menu`, `arrow_forward`, `light_mode`, `dark_mode`); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary CTAs use gold-on-dark or navy-on-light pairings passing contrast in both modes; `.btn--primary`, `.btn--outline`, `.btn--danger`
- card: gold hairline borders (`--border-default`), `--bg-secondary`; `.destination-card-hover` zooms image `scale(1.05)` + fades/slides description overlay (must also trigger on `:focus-within` and stay persistently visible on `@media (hover: none)`)
- other: `.map-decor` (oversized low-opacity `explore` compass glyphs, dashed CSS route lines, `aria-hidden="true"`); royalty-free Unsplash CDN destination URLs (Santorini, Kyoto, Patagonia, Amalfi Coast) with palette-derived CSS background fallback on image containers

## SECTIONS
- header: slim sticky on `--bg-primary` with `border-bottom: 1px solid #D4AF37`; serif wordmark; anchor links; theme toggle; mobile `menu` dropdown at `--z-dropdown`; `scroll-margin-top` on targets
- hero: `min-height: 100svh` full-screen destination photo with `.hero-parallax` + dark navy gradient scrim; serif headline, sans-serif subcopy; primary CTA ("Begin Your Journey") + secondary outline CTA; `.map-decor` compass motif; subtle scroll indicator
- features: 3 cards in responsive row, Material icon, serif title, copy
- how_it_works: editorial numbered steps (`01 / 02 / 03`) joined by gold rule; varied column layout alternating left/right alignment; number, serif heading, description
- testimonials: 3 quote cards; decorative quote marks, reviewer name & title, initials avatar inside gold-ringed circle (no external avatar images), `star` ratings + accessible text
- pricing: 3 tiers (e.g. Explorer / Voyager / Connoisseur); middle tier featured with gold border, "Most Popular" badge, elevated shadow; `check` lists, full-state CTAs
- faq: 5-6 questions in accessible accordion
- cta: immersive full-width parallax bg image + navy scrim; serif headline; newsletter signup form + short privacy microcopy
- footer: deep navy surface with light text in both modes; secondary columns (Destinations, Company, Legal, Social), copyright, back-to-top control

## DO / DONT
- do: transition explicit CSS properties; provide palette-derived bg fallbacks on all image containers; expose `.destination-card-hover` descriptions to keyboard focus and touch devices
- dont: no `#ffffff` background (use `#F5F5DC` / `#fefefe`); never use `transition: all`; no hover-only hidden card descriptions; no external avatar images; no raw SVGs
