# THEME: Vintage Botanical / Scientific
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 18th-19th century natural history aesthetic; aged paper, ink drawings, botanical illustrations, scientific annotation labels, specimen-focused scholarly layout; light + mandatory dark mode.
- brand: invented coherent natural-history brand; scholarly English voice (e.g., "Catalogue of Curious Specimens", "Field Botanist, Royal Gardens"); plate-style headings (e.g., "Plate I. - Features") with italic Latin-style subtitles in English copy.

## TOKENS
- light: `--bg-primary: #F0E5D3` (Aged Paper, never `#ffffff`, `#fefefe` only if near-white unavoidable); `--bg-secondary: #C9B299` (Light Tan); `--primary: #BF6B63` (Rose Dust); `--secondary: #8B7355` (Warm Brown); `--text-primary: #1A1512` (Dark Ink); `--text-secondary: #A0826D` (Tan); `--border-default: #1A1512` (thin ink lines); `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- dark: `@media (prefers-color-scheme: dark)` AND `html.dark`; deep ink-brown backgrounds (`#1A1512`-derived) paired with aged-paper text (`#F0E5D3`-derived), never pure `#000000` or `#ffffff`.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sharp vintage print radii); `--shadow-sm`, `--shadow-md` (soft warm-tinted shadows); `--spacing-gap`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: ease-in-out`; scroll-triggered specimen fade-and-rise via `IntersectionObserver`; annotation leader-line drawing transition; gentle `translateY` parallax on hero botanical art (all disabled under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` or `Playfair Display` (headings), `EB Garamond` or `Lora` (`--font-base` body); small-caps serif labels on buttons; italic subtitles on specimen plates.
- scale: scholarly hierarchy with fluid plate titles and body copy; responsive at `320px`, `768px`, `1024px+`.
- icons: Google Material Symbols (`dark_mode`, `light_mode`, etc.) for all UI icons; inline SVG ink-drawing line-art permitted ONLY as decorative botanical illustration assets, never as UI icon substitutes.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`; thin ink border (`1px solid var(--border-default)`), aged-paper or ink fill, small-caps serif labels; ink-colored CSS loading spinner.
- card: `.card` with `--bg-secondary` or paper-toned panel, thin ink border, `--shadow-sm`.
- other: CSS-only aged-paper texture (layered `background-image` gradients/noise, zero external image files); decorative CSS border/pseudo-element annotation leader lines connecting headings to small botanical art; plain CSS + CSS vars (Tailwind optional via `@layer`/`@apply`).

## SECTIONS
- header: navigation + theme toggle (`dark_mode` / `light_mode`, `aria-pressed`, `aria-label` "Switch to dark mode" / "Switch to light mode", `localStorage` + `prefers-color-scheme` fallback).
- hero: headline, scholarly subcopy, CTA, decorative ink-drawing botanical SVG illustration with scientific annotation labels + gentle scroll parallax.
- features: 3 specimen `.card`s, plate-style heading + italic subtitle.
- how_it_works: 3 numbered steps, plate-style presentation.
- testimonials: 3 scholarly quote `.card`s (e.g., "Field Botanist, Royal Gardens").
- pricing: 3 tiers, middle tier highlighted, `.btn` per tier, optional pricing contact `.input-group`.
- faq: keyboard-accessible `<details>` or ARIA accordion; optional FAQ search input.
- cta: final CTA section.
- footer: secondary links, newsletter `.input-group` signup form; header also carries theme toggle.

## DO / DONT
- do: generate aged-paper texture via CSS gradients only; use thin `#1A1512` ink borders and 2-8px radii; keep dark mode ink-brown + aged-paper contrast.
- dont: use `#ffffff` in light mode or pure `#000000`/`#ffffff` in dark mode; use inline SVGs for UI icons; load external texture image files.
