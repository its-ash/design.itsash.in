# THEME: POINTS OF LIGHT - a living braille field
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s Swiss Modernism + tactile neumorphism; strict visible 12-column modular grid, asymmetric split, generous whitespace, small-caps/mono numbered eyebrows (`01 - Features`); living braille-field motif of raised/recessed circular dots and pulsing amber points of light.
- brand: POINTS OF LIGHT, fictional tactile light interface ("Information you can feel."); reuse braille-cell motif in logo mark, section markers, step indicators, dividers, footer; English copy only.

## TOKENS
- light: default primary presentation; `--bg-primary: #dfe3ea`; `--bg-secondary: #eaeef4` (raised card surface); `--text-primary: #232830`; `--text-secondary: #5c6472` (AA-compliant; `#8a92a0` reserved for muted/decorative/large only); `--accent: #ffb347` (decorative/large display only; amber surfaces/buttons always carry `--accent-ink: #232830` text); `--text-success: #1d7a3e`; `--text-error: #b3261e`; `--border-default: rgba(35,40,48,0.14)`; `--border-error`; `--border-success`; `--neu-light`, `--neu-dark` dual shadow tokens; never `#ffffff` (`#fefefe` if near-white needed).
- dark: mandatory under `.dark` and `@media (prefers-color-scheme: dark)` guarded so `.dark` wins; `--bg-primary: #1e222a`; `--bg-secondary: #2a303a`; `--text-primary: #e6eaf1`; `--text-secondary: #a9b1bd`; `--text-success: #7dd8a0`; `--text-error: #ff9d94`; retain `#ffb347` accent + `#232830` ink; redefine `--neu-light`/`--neu-dark` for dark surfaces.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm` (neumorphic), `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; every interactive neumorphic surface also has a visible 1px border + strong focus ring.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; gentle amber dot pulse with `:nth-child()` staggered `animation-delay` (no inline styles); `prefers-reduced-motion: reduce` disables pulses, reveals, transforms, `scroll-behavior`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Archivo (600, 700, 800); `--font-base`: Inter (400, 500, 600); `--font-mono`: IBM Plex Mono (400, 500 for eyebrows, section numbers, step numerals, stats, roles).
- scale: fluid `clamp()` typography; breakpoints 640px, 768px, 1024px.
- icons: Google Material Symbols Rounded (`progress_activity`, `expand_more`, `format_quote`, `check`, sun/moon); zero inline SVGs, local files, emojis, or external images.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (amber gradient + `--accent-ink` `#232830`), `.btn--ghost` (`--border-default` + transparent), `.btn--dark`, `.btn--danger` (distinct in both themes); `.is-loading` swaps label for rotating `progress_activity`.
- card: `.card`; `--bg-secondary`, `--border-default`, `--radius-lg`, neumorphic `--shadow-sm`; hover elevation + `translateY(-2px)`; `:focus-within` shifts border to amber accent; `.skeleton` shimmer + `.empty-state` classes defined.
- other: CSS Grid authorized and required for macro layout (12-column page grid, hero braille field, feature/pricing/testimonial rows, footer columns); Flexbox inside every component (`align-items: center` default); strict BEM; `.input-group` uses inset neumorphic surface on focus; do not invent a modal on this page; layered CSS (`tokens -> base -> layout -> components -> utilities`), Tailwind optional if mapped to tokens.

## SECTIONS
- header: sticky (adds `is-scrolled` past hero); CSS-drawn braille dot-cluster logo + wordmark; nav anchors (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon toggle; compact `.btn--primary` CTA.
- hero: Swiss asymmetric grid split; left: mono eyebrow (`A LIVING BRAILLE FIELD`), Archivo H1 ("Information you can feel."), subcopy, `.btn--primary` ("Experience the field") + `.btn--ghost` ("See how it works"), mono stat row; right/background: living braille field CSS Grid of circular `.dot` elements (neumorphic raised/recessed + `.dot--lit` amber gradient with staggered `:nth-child()` pulse, hover brighten/lift, `aspect-ratio` panel + radial amber glow).
- features: `01 - Features` mono eyebrow; 3 cards each with `aspect-ratio: 1/1` neumorphic Material Symbol tile, mono label, heading, body copy.
- how_it_works: `02 - How It Works`; 3 step cards with mono numerals `01 / 02 / 03`, connected by dotted braille-motif line (desktop) / vertical line (mobile).
- testimonials: `03 - Testimonials`; 3 quote cards with `format_quote`, copy, CSS circle `aspect-ratio: 1/1` gradient initials avatar (`aria-hidden`), mono name + role.
- pricing: `04 - Pricing`; 3 themed tiers (e.g. Dot / Field / Constellation); middle tier gets amber border, mono `RECOMMENDED` badge, subtle glow; `check` icon feature lists; CTA demonstrates loading -> success cycle.
- faq: `05 - FAQ`; 5-6 items in narrow centered column; `<button aria-expanded>` + rotating `expand_more` + CSS `grid-template-rows: 0fr -> 1fr` transition.
- cta: ink-surface band (`#232830`) with radial amber gradient glow; headline, email `.input-group` + submit button, reassurance microcopy.
- footer: decorative braille dot row along top edge; logo mark + one-line description; 3 secondary link columns (Product: Features, Pricing, FAQ; Company: About, Careers, Contact; Resources: Documentation, Accessibility, Support); circular Material Symbol social buttons; copyright + back-to-top link.

## DO / DONT
- do: enforce contrast law (never small amber text on `#dfe3ea`; `#232830` text on amber); pair neumorphic surfaces with 1px visible border + strong focus ring; fix horizontal overflow causes directly instead of `overflow-x: hidden`.
- dont: use `#ffffff`, `element.style`, inline styles, inline SVGs, external images, modals, carousels, cookie banners, analytics, or chat widgets.
