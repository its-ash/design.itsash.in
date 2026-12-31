# THEME: Farmhouse / Cottage Core
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: rustic, natural, charming, rural; Rural Americana & English Countryside; dark mode maintains a cozy sepia mood
- brand: English copy with pastoral, cozy, handmade farmhouse/cottage tone; no lorem ipsum

## TOKENS
- light: `--primary:#8B2500` (Barn Red); `--bg-primary:#FDF5E6` (Cream White, never pure `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary`; `--text-primary:#3A2A1A`; `--text-secondary`; `--text-success`; `--text-error`; `--border-default:#8B6914` (Natural Wood); `--border-error`; `--border-success`; secondary accents: Wheat Gold `#DAA520`, Forest Green `#2E5A2E`, Stone Grey `#8E8E82`, Lavender `#9B8EC4`, Sky Blue `#87CEEB`; pair `#3A2A1A` on light and `#FDF5E6` on dark
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; deep warm browns, muted barn red, forest green with `#FDF5E6` text
- shape: `--radius-sm:4px`; `--radius-md`, `--radius-lg`; `--shadow-sm:2px 2px 0 rgba(139,37,0,0.1)`; `--shadow-md`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; rustic `border: 3px solid #8B2500` and `border-radius: 4px` on cards/buttons
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; botanical sway `@keyframes` rotate `+-3deg`, `~4s ease-in-out infinite`, disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Merriweather` (`--font-base`) + `Kalam` (`--font-accent`, handwritten cursive) for headings, taglines, eyebrow labels, testimonial quotes, and flourishes
- scale: `line-height: 1.7`
- icons: Google Material Symbols/Icons for all functional UI icons; **exception**: hand-drawn botanical decorations (leaves, wheat sprigs, flowers) may be inline SVGs

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger` (distinct in both themes); `3px solid #8B2500` border, `4px` radius, `2px 2px 0 rgba(139,37,0,0.1)` shadow
- card: `--bg-secondary`, `3px` rustic border, `--shadow-sm`
- other: CSS-generated gingham/plaid (`repeating-linear-gradient`, no images) on alternating section backgrounds; subtle CSS gradient wood-grain texture on footer or feature panels; Tailwind CSS (`@layer`/`@apply`) or custom CSS using one consistent convention (BEM or fixed utility set)

## SECTIONS
- header: nav with anchor links and theme toggle
- hero: full-width, warm sepia CSS gradient overlay on imagery, Kalam headline over Merriweather subline, primary + secondary CTA, swaying botanical SVG decorations
- features: 3 cards over gingham-patterned section background
- how_it_works: 3 numbered steps (flex row -> column mobile) connected visually with dashed borders
- testimonials: 3 quote cards with handwritten Kalam quotes, avatar placeholders, Google Icon star ratings
- pricing: 3 tiers; middle tier elevated (barn red border emphasis, "Most Popular" badge); destructive/cancel actions use `.btn-danger`
- faq: accessible accordion (button + region) or animated modal behavior
- cta: Forest Green (`#2E5A2E`) panel with cream (`#FDF5E6`) text, newsletter input with validation states
- footer: CSS wood-grain panel option, secondary links, Google Material Symbol social icons, theme toggle, copyright

## DO / DONT
- do: generate gingham and wood-grain textures via CSS gradients; restrict inline SVGs strictly to botanical decorations
- dont: use pure `#ffffff` backgrounds, external texture images, inline SVGs for UI icons, or mixed naming conventions
