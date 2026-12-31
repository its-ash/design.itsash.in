# THEME: Switch-Lit
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial brutalist; inked black-hairline grid on warm Manuscript Cream paper with highlighter-lime, cornflower, and spring-green accent fills
- brand: invent fictional brand name, product, and English copy; never use real brand names, logos, trademarks, or product names

## TOKENS
- light: permanent light surface (explicit exception to `common.md`: NO dark mode toggle and NO `prefers-color-scheme: dark` overrides); `--color-manuscript-cream:#f9f9f7` (canvas), `--color-press-black:#000000` (ink/borders), `--color-sage-border:#d2ddd2`, `--color-mist-green:#dee5dd` (placeholder), `--color-paper-shadow:#edf0e9` (button hover), `--color-smoke:#c7c7c6`, `--color-highlighter-lime:#edfe5e`, `--color-cornflower-wash:#bed4fb`, `--color-spring-green:#31e992`
- dark: NONE (cream `#f9f9f7` must never invert; dark text on light backgrounds only)
- shape: single max-width 1200px centered column (full-width nav/footer bars), 80px section gaps divided by 1px `#000000` hairlines; 2-3 col grids with 20px gutters and 20px pad; `--spacing-5` through `--spacing-160`; `--radius-sm:3px`, `--radius-md:6px` (buttons, inputs, tags), `--radius-lg:12px` (cards), `--radius-pill:24px` (pill buttons); `--shadow-sm:rgba(0,0,0,0.2) 0px 2px 6px 0px` (standard cards/outlined buttons stay flat, no shadow)
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:ease`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (body/UI, ABCArizonaSans role; Inter Bold for subheadings/ABCArizonaMixVariable role); `'Playfair Display'` or `'Fraunces'` (flared serif section headings, ABCArizonaFlare role); `'Oswald'` or `'Anton'` (heavy display, ABCCameraHeavy role)
- scale: `--text-caption`:11px/1/0.363px; `--text-body`:15px/1.18/0.6px (0.04em tracking); `--text-body-lg`:18px/1.27/1.206px (0.067em tracking); `--text-subheading`:20px/1.15/0.5px (weight 700, 0.025em); `--text-heading-sm`:28px/1.07/-0.056px; `--text-heading`:57px/1.04/0.114px (flared serif 300-400); `--text-display`:68px/0.74/-0.068px (heavy display 64-68px / 700 / lh 0.74)
- icons: Google Material Symbols

## COMPONENT OVERRIDES
- btn: Outlined (transparent, 1px `#000000` border, 6px radius, 12px/20px pad, Inter 13-15px 500 tracking 0.04em, `#edf0e9` hover, no shadow); Accent Filled (`#edfe5e` or `#bed4fb` fill, 1px `#000000` border, `#000000` text); Pill (24px radius, 29px horizontal pad, 1px `#000000` border); Ghost Text (no border/fill, underline hover)
- card: Bordered Card (`#f9f9f7` fill, 1-2px `#000000` border, 12px radius, 20px pad, no shadow); Accent Card (`#edfe5e`/`#bed4fb`/`#31e992` fill, `#000000` border, 12px radius, 20px pad)
- other: Tag/Chip 11px/700, 0.067em tracking, uppercase, 6px radius, 6-8px pad; Input `#f9f9f7` fill, 1px `#000000` border, 6px radius, `#dee5dd` placeholder, focus thickens border to 2px

## SECTIONS
- header: full-width `#f9f9f7`, 1px `#000000` bottom border (96px hairline); wordmark left (Inter 15px 700), links right (Inter 13px 500, 23px gap, active 1px `#000000` underline)
- hero: no background/image; heavy display 64-68px / 700 / lh 0.74 left-aligned within 1200px, followed by 18px / 400 / 1.27 / 0.067em body paragraph max 65ch
- features: 3 cards (2-3 col desktop, 20px gutter, 20px pad), flared serif 57px heading, 1px `#000000` section hairline
- how_it_works: 3 steps, left-aligned 15-18px copy with positive tracking 0.04-0.067em
- testimonials: Bordered/Accent cards separated by 1px `#000000` section hairlines
- pricing: 3 tiers using Bordered + `#edfe5e`/`#bed4fb`/`#31e992` Accent Cards with `#000000` borders
- faq: cream hairline-bordered accordion rows
- cta: flared serif/display heading + Accent Filled or Outlined Pill CTA
- footer: full-width `#f9f9f7`, 1px `#000000` top hairline, multi-column Inter 13px link grid, 20px column gap

## DO / DONT
- do: keep permanent `#f9f9f7` Manuscript Cream light theme (explicit no-dark-mode exception); separate sections with 1px `#000000` hairlines and 80px gaps; apply tight 0.74 leading on display and positive 0.04-0.067em tracking on body copy
- dont: never implement a dark mode toggle or `prefers-color-scheme: dark` overrides; never add drop shadows to bordered cards or outlined buttons; never add hero background images
