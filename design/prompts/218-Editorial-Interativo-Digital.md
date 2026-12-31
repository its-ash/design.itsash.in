# THEME: Digital Interactive Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial (2026+ Immersive Reading era); interactive historical digital book; ink-on-paper restraint, generous whitespace, gold foil-like accents, sepia narrative voice, antique blue interactive affordances, subtle page-turn transitions.
- brand: Curated historical interactive digital book told through modern storytelling; polished English marketing copy; zero lorem ipsum.

## TOKENS
- light: `--primary: #704214` (Sepia); `--secondary: #4682B4` (Antique Blue); `--accent-gold: #DAA520` (Burnt Gold); `--accent-burgundy: #800020` (Burgundy); `--accent-green: #006400` (Dark Green); `--bg-primary: #fefefe` (paper white, mandatory replacement for source `#ffffff`); `--bg-secondary: #F6F1E7` (aged parchment); `--text-primary: #000000` (ink black headings); `--text-secondary: #704214` (sepia body copy); `--text-success: #006400`; `--text-error: #800020`; `--border-default: #D2B48C` (tan); `--border-error: #800020`; `--border-success: #006400`.
- dark: Mandatory candlelit-library theme (source lists dark unsupported): `--bg-primary: #14100B`; `--bg-secondary: #221B12`; `--text-primary: #F5EFE4`; `--text-secondary: #D2B48C`; `--primary: #C89B5F` (lightened sepia); `--secondary: #7FA8C9` (lightened antique blue); `--border-default: #4A3A26`; lighten accents as needed for AA contrast.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (editorial sharpness); `--shadow-sm` / `--shadow-md` (soft, diffuse, paper-like); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`.
- motion: `--transition-fast: 0.2s`; `--transition-normal: 0.4s`; `--transition-page: 0.6s` (page-turn section-reveal and modal transitions only, realizing source `0.6s ease-in-out`); `--ease-standard: ease-in-out`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Old Standard TT` (`--font-base: "Old Standard TT", Georgia, serif`; all body copy with `line-height: 1.7` and display headings), `Inter` (`--font-interactive: "Inter", sans-serif`; buttons, navigation, labels, all interactive elements).
- scale: `.page-layout` constrained reading measure (~65-72ch), generous margins, drop cap on features intro; fluid sizing across breakpoints.
- icons: Material Symbols Outlined only.

## COMPONENT OVERRIDES
- btn: `font-family: var(--font-interactive)`; `.btn-primary` (sepia fill, paper text), `.btn-secondary` (transparent, antique-blue border/text), `.btn-danger` (burgundy `#800020` fill, distinct in both themes), `.btn-ghost`; active `scale(0.97)`.
- card: `--bg-secondary` fill, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + elevation shift.
- other: Preserve verbatim source classes `.book-cover-animated`, `.page-layout`, `.interactive-element-highlight` alongside BEM; `.interactive-element-highlight` gives nav/inline links & emphasized phrases a gold marker sweep (`--accent-gold` at ~25% alpha sliding via `background-size`/`background-position`) on hover/focus; modal uses `--transition-page` subtle `rotateY` or clip-path sweep for Hero "Preview the Book" / pricing details; archival imagery uses `picsum.photos` with `filter: sepia(0.5)` + tan border frame.

## SECTIONS
- header: Sticky, `--bg-primary`, `color: var(--primary)`, `border-bottom: 1px solid var(--border-default)`; serif wordmark, sans-serif nav links with `.interactive-element-highlight` hover, theme toggle, primary CTA.
- hero: Two-column flex (copy left, book right; stacks on mobile); serif headline, sepia subcopy, `.btn-primary` "Start Reading" + `.btn-secondary` "Preview the Book" (opens modal); `.book-cover-animated` pure-CSS 3D book (perspective + `rotateY`, sepia cover, gold foil-style title, antique-blue spine accent, gentle breathing/open idle animation + hover response, zero images).
- features: Framed by `.page-layout` (~65-72ch measure, drop cap on section intro, thin tan rules); 3 equal-height `.card`s (`align-items: stretch` justified exception) with Material icon, serif title, body copy (immersive storytelling, curated historical content, interactive annotations).
- how_it_works: Steps 01/02/03 with large gold serif numerals connected by a tan rule; flex row to column on mobile (choose your volume -> read interactively -> continue your journey).
- testimonials: 3 excerpted book-passage quotes with oversized serif quotation marks, sepia attribution lines, optional `picsum.photos` portraits (`filter: sepia(0.5)`, tan border, descriptive alt text).
- pricing: 3 `.card` tiers: "Reader" (entry), "Collector" (middle, elevated, gold `--accent-gold` border treatment + "Curator's Choice" ribbon), "Institution" (libraries/schools); serif prices, sans-serif feature lists with Material check icons, CTA per tier.
- faq: Accessible accordion (`<button aria-expanded>` + region or `<details>`/`<summary>`), 5-6 real Q&As about the digital book.
- cta: Full-width parchment panel (`--bg-secondary`), serif headline, email `.input-group` + `.btn-primary`, `aria-live` feedback.
- footer: Multi-column flex, `border-top: 1px solid var(--border-default)`; wordmark + tagline, secondary link groups (About, Library, Press, Contact, Privacy, Terms), Material Symbol social icons, copyright.
- extra: IntersectionObserver scroll section reveals using `--transition-page` subtle `rotateY`/clip sweep.

## DO / DONT
- do: Use Tailwind `@layer`/`@apply` or pure custom CSS consuming tokens; keep `Old Standard TT` (`line-height: 1.7`) for prose and `Inter` for interactive UI; preserve `.book-cover-animated`, `.page-layout`, `.interactive-element-highlight` verbatim; frame `picsum.photos` prints with `sepia(0.5)` and tan borders.
- dont: Never use pure `#ffffff` for `--bg-primary` (use `#fefefe`); never apply `--transition-page` to fast component micro-states; never omit the candlelit-library dark mode.
