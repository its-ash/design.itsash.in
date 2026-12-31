# THEME: Bohemian (Boho)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Vibrant-muted, earthy, free-spirited, global 1960s-70s counterculture to modern boho; eclectic handmade feel; layered textile-like CSS weaves/kilims, hand-drawn wobbly borders, warm gradient overlays, macrame dividers, gentle texture parallax, terracotta-tinted shadows.
- brand: Fictional bohemian artisan marketplace offering handcrafted, globally sourced goods and curated "wanderlust boxes"; Caveat-styled wordmark; warm, wanderlust-flavored English copy; no lorem ipsum.

## TOKENS
- light: Default (`:root`): `--primary: #C67A4B` (terracotta); `--secondary: #1A6B6A` (deep teal); `--bg-primary: #FFF5E1` (warm cream, never `#ffffff`; `#fefefe` max if needed); `--bg-secondary: #F4E7CE` (soft sand); `--text-primary: #3A2A1A` (deep espresso; `#2A1A0E` on terracotta fills); `--text-secondary: #6E5A43` (muted umber); `--text-success: #6B7B3A` (olive); `--text-error: #CC5500` (burnt orange); `--border-default: #C67A4B`; `--border-success: #6B7B3A`; `--border-error: #CC5500`; accents: `--accent-sand: #D4B896`, `--accent-mauve: #B08B8B`, `--accent-indigo: #3F51B5`, `--accent-olive: #6B7B3A`, `--accent-burnt: #CC5500`; terracotta text restricted to >=24px bold or Caveat accents (use `#A85A32` for smaller accent text).
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (`:root:not(.light)`): `--bg-primary: #241A10` (deep espresso); `--bg-secondary: #312416` (roasted umber); `--text-primary: #FFF5E1`; `--text-secondary: #D4B896`; `--primary: #D68D5C`; `--secondary: #4FAAA6`; `--text-success: #A3B86B`; `--text-error: #F27B33`; `--border-default: #8A5E3B`; shadows `rgba(0,0,0,0.35-0.45)`; reduce textile thread opacity further.
- shape: `--radius-sm: 4px` (hand-drawn base with `2px solid var(--primary)`); `--radius-md: 8px`; `--radius-lg: 16px`; `.border--sketch` (`border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px`); `--shadow-sm: 0 2px 6px rgba(198, 122, 75, 0.12)`; `--shadow-md: 0 4px 12px rgba(198, 122, 75, 0.15)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1050`; `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `background-attachment: fixed` texture parallax on hero/CTA (fallback `scroll` on small viewports & reduced motion); gentle float on decorative shapes; `IntersectionObserver` `.is-visible` gated on `html.js`; `prefers-reduced-motion` disables parallax, reveals, shimmer, bounce/float, smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Libre Baskerville', Georgia, serif` (body `line-height: 1.7`); `--font-accent: 'Caveat', cursive` (eyebrows, step numbers, badges, pull-quote flourishes, wordmark; sized ~`1.2em` relative to context); Google Fonts `<link>` + `preconnect`.
- scale: fluid `clamp()` typography; breakpoints ~480/768/1024px.
- icons: Google Material Symbols (Rounded): `light_mode`, `dark_mode`, `menu`, `close`, `star`, `handyman`, `public`, `eco`, `explore`, `shopping_basket`, `local_shipping`, `check_circle`, `error`, `expand_more`, `favorite`, `arrow_upward`; exception: decorative `aria-hidden="true"` `currentColor` inline SVGs permitted *solely* for macrame-inspired section dividers.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (terracotta bg, `#2A1A0E` espresso text); `.btn--teal` (deep teal bg, cream text); `.btn--outline` (2px terracotta border, espresso text, sand-tint hover); `.btn--danger` (darkened burnt orange `#A94300` with cream text); `:focus-visible` `outline: 2px dashed var(--primary); outline-offset: 3px`.
- card: `2px solid var(--border-default)`, `--radius-sm`, `--bg-secondary`; focus-within teal border; `.card--featured` (deep teal bg + cream text in light; inverted cream/sand bg + espresso text in dark); `.card--skeleton` shimmer sweep; `.state-empty` centered with Material icon (`explore`).
- other: `.input-group` focus teal border + `0 0 0 3px rgba(26,107,106,0.25)`, `.is-valid` olive + `check_circle`, `.is-invalid` burnt orange + `error`; custom `.modal` (`--z-modal`, warm espresso backdrop + blur, `.border--sketch`, scale `0.95->1`, focus trap, `Esc`/overlay close) triggered by header CTA "Join the Collective" (name + email form exercising full state machine); `.toast` at `--z-toast`; clean custom CSS + BEM exclusively; `localStorage` key `boho-theme`.

