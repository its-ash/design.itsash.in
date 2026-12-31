# THEME: Cerrado Minimalista
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nature & Organic; Brazilian Cerrado savanna: golden grass, red earth, dry green vegetation, sparse organic forms, sustainable eco mood, breeze-like micro-motion, vast airy spacing
- brand: one coherent fictional eco/Cerrado concept (e.g. sustainable lifestyle, conscious tourism, or savanna restoration; Portuguese proper noun allowed e.g. "Raiz do Cerrado"); realistic English marketing copy

## TOKENS
- light: `--primary:#C8A951` (Cerrado Gold); `--secondary:#CC5533` (Terracotta); `--accent-sand:#E8D5B7` (Sand Beige); `--accent-green:#7A8B5C` (Dry Green); `--text-primary:#6B4226` (Earth Brown); `--text-secondary:#8B8680` (Stone Gray); `--bg-primary:#FAF7F2` (Cotton White + CSS paper grain; never `#ffffff`, `#fefefe` if near-white needed); `--bg-secondary:#F3E9D6`; `--accent-sky:#87CEEB` (Dry Sky Blue, sparingly e.g. hero sky); `--text-on-primary`, `--text-on-secondary`; AA `--text-success`/`--text-error` distinct from Terracotta; `--border-default`, `--border-success`, `--border-error`
- dark: "Dry Night Savanna" under `@media (prefers-color-scheme:dark)` + `.dark` (mandatory despite light-only source note); `#241A12` primary bg, `#2E2118` secondary bg, light sand/cotton text, gold preserved, lightened Terracotta (e.g. `#E07B57`) for AA contrast; `localStorage` + `prefers-color-scheme` fallback
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg`; `--radius-organic:8px 16px 8px 16px` (cards, buttons, inputs, decorative shapes); `--shadow-sm`; `--shadow-md:0 4px 16px rgba(107,66,38,0.08)`; `--spacing-gap`; `--section-padding:5rem 0`; container `max-width:1100px`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `.grass` blades `@keyframes sway 8s ease-in-out infinite` (`transform-origin:bottom`, staggered `animation-delay`); fade-up `IntersectionObserver` reveals; `prefers-reduced-motion` disables sway, transforms, smooth scroll (keep color/opacity transitions)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'DM Sans','Nunito Sans',sans-serif` (DM Sans 400/500/700, Nunito Sans fallback); `--font-accent:'Libre Baskerville',serif` (400/700 + italic)
- scale: `clamp()` fluid type; Libre Baskerville accents/headings
- icons: Google Material Symbols Rounded only (sole non-icon SVG exception: CSS-embedded data-URI SVG noise filter or layered gradients for `--bg-primary` recycled-paper grain background)

## COMPONENT OVERRIDES
- btn: `--radius-organic`; `.btn--primary` Cerrado Gold bg + deep-earth text; `.btn--secondary` Terracotta; `.btn--ghost`; `.btn--danger` distinct in both themes; border-based CSS spinner `.is-loading`
- card: `--bg-secondary`, `--radius-organic`, hover `--shadow-md` + `translateY(-2px)`, `focus-within` border highlight, desktop staggered `nth-child` vertical offsets; `.skeleton` shimmer + empty-state CSS pattern defined
- other: `.grass` div blades with organic radius + gradient fills; `.accordion` (`<details>/<summary>` or ARIA button/region) with rotating chevron; footer `.input-group` newsletter with `aria-live="polite"`; optional modal CSS states if overlay added

## SECTIONS
- header: sticky; brand mark, anchor nav, sun/moon theme toggle (`aria-pressed`, `aria-label`, `aria-live`), mobile menu button
- hero: asymmetric flex row: ~55% text (eyebrow badge, H1 with one Terracotta serif accent word, copy, primary + ghost CTAs, trust microcopy) + ~45% CSS savanna art (Dry Sky Blue gradient disc, gold sun, layered red-earth mounds, swaying `.grass` blades)
- features: heading + intro; 3 `.card`s (3 -> 1 col) with Material Symbol inside sand-bg green/gold organic icon chip, title, copy; desktop staggered offsets
- how_it_works: 3 steps with Libre Baskerville `01`/`02`/`03` organic badges, desktop dashed connecting line (`::before`/`::after`, hidden on mobile), icon, title, text
- testimonials: 3 `.card`s with quote Material Symbol, italic serif quote, CSS-gradient initials avatar circle, name, role; staggered offsets
- pricing: 3 tiers with organic names (e.g. Sprout / Bloom / Canopy); middle `.card--featured` (gold border, "Most Popular" badge, elevated shadow, primary CTA; others secondary); price, billing period, check Material Symbol feature lists
- faq: 5-6 brand questions in accessible accordion (height + chevron rotation)
- cta: full-width `--secondary` (Terracotta) band with light contrast text; inverted CTA (`--bg-primary` bg, Earth Brown text)
- footer: brand + tagline, 2-3 secondary link columns, newsletter `.input-group` (submit validation, loading button, `aria-live` success), copyright + Material Symbol social links

## DO / DONT
- do: Tailwind `@layer`/`@apply` or custom CSS mapped to tokens (`.container`, `.section`, `.btn`, `.card`, `.input-group`, `.accordion`, `.grass`, `.badge`); skip-to-content link; BEM naming
- dont: `#ffffff` bg; external image files, local icons, inline icon SVGs; inline CSS/scripts; lorem ipsum; breaking reading/focus order with asymmetry
