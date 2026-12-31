# THEME: Horizontal Corporate Timeline
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat 2D corporate modern infographic; horizontal timeline structure, geometric data modules, color-coded categorization, circular milestone markers, thin solid connectors, rounded rectangle labels, hierarchical grid system
- brand: original realistic corporate milestone / process / roadmap product; English copy only; no lorem ipsum

## TOKENS
- light: `--primary:#2E3B8F` (Navy); `--secondary:#FBAF18` (Amber); `--text-primary:#333333`; category accents `--accent-pink:#EC1C5F`, `--accent-cyan:#00AEEF`, `--accent-purple:#6556DF` (assigned 1 per feature/step category consistently across page); `--bg-primary` uses `#fefefe` or corporate near-white tint (never `#ffffff` for page bg); `#FFFFFF` allowed strictly for card/module surfaces (`--bg-secondary`); define `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; paired light text on dark backgrounds with AA contrast in both themes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; flat 2D aesthetic with minimal/absent shadows, relying on thin solid `--border-default`, color, and spacing for depth
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `IntersectionObserver` or CSS scroll-driven timeline draw animation (connector grows), sequential milestone pop-in, module slide-in, category accent fade-in; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: geometric sans-serif Google Font (`Poppins` or `Inter`) bound to `--font-base`
- scale: bold uppercase for headings and labels; sentence case for body descriptions
- icons: Google Material Symbols; flat vector style; structural timeline connector line may be CSS border or single inline SVG `<line>`/`<path>` (only SVG exception permitted)

## COMPONENT OVERRIDES
- btn: rounded rectangle, brightness shift on hover (flat 2D, no shadow); `.btn-danger` visually distinct in both themes
- card: `--bg-secondary` or `#FFFFFF` (light mode surface), thin solid `--border-default` border, `--radius-md` rounded rectangles; hover `translateY(-2px)` + border-color shift (no shadows)
- other: Tailwind (`@layer`/`@apply`) or clean custom CSS with one consistent naming convention (BEM or fixed utility set, never mixed); every color-coded category paired with a Material Symbol and text label

## SECTIONS
- header: sticky nav; links to page sections and accessible navigation
- hero: bold uppercase headline, sentence-case subheadline, primary CTA button, visual anchor referencing the horizontal timeline motif
- features: 3 cards, one per accent category (pink `#EC1C5F`, cyan `#00AEEF`, purple `#6556DF`), Material icon + color-coded top border or marker
- how_it_works: signature `<ol>` horizontal timeline with thin solid connector line, 3 circular milestone markers (1 per accent color), rounded rectangle labels, geometric data modules alternating above/below; converts to left-aligned vertical timeline on mobile
- testimonials: 3 quote cards with initials-in-colored-circle avatars, name, role
- pricing: 3 tiers; middle tier highlighted with `--primary` navy; `check` feature lists + CTA button
- faq: 4-6 realistic Q&As in accessible accordion (`<details>`/`<summary>` or ARIA button/panel)
- cta: full-width `--primary` navy band with headline and `--secondary` amber CTA button (plus optional newsletter/email input)
- footer: brand area, secondary link groups, Material Symbol social links, copyright, and visible theme toggle

## DO / DONT
- do: enforce flat 2D surfaces (no gradients, no drop shadows); pair every accent color with icon + text label; use `<ol>` for timeline steps
- dont: use `#ffffff` as page background; mix naming conventions; use inline SVGs for icons (only structural timeline connector allowed)
