# THEME: Afrofuturismo Digital
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: bold, cultural, futuristic; afrofuturism, tribal geometry, cosmic star fields, kente-inspired grids, pulsating rhythm, metallic gold accents, holographic masks, radial symmetry, ancestral-tech
- brand: English copy only; authentic ancestral-tech, cosmic rhythm, and future-heritage language; no lorem ipsum

## TOKENS
- light: warm sand-toned base (`#C2B280`-derived tints or `#fefefe` near-white; never pure `#FFFFFF`); `--primary: #6A0DAD` (Royal Purple), `--secondary: #E6A817` (Sahara Gold), `--terracotta: #C1440E`, `--teal: #014D4E`, `--violet: #8F00FF`, `--sand: #C2B280`, `--amber: #FFBF00`, `--obsidian: #0D0D0D`; semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; pair light bg with dark text
- dark: default hero mood; `--obsidian: #0D0D0D` base paired with Royal Purple `#6A0DAD`, Sahara Gold `#E6A817`, Violet `#8F00FF`, Teal `#014D4E`, Amber `#FFBF00`, Terracotta `#C1440E`; pair dark bg with light text; toggle via `@media (prefers-color-scheme: dark)` + `.dark` class persisted in `localStorage`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--glow-purple: 0 0 20px rgba(106,13,173,0.5)`; `--glow-gold: 0 0 8px rgba(230,168,23,0.4)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `@keyframes rhythm-pulse` (scale/glow oscillation, ~1.5s `ease-in-out` infinite) on CTAs and decorative elements; slow twinkle animation on hero star field; CSS transitions for FAQ open/close and gold chevron rotation; disable animations under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Josefin Sans` bound to `--font-base`; optional Google Fonts display font `Space Grotesk` for headlines
- scale: metallic gold gradient text/borders (`linear-gradient` `#E6A817` to `#FFBF00`) with `text-shadow: 0 0 8px rgba(230,168,23,0.4)` on key headlines
- icons: Google Material Symbols only; signature glyphs `auto_awesome`, `blur_on`, `tonality`, `flare` inside glowing circular medallions with `conic-gradient` holographic borders; Material check, chevron, and social glyphs

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-outline`, `.btn-danger`; primary `.btn` applies `rhythm-pulse`; `.btn-danger` uses Terracotta Red (`#C1440E`) for destructive/downgrade options, visually distinct in both themes
- card: `.card` uses `--bg-secondary`, kente-grid border accent, hover `translateY(-2px)` + glow shift, `:focus-within` border highlight
- other: CSS-only kente grid (repeating `linear-gradient` crosshatch in gold/purple/teal stripes with `background-blend-mode: soft-light`); CSS tribal geometry section dividers (repeating triangle/diamond patterns via `clip-path` or gradients); concentric-circle `radial-gradient` symmetry ornaments

## SECTIONS
- header: sticky flex bar with logo, nav links, theme toggle (`aria-pressed`, `aria-label`), CTA; collapses to column/keyboard-accessible hamburger on mobile
- hero: full-viewport layered `radial-gradient` cosmic star field with slow twinkle + radial symmetry ornament; gold-glowing headline, subheadline, primary `.btn` (`rhythm-pulse`) + secondary `.btn-outline`
- features: 3 `.card` flex columns with kente-grid border accents, glowing Material Symbol medallions, title, description
- how_it_works: 3 numbered step cards linked by CSS pseudo-element radial-symmetry connectors, gold numerals, Material Symbols
- testimonials: 3 quote cards with `conic-gradient` holographic ring avatar medallions, quote, name, role
- pricing: 3 tiers; middle tier elevated with gold border and "Most Popular" badge; price, Material check feature list, CTA; destructive/downgrade actions styled with `.btn-danger` (`#C1440E`)
- faq: accessible accordion (`<details>`/`<summary>` or ARIA `button`+`region`) with CSS open/close transitions and rotating gold chevron
- cta: full-width band with `rhythm-pulse` animation, glowing gold headline, single primary CTA
- footer: theme-consistent kente-pattern top border, flex link columns (collapsing on mobile), newsletter signup flex wrapper (label, input, `aria-live="polite"` error container), Material Symbol social icons, copyright

## DO / DONT
- do: default to dark mode (`#0D0D0D`) while providing full warm-sand light mode; build all kente patterns, star fields, radial ornaments, and tribal dividers with pure CSS gradients/`clip-path`; maintain contrast in both themes
- dont: use external image or `.svg` assets, raw inline SVGs, local icon files, pure `#FFFFFF` backgrounds in light mode, or lorem ipsum
