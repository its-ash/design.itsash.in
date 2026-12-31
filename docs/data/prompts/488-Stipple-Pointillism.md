# THEME: Stipple / Pointillism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: WSJ "hedcut" editorial dotwork & Seurat pointillism; tone built from variable-density dots, fine dotwork, refined, tactile, print/engraving heritage.
- brand: Editorial print/engraving voice in publication-quality English; zero lorem ipsum.

## TOKENS
- light: `--color-bg:#f7f5ef` (`--bg-primary`); `--color-surface:#fefefe` (`--bg-secondary`, near-white override of `#ffffff`); `--color-surface-strong:#ece8dc`; `--color-border:#cfc9b8` (`--border-default`); `--color-text:#1e1c17` (`--text-primary`); `--color-text-muted:#5e594c` (`--text-secondary`); `--color-primary:#2b2620` (`--primary`); `--color-accent:#a1361c` (`--secondary`); `--color-dot:#1e1c17`; WCAG AA `--text-success`/`--border-success`/`--text-error`/`--border-error`; `--stipple-fine:radial-gradient(circle,var(--color-dot) 0.6px,transparent 0.6px)` (`4px 4px`); `--stipple-coarse:radial-gradient(circle,var(--color-dot) 1px,transparent 1px)` (`7px 7px`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--color-bg:#16140f`; `--color-surface:#1e1b15`; `--color-surface-strong:#26221a`; `--color-border:#453f33`; `--color-text:#f2efe4`; `--color-text-muted:#a39c8a`; `--color-accent:#d1603f` (validate >=4.5:1 text); `--color-dot:#f2efe4`; switch light `multiply` stipples to `screen`/`soft-light` or lower opacity; invert ink/cream on `.btn--primary` & `.badge`
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px`; `--radius-pill:999px`; `--shadow-sm:0 1px 2px rgba(30,28,23,0.10)`; `--shadow-md:0 3px 10px rgba(30,28,23,0.12)`; `--shadow-lg:0 10px 24px rgba(30,28,23,0.16)`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px` (`--spacing-gap`); `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (`--font-display`); `Source Serif 4` (`--font-sans`/`--font-base`, `Georgia` fallback only, never primary); `Courier Prime` (`--font-mono`, `ui-monospace, monospace`)
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `person`); zero inline SVG or local icon files

## COMPONENT OVERRIDES
- btn: 700-weight serif, 1.5px solid ink border, `--radius-md`, `--shadow-sm`; hover `--shadow-md`; `:focus-visible` 2px `--color-accent` outline offset 2px; `.btn--primary` ink fill + bg text; `.btn--danger` distinct in both themes
- card: `--color-surface` bg, `--radius-lg`, `--shadow-md`, 1px border, `::after` `--stipple-coarse` overlay at `opacity:0.06` (hedcut texture); `.card--skeleton` shimmer; empty state
- other: `.nav` flex `align-items:center`, `--stipple-fine` over `--color-surface` (`background-blend-mode:multiply` in light), 1px bottom border; `.input` 1.5px border, `--radius-sm`, `:focus` `--color-accent` border + 3px `color-mix` accent ring, `.input--valid`/`.input--invalid` + `.field`; `.badge` pill, `--stipple-fine` over ink fill (`background-blend-mode:screen`)

## SECTIONS
- header: sticky stipple `.nav`, wordmark, anchor links to all sections, `<button>` theme toggle (`aria-pressed`/`aria-label`), primary CTA; `scroll-padding-top` offset
- hero: display headline, subcopy, primary + secondary CTAs, CSS-only stipple emblem/medallion (`radial-gradient` dither, zero images), optional `.badge`
- features: 3 `.card` items (Material Symbol icon, title, copy)
- how_it_works: 3 steps with `--font-mono` `01`/`02`/`03`, visually connected, column stack on mobile
- testimonials: 3 quote cards; CSS stipple medallion avatars (dither + Material Symbol `person`), never raster images
- pricing: 3 tiers; `.pricing__tier--featured` distinguished by `.badge` + border + elevation (comment `align-items:stretch` if equal-height); CTAs demo loading -> success via `aria-live`
- faq: 5-6 Q&As; `.faq__item` `<button aria-expanded>` + `aria-controls` region, CSS animated, keyboard operable
- cta: stipple-textured panel + email signup form (client-side validation, loading, `aria-live="polite"`)
- footer: grouped links (Product, Company, Resources, Legal), current-year copyright, small print

## DO / DONT
- do: keep stipple dither opacity <=0.08 over text areas and verify AA contrast; use custom BEM CSS (Tailwind only via `@layer`/`@apply` mapped to vars)
- dont: use any raster images; use `#ffffff` pure white; set `Georgia` as primary font; expand `script.js` beyond theme toggle, FAQ, form validation, pricing CTA demo, and footer year
