# THEME: Chalkboard / Hand-Drawn
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark green classroom board, chalk-white hand-lettered typography, chalk-drawn borders and diagrams, eraser smudges (low-opacity white radial-gradient pseudo-elements), chalk dust texture (layered CSS radial-gradients + optional `#chalk-texture` SVG filter with CSS gradient fallback); informal educational workshop aesthetic; dark-only.
- brand: fictional educational product in a warm classroom/workshop English voice; real themed copy throughout; no lorem ipsum.

## TOKENS
- light: none (explicit dark-only exception; define single palette under `:root`, no light mode, no toggle, no `localStorage`/`prefers-color-scheme` switching).
- dark: `--primary: #FFFF00` (chalk yellow CTAs/accents, paired with `#2D5016` text); `--secondary: #4ECDC4` (chalk teal links/highlights); `--bg-primary: #2D5016` (dark green board); `--bg-secondary: #24450F` (deeper board green for cards); `--text-primary: #FFFFFF` (chalk white); `--text-secondary: rgba(255,255,255,0.72)` (dusty chalk); `--text-success: #9BE89B`; `--text-error: #FF8787` (>=4.5:1 on board; `#FF6B6B` reserved for borders/large accents only); `--border-default: rgba(255,255,255,0.65)` (chalk line); `--border-error: #FF6B6B`; `--border-success: #9BE89B`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.35)`; `--shadow-md: 0 4px 12px rgba(0,0,0,0.45)`.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` using uneven hand-drawn border-radius values (e.g., `255px 15px 225px 15px / 15px 225px 15px 255px`); `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 50`; `--z-toast: 60`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; chalk draw-in (`stroke-dasharray`/`stroke-dashoffset` -> 0); sketch reveal on scroll (`opacity: 0; translateY(12px); rotate(-0.5deg)` -> `.is-visible` via IntersectionObserver with staggered delays); eraser wipe smudge sweep on reveal; `prefers-reduced-motion` reduces motion to simple opacity fades.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` tags; `--font-display: 'Caveat'` (weights 500-700, headings); `--font-base: 'Patrick Hand'` (body copy).
- scale: fluid sizing throughout; `h1` in `--font-display` -> `h2` per section -> `h3` inside cards.
- icons: Google Material Symbols (Outlined), colored chalk white/yellow/teal with slight alternating rotations (`rotate(-2deg)` / `rotate(2deg)`); `expand_more`, `star`, `check`; exception permits inline decorative SVGs ONLY for wobbly borders, underline strokes, arrows, circled numbers, diagrams, and one hidden `<svg><defs>` `#chalk-texture` filter.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`#FFFF00` fill, `#2D5016` text), `.btn--secondary` (chalk-white outline, white text), `.btn--danger`/`.btn-danger` (chalk-red border/fill with dark red-black text); 2px chalk border with uneven radius; hover brightness shift + faint chalk-glow `0 0 10px rgba(255,255,255,0.25)`; focus-visible 3px dashed `var(--primary)` outline with offset; active `scale(0.97)`.
- card: `.feature-card`, `.pricing-card`, testimonial cards; `--bg-secondary`, 2px chalk border with uneven radius, `--shadow-sm`, alternating wobble rotations (`rotate(-1deg)` / `rotate(1deg)`); hover `translateY(-2px)` + shadow/glow shift; focus-within border `var(--primary)`; `.card--skeleton` chalk-dust gradient sweep.
- other: Tailwind CSS (or `@layer`/`@apply`) mapped to CSS variables + strict BEM (`.hero__title`, `.feature-card__icon`, `.pricing-card--featured`, `.faq-item__panel`); `.input-group` with dashed chalk focus ring and chalk-note success confirmation; FAQ `<button>` triggers + `grid-template-rows: 0fr -> 1fr` CSS transitions + rotating `expand_more`.

## SECTIONS
- header: minimal fixed chrome; hand-lettered brand mark, anchor links to each section, one `.btn--primary` CTA.
- hero: `--font-display` `h1` with one chalk-yellow word underlined by draw-in SVG stroke, `--text-secondary` subcopy, primary + secondary CTAs, decorative chalk arrow pointing to primary CTA, small trust hint line.
- features: section `h2`, 3 `.feature-card`s with rotated Material Symbol, title, description; staggered wobble rotations; hover lift.
- how_it_works: 3 steps with hand-drawn SVG circled numbers (draw-in on scroll), dashed chalk connector arrows (hidden/stacked vertically on mobile), step titles and copy.
- testimonials: 3 chalk-note quote cards; oversized chalk quotation mark, quote text, name and role, chalk-yellow Material Symbol `star` rating row.
- pricing: 3 `.pricing-card` tiers; middle `--featured` tier (chalk-yellow border, "Most Popular" chalk ribbon, slight scale emphasis); tier name, price, feature list with Material Symbol `check` items, CTA button.
- faq: 5-6 accordion items with `<button>` triggers, `grid-template-rows` animation, rotating `expand_more`, real product Q&A.
- cta: centered block with chalk underline SVG, headline, email `.input-group` + `.btn--primary` with loading, error, and chalk-note success confirmation.
- footer: brand mark, secondary link columns (Product, Company, Support), Material Symbol social icons, copyright line, "drawn with chalk" microcopy note.

## DO / DONT
- do: enforce `#2D5016` text on chalk-yellow surfaces; use CSS radial-gradient chalk dust + `#chalk-texture` filter + low-opacity white eraser smudges; animate decorative SVG strokes with `stroke-dasharray`/`stroke-dashoffset`.
- dont: implement light mode, theme toggle, or `prefers-color-scheme` switching; use `#FF6B6B` for body text; use inline SVGs for functional UI icons; apply Tailwind color classes directly in HTML.
