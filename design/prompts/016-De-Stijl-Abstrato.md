# THEME: De Stijl Abstract (Neoplasticism)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Geometric, minimalist, structured, asymmetrical Neoplasticism; 12-column grid scaffold, bold 2px black lines, solid primary red/blue/yellow blocks, sharp 0px corners, flat surfaces only
- brand: Fictional grid-based design toolkit (e.g., "NEOGRID"); English marketing copy; no imagery, no gradients, no blurs, no patterns, no icon ornamentation

## TOKENS
- light: `--primary: #FF0000` (Primary Red); `--secondary: #0000FF` (Primary Blue); `--accent-yellow: #FFFF00` (Primary Yellow); `--neutral-black: #000000`; `--neutral-grey: #808080` (lines/dividers/disabled only, never body text); `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #f4f4f4`; `--text-primary: #000000`; `--text-secondary: #4a4a4a`; `--text-success: #0f7b0f`; `--text-error: #cc0000`; `--border-default: #000000`; `--border-error: #FF0000`; `--border-success: #0f7b0f`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; `--bg-primary: #0a0a0a`; `--bg-secondary: #161616`; `--text-primary: #fefefe`; `--text-secondary: #b0b0b0`; `--border-default: #fefefe` (grid lines flip to white); `--text-success: #6fce6f`; `--text-error: #ff6b6b`; `--border-error: #ff5252`; `--border-success: #6fce6f`; shadows flip to white offsets; primary color blocks retain hues and mandatory text pairings
- shape: `--line-width: 2px`; `--radius-sm: 0`, `--radius-md: 0`, `--radius-lg: 0` (hard requirement: sharp corners everywhere); `--shadow-sm: 4px 4px 0 0 var(--border-default)`, `--shadow-md: 8px 8px 0 0 var(--border-default)` (hard-edged offset shadows only, no blur); `--spacing-gap: 10px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `prefers-reduced-motion: reduce` disables transforms and animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Archivo', sans-serif` (weights 400/500/700/900; Helvetica substitute since Helvetica is not on Google Fonts)
- scale: minimalist uppercase typography; H1 weight 900; fluid `clamp()` sizing; uppercase letter-spaced button labels
- icons: Google Material Symbols (Sharp variant), monochrome `currentColor`, functional only (hamburger, theme toggle, FAQ chevron, form validation marks, pricing checkmarks)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (red block, black text), `.btn-secondary` (blue block, white text), `.btn-outline` (transparent, black border/text), `.btn-danger`; sharp corners, 2px border, uppercase letter-spaced label; focus-visible 3px offset outline in `--secondary`; `.is-loading` rotating square CSS spinner; hover hard-shadow or background-color shift
- card: `.card` with 2px `--border-default` border, flat `--bg-secondary`, sharp corners; hover `translateY(-2px)` + hard-shadow shift (interactive) or border-color shift (static); `.card--skeleton` uses flat opacity pulse (not gradient shimmer)
- other: CSS Grid 12-col page scaffold (`display: grid; grid-template-columns: repeat(12, 1fr); gap: var(--spacing-gap)`) while Flexbox handles component internals; required utilities `.red-block`, `.blue-block`, `.yellow-block`; `@layer` (tokens, base, components, utilities) + BEM; `aria-live` toast (`--z-toast`, 0px radius, 2px border)

## SECTIONS
- header: sticky `<header>`/`<nav>` with 2px bottom border; CSS color-block geometric logo mark + wordmark; anchor links; square theme toggle; primary CTA; mobile hamburger (`--z-dropdown`)
- hero: asymmetric 12-col composition; cols ~1-7 headline block (uppercase H1 weight 900, subcopy, filled primary + outlined secondary CTAs); remainder occupied by pure-CSS abstract block composition (`.red-block`, `.blue-block`, `.yellow-block`, `#fefefe` and `#000000` blocks with 2px borders, uneven spans); no imagery
- features: 3 `.card`s with asymmetric desktop col spans (e.g. 5/4/3, stacking to 1 col on mobile); primary-color icon square with Material Symbol, H3, copy
- how_it_works: flex row of 3 steps connected by horizontal black rule; numeral blocks `01` (red), `02` (blue), `03` (yellow), title, copy
- testimonials: 3 quote cards, 1 visually featured as a `.yellow-block` with black text; geometric initials block instead of photo, quote, name, role
- pricing: 3 tiers, middle tier emphasized (black block / white text in light mode, inverted in dark mode); name, price, Material check list, CTA (middle filled, outer outlined; enters loading state on click)
- faq: 5-6 items (`<button aria-expanded aria-controls>` + `<div role="region" aria-labelledby>`), CSS-animated chevron & panel
- cta: full-width bordered composition with asymmetric color blocks + email `.input-group`; submit triggers loading -> success + `aria-live` toast (`--z-toast`, sharp corners, 2px border)
- footer: black block (light) / bordered dark surface (dark); flex columns of secondary links (About, Careers, Contact, Privacy, Terms, social links), wordmark, small print

## DO / DONT
- do: enforce yellow+black text, blue+white text, red+black text (white on red only >=24px regular / >=18.66px bold); reserve success/error colors strictly for validation; use CSS Grid 12-col scaffold + Flexbox internals; use Archivo 400/500/700/900
- dont: use any border-radius > 0, gradients, blurs, patterns, decorative icons, or images; use `#ffffff` (use `#fefefe`); use `#808080` for body text; use gradient shimmer on skeletons
