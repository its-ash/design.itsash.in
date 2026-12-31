# THEME: Atlantic.vc
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Midnight observatory wireframe aesthetic; electric cobalt + ice-white type on layered charcoal, cool-white hairline borders; dark theme (default dark).
- brand: Fictional brand, product, and English copy; never use "Atlantic.vc", its logo, trademarks, or product names.

## TOKENS
- light: Light-mode bg `#fefefe` where near-white needed; light bg pairs with dark text.
- dark: `--color-void-black:#000000` (base); `--color-carbon:#0d0d0f` (canvas/cards); `--color-graphite:#232529` (footer border region); `--color-slate:#2b2f33` (elevated card/layer); `--color-iron:#41464c`; `--color-steel:#565e66`; `--color-fog:#6c757f`; `--color-iron-edge:#565657`; `--color-ice-white:#d8eaff` (primary text, 1px borders/hairlines, 20% opacity on card borders); `--color-electric-cobalt:#1f58f2` (highlight words in `#d8eaff` headlines, sparkle mark, hero particle canvas ONLY); `--color-signal-orange:#ff4105` (outlined action buttons and active nav state with marker dot ONLY); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`. Layering: `#000000` -> `#0d0d0f` -> `#232529` -> `#2b2f33`.
- shape: `--radius-sm:8px` (buttons/tags); `--radius-md:16px` (cards); `--radius-lg:24px` (large cards); `40.798px` pill badges only; shadows: none (depth via surface stepping); spacing 4/8/12/16/20/24/32/80/100/148/200/240px; max-width 1400px; section gap 100px; card pad 32px; element gap 16px; z-index `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base` Monument substitute = Inter (weight 400 only, never bold; add size, not weight); `--font-mono` = JetBrains Mono (10-14px uppercase, tracking 0.06-0.16em).
- scale: caption 10px/1.00/1.6px (mono uppercase); body 14px/1.5/0.84px; heading-sm 24px/1.24/-0.24px; heading 64px/1.06/-0.64px (-0.01em at <=64px); display 96px/1.00/-2.88px (-0.03em at 96px).
- icons: Google Material Symbols only; 24px bordered square scroll indicator with chevron; decorative 6/8-point sparkle star (`#1f58f2`, ~40px, hand-drawn jitter) left of section headlines.

## COMPONENT OVERRIDES
- btn: No filled buttons; all CTAs outlined with chromatic `#ff4105` border on transparent bg, 8px radius.
- card: `#0d0d0f` or `#2b2f33` surface, 1px `#d8eaff` border (20% opacity), 16px radius (24px large cards), 32px pad, no shadows.
- other: All borders/hairlines 1px `#d8eaff`; specific pill badges at `40.798px` radius.

## SECTIONS
- header: 1400px max container; logo left; center-left nav items (HOME, APPROACH, TEAM, PORTFOLIO, STORIES, JOBS) in Mono 10-12px uppercase 0.16em tracking (`#d8eaff` inactive, `#ff4105` active with marker dot); outlined `#ff4105` CTA far right.
- hero: Full-viewport; full-bleed WebGL/Canvas rendering `#1f58f2` particle dots on `#0d0d0f` (hero only); 96px Monument 400 headline (neutral words `#d8eaff`, accent words `#1f58f2`), no subheadline; 24px bordered square scroll indicator with chevron ~50px above fold.
- features: 3 cards (`#0d0d0f`/`#2b2f33`, 1px `#d8eaff` 20% border, 16px radius, 32px gap), centered logos/icons, Mono labels above.
- how_it_works: 3 numbered steps, Monument headings, Mono labels.
- testimonials: Quote, author, role cards.
- pricing: 3 tiers, outlined cards, outlined `#ff4105` CTA on recommended tier.
- faq: Keyboard-accessible accordion (`aria-expanded`).
- cta: Headline + outlined `#ff4105` button.
- footer: Secondary links, `#232529` border region, `#000000` void black base.

## DO / DONT
- do: Step surfaces `#000000` -> `#0d0d0f` -> `#232529` -> `#2b2f33`; use 1px `#d8eaff` wireframe hairlines; use Monument 400 at 64-96px (never bold); limit `#1f58f2` to headline highlights, sparkle mark, and hero particle canvas; limit `#ff4105` to outlined action buttons and active nav state.
- dont: No shadows or gradients; no filled buttons; no `#1f58f2` in body text/borders/fills; no `#ff4105` in backgrounds/body text/decoration; no illustrations, 3D, or product screenshots; no "Atlantic.vc".
