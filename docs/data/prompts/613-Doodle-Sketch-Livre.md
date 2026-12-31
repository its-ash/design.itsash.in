# THEME: Doodle / Freehand Sketch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Hand-drawn, sketchy-line-art infographic aesthetic; whimsical doodles, varied stroke weights (1-3px), organic imperfect curves, playful casual arrangement, paper-white canvas with colorful doodles; Tailwind CDN for layout/spacing/sizing/responsive prefixes ONLY (Tailwind color utilities FORBIDDEN; visual styles live in `style.css`); BEM only
- brand: One coherent invented collaborative freehand sketching/whiteboard product; playful, casual, creative English copy (e.g., rotated handwritten annotations <= 3deg like "psst... it's free!")

## TOKENS
- light: `--bg-primary:#fefefe` (paper white, never `#ffffff`); `--bg-secondary:#f7f5f0` (warm sketch-paper tint for alternating sections); `--ink:#2A2A2A`; `--primary:#9B59B6` (purple, large text/UI only); `--primary-deep:#7D3C98` (small-text AA); `--secondary:#E74C3C` (red, large text/UI only); `--accent-amber:#F39C12` (decorative-only on light); `--accent-blue:#3498DB`; `--accent-teal:#1ABC9C`; `--accent-grey:#95A5A6` (decorative sketch lines only); `--text-primary:#2A2A2A`; `--text-secondary:#5D6D66`; `--text-success:#148F77`; `--text-error:#C0392B`; `--border-default:#2A2A2A`; `--border-error:#E74C3C`; `--border-success:#1ABC9C`
- dark: Dark sketchbook (`.dark` + `prefers-color-scheme:dark`, `localStorage`); `--bg-primary:#232329`; `--bg-secondary:#2B2B32`; `--text-primary:#F5F3EC`; `--text-secondary:#B8B7BC`; `--ink:#F5F3EC`; brightened accents: `--primary:#B985D6`, `--secondary:#EC7063`, `--accent-amber:#F5B041`, `--accent-blue:#5DADE2`, `--accent-teal:#48C9B0`
- shape: Organic wobbly radii: `--wobble-1:255px 15px 225px 15px / 15px 225px 15px 255px`, `--wobble-2:15px 225px 15px 255px / 225px 15px 255px 15px`, `--wobble-3:125px 10px 20px 185px / 25px 205px 205px 25px` (alternate across `:nth-child` siblings); plus `--radius-sm`/`--radius-md`/`--radius-lg`; comic hard-offset shadows ONLY: `--shadow-sm:2px 2px 0 var(--ink)`, `--shadow-md:4px 4px 0 var(--ink)` (never blurry shadows); 2px solid `var(--ink)` borders; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`, `--ease-bounce:cubic-bezier(0.34, 1.56, 0.64, 1)`; `IntersectionObserver` adds `.in-view` (threshold ~0.2, unobserve after firing, gated on `.js` class on `<html>`); `.doodle-path` draw-in (`pathLength="1"`, `stroke-dasharray:1`, `stroke-dashoffset:1 -> 0` over `1.2s var(--ease-standard)` with staggered `transition-delay`; filled shapes fade opacity); `@keyframes wobble` (-1.5deg <-> 1.5deg); `@keyframes float-doodle` (`translateY` +-8px + slight rotate)

## TYPOGRAPHY & ICONS
- fonts: `--font-hand`: `'Caveat'` (600, 700) for display headings, prices, badges; `--font-base`: `'Patrick Hand'` or `'Kalam'` (400) for body copy (Google Fonts `<link>`)
- scale: Fluid `clamp()` sizing; inputs >= 16px to prevent iOS zoom; casual annotations rotated <= 3deg
- icons: Google Material Symbols (Rounded) for all functional icons (`menu`, `close`, `check`, `star`, `arrows`, `person`, `expand_more`, `error`, `light_mode`/`dark_mode`); EXCEPTION: decorative inline SVG doodles (hero art, squiggle underlines, dashed connectors, stars, arrows, scribble badges) allowed with `stroke-linecap="round"`, `stroke-linejoin="round"`, `stroke-width` 1-3px, `fill="none"`, `pathLength="1"`, `aria-hidden="true"`, `focusable="false"` (SVG presentation attrs allowed; shared styles in `.doodle-path`)

## COMPONENT OVERRIDES
- btn: 2px solid `var(--ink)`, `--wobble-*` radius, `--font-hand`; `.btn--primary` (purple fill, white text), `.btn--secondary` (paper fill, ink text), `.btn--danger` (red, distinct in both themes); hover wobbles +-1deg via `--ease-bounce` + `--shadow-sm`->`--shadow-md`; focus `outline:2px dashed var(--primary); outline-offset:3px;`; active `translate(2px, 2px) scale(0.97)` collapsing offset shadow to 0; loading uses rotating sketchy circle (`border` + `--wobble-*` + `spin`)
- card: 2px `var(--ink)` border, alternating `--wobble-*` across `:nth-child`, `--shadow-sm`; hover `translateY(-2px)` + shadow growth + subtle wobble; `:focus-within` shifts border to `var(--primary)`
- other: `.input-group`: 2px `var(--ink)` border, `--wobble-*` radius, paper bg, >=16px hand font, dashed focus outline, teal valid (`check`), red invalid (`error`); FAQ `<button class="faq__question">` (`grid-template-rows:0fr -> 1fr`, rotating `expand_more`); dashed hand-drawn horizontal section dividers; squiggle SVG underlines under headings drawing on scroll; floating doodles inside `overflow:hidden` containers with `pointer-events:none`

## SECTIONS
- header: Sticky; Caveat wordmark + small doodle mark; smooth-scroll nav anchors; theme toggle (`light_mode`/`dark_mode`); `.btn--primary`; mobile `menu` hamburger -> animated dropdown (`Esc` closes)
- hero: 2-col desktop (stacked mobile); Caveat H1 + squiggle underline; subheadline; dual CTAs ("Start Doodling - it's free" primary, "See how it works" secondary); self-drawing inline SVG doodle scene (sketchbook/rocket/lightbulb) with staggered path delays; 4-6 floating doodles; small trust line with Material icons
- features: 3 `.card--feature` + heading squiggle underline; Material Symbol inside wobbly accent circle (purple / blue / teal), `h3`, description; staggered scroll reveal + hover wobble
- how_it_works: 3 steps; wobbly circle badges with Caveat numerals (`1`, `2`, `3`), `h3` + text; desktop horizontal row connected by curvy dashed SVG path drawing on scroll (mobile vertical simplified/rotated connector)
- testimonials: 3 cards; wobbly-circled avatar (`person` or doodle SVG face in accent colors), decorative doodle quotation marks, quote, name + role, 5 Material `star` icons; cards alternate +-1-2deg tilt and straighten on hover/focus
- pricing: 3 tiers (Free / featured Pro / Studio); featured has "Most Popular" badge inside scribble-circle doodle, accent header, slight desktop scale, stronger shadow, doodle border, `.btn--primary`; Caveat prices; `check` (teal) & `close` (grey) feature lists
- faq: 5-6 items; full-row 44px `<button class="faq__question">` + `grid-template-rows` animation + `expand_more`
- cta: Full-width wobbly-bordered panel with `--shadow-md`, corner doodles, large Caveat headline, supporting line, email `.input-group`
- footer: Grouped links (Product, Company, Support, Legal: About, Blog, Careers, Help Center, Privacy, Terms) with dashed hand-drawn underlines on hover/focus; Material Symbol or text social row (no brand SVGs); auto-updating copyright year; mini doodle logo; "Back to top" link

## DO / DONT
- do: Wrap floating doodles in `overflow:hidden` containers with `pointer-events:none` (zero scroll at 320px); force `stroke-dashoffset:0` and disable wobble/float/draw under `prefers-reduced-motion`
- dont: Use `#ffffff` as `--bg-primary`; use `#95A5A6` or amber for body text on light bg; use Tailwind color utilities; use blurry drop shadows or uniform geometric radii on cards/buttons; use inline SVGs for functional icons
