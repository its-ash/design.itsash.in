# THEME: Scatterbrain
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern warm workshop wall of Post-it sticky notes; intentionally messy, brainstorm, playful, warm; cream wall (light) / night workshop (dark)
- brand: "Scatterbrain" playful collaborative brainstorming tool; coherent playful English copy

## TOKENS
- light: `--primary: #FFE066` (yellow sticky); `--secondary: #A5D8FF` (blue sticky); `--accent-pink: #FFC9C9`; `--accent-green: #B2F2BB`; `--accent-orange: #FFCC80`; `--accent-purple: #D0BFFF`; `--bg-primary: #F5F0E0` (cream wall); `--bg-secondary: #F7F5F0` (paper); `--text-primary: #2A2A2A`; `--text-secondary: #6B6353` (>=4.5:1 on cream); `--text-success: #2F6B3F`; `--text-error: #B3261E`; `--border-default: #E4DCC6`; `--border-error`; `--border-success`; `#FEFEFE` only if near-white needed
- dark: night workshop (`@media (prefers-color-scheme: dark)` + `.dark` class): warm dark wall bg `#2A2721` + cream text `#F5F0E0`; sticky-note cards either keep light pastel fills with `#2A2A2A` text OR use darkened pastels with `#F5F0E0` text (pairing + contrast must pass)
- shape: `--radius-sm: 4px` (sticky notes); `--radius-md: 8px`; `--radius-lg: 14px`; `--shadow-sm: 3px 3px 8px rgba(0,0,0,0.15)`; `--shadow-md: 6px 6px 16px rgba(0,0,0,0.2)` (offset direction required, never symmetric blur-only); `--spacing-gap: 1.2rem` (dense compact grid); `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 200ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy overshoot); reduced-motion disables scales, rotations, shimmer (instant visible feedback only)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Shrikhand', cursive` (hero headline + section titles only); `--font-base: 'Caveat', cursive` (body, labels, buttons, nav, footer); Google Fonts `<link>`
- scale: hero Shrikhand `clamp(2.5rem, 6vw, 4.5rem)`; Caveat body >=1.25rem (`line-height >= 1.5`); smallest labels/nav >=1.1rem; buttons >=1.25rem
- icons: Google Material Symbols exclusively (`dark_mode`, `light_mode`, plus UI/feature icons)

## COMPONENT OVERRIDES
- btn: Caveat >=1.25rem; primary `#FFE066` fill + `#2A2A2A` text; hover `scale(1.03)` (200ms) + shadow lift; active `scale(0.97)` with `--ease-standard` overshoot; focus 2px solid + 2px offset; distinct `.btn-danger` in both themes
- card: `.sticky-note` used across Features, How It Works, Testimonials, Pricing; pastel fills rotated so adjacent cards differ; `--radius-sm` (4px), `--shadow-sm` (3px offset), `#2A2A2A` text; predefined CSS rotation classes (`--tilt-l`, `--tilt-r`, `-6deg` to `6deg`, baseline `-2deg` to `3deg`, no two adjacent share angle); hover `translateY(-2px)`/`scale(1.03)` + `--shadow-md` + straightens to `rotate(0)`; focus-within highlight; `.sticky-note--skeleton` shimmer; empty state pattern
- other: Tailwind CSS or `@layer`/`@apply` mapped to tokens, BEM only; `.input-group` paper fill (`#F7F5F0` or `#FEFEFE`) + `#2A2A2A` text in light mode, Caveat >=1.25rem; accessible FAQ accordion `<button aria-expanded aria-controls>` + rotating Material chevron + smooth CSS height transition (NOT a modal)

## SECTIONS
- header: nav + visible theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, dynamic `aria-label`)
- hero: Shrikhand headline, Caveat subheading, primary + secondary CTAs, decorative tilted sticky-note accents
- features: 3 `.sticky-note` cards, distinct pastel color per card, Material icon, title, short copy
- how_it_works: 3 numbered steps as tilted sticky notes with oversized handwritten numbers
- testimonials: 3 rotated quote notes with attributions
- pricing: 3 tiers as sticky-note cards; middle `.pricing-card--featured` (`rotate(0)`, `--shadow-md`, CSS-only "Most Popular" badge/tape strip)
- faq: accessible accordion (4-6 items, NOT a modal)
- cta: bold Shrikhand banner with email `.input-group` + submit button
- footer: brand block, secondary links (About, Blog, Contact, Privacy, Terms), Material icon social links, theme toggle

## DO / DONT
- do: apply `overflow-x: clip` (or safe gutters) on body/main so rotated cards never cause horizontal scroll at 320px; store all tilts/rotations in CSS classes; use BEM everywhere
- dont: never use `style="..."` for tilts; never use `#FFFFFF`; never use Shrikhand for body copy; never set Caveat body <1.25rem (labels <1.1rem); never use symmetric blur-only shadows; never use a modal for FAQ; never use inline SVGs or emoji icons
