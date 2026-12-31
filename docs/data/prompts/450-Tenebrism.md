# THEME: Tenebrism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dramatic chiaroscuro / baroque spotlight lighting; deep black void lit by single warm radial spotlight (`radial-gradient(ellipse at center, #3A2A1A, #050505 70%)`), heavy `inset` vignettes, glowing ivory display type emerging from shadow, slow 800ms reveals
- brand: real English copy across all sections; Cormorant brand wordmark in sticky header

## TOKENS
- light: alternate `:root` / toggle light-mode palette using warm ivory-tinted backgrounds (`#FFF8E7` or `#fefefe`, never `#ffffff`) paired with dark brown text; semantic tokens `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: default aesthetic (`@media (prefers-color-scheme: dark)` + `.dark`); `--bg-primary:#050505` (Deep Black), `--bg-secondary:#3A2A1A` (Rich Brown), `--primary:#F5D5A0` (Warm Spotlight), `--secondary:#B8860B` (Deep Gold), `--text-primary:#FFF8E7` (Ivory Highlight), `--text-secondary:#F5D5A0`; accents `#8B0000` (Blood Red), `#0D1B2A` (Midnight Blue), `#4A4A3A` (Warm Grey)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; gold-tinted card/divider border `1px solid rgba(184,134,11,0.3)`; section vignette `box-shadow:inset 0 0 100px rgba(0,0,0,0.8)`
- motion: `--transition-fast`, `--transition-normal:800ms` (IntersectionObserver adds `.revealed` for opacity emergence from darkness), `--ease-standard`; `prefers-reduced-motion` disables reveal transforms and makes opacity fades instant

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: **Cormorant** (`--font-heading`, serif headings with `text-shadow:0 0 40px rgba(245,213,160,0.3)` and layered shadows) and **Inter** (`--font-base`, body)
- scale: fluid sizing via `clamp()`
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Tailwind CSS or clean `@layer`/`@apply` custom CSS bound to tokens; `.btn`, `.btn-danger` (Blood Red `#8B0000`, distinct in both themes); active `scale(0.97)`
- card: `.card` with `--bg-secondary` (`#3A2A1A`), `border:1px solid rgba(184,134,11,0.3)`; hover `translateY(-2px)` + brightened spotlight glow; focus-within gold border highlight
- other: `.input-group` with `aria-live` error feedback; FAQ via `<details>`/`<summary>` or animated ARIA accordion; optional modal with backdrop and focus trap

## SECTIONS
- header: sticky bar (`--z-dropdown`), Cormorant brand text, anchor links, theme toggle (`localStorage`)
- hero: full-viewport, `radial-gradient(ellipse at center, #3A2A1A, #050505 70%)` spotlight behind Cormorant display heading emerging from shadow (`text-shadow:0 0 40px rgba(245,213,160,0.3)`), primary CTA, subtext
- features: 3 `.card`s in responsive flex row, Material Symbol icon, title, description
- how_it_works: 3 numbered steps with CSS-only connectors and spotlight-lit step markers
- testimonials: 3 gold-bordered quote cards with warm spotlight attribution text
- pricing: 3 tiers; middle tier visually elevated (brighter spotlight, gold border, "Featured" badge); `.btn` + `.btn-danger` cancel/downgrade where relevant
- faq: keyboard-operable animated `<details>`/`<summary>` or ARIA accordion
- cta: centered dramatic spotlight section with primary CTA
- footer: secondary links (About, Contact, Privacy, Terms), Material Symbol social icons, newsletter `.input-group` with validation states, copyright

## DO / DONT
- do: keep dark Tenebrism as default while supporting light toggle; layer `inset 0 0 100px rgba(0,0,0,0.8)` vignettes and `radial-gradient` spotlights; trigger 800ms `.revealed` fades via IntersectionObserver
- dont: use `#ffffff` in light mode, inline SVGs, local icons, or unreduced reveal transforms under `prefers-reduced-motion`
