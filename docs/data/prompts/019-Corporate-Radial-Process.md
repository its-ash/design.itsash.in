# THEME: Corporate Radial Process
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: professional, structured, organizational; Modern Corporate era; flat, vector-clean, matte finish; Corporate & SaaS
- brand: fictional B2B SaaS for business process orchestration/automation; invent coherent brand name; realistic English copy

## TOKENS
- light: `--primary: #008B8B`, `--secondary: #20B2AA`, `--bg-primary: #FEFEFE` (overrides source `#FFFFFF`), `--bg-secondary` subtly teal-tinted near-white, `--text-primary: #333333`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; process segments `--segment-1: #008B8B`, `--segment-2: #20B2AA`, `--segment-3: #48D1CC`
- dark: mandatory override (source marked unsupported) via `@media (prefers-color-scheme: dark)` and `.dark`: deep teal-charcoal surfaces (`#0C1B1A` / `#122524` range), light text (`#EAF5F4` range), brightened teal accents (`#4FD1C5` range) preserving 1->2->3 segment progression and AA contrast
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md` (minimal shadows for flat matte finish); circular/radial elements `border-radius: 50%` centered flex; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `:active` `scale(0.97)`; smooth reduced-motion-aware anchor scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `'Open Sans'` (400, 600, 700) bound to `--font-base`
- scale: fluid type and spacing down to 320px
- icons: Google Material Symbols only (`format_quote`, `person`, `check`, white glyphs inside process arc segments); raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn--primary` (solid `--primary` + light text), `.btn--secondary` (teal outline), `.btn--danger` (distinct in both themes); loading spinner or animated Material Icon
- card: `.card` on `--bg-secondary`, `1px` `--border-default`, `--radius-md`, `--shadow-sm`, flat matte (no gloss/heavy gradients); `.card--featured` middle pricing tier with `--primary` border, "Most popular" badge, elevated shadow
- other: strict BEM only (`.block__element--modifier`); clean custom CSS (optional Tailwind `@layer`/`@apply`) mapping `.btn`, `.card`, `.input-group`, `.process-arc`; "Book a demo" modal (opening, open, loading, success/error, closing states)

## SECTIONS
- header: sticky; Material Symbol + wordmark logo, anchor nav to all sections, theme toggle (`aria-pressed`/`aria-label`), compact "Get started" `.btn--primary`
- hero: eyebrow badge, H1 with 1 teal-accented word, subcopy, dual CTAs (primary + secondary), CSS radial motif (`aria-hidden` partial ring echoing 3 segment colors)
- features: 3 `.card`s each with circular teal-tinted Material Symbol token (`border-radius: 50%`), title, description
- how_it_works: signature pure-CSS semi-circular segmented process arc (`conic-gradient` hard stops masked into ring or 3 rotated arc segments) in `--segment-1` `#008B8B`, `--segment-2` `#20B2AA`, `--segment-3` `#48D1CC`, white Material Symbol glyph per segment, step numbers `01`/`02`/`03` (`aria-hidden`); paired with accessible ordered list of the 3 steps (title + description); scales fluidly or becomes vertical timeline on mobile with segment colors
- testimonials: 3 `.card`s with `format_quote`, quote, name, role/company, circular `person` Material Symbol avatar tinted in teal scale (no external images)
- pricing: 3 tiers with price, `check` feature list, CTA; middle tier uses `.card--featured`
- faq: accessible accordion (`<button>` with `aria-expanded` and `aria-controls`, CSS-animated panels)
- cta: full-width `--primary` band with light text, headline, `.input-group` email capture form (`aria-live` feedback, valid/invalid/loading states)
- footer: columns (Product, Company, Resources, Legal), Material Symbol social icons, `--text-secondary` links, copyright

## DO / DONT
- do: build flat vector shapes strictly via CSS (`conic-gradient` arcs, circles, borders) + Material Symbols; enforce BEM throughout; include "Book a demo" modal and `localStorage` theme persistence
- dont: pure `#FFFFFF` bg, inline SVGs, gloss/heavy gradients, mixed naming conventions
