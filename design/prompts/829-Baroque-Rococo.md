# THEME: Baroque / Rococo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Theatrical aristocratic Versailles interiors & Fragonard paintings (1600-1780); Dark = Baroque chiaroscuro (oxblood depths + gold spotlight); Light = Rococo pastel (warm ivory + softened gilt); gilded scrollwork, `--gilt-frame` double-line border + `--gilt-glow` top-down gold wash, asymmetric cartouche corners
- brand: Fictional luxury decorative-arts atelier or gilding membership (e.g., "The Gilded Cartouche"); aristocratic, theatrical English copy; no lorem ipsum

## TOKENS
- light: Rococo pastel (`:root`): `--bg-primary: #f6eee0` (warm ivory; `#fefefe` only if near-white needed); `--bg-secondary: #efe1cc`; `--bg-surface-strong: #e9d8bd`; `--text-primary: #2a1116`; `--text-secondary: #6d5340`; `--primary: #8c1c2b`; `--secondary` / `--accent` / `--border-default`: `#9a742a` (deepened gilt for >=3:1 AA; raw `#c9a24b` only low-alpha in `--gilt-glow`); `--text-success`/`--border-success`: `#4a6b2f`; `--text-error`/`--border-error`: `#b3261e`; softened shadows (`rgba(74,35,43,0.16)` max alpha); `--shadow-inset-gilt: inset 0 0 0 1px rgba(154,116,42,0.45)`
- dark: Baroque chiaroscuro (`.dark` & `@media (prefers-color-scheme: dark) { :root:not(.light) }`): `--bg-primary: #2a1116`; `--bg-secondary: #3a1a20`; `--bg-surface-strong: #4a232b`; `--text-primary: #f3e6d0`; `--text-secondary: #d8bfa0`; `--primary: #8c1c2b`; `--secondary` / `--accent` / `--border-default`: `#c9a24b`; `--text-success`/`--border-success`: `#a3c47f` (soft verdigris); `--text-error`/`--border-error`: `#ef8a8a` (bright rose); retain `--gilt-frame`, `--gilt-glow`, `--shadow-inset-gilt`, `--shadow-lg`; `localStorage` key `baroque-theme`
- shape: `--radius-sm: 6px`, `--radius-md: 14px`, cartouche `--radius-lg: 34px 8px 34px 8px`, `--radius-pill: 999px`; `--space-1`..`--space-24`, `--spacing-gap: var(--space-6)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)` (refactor raw `.2s`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` (500-600 body, `--font-base`, generous leading) + `Cinzel Decorative` (`--font-display`, subtle gold letterpress `text-shadow <= 1px`, never a glow); eyebrow labels in Cormorant Garamond uppercase + wide tracking in `--accent`
- scale: `--text-xs`..`--text-5xl` fluid `clamp()`
- icons: Google Material Symbols Rounded (`dark_mode`, `light_mode`, `menu`, `filter_vintage`, `auto_awesome`, `expand_more`, `close`); all scrollwork/cartouches/brocade CSS-only (double borders, corner arcs, `repeating-linear-gradient` brocade alpha <=0.05, `aria-hidden="true"`)

## COMPONENT OVERRIDES
- btn: `--gilt-frame` + `--gilt-glow`; `.btn--primary` `#8c1c2b` + cream text in both modes; hover `--shadow-md`; `:focus-visible` `2px solid var(--accent)` `outline-offset: 2px`; active `scale(0.97)`; `.btn--danger` distinct via `--text-error`
- card: `--bg-secondary`, `--gilt-frame` border, `--radius-lg` cartouche corners, `--shadow-lg` + `--shadow-inset-gilt`; hover `translateY(-2px)`; focus-within intensifies gilt border
- other: Clean custom CSS preferred (Tailwind only via `@layer`/`@apply` mapped to vars); `.input` focus `box-shadow: 0 0 0 3px rgba(201,162,75,0.25)` + `--accent` border; `.flourish` divider (gold rules flanking centered `filter_vintage` or `auto_awesome`, `aria-hidden="true"`); `.toast` cartouche auto-dismiss ~5s

## SECTIONS
- header: Sticky `.nav` with `--font-display` wordmark, gold underline-growth links, theme toggle, CTA; hamburger `<768px` at `--z-dropdown`
- hero: `.badge`, `h1` with letterpress shadow, `--text-secondary` copy, `.btn--primary` + `.btn`, chiaroscuro top gold spotlight (`radial-gradient(ellipse at 50% 0%, rgba(201,162,75,0.22), transparent 60%)`) + faint brocade overlay, optional framed picsum image in cartouche (`width`/`height`/`alt`), `.flourish` beneath
- features: 3 `.card`s (flex row -> col), Material icons in gilded circular medallions, `h3` display titles
- how_it_works: Semantic `<ol>`, Roman numerals `I`-`III` in gilded medallions (`aria-hidden` decor), double gold rule scrollwork connector (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards with oversized CSS `::before` quotation marks in `--accent`, small-caps attributions
- pricing: Monthly/Annually segmented pill toggle (sliding gold indicator, `aria-pressed`, `aria-live`, "Two months complimentary" badge); 3 `.card`s, middle `.card--featured` (doubled gilt frame, `--shadow-lg`, "Most Coveted" badge, `.btn--primary`)
- faq: `<details class="faq__item">`/`<summary>` (can wrap `h3`), rotating `expand_more` 180deg, optional CSS grid-rows height transition
- cta: Theatrical banner with intensified `--gilt-glow` & cartouche frame, `h2`, email form -> `.btn--loading` -> `.btn--success` + cartouche `.toast`
- footer: Multi-column flex (brand + tagline, Explore/Company/Legal links, Material social icons, gilt top border, copyright)

## DO / DONT
- do: Validate both Rococo light and Baroque dark modes; keep `prefers-reduced-motion` instant for FAQ/toast/reveals; use `#9a742a` for light-mode gilt text/borders
- dont: Raw `#c9a24b` text/border on ivory, pure `#ffffff` bg, presentation-only wrapper HTML where `::before`/`::after` works, neon glow on display headings, inline SVGs/external ornament assets
