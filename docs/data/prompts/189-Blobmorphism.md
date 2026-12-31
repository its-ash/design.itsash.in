# THEME: Blobmorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Blobmorphism (2019-present, minimal-organic); soft, friendly, playful mood, generous whitespace (`--space-12` to `--space-24` between sections), warm shadows.
- brand: Nature & Organic products/services (organic produce, plant care, sustainable living); real English copy, no lorem ipsum.

## TOKENS
- light: `--bg-primary:#fef6ef`; `--bg-secondary:#ffffff`; `--surface-strong:#fff0e0`; `--border-default:#ffd9b8`; `--text-primary:#2c1e3a`; `--text-secondary:#6b5a7d`; `--primary:#ff6b6b`; `--secondary:#4ecdc4`; `--yellow:#ffd93d`; `--text-success:#2e7d32`; `--text-error:#c62828`; `--border-success:#2e7d32`; `--border-error:#c62828`; `--blob-gradient:linear-gradient(135deg, #ff6b6b 0%, #ffd93d 50%, #4ecdc4 100%)`; every light bg pairs with `--text-primary` (`#2c1e3a`); use `#fefefe` only where near-white is required.
- dark: `--bg-primary:#1e1626`; `--bg-secondary:#2c1e3a`; `--surface-strong:#3a2b4d`; `--border-default:#4a3a5e`; `--text-primary:#fef6ef`; `--text-secondary:#b9a8cc`; keep `--primary`, `--secondary`, `--yellow` brightened for contrast; pair dark surfaces with light text tokens.
- shape: `--radius-sm:14px`; `--radius-md:32px 48px 28px 40px`; `--radius-lg:56px 40px 64px 36px`; `--radius-pill:999px`; `--blob-shape-a:32px 48px 28px 40px`; `--blob-shape-b:48px 28px 40px 32px`; `--shadow-sm:0 4px 12px rgba(255,107,107,0.18)`; `--shadow-md:0 12px 28px rgba(78,205,196,0.22)`; `--spacing-gap:1rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`.
- motion: `--transition-fast:0.2s`; `--transition-normal:0.4s`; `--ease-standard:cubic-bezier(0.34, 1.56, 0.64, 1)`; hover morphs `border-radius` between `--blob-shape-a` and `--blob-shape-b` with `translateY(-2px)` lift; background gooey blobs run 8-14s `border-radius`/`transform` keyframe cycles; disable morphing and transforms under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Quicksand` (`--font-sans`, body) and `Baloo 2` (`--font-display`, display headings).
- scale: fluid `--text-*` scale; breakpoints at ~768px and ~480px.
- icons: Google Material Symbols (`leaf`, `sprout`, `eco`, `water_drop`, `shopping_basket`, chevron); raw inline SVGs and local icon files forbidden.

## COMPONENT OVERRIDES
- btn: `--radius-pill`; `.btn--primary` uses `--blob-gradient` with dark text; hover lifts + morphs blob radius + shifts shadow; `:focus-visible` uses 3px `--secondary` outline, 3px offset; active `scale(0.97)`; `.btn--danger` distinct in both themes.
- card: `--bg-secondary`, asymmetric blob radius, `--shadow-md`; hover morphs blob radius + `translateY(-3px)`.
- other: raised surfaces (`.nav`, `.badge`, `.input`, pricing cards, testimonial bubbles) use 4 unequal `border-radius` values (`--radius-md`, `--radius-lg`, `--blob-shape-a`, `--blob-shape-b`); FAQ chevron icon rotates on toggle; extend base classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`) with BEM.

## SECTIONS
- header: `.nav` with asymmetric blob radius and theme toggle (`aria-pressed`, `aria-label`).
- hero: Nature & Organic headline + CTA over absolutely positioned gooey blobs (`--blob-gradient` and `--primary`/`--secondary`/`--yellow` single-color variants, 8-14s morph, `pointer-events:none`, `aria-hidden="true"`, low opacity).
- features: 3 organic feature cards with blob surfaces and Material Symbols.
- how_it_works: 3-step Nature & Organic workflow.
- testimonials: testimonial bubbles with asymmetric blob radii, single-column on small viewports.
- pricing: 3-tier pricing cards backed by slow-morphing gooey blobs.
- faq: keyboard-operable `<details>`/`<summary>` or ARIA accordion with CSS transitions and rotating chevron.
- cta: Final CTA with newsletter signup (label, `.input`, `aria-live="polite"` error feedback) backed by gooey blobs.
- footer: secondary links and newsletter signup option.

## DO / DONT
- do: validate both light and dark modes; preserve text contrast over low-opacity background blobs; default flex containers to `align-items: center`.
- dont: use `#ffffff` as page background (use `#fef6ef`); use plain rounded rectangles on raised surfaces; use raw inline SVGs or local icon files; mix conventions outside base classes + BEM.
