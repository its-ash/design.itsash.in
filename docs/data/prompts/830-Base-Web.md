# THEME: Base Web
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Uber's open-source Base Web design system (2018-present); neutral, functional, flat-platform mobility-app roots, highly themeable primitives; ONE signature trait: the "seam" (`--seam`, 3px solid underline marking ONLY active/focus states, never decoration)
- brand: Confident, functional, utilitarian English copy marketing Base Web to developers; testimonials MUST use clearly fictional personas (name + role, e.g., "Design Systems Lead"); never imply real companies; no lorem ipsum

## TOKENS
- light: Authoritative baseline (`#ffffff` explicitly permitted over `#fefefe` rule): `--color-bg` (`--bg-primary`): `#ffffff`; `--color-surface`: `#ffffff`; `--color-surface-strong` (`--bg-secondary`): `#f6f6f6`; `--color-border` (`--border-default`): `#e2e2e2`; `--color-text` (`--text-primary`): `#000000`; `--color-text-muted` (`--text-secondary`): `#5e5e5e`; `--color-primary` (`--primary`): `#276ef1`; `--color-accent` (`--secondary`): `#06c167`; `--seam: var(--color-primary)`; `--seam-underline: 3px solid var(--seam)`; promote baseline hardcoded hover (`#ececec`), active (`#e2e2e2`), badge (`#e8f0fe` -> `--tint-primary`), ring (`rgba(39,110,241,.18)`), focus halo (`var(--color-surface)` instead of `#fff`) + AA green/red success/error tokens to named variables
- dark: Mandatory `.dark`/`[data-theme="dark"]` & `@media (prefers-color-scheme: dark)` fallback: bg `#121212`, surface `#17171a`, surface-strong `#1f1f24`, border `#383838`, text `#ffffff`, muted `#9b9b9b`; lightened primary `#4d84f3` & accent `#0fd06f` (tuned for AA), plus dark hover/active/tint/ring/success/error tokens; `localStorage` key `baseweb-theme`
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 12px`, `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,.08)`, `--shadow-md: 0 4px 12px rgba(0,0,0,.1)`, `--shadow-lg: 0 10px 24px rgba(0,0,0,.12)`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96), `--spacing-gap`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.2, 0, 0, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` & `Roboto Mono`; `--font-sans`/`--font-display`: `'Uber Move', 'Inter', 'Helvetica Neue', Arial, sans-serif`; `--font-mono`: `'Uber Mono', 'Roboto Mono', ui-monospace, monospace`
- scale: `--text-xs: .75rem`, `--text-sm: .875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; Hero `clamp()` `--text-4xl` -> `--text-5xl`
- icons: Google Material Symbols Outlined (`.material-symbols-outlined`): `check_circle`, `dark_mode`, `light_mode`, `person`, `check`, `expand_more`, `inbox`, `error`, `close`, `progress`

## COMPONENT OVERRIDES
- btn: 600 weight `--text-sm`, `--space-3`/`--space-6` padding, `--radius-md`, surface-strong bg + border; `.btn--primary` primary bg, white text, `box-shadow: 0 -3px 0 0 var(--color-accent) inset` seam accent; active `scale(0.97)` + pressed bg; focus halo `var(--color-surface)`; `.btn--danger` distinct in both themes
- card: `--color-surface` bg, `1px` `--border-default`, `--radius-lg`, `--shadow-md`, `--space-6` padding; hover `--shadow-lg` + `translateY(-2px)`; focus-within `--color-primary` border; `.card--skeleton` shimmer on Testimonials; `.card--empty` (`inbox`)
- other: Custom CSS class system in `style.css` (Tailwind allowed for layout utilities only bound to CSS vars); `.input` full width, `1px` border + `--seam-underline` bottom, focus primary border + soft ring; `.badge` pill, `--tint-primary`; `.toast` bottom `--z-toast` (`role="status"`)

## SECTIONS
- header: Sticky `.nav` ("Base Web" logo, links, theme toggle, primary CTA); scroll-spy sets `aria-current="true"` for 3px `--seam-underline`; header gains shadow on scroll; hamburger `<768px`
- hero: Eyebrow `.badge`, fluid `h1`, muted subcopy, primary + neutral CTAs, flat composition with `--space-*` rhythm, plus interactive Theming "Seam" Demo (radiogroup swatches: Primary Blue `#276ef1`, Accent Green `#06c167`, + 2-3 presets toggling CSS preset classes `.demo--sea`, `.demo--forest` updating demo input seam, primary button, and badge without inline styles)
- features: 3 `.card`s (row -> 1 col), Material icon in `--color-surface-strong` tile, title, description
- how_it_works: 3 numbered markers carrying `--seam-underline`, step titles, connecting hairline borders
- testimonials: 3 fictional quote cards, CSS initials or `person` icon avatar, 300-600ms simulated `.card--skeleton` load with `aria-busy`
- pricing: Monthly/annual segmented toggle (`aria-pressed`, `aria-live`), 3 tiers; middle featured with "Most popular" `.badge`, primary border + seam, primary CTA; `check` feature lists
- faq: 5-6 substantive Q&As with `<button aria-expanded aria-controls>` (or upgraded `<details>`) + rotating `expand_more`
- cta: Full-bleed `--color-surface-strong` band, headline, email form with blur+submit validation -> loading -> success + toast
- footer: Grouped columns (Product / Docs / Company), Material social icons as links, copyright, back-to-top link

## DO / DONT
- do: Keep `#ffffff` for `--color-bg`/`--color-surface`; tokenize all baseline hardcoded states (`#ececec`, `#e2e2e2`, `#e8f0fe`, `rgba(39,110,241,.18)`, `#fff`) with dark counterparts
- dont: Decorative 3px seam underlines (active/focus states only), inline styles in JS swatch demo, `alert()`, real company endorsements, external assets/inline SVGs
