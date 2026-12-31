# THEME: Bauhaus
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bauhaus (1919-1933); geometric, primary colors, functional, form-follows-function, bold, minimal ornament, strict grid, circle/triangle/square motifs, modernist.
- brand: Real purposeful English copy across all sections; no lorem ipsum.

## TOKENS
- light: `--primary: #E63946` (Red); `--secondary: #1D3557` (Blue); `--accent: #F4D35E` (Yellow); `--bg-primary: #F5F0E1` (Warm Beige) or `#E8E8E8` (Light Grey) (override `#fefefe` rule: use `#FFFFFF` only where Bauhaus spec demands pure white surfaces); `--bg-secondary`; `--text-primary: #000000` / `#2B2B2B`; `--text-secondary`; `--text-success`; `--text-error`; `--border-default: 3px solid #000000`; `--border-error`; `--border-success`.
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--bg-primary: #000000`; `--bg-secondary: #2B2B2B`; `--text-primary: #FFFFFF` / `#F5F0E1`; borders `3px solid #FFFFFF`; primary red/blue/yellow remain (may slightly lighten for contrast).
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px` (perfect circles use `border-radius: 50%` directly, never partial radius); `--shadow-sm: none`; `--shadow-md: none` (elevation via 3px solid borders and color blocks only); `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`.
- motion: `--transition-fast: 200ms`; `--transition-normal: 200ms`; `--ease-standard` (sharp/clean easing; modal 200ms hard geometric scale+fade, no bouncy easing); `prefers-reduced-motion` disables rotations and transforms.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Josefin Sans` bound to `--font-base`; weight `700` for headings/bold geometric statements, `400`/`600` for body copy.
- scale: uppercase, wide letter-spacing on headings and buttons.
- icons: Google Material Symbols only (`dark_mode`/`light_mode` toggle, avatars, spinner, close, checks); pure CSS shapes (`border-radius: 50%` circles, `clip-path: polygon()` triangles, square blocks).

## COMPONENT OVERRIDES
- btn: flat color blocks (red/blue/yellow/black), 3px solid black border, 0px radius, bold uppercase; hover `rotate(-2deg) scale(1.03)` or hard color-block swap; focus `3px solid var(--accent)` outline offset 2px; active `scale(0.97)`; `.btn-danger` solid `--primary` red block, black border, white text; loading CSS-rotated Material Symbol.
- card: `--bg-secondary`, 3px solid `--border-default`, 0px radius; Features/Pricing cards carry 1 CSS geometric shape header motif each (circle/triangle/square in red/blue/yellow); hover `translateY(-2px)` + motif rotates 45deg or swaps color; focus-within border thickens or shifts to `--accent`; skeleton flat opacity pulse (no gradients).
- other: inputs flat white/beige bg, 3px solid black border, 0px radius, bold uppercase label, 3px yellow focus ring; modal solid black 60% opacity backdrop (no blur/gradients), 0px radius, 3px border; square theme toggle button.

## SECTIONS
- header: nav + square Material Symbol theme toggle.
- hero: bold uppercase headline, subheadline, primary CTA + secondary outline button, CSS-composed Bauhaus composition (overlapping circle, triangle, square in red/blue/yellow).
- features: 3 cards in strict grid (`display: grid` permitted for page-level strict grids), 1 geometric shape motif each.
- how_it_works: 3 numbered steps in strict grid, numbers as geometric badges.
- testimonials: 3 quotes in cards with Material Symbol avatars (no photos).
- pricing: 3 tiers with feature lists; middle tier elevated via black background block or yellow border (no shadows).
- faq: 5+ real Q&As in accessible accordion (`<details>`/`<summary>` or ARIA button); optional FAQ search input.
- cta: full-width color block band with 1 CTA button (and newsletter signup if included).
- footer: secondary links in flex columns, copyright, theme toggle.

## DO / DONT
- do: clean custom CSS (map Tailwind utilities to tokens if used); BEM naming; pair `#F4D35E` yellow strictly with black text; use `display: grid` for strict section grids.
- dont: any `box-shadow` or gradients; partial `border-radius` (only `0px` or `50%` circles); white or yellow text on `#F4D35E`; inline SVGs, local icons, emoji icons, or image/SVG geometric shapes.
