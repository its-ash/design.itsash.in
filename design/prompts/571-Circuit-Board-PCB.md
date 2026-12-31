# THEME: Circuit Board / PCB
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical, electronic, structured, precise; flat schematic illustration, network-based layout, copper traces, solder pads, IC chips, FR-4 substrate texture
- brand: Invented coherent rapid PCB prototyping / electronics design platform; English-only technical copy; PCB silkscreen copyright (e.g., `(c) 2025 [PRODUCT] - ASSEMBLED WITH FR-4`)

## TOKENS
- light: "FR-4 Datasheet" (`:root`); `--bg-primary: #EAD0AC` (Cream Label; never `#ffffff`, `#fefefe` only if near-white required); `--bg-secondary: #F2E3C8`; `--text-primary: #0F3B2C` (PCB Green); `--text-secondary: #2D5C4E` (Dark Green); `--primary: #0F3B2C` (green button fill + cream text); `--secondary: #C17817` (Gold Pin accents); `--border-default: rgba(193, 120, 23, 0.45)` (copper trace); `--text-success: #1B6E4A`; `--text-error: #A93B26`; `--border-success` / `--border-error` derived from same hues
- dark: "Solder Side" (flagship; `@media (prefers-color-scheme: dark)` & `.dark` on `<html>`); `--bg-primary: #0F3B2C` (PCB Green); `--bg-secondary: #2D5C4E` (Dark Green IC/card bodies); `--text-primary: #EAD0AC` (Cream Label); `--text-secondary: #C9B48E` (muted copper-cream); `--primary: #D98C53` (Copper Trace fill + `#0F3B2C` text); `--secondary: #B8BCC0` (solder silver); `--border-default: rgba(217, 140, 83, 0.4)`; `--text-success: #7BC496`; `--text-error: #E5735F`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sharp PCB corners); `--shadow-sm`, `--shadow-md` (technical flat-offset shadows); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; repeating CSS gradient grid/dot-matrix FR-4 substrate texture (no image files)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` animates SVG `stroke-dasharray`/`stroke-dashoffset` traces on scroll; CSS keyframe signal pulse on hero & step traces; solder pads glow on hover; `prefers-reduced-motion` disables trace-drawing, signal-pulse, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (headings, `--font-heading`), `Inter` (body, `--font-base`), `IBM Plex Mono` (eyebrows, component designators, technical annotations, fine print, `--font-mono`)
- scale: Fluid sizing; mono uppercase designators (`U1`, `FEAT-01`, `REV 2.4`) and silkscreen annotations
- icons: Google Material Symbols Outlined (`light_mode`, `dark_mode`, `progress_activity`, `check_circle`, `error`, `format_quote`, `check`, chevron); inline SVG `<path>`/`<circle>` allowed ONLY for non-interactive decorative copper traces, solder-pad nodes, and schematic connectors

## COMPONENT OVERRIDES
- btn: `.btn--primary` solid fill + paired text (`#0F3B2C`/cream in light, `#D98C53`/`#0F3B2C` in dark), dark-mode copper glow / light-mode deepen on hover; `.btn--secondary` copper-trace outline; `.btn--danger`; loading uses rotating `progress_activity` Material icon
- card: IC chip bodies (`.chip`) with notch dot and edge connector pin marks via CSS pseudo-elements only (zero extra HTML), 1px `--border-default`, mono designator (`U1`, `FEAT-01`); hover brightens borders/pins + copper glow + `translateY(-2px)`
- other: `.trace` class; silkscreen-labeled `.input-group` with mono labels; circular solder-pad nodes at trace junctions

## SECTIONS
- header: Sticky flex; text logo + Material Symbol or CSS solder pad, nav links, theme toggle (`light_mode`/`dark_mode`), CTA, mobile hamburger (`aria-expanded`) or wrapping keyboard nav
- hero: Full-viewport; animated copper trace network with signal pulse on load; mono eyebrow (`// SYSTEM ONLINE - REV 2.4`), `Space Grotesk` H1, subheadline, 2 CTAs (primary + secondary), mono trust strip (`TRUSTED BY 4,000+ HARDWARE TEAMS`)
- features: 3 IC-chip cards (`U1`, `U2`, `U3`) with Material Symbol, title, description; decorative traces connecting cards to central node; hover component-highlight
- how_it_works: 3 numbered solder-pad nodes (`01`/`02`/`03`) joined by one animated trace with traveling signal pulse (`01` -> `03` data flow); vertical mobile, horizontal desktop
- testimonials: 3 quote cards styled as silkscreen labels / test-point components; `format_quote` icon, mono attribution (name, role, company)
- pricing: 3 chip-styled tier cards; middle tier highlighted as gold-plated "Gold Pin" recommended tier (gold border, mono `MOST POPULAR` badge); `check` Material Symbols; full button states per tier
- faq: 5-6 Q&A accordion items (`<button aria-expanded>` + panels or `<details>/<summary>`), rotating chevron
- cta: Converging copper traces into central solder pad; headline, email `.input-group`, primary CTA, `aria-live` feedback
- footer: Multi-column flex (Product, Company, Resources, Legal), mono fine print, Material Symbol social links, PCB silkscreen copyright

## DO / DONT
- do: Build IC chip notches/pins with CSS pseudo-elements only; clip decorative traces with `overflow: hidden` / `overflow-x: clip`
- dont: Use `#ffffff`, raster texture images, inline SVGs for icons, or hardcoded hexes inside utility classes
