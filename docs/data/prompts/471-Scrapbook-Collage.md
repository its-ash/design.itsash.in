# THEME: Scrapbook / Collage
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Analog, Tactile, Layered, Handmade (Analog Craft Culture): paper cutouts, washi tape, polaroids, corkboard desk, handwritten journal notes.
- brand: coherent cozy, personal, journal-like English voice (e.g., "Paste your memories here"); placeholder images use polaroid frames with handwritten captions; no lorem ipsum.

## TOKENS
- light: (default): page base kraft/cork `--primary: #C4A882` with CSS-only layered `radial-gradient` cork speckles (never image files); `--bg-primary: #FFF8F0` (cream paper; never `#ffffff`, `#fefefe` max if near-white needed); `--bg-secondary: #F5D5D5` (washi pink); `--secondary: #4A6A8A` (denim blue); `--text-primary: #3A2A1A`; `--text-secondary: #6B6B6B` (pencil grey); `--text-success: #4CAF50` (marker green); `--text-error: #C0392B` (stamp red); `--tape-yellow: #E8D5A0`; `--accent-stamp-red: #C0392B`; `--border-default`, `--border-error`, `--border-success`.
- dark: ("midnight desk" cozy dark variant under `@media (prefers-color-scheme: dark)` & `.dark`; never pure black): deep walnut/charcoal cork bg (e.g., `#2B211A`), paper panels warm brown (`#3A2E22`), text warm cream (`#F5EDE0`), preserving WCAG AA contrast.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-paper: 2px 3px 5px rgba(0,0,0,0.15)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast` (strictly layered so collage items, accordions, overlays never conflict); torn-paper `clip-path: polygon(...)` irregular point clusters on dividers/panels; paper panels `border: none` with tape/pin artifacts, while buttons/inputs keep visible borders.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; rotation classes `.tilt-l`, `.tilt-r`, `.tilt-none` (`-3deg` to `5deg`; reduce to `+/-1deg` under 640px; disable rotations/shimmer/transforms under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Special Elite` (typewriter, `--font-type: 'Special Elite', monospace`, set as `--font-base` for body copy) and `Kalam` (handwritten, `--font-hand: 'Kalam', cursive`, for annotations, heading accents, polaroid captions, handwritten overlays).
- scale: handwritten `Kalam` text must meet WCAG AA contrast against textured backgrounds; magazine-cutout headings (`background: var(--bg-secondary)` strips, slight rotation, `box-shadow` edge); `Kalam` marker underlines via `text-decoration` or pseudo-element highlighter bars in `--tape-yellow` / `--bg-secondary`.
- icons: Google Material Symbols exclusively (no inline SVGs, no local icon files); washi tape (`::before`/`::after` with `var(--tape-yellow)`, slight opacity, `rotate()`, `clip-path` torn ends) and paper clips/pins (border rings, `border-radius`, gradients) must be pure CSS artifacts.

## COMPONENT OVERRIDES
- btn: `.btn` styled as paper/sticker buttons (cream bg, `--shadow-paper`, slight rotation on primary CTAs only, visible borders and high-contrast focus ring against busy collage); `.btn-danger` uses Stamp Red (`#C0392B`), distinct in both themes; loading uses animated Material Symbol spinner.
- card: `.card` / `.paper-panel` on `--bg-secondary` or cream paper, `border: none`, CSS tape/pin corner decoration, `--shadow-paper`, varied `.tilt-l`/`.tilt-r` classes; hover preserves rotation with `translateY(-2px)` + deeper shadow.
- other: `.polaroid` (cream border, thicker bottom edge, `--shadow-paper`, `Kalam` caption); `.sticker` (circular/badge markers with dashed or solid borders, used sparingly); `.input` styled as "lined journal" fields (bottom-rule in Pencil Grey `#6B6B6B`) with full-state borders/icons; theme toggle styled as paper "sticker" button; Tailwind/custom CSS mapped to tokens.

## SECTIONS
- header: nav with anchor links and paper-sticker theme toggle (`aria-pressed`, `aria-label`).
- hero: magazine-cutout headline, handwritten `Kalam` annotations, polaroid visual frames, tilted primary sticker CTA, CSS corkboard texture base.
- features: 3 tilted `.card`/`.paper-panel`s pinned with CSS tape/pins, Material Symbols, real cozy English copy.
- how_it_works: 3 steps (collapses to 1 column on mobile), numbered sticker badges.
- testimonials: 3 tilted quote panels / polaroids with handwritten `Kalam` captions.
- pricing: 3 tiers; one featured tier visually elevated with tape decoration, slight scale/rotation emphasis, and "Most Popular" sticker badge.
- faq: `<details>`/`<summary>` or ARIA custom accordion (`aria-expanded`), CSS-animated open/close, keyboard operable.
- cta: Final CTA / newsletter capture with lined-journal input states and Stamp Red error feedback.
- footer: secondary links + copyright on layered paper/cork styling.

## DO / DONT
- do: pad containers to compensate for rotated elements so nothing clips or overflows horizontally; reduce tilt to `+/-1deg` under 640px; keep all class/var/file names in English/ASCII.
- dont: use `#ffffff` or pure black; use inline SVGs even for washi tape, pins, or paper clips; use image files for cork texture; use lorem ipsum.
