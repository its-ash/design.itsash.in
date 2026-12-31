# THEME: Radial Diagram / Donut Chart
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: modern infographic aesthetic; central radial donut chart, flat vector iconography, dotted connector lines, numbered lists, thick 3px framing borders, symmetrical centrally balanced layout, flat illumination
- brand: original fictional data-visualization / infographic SaaS product; realistic English copy; no lorem ipsum

## TOKENS
- light: `--primary:#005E7F` (Deep Teal); `--secondary:#D91A8C` (Magenta); infographic palette `--accent-teal:#005E7F`, `--accent-magenta:#D91A8C`, `--accent-red:#E61E25`, `--accent-orange:#E88817`, `--accent-green:#58B062`, `--accent-blue:#009DDC`; `--border-error:#E61E25`; `--border-success:#58B062`; `--bg-primary`/`--bg-secondary` use `#fefefe` or light teal tint (never `#ffffff` for page/card surfaces; `#FFFFFF` reserved strictly for white glyphs/text on colored fills); define darkened AA-compliant text variants where pure accents fail AA on light surfaces; define `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; deep teal-black surfaces (e.g., `#0e1a21`/`#16262f`); light text `#f2f6f8`; brightened AA-compliant accent text variants while preserving pure palette fills/strokes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` kept subtle (flat illumination prefers thick borders over heavy shadows); `--frame-border:3px solid var(--border-default)` on cards, section frames, numbered circles, CTA band; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `IntersectionObserver` adds `.is-animated` for staggered donut `stroke-dashoffset` draw, dotted connector draw/fade, and `requestAnimationFrame` center count-up (paired with static `sr-only` value); `prefers-reduced-motion` renders final states instantly

## TYPOGRAPHY & ICONS
- fonts: Google Fonts serif `--font-heading` (e.g., Playfair Display or Merriweather) for headings; sans-serif `--font-base` (e.g., Inter or Roboto) for body, labels, buttons, numbers
- scale: serif headings; sans-serif body copy, labels, buttons, and numbers; fluid sizing across 1024px/768px/480px breakpoints
- icons: Google Material Symbols Rounded; minimalist white glyphs centered inside accent-colored circular badges with 3px framing border where fitting; signature `donut_large`, `light_mode`/`dark_mode`, `menu`, `star`, `check`, `expand_more`, `progress_activity`, `error`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (deep teal fill, white text), `.btn--secondary` (magenta fill, white text), `.btn--outline` (transparent, 3px border), `.btn--danger` (red fill, distinct in both themes); `.is-loading` renders spinning `progress_activity` preserving `min-width`
- card: `--bg-secondary`, `border:var(--frame-border)`, `--radius-md`, `--spacing-gap` padding; `:focus-within` highlights border (e.g., magenta); `.card--skeleton` shimmer; empty state with large Material Symbol
- other: clean custom CSS in `style.css` organized with `@layer tokens, base, layout, components, utilities` (no Tailwind); `.donut` inline SVG `<circle>`/`<path>` segments (`stroke-dasharray`/`stroke-dashoffset`, `fill:none`, `role="img"`, `aria-label` data summary) + dotted guide lines (`stroke-dasharray:4 4`) to `<button aria-pressed>` legend items; hover/focus thickens segment `stroke-width` + shifts brightness and bolds/underlines linked legend text + fills numbered circle; optional modal uses `--z-modal`

## SECTIONS
- header: sticky; `donut_large` in teal circle + serif wordmark, smooth-scroll anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, `menu` mobile dropdown at `--z-dropdown`
- hero: symmetrical 2-col flex inside thick-bordered infographic frame (stacks on mobile); left: serif H1, sans subcopy, primary + outline CTAs; right: central radial donut chart (5-6 accent segments, dotted connectors to 1-5 numbered legend, center count-up %, restacks legend below chart on mobile)
- features: 3 `.card`s in flex row (col on mobile); white Material Symbol in colored circle (rotate teal, magenta, blue), serif title, sans description, 3px border
- how_it_works: 3 steps in horizontal row (vertical on mobile) joined by `border:3px dotted var(--border-default)` connectors drawn on scroll; large numbered circles (1, 2, 3) with 3px frame border + accent fill on highlight, Material Symbol, title, short copy
- testimonials: 3 `.card`s; quote, `star` rating, flat colored-circle initials avatar (no external images), name, role
- pricing: 3 tiers; middle tier featured with thicker/magenta border + "Most Popular" badge; tier name, price, `check` feature list, `.btn` demonstrating loading->success flow
- faq: 5-6 item ARIA accordion (`<button aria-expanded aria-controls>`, rotating `expand_more`, CSS grid-rows/max-height panel); never a modal
- cta: full-width thick-bordered band; serif headline, copy, email `.input-group` + submit `.btn` with validation and `aria-live` feedback
- footer: multi-col secondary links (Product, Company, Resources, Legal), Material Symbol social icons in bordered circles, copyright

## DO / DONT
- do: allow inline SVG strictly for `.donut` data viz segments (`stroke-dasharray`) and optional structural connectors; pair segment/legend hover with non-color cues (bold/underline text + circle fill)
- dont: use `#ffffff` for page/card surfaces; use inline SVGs for icons; mix Tailwind or non-BEM classes; render FAQ as a modal
