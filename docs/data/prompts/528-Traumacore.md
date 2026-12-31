# THEME: Traumacore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Traumacore (2020-present); childlike imagery (pastel stickers) colliding with heavy, emotionally raw text and faded nostalgic photos; tasteful, non-exploitative English copy
- brand: original English copy across all 8 sections; both light and dark modes (`@media (prefers-color-scheme: dark)` + `.dark` class, `localStorage` persistence, nav toggle with `aria-pressed`/`aria-label`)

## TOKENS
- light: `:root`; `--color-bg: #f5e1ea`; `--color-surface: #fdf3f7`; `--color-surface-strong: #efd0de`; `--color-border: #1a1a1a`; `--color-text: #1a1a1a`; `--color-text-muted: #6b5560`; `--color-primary: #ff4d6d`; `--color-accent: #9ec9e8`; `--color-sticker: #fff27a`; near-white `#fefefe` (never `#ffffff`); `--text-success` and `--text-error` defined for feedback
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; deep muted plum/charcoal backgrounds (`#1f1418`, `#2a1b22`), darkened pastel surfaces, text `#f5e1ea`; keep `--color-primary: #ff4d6d` and `--color-sticker: #fff27a` adjusted for AA contrast
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 6px`; `--radius-pill: 999px`; zero-blur hard offset shadows `--shadow-sm: 2px 2px 0 #1a1a1a`, `--shadow-md: 4px 4px 0 #1a1a1a`, `--shadow-lg: 6px 6px 0 #1a1a1a`; `--scrawl-border: 3px solid #1a1a1a`; `--faded-photo: sepia(0.15) contrast(0.92) brightness(1.04) saturate(1.1)`; `--space-*` scale `4-96px`
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast: .15s`; `--transition-normal: .3s`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-sans: 'Comic Neue'`; `--font-display: 'Permanent Marker'` (hero headings, section titles)
- scale: fluid sizing; slightly distressed `Permanent Marker` display headings paired with `Comic Neue` body
- icons: Google Material Symbols; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`; `--scrawl-border` + `--shadow-sm`; hover `translate(-1px,-1px)` + `--shadow-md`; focus `outline: 3px solid var(--color-accent); outline-offset: 2px`; active `translate(1px,1px)` + `box-shadow: none`; `.btn-danger` distinct in both themes
- card: `.card` (`--color-surface`, `--scrawl-border`, `--shadow-md`, `--radius-lg`, `--faded-photo` filter on imagery); hover `translateY(-2px)` / `--shadow-lg`; sticker accents `.badge` (`--radius-pill`, `--color-sticker` fill, `rotate(-3deg)`) for childlike labels
- other: Tailwind CSS or `@layer`/`@apply` mapped to tokens; single consistent convention (BEM or `.btn`/`.card`/`.badge`/`.input`/`.nav`); modal for FAQ answers or pricing details (CSS open/close, focus trap, `Esc`/overlay close)

## SECTIONS
- header: nav with dark mode toggle (`aria-pressed`, `aria-label`, `localStorage`)
- hero: distressed `Permanent Marker` headline with emotionally raw English copy juxtaposed with pastel `.badge` sticker accents and `--faded-photo` nostalgic imagery
- features: 3 `.card`s with sticker `.badge` accents
- how_it_works: 3 steps
- testimonials: `.card`s with `--faded-photo` imagery and sticker `.badge`s
- pricing: 3 `.card` tiers with optional detail modal
- faq: accordion (`aria-expanded`, `aria-controls`) and/or modal answer view
- cta: newsletter `.input` group with full states + `aria-live` feedback
- footer: secondary links

## DO / DONT
- do: use zero-blur offset shadows (`2px/4px/6px 0 #1a1a1a`) and `3px solid #1a1a1a` scrawl borders; validate AA contrast in both pastel light and plum dark modes; keep copy tasteful and non-exploitative
- dont: add blur to card/button box-shadows; use `#ffffff` instead of `#fefefe`; use inline SVGs or mix naming conventions
