# THEME: Albert Sans Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typography-Driven; friendly, modern grotesque sans; soft, approachable, contemporary web startup landing-page aesthetic; oversized display type, strict typographic hierarchy, solid color fields, zero photography or illustrations.
- brand: Coherent fictional modern typography / type-tool startup for product teams (original, confident English marketing copy).

## TOKENS
- light: Default on `:root`; `--primary: #0208F9` (electric brand blue); `--secondary: #FFFFFF`; `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #F3F4FB` (soft blue-tinted off-white); `--text-primary: #0B0C14`; `--text-secondary: #4A4E66`; `--border-default: #E4E6F2`; `--text-success: #0E8A3E`; `--text-error: #D92D20`; `--border-success`, `--border-error`.
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` (initialized as first statement in deferred `script.js` with `localStorage`); `--bg-primary: #0A0B12`; `--bg-secondary: #151723`; `--text-primary: #F5F6FA`; `--text-secondary: #A8ACC4`; `--border-default: #272B3D`; `--accent: #7C88FF` (lightened brand tint for accent text on dark backgrounds; NEVER render raw `#0208F9` as text on dark backgrounds; keep `#0208F9` for fills paired with `#FFFFFF` text at ~8.8:1).
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`; max-width container ~1120px.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`; `scroll-behavior: smooth` disabled under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Albert Sans', sans-serif` (Google Fonts variable weights 100-900 via `<link>`).
- scale: Fluid `clamp()` (`--text-display`, `--text-h2`, `--text-h3`, `--text-body`, `--text-small`); display headings (hero `clamp(3rem, 9vw, 7.5rem)` weight 700, section titles weight 600-700): `--tracking-display: -0.05em`, `--leading-display: 0.9`; body: weight 400-500, `line-height: 1.6`, normal tracking.
- icons: Google Material Symbols Rounded; glyphs: `progress`, `check`, `expand_more`, `menu`, `close`, dark/light toggle icons.

## COMPONENT OVERRIDES
- btn: Tailwind CSS (Play CDN) + `@layer`/`@apply` custom classes mapped to CSS variables (no hard-coded hex/magic numbers in utilities); `.btn--primary` (`#0208F9` fill, white text), `.btn--secondary` (white fill, blue text, used on blue hero/CTA bands), `.btn--ghost` (transparent, `--border-default` or white outline on blue bands); active `scale(0.97)`; loading uses rotating `progress` icon.
- card: `--bg-secondary` surface, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + elevation shift; `.card--skeleton` shimmer keyframes defined.
- other: `.accordion` `<button>` with `aria-expanded`, `aria-controls`, rotating chevron, CSS height/max-height transition, `Esc` closes open item; mobile menu overlay centered/backdrop/`close` icon/focus trap/`Esc` & backdrop close/`--z-dropdown`; `scroll-margin-top` on sections for sticky header.

## SECTIONS
- header: Sticky, `--bg-primary` with blur or solid backdrop; typographic wordmark (Albert Sans 700, tight tracking); anchor links, theme toggle, primary CTA; mobile `menu` button (`--z-dropdown`).
- hero: Full-viewport solid `#0208F9` section; strictly left-aligned white H1 (`clamp(3rem, 9vw, 7.5rem)`, weight 700, `-0.05em` tracking, `0.9` leading), vertically centered as a block at ~50% composition scale; subline (white at 80% opacity, `max-width: 55ch`); `.btn--secondary` + `.btn--ghost` (white outline); zero imagery/gradients.
- features: Display section title + 3 `.card`s in flex-wrap row -> column; Material Symbol icon in brand blue (use `--accent` on dark surfaces), H3, copy.
- how_it_works: 3 steps with oversized typographic numerals ("01", "02", "03" in huge Albert Sans, brand blue at low opacity or outlined); thin connecting rule between steps on desktop.
- testimonials: 3 cards; larger quote text (weight 500), author row with typographic initials avatar (circular `#0208F9` fill, white initials, no photos), name + role.
- pricing: 3 tiers, middle tier highlighted (solid `#0208F9` card with white text + "Most Popular" badge, or surface card with 2px brand border + `--shadow-md`, valid contrast in both themes); `check` icon feature lists; 1 CTA per tier.
- faq: Accordion inside centered `max-width: 760px` container.
- cta: Solid `#0208F9` band; big white display headline; inline flex email `.input-group` + `.btn--secondary` (wraps to column on mobile) with validation & `aria-live="polite"`.
- footer: `--bg-secondary` surface; wordmark, 3-4 columns of plain text links (Product, Company, Resources, Legal; no brand/social SVGs), copyright bar.

## DO / DONT
- do: Keep Hero and Final CTA solid `#0208F9` with `#FFFFFF` text (~8.8:1); use `--accent` (`#7C88FF`) for accent text on dark backgrounds; initialize theme as first statement in deferred `script.js`.
- dont: Never render raw `#0208F9` as text on dark backgrounds; never use photography, illustrations, gradients, raw inline SVGs, emoji icons, or brand-logo icon fonts; never use `#ffffff` as light-mode `--bg-primary`; never hard-code hex values in Tailwind utilities.
