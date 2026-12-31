# THEME: Creative Voltage
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bold, creative, energetic Retro-Modern (2024-2026 Creative Energy); Retro & Pop; Dark-only mode
- brand: Coherent fictional creative studio or creative toolkit with consistent name, tagline, and realistic English copy; no lorem ipsum

## TOKENS
- light: NONE (Dark-only exception: `Light: No / Dark: Full`; define dark palette directly in `:root`; do NOT build a light palette, theme toggle, or `localStorage` persistence; keep tokens structured for future class-based extension)
- dark: `--primary: #0066ff` (electric blue, left panels/buttons); `--secondary: #d4ff00` (neon yellow, badges/callouts/featured pricing); `--bg-primary: #1a1a2e` (dark navy, page/right panels); `--bg-secondary: #232342` (lifted navy for cards); `--text-primary: #ffffff` (text on blue/navy only, never page bg; `#fefefe` if white surface needed); `--text-secondary: #b8b8d0`; `--text-success: #58e07d`; `--text-error: #ff6b6b`; `--border-default: rgba(255,255,255,0.16)`; `--border-error`/`--border-success` matching hues; `--accent-blue: #3388ff` (links/accents on navy); `--ink: #1a1a2e` (text on yellow); `--grey-dark: #333333` (text on yellow surfaces only); `--glow-yellow` & `--glow-blue` neon box-shadows
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap` (with scale); `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; Tailwind CSS (CDN) or `@layer`/`@apply` custom CSS mapped to `.btn`, `.card`, `.input-group`, `.neon-badge`, `.halftone`, `.panel--blue`, `.panel--dark` (BEM `.panel--dark`, not `.panel-dark`), `.accordion`, `.toast`
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms` (bold); `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (energetic overshoot); marquee CSS keyframe scroll (pauses on hover); disable marquee, transforms, shimmer, and smooth scroll under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Syne` (700, 800 -> `--font-display`), `Space Mono` (400, 700 -> `--font-base`), `Caveat` (600, 700 -> `--font-script`)
- scale: Hero H1 `Syne` 800 uppercase fluid `clamp()`; section headers echo split-panel motif (blue chip + navy chip); `Space Mono` for body, labels, numerals, code accents; `Caveat` for script flourishes/annotations
- icons: Google Material Symbols (Outlined); glyphs: arrow icon (Caveat annotation), `check` (pricing/valid), plus/minus icon rotation (FAQ), social icons (footer)

## COMPONENT OVERRIDES
- btn: `.btn` Space Mono 700 uppercase tracked, `--radius-sm`; `.btn--primary` (blue bg, white text), `.btn--neon` (yellow bg, `#1a1a2e` text), `.btn--ghost` (transparent, 2px border), `.btn--danger` (distinct coral/red); hover brightness + `--glow-yellow`/`--glow-blue`; 3px yellow focus ring visible on both blue and navy
- card: `.card` `--bg-secondary`, 1px `--border-default`, `--radius-md`; hover `-2px` + yellow/shadow glow; focus-within shifts border to `--secondary`; `.card--skeleton` shimmer; empty-state pattern
- other: `.neon-badge { background: #d4ff00; color: #1a1a2e; padding: 4px 12px; border-radius: 4px; font-weight: 700 }` (Space Mono 700 uppercase tracked); `.halftone { background-image: radial-gradient(circle, #000 1px, transparent 1px); background-size: 8px 8px; opacity: 0.1 }` (blue/light surfaces) + `.halftone--light` (white dots, opacity ~0.08 on navy); `.accordion` 200ms height animation; `.toast` at `--z-toast`; optional modal spec (200ms open/close, focus trap, Esc/backdrop close, e.g. hero showreel)

## SECTIONS
- header: Sticky nav, `Syne` 800 wordmark, anchor links, `.btn--neon` CTA, mobile hamburger (`aria-expanded`, animated panel)
- hero: Split panel (stack <768px): left `.panel--blue` + `.halftone` with `.neon-badge` eyebrow, `Syne` 800 uppercase `clamp()` H1, `Space Mono` subcopy, `.btn--neon` + `.btn--ghost`; right `.panel--dark` + `.halftone--light` with CSS-only collage (rotated `.neon-badge`s, halftone circle, mono "sticker" card, `Caveat` annotation + arrow icon)
- features: 3 wrapping `.card`s; Material Symbol in neon chip, `Syne` 700 title, `Space Mono` body, hover lift + yellow glow
- how_it_works: 3 steps with `01`/`02`/`03` `Space Mono` 700 numerals, dashed CSS connector line, icon + title + short copy (stacks on mobile)
- testimonials: 3 quote cards with oversized yellow quote glyph, quote, author + role, initials-avatar circle (no external assets; `picsum.photos` allowed only if photos preferred)
- pricing: 3 tiers; middle tier featured on neon yellow (`#d4ff00` bg, `#1a1a2e` text, "MOST POPULAR" badge); monthly/yearly toggle (`aria-pressed`, 200ms price swap, `aria-live` price region); `check` feature lists; per-tier CTA
- faq: 5-6 items `.accordion`, `<button aria-expanded>` + region, plus/minus Material icon rotation, 200ms CSS height animation
- cta: Full-bleed `.panel--blue` + `.halftone`; huge `Syne` headline, `Caveat` accent line, email `.input-group` form -> loading -> success/error
- footer: Dark navy; brand block, 3 link columns (Product, Company, Resources), Material social icons, `Space Mono` copyright
- extra: Marquee divider strip after Hero (repeating brand phrase, CSS keyframe scroll, duplicated content `aria-hidden="true"`, hover pause); section headers repeat blue-chip + navy-chip split-panel motif

## DO / DONT
- do: Put the canonical dark palette directly in `:root` (dark-only); render `.halftone`/`.halftone--light` via CSS radial gradients; keep `.panel--dark` BEM naming; pair yellow backgrounds strictly with `#1a1a2e` or `#333333` text
- dont: Build a light palette, theme toggle, or `localStorage` theme persistence; use `#ffffff` as a page background; use image files for halftones or inline SVGs
