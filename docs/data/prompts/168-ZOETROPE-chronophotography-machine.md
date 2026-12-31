# THEME: ZOETROPE: Chronophotography Machine
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism (soft-UI), 2020s Digital era; warm bronze-cream tactile hardware feel with subtle glow accents, gradients, and animated motion motifs
- brand: ZOETROPE, chronophotography machine capturing motion into looping visual sequences; real English copy, no lorem ipsum

## TOKENS
- light: `--bg-primary: #e8dcc8` (warm cream base, never `#ffffff`); `--bg-secondary: #e8c98f` (golden sand raised surfaces); `--primary: #1c1410` (deep espresso); `--secondary: #120c08` (near-black warm brown); `--text-secondary: #8a795c` (muted bronze accents); `--border-default: #2c2118`; contrast-paired `--text-primary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` & `.dark`; `#120c08`/`#1c1410` surfaces paired with `#e8dcc8`/`#e8c98f` text; recalculated `--shadow-neu-out` & `--shadow-neu-in` for dark surfaces
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-neu-out` (light top-left, dark bottom-right from cream/gold), `--shadow-neu-in`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS-only slow rotating zoetrope strip motif (transforms, masks, gradients, or animated `background-position`); disable rotation and transforms under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; display headings in `Poppins` or `Space Grotesk`; body in `Inter` bound to `--font-base`
- scale: fluid heading/body hierarchy on `--font-base`; gradient text accents on display phrases
- icons: Google Material Symbols exclusively (no inline SVGs, no local icon files); brand mark, feature/step icons, star ratings, modal close, social links

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger` with `--shadow-neu-out`, hover brightness/shadow shift + glow, active `scale(0.97)`, visible focus ring adapted to soft shadows; `.btn-danger` distinct in both themes
- card: `--bg-secondary` neumorphic surface (`--shadow-neu-out`), hover lift `translateY(-2px)` + shadow shift, `:focus-within` border highlight
- other: Tailwind CSS (`@layer`/`@apply` mapped to CSS vars and `.btn`, `.card`, `.input-group`) or matching custom CSS (never mix); `Watch Demo`/pricing details modal (`--z-modal`); newsletter signup in footer or CTA; gradient borders and interactive glow

## SECTIONS
- header: Material Symbol + `ZOETROPE` wordmark, nav links, theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme` fallback), CTA button
- hero: headline, subheadline, primary + secondary CTAs, CSS-animated zoetrope strip (slow rotating masked gradient band / looping chronophotography motif)
- features: 3 neumorphic cards (`Motion Capture`, `Frame Sequencing`, `Instant Loop Export`) with Material Symbols, hover lift `translateY(-2px)`, `:focus-within` border highlight
- how_it_works: 3 numbered steps with connecting visual flow, Material Symbols, step copy
- testimonials: 3 quote cards with styled-initials avatar placeholders (no external images), name, role, Material Symbols star rating
- pricing: 3 tiers (`Reel`, `Studio`, `Cinema`); elevated middle `Studio` tier with `Most Popular` badge, feature lists, per-tier CTAs
- faq: 5-6 questions in accessible accordion (`<details>`/`<summary>` or ARIA custom) with animated open/close
- cta: full-width gradient/glow band with headline, CTA button, optional newsletter signup
- footer: logo, secondary link columns, Material Symbols social icons, newsletter signup (if omitted from CTA), copyright

## DO / DONT
- do: keep `#e8dcc8` cream base in light mode; recalculate dual neumorphic shadows for `#120c08`/`#1c1410` dark surfaces; adapt focus rings cleanly to soft-UI surfaces; disable zoetrope motion on `prefers-reduced-motion`
- dont: `#ffffff` light backgrounds; inline SVGs or local icon assets; external testimonial avatar images; lorem ipsum; mixing CSS conventions; removing focus rings for soft-UI aesthetics
