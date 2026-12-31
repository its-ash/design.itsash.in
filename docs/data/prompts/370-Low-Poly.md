# THEME: Low Poly
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Visible triangular facets, flat shading, crystalline geometric forms, hard-stopped gradient facet lighting, stylized indie game-adjacent Art & Illustration (2012-present).
- brand: Original indie low-poly 3D illustration and game-asset studio (invent concise fitting brand name); English copy only; Tailwind CSS CDN or custom CSS with `@layer`/`@apply` mapped to `:root` tokens; base classes `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`; BEM exclusively.

## TOKENS
- light: Mandatory light override + `@media (prefers-color-scheme: dark)` fallback + `localStorage` persistence + nav toggle (`dark_mode`/`light_mode`); pale crystalline palette: `--bg-primary:#eef3fb`; `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#16223c`; `--text-secondary:#4a5d82`; `--border-default:#b9c7e4`; darkened coral text-safe variant (e.g., `#c9502b`) for links/labels on light surfaces, while `#ff7f5c` facet-gradient fills pair with `#10192c` dark text.
- dark: Default theme in `:root`: `--bg-primary:#1b2a4a`; `--bg-secondary:#24365c`; `--surface-strong:#2f4570`; `--facet-dark:#16223c`; `--border-default:#3c5480`; `--text-primary:#eef3fb`; `--text-secondary:#aebedc`; `--primary:#ff7f5c`; `--secondary:#46e0c8`; define `--text-success`/`--border-success` and `--text-error`/`--border-error` per theme (error red clearly distinct from coral `--primary`).
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:6px`; `--radius-pill:999px`; `--shadow-sm:0 2px 6px rgba(0,0,0,.35)`; `--shadow-md:0 8px 20px rgba(0,0,0,.4)`; crisp 1px borders, hard-edged shadows, flat shading; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; signature verbatim properties: `--facet-gradient:linear-gradient(135deg, var(--secondary) 0%, var(--secondary) 33%, var(--primary) 33%, var(--primary) 66%, var(--surface-strong) 66%)` (never smooth stops) and `--facet-corner:polygon(0 0, 100% 0, 100% 100%, 22% 100%, 0 70%)`.
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`preconnect`): `Space Grotesk` (display + `--font-base`/`--font-display`), `Rajdhani` (secondary).
- scale: Fluid typography and spacing; button weight 600.
- icons: Google Material Symbols (`dark_mode`/`light_mode`, `menu`, `check`, `check_circle`, `error`, `expand_more`).

## COMPONENT OVERRIDES
- btn: Weight 600; `.btn--primary` uses `--facet-gradient` fill, `#10192c` dark text, transparent border; `.btn--secondary` (`--surface-strong`); `.btn-danger` distinct in both themes; active `scale(0.97)`; disabled `opacity:0.5` grayscale.
- card: `--bg-secondary` surface, 1px `--border-default`, `--shadow-md`, clipped facet corner accent (`::before`/`::after` with `clip-path:var(--facet-corner)`); hover `translateY(-2px)` + shadow shift; `.card--skeleton` shimmer applied to testimonials during brief simulated initial load; `.card--empty` fallback pattern.
- other: Nav links feature facet underline on hover/focus/active; `.badge` uses `--facet-gradient`; FAQ uses `<details>`/`<summary>` or button+region with rotating chevron; all decorative low-poly facets composed via layered CSS linear/conic gradients + `clip-path`.

## SECTIONS
- header: Sticky `.nav`, visible theme toggle (`dark_mode`/`light_mode`), mobile `menu` dropdown panel (`--z-dropdown`).
- hero: Eyebrow `.badge`, `h1` + subheadline, `.btn--primary` + secondary CTA; pure-CSS faceted low-poly backdrop (crystalline triangles in `--primary`/`--secondary`/`--surface-strong`) + CSS-composed crystalline illustration (faceted gem or low-poly mountain range).
- features: 3 `.card`s, each with Material Symbol in faceted frame, title, 1-2 sentences.
- how_it_works: 3 numbered steps with `--facet-gradient` number badges connected by a gradient rule + short step copy.
- testimonials: 3 quote cards (quote icon, quote, name, role, initials inside a `.badge`); shows `.card--skeleton` shimmer on initial load.
- pricing: 3 tiers with `check` feature lists, per-tier CTA, elevated middle tier (stronger border/shadow) + `--facet-gradient` "Most popular" `.badge`.
- faq: 5-6 Art & Illustration Q&A accordion items.
- cta: Full-width facet-accented panel, headline, validated newsletter `.input-group` (loading -> success).
- footer: Brand mark, link groups (Product, Company, Resources), text links, copyright, valid in both themes.

## DO / DONT
- do: Keep `--facet-gradient` hard color stops verbatim (0%/33%/66%) and `clip-path:var(--facet-corner)` crisp; validate light and dark contrast (darkened coral `#c9502b` for light text/links, `#10192c` on `--facet-gradient`); simulate brief skeleton load on testimonials.
- dont: Smooth gradient stops, add soft blurs or glassmorphism; use `#ffffff` in light mode (`#fefefe` only); use SVGs or external images for facets/illustrations.
