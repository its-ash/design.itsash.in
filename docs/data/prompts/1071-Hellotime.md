# THEME: Hellotime
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: near-monochrome editorial command-center aesthetic; paper-white canvas, near-black Ink type, flat surfaces with hairline Fog borders, 16px card radii, single dark Charcoal CTA per section, one Electric Blue gradient accent restricted solely to inline hero keyword highlights
- brand: fictional brand name, product, and English copy required; never use "Hellotime", its logo, trademarks, or product names; no lorem-ipsum-only submissions

## TOKENS
- light: `--color-paper`: `#fefefe` (canvas/cards; always use `#fefefe`, never `#ffffff`, where near-white needed); `--color-ink`: `#151619` (primary text, hero eyebrow pill border); `--color-charcoal`: `#25272d` (primary filled CTA bg, dark CTA card bg, inverted pricing tier); `--color-graphite`: `#363940` (nav links); `--color-smoke`: `#7f8491` (metadata, helper, subtext, footer text); `--color-pewter`: `#b0b3bb` (outlined ghost button border); `--color-fog`: `#c8cad0` (1px hairline card/nav/footer borders); `--color-ash`: `#e1e2e5`; `--color-mist`: `#f3f3f5` (subtle wash/pricing highlight option); `--color-signal-green`: `#059669`; `--color-electric-blue`: `linear-gradient(90deg, #0560fd 0%, #3a8dff 50%, #c3d9ff 100%)` (inline hero keyword text gradient ONLY); map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: provide `.dark` and `@media (prefers-color-scheme: dark)` overrides enforcing opposite-luminance contrast pairing
- shape: base unit 8px; `--spacing-8` to `--spacing-240`; 64-80px vertical rhythm between sections; 32px card padding; `--radius-sm`: `8px` (buttons, inputs, nav), `--radius-md`: `12px`, `--radius-lg`: `16px` (cards, sections; never > 20px except 9999px hero eyebrow pill); `--shadow-sm`/`--shadow-md`: flat/none (no drop shadows, glows, or colored elevation); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; smooth transitions on state changes respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base`: `'Inter', sans-serif` (SF Pro substitute; grotesque only, no serif/display/script)
- scale: `--text-caption`: 14px (lh 1.5); `--text-body`: 16px (w400, lh 1.5, `#151619`); `--text-subheading`: 18px (lh 1.6); `--text-heading-sm`: 20px (lh 1.33); `--text-heading`: 24px (lh 1.2); `--text-heading-lg`: 40px (lh 1.14, ls -0.4px); `--text-heading-xl`: 48px (lh 1.14, ls -0.8px); `--text-display`: 64px (w700, lh 1, ls -1.2px); `--text-display-lg`: 80px (w700, lh 1, ls -1.6px)
- icons: Google Material Symbols only; raw inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: Primary Charcoal Filled (`#25272d` bg, `#fefefe` text, 8px radius, single primary CTA per section); Secondary Ghost Outlined (transparent, 1px `#b0b3bb` Pewter border, 8px radius, 16px horizontal padding)
- card: Standard Flat Card (`#fefefe` bg, 1px `#c8cad0` Fog border, 16px radius, 32px padding, flat/no shadows); Dark Filled Card (`#25272d` Charcoal bg, `#fefefe` Paper text, 16px radius, 32px padding)
- other: Hero Eyebrow Pill (`1px solid #151619` border, 9999px radius, 12px w500); product UI timeline bars (if shown) are sole source of saturated color

## SECTIONS
- header: sticky; `#fefefe` bg, 8px v-padding, 1px `#c8cad0` bottom border; left logo+wordmark 18px w600 `#151619`; 4 nav links 14px w500 `#363940` (32px gap); right ghost outlined button (`#b0b3bb` border, 8px radius, 16px h-padding) + theme toggle
- hero: centered column, 64-80px top padding; eyebrow pill link ('A different kind of pricing ->', 1px `#151619` border, 9999px, 12px w500); 80px w700 headline (ls -1.6px) with one inline phrase clipped to Electric Blue gradient; 18px w400 `#7f8491` subtext (max-width ~640px); centered `#25272d` filled CTA
- features: 3 flat cards (`#fefefe`, 1px `#c8cad0` border, 16px radius, 32px padding) in flex layout
- how_it_works: 3 numbered steps in 16px radius cards or flat rows
- testimonials: 2-column grid (1 col <768px), 24px gap; `#fefefe` cards, 1px `#c8cad0` border, 16px radius, 32px padding; 20px-tall partner logo top-left, 16px w400 `#151619` quote, 14px w500 name + 14px w400 `#7f8491` role
- pricing: 3 tiers, 16px radius hairline-bordered cards; highlighted tier uses `#25272d` Charcoal fill (inverted) or `#f3f3f5` Mist wash
- faq: accordion with hairline borders and smooth expand/collapse
- cta: Dark Filled Card (`#25272d` bg, `#fefefe` text, 16px radius, 32px padding)
- footer: hairline top border, secondary links, `#7f8491` Smoke text

## DO / DONT
- do: BEM naming strictly; 16px radius on cards/sections and 8px on buttons/inputs/nav; Charcoal filled button as single primary action per section; 64-80px section rhythm and 32px card padding; use weight/fill/border changes (not color) for status/state; grotesque Inter only; product UI timeline bars as sole saturated color
- dont: never use Electric Blue gradient as button fill or large background (inline hero headline keywords only); never use drop shadows, glows, or colored elevation; never use radii > 20px on cards/sections; never center-align body paragraphs (only headlines, CTAs, short labels); never use serif, display, or script faces
