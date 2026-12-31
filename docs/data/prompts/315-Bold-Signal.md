# THEME: Bold Signal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Modern Bold; confident, bold, modern, high-impact dark design; dark gradient body, orange focal card, large `01`-`07` section numbers, breadcrumb navigation, precise grid-based layout.
- brand: "Bold Signal"; confident, high-impact English marketing copy; zero lorem ipsum.

## TOKENS
- light: `@media (prefers-color-scheme: light)` and/or `.light`; `--bg-primary` / `--bg-secondary` near-white (`#fefefe`, never `#ffffff`); `--text-primary: #1a1a1a`; preserve `#FF5722` bg with `#1a1a1a` text on `.card-accent`; WCAG contrast in both modes.
- dark: default `:root`; `--primary: #FF5722`; `--secondary: #2d2d2d`; `--bg-primary: #1a1a1a`; `--bg-secondary: #2d2d2d`; `--text-primary: #fefefe`; `--text-secondary: #888888`; `--card-accent-bg: #FF5722`; `--card-accent-text: #1a1a1a` (always dark text on orange, never white on orange); `--bg-gradient: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 50%, #1a1a1a 100%)` on `body`; `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`.
- shape: `--radius-sm`; `--radius-md`; `--radius-lg`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`; CSS Grid for card/step/pricing grids + Flexbox with `align-items: center`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms` (all hover transitions use 250ms); `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo Black` (`--font-display`, headings/display) + `Space Grotesk` (`--font-base`, body) via `<link>`.
- scale: `.section-number { font-size: 6rem; font-weight: 900; font-family: var(--font-display); opacity: 0.15; }` top-left on major sections (`01` through `07` in DOM order).
- icons: Google Material Symbols only; zero inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`--primary` `#FF5722` bg, dark text `#1a1a1a`); `.btn-danger`; 250ms hover brightness/shadow transition.
- card: `.card` (`--bg-secondary`, subtle borders, 250ms `translateY(-2px)` + shadow hover); `.card-accent` (`background: #FF5722; color: #1a1a1a`) for Hero focal centerpiece card and recommended middle pricing tier.
- other: `.breadcrumb` nav items (active full opacity; inactive `opacity: 0.5`, full opacity on hover/focus with 250ms transition); optional CSS-animated plan-details modal (opening/open/loading/success-error/closing); Tailwind `@layer`/`@apply` or consistent generic classes (`.btn`, `.card`, `.card-accent`, `.section-number`, `.breadcrumb`, `.input-group`).

## SECTIONS
- header: nav with `.breadcrumb` (active/inactive opacity states) + theme toggle (`aria-pressed`, `aria-label`, `localStorage` -> `prefers-color-scheme`).
- hero: `Archivo Black` display headline + `.card-accent` (`#FF5722` bg / `#1a1a1a` text) focal centerpiece + CTAs.
- features: `.section-number` + 3-card CSS Grid (250ms hover).
- how_it_works: `.section-number` + 3-step CSS Grid.
- testimonials: `.section-number` + quote cards.
- pricing: `.section-number` + 3-tier grid; middle tier visually elevated (`.card-accent` or accent border) as recommended plan; optional plan-details modal.
- faq: `.section-number` + FAQ items (optional FAQ search `.input-group`).
- cta: `.section-number` + final CTA / newsletter `.input-group`.
- footer: secondary links + newsletter `.input-group` if not in CTA.

## DO / DONT
- do: enforce `#1a1a1a` text on `#FF5722` surfaces in both dark and light modes; use 250ms on all hover transitions; number sections `01` to `07` top-left.
- dont: put white text on `#FF5722` orange; use `#ffffff` in light mode; mix BEM and utility conventions.
