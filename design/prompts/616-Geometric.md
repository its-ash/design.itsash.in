# THEME: Geometric
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Infographic / Modern Technical; flat uniform technical lighting, precise clean vector lines, symmetrical balance, strict grid-based composition, angular `clip-path: polygon()` geometry (no soft organic curves), subtle CSS tessellation backgrounds, monospace section eyebrows (`01 / FEATURES`).
- brand: Geometric/technical design-tool or data-precision product in English; zero lorem ipsum.

## TOKENS
- light: `--primary:#2E3B8F` (Navy); accents Dark Teal `#2B3A42` and Dark Slate `#34495E`; neutrals Light Grey `#ECF0F1`, Silver Grey `#BDC3C7`, Cool Grey `#95A5A6`, Medium Grey `#7F8C8D`; `--bg-primary` `#fefefe` or `#ECF0F1` (never pure `#ffffff`); `--secondary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` with enforced dark-on-light contrast.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class via `localStorage`; deep Dark Teal `#2B3A42` / Dark Slate `#34495E` backgrounds paired with light text tokens.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (circles via `border-radius:50%`; angular triangles/hexagons via `clip-path:polygon()`, no soft organic curves); `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; slow CSS `@keyframes` rotations on decorative hexagons/triangles; CSS-driven tessellation pattern reveals on scroll; symmetrical transitions; respect `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Montserrat', sans-serif` (Google Fonts geometric sans for headings/body); monospace Google Font (`JetBrains Mono` or `Roboto Mono`) for eyebrows (`01 / FEATURES`), labels, stats, numeric data.
- scale: Monospace section eyebrows + stats paired with crisp geometric Montserrat hierarchy.
- icons: Google Material Symbols exclusively (`dark_mode`/`light_mode` toggle); exception: tessellation background texture may use CSS `background-image` with inline SVG `data:` URI or `repeating-linear-gradient`.

## COMPONENT OVERRIDES
- btn: Angular technical styling; `.btn-danger` distinct in both themes; CSS-var focus ring (`outline`/`box-shadow`).
- card: `--bg-secondary`, subtle border, `--shadow-sm`; hover `translateY(-2px)` + shadow shift; `.skeleton` shimmer class defined in CSS.
- other: Layout uses `display:grid` for strict section/grid composition and Flexbox for component internals; Tailwind (`@layer`/`@apply`) or custom CSS with `.btn`, `.card`, `.input-group`, `.section` (one consistent naming convention: BEM or fixed utility set); FAQ via `<details>`/`<summary>` or ARIA accordion.

## SECTIONS
- header: Sticky; `clip-path` geometric logo mark, nav links, theme toggle, CTA button.
- hero: Headline, subheadline, dual CTAs, animated rotating `clip-path:polygon()` hexagons/triangles, subtle CSS tessellation background, monospace stat labels.
- features: Monospace eyebrow (`01 / FEATURES`); 3 cards in strict grid, each with Material Symbol inside a `clip-path` geometric frame.
- how_it_works: 3 numbered steps with monospace step numbers (`01`, `02`, `03`), connected by precise lines, symmetrical layout.
- testimonials: 2-3 quote cards with `border-radius:50%` avatar circles, names, roles.
- pricing: 3 tiers; middle tier visually highlighted (border + elevation), feature list, CTA button.
- faq: `<details>`/`<summary>` or ARIA keyboard-accessible accordion.
- cta: Full-width symmetrical block with strong headline, primary CTA, optional newsletter `.input-group`.
- footer: Secondary links, Material Symbol social icons, copyright.

## DO / DONT
- do: Use `display:grid` for section structure and Flexbox for component internals; prefix sections with monospace eyebrows; render geometric triangles/hexagons via `clip-path:polygon()`.
- dont: Never use pure `#ffffff` as light background; never use soft organic curves; never use inline SVGs as icons (only CSS `background-image` SVG data URI for tessellation texture).
