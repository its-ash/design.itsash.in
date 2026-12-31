# THEME: Made With Gsap
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Editorial ink-on-warm-concrete aesthetic; near-monochrome canvas, single vivid lime voltage accent, architectural tight-tracked display type, sharp-leaning radii, hard 1px borders, zero shadows, zero gradients.
- brand: Fictional brand name, product, and English copy; never use "Made With Gsap", its logo, trademarks, or product names.

## TOKENS
- light: `--color-lime-voltage:#c9fe6e`; `--color-concrete:#f1f1f1` (`--bg-primary`, never pure white; use `#fefefe` where near-white needed); `--color-ink:#121212` (`--text-primary`, `--border-default`); `--color-charcoal-edge:#252525` (`--border-error`); `--color-fog:#777777` (`--text-secondary`); `--color-graphite:#1a1a1a`; `--color-paper:#ffffff` (`--bg-secondary`); `--text-success:#2e7d32`; `--text-error:#c62828`; `--border-success:var(--color-lime-voltage)`.
- dark: Invert bg/text under `@media (prefers-color-scheme: dark)` and `.dark` (dark surfaces pair with light text; preserve `#c9fe6e` contrast).
- shape: `--radius-sm:2px` (buttons/links); `--radius-md:8px` (cards); `--radius-lg:12px` (max radius); `--shadow-sm:none`, `--shadow-md:none`; max-width `1440px` centered, section gaps `80-120px`, card pad `24-32px`, element gap `12-16px`, `--spacing-gap:16px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; card hover `translateY(-2px)` or border shift; active `scale(0.97)`; showcase demo cards tilted `-12deg` to `+12deg` in overlapping fans.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Inter Tight (weights 500, 700 only; substitute for LayGrotesk); OpenType `"cswh", "dlig", "hlig", "kern", "liga", "ss02"`.
- scale: `--text-caption:12px` (lh 1.3, ls 0); `--text-body-sm:18px` (lh 1.2); `--text-body:22px` (lh 1.2); `--text-subheading:40px` (lh 1.08, ls -0.4px); `--text-heading-sm:44px` (lh 1.08, ls -0.44px); `--text-heading:65px` (lh 1.0, ls -1.3px); `--text-heading-lg:100px` (lh 0.9, ls -3px); `--text-display:250px` (lh 0.8, ls -10px). Display 65-250px weight 700 only; body/UI 18-22px weight 500; zero weight 400.
- icons: Google Material Symbols (`24px` card icons, `12px` inline left arrow on hero CTA, rotating chevron in FAQ).

## COMPONENT OVERRIDES
- btn: Primary lime CTA: `#c9fe6e` fill, `#121212` ink text, `2px` radius, `16px 10px` pad, `12px` inline arrow icon left of label; ghost outline button for non-featured pricing tiers.
- card: Concrete or Paper surface, `8px` radius, `1px #121212` border, `24-32px` pad, hover border shift to lime or charcoal, no shadows; demo fan cards tilted `-12deg` to `+12deg`.
- other: FAQ accordion: question `22px` 700 Ink, answer `18px` 500 Fog, smooth height transition, rotating chevron, `aria-expanded`/`aria-controls`.

## SECTIONS
- header: Sticky `64-72px` height, Concrete bg, `1px #121212` bottom border; left wordmark `22px` 700 Ink; center nav links `18px` 500 Ink (`15-16px` horizontal pad); right `"Sign In"` text link + lime CTA button.
- hero: Concrete canvas; left-aligned `100px` 700 Ink headline (lh `0.90`, ls `-3px`, `60%` viewport width); `22px` 500 Fog paragraph (`max-width:480px`) right or below; lime CTA with `12px` left arrow icon.
- features: 3-column desktop grid (stack mobile); `24px` Material Symbol (Ink or lime), `44px` 700 heading, `18px` 500 Fog body, `1px` Ink border, `8px` radius.
- how_it_works: 3-step row (stack mobile) with `65-100px` 700 numeral (Ink or lime), heading, description, connected by `1px` Ink line/arrow (no decoration).
- testimonials: 2-3 cards alternating with at least one dark inverted `#121212` card; quote `22-40px` 500 Paper/Concrete text, author `18px` 700, role `12px` uppercase Fog.
- pricing: 3 tiers side by side; middle/featured tier has `2px` lime border + lime CTA; price `65-100px` 700; check icon list; ghost outline buttons on non-featured tiers.
- faq: Accordion Q&A with rotating chevron.
- cta: Full-bleed dark inverted `#121212` Ink band; `65-100px` 700 Paper text headline; lime CTA centered or left-aligned.
- footer: Concrete bg, `1px` Ink top border, `40-60px` vertical pad; 3-4 column link grid (headers `12px` uppercase 700 Fog, links `18px` 500 Ink, `12px` row gap); bottom copyright + small links.

## DO / DONT
- do: Use Inter Tight 700 at 65-250px (lh <=1.00, scaled negative tracking) and 500 at 18-22px; reserve Lime Voltage for primary CTAs and active accent borders (max 1-2 per viewport); use `8-12px` card radii and `2px` button/link radii; invert demo/CTA bands in `#121212`; tilt demo cards `-12deg` to `+12deg`.
- dont: No weight 400 anywhere; no secondary chromatic colors; no box-shadows; no gradients; no pill shapes or radius >12px; no center-aligned headlines; no display line-height >1.08.
