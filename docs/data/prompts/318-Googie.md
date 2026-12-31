# THEME: Googie
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop; 1945-1969 Southern California populuxe / doo-wop roadside architecture, atomic/space-age optimism; neon-sign-at-night dark mode
- brand: Coherent fictional retro-futuristic SaaS platform named "Starlite" (all-in-one launch/booking tool); 1950s roadside-sign English copy (short, punchy, exuberant, e.g. H1 "The Future, Delivered Fresh Daily"); no lorem ipsum

## TOKENS
- light: Googie `:root` base + exception: replace `--color-surface: #ffffff` with `#fefefe` (never pure `#ffffff`); semantic aliases `--primary: var(--color-primary)`, `--secondary: var(--color-accent)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--border-default: var(--color-border)`; retain `--color-surface-strong`, `--color-gold`, `--starburst` conic-gradient; feedback: `--text-success: #0e7c76`, `--text-error: #c0392b`, `--border-success: #1fb6b0`, `--border-error: #c0392b`
- dark: Mandatory "neon sign at night" under `@media (prefers-color-scheme: dark)` + `:root.dark` (class wins), `localStorage` key `googie-theme`; `--color-bg: #0f1523`; `--color-surface: #1a2236`; `--color-surface-strong: #243052`; `--color-border: #f5ede0`; `--color-text: #f5ede0`; `--color-text-muted: #a8b2cf`; `--color-primary: #ff8a5c`; `--color-accent: #35d9d2`; `--color-gold: #f7c948`; `--text-success: #3ddac9`; `--text-error: #ff8a80`; `--border-success: #35d9d2`; `--border-error: #ff8a80`; dark-only neon glow (`box-shadow: 0 0 12px var(--color-primary)` or gold/accent equivalents) on primary CTAs, featured pricing card, and marquee band
- shape: Boomerang corners `--radius-md: 4px 24px 4px 24px`, `--radius-lg: 8px 48px 8px 48px`; hard offset poster shadows `--shadow-sm/md/lg` referencing `var(--color-border)` for automatic dark remapping; `--spacing-gap: var(--space-4)`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; custom CSS in `@layer` order: `reset -> tokens -> base -> components -> sections -> utilities`
- motion: `--transition-fast: 120ms var(--ease-standard)`; `--transition-normal: 240ms var(--ease-standard)`; optional 60s starburst rotation, marquee scroll, float, shimmer (all stopped under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substitutes keeping spec originals as fallbacks: `--font-display: 'Righteous', 'Alfa Slab One', 'Broadway', 'Cooper Black', sans-serif`; `--font-sans: 'Jost', 'Poppins', 'Century Gothic', 'Futura', sans-serif`
- scale: Hero H1 `--font-display` uppercase `clamp(2.75rem, 6vw, 5rem)`; `--font-display` also for pricing figures
- icons: Google Material Symbols (Rounded); required/signature glyphs: `dark_mode`/`light_mode` (nav toggle, "Switch to dark mode"/"Switch to light mode"), `star`, `rocket_launch`, `arrow_forward`, `atom` (hero medallion), `bolt`, `satellite_alt`, `verified`, `format_quote`, `check_circle`, `error`, `expand_more`, `mail`, `call`, `location_on`; starbursts, atom orbits, roofs, amoebas built strictly with CSS + Material Symbols

## COMPONENT OVERRIDES
- btn: Extend `.btn`; contrast exception: override `.btn--primary` text `#fff8ef` to fixed dark ink `#1f2a44` in BOTH themes for AA on orange; hover `translate(-2px,-2px)` + `--shadow-md`; active `translate(0,0) scale(0.97)` + `--shadow-sm`; focus ring `--color-accent`; `.btn--loading` (`aria-busy="true"` + CSS border spinner); `.btn--danger` distinct in both themes
- card: `.card` 2px `--border-default` border, boomerang radius, `--shadow-md`, `--bg-secondary`; focus-within highlights `--color-accent`; `.card--skeleton` shimmer; `.state-empty` structured fallback
- other: Canonical base `.nav`, `.input` (`.input--valid`, `.input--invalid`), `.badge`; `.field` wrapping `<label>`, `.input`, reserved-height `.field__error` (`aria-live="polite"`); `.faq__trigger` (`grid-template-rows: 0fr -> 1fr`, `expand_more` rotates 180deg); `.toast` fixed bottom-center (`--z-toast`, 4s auto-dismiss); starburst badge (`background: var(--starburst)` + solid `--color-surface` pseudo-element disc); amoeba avatars (`58% 42% 55% 45% / 52% 58% 42% 48%`)

## SECTIONS
- header: `.nav` with brand wordmark, anchor links, `dark_mode`/`light_mode` toggle
- hero: Centered flex col; eyebrow `.badge` ("Atomic-Age Software" + `star`), uppercase `--font-display` H1, subcopy in `--text-secondary`, `.btn--primary` "Start Your Orbit" (`rocket_launch`) + `.btn` "Take the Tour" (`arrow_forward`); large rotating starburst medallion with `atom` icon + concentric CSS atom orbit rings + floating gold `star`s (`aria-hidden`); upswept-roof `clip-path: polygon(...)` on bottom edge (echoed as angled section dividers)
- features: Eyebrow + H2 + subcopy; 3 `.card`s in wrapping flex row; starburst icon badges (`bolt`, `satellite_alt`, `verified`), H3, copy, "Learn more" link
- how_it_works: 3 steps with numbered starburst badges (`1`/`2`/`3`), H3, copy; linked by 3px dashed `--color-border` route connector (horizontal desktop, rotated 90deg vertical mobile)
- testimonials: 3 diner-sign cards with gold `format_quote`, 5 gold `star`s, amoeba-shaped initials avatar, quote, name, role; middle card highlighted with `--shadow-lg` + "Crowd Favorite" badge
- pricing: 3 `.card--pricing` tiers; middle `.card--featured` has `--shadow-lg`, accent/gold border, overlapping starburst "MOST POPULAR" badge, dark-mode neon glow; `--font-display` prices, `check_circle` feature lists, `.btn--primary` middle / `.btn` others
- faq: 5-6 items, CSS-animated accordion, centered max-width ~720px
- cta: Full-width `.card--cta` (`--radius-lg`, `--color-surface-strong`), starburst decorations, H2, copy, email `.field` form -> loading, success state + `.toast`
- footer: 4px solid top border, flex-wrap: brand block (logo + tagline) + 3 link columns (Product, Company, Support), optional contact icons (`mail`, `call`, `location_on`), bottom row with auto-updating copyright year + "Back to top" link
- extra: Marquee band between Hero and Features (`aria-hidden` scrolling slogan strip; static under reduced motion; neon glow in dark mode)

## DO / DONT
- do: Use `#fefefe` instead of `#ffffff`; force `#1f2a44` text on `.btn--primary` in both light and dark modes; apply dark-mode neon glow to primary CTAs, featured pricing card, and marquee
- dont: Introduce modals (FAQ is an accordion), pure `#ffffff`, inline SVGs, local icons, or unpaused animations under `prefers-reduced-motion`
