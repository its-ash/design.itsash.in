# THEME: VSCO Girl
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2019 summer teen aesthetic; faded warm film-filter photos, scrunchies, Hydro Flasks, seashells, beige/teal beachy palette, casual, sunny, laid-back, generous whitespace, pill-shaped surfaces, soft shadows
- brand: fictional summer essentials kit brand (metal straws, Hydro Flask, scrunchies, puka shells); English copy in sunny 2019 VSCO voice ("golden hour", "save the turtles", sparing/tasteful "sksksk"); no lorem ipsum

## TOKENS
- light: `--bg-primary: #f3ece1`; `--bg-secondary: #fbf7f0`; `--surface-strong: #ece2d0`; `--shell: #f0d9c0`; `--primary: #6fa8a3`; `--primary-strong: #4d807b` (for >=4.5:1 white-text filled buttons, or pair `--text-primary` on light teal); `--secondary: #e8a598`; `--text-primary: #4a4038`; `--text-secondary: #8a7c68`; `--text-success: #4d8f88`; `--text-error: #c96a5e`; `--border-default: #d8c9ae`; `--border-success: #4d8f88`; `--border-error: #c96a5e`; `--faded-wash: linear-gradient(135deg, rgba(255,255,255,0.5), rgba(232,165,152,0.15))`; near-white `#fefefe` (never `#ffffff`)
- dark: warm cocoa-teal (never pure black/cold gray), via `@media (prefers-color-scheme: dark)` + `.dark` class + `localStorage` (`theme`); `--bg-primary: #211d17`; `--bg-secondary: #2b261e`; `--surface-strong: #373026`; `--shell: #3e352a`; `--text-primary: #f3ece1`; `--text-secondary: #b5a68f`; `--primary: #8fc0bb`; `--primary-strong: #8fc0bb` (dark filled buttons pair with `#1b2624` text); `--secondary: #f0b3a6`; `--text-success: #7fc4bc`; `--text-error: #e89488`; `--border-default: #4a4038`; `--border-success: #7fc4bc`; `--border-error: #e89488`; `--faded-wash: linear-gradient(135deg, rgba(255,255,255,0.06), rgba(232,165,152,0.10))`; dark shadows `rgba(0,0,0,0.4-0.6)`
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(74,64,56,0.08)`; `--shadow-md: 0 6px 18px rgba(74,64,56,0.12)`; `--shadow-lg: 0 12px 32px rgba(74,64,56,0.15)`; `--spacing-gap: 1rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; `--scrunchie-underline: 3px dashed var(--secondary)`; `--film-grain-opacity: 0.05`
- motion: `--ease-standard: cubic-bezier(0.3, 0, 0.2, 1)`; `--transition-fast: 0.15s var(--ease-standard)`; `--transition-normal: 0.25s var(--ease-standard)`; `prefers-reduced-motion` disables transforms, transitions, shimmer, spinner, accordion motion

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base: 'Poppins', 'Segoe UI', sans-serif` (400/500/600/700); `--font-display: 'Caveat', 'Poppins', cursive` (500/600/700) for hero headline, section titles, logo wordmark
- scale: fluid `clamp()` scaling
- icons: Google Material Symbols (`wb_sunny`, `beach_access`, `water_drop`, `eco`, `favorite`, `star`, `check_circle`, `expand_more`, `light_mode`, `dark_mode`, `error`); no emoji as icons, no inline SVGs

## COMPONENT OVERRIDES
- btn: pill radius, `--faded-wash` overlay; `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger`; hover `translateY(-1px)` + `--shadow-md`; focus-visible `outline: 2px solid var(--primary); outline-offset: 2px`; `.btn--loading` CSS border spinner or animated Material icon
- card: `--bg-secondary`, `--faded-wash` overlay, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-md`, `--scrunchie-underline` bottom border; `.skeleton` shimmer applied to Features grid on initial load (~800ms simulated fetch); `.empty-state` utility
- other: clean custom CSS only (no Tailwind/frameworks, BEM); signature Faded Wash (`background-image: var(--faded-wash)` on raised surfaces), Scrunchie Underline (`3px dashed var(--secondary)` on links, badges, card bottoms, FAQ chevron divider, section eyebrow labels, featured pricing tier), Film Grain + Faded Photos (CSS `repeating-radial-gradient` fixed overlay at `--film-grain-opacity`, `pointer-events: none`; photos `filter: saturate(0.85) contrast(0.95) sepia(0.18) brightness(1.05)` + `--faded-wash`, sourced via `https://picsum.photos/seed/<seed>/<w>/<h>` or CSS shell-gradient+Material Symbol panels); `.input` focus `0 0 0 3px rgba(111,168,163,0.25)`; FAQ uses `<button aria-expanded>` + `role="region"` `aria-labelledby` (multiple-open allowed, CSS `grid-template-rows`/max-height animation, NO `<details>` shortcuts)

## SECTIONS
- header: sticky pill `.nav` with `--faded-wash`; Caveat logo wordmark; anchor links; theme toggle (`light_mode`/`dark_mode`, `aria-pressed`, `aria-label`); small `.btn--primary` CTA; `<=640px` hamburger disclosure (`aria-expanded`, animated panel, `--z-dropdown`)
- hero: badge ("Summer 2019, revived"), Caveat display headline, 1-sentence value prop, primary CTA ("Get the kit") + ghost CTA ("See how it works"), film-filter photo/decorative panel with grain overlay; flex row desktop / column mobile
- features: 3 `.feature-card`s (`eco` metal straws/"save the turtles", `water_drop` Hydro Flask hydration, `favorite` scrunchies & shells) with skeleton load (~800ms) on first render
- how_it_works: 3 numbered steps (01 Pick your vibe -> 02 We pack the essentials -> 03 Unbox golden hour) connected by dashed scrunchie line on desktop, stacked on mobile
- testimonials: 3 `.testimonial-card`s with 5 `star` icons, casual VSCO quotes, initial avatars (`--shell` bg, `--text-primary` initials)
- pricing: 3 tiers ("Beach Bum" free, "Golden Hour" featured with `--primary-strong` bg + paired light text + "most loved" badge + scrunchie border + `.btn--primary`, "Full Send" top); `check_circle` feature lists
- faq: 5-6 items (shipping, kit contents, returns, eco credentials, gifting) using button/region accordion
- cta: email capture card (`.input`, `.btn--primary`, ~1.2s `.btn--loading` -> `.btn--success` + `aria-live`)
- footer: brand blurb, 3 link columns (Shop, Help, Company) with scrunchie-dashed hover underline, Material Symbol social links, eco tagline, copyright

## DO / DONT
- do: apply `--faded-wash`, `--scrunchie-underline`, and warm film-filter/grain consistently; verify >=4.5:1 contrast on teal buttons in both modes; use button+region FAQ accordion
- dont: use `#ffffff`, pure black, cold gray, emojis as icons, Tailwind/frameworks, `<details>` for FAQ, or sharp corporate styling
