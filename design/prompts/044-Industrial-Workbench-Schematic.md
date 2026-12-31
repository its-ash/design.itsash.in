# THEME: Industrial Workbench Schematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: rugged workshop/hardware, brushed steel, garage at night (dark), metal plaques, recessed panels, caution-yellow hazard accents
- brand: unnamed workshop/hardware product; real English copy fitting rugged hardware tone (e.g. "Built to last. Backed by pros."); Tailwind CSS (CDN/build) or clean custom CSS with `@layer`/`@apply` mapped to CSS variables/reusable classes (`.btn`, `.card`, `.input-group`); single consistent naming convention (BEM or fixed utility set)

## TOKENS
- light: `--bg-primary: #cfd3d6` (brushed steel); `--bg-secondary` (card/plaque surface); `--text-primary: #1f1f1f`; `--text-secondary`; `--primary: #ffc107` (accent); `--secondary: #8B4513` (rust, secondary emphasis without hurting contrast); Steel `#71797E`; Rubber Black `#2B2B2B`; Caution Yellow `#FFD700`; near-white `#fefefe` (never `#ffffff`); `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: "garage at night" (`@media (prefers-color-scheme: dark)` + `.dark` class); Rubber Black `#2B2B2B` backgrounds, brushed-metal dark textures, Caution Yellow `#FFD700` accents, light text
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (4px max; industrial hardware is not rounded); `--shadow-sm`, `--shadow-md` (realistic soft drop shadows); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto Condensed'` via Google Fonts `<link>` (heavier condensed weight for headings, regular for body)
- scale: metallic plaque styling for section headings
- icons: Google Material Symbols only

## COMPONENT OVERRIDES
- btn: metal plaques with `4px solid #444` borders, `4px` radius, brushed texture, caution-yellow primary variant; `.btn-danger` distinct in both themes
- card: `--bg-secondary` surfaces, `4px solid` borders evoking metal plates or tool-etched edges, soft realistic drop shadows
- other: brushed aluminum texture `https://www.transparenttextures.com/patterns/brushed-alum.png` layered over `--bg-primary` via CSS only; scratches, metallic plaques, workshop tool borders via CSS gradients/borders; inputs styled as recessed metal panels (inset shadows, dark inner border); FAQ answers may open in centered modal (opening/open/loading/success/error/closing states) or accessible `<details>`/`<summary>` / ARIA accordion

## SECTIONS
- header: top chrome or integrated nav; theme toggle styled as metal toggle switch or tool-switch aesthetic
- hero: headline, subcopy, primary CTA button, secondary link; brushed-metal backdrop with subtle tool/workshop texture; mobile-stacked flex layout
- features: 3 cards with Google Material Symbol icon, title, description
- how_it_works: 3 numbered steps on metal plaques with CSS-only visual flow connectors
- testimonials: 3 quote cards with attribution
- pricing: 3 tiers; middle tier visually elevated as "recommended" with caution-yellow highlight border
- faq: accessible accordion (`<details>`/`<summary>` or ARIA accordion; answers may open in modal) + optional FAQ search input
- cta: full-width section with CSS-gradient caution-yellow hazard-stripe accent bar and email capture form
- footer: secondary links in flex columns, newsletter signup, copyright, metal/tool-switch theme toggle

## DO / DONT
- do: keep radii <= 4px; use CSS gradients for caution-yellow hazard stripes and metallic plaques
- dont: add extra markup for scratches, plaques, or textures; mix BEM and utility naming conventions
