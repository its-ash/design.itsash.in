# THEME: Ancient Egyptian / Historical
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Ancient, ornamental, symbolic, timeless; papyrus, hieroglyphic, scholarly, archaeological, flat Egyptian frontalism profile figures, stone-carved compartmentalized triptychs; strict flat illustration lighting (uniform illumination, zero color gradients)
- brand: Invent one coherent scholarly/archaeological product (e.g., interactive hieroglyph-learning platform or digital papyrus archive); all English copy; realistic fictional testimonials (Egyptologist, museum curator, graduate researcher)

## TOKENS
- light: "Papyrus Day" default in `:root`: `--bg-primary: #FDF6E3` (Papyrus; never `#ffffff`, `#fefefe` max), `--bg-secondary: #F3E8CD` (aged parchment), `--text-primary: #2B2118` (Dark Brown), `--text-secondary: #8B7355` (Sandstone), `--primary: #C17817` (Gold Ochre), `--secondary: #B55A2F` (Burnt Sienna), `--text-success: #4E6E3D` (deep oasis green), `--text-error: #A93B2A` (deep terracotta), `--border-default: #8B7355`, derived `--border-success` / `--border-error`; supporting Warm Tan `#D4A574`, Charcoal `#4A4A4A`
- dark: "Tomb Night" via `@media (prefers-color-scheme: dark)` and `.dark`: `--bg-primary: #1E1710` (deep basalt), `--bg-secondary: #2B2118` (Dark Brown), `--text-primary: #FDF6E3`, `--text-secondary: #D4A574`, `--primary: #D9962F` (brightened Gold Ochre), `--secondary: #C9714A` (lightened Burnt Sienna), lightened success/error for AA; `localStorage` persistence with `prefers-color-scheme` fallback
- shape: sharp/carved corners `--radius-sm`, `--radius-md`, `--radius-lg` (e.g., 0-2px); `--shadow-sm`, `--shadow-md` as hard, flat offset shadows (solid color, zero blur); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; ornamental border opacity/offset transitions on scroll/hover; `IntersectionObserver` scroll reveal (fade/rise + border draw-in) scoped under JS-added `<html>` class so content stays visible without JS; honor `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cinzel` (600/700, `--font-heading`, stone-carved headings) and `EB Garamond` (`--font-base`, body)
- scale: fluid sizing via `clamp()`
- icons: Google Material Symbols (`history_edu`, `museum`, `translate`, `explore`, `auto_stories`, `visibility`, `savings`, `help`, `close`, `menu`, `dark_mode`, `light_mode`, `check`, `error`, `arrow_forward`); exception: hieroglyphic/lotus/step/greek-key ornamental borders and `feTurbulence` papyrus grain texture permitted ONLY as data-URI SVG `border-image`/`background-image` inside `style.css` (never inline `<svg>` in HTML)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Gold Ochre fill, Dark Brown text), `.btn--secondary` (outlined Burnt Sienna), `.btn--danger` (distinct both themes); hover shifts brightness or flat carved shadow
- card: `--bg-secondary` fill, ornamental border (`.ornament-frame`), flat carved `--shadow-sm`; `.card--skeleton` uses flat opacity pulse (no gradient shimmer); `.card--featured` middle pricing tier uses gold ornamental frame and elevated weight
- other: `.triptych` (3 equal compartments separated by ornamental dividers, collapses single-column mobile); `.accordion` (`<details>/<summary>` or ARIA button accordion with rotating chevron); `.toast` (`--z-toast`, `aria-live="polite"`, auto-dismiss, icon + text); optional pricing "View details" modal at `--z-modal`

## SECTIONS
- header: Sticky papyrus/stone bg, `--font-heading` text logo, anchor nav (`scroll-margin-top`), mobile hamburger (`menu`, panel at `--z-dropdown`), theme toggle (`dark_mode`/`light_mode`)
- hero: Headline, subheadline, primary + secondary CTA, decorative flat profile figure (Egyptian frontalism: head in profile, torso frontal; flat single-color CSS shapes or CSS data-URI, uniform fill, no gradients, `aria-hidden="true"`)
- features: 3 cards in `.triptych` layout
- how_it_works: 3 steps in `.triptych` layout
- testimonials: 3 quotes (Egyptologist, museum curator, graduate researcher)
- pricing: 3 tiers with themed names (e.g., Apprentice / Scribe / Pharaoh), middle tier `.card--featured` with gold ornamental frame, `check` icons, CTA buttons
- faq: Accordion, 4-6 items
- cta: Final CTA with newsletter signup form + `.toast` feedback
- footer: Secondary links (About, Contact, Privacy, Terms) + Material Symbol icon links

## DO / DONT
- do: Apply low-opacity papyrus grain overlay via CSS data-URI or flat dot/line repeating pattern without hurting text contrast; keep BEM naming across HTML/CSS/JS; use Tailwind or custom CSS with `@layer`/`@apply`
- dont: ABSOLUTELY NO color gradients anywhere (no linear/radial blends for depth, lighting, decoration, or shimmer); no inline `<svg>` in HTML; no external image files; no pure `#ffffff`
