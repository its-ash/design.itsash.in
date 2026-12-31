# THEME: Cyanotype
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Prussian-blue monochrome photographic prints (era: 1842-present; Sir John Herschel process; Anna Atkins botanical cyanotypes); white silhouettes on deep blue, botanical/photogram subjects, antique handmade print-emulsion feel with soft photogram vignette bleed on `body`, cards, and nav
- brand: original fictional botanical cyanotype art & illustration atelier selling hand-coated, sun-exposed botanical prints and editions (e.g., "Prussian & Fern" or "The Sunprint Annex" spirit; never copy real brands); real English copy throughout

## TOKENS
- dark: native default (`localStorage` key `cyanotype-theme`, fallback `prefers-color-scheme`, default dark); `--bg-primary: #0d2c61`; `--bg-secondary: #123a7a`; `--surface-strong: #17458f`; `--border-default: #6f92d1`; `--text-primary: #eaf1ff`; `--text-secondary: #b6c9ec`; `--primary: #ffffff`; `--secondary: #a9c4f5`; `--bleed: rgba(255,255,255,0.10)`; `--text-success: #9fe8c6`; `--text-error: #ffb3a7`; `--border-success: rgba(159,232,198,0.55)`; `--border-error: rgba(255,179,167,0.55)`; `--emulsion-vignette: radial-gradient(120% 100% at 50% 0%, transparent 55%, rgba(0,0,0,0.28) 100%)`; `--botanical-border: 1px solid rgba(255,255,255,0.35)`; `--shadow-sm: 0 2px 6px rgba(0,0,0,0.30)`; `--shadow-md: 0 6px 16px rgba(0,0,0,0.34)`; `--shadow-lg: 0 12px 28px rgba(0,0,0,0.38)`
- light: "Faded Print" under `[data-theme="light"]`; `--bg-primary: #eaf1ff`; `--bg-secondary: #d9e4f7`; `--surface-strong: #c9d8f0`; `--text-primary: #0d2c61`; `--text-secondary: #3d5a8a`; `--primary: #17458f`; `--secondary: #123a7a`; `--border-default: #6f92d1`; `--bleed: rgba(13,44,97,0.08)`; `--text-success: #0f7a5c`; `--text-error: #b3261e`; `--border-success: rgba(15,122,92,0.55)`; `--border-error: rgba(179,38,30,0.55)`; `--emulsion-vignette: radial-gradient(120% 100% at 50% 0%, transparent 55%, rgba(13,44,97,0.14) 100%)`; `--botanical-border: 1px solid rgba(13,44,97,0.35)`; lighter `--shadow-*`; never `#ffffff` for light-mode bg (`#fefefe` only if near-white needed)
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 6px`, `--radius-pill: 999px`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`, `--spacing-gap: 16px`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables transforms, animations, and smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only: `--font-base: 'Cormorant Garamond', 'EB Garamond', Georgia, serif`; `--font-display: 'Cormorant Garamond', 'Playfair Display', serif`; `--font-mono: 'Courier Prime', ui-monospace, monospace` (for specimen captions, step numbers, prices, footer small print like handwritten antique plate annotations)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; `.btn` `font: 500 var(--text-base)/1 var(--font-base); letter-spacing: .03em`
- icons: Google Material Symbols (Filled) only, rendered as white silhouettes on deep blue (dark) / Prussian silhouettes on paper (light): `local_florist`, `grass`, `eco`, `spa`, `filter_vintage`, `water_drop`, `wb_sunny`, `check`, `check_circle`, `cancel`, `error`, `close`, `menu`, `dark_mode`, `light_mode`, `arrow_forward`, `star`, `mail`; antique paper/emulsion grain via CSS layered gradients/blend modes only (no inline SVGs, data-URI SVGs, image files, or emoji)

## COMPONENT OVERRIDES
- btn: `padding: var(--space-3) var(--space-6); border-radius: var(--radius-sm); background: var(--bleed); border: var(--botanical-border); box-shadow: var(--shadow-sm)`; hover `translateY(-1px)` + `--shadow-md` + `brightness(1.06)`; focus `outline: 2px solid var(--primary); outline-offset: 2px`; active `scale(0.97)`; disabled `opacity: .45; grayscale(0.6)`; `.btn--primary` (`background: var(--primary); color: var(--bg-primary); border-color: var(--primary)`), `.btn--secondary`, `.btn--danger` (distinct in both themes); `.btn--loading` border-based spinner ring
- card: `--bg-secondary`, `background-image: var(--emulsion-vignette)`, `border: var(--botanical-border)`, `--radius-lg`, `--shadow-md`, `padding: var(--space-6)`; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` `border-color: var(--primary)`; `.card--featured` (`--surface-strong`, badge, elevated shadow); `.card--skeleton`, `.card--empty`
- other: clean custom CSS only (explicit exception to Tailwind default; zero frameworks/utility soup); BEM only; `.input` `border-radius: var(--radius-sm); background: var(--bleed); border: var(--botanical-border)`, focus `border-color: var(--primary); box-shadow: 0 0 0 3px rgba(255,255,255,0.20)`; `.badge` inline-flex pill (`font-size: var(--text-xs); padding: .3em .8em; background: var(--bleed); border: var(--botanical-border)`); "Reserve Your Edition" modal triggered by pricing CTAs

## SECTIONS
- header: sticky `.nav` (`background: var(--bg-secondary); border-bottom: var(--botanical-border)`); brand wordmark; anchors (Features, Process, Editions, FAQ); theme toggle (`dark_mode`/`light_mode`); CTA scrolling to Final CTA; mobile hamburger panel at `--z-dropdown`
- hero: `h1` display headline ("Sunlight, pressed into Prussian blue." spirit), subcopy, `.badge`, 2 CTAs (`.btn--primary` -> `#pricing`, `.btn` -> `#process`), photogram composition (flex cluster of large white botanical Material Symbols at varying sizes/opacities over vignette + `--font-mono` specimen caption e.g. "Plate I - Papaver rhoeas, 1842")
- features: 3 cards e.g. Hand-Coated Emulsion (`water_drop`), Exposed by Sunlight (`wb_sunny`), Archival Botanical Plates (`local_florist`)
- how_it_works: 3 steps (Coat -> Expose -> Rinse & Reveal); `--font-mono` "Step 01/02/03" captions, connecting rule/border line, flex row -> column on mobile
- testimonials: 3 cards with quotes from curator, collector, illustrator; name + role in `--font-mono`; optional `star` icons
- pricing: 3 tiers e.g. Single Plate / Herbarium Set (`.card--featured` + badge) / Master Edition; mono prices, `check` lists; each CTA opens Reserve modal
- faq: 5-6 items (process, care, framing, shipping, commissions); CSS grid-rows or max-height accordion
- cta: display headline + newsletter `.input-group` (~900ms simulated submit) + `.btn--primary`
- footer: secondary links resolving to real in-page anchors (`#features`, `#process`, `#pricing`, `#faq`, `#contact`; no dead `#` links); social text/Material links; `--font-mono` copyright

## DO / DONT
- do: stay strictly in the Prussian-blue hue family across both dark (default) and light ("Faded Print") modes; use clean custom CSS with zero frameworks; validate both themes at 320px/640px/768px/1024px
- dont: use dead `#` links in footer; use Tailwind or inline/data-URI SVGs or image files; use `#ffffff` as light-mode page background
