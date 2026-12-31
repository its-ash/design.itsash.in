# THEME: Holographic / Iridescent
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2017-present Glass & Soft UI; futuristic, dreamy, premium; frosted translucent glass, angle-shifting rainbow gradients, oil-slick/soap-bubble iridescence, metallic foil sheen
- brand: coherent fictional futuristic SaaS/product; realistic English marketing copy; no lorem ipsum or external image dependencies

## TOKENS
- dark: flagship default (`:root`): `--bg-primary: #0b0b12`, `--bg-secondary: rgba(255, 255, 255, 0.08)` (glass), `--text-primary: #ffffff`, `--text-secondary: #c7c7d9`, `--primary: #a0f0ff`, `--secondary: #ff9ff3`, `--cyan: #7cf9ff`, `--pink: #ff9ff3`, `--lime: #c8ff8f`, `--text-success: #c8ff8f`, `--text-error: #ff8fab`, `--border-default: rgba(255, 255, 255, 0.14)`, `--border-success: rgba(200, 255, 143, 0.55)`, `--border-error: rgba(255, 143, 171, 0.55)`, `--holo: linear-gradient(115deg, #ff9ff3, #a0f0ff, #c8ff8f, #ff9ff3)`, `--foil: conic-gradient(from 0deg, #ff9ff3, #a0f0ff, #c8ff8f, #ffd28f, #ff9ff3)`, `--holo-text: var(--holo)`
- light: `[data-theme="light"]` + `@media (prefers-color-scheme: light)` on `:root:not([data-theme])` (default to dark if no preference): `--bg-primary: #fefefe` (never `#ffffff`), `--bg-secondary: rgba(11,11,18,0.05)`, `--text-primary: #14141f`, `--text-secondary: #4b4b5e`, `--border-default: rgba(11,11,18,0.12)`, `--text-success: #2e7d32`, `--text-error: #c2324f`, `--border-success: rgba(46,125,50,0.5)`, `--border-error: rgba(194,50,79,0.5)`, `--holo-text: linear-gradient(115deg, #c426a3, #0a7f9f, #4a8b2f, #c426a3)` (deepened stops for AA); pastel `--primary`/`--secondary` valid only as fills with `#111` text, never as light-mode text
- shape: `--radius-sm: 10px`, `--radius-md: 18px`, `--radius-lg: 28px`, `--radius-pill: 999px`; `--shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.30)`, `--shadow-md: 0 8px 30px rgba(0, 0, 0, 0.40)`, `--shadow-iri: 0 8px 30px rgba(160, 240, 255, 0.35)` (soft neutral shadows in light); `--blur-backdrop: 8px`; `--spacing-gap: 24px`, `--space-1/2/3/4/6/8/12/16/24: 4/8/12/16/24/32/48/64/96px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 120ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `~8s` `background-position` loop on `--holo-text`; optional `@property --angle` conic spin on `--foil` with static fallback; `prefers-reduced-motion: reduce` disables looping/ambient animations & transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-base`, `--font-display`), `Space Mono` (`--font-mono` for eyebrows, prices, step numerals)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem` (`clamp()` on hero display)
- icons: Google Material Symbols Rounded (`dark_mode`/`light_mode`, `star`, `check_circle`, chevron); no inline SVG, no local files, no emoji

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`background: var(--holo); color: #111111;`), `.btn--ghost` (glass surface), `.btn-danger` (`--text-error`/`--border-error`); hover brightness lift + `::after` diagonal white-streak foil sheen sweep; focus-visible `2px solid var(--primary)` + `2px` offset; active `scale(0.97)`
- card: `.card` glass (`var(--bg-secondary)` + `backdrop-filter: blur(var(--blur-backdrop)) saturate(140%)` + `-webkit-backdrop-filter`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-iri` dark / `--shadow-md` light); hover `translateY(-2px)` + stronger shadow + foil sheen
- other: single hand-written token-driven `style.css` (no CSS framework) + strict BEM; holo gradient text (`background-size: 200% 200%`, `background-clip: text`, `color: transparent`); foil composite border (`border: 1px solid transparent; background: linear-gradient(var(--bg-secondary), var(--bg-secondary)) padding-box, var(--foil) border-box;`); fixed `aria-hidden` `pointer-events: none` ambient oil-slick radial-gradient blobs (`blur(60px)`, `mix-blend-mode: screen` dark / `multiply` light); FAQ `<button class="faq__trigger">` + `grid-template-rows: 0fr -> 1fr`; no modal required

## SECTIONS
- header: sticky glass `.nav`, brand mark, smooth-scroll anchors (hides <720px or accessible hamburger at `--z-dropdown`), `data-theme` toggle, primary CTA
- hero: near-full-viewport centered flex col; glass pill badge with holo dot; `<h1>` with `--holo-text` at `clamp()` size; `--text-secondary` subcopy; `.btn--primary` + `.btn--ghost`; CSS-composed glass product panel with foil border; ambient blobs behind
- features: Space Mono eyebrow + `<h2>` + subcopy; 3 `.card`s with Material Symbol in holo-tinted glass chip, `<h3>`, copy
- how_it_works: 3 steps with `--holo-text` Space Mono numerals, connecting gradient line (hidden mobile), icon + title + copy
- testimonials: 3 glass cards, quote, `star` icons (`aria-label="Rated 5 out of 5 stars"`), gradient-initials circle avatar, name + role
- pricing: 3 tiers; middle `.card--featured` with foil composite border + "Most popular" holo pill badge (dark text); Space Mono prices; `check_circle` (`--text-success`) list; featured=`.btn--primary` / others=`.btn--ghost` triggering loading state on click
- faq: 4-6 `.faq__trigger` accordion items
- cta: full-width foil-bordered glass panel, gradient `<h2>`, email `.input-group` (1.2s simulated loading -> check icon `--text-success` + `aria-live`)
- footer: holo gradient hairline top border, brand block, Product / Company / Resources columns, Material social icons, copyright in `--text-secondary`

## DO / DONT
- do: default first visit to dark mode when no OS preference; deepen `--holo-text` stops and switch pastel fills to `#111` text in light mode; include `-webkit-backdrop-filter`
- dont: use `#ffffff` in light mode (use `#fefefe`), put pastel text on light surfaces, or depend on external images
