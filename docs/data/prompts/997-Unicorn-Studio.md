# THEME: Unicorn Studio Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-only atmospheric studio aesthetic; deep Void surfaces, muted cool-neutral hairlines, monochrome typography with luminous Lavender/Iris radial aurora
- brand: fictional creative/design SaaS brand; invent original brand name, product, and English copy; never use "Unicorn Studio", its logo, trademarks, or product names; no lorem-ipsum where real copy is supplied

## TOKENS
- light: none (dark mode is default and only theme; still include theme toggle with `aria-pressed`/`aria-label` + `localStorage` fallback to `prefers-color-scheme`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--color-void: #08080a`; `--color-charcoal: #0d0d12`; `--color-graphite: #17171c`; `--color-slate: #25252d`; `--color-iron: #31313a`; `--color-ash: #62626f`; `--color-fog: #8b8e9c`; `--color-pearl: #aeaac0`; `--color-chalk: #dad7de`; `--color-lavender-beam: #ab8ff1`; `--color-iris-glow: #8960f0`; `--color-webgl-aurora: radial-gradient(circle, rgb(142, 108, 228), rgb(114, 79, 201))`; `--text-success`, `--text-error`
- shape: Tailwind CSS (`@layer`/`@apply`) mapped to CSS vars; spacing `--spacing-5` through `--spacing-118`, section header stack spacing `40-60px`; radius `--radius-sm: 3px`, `--radius-md: 3px`, `--radius-lg: 10px`; shadows `--shadow-sm`, `--shadow-sm-2`, `--shadow-subtle`
- motion: `transition: var(--transition-normal)` on all state changes; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-overused-grotesk`: Inter Tight (Google Fonts, Overused Grotesk substitute); `--font-sprat`: Migra (Sprat substitute); `--font-apple-system`: Inter, `-apple-system, system-ui`
- scale: `--text-caption`, `--text-body`, `--text-subheading`, `--text-heading-sm`, `--text-heading`, `--text-heading-lg`, `--text-display`; Hero headline `64px` Overused Grotesk 400 `#dad7de`, tracking `-4.03px`, leading `0.99`; Section header stack `48-64px` `#dad7de` heading, `18px` `#8b8e9c` subheading; Feature heading `32px` Overused Grotesk 400 `#dad7de`, tracking `-1.28px`; Subheadline `18px` system 400 `#aeaac0`, leading `1.4`; Body `16px` system `#aeaac0`, leading `1.4`; Eyebrow/logo-strip label `13px` system; Button/input `14px` system
- icons: Google Material Symbols (outlined, never filled, `1-1.5px` stroke, mono only); `#8b8e9c` default, `#aeaac0` hover/active; forbid inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: Primary filled: `#dad7de` bg, `#08080a` text, `3px` radius, `8px 14px` padding, system `14px` 500, `box-shadow: #31313a 0 -1px 0 0`; Ghost outlined: transparent, `1px #8b8e9c` border, `#aeaac0` text, `3px` radius, `6px 12px` padding
- card: `#17171c` fill, `1px` border `#aeaac0` at `0.3` opacity, `10px` radius, `30px` padding; hover `translateY(-2px)`
- other: Input: `#17171c` bg, `1px #8b8e9c` border, `3px` radius, `14px` system, `#62626f` placeholder, focus border `#ab8ff1`; Announcement pill: `#08080a` fill, `1px` border `#aeaac0` at `0.4` opacity, `3px` radius, `5px 10px` padding, `13px` system 500 `#aeaac0`, leading `4px` `#ab8ff1` dot; Chromatic links: `#aeaac0` text with `1px` bottom border in `#ab8ff1` or `#8960f0`

## SECTIONS
- header: transparent on `#08080a`, `~16px` vertical padding, `19px` gaps; logo glyph + wordmark (`#aeaac0`); links (Inspiration, Resources, Pricing) in `#aeaac0`; filled Sign up button + ghost Login button
- hero: full-bleed `#08080a` canvas, centered `--color-webgl-aurora` bleeding from lower-center; announcement eyebrow pill (`#ab8ff1` dot); `64px` `#dad7de` headline (`-4.03px` tracking, `0.99` leading); `18px` `#aeaac0` subheadline; primary filled button
- features: 3 cards in responsive flex row (`#17171c`, `10px` radius, `30px` padding); `32px` `#dad7de` heading (`-1.28px` tracking), `16px` `#aeaac0` body, optional `#ab8ff1` underline on inline links
- how_it_works: 3 steps, centered stack, Overused Grotesk headings, system body, `40-60px` spacing
- testimonials: monochrome `#17171c` cards with quote, author, role
- pricing: 3 tier cards with price, features list, CTA; middle tier elevated (`#25252d`)
- faq: keyboard-accessible accordion, `aria-expanded`
- cta: centered section header stack (`40-60px` spacing) + primary filled button
- footer: monochrome secondary links in muted `#62626f` text
- extra: Social proof logo strip: full-width band, centered "Loved by designers at" label (`13px` `#62626f`), horizontal row of monochrome `#62626f` logos, `19px` gaps (no colored logos)

## DO / DONT
- do: maintain `#08080a`/`#17171c` monochrome surfaces with `#ab8ff1`/`#8960f0` limited to aurora, announcement dot, focus borders, and chromatic link underlines; use Tailwind `@layer`/`@apply` mapped to CSS vars
- dont: never use "Unicorn Studio" or its marks; never use filled icons or colored social-proof logos; never use inline SVGs or local icon files
