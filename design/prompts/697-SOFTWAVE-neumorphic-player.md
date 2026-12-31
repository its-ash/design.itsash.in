# THEME: SOFTWAVE
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism, 2020s Digital; soft raised surfaces, recessed wells, animated coral gradients, tactile warm cream/sand palette; Light default experience, Dark mandatory
- brand: SOFTWAVE, a neumorphic music player app; realistic English music-player marketing copy; Tailwind allowed for layout utilities only, visual rules in custom BEM classes (`.neu-raised`, `.neu-inset`, `.btn`, `.card`, `.player-control`, `.faq-item`, `.input-group`)

## TOKENS
- light: `--bg-primary:#fdfbf7` (never `#ffffff`; `#fefefe` max if near-white needed); `--bg-secondary:#E6E1D8` (raised surface); recessed wells `#c9c2b5`; `--primary:#E9897E` (coral accent for CTAs, gradients, equalizer bars, active states; darken gradient stops toward `#d16a5e` for white text AA); `--secondary:#5a5348`; `--text-primary:#5a5348`; `--text-secondary:#8a8172`; `--neu-light`/`--neu-dark` composing `--shadow-raised` (light top-left, dark bottom-right) and `--shadow-inset` (inverted); `--gradient-accent`
- dark: Deep warm surfaces `#2b2823` / `#211e19` (never pure black); light text `#f2eee6`; coral brightened to pass AA; inverted neumorphic shadows (lighter glow bottom-right)
- shape: `--radius-sm/md/lg` (large radii e.g. 12/20/32px); `--shadow-sm/md`; `--spacing-gap`; `--border-default`, `--border-error`, `--border-success`, `--text-success`, `--text-error`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; keyframes: 4-5 bar CSS equalizer, progress fill, slow album-art gradient drift, `.skeleton` shimmer, gradient blobs, floating art, scroll reveals; disable non-essential motion under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-heading`: Sora or Outfit (rounded 2020s face); `--font-base`: Inter; Google Fonts `<link>`
- scale: fluid type/spacing down to 320px; gradient headline text only if passing AA, else solid `--text-primary`
- icons: Google Material Symbols Rounded (`font-variation-settings`), `aria-hidden="true"` when decorative; sun/moon theme icons; zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: >=44x44px; `.btn--primary` uses `--gradient-accent` (darkened toward `#d16a5e` for white text AA); hover brightness/shadow lift; focus distinct coral outline ring (soft shadows never replace focus rings); active `scale(0.97)` + pressed inset shadow; `.btn-danger` distinct in both themes
- card: `.neu-raised`, `--bg-secondary`, large radius, flex column; hover `translateY(-2px)` + elevation shift; `focus-within` coral ring; `.skeleton` shimmer; `.empty-state` (Material icon + guidance)
- other: Composable `.neu-raised`/`.neu-inset`; Flexbox layout (`align-items:center` default) + `.container` shell; omit modal unless a CTA flow genuinely needs one (e.g. plan selection, neumorphic panel, focus trap)

## SECTIONS
- header: Slim sticky neumorphic bar: logo, anchor nav (Features, How It Works, Pricing, FAQ) with `scroll-margin`, neumorphic sun/moon toggle, CTA; mobile hamburger dropdown at `--z-dropdown`
- hero: Flex split: headline, subhead, 2 CTAs + interactive `.neu-raised` player mock: slow-drifting gradient album art, track meta, inset progress track with gradient fill, prev/play/next Material controls (larger accent-filled neumorphic play btn); play/pause toggles icon + animates 4-5 bar CSS equalizer + visual progress (no external audio/media); pointer/keyboard track seek + inset volume slider
- features: 3 raised cards: Material icon inside recessed inset well, title, copy
- how_it_works: 3 numbered step cards (row to column on mobile), step numbers in inset neumorphic circles, gradient connectors hidden/restyled on mobile, scroll-reveal transforms
- testimonials: Quote cards with gradient avatar circle (initials or Material `person` icon), name, role
- pricing: 3 tiers; middle tier elevated (scale, coral "Most Popular" badge, accent gradient edge); plan name, price, `check`-icon features, CTA; optional accessible monthly/yearly switch (`aria-checked`, `aria-live` savings)
- faq: `<details>/<summary>` or `<button aria-expanded aria-controls>`, CSS height/opacity transition, rotating chevron, open state uses inset neumorphic treatment; optional search filter with `.empty-state` + `aria-live`
- cta: Full-width gradient-tinted neumorphic panel with keyframed gradient blobs behind content, headline, copy, `.input-group` email capture (inline confirmation + button success state), primary CTA
- footer: Multi-column flex (stacked mobile): brand + tagline, 4 link groups (Product, Company, Support, Legal), Material icon social links (`aria-label`), copyright

## DO / DONT
- do: Compose `.neu-raised`/`.neu-inset` across components; keep visible input borders and coral focus rings alongside soft shadows; pair state color with icon + text
- dont: Use `#ffffff` or pure black; place small coral text on sand bg; load external audio/media; use raw SVGs, lorem ipsum, or mixed naming conventions
