# THEME: Neumorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Soft UI; soft, embossed, monochromatic, rounded pastel surfaces; consistent single light source across all shadows; subtle surface gradients, zero hard lines.
- brand: Fictional product; English marketing copy throughout; no lorem ipsum.

## TOKENS
- light: dominant pastel monochrome `--bg-primary` from `#C8E0F4` (Soft Blue), `#F5E0E8` (Soft Pink), or `#E8E8E8` (Soft Grey) with remaining pair as accent tints; `--bg-secondary` and secondary tones derived as +-30% tints/shades; `--primary`, `--secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; near-white `#fefefe` only (never `#ffffff`); raised surface fill `linear-gradient(145deg, tint1, tint2)`; WCAG AA dark text on light surfaces.
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; deep slate-grey monochrome surface with inverted shadow tokens (dark outer shadow, subtle light inner highlight) keeping shadows visible; light text on dark surfaces (AA).
- shape: `--shadow-out: -5px -5px 15px rgba(255,255,255,0.8), 5px 5px 15px rgba(0,0,0,0.1)` (embossed); `--shadow-in` inset equivalent of `--shadow-out` (debossed); `--shadow-sm`, `--shadow-md`; `--radius-sm: 12px`, `--radius-md: 14px`, `--radius-lg: 16px`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`, `--transition-normal`, `--ease-standard`; press interaction `150ms` emboss-to-deboss (`--shadow-out` -> `--shadow-in` + `scale(0.97)`).

## TYPOGRAPHY & ICONS
- fonts: Rounded Google Fonts only (e.g., `Poppins` or `Nunito`), linked via `<link>` to `--font-base`.
- scale: Fluid sizing; AA contrast on soft pastel and dark slate grounds.
- icons: Google Material Symbols only; inline SVGs and local icon files forbidden.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-danger`; embossed (`--shadow-out`), `--radius-md`; hover slight shadow lift or gradient shift; active debossed (`--shadow-in`, `scale(0.97)`, `150ms`); `.btn-danger` distinct in both themes.
- card: `.card`, `.neu-out`, `.neu-in`; raised neumorphic surface (`--shadow-out`, `linear-gradient(145deg, tint1, tint2)`, `--radius-lg`, `--bg-secondary`-derived); hover `translateY(-2px)` + softened shadow shift.
- other: `.input-group` wraps debossed (`--shadow-in`) input with soft inset focus ring; FAQ open panel switches to debossed (`--shadow-in`) with rotating Material chevron; visible neumorphic theme toggle; Tailwind `@layer`/`@apply` or custom CSS mapped to `.btn`, `.card`, `.input-group`, `.neu-out`, `.neu-in`.

## SECTIONS
- header: Sticky/top nav with neumorphic dark-mode toggle button (`aria-pressed`/`aria-label`).
- hero: Raised pastel neumorphic composition introducing fictional product.
- features: 3 `.card`/`.neu-out` cards.
- how_it_works: 3 steps row (collapses to column on mobile).
- testimonials: Raised neumorphic testimonial cards.
- pricing: 3 tiers; middle tier visually elevated with larger shadow and "Most Popular" badge.
- faq: `<details>`/`<summary>` or ARIA accordion; debossed panel when open + rotating Material chevron.
- cta: Final CTA section with newsletter `.input-group`.
- footer: Secondary links and newsletter `.input-group`.

## DO / DONT
- do: Enforce 12-16px rounded corners everywhere, monochromatic harmony, and single consistent light source; use emboss-to-deboss as primary interaction language; build layouts with Flexbox (`align-items: center` default).
- dont: Never use pure `#ffffff` (use `#fefefe`), hard borders, sharp corners, or flat borders on neumorphic surfaces; never use inline SVGs or `style="..."`.
