# THEME: ENIGMA - rotors & lamps
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Industrial & Mechanical, 2020s Digital Neumorphism (soft-UI) with subtle gradients; precise, engineering-grade encryption product ("Encryption, engineered like a machine.").
- brand: fictional "ENIGMA" cipher-inspired encryption product; English mechanical copy; pure HTML/CSS hero Enigma panel & initial-letter avatars (no external images); Tailwind CSS CDN or `@layer`/`@apply` mapping to CSS vars; strict BEM; CSS Grid macro layouts (`repeat(auto-fit, minmax(280px, 1fr))` cards, 2-col hero, lampboard, footer) + Flexbox components.

## TOKENS
- light: default theme on first visit; `--bg-primary: #e8dcc8` (warm parchment, never `#ffffff`; `#fefefe` only if unavoidable), `--bg-secondary: #efe4d2`, inset/pressed `#ddd0b8`, `--text-primary: #1c1610`, `--text-secondary: #5a4530`, `--primary: #423322`, `--secondary: #5a4530`, `--accent-deep: #382a1a`, `--primary-glaze: #42332200` (transparent 8-digit hex for hover tints/overlays only), `--lamp-glow` (warm amber glow from secondary family for lit lamps), `--shadow-light: rgba(254,254,254,0.65)`, `--shadow-dark`, `--neu-shadow-out: 8px 8px 16px var(--shadow-dark), -8px -8px 16px var(--shadow-light)`, `--neu-shadow-in` (inverted); warm-harmonized AA `--text-success` / `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #120e0a`, `--bg-secondary: #1c1610`, text `#e8dcc8`, muted `#b3a184`, recalculated shadows (near-black `--shadow-dark`, `--shadow-light: rgba(254,254,254,0.04)`).
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; subtle gradients only (Hero radial wash, rotor dial conic sheen, Final CTA gentle gradient); breakpoints ~1024/768/480px.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; rotor stepping `transform` transition; slow staggered lamp flicker; IntersectionObserver section reveal (translate + fade); disable flicker, rotor spin, and reveal under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (or `Archivo`) as `--font-base` (headings/body) + `IBM Plex Mono` as `--font-mono` (rotor letters, eyebrows, stats, prices, step numbers).
- scale: fluid sizing across 1024/768/480px breakpoints; mono stats and labels.
- icons: Google Material Symbols only (sun/moon toggle, `check`, chevron, social icons); no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (distinct in both themes); raised neumorphic default; active inverts to `--neu-shadow-in` + `scale(0.97)` (machine key press); distinct `:focus-visible` ring (never shadow alone).
- card: raised `--bg-secondary` + subtle `--border-default` (never rely on shadow alone to delineate cards); hover `translateY(-2px)` or elevation shift; `:focus-within` border highlight; shimmer skeleton + empty state.
- other: inset neumorphic `.input` well inside `.input-group`; conditional "Watch the Machine" modal only if needed (omit speculatively); `aria-live` for form feedback, pricing switch, and rotor settings.

## SECTIONS
- header: sticky neumorphic bar; Material icon + "ENIGMA" wordmark, anchor links, sun/moon theme toggle, CTA; `<768px` accessible hamburger.
- hero: 2-col CSS Grid; left: mono eyebrow, H1, subcopy, `.btn--primary` ("Start Encrypting") + `.btn--secondary` ("See How It Works"), mono stat row; right: pure-CSS **Enigma panel** enclosure with (a) 3 rotor dial `<button>`s in circular inset wells (conic-gradient sheen, mono letter window; click or ArrowUp/ArrowDown steps letter, updating `aria-label` e.g. `"Rotor I, current setting B"`) and (b) 26-lamp A-Z CSS Grid lampboard in `--font-mono`, subset lit with `--lamp-glow` + slow staggered flicker.
- features: 3 cards (`auto-fit, minmax(280px, 1fr)`), Material icon inside inset neumorphic circle, mechanical copy (rotor key derivation, lamp-verified delivery, plugboard access control).
- how_it_works: steps `01 / 02 / 03` in `--font-mono`, connected by track line (horizontal desktop, vertical mobile), icon + copy.
- testimonials: 3 neumorphic cards; avatars = initial letters in inset circles (no images), quote, name, role, small "verified" lit-lamp indicator.
- pricing: 3 tiers; middle elevated with inset "MOST DEPLOYED" badge; Monthly/Annual neumorphic segmented toggle (`aria-pressed`, `--font-mono` prices update with `aria-live="polite"`); `check` Material icons.
- faq: 5-6 `<button aria-expanded aria-controls>` accordion items, rotating Material chevron, CSS `grid-template-rows` or `max-height` transition.
- cta: gradient-sheened neumorphic banner + headline + email capture form (loading -> success/error `aria-live`).
- footer: CSS Grid columns (Product, Company, Resources), brand tagline, Material social icons, copyright.

## DO / DONT
- do: default to Light mode on first visit while supporting full Dark mode; use `--primary` (`#423322`) for solid fills and `--primary-glaze` (`#42332200`) only for transparent overlays; support click and ArrowUp/ArrowDown on rotor buttons.
- dont: use `#ffffff` or loud rainbow gradients; rely on shadow alone for focus rings or interactive card borders; add speculative modals; use external images for avatars or hero panel.
