# THEME: Atoms
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Obsidian monolith in candlelight; industrial precision, machined titanium under tungsten light; near-black canvas with a single warm champagne accent; flat, low-contrast, hairline borders only; static and placed, not kinetic.
- brand: Fictional brand, product, and realistic English copy; never use any real brand name, logo, trademark, or product name.

## TOKENS
- light: Dark-only theme (dark mode default and only theme; keep `.dark` class + `prefers-color-scheme` persistence toggle).
- dark: `--color-champagne-gold:#c8ad86` (`--primary`; accent headings, category tags, decorative borders only, used sparingly); `--color-candlelight-cream:#fff7dd` (`--text-primary`; primary text, hairline borders, icon strokes); `--color-obsidian-black:#000000` (`--bg-primary`, `--bg-secondary`; canvas, card surfaces, image backgrounds); `--color-ember-ash:#66635f` (`--text-secondary`; muted surface variation, secondary zones); `--border-default:rgba(255, 247, 221, 0.2)`; semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`. Light text on dark bg only; no `#ffffff` anywhere (`#fefefe` only if near-white strictly required).
- shape: `--radius-sm:4px`; `--radius-md:4px` (max 4px on rectangles/cards/buttons); `--radius-lg:100px` (tags/pills only); `--shadow-sm`, `--shadow-md` defined but unused (no shadows, glows, or blur); spacing 4/6/8/10/16/20/24/36/40/44/48/56/60/80px; compact rhythm 8-16px within elements, 80px between major sections; z-index `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard` for interactive state feedback only; zero animations on load.

## TYPOGRAPHY & ICONS
- fonts: `--font-base` bound to Switzer (Google Fonts substitute: Inter; also General Sans or Satoshi); weights 400 (body, headings), 500 (labels/tags).
- scale: `--text-caption`: 500 10px/1.2 +0.18px; `--text-body`: 400 14px/1.4 (no letter-spacing below 16px; -0.5px at 16px); `--text-heading`: 400 44px/1.13 -1.85px.
- icons: Google Material Symbols/Icons; render all icons and `->` arrow glyphs in `#fff7dd` or `#c8ad86`.

## COMPONENT OVERRIDES
- btn: Radius 4px; ghost text links use 12px 400 `#fff7dd` with inline `->` arrow, no underline, hover shifts to `#c8ad86`.
- card: `#000000` surface (sits flush on black canvas), 1px hairline border (`rgba(255,247,221,0.2)` or `#c8ad86`), 4px radius, 32px pad, no shadows/glows/blur.
- other: Category tag pill (100px radius, 1px `#c8ad86` border, transparent fill, 10px 500 `#c8ad86`, +0.18px tracking, pad 4px 10px); 1px hairline dividers.

## SECTIONS
- header: Fixed full-width `#000000` bar, pad 36px vertical / 40px horizontal; left fictional wordmark; right 3 links; `#66635f` allowed for secondary zones.
- hero: Vertical stack: centered geometric/pixelated logo mark (square tiles in `#c8ad86`, metallic texture, ~40% hero viewport height, no bg), centered 44px 400 `#fff7dd` headline (-1.85px tracking, 1.13 lh, max-width ~600px, 3 lines), single ghost text link (12px `#fff7dd`, inline `->` arrow, no underline, hover `#c8ad86`).
- features: 3-column card grid (`#000000`, 1px hairline border `#fff7dd` 20% or `#c8ad86`, 4px radius, 32px pad); centered ~120px tall logo area, 14px 500 `#fff7dd` name, 100px-radius `#c8ad86` tag pill, 12px description (`#fff7dd` 70% opacity), footer links row with 2px gaps and `->` glyphs.
- how_it_works: 3 steps; large left-aligned heading; each step has number/label, title, description separated by 1px hairline borders; 8-16px internal spacing, 80px section spacing.
- testimonials: Quote, author name, role cards (hairline border, 4px radius, no shadow).
- pricing: 3 tiers (name, price, feature list, CTA); one tier highlighted with `#c8ad86` border.
- faq: Accordion with hairline borders.
- cta: Centered headline + ghost link or button.
- footer: Secondary links, wordmark, minimal chrome.

## DO / DONT
- do: Use `#fff7dd` for all primary text and hairline borders on black; reserve `#c8ad86` exclusively for category tags, accent headings, decorative borders; apply tight negative display tracking; keep 4px radius on cards/btns and 100px on tags/pills only; separate with 1px hairlines; keep 8-16px internal / 80px section rhythm; render icons/arrows in `#fff7dd` or `#c8ad86`; if editing existing markup, stop and ask before adding markup or unrequested form/modal/utility JS.
- dont: No shadows, glows, or blur; no saturated colors beyond `#c8ad86` and never full-surface `#c8ad86` fill; no `#ffffff` text; no background fills on cards/sections; no radius >4px on rectangles; no letter-spacing on body text; no color/position/scale animations on load.