## SECTIONS
- header: sticky translucent cream with backdrop blur, 2px terracotta bottom border, Caveat wordmark, dashed-underline anchors, theme toggle, "Join the Collective" modal CTA, mobile `menu` dropdown (`--z-dropdown`).
- hero: `min-height: 85vh`, layered CSS textile weave (`repeating-linear-gradient` + `radial-gradient`) + warm cream->sand->terracotta gradient + parallax; Caveat terracotta eyebrow ("handcrafted · wanderlust · community"); serif H1 with one Caveat terracotta accent word; ~60ch subcopy; primary + outline CTAs; trust line with `star`; optional low-opacity floating mauve/indigo/olive circles & diamonds; bottom macrame divider.
- features: 3 `.card`s, Material icons (`handyman`, `public`, `eco`) inside 56px `.border--sketch` circular badges, serif `h3`, copy, Caveat micro-label.
- how_it_works: 3 steps with CSS dashed connector line (desktop row) / left dashed rail (mobile column); Caveat `01`/`02`/`03` in `.border--sketch` circle, Material icon (`explore`, `shopping_basket`, `local_shipping`), serif `h3`, copy.
- testimonials: 3 quote cards, 5 `star` icons (`aria-label`), oversized Caveat quote mark, italic serif quote, CSS gradient initials circle avatar (espresso initials), name + location, subtle `nth-child` rotation (`+-0.75deg`), `.card--skeleton` support.
- pricing: 3 tiers with Caveat names (e.g., Wanderer / Bohemian / Nomad); middle `.card--featured` (teal bg, cream text, "Most Loved" cream badge with teal Caveat text, desktop scale + `--shadow-md`), serif price + period, 4-5 `check_circle` features (olive on cream, cream/sand on teal), per-tier CTA, footnote ("Cancel anytime.").
- faq: 5-6 items (shipping, materials/sourcing, box contents, returns, cancellation); `h3 > button.faq__trigger` (min-height 52px, rotating `expand_more`) + `.faq__panel` animated via `grid-template-rows: 0fr -> 1fr`, one-open-at-a-time.
- cta: full-width warm gradient (terracotta -> burnt orange) + textile overlay + parallax; cream serif headline with Caveat accent; `.input-group` inside cream `.border--sketch` panel (inverted in dark mode); submit -> loading -> "You're in!" + check icon -> auto-reset.
- footer: top macrame divider; `--bg-secondary`, 2px terracotta top border; flex columns: brand (Caveat wordmark, one-liner, Caveat text social links) + Explore / Company / Support columns with dashed terracotta hover underlines; copyright + "Handmade with" `favorite` icon + `arrow_upward` back-to-top button.

## DO / DONT
- do: restrict terracotta text on cream to >=24px bold or Caveat accents (`#A85A32` for smaller accent text); use `#2A1A0E` on terracotta buttons; invert `.card--featured` and CTA form panel in dark mode; keep inline SVGs strictly to `aria-hidden` `currentColor` macrame dividers.
- dont: use external images, brand SVGs, or `#ffffff`; let textile textures reduce text contrast; omit `.card--skeleton`, `.state-empty`, or the header modal.
