# THEME: Voicenotes
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm parchment editorial canvas, near-monochrome palette, single green trust accent, compact density
- brand: fictional note-taking product; invent brand, product name, tagline, English copy; forbid "Voicenotes", real logo, trademarks, or product names

## TOKENS
- light: `--color-parchment:#faf9f5` (canvas, never `#ffffff`; `#fefefe` only where near-white needed); `--color-paper-white:#ffffff` (cards); `--color-soft-sky:#eaf2f8` (accent panels sparingly); `--color-hairline:#e5e7eb`; `--color-bone:#cbcac7` (borders); `--color-ash:#717171`; `--color-pebble:#848381`; `--color-slate-dark:#646462` (secondary text); `--color-charcoal:#222222` (headlines); `--color-ink:#0d0d0d` (primary actions; Ink Overlay dark surface pairs with light text); `--color-jet:#000000` (body); `--color-confirm-green:#34c759` (status/trust dots only)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class with contrast pairing (light text on Ink Overlay / dark surfaces)
- shape: `--radius-pill:9999px` (buttons/tags); `--radius-card:12-16px` (cards); `--radius-image:16px` (images); inputs 12px; links 6px; `--shadow-float:0px 0px 10px rgba(0,0,0,0.15)` (floating elements only); base 4px; max-w 1200px; section gap 80px; card pad 20px; element gap 16px; `--spacing-*`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Instrument Serif'`; `--font-ui:'Inter'` (Google Fonts only)
- scale: Instrument Serif 400 at 60-80px (`-0.02em` tracking); Inter 400/500/600/700; caption 10px, body 16px, subheading 18px, heading-sm 20px, heading 60px, display 80px
- icons: Google Material Symbols (no inline SVGs/local files); emoji allowed in tab nav

## COMPONENT OVERRIDES
- btn: 9999px pill radius; single `--color-ink` (`#0d0d0d`) primary fill per view; ghost + primary pills in top nav
- card: `#ffffff` fill, `1px` `--color-bone` (`#cbcac7`) border, 12-16px radius, 20px padding; no elevation shadows
- other: Tab Nav (emoji + Inter, active underline); Note Card grid (3-4 cols: timestamp, title, summary, duration badge); Integration Logo Cluster (grayscale, 32px gap); Search Overlay (pill, `--shadow-float`, blue send button); Status Indicator Dots (`#34c759`)

## SECTIONS
- header: thin top nav; logo left, centered emoji tab nav, ghost + primary pills right
- hero: centered text stack; Instrument Serif 60-80px headline, 3-line subtext, pill CTA, trust badges (`#34c759` green compliance dot, amber star rating), full-bleed product screenshot in meeting-interface context against colorful paint-splash texture (contained outside UI frame)
- features: 3-col grid of 3 white cards (bone border, 12-16px radius, 20px pad) with screenshot, title, description
- how_it_works: 3 numbered steps with icon, title, description
- testimonials: 3-col / 3 quote cards with avatar, name, role
- pricing: 3 tiers (name, price, feature list, CTA); highlight recommended tier
- faq: keyboard-accessible expand/collapse accordion
- cta: centered serif headline + pill button on `#faf9f5` parchment
- footer: logo, secondary links, copyright
- extra: Tab Nav, Note Card grid (3-4 cols), Integration Logo Cluster (grayscale, 32px gap), Search Overlay, Status Indicator Dots

## DO / DONT
- do: `#faf9f5` parchment canvas; Instrument Serif 60-80px `-0.02em` headlines; Inter weight by emphasis; 9999px pills; 12-16px cards; chromatic color only for status/trust dots; `#eaf2f8` soft sky sparingly; max-1200px single-column centered container
- dont: no brand accent beyond `#34c759`; no drop shadows for elevation (use borders + surface contrast); no body text <14px Inter 400 or any text <10px; no serif <20px; no centered body paragraphs >2 lines; no Ink `#0d0d0d` fill except single primary action per view; no mixing pill + card radius in one component family; no lifestyle/stock photography
