# THEME: Nature / Botanical Elements
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Infographic-style, nature-inspired, eco-friendly landing page; warm radial natural lighting, soft diffuse shadows, organic blob morphing, leaf-sway and vine-flow motifs.
- brand: Fictional botanical/eco brand (e.g., plant-care subscription, botanical wellness, eco marketplace); realistic specific English copy; zero lorem ipsum; strict BEM naming (`.card`, `.card__title`, `.card--featured`, `.btn--primary`).

## TOKENS
- light: `--bg-primary:#F6FAF3` (soft botanical near-white, never `#FFFFFF`); `--bg-secondary:#FEFEFE`; `--primary:#2B5F2B` (Forest Green: headings, primary buttons); `--secondary:#27AE60` (Emerald: accents, links, success); `--text-primary:#2B5F2B`; `--text-secondary:#5C6E5C` (darkened sage; never use `#95A5A6` for text, reserve Cool Grey for decorative borders/dividers only); `--accent-amber:#F39C12` (highlights, "Most Popular" badge, warm glow; never small text on light bg; amber fills take `#2E1F05` dark text); `--accent-info:#3498DB`; `--accent-premium:#9B59B6`; `--text-error`/`--border-error:#E74C3C`; `--text-success`/`--border-success:#27AE60`; `--border-default`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; `--bg-primary:#0F2113` (deep forest); `--bg-secondary:#1A3120`; `--text-primary:#EAF5EA` (soft mint); `--text-secondary:#AFC6AF`; Forest Green `#2B5F2B` reserved for surfaces/borders (too dark for text); primary buttons use Emerald `#27AE60` fill with dark text; lightened accents `--accent-info:#5DADE2`, `--accent-premium:#AF7AC5`; amber `#F39C12` works on dark surfaces.
- shape: `--radius-sm:8px`, `--radius-md:14px`, `--radius-lg:24px`; `--shadow-sm`, `--shadow-md` (soft, diffuse, low-opacity natural lighting, never harsh black); `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; CSS-only botanical ornaments (`clip-path` organic shapes, morphing blob `border-radius`, gradient vine lines, pseudo-elements).
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.45, 0.05, 0.35, 1)` (organic curve); staggered leaf-sway animation, slow blob `border-radius` morphing, floral border scroll reveals, `IntersectionObserver` `.is-visible` progressive enhancement; `prefers-reduced-motion: reduce` disables leaf sway, blob morphing, and scroll reveals.

## TYPOGRAPHY & ICONS
- fonts: `--font-heading` Google Fonts serif (`Playfair Display` or `Lora`); `--font-base` Google Fonts rounded sans (`Nunito` or `Quicksand`).
- scale: fluid `clamp()` sizing; zero horizontal overflow.
- icons: Google Material Symbols Outlined (variable font); botanical/eco glyphs (`eco`, `spa`, `local_florist`, `filter_vintage`, `park`, `nature`, `water_drop`, `sunny`, `recycling`, `psychiatry`); zero inline SVGs, zero local files, zero emoji icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (forest light / emerald+dark-text dark), `.btn--secondary` (outline), `.btn--accent` (amber fill + `#2E1F05` text), `.btn--ghost`, `.btn--danger` (distinct red in both themes); outline + box-shadow focus ring (`--secondary`).
- card: `.card` (`--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`), hover `translateY(-2px)` + `--shadow-md`, focus-within `--secondary` border; `.card--skeleton` shimmer.
- other: Tailwind CSS (CDN/build) or custom CSS with `@layer`/`@apply` mapped to variables; `.input-group` (`align-items: flex-start` exception); modal (`--z-modal`, dimmed backdrop, `close` icon button, focus trap + return, `Esc`/overlay close) triggered by Final CTA / pricing "Get started" buttons; accessible `<button>` FAQ accordion.

## SECTIONS
- header: sticky translucent `--bg-primary` + backdrop blur; eco-icon logo + brand name, nav links with vine-like underline-grow hover/focus, theme toggle, CTA button; mobile hamburger dropdown (`--z-dropdown`).
- hero: serif headline, subcopy, 2 CTAs; circular/wreath cluster of Material Symbol leaves/flowers with staggered leaf sway, slow-morphing organic CSS blob shapes, warm radial amber/green natural-light glow (`aria-hidden`).
- features: 3 `.card`s with circular emerald-tinted leaf-motif icon badge, title, description; staggered floral border reveal on scroll.
- how_it_works: 3-step infographic flow; numbered circular badges connected by CSS gradient curved vine lines; alternating desktop alignment, vertical vine connector on mobile.
- testimonials: 3 cards with quote, CSS initials avatar (or person Material Symbol), name, role, star rating + `aria-label`.
- pricing: 3 tiers; middle tier highlighted with emerald `--secondary` border, elevated shadow, amber `#F39C12` "Most Popular" badge (`#2E1F05` text); check-icon features; premium tier may use `--accent-premium`; CTA opens modal or triggers feedback.
- faq: 5-6 Q&As in keyboard-accessible accordion with rotating chevron Material Symbol.
- cta: full-bleed section with curved organic `clip-path` edges, headline, validated email capture `.input-group` form or modal trigger.
- footer: brand block, 2-3 secondary link columns, Material Symbol social links, copyright line.

## DO / DONT
- do: construct all requested botanical/floral illustrations using CSS `clip-path`, blob radii, and gradients + Material Symbols instead of SVGs.
- dont: use `#FFFFFF` in light mode, `#95A5A6` for text, `#2B5F2B` for dark-mode text, small amber text on light backgrounds, inline SVGs, or emoji icons.
