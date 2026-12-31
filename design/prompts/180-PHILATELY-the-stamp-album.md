# THEME: PHILATELY - The Stamp Album
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cultural & heritage vintage stamp album with 2020s-contemporary execution; aged paper, sepia ink, perforated stamp edges, postmarks, wax-seal accents; archival, warm, tactile, trustworthy, generous whitespace
- brand: PHILATELY - The Stamp Album; authentic English philately vocabulary (perforation, postmark, mint condition, first-day cover, archival)

## TOKENS
- light: (default presentation) `--primary:#4a3c2c` (deep sepia, pairs with `--text-on-primary:#f6efe0`); `--secondary:#ece2cc`; `--bg-primary:#f6efe0` (aged paper, never pure `#ffffff`, near-white `#fefefe` if needed); `--bg-secondary:#efe8d8`; `--bg-tertiary:#ece2cc`; `--text-primary:#3c2f22`; `--text-secondary:#5a4a34`; `--text-success:#4d6b4f` + `--border-success`; `--text-error:#93372b` + `--border-error`; `--border-default:#d8c9ac`; `--neu-light:rgba(255,253,244,0.9)`; `--neu-dark:rgba(74,60,44,0.22)`; `--shadow-sm`/`--shadow-md` soft sepia `rgba(60,47,34,...)`
- dark: (mandatory under `@media (prefers-color-scheme: dark)` + `.dark`, plus `.light` override) `--bg-primary:#221a10`; `--bg-secondary:#2c2316`; `--bg-tertiary:#372c1c`; `--primary:#efe8d8`; `--text-on-primary:#3c2f22`; `--text-primary:#efe8d8`; `--text-secondary:#cfc2a6`; `--border-default:#4a3c2c`; `--neu-light:rgba(255,246,224,0.06)`; `--neu-dark:rgba(0,0,0,0.45)`; lightened success/error hues
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:20px`; `--spacing-gap`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`; scroll-reveal `.is-visible` via IntersectionObserver (disabled under reduced motion)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (`--font-display`: headings, prices, numerals) + `Lora` (`--font-base`: body); fluid `clamp()` modular scale
- scale: editorial spacing, alternating `--bg-primary` and `--bg-tertiary` section bands
- icons: Google Material Symbols (Rounded) only (`mail`, `travel_explore`, `history_edu`, sun/moon, chevrons, checkmarks, social icons)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (sepia surface, `--text-on-primary`, subtle radial wax-seal sheen gradient), `.btn--secondary` (parchment outline/ghost), `.btn--danger` (visually distinct both themes)
- card: `.card` (`--bg-secondary`, `--border-default`, dual neumorphic shadow `--neu-light`/`--neu-dark`, hover `translateY(-2px)` + shadow shift)
- other: `.stamp` perforated edges via CSS `mask` (repeating radial-gradient holes along 4 edges + `mask-composite`) on decorative frame layer only (never clip text, `aria-hidden="true"`), `--bg-tertiary` gradient inner surface, hover de-rotation; `.postmark` dashed circular rotated badge (`aria-hidden`); neumorphic inset wells for inputs (must keep visible border + focus ring); custom pure-CSS FAQ accordion (`grid-template-rows: 0fr->1fr`, chevron rotate)

## SECTIONS
- header: sticky translucent parchment + blur + bottom border; brand = Material Symbol in perforated `.stamp` chip + wordmark; section anchors, theme toggle, CTA, mobile hamburger slide-down panel (`--z-dropdown`)
- hero: 2-column CSS Grid (stacked mobile); postmark eyebrow `.badge`, `Playfair Display` H1, subcopy, "Start Your Album" primary + secondary CTA, optional 3-stat trust strip; visual = CSS collage of 3 `.stamp` tiles (`mail`, `travel_explore`, `history_edu`), varied rotations, `.postmark` overlay, zero external images
- features: 3->1 Grid; Material icon in perforated/neumorphic badge, H3, copy (archival-grade albums, perforation-perfect display, provenance & postmark records)
- how_it_works: 3->1 Grid numbered stepper (`01`/`02`/`03`) with dashed perforation-like connector line (adapts/hides on mobile), icon + H3 + copy
- testimonials: 3->1 Grid quote cards with CSS monogram avatars (initials in sepia-gradient circle), quote, name, role/location, optional postmark date
- pricing: 3->1 Grid ("The Collector" Free, "The Curator" `.card--featured` with "Most Popular" badge + accent border + elevated shadow + primary CTA, "The Connoisseur"); `Playfair Display` price, billing period, 4-6 check items
- faq: short intro + 5-6 questions in custom `<button aria-expanded>` accordion
- cta: full-bleed paper gradient band with perforated top/bottom mask edges; headline, copy, email `.input-group` + validation + `aria-live` state feedback
- footer: CSS Grid: brand block, 3 secondary link columns (Features, Pricing, Gallery/Blog, Care Guide, Glossary/About, Contact, Privacy, Terms), Material Symbol social row, bottom legal bar + copyright

## DO / DONT
- do: framework-free hand-authored CSS (no Tailwind/frameworks); CSS Grid for macro layouts + Flexbox for component internals; strict BEM naming (`.hero__title`, `.card--featured`, `.btn--primary`); CSS-crafted visuals only
- dont: Tailwind or CSS frameworks; external images or inline SVGs; pure `#ffffff` bg; clipping readable text with CSS `mask`; relying on neumorphic shadow alone without border/focus ring; gratuitous modals; mixing naming conventions
