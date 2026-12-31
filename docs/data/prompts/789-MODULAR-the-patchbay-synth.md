# THEME: MODULAR: The Patchbay Synth
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s warm neumorphic audio/music hardware aesthetic; tactile synth-hardware motifs (knobs, jack sockets, patch cables), soft gradients, tactile hover feedback; Light mode is primary first-visit default.
- brand: `MODULAR` ("the patchbay synth"); all user-facing copy in English; no lorem ipsum.

## TOKENS
- light: default first-visit presentation regardless of `prefers-color-scheme`; `--primary: #3e2c1a` (deep brown: primary surfaces/buttons); `--secondary: #8a7050` (warm tan accent; never raw as body text on `#d8cfc0`); `--bg-primary: #d8cfc0` (warm cream canvas; `#fefefe` only where near-white needed, never `#ffffff`); `--bg-secondary: #fefefe` (elevated card surfaces); `--text-primary: #171310`; `--text-secondary` (darkened `#8a7050`, e.g. `#5c4630`, >=4.5:1 on cream); `--text-success` (e.g. `#2f6b4a`); `--text-error` (rust red, e.g. `#b3402b`); `--border-default: rgba(62,44,26,0.18)`; `--border-success`, `--border-error`; `--gradient-warm: linear-gradient(135deg, #3e2c1a, #2c1e10)`; `--gradient-cable: linear-gradient(90deg, #8a7050, #d8cfc0, #8a7050)`; `--gradient-panel` (subtle radial warmth).
- dark: `.dark` class selector (`localStorage` key `modular-theme`, first visit defaults to Light); `--bg-primary: #1c130a`; `--bg-secondary: #2c1e10`; `--text-primary: #d8cfc0`; `--text-secondary: #a8906d`; flipped neu shadows (cream-tinted highlight, near-black dark shadow).
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--shadow-sm`, `--shadow-md`; `--shadow-neu-out` (dark `rgba(23,19,16,...)` bottom-right + light `rgba(254,254,254,...)` top-left); `--shadow-neu-in` (inset for inputs, sockets, pressed states); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; breakpoints `640px`, `768px`, `1024px`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; knob rotation on hover, subtle animated cable signal flow, modal scale from `0.96`; `prefers-reduced-motion: reduce` disables or reduces all animations including cable signal flow.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-heading: 'Space Grotesk'`; `--font-base: 'Inter'`; `--font-mono: 'Space Mono'` (synth-panel labels like `"MOD-01"`, `"PATCH 03"`, `"OUT"`, prices).
- scale: fluid `clamp()` typography; clean hand-authored CSS or Tailwind mapped 1:1 to CSS variables; strict BEM.
- icons: Google Material Symbols (Rounded); glyphs: `dark_mode`, `light_mode`, `cable`, `tune`, `graphic_eq`, `album`, `check_circle`, `expand_more`, `close`, `star`, `progress_activity`; no inline SVGs, local files, or emoji icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-warm`, `#d8cfc0` text; hover `brightness(1.08)` + `translateY(-1px)`; active `scale(0.97)` + `--shadow-neu-in`); `.btn--secondary` (raised neu cream + `--text-primary`, expands shadow on hover, presses inward on active); `.btn--danger` distinct in both themes; `:focus-visible` 2px `--secondary` outline, 3px offset; `.is-loading` spinning `progress_activity`.
- card: `.card` neumorphic raised surface (`--radius-lg`), hover `translateY(-2px)` + expanded neu shadow; `:focus-within` border highlight; `.skeleton` shimmer + `.card--empty`.
- other: `.input-group` visible `<label>` + inset neu `<input type="email">` + `aria-live="polite"` error + `"You're on the list"` confirmation; `.modal` (`rgba(23,19,16,0.6)` backdrop blur, 800ms simulated `"demo loading"` spinner -> demo content); `.faq__item` allows multiple open simultaneously (`grid-template-rows: 0fr -> 1fr`).

## SECTIONS
- header: sticky; `"MODULAR"` (Space Grotesk, letter-spaced) + mono subtag `"the patchbay synth"`; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`), compact `.btn--primary` `"Pre-order"`; mobile hamburger opens full-screen flex overlay at `--z-dropdown`.
- hero: split flex (copy left, pure CSS synth panel right; stacks on mobile); left: mono badge `"OS 2.0 - NOW SHIPPING"`, `h1` featuring `"MODULAR"` + gradient-text accent word, subheadline, `.btn--primary` `"Pre-order - $499"` + `.btn--secondary` `"Watch the demo"` (opens `.modal`); right (`aria-hidden="true"`, no images/SVG): neu slab with `conic-gradient` knobs (rotate on hover), inset `radial-gradient` jack sockets, thick `--gradient-cable` pseudo-element patch cables with subtle animated signal flow.
- features: 3 cards (flex row -> col) linked on desktop by decorative gradient cable; `cable`, `tune`, `graphic_eq` inside neu sockets + mono module label (`"MOD-01"`) + `h3` + patch matrix, analog-modeled engine, CV/MIDI connectivity copy.
- how_it_works: 3 numbered `"rack modules"` (`01`-`03` mono numerals) connected by gradient patch cable: `"Patch it"` -> `"Shape it"` -> `"Play it"`.
- testimonials: 3 neu quote cards with CSS gradient circle initials avatars, producer/engineer names & roles, 5 `star` ratings.
- pricing: 3 tiers (`MODULAR Kit`, `MODULAR Studio` featured with gradient ring + `"Most Popular"` badge + `.btn--primary`, `MODULAR Lifetime`); mono prices, `check_circle` feature lists, fine print under grid.
- faq: 6 items (DAW/standalone compatibility, shipping regions, warranty, firmware updates, returns, system requirements); multiple open allowed.
- cta: full-width `--gradient-warm` panel with `#d8cfc0` cream text, `h2`, subline, `.input-group` newsletter, decorative CSS jack/cable accents.
- footer: wordmark + tagline, secondary link groups (`Product`, `Resources`, `Company`: docs, community, support, privacy, terms), Material Symbol social icons, dynamic JS year copyright, 44px touch-target links.

## DO / DONT
- do: default first visit to Light mode regardless of `prefers-color-scheme`; darken `#8a7050` for light secondary copy; clip decorative cables/gradients so `>=320px` viewports have zero `overflow-x`.
- dont: use `#ffffff`, raw `#8a7050` as body text on `#d8cfc0`, inline SVGs, emoji icons, or external/local images.
