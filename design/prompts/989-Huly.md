# THEME: Huly Cosmic Workspace
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cosmic workspace; near-black canvas, layered graphite surfaces, narrow violet-to-amber aurora beam, electric iris primary actions with ember pulse punctuation, alternating dark product and light editorial bands
- brand: fictional brand, product, logo concept, and English copy; NEVER use "Huly", its logo, trademarks, or product names in copy, assets, alt text, or metadata

## TOKENS
- light: `--color-obsidian-canvas: #303236`; `--color-void: #090a0c` (near-black canvas); `--color-charcoal-card: #111111` (dark card); `--color-slate-edge: #4a4b50`; `--color-iron-veil: #6b6c6d`; `--color-smoke: #95979e`; `--color-ash: #a9a9aa`; `--color-frost: #d1d1d1`; `--color-linen: #e5e5e7` (editorial light surface); `--color-snow: #fefefe` (default near-white light bg; `#ffffff` only where light-section canvas specifically calls for it); `--color-electric-iris: #5683da` (primary action); `--color-ember-pulse: #ff8964` (warm punctuation); `--color-molasses: #5a250a`; semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; seamless bg/text switching with paired contrast; never blend dark/light modes inside one component
- shape: max-width `1200px` below full-bleed hero; section gap `96px`; card padding `24px`; element gap `12px`; radii: inputs `4px`, cards `12px`, panels `30px`, buttons/tags/pills `9999px`; `--radius-sm/md/lg`, `--shadow-sm/md/xl/subtle` (avoid drop shadows on dark cards; use borders, color contrast, and sparse low-opacity radial card glows); `--spacing-gap`, `--z-dropdown/modal/toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-2px)`; btn active `scale(0.97)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Google Fonts `Inter` (functional UI/body/nav/anything `<22px`); `--font-display`: Google Fonts `Sora` or `General Sans` (display/hero moments `28px+` only)
- scale: `--text-caption`, `--text-body`, `--text-body-lg`, `--text-subheading`, `--text-heading-sm`, `--text-heading`, `--text-display-sm`, `--text-display`; never use `--font-display` below `22px`
- icons: Google Material Symbols (`<link>`); monochrome line icons only; zero inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `9999px` pill geometry; variants: Primary Pill (`#5683da` Electric Iris), Ghost Pill, White Pill, Danger
- card: `12px` radius (`30px` panels), border + contrast elevation on dark (`#111111` / `#4a4b50`), no drop shadows on dark cards, optional low-opacity radial glow; variants: Feature Card, MetaBrain Card, Product Screenshot Frame, Kanban/Inbox preview cards
- other: `4px` input radius; violet-to-amber aurora gradient applied once per page as a narrow vertical or radial beam, never a full background fill

## SECTIONS
- header: nav bar (`Inter` UI font, pill CTA)
- hero: full-bleed dark `#090a0c` canvas with narrow aurora beam, `--font-display` headline, supporting copy, primary CTA, secondary CTA, and Product Screenshot Frame
- features: 3 cards (Feature / MetaBrain / Kanban-Inbox preview cards)
- how_it_works: 3 steps
- testimonials: testimonial cards
- pricing: 3 tiers
- faq: Q&A section
- cta: final CTA band
- footer: secondary links

## DO / DONT
- do: `#5683da` Electric Iris primary action, `#ff8964` Ember Pulse warm punctuation; `9999px` pills, `12px` cards, `4px` inputs, `30px` panels; reserve `--font-display` for `28px+`; use aurora gradient once per page as narrow vertical/radial beam; alternate dark product (`#090a0c`/`#303236`) and light editorial (`#fefefe`/`#e5e5e7`) sections with `96px` gaps; use borders/contrast for dark card elevation and sparse low-opacity radial glows; monochrome line icons only; English copy only
- dont: never use `--font-display` for body, nav, or `<22px`; never use aurora as a full background fill; avoid drop shadows on dark cards; never blend light/dark modes in one component; don't default light bg to `#ffffff` except where light canvas specifically requires it
