# THEME: Neubrutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bold, colorful, raw, playful, Gen Z, 2020s modern; 3px+ hard black borders, flat pop colors, 45deg hard offset shadows (0 blur), zero gradients/blur, sharp corners, heavy 700+ type, rotated sticker badges
- brand: Invent ONE coherent fictional SaaS product (name, tagline, value prop); confident playful Gen Z English copy; zero lorem ipsum

## TOKENS
- light: `--primary: #FFEB3B`; `--secondary: #FF5252`; `--accent-blue: #2196F3`; `--accent-teal: #4ECDC4`; `--accent-coral: #FF6B6B`; `--accent-gold: #FFDB58` (`#FFDB58`, `#FF6B6B`, `#4ECDC4` used sparingly as extended accents); `--bg-primary: #FEF9E7` (never `#ffffff`); `--bg-secondary: #FEFEFE`; `--surface-header: #FFEB3B`; `--surface-footer: #000000`; `--text-primary: #000000`; `--text-secondary: #3A3A3A`; `--text-success: #00695C`; `--text-error: #C62828`; `--border-default: #000000`; `--border-error: #C62828`; `--border-success: #00695C`; `--shadow-color: #000000`; `--focus-ring: #2196F3`
- dark: `--primary: #FFEB3B`; `--secondary: #FF5252`; `--accent-blue: #2196F3`; `--accent-teal: #4ECDC4`; `--accent-coral: #FF6B6B`; `--accent-gold: #FFDB58`; `--bg-primary: #121212`; `--bg-secondary: #1E1E1E`; `--surface-header: #1E1E1E`; `--surface-footer: #1A1A1A`; `--text-primary: #FEF9E7`; `--text-secondary: #B5B5B5`; `--text-success: #4ECDC4`; `--text-error: #FF6B6B`; `--border-default: #FEF9E7`; `--border-error: #FF6B6B`; `--border-success: #4ECDC4`; `--shadow-color: #FEF9E7`; `--focus-ring: #FFEB3B`; `html.dark` overrides `@media (prefers-color-scheme: dark)`; `localStorage` key `nb-theme`; ALL pop-color fills (`--primary`, `--secondary`, `--accent-blue`, `--accent-teal`) ALWAYS pair with `#000` text in both modes; footer always uses light text
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px` (hard cap <=2px, default 0px); `--border-width: 3px`; `--border-width-thick: 5px`; `--shadow-sm: 4px 4px 0 var(--shadow-color)`; `--shadow-md: 5px 5px 0 var(--shadow-color)`; `--shadow-lg: 8px 8px 0 var(--shadow-color)`; `--spacing-gap: 1.25rem`; `--z-header: 40`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(0.2, 0.8, 0.2, 1)`; `prefers-reduced-motion` disables marquee loop, rotations, transforms, transitions

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Archivo Black', sans-serif` (headings, text logo, prices); `--font-base: 'Space Grotesk', sans-serif` (400/500/700, body)
- scale: headings, buttons, nav links `font-weight: 700+`, uppercase where specified, tight line-height, bold letter-spacing
- icons: Google Material Symbols (Rounded, `<span class="material-symbols-rounded">`); glyphs: `star` (`FILL` 1), `check`, `check_circle`, `error`, `add`, `menu`, `close`, sun/moon theme icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (yellow), `.btn--secondary` (blue), `.btn--danger` (red), `.btn--ghost` (transparent, 3px border); black text on all fills; `--border-width` solid `--border-default`, `--shadow-sm`; hover: `translate(-2px, -2px)` + `--shadow-lg`; focus: `outline: 3px solid var(--focus-ring); outline-offset: 3px`; active override: `translate(4px, 4px)` + `box-shadow: 0 0 0 var(--shadow-color)` (replaces `scale(0.97)`); loading: CSS-only rotating 3px-bordered square or rotating Material progress icon
- card: `--border-width` solid `--border-default`, `--shadow-md`; hover: `translate(-2px, -2px)` + `--shadow-lg`; focus-within border shifts to `--accent-blue`; `.card--skeleton` override: flat two-tone opacity pulse (NO gradient shimmer)
- other: Tailwind Play CDN for layout/spacing/breakpoints only (no hardcoded hex utilities); Flexbox only (no CSS Grid); BEM only (`.btn--primary`, `.card--featured`, `.nav__link`); zero inline script code (only Tailwind CDN + deferred `script.js`); inputs min-height 48px

## SECTIONS
- header: sticky, 3px bottom border, `--surface-header`, `--z-header`; `--font-display` text logo, nav links (44px min target), `.btn--secondary` CTA, theme toggle, mobile `menu` hamburger -> dropdown (`--z-dropdown`) or full-screen modal (`--z-modal`)
- hero: flex col->row at `md`; uppercase `--font-display` `<h1>` with one keyword highlighted by flat pop-color marker `<span>`; subheadline; `.btn--primary` + `.btn--ghost`; rotated sticker badge; CSS-composed visual cluster (stacked bordered shapes/cards + Material icons); followed by flat contrasting marquee strip (`translateX` keyframe loop of short taglines separated by `star` icons, duplicate `aria-hidden="true"`)
- features: 3 `.card`s alternating flat fills (yellow / teal / blue) with black text, bordered pop-color icon tile, `<h3>`, 1-2 sentence copy
- how_it_works: 3 steps with oversized display numerals (`01`/`02`/`03`) in bordered pop-color squares, connected by dashed black line on desktop (hidden on mobile)
- testimonials: 3 `.card`s with alternating `-1deg`/`1deg` collage tilt (straighten on hover/focus), gold filled `star` row, quote, bordered colored square avatar with black initials, name + role
- pricing: 3 tiers (`$` prices, >=4 `check` features, 1 `.btn` each); middle featured tier has pop-color fill, `--shadow-lg`, `--border-width-thick`, rotated "MOST POPULAR" sticker badge (`rotate(-4deg)`, red fill, black text, 3px border) overlapping top edge
- faq: 5-6 real Q&As using native `<details>`/`<summary>` (`space-between`, 700 weight, 3px border, `--shadow-sm`, min-height 44px, `add` icon rotating 45deg into x when `[open]`, accent left border/fill shift)
- cta: large bordered panel with `--shadow-lg`, flat pop fill + black text, `<h2>`, email `.input-group` + `.btn--primary`
- footer: `--surface-footer` with light text in both modes; 3-4 link columns (Product, Company, Resources, Legal), 44px Material social buttons, copyright with auto-year

## DO / DONT
- do: ensure 0 horizontal overflow at 320px; allow emoji sparingly in marketing copy only (never as UI icons)
- dont: use ANY `linear-gradient`/`radial-gradient` (including skeletons, marquee, overlays), blur (`box-shadow` blur 0, no `filter: blur`, no `backdrop-filter`), radius > 2px, CSS Grid, inline SVGs, external images, `#ffffff` bg, or white body text on pop colors
