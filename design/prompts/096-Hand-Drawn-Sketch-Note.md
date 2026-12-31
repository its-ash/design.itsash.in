# THEME: Hand-Drawn Sketch-Note (Art & Illustration)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Casual; authentic, informal, creative, notebook paper, doodles, pencil, casual and fun; Tailwind CSS or custom CSS in `@layer base, components, utilities`; light-first with mandatory "Midnight Sketchbook" dark mode (`localStorage` + `prefers-color-scheme`).
- brand: SketchNote Studio (playful web app turning plain notes into illustrated hand-drawn sketch-notes); casual, fun English sketch-note voice.

## TOKENS
- light: `--primary: #D12828` (red pencil); `--secondary: #0000FF` (ballpoint blue); `--bg-primary: #F4F1EA` (matte paper, never `#ffffff`, near-white `#fefefe`); `--bg-secondary: #FFFFA5` (highlighter yellow); `--text-primary: #0E2A5C` (ink navy); `--text-secondary: #333333` (graphite grey); `--text-success: #2E7D32` (pencil green); `--text-error: #D12828`; `--border-default: #333333`; `--border-error: #D12828`; `--border-success: #2E7D32`; `--paper-line: #ccc`.
- dark: Midnight Sketchbook (`.dark` and `@media (prefers-color-scheme: dark)`); `--bg-primary: #1B1B23` (dark graphite paper); `--text-primary: #F4F1EA` (paper-white ink); brightened red (e.g., `#FF7A7A`, never raw `#D12828` as text on dark); periwinkle blue replacing raw `#0000FF`; `--bg-secondary: #FFFFA5` retained behind dark text only; `--paper-line` low-opacity light grey; keep doodles, grain, and stains visible.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` plus hand-drawn wobble radius `255px 15px 225px 15px / 15px 225px 15px 255px` (varied slightly per component); hard-offset pencil `--shadow-sm`/`--shadow-md` (e.g., `3px 3px 0 var(--border-default)` or `4px 4px 0 var(--border-default)`, zero blur); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard`; gentle hover wiggle on doodle arrows; `prefers-reduced-motion` disables transforms, shimmer, spinner rotation, and doodle wiggles (opacity fallback).

## TYPOGRAPHY & ICONS
- fonts: `'Patrick Hand', cursive` (Google Fonts) bound to `--font-base`; optional 1 accent handwriting Google Font (e.g., Caveat) for annotations and quotes.
- scale: ink-bleed `text-shadow: 0 0 1px currentColor` on select display words + 1px outer box-shadow on ink borders; highlighter wash `linear-gradient(transparent 55%, var(--bg-secondary) 55%, var(--bg-secondary) 90%, transparent 90%)` with `-1deg` rotation behind key words (dark text only).
- icons: Google Material Symbols (`draw`, `gesture`, `check`, `close`, `menu`, `format_quote`, `light_mode`, `dark_mode`); zero inline SVGs, local icon files, or emoji icons.

## COMPONENT OVERRIDES
- btn: 2px graphite wobble border + hard pencil shadow, Patrick Hand label; hover grows shadow offset / translates 1-2px; active translates into shadow / `scale(0.97)` stamped feel; loading uses rotating dashed hand-drawn circle or animated Material Symbol; focus ring offset in `--secondary`; `.btn-danger` distinct red pencil styling in both themes.
- card: column flex on `#fefefe` or `--bg-primary`, 2px wobble border + hard-offset elevation; focus-within shifts border to `--secondary`; `.card--featured` uses `--bg-secondary` highlighter wash or thick highlighter top strip + rotated "Most Popular" sticker badge + larger scale/elevation.
- other: pure-CSS `.paper` utility (`linear-gradient(var(--paper-line) 1px, transparent 1px)` at `100% 1.5em`) + matte paper grain (layered gradients <= ~4% opacity); spiral binding (repeating radial-gradients/stacked circles on notebook edges); coffee ring stains (double radial-gradient rings in Hero + 1 later section); CSS stick figures (`border-radius: 50%` head + thin rotated rectangle torso/limbs); CSS doodle arrows; speech bubbles (wobble-radius + triangle pseudo-element tail); `.input-group` transparent bg + 2px graphite bottom border + ballpoint-blue wobble focus ring; optional modal with wobble scale if "Full details" opens one (never for FAQ).

## SECTIONS
- header: sticky `.paper` bar with 2px graphite bottom rule; Patrick Hand + `draw` Material Symbol wordmark, links (Features, How It Works, Pricing, FAQ), theme toggle, compact `.btn--primary`; mobile `menu` dropdown at `--z-dropdown`.
- hero: 2-col flex (stacks mobile); Left: accent-font kicker annotation, H1 with highlighter-marker effect on key phrase, playful subhead, dual CTAs (`.btn--primary` + `.btn--secondary`), 1-line social proof; Right: CSS stick-figure-at-desk doodle + speech bubble annotation + doodle arrow toward primary CTA + coffee-ring stain (`aria-hidden="true"`, `pointer-events: none`).
- features: doodle-underlined heading; 3 `.card`s (e.g., instant doodle library, ink-to-clean-vector cleanup, shareable sketch-notes), Material Symbol inside hand-drawn wobble circle, 2-3 sentence copy.
- how_it_works: 3 steps with oversized hand-drawn circled numbers (1, 2, 3), alternating `-1deg` / `+1deg` pinned-note rotations, connected horizontally by dashed pencil arrows (reoriented/hidden mobile).
- testimonials: 3 speech-bubble / torn-notebook cards with varied slight rotations (hover lifts/straightens), wobble borders, `format_quote` icon, quote, CSS wobble-circle initials avatar, name, role.
- pricing: 3 tiers (Doodler free, Sketcher `.card--featured`, Studio pro) with `check` (`--text-success`) and `close` (`--text-secondary`) feature lists; optional "Full details" links to FAQ or modal.
- faq: 5-6 real Q&As using `<h3>` + `<button aria-expanded aria-controls>` accordion with CSS open/close animation, rotating chevron/plus icon, border emphasis.
- cta: full-bleed highlighter-yellow wash (light) / dark equivalent; big accent-font headline, 1 supporting line, email `.input-group` + `.btn--primary` simulated submission -> "You're on the list!" + `aria-live`.
- footer: `.paper` bg with top graphite rule; wordmark + one-liner, link groups (Product, Company, Support) with hand-drawn wavy underline + `--secondary` hover, Material Symbol social row, copyright.

## DO / DONT
- do: build all doodles, spiral bindings, coffee stains, arrows, stick figures, paper grain in pure CSS with `aria-hidden="true"` and `pointer-events: none`; pair highlighter yellow `#FFFFA5` only with dark text.
- dont: use blurred drop shadows, pure `#ffffff` paper background, inline SVGs/images, raw `#D12828` or `#0000FF` text on dark backgrounds, or highlighter yellow behind light text.
