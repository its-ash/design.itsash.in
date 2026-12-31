# THEME: Rally
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark cosmic farewell observatory; quiet, intimate, monastic; near-black void with faint starfield noise, single elevated midnight-blue surface, hairline black borders, soft `24px` curves, solitary 3D Earth render as the only chromatic element.
- brand: fictional brand name, product, and realistic English copy throughout; never use "Rally" or real trademarks; BEM naming.

## TOKENS
- light: dark-first and dark-only theme; `--bg-primary` (void) pairs with `--text-primary` (halo); still wire `.dark`, `@media (prefers-color-scheme: dark)`, and `localStorage` toggle.
- dark: `--color-void:#0d100d` (`--bg-primary` canvas); `--color-midnight-surface:#08102b` (`--bg-secondary` card); `--color-halo:#ffffff` (`--text-primary`); `--color-hairline:#000000` (`--border-default` borders/dividers); `--text-secondary:#b8bcc8`; `--text-success:#4ade80` (`--border-success`); `--text-error:#f87171` (`--border-error`).
- shape: `--spacing-20:20px`, `24px`, `32px`, `40px`, `48px`; `--radius-sm:12px`, `--radius-md:24px`, `--radius-lg:9999px`; `--shadow-sm:none`, `--shadow-md:none` (color lift only); max-width `720px` centered single-column cards; mobile collapse `<768px`; `--z-dropdown:10`, `--z-modal:50`, `--z-toast:100`.
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'TikTok Sans Variable', 'Inter', system-ui, sans-serif` (Google Fonts, Inter fallback); `--font-micro:system-ui, -apple-system, 'Segoe UI', sans-serif`; OpenType feature `"cv04"` enabled globally on body text.
- scale: `--text-caption:12px` lh `1.2`; `--text-body:24px` lh `1.4` ls `0.36px`; `--text-heading:32px` lh `1.1` ls `0.48px`.
- icons: Google Material Symbols via Google Fonts only (no inline SVGs or local icon files).

## COMPONENT OVERRIDES
- btn: `24px` radius, no shadow.
- card: farewell-style (`--color-midnight-surface:#08102b` bg, `1px` `--color-hairline:#000000` border, `24px` radius, `40px` padding, color-only elevation).

## SECTIONS
- header: none (no nav bar; wordmark lives in hero).
- hero: full-viewport void `#0d100d` canvas with full-height starfield; centered lowercase fictional wordmark (`12-16px` `system-ui`, white, `32px` top/bottom padding); `32px` TikTok Sans headline, `24px` body, single `24px`-radius CTA button.
- features: 3 Midnight Surface cards in flex row (column `<768px`), `1px` `#000000` border, `24px` radius, Material Icon + heading + body copy.
- how_it_works: 3 numbered steps in flex row (column `<768px`), icon + title + description.
- testimonials: 2-3 quote cards (`#08102b`, `1px` `#000000` border, `24px` radius), author name + role.
- pricing: 3 tiers in flex row (column `<768px`), price, feature list, CTA button; middle tier emphasized via hairline border accent (not color).
- faq: accordion (CSS-only or minimal JS), `#ffffff` Halo questions, `#b8bcc8` answers, `#000000` hairline dividers.
- cta: centered headline + button on `#0d100d` void canvas, `48px` vertical padding.
- footer: centered secondary links (Privacy, Terms, Contact), `12px` `system-ui`, `#000000` hairline top border; Material Symbols only if social icons needed.
- extra: starfield (sparse scattered white/light-blue low-opacity dots, random full-page distribution, decorative); bottom planet illustration (full-color 3D Earth CSS gradient circle or image placeholder with alt, centered, ~`50%` viewport width, bottom of page floating on void without container, sole chromatic element).

## DO / DONT
- do: restrict palette to Void `#0d100d`, Midnight `#08102b`, Halo `#ffffff`, plus 3D Earth; enable `"cv04"` OpenType feature; use positive tracking and `24px` curves.
- dont: no box-shadows, no UI gradients, no extra colors, no nav bar, no container around bottom planet; never use "Rally" or real trademarks.
