# THEME: Space Western
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: claude-artisan/retrofuturism (1950s-present); frontier sci-fi motifs (dusty horizons, saloons, wanted posters, stamped labels, practical lived-in spacecraft; Cowboy Bebop / Firefly mood); nocturnal space dark default with sun-bleached desert light mode
- brand: single invented frontier freight brand (e.g., "RED DUST FREIGHT CO."); Space Western flavor in labels, stamps, and names while body copy stays plain, scannable English; no lorem ipsum

## TOKENS
- dark: `:root` default ("Nocturnal Space"); `--bg-primary: #17151a` (nocturnal void); `--bg-secondary: #272129` (weathered panel); `--surface-raised: #44363a`; `--text-primary: #f5e5c8`; `--text-secondary: #c6ae91`; `--primary: #d56b3e` (frontier red); `--secondary: #74bcc1` (star-chart teal); `--dust: #b58b61`; `--border-default` derived from `--dust`; `--text-success`/`--border-success`: desaturated green (e.g., `#8fb573`); `--text-error`/`--border-error`: true red distinct from `--primary` (e.g., `#e5484d`)
- light: light class overrides ("Dusty Desert", start values tuned for AA); `--bg-primary: #efe6d4` (sun-bleached sand, never pure white; `#fefefe` max if near-white needed); `--bg-secondary: #e4d7bd`; `--surface-raised: #d9c9a9`; `--text-primary: #2a2119`; `--text-secondary: #6b5a44`; `--primary: #c05323` (`#d56b3e` allowed for large display fills); `--secondary: #1e6b72`; `--dust: #8a6544`; re-tuned success/error tokens, inset shadow highlight, and dust gradient alpha
- shape: `--radius-sm: 2px`; `--radius-md: 6px`; `--radius-lg: 12px`; `--radius-pill: 999px`; `--shadow-sm`; `--shadow-md: 0 1px 0 rgba(255,255,255,.18) inset, 0 8px 18px rgba(0,0,0,.3)`; signature `--shadow-stamp: 3px 3px 0` hard offset in `--text-primary`; `--space-1`..`--space-24`, `--spacing-gap: var(--space-4)`; `--z-dropdown`, `--z-modal`, `--z-toast`; `--dust-gradient: linear-gradient(160deg, rgba(181,139,97,.28), transparent 52%)`; `.wrap` max-width `880px`
- motion: `--ease-standard: cubic-bezier(.2,.75,.3,1)`; `--transition-fast: .15s var(--ease-standard)`; `--transition-normal: .3s var(--ease-standard)`; include `prefers-reduced-motion: reduce` kill-switch collapsing all animations/transitions to ~0ms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + preconnect; `--font-display: 'Saira Stencil One', Georgia, serif` (alt: `'Big Shoulders Stencil Display'`; uppercase, generous tracking); `--font-sans: 'Barlow', Arial, Helvetica, sans-serif`; `--font-mono: 'Courier Prime', 'Courier New', monospace` (stamps, coordinates, prices, attributions); keep Arial, Georgia, Courier New as stack fallbacks
- scale: `--text-xs: .75rem` through `--text-5xl: 4rem` (`clamp()` for `--text-2xl` and above); breakpoint `620px`
- icons: Google Material Symbols (Outlined); glyphs: `rocket_launch`, `explore`, `route`, `shield`, `handshake`, `receipt_long`, `pin_drop`, `star`, `check`, `close`, `expand_more`, `light_mode`, `dark_mode`, `arrow_forward`, `mail`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (frontier red + `--shadow-stamp`), `.btn--ghost`, `.btn--danger`/`.btn-danger` (distinct in both themes); `:focus-visible` `3px` `--secondary` outline with `3px` offset
- card: `--bg-secondary`, `1px solid var(--dust)` border, `--shadow-md`; focus-within `--secondary` border
- other: framework-free semantic CSS only (no Tailwind/frameworks), mapping to `.btn`, `.card`, `.input-group`, `.badge`, `.nav`, `.wrap`, `.grid` (`repeat(auto-fit, minmax(220px,1fr))` CSS Grid exception for Features & Pricing rows only; all else Flexbox), `.row`; pure CSS art (star fields, orbit dashes, dust haze, rivets, stamp frames via gradients/box-shadows/pseudo-elements, zero images/SVGs); CSS top comment `/* Space Western - design tokens (generated from style_catalog.json) */` + ref spec comment; `localStorage` key `space-western-theme`

## SECTIONS
- header: sticky with `backdrop-filter: blur()` over star field; stencil wordmark ("RED DUST FREIGHT CO."), anchor links, icon-only theme toggle (`light_mode`/`dark_mode`), compact `.btn` "Book Passage"; wraps/stacks at `<=620px`
- hero: fixed `pointer-events: none` CSS star field + `--dust-gradient` haze; dashed-border mono stamp badge ("TRANSMISSION // OUTER-RIM SUPPLY LINES"), single stencil `h1` ("Frontier freight, delivered before dawn."), 1-2 sentence muted subcopy, `.btn--primary` "Book a Cargo Run" (-> Pricing) + `.btn` "View the Star Charts" (-> Features), decorative mono coordinates line
- features: `.grid` auto-fit row of 3 `.card`s: Material icon in stamped chip, stencil `h3`, 2-3 sentence copy, mono stamp tag (armored cargo `shield`, star-chart routing `explore`, frontier support `handshake`)
- how_it_works: mono step stamps `01`/`02`/`03`, dashed CSS connector (horizontal desktop, vertical mobile), icon, stencil title, copy (manifest -> route plotted -> delivered)
- testimonials: 3 quote cards; body-font quote, mixed 4-star & 5-star Material `star` ratings, mono attribution ("- NAME · VESSEL/COMPANY"), CSS-only monogram avatar chip
- pricing: `.grid` 3 tiers (Drifter / Marshal / Syndicate); middle tier highlighted with `--primary` border, stamped "RECOMMENDED" badge, `--shadow-md`, `.btn--primary` (outer tiers `.btn`); mono/display price + flavor unit ("per cycle"); 4-6 `check` features per tier; CTAs scroll to Final CTA
- faq: 4-6 items; native `<details>`/`<summary>` preferred (or `button[aria-expanded]`), display font question, `expand_more` 180deg rotation, CSS `grid-template-rows: 0fr/1fr` open/close
- cta: full-bleed weathered band (dust border, panel shadow, `--dust-gradient`), stencil headline, short copy, email `.input-group` + `.btn--primary` "Join the Manifest"
- footer: brand + tagline, 2-3 link groups (Company, Routes, Legal; `href="#"` allowed only here), bottom mono stamp ("© 2071 RED DUST FREIGHT CO. | ALL ROUTES RESERVED") + "Back to top" link

## DO / DONT
- do: keep dark ("Nocturnal Space") as `:root` default and validate both dark and light ("Dusty Desert") modes for AA contrast; preserve `style_catalog.json` CSS header comment; use `.grid` only for Features/Pricing rows and Flexbox elsewhere
- dont: no Tailwind or external frameworks; no image assets or SVGs; no dropping Georgia/Arial/Courier New fallbacks; no horizontal scroll 320-1440px
