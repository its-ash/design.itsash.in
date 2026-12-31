# THEME: Control
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial Swiss grid meets creative tool; stark `#ffffff` canvas, hard 1-2px `#000000` borders, flat zero-shadow surfaces, brutalist contrast between massive display serif and tiny uppercase mono labels, vivid green/orange/yellow accents
- brand: invent fictional brand name, product, English copy; forbid "Control", its logo, trademarks, or product names

## TOKENS
- light: `--color-obsidian: #000000` (text, structural borders); `--color-paper: #ffffff` (page canvas, inverted dark-surface text; `#fefefe` for generic near-white tokens only); `--color-gridline: #d2d2d2` (subtle dividers, 16px internal canvas grid); `--color-slate: #3d3d3d` (secondary text); `--color-smoke: #c6c6c0` (mid borders, inactive strokes); `--color-fog: #babab9` (hairlines); `--color-ash: #acaca6` (faint outlines, placeholder chrome); `--color-graphite: #606060` (deemphasized body, metadata); `--color-stone: #828282` (tertiary captions, disabled); `--color-concrete: #7a7a7a` (disabled btn surfaces); `--color-bone: #f5f5f4` (card surfaces, elevated panels); `--color-voltage-green: #01ea40` (primary action btns, active states, live feedback, canvas toolbar icons); `--color-ember-orange: #ff5c02` (filled action btns, selected nav, conversion moments); `--color-highlighter-yellow: #ffdb4d` (decorative borders, selection marks, editorial accents, never as fill)
- dark: define `.dark` and `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairing
- shape: base unit `8px`; `--spacing-15: 15px`; max-width `1200px`; section gap `80-120px`; card padding `15-24px` (`24px` standard); element gap `15px`; radii: full `273px`, pills `80px`, buttons `40px`, cards `8px` (no mid-range 16px/24px); `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md` (unused: zero shadows, depth via 1-2px `#000000` borders only)
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-melange` (Google substitute: `'Playfair Display'` or `'Fraunces'`, weight 500; substitutes GT Sectra Display/Canela/Editorial New); `--font-favorit-mono` (Google substitute: `'JetBrains Mono'` or `'Space Mono'`, weight 400; substitutes Favorit Mono/IBM Plex Mono); `--font-arial` (`system-ui, -apple-system, sans-serif` fallback body)
- scale: `--text-body: 16px` (lh 1.52, ls -0.37px); `--text-subheading: 25px` (lh 1.2, ls -0.58px); `--text-heading: 36px` (lh 1.07, ls -1.84px); `--text-heading-lg: 71px` (lh 1.06, ls -3.55px); `--text-display: 146px` (lh 1.01, ls -8.47px); UI labels/captions Favorit Mono 9-10px uppercase ls -0.03em
- icons: Google Material Symbols/Icons; monoline mono thin stroke, single-weight, no color fills; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Green Action Button (`#01ea40` fill, 0px border, `40px` pill radius, Favorit Mono 10px uppercase, `#000000` text, ls -0.03em, padding ~12px 20px; `#ff5c02` Ember Orange variant for highlighted pricing/conversion); Ghost Nav Link (transparent, no border, `#000000` text, Arial 16px, generous horizontal padding, underline on hover only); Status Pills (`80px` radius) for "Popular" markers
- card: Outline Card (`8px` radius, 1-2px `#000000` border, `#ffffff` or `#f5f5f4` fill, no shadow, padding 15-24px)
- other: Grid Canvas Frame (`8px` radius, 1px `#000000` border, `#ffffff` fill, internal `#d2d2d2` grid lines at 16px intervals, optional bottom toolbar with `#01ea40` mono icons and `#ffdb4d` marks); communicate UI/form states via typography and borders rather than color-coded green/red semantic states (`.btn-danger` distinct; `#01ea40` is brand accent, not semantic success)

## SECTIONS
- header: 100% width, `80px` height, `#ffffff` bg, 1px solid `#000000` bottom border; left logo wordmark Melange 500 25px (40px left padding); center links (Tutorials, Pricing, Login) Arial 16px `#000000`; right social links (Insta, X, Discord) Arial 16px (40px right padding) + theme toggle
- hero: left-anchored stack: 9-10px uppercase mono caption (-0.03em), 71-146px 2-line Melange headline, mono body (max-width 480-560px), full-width Grid Canvas Frame preview below the fold
- features: single-column magazine stack (not multi-column grid) of 3 Outline Cards (`8px` radius, 2px `#000000` border, `#f5f5f4` fill, `24px` padding), 16:9 image area with same border/radius and visible grid texture, 9px uppercase mono caption (-0.03em) below
- how_it_works: 3 left-anchored steps (mono caption, headline, short body), 80-120px vertical spacing
- testimonials: 2-3 left-aligned bordered quote cards with mono caption attribution
- pricing: 3 Outline Cards; one tier highlighted with `#01ea40` or `#ff5c02` filled button and Status Pill "Popular" marker
- faq: `<details>`/`<summary>` accordion items with `#000000` borders, mono labels, CSS transitions
- cta: massive Melange headline + Green Action Button (`#01ea40`)
- footer: 1px `#000000` top border, 40px insets, secondary links in Arial 16px, Social Link Mono Tags (Insta, X, Discord)

## DO / DONT
- do: set primary headlines in Melange 71-146px (never below 36px, never Melange below 25px); set all UI labels in Favorit Mono 9-10px uppercase -0.03em; limit `#01ea40` to one primary action per screen; use 8px card radius and 40px button radius; define surfaces via 1-2px `#000000` borders; keep 80-120px section gaps; pair product screenshots with visible grid texture; strictly left-align copy
- dont: use more than two vivid colors per screen; use `#ffdb4d` yellow as a fill; use drop shadows, glows, blur, gradient fills, or mid-range radii (16px/24px); use Arial for hero text; center-align body paragraphs; use lifestyle photos or abstract illustrations; rely on green=success/red=error semantic colors instead of typography and borders
