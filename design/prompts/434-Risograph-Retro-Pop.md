# THEME: Risograph / Retro-Pop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1950s-80s print-revival Risograph / Retro-Pop; halftone dots, limited transparent ink layers (2-3 inks max per composition), registration misalignment, grainy paper texture.
- brand: Bold, zine-style retro English copy across all sections; no lorem ipsum.

## TOKENS
- light: `--primary: #EF476F` (Coral Pink ink); `--secondary: #FFD166` (Mustard ink); `--accent-blue: #118AB2` (Ocean Blue ink); `--bg-primary: #FDF5E6` (Warm Paper); `--bg-secondary: #F5EAD0` (Aged Paper); `--text-primary: #2B2D42` (Deep Navy); `--text-secondary: #073B4C` (Dark Teal); `--text-success: #06A77D` (Teal); `--text-error: #EF476F`; `--border-default: #2B2D42`; near-white `#fefefe` (never `#ffffff`); max 2-3 inks (`#EF476F`, `#FFD166`, `#118AB2`) per visual layer.
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--bg-primary: #073B4C`; `--bg-secondary: #0D2B33`; `--text-primary: #FDF5E6`; `--text-secondary: #F5EAD0`; inks stay saturated (`#EF476F`, `#FFD166`).
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; hard offset shadows (`--shadow-sm`, `--shadow-md`, e.g. `4px 4px 0 var(--text-primary)`); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: 120ms steps(3, end)`; `--transition-normal: 200ms steps(4, end)`; instant/stepped transitions only (`clip-path` snapping, `steps()` reveals); `prefers-reduced-motion` disables halftone animations and shape reveals.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts bold retro display (`Archivo Black` or `Bungee`) bound to `--font-display`; `Space Grotesk` or `Inter` bound to `--font-base`.
- scale: oversized display hero headline with misalignment `text-shadow: 2px 2px 0 var(--secondary)`; bold uppercase display buttons.
- icons: Google Material Symbols only (features, rotated plus/minus for FAQ, social icons, modal close, form validation).

## COMPONENT OVERRIDES
- btn: bold uppercase display font, hard offset shadow (`3px 3px 0 var(--text-primary)`); hover `translate(-1px, -1px)` + `4px 4px` shadow; focus `2px dashed var(--text-primary)` outline (print registration marks); active `translate(2px, 2px)` with shadow collapsed to `0`; `.btn-danger` coral ink fill with navy border; loading stepped border or rotating Material Symbol.
- card: `--bg-secondary` paper stock, `2px solid var(--border-default)`, hard offset shadow, small radius; hover `translate(-2px, -2px)` + enlarged shadow; focus-within border thickens or shifts to `--accent-blue`; skeleton stepped halftone shimmer.
- other: `.halftone`/`.halftone-lg` (`radial-gradient(var(--primary) 15%, transparent 16%)`, `background-size: 8px 8px`); registration misalignment via `::before` / pseudo-elements `translate(2px, 2px)` + `mix-blend-mode: multiply`; fixed full-page grain overlay (repeating `radial-gradient` noise or `filter: contrast(1.1)`, preserving text contrast); dashed focus ring on inputs; modal stepped CSS transitions.

## SECTIONS
- header: nav with accessible theme toggle.
- hero: oversized display headline with registration misalignment, halftone background, primary CTA + secondary link.
- features: 3 cards, each with a Material Symbol icon in a different ink color.
- how_it_works: 3 numbered steps with bold flat numbered shapes.
- testimonials: 3 quote cards with attribution.
- pricing: 3 tiers; middle tier emphasized (larger, "Popular" ink-stamp badge), each with CTA button.
- faq: 5+ real questions (`<details>`/`<summary>` or ARIA button), instant open, rotated plus/minus Material Symbol.
- cta: full-width ink-block band with functional email capture form (valid/invalid states).
- footer: secondary links, social Material Symbols, copyright.

## DO / DONT
- do: Tailwind (`@layer`/`@apply`) or custom CSS mapped to tokens; overlap ink layers via `mix-blend-mode: multiply`; keep grain overlay contrast-safe.
- dont: smooth gradients, soft blur shadows, or smooth fades; >3 inks in one composition; inline SVGs, local icons, or `#ffffff`.
