# THEME: Underwater Aquático Deep Sea
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: immersive, calming, exploratory; ocean descent mood; Tailwind CSS (`@layer`/`@apply`) or custom CSS with one consistent naming convention (BEM or fixed utility classes `.btn`, `.card`, `.input-group`, `.section`, `.wave-separator`)
- brand: fictional underwater / deep-sea exploration or marine discovery product; coherent English copy

## TOKENS
- light: default page bg `linear-gradient(180deg, #E0F6FF, #006994)` (light-aqua to deep-navy); `--light-aqua: #E0F6FF`; `--deep-navy: #006994`; `--ocean-blue` gradient pair; Cerulean, Sea Green, Coral accent tokens; `--bg-primary`, `--bg-secondary` (`#fefefe` where near-white needed, never `#ffffff`); `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`; `--border-default`, `--border-error`, `--border-success`
- dark: mandatory override of light-only source; deep-sea dark theme (near-black navy backgrounds, bioluminescent aqua & coral accents) via `.dark` + `prefers-color-scheme: dark` + `localStorage`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`, `--bubble-size`, `--bubble-duration`; depth layering (`--z-*` + `filter: blur()` on distant background water plants and marine silhouettes)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; floating `@keyframes bubble` (`translateY`, `opacity`, `scale`) driven by `--bubble-size` and `--bubble-duration` with varied sizes/durations; disable bubble/parallax animations under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: calm modern Google Font (`Poppins` or `Inter`)
- scale: fluid sizing with responsive breakpoints; 3->1 mobile grid collapse
- icons: Google Material Symbols/Icons; exception: inline `<svg>` allowed ONLY for decorative `.wave-separator` dividers between major sections (`aria-hidden="true"`), colored to blend with adjacent section backgrounds

## COMPONENT OVERRIDES
- btn: primary CTA uses Coral accent; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, subtle borders, `--shadow-sm`; hover `translateY(-2px)` + shadow shift; `:focus-within` border highlight
- other: `.wave-separator` SVG dividers between major sections; `<details>`/`<summary>` or ARIA accordion with rotating chevron

## SECTIONS
- header: theme toggle button (`aria-pressed`, `aria-label`)
- hero: top of ocean-gradient descent; floating CSS bubbles and blurred underwater plant/marine silhouettes; English deep-sea headline + CTA
- features: 3 cards (3->1) with Google Material Symbols
- how_it_works: 3 numbered step cards in flex row -> column on mobile, connected visually (dashed border or wave connector), each with Material Symbol
- testimonials: 3 cards with avatar placeholder, quote, name/role
- pricing: 3 tiers; recommended tier highlighted with Coral accent border/badge; per-tier feature lists with Material icons
- faq: `<details>`/`<summary>` or ARIA accordion with CSS open/close transition and rotating chevron
- cta: Final CTA (with optional newsletter `.input-group` if included)
- footer: secondary links in flex column/row, accessible theme toggle, copyright

## DO / DONT
- do: vary `--bubble-size` and `--bubble-duration` for organic bubbles; blend `.wave-separator` fills to adjacent section backgrounds
- dont: no `#ffffff` in light mode (`#fefefe` max); no raw inline SVGs for icons or local icon files; no SVG markup outside `.wave-separator` dividers; no mixed naming conventions
