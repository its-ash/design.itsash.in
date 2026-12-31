# THEME: NVIDIA Power Green
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 GPU Computing era; high-contrast industrial engineered aesthetic, neon green pure accent (`#76b900`, never large fill), sharp engineered corners (`<=2px` radius), thin `#5e5e5e` borders and grid lines; dark mode (`#000000` dominant) is the primary expression, light mode alternates `#fefefe`/`#1a1a1a`-adjacent tones.
- brand: GPU computing, performance, and power product copy in English; zero lorem ipsum.

## TOKENS
- light: `--primary:#76b900` (`--accent-green`, pure accent only); `--accent-green-light:#bff230`; `--secondary:#df6500` (Orange, danger/destructive/high-alert only); `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary`; `--text-primary:#000000`; `--text-secondary`; `--gray:#a7a7a7`; `--border-default:#5e5e5e`; `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- dark: Primary expression via `@media (prefers-color-scheme: dark)` + `.dark` class (`localStorage`); `--bg-primary:#000000`; `--bg-secondary:#1a1a1a`; dark sections `#000000` bg / `#ffffff` text alternating cleanly with light sections; `#76b900` accent unchanged.
- shape: `--radius-sm:1px`, `--radius-md:2px`, `--radius-lg:2px` (sharp corners, never exceed 2px); `--shadow-sm:rgba(0,0,0,0.3) 0px 0px 5px`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base` heavy industrial sans via Google Fonts (`Archivo`, `Inter`, or `Roboto Condensed`).
- scale: Headlines `font-weight:700`; hero H1 `~36px+`; nav links `text-transform:uppercase; font-weight:700`; monospace-adjacent uppercase section kickers encouraged (`01 / FEATURES`).
- icons: Google Material Symbols/Icons exclusively (or Font Awesome via CDN `<link>` consistently; pick one library only, zero inline SVGs).

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (`border:2px solid #76b900`, transparent bg, uppercase 700 text, 2px radius; hover fills/inverts with green border emphasis, white/green text shift, green underline/edge highlight); green focus ring (`--primary`); `.btn-danger` distinct orange/red border treatment (`#df6500`).
- card: `--bg-secondary`, thin `--border-default` (`#5e5e5e`), 2px radius, minimal shadow (`0 0 5px rgba(0,0,0,0.3)`); hover `translateY(-2px)` or shadow shift + green border highlight; focus-within green border highlight; pricing featured tier gets 2px `#76b900` border + uppercase badge; `.skeleton` shimmer + empty fallback defined in CSS.
- other: Tailwind (`@layer`/`@apply`) or custom CSS (`.btn`, `.card`, `.section-dark`, `.section-light`) consistently; FAQ accordion (`<details>`/`<summary>` or ARIA button+region) with green underline on open question; optional CSS-animated modal.

## SECTIONS
- header: Sticky nav, uppercase 700 links, smooth-scroll anchors, theme toggle (`aria-pressed`, `aria-label`).
- hero: High-contrast `#000000`/`#ffffff` (or `#fefefe` light) section, 36px+ 700-weight headline, 2px green-bordered CTAs, industrial grid lines.
- features: `01 / FEATURES` industrial kicker, 3 cards, thin `#5e5e5e` borders, 2px sharp corners.
- how_it_works: 3 steps with industrial kickers/grid dividers.
- testimonials: Quote cards in `--bg-secondary` with 2px sharp corners.
- pricing: 3 tiers; one featured tier with 2px `#76b900` border, uppercase badge, tier CTAs.
- faq: Accordion (plus optional search input states), green underline on open question.
- cta: Final CTA section (plus optional modal or contact/newsletter form).
- footer: Secondary link columns collapsing to single column on mobile, optional newsletter input.

## DO / DONT
- do: Alternate high-contrast dark/light sections; keep all radii `<=2px`; keep shadows minimal (`rgba(0,0,0,0.3) 0px 0px 5px`); reserve `#df6500` for danger/high-alert accents.
- dont: Never use `#76b900` as a large surface/fill color (pure accent, borders, underlines, focus rings, icon tints, small badges only); never exceed 2px border-radius; never use `#ffffff` as light-mode background (`#fefefe` only); never mix icon libraries.
