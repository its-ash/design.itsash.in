# THEME: PCB Schematic Architecture
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: technical, electronic, structured, modern electronics PCB aesthetic; deep solder-mask green dark signature + matte FR-4 substrate ivory light mode
- brand: fictional PCB design platform (invent fitting name e.g. "TraceWorks"); credible technical English copy; no external images or inline SVGs

## TOKENS
- light: FR-4 substrate: `--bg-primary: #F4EFE3` (never `#ffffff`; near-white fallback `#fefefe`); `--bg-secondary: #EAE2CE`; `--text-primary: #123528`; `--text-secondary: #5C4F3A`; `--primary: #A85A1E` (darkened copper >=4.5:1); `--secondary: #8F4E1E` (text usage); `--accent-gold: #8A6508` (text usage; `#FFD700` decorative only); `--border-default: #B87333`; dark green `--text-success`/`--border-success`; deep red `--text-error`/`--border-error`; reduced-opacity inset shadow on light panels
- dark: signature solder-mask green (`localStorage` key `pcb-theme`): `--bg-primary: #0F3B2C`; `--bg-secondary: #165B45`; `--text-primary: #EAD0AC` (cream); `--text-secondary: #C0C0C0` (silver); `--primary: #D98C53` (copper accent); `--secondary: #B87333` (copper); `--accent-gold: #FFD700`; `--border-default: #B87333`; light green/red success/error tokens; extras `--trace-color`, `--pad-ring`, `--bg-inset`; panel depth `inset 0 0 20px rgba(0,0,0,0.5)`
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (sharp PCB corners); `--shadow-sm`, `--shadow-md`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; matte FR-4 2-5% opacity layered CSS gradients on `--bg-primary`; CSS-only copper traces, `radial-gradient` + copper ring solder pads, junction component nodes
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `prefers-reduced-motion` disables shimmer, trace pulses, transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'IBM Plex Mono', 'Courier New', monospace` (400, 500, 600, 700; Courier New fallback only)
- scale: technical monospace hierarchy; fluid 320px-1440px+ responsiveness
- icons: Google Material Symbols Outlined: `memory`, `cable`, `bolt`, `precision_manufacturing`, `verified`, `check_circle`, `error`, `expand_more`, `close`, `arrow_forward`, `star`, `dark_mode`, `light_mode`, `menu`, `check`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (copper `--primary` fill + dark text); `.btn--ghost` (transparent, 2px `--border-default`, `--text-primary`, copper trace underline pseudo-element on hover); `.btn--gold`; `.btn--danger` (`--border-error`/`--text-error`, distinct both themes); `.is-loading` CSS spinner
- card: `.card` styled as IC chip (`--bg-secondary`, `2px solid var(--border-default)`, inset shadow, sharp corners, edge chip-pin ticks via pseudo-elements, top-left pin-1 indicator dot, `:focus-within` brightens copper border); `.card--skeleton` (low-opacity copper sweep); `.card--empty`; BEM exclusively (`block__element--modifier`)
- other: `.modal` (centered overlay, `backdrop-filter` blur, `--z-modal`, triggered by pricing "Select Plan" -> button loading -> modal with plan summary + validated name/email `.input-group` -> `aria-live` success)

## SECTIONS
- header: sticky `memory` icon + wordmark, section anchors, `dark_mode`/`light_mode` toggle, primary CTA; mobile `menu` panel (`--z-dropdown`)
- hero: thematic badge, H1, subhead, `.btn--primary` + `.btn--ghost`, optional stats row, decorative CSS circuit motif (traces, pads, chip outline, `aria-hidden="true"`)
- features: 3 IC-chip `.card`s with solder-pad icons (`memory`, `cable`, `precision_manufacturing`), title, description
- how_it_works: 3 numbered solder-pad markers connected by copper traces (borders/`repeating-linear-gradient` dashed lines, horizontal desktop -> vertical mobile)
- testimonials: 3 module-style cards; solder-pad avatar with initials, quote, name, role, gold `star` icons
- pricing: 3 tiers; middle featured (`--accent-gold` border + "Most Popular" badge); `check` icon feature lists; "Select Plan" buttons trigger loading -> `.modal` signup flow
- faq: 5-6 Q&As; `<button aria-expanded>` + region pattern; animated open/close; rotating `expand_more`
- cta: full-width chip-style panel; headline, email `.input-group`, validation -> loading -> success + `aria-live` toast (`--z-toast`)
- footer: brand + tagline, link columns (Product, Resources, Company), Material Symbol social icons, secondary links (Privacy, Terms), copyright

## DO / DONT
- do: keep sharp corners (2-8px radii) and IC chip pin ticks/pin-1 dot on cards; keep FR-4 subtle 2-5% gradient texture without hurting contrast; apply `localStorage` theme at top of `script.js`
- dont: never use `#ffffff`; never use `#FFD700` as light-mode text; never mix BEM with other conventions; never put decorative circuit elements inside text content or use inline SVGs/images
