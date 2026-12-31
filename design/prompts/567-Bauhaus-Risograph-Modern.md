# THEME: Bauhaus / Risograph Modern
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: constructivist Bauhaus grid with Risograph print misregistration (subtle 2-4px `::before`/`::after` `translate(2px, -2px)`-style offsets + `mix-blend-mode: multiply` defined purely in CSS); flat lighting, flat fills, hard edges, bold geometric shape transitions, zero gradients, zero glossy shadows.
- brand: coherent English copy; real and meaningful content throughout (no lorem ipsum); placeholders only where content was genuinely unspecified.

## TOKENS
- light: `--primary: #D94646` (Bauhaus Red); `--secondary: #4A7BA7` (Steel Blue); `--bg-primary: #F4F1E8` (Warm Paper); `--bg-secondary`; `--text-primary: #2D2D2D` (Charcoal); `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; accents `--accent-yellow: #F4D03F`, `--accent-slate: #2E4053`, `--accent-grey: #95A5A6`; near-white `#fefefe` (never `#ffffff`).
- dark: `@media (prefers-color-scheme: dark)` and `.dark` class (`localStorage` persistence + toggle with `aria-pressed`/`aria-label`); Dark Slate `#2E4053`-derived backgrounds with Warm Paper `#F4F1E8` text; Bauhaus Red, Steel Blue, and Yellow accents with adjusted contrast.
- shape: sharp minimal geometry `--radius-sm`, `--radius-md`, `--radius-lg`; flat `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; decorative constructivist shapes via `clip-path: circle()` / `clip-path: polygon()`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; geometric shape animations and grid-based scroll reveals via CSS transitions/keyframes, respecting `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` or `@import`; `--font-base` bound to a geometric sans (`Archivo`, `Space Grotesk`, or `Poppins`).
- scale: fluid geometric type scale.
- icons: Google Material Symbols only (chevron rotation in FAQ, close icon in modals, state/feedback icons); raw inline SVGs and local icon files forbidden.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`; sharp flat edges; hover brightness/shadow shift; active `scale(0.97)`.
- card: `--bg-secondary`, subtle borders, flat elevation; hover `translateY(-2px)` or shadow shift.
- other: CSS `display: grid` for section-level Bauhaus composition and Flexbox for all component internals; Tailwind CSS (or `@layer`/`@apply`) mapped to CSS variables (`.btn`, `.card`, `.input-group`, `.pricing-tier`, `.faq-item`); consistent naming (BEM or fixed utility set, never mixed); CSS-only Risograph misregistration on overlapping shapes.

## SECTIONS
- header: brand mark, section links, theme toggle (`aria-pressed`/`aria-label`), primary CTA.
- hero: asymmetric constructivist grid with large `clip-path` circle/triangle/rectangle blocks and 2-4px `mix-blend-mode: multiply` Risograph misregistration, headline, subcopy, CTAs.
- features: 3 constructivist grid cards with Material Symbols and geometric accents.
- how_it_works: 3 geometric grid steps.
- testimonials: quote cards with flat borders and Risograph accents.
- pricing: 3 `.pricing-tier` cards with flat geometry and emphasized middle tier.
- faq: semantic `<details>`/`<summary>` or ARIA accordion with CSS transitions and rotating Material Symbol chevron; optional FAQ search input.
- cta: constructivist band with email signup `.input-group` and geometric shapes.
- footer: secondary links and newsletter signup `.input-group`.

## DO / DONT
- do: use CSS Grid for section-level asymmetric blocks and Flexbox for component internals; create 2-4px Risograph misregistration purely in CSS via pseudo-elements and `mix-blend-mode: multiply`; use `#fefefe` instead of `#ffffff`.
- dont: use gradients, glossy shadows, rounded bubbly corners, raw inline SVGs, local icon files, or pure `#ffffff`.
