# THEME: PHILATELY
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Vintage/Nostalgic stamp album with 2020s contemporary layout craft; warm paper tones, serif display type, perforated stamp edges, neumorphic paper surfaces, subtle transforms ("stamps lifting off the page"), postmarks, wax-seal monograms.
- brand: Philately ("Philately", "EST. 2024"); stamp-collecting & cataloging album; realistic English philately copy; CSS-only illustrations (no raster or external images).

## TOKENS
- light: `--primary: #4a3c2c` (deep brown); `--secondary: #5a4a34`; `--bg-primary: #f6efe0` (warm paper, never `#ffffff`); `--bg-secondary: #efe8d8` (raised album surfaces); `--elevated` (`#fefefe`-adjacent cream); `--text-primary: #3c2f22`; `--text-secondary: #5a4a34`; `--border-default: rgba(74, 60, 44, 0.25)`; `--text-success` / `--border-success` (muted moss e.g. `#2f6b46`, >= 4.5:1 on cream); `--text-error` / `--border-error` (oxblood e.g. `#b23b2a`, >= 4.5:1 on cream); `--neu-light: rgba(255, 252, 242, 0.9)`; `--neu-dark: rgba(74, 60, 44, 0.18)`; `--shadow-neu` (dual shadow); warm wash `linear-gradient(135deg, #f6efe0, #efe8d8)`. Light is primary/default; Dark mandatory.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` (class overrides media query); `--primary: #efe8d8` (inverted cream bg + brown text); `--secondary: #d9cbae`; `--bg-primary: #241c12` (deep espresso); `--bg-secondary: #3c2f22`; `--elevated: #4a3c2c`; `--text-primary: #f6efe0`; `--text-secondary: #cfc2a6`; `--border-default: rgba(246, 239, 224, 0.18)`; adjusted contrast `--text-success`/`--text-error`; inverted `--neu-light`/`--neu-dark`. Persisted in `localStorage`.
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--shadow-sm`; `--shadow-md`; `--shadow-neu`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`. Stamps tilt `rotate(-1deg)` on hover; cards lift `translateY(-2px)`. `prefers-reduced-motion` disables transforms, shimmer, skeleton delay, and smooth scrolling (instant opacity only).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only; `--font-display: 'Playfair Display', serif` (headings); `--font-base: 'Inter', sans-serif` (body >= 16px, line-height 1.6+); `--font-accent: 'Special Elite', monospace` (eyebrow/kicker "overprint" labels).
- scale: Fluid `clamp()`; `@layer tokens, base, components, utilities` in `style.css` (Tailwind allowed only as build-time `@apply` inside BEM component classes; BEM only in HTML).
- icons: Material Symbols Rounded (`font-variation-settings` configured): `menu`, `dark_mode`, `light_mode`, `collections_bookmark`, `workspace_premium`, `history_edu`, `add_photo_album`, `edit_note`, `share`, `format_quote`, `star`, `check`, `progress`, `error`, `close`, social icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (distinct in both themes); `:focus-visible` ring clear on cream AND espresso; `.is-loading` (`aria-busy`, Material `progress` or CSS border spinner); `.is-success` / `.is-error`.
- card: `--bg-secondary`, `--border-default`, `--radius-md`, dual `--shadow-neu` (always keep visible `--border-default` on neumorphic surfaces for a11y); hover `translateY(-2px)` + shadow shift; `:focus-within`; `.card--skeleton` shimmer; `.card--empty` defined in CSS. Signature CSS masks: edge-only perforated stamp borders via positioned `radial-gradient` masks + `mask-composite` or repeating `mask-size` grid (with `@supports (mask-image ...)` dashed-border fallback) on hero stamps & testimonial cards.
- other: CSS Grid explicitly authorized for macro section layouts & multi-card grids (Flexbox for component internals, `align-items: center` default); `.modal` (triggered by Hero secondary CTA: `role="dialog"`, `aria-modal="true"`, opening/open/~800ms skeleton loading/content/closing states, focus trap + restoration, Esc/backdrop close, `--z-modal`); `.toast` (fixed bottom, `--z-toast`, success/error, `role="status"`/`aria-live="polite"`, auto-dismiss); `.input-group` JS validation; `<details>`-free FAQ accordion (`grid-template-rows: 0fr -> 1fr`, rotating chevron).

## SECTIONS
- header: Sticky glass-paper `<header>` + `<nav aria-label="Primary">`; CSS stamp mark + Playfair "Philately"; links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; `.btn--primary` "Start your album"; mobile `menu` (`--z-dropdown`).
- hero: 2-col grid. `--font-accent` kicker ("EST. 2024, A HOME FOR EVERY STAMP"); Playfair `h1` ("Every stamp tells a story. Give yours an album."); subcopy; `.btn--primary` "Start collecting, it's free" + secondary "Peek inside the album" (opens preview `.modal`); right visual = CSS stamp collage (3-4 perforated stamp cards, varied gradients, tilts, Material Symbols, faux "12¢" labels, faux postmark circle) over warm gradient wash.
- features: 3-col -> 1-col grid of BEM cards with icon in neumorphic circle: `collections_bookmark` ("Curate without chaos"), `workspace_premium` ("Know what you hold"), `history_edu` ("Trade among friends").
- how_it_works: 3-col -> stacked timeline with perforated stamp-shaped `01 / 02 / 03` badges connected by CSS gradient dashed perforation line: `add_photo_album` ("Open your album"), `edit_note` ("Catalog your collection"), `share` ("Show it off to the world").
- testimonials: 3 perforated stamp cards (`format_quote`, named collectors e.g. "Margaret E., British Commonwealth specialist", wax-seal gradient monogram avatar, 5 `star`s with `aria-label="Rated 5 out of 5"`); renders `.card--skeleton` shimmer for ~900ms on load (skipped under reduced motion) with `aria-busy` + `aria-live="polite"`.
- pricing: Monthly/Annual billing toggle (`aria-pressed`, ~-20% swap) above 3-tier grid: The Enthusiast (Free, 100 stamps), The Curator (featured `.card--featured`, elevated shadow, gradient border, "Most collected" badge, $9/mo), The Archivist ($19/mo); `check` feature lists; CTA loading -> success state machine; "Cancel anytime.".
- faq: 5 questions (physical vs digital, export, privacy, cancellation, billing); closing line "Still curious? Write to the curator." with `mailto:`.
- cta: Large neumorphic panel with gradient wash, `h2` ("Your collection deserves a proper album."), `.input-group` email form triggering button loading -> success, inline `aria-live`, and `.toast` + reassurance microcopy.
- footer: Brand blurb + stamp mark; Explore (Features, Pricing, FAQ), Company (About, Journal, Contact), Legal (Privacy, Terms, Accessibility); Material Symbol social row with `aria-label`; bottom bar "© <JS year>".

## DO / DONT
- do: Use CSS Grid for macro layouts/card grids and Flexbox for component internals; implement perforated stamp masks with `@supports` dashed fallback; pair neumorphic surfaces with `--border-default`; include modal preview, toast, and ~900ms testimonial skeleton.
- dont: Do not use `<details>` for FAQ, `#ffffff`, HTML-only validation, non-BEM utility soup in HTML, external images, or inline SVGs.
