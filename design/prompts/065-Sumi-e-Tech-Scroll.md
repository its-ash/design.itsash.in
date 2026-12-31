# THEME: Sumi-e Tech Scroll
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Traditional/Modern East Asian fusion; sumi-e ink wash painting meets isometric technical diagrams, aged rice paper grain, ink bleed effects, bold red seal accent; vertical hand-scroll painting flow
- brand: English copy throughout framing features as "brushstrokes" of engineering and steps as a scroll journey; single consistent naming convention (BEM or fixed utility set: `.btn`, `.card`, `.input-group`, `.section-title`, `.ink-divider`)

## TOKENS
- light: `--primary: #8A1C15` (red seal accent, max ~10% visual surface area); `--secondary: #808080` (wash grey); `--bg-primary: #F4F1E8` (paper cream; never pure white, `#fefefe` only if near-white needed); `--bg-secondary`; `--text-primary: #0D0D0D`; `--text-secondary`; `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`; `--ink-black: #000000` (sumi-e ink elements)
- dark: mandatory night-ink exception under `@media (prefers-color-scheme: dark)` and `.dark` (`localStorage` + visible toggle): deep charcoal `--bg-primary` in `#121212`-range (not pure black), `#F4F1E8` cream text, `#8A1C15` red accent (lighten to `#B33A2E`-range if contrast fails); keep rice-paper texture layered over dark base
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md` soft and diffuse evoking ink bleeding into paper (no hard drop shadows); `border-left: 5px solid #8A1C15` on key content blocks + low-opacity ink-black edges elsewhere; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `prefers-reduced-motion` disables transforms, shimmer, and ink animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Noto Serif JP` bound to `--font-base` (primary typeface); optional clean sans (`Noto Sans JP` or `Inter`) bound to `--font-accent` for isometric diagram labels and UI micro-copy
- scale: serif-led scroll hierarchy paired with crisp technical sans diagram micro-copy
- icons: Google Material Symbols/Icons exclusively (no inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: `.btn-primary` (red seal `#8A1C15` bg, cream `#F4F1E8` text), `.btn-outline`, `.btn-danger` (distinct in both themes)
- card: `--bg-secondary` surface, subtle ink borders, soft diffuse elevation, hover `translateY(-2px)`; feature cards carry `border-left: 5px solid #8A1C15`; recommended pricing tier has red seal border + CSS seal stamp badge in both themes
- other: `.ink-divider` subtle vertical ink divider lines between sections; red seal stamp element (square `#8A1C15` block with rounded corners containing a Material Symbol, pure CSS); body rice paper texture `background-image: url('https://www.transparenttextures.com/patterns/rice-paper.png')` over `background-color: #F4F1E8` (or dark base in dark mode)

## SECTIONS
- header: theme toggle control (`aria-pressed`, `aria-label`) + scroll navigation
- hero: CSS-drawn isometric blueprint details (`aria-hidden`, transformed grid planes and thin-line diagrams via borders + `transform: rotateX/rotateY/rotateZ`), layered CSS gradient ink-wash mountain silhouettes, `#8A1C15` red seal CTA + decorative stamp block
- features: 3 cards with `border-left: 5px solid #8A1C15`, framed as engineering "brushstrokes"
- how_it_works: 3 steps as a scroll journey decorated with CSS isometric tech elements (`aria-hidden`, non-blocking, zero overflow)
- testimonials: 3 cards in `--bg-secondary` with subtle ink borders and soft diffuse ink-bleed shadows
- pricing: 3 tiers; recommended tier visually distinct with red seal border + CSS seal stamp badge in both themes; per-tier CTAs
- faq: accessible accordion with `border-left: 5px solid #8A1C15` items and rotating Material Symbol chevron
- cta: final scroll capture with `.input-group` email/newsletter form + red seal primary submit
- footer: secondary navigation links (About, Contact, Privacy, Terms, Social) with visible focus/hover states

## DO / DONT
- do: cap `#8A1C15` red to ~10% visual surface area (seal accent, never full background); mark decorative CSS isometric diagrams `aria-hidden="true"` without overflow; use soft diffuse ink-bleed shadows
- dont: do not use `#ffffff` as page background (use `#F4F1E8`, or `#fefefe` only if near-white needed) or `#000000` for dark bg (`#121212`-range); do not use raw inline SVGs
