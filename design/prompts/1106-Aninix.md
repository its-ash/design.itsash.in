# THEME: Aninix-Style Minimal Indigo Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat monochrome editorial gallery punctuated strictly by indigo switch (#374fd5) CTA fills, logo mark, and attribution chips; alternating light and midnight showcase cards
- brand: invent fictional brand name, product, logo, English copy; never use "Aninix", its logo, trademarks, or product names

## TOKENS
- light: `--color-indigo-switch`: #374fd5 (ONLY CTA fills, logo mark, attribution chips; never large-section bg); `--color-pure-white`: #ffffff (dominant canvas; use #fefefe for secondary near-white); `--color-soft-mist`: #f0f0f0; `--color-carbon-black`: #000000 (headings >= 24px only); `--color-ink-black`: #171717; `--color-shadow-gray`: #333333; `--color-steel`: #89909a; `--color-midnight`: #0b1118 (dark showcase card); `--color-fog`: #ced3d9; semantic `--text-primary`/`--text-secondary`/`--text-success`/`--text-error`/`--bg-primary`/`--bg-secondary`/`--border-default`/`--border-error`/`--border-success` with contrast pairing
- dark: define dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` preserving light/dark contrast pairing
- shape: max-width 1200px centered; nav outer horizontal padding 80px; section gaps 80px (40px heading-to-content gap); card padding 24px (showcase 40px+); element gap 10px; spacing scale `--spacing-4/8/10/12/13/16/20/24/28/40/48/80/120` px; `--radius-sm`: 4px, `--radius-md`: 8px, `--radius-lg`: 16px, `--radius-xl`: 24px; `--shadow-sm`: `rgba(104,116,123,0.15) 0px 2px 7px 0px, rgba(104,116,123,0.3) 0px 5px 15px 0px` (ONLY on primary CTA button)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base`: Inter (400, 500, 700, system-ui substitute); `--font-display`: Inter 700/800 (Euclid Circular A substitute); Source Serif Pro (Mackinac editorial accent, pull-quotes only); max 2 type families on a single screen
- scale: `--text-caption`: 12px; `--text-body-sm`: 14px; `--text-body`: 16px; `--text-body-lg`: 18px; `--text-subheading`: 20px; `--text-heading`: 32px (-0.32px tracking); `--text-heading-lg`: 48px (-0.48px tracking); `--text-display`: 72px (w700-800, -0.72px tracking)
- icons: Google Material Symbols/Icons only; restricted to logo, CTA prefixes, nav (never inside body text or cards); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn-primary`: #374fd5 fill, white text, 8px radius, 13px 24px padding, 16px body weight, dual-layer `--shadow-sm` (sole shadow in system), optional small icon prefix; `.btn-ghost`: transparent fill, 1px #89909a border, 8px radius, 10px 24px padding, #333333 text 16px w500, no shadow
- card: `.card-light`: #f0f0f0 or #ffffff surface, 16px radius, 40px+ padding, no border/shadow, centered product visual, bottom-left chip; `.card-dark`: #0b1118 surface, 16px radius, 40px+ padding, no shadow, white/light-gray content, bottom-left chip
- other: attribution chip: #374fd5 fill, white 12px caption text, 4px radius, 4px 8px padding, bottom-left on showcase cards

## SECTIONS
- header: transparent white full-width navbar, 80px horizontal padding, no fill/border/sticky shadow; left: indigo #374fd5 rounded square (~20px) with white play triangle + wordmark; center: 16px body links #333333; right: ghost "Install plugin" + ghost "Log in" + theme toggle
- hero: centered stack on white; display 72px w700-800 -0.72px tracking #000000 -> subhead 20px w400 #333333 (40-48px vertical gap) -> primary CTA -> unadorned centered 14px #333333 social proof line -> two-card gallery row (one `.card-light`, one `.card-dark`)
- features: 3 alternating light/dark cards; 48px w700 -0.48px tracking #000000 section heading (40px gap below), description, Material icon
- how_it_works: 3 steps with numbered indicators, title, description
- testimonials: editorial pull-quote using Source Serif Pro (Mackinac accent) + attribution
- pricing: 3 tiers with feature lists and CTA buttons
- faq: accordion questions with expand/collapse
- cta: centered headline + primary button
- footer: secondary links, logo, copyright

## DO / DONT
- do: alternate #f0f0f0/#ffffff and #0b1118 showcase cards for rhythm; keep cards and nav flat; if editing existing markup, never add new DOM nodes or modal/validation JS
- dont: use #000000 for body text below 24px (use #171717 or #333333); add gradients anywhere; apply shadows outside `.btn-primary`; use #374fd5 as large-section bg or on text > 1 word; put icons in body text or cards; exceed 2 type families per screen; reference Aninix
