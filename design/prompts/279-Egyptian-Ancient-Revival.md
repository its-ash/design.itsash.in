# THEME: Egyptian / Ancient Revival
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; 1820s & 1920s Egyptomania revivals; museum branding, monumental symmetry, ancient, gold-on-papyrus, lapis-blue banding, lotus/scarab/hieroglyph accents
- brand: museum/heritage English copy (e.g. "Walk among the pharaohs", "Unearth the collection"); complete real copy across all sections

## TOKENS
- light: `--primary:#1b3f6b` (Lapis Blue); `--secondary:#a3441f` (Terracotta); `--bg-primary:#efe2c0` (Papyrus Cream; never `#ffffff`, `#fefefe` only if near-white needed); `--bg-secondary:#f7ecd3`; `--text-primary:#241a0e`; `--text-secondary:#5a4527`; `--text-success`, `--text-error`; `--border-default:#b8860b`; `--border-error`, `--border-success`; `--accent:#b8860b` (Gold); `--key-pattern` (repeating gold key-pattern gradient); `--banded-border:4px solid var(--accent)`
- dark: `@media (prefers-color-scheme:dark)` + `.dark` on `<html>`/`<body>`; deep lapis night backgrounds (`#0e1a2b` / `#14243a`); papyrus-cream text (`#f7ecd3`); gold accents preserved; terracotta brightened for AA contrast; `localStorage` persistence + `prefers-color-scheme` fallback
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:6px`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`, `--space-24` generous vertical rhythm between centered symmetric sections; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:.15s`; `--transition-normal:.3s`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `prefers-reduced-motion:reduce` disables transforms and animations

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Cinzel','Trajan Pro',serif` (bold slab monumental display; Trajan Pro fallback only); `--font-base:'Lora',serif` (or readable serif/sans pairing)
- scale: monumental centered Cinzel headings; generous vertical spacing
- icons: Google Material Symbols (`dark_mode`, `light_mode`, check, error, chevron, close); hieroglyphic chars (`𓂀 𓆣 𓋹 𓇳`) ONLY via CSS `content` on pseudo-elements, never as functional icons

## COMPONENT OVERRIDES
- btn: `.btn` (papyrus default), `.btn--primary` (lapis bg + gold border), `.btn--danger` (terracotta, distinct in both themes); gold/lapis focus ring
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--shadow-md`, mandatory `--key-pattern` top stripe via `.card::before`; gold `focus-within` border
- other: `--key-pattern` stripe along nav base and footer top border; `<details>`/`<summary>` or ARIA accordion; optional pricing confirmation modal (`role="dialog"`, `aria-modal`)

## SECTIONS
- header: nav with `--key-pattern` base stripe, theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, `aria-label`)
- hero: monumental centered Cinzel headline, subheadline, primary CTA
- features: 3 symmetric `.card`s with Material icons (3-col -> 2-col -> 1-col)
- how_it_works: 3 numbered steps connected by gold line (justified `align-items` exception for stacked step content)
- testimonials: 3 `.card`s with names/roles
- pricing: 3 tiers; middle tier visually elevated (gold border + badge)
- faq: 5-6 questions with rotating chevron Material icon
- cta: Final CTA with newsletter input (`aria-live="polite"` error feedback, gold focus ring)
- footer: `--key-pattern` top border, secondary links, copyright

## DO / DONT
- do: Tailwind CDN or custom CSS (`@layer`/`@apply`) mapped to tokens with consistent BEM (`.btn--primary`); verify AA contrast in both light and dark modes; monumental symmetry
- dont: Trajan Pro as primary webfont; hieroglyphs as functional icons; pure `#ffffff` bg; raw inline SVGs, local icons, emoji icons, inline CSS, lorem ipsum
