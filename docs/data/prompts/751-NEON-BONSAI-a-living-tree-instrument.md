# THEME: NEON BONSAI - A Living Tree Instrument
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary; organic bonsai calm fused with synth hardware precision; neon-lit tree behind fogged glass, luminous, tactile, calm confidence (not aggressive EDM); zero external images, pure CSS visuals
- brand: NEON BONSAI (Neon Bonsai Labs), fictional living-tree synth instrument grown from real bonsai light, touch, and growth data; English copy; Tailwind CDN allowed for layout utilities only (Flexbox layout; CSS Grid forbidden except FAQ `grid-template-rows: 0fr/1fr`); BEM throughout

## TOKENS
- light: default primary theme; `--primary: #4dd8ff`; `--secondary: #9be8ff`; `--bg-primary: #cfe9f5` (pale ice canvas, never `#ffffff`; `#fefefe` only for elevated solid surfaces); `--bg-secondary: #fefefe`; `--glass: #050608f0` (deep glass, pair ONLY with light text); `--glass-soft: #0d141bcc`; `--text-primary: #050608`; `--text-secondary: #3f5563`; `--text-on-glass: #cfe9f5`; `--text-success: #0c7a43`; `--text-error: #b3261e`; `--border-default: rgba(5,6,8,0.12)`; `--border-error: #b3261e`; `--border-success: #0c7a43`; `--border-glow: rgba(77,216,255,0.5)`; `--shadow-glow: 0 0 32px rgba(77,216,255,0.35)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary: #050608`; `--bg-secondary: #0d141b`; `--glass: #0d141bcc`; `--glass-soft: #050608f0`; `--text-primary: #cfe9f5`; `--text-secondary: #8fa9bd`; `--text-on-glass: #cfe9f5`; `--text-success: #5ce6a4`; `--text-error: #ff8a80`; `--border-default: rgba(155,232,255,0.16)`; `--border-error: #ff8a80`; `--border-success: #5ce6a4`; shared `--border-glow` & `--shadow-glow`
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--shadow-sm`; `--shadow-md`; `--shadow-glow`; `--spacing-gap: 1.5rem`; `--z-ambient: 0`; `--z-nav: 100`; `--z-dropdown: 200`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; IntersectionObserver fade-up reveals; `prefers-reduced-motion: reduce` disables orb drift, equalizer pulses, shimmer, scroll-cue bounce, reveal animations (retain opacity fades only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display: 'Space Grotesk'` (500-700); `--font-base: 'Inter'` (400-600)
- scale: fluid `clamp()`/`%`/`rem`; neon `text-shadow` on display accents on dark surfaces only
- icons: Google Material Symbols (Rounded) via `<span class="material-symbols-rounded">`; glyphs: `spa`, `graphic_eq`, `content_cut`, `piano`, `tune`, `auto_awesome`, `play_arrow`, `arrow_forward`, `check_circle`, `close`, `menu`, `dark_mode`, `light_mode`, `mail`, `keyboard_arrow_down`, `format_quote`, `progress_activity`, `park`, `water_drop`

## COMPONENT OVERRIDES
- btn: `.btn--primary` `#4dd8ff -> #9be8ff` gradient fill, dark text, subtle glow; `.btn--secondary` glass/outline adapting per contrast pairing; `.btn--ghost`; `.btn--danger` defined in CSS even if unused; loading swaps label for rotating `progress_activity` icon
- card: `.card--glass` with `--glass-soft` + `backdrop-filter: blur(14px) saturate(1.3)` (`-webkit-` fallback), 1px `--border-default`, subtle inset highlight; hover `translateY(-4px)` + `--shadow-glow`; `.card--featured` on deep `--glass` with `--border-glow` + `--shadow-glow`; `.card__skeleton` shimmer + `.empty-state` (Material Symbol + guidance) defined in CSS
- other: 2-3 fixed blurred (`filter: blur(90px)`, low opacity) radial cyan/ice orbs at `--z-ambient`; `.section-eyebrow`; exactly 1 modal (hero "Hear It Play" opens centered demo `.modal__panel`); `.faq__trigger` accordion (`grid-template-rows: 0fr/1fr`)

## SECTIONS
- header: sticky frosted glass (`--z-nav`), skip-to-content link, `spa` + "NEON BONSAI" wordmark, links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`light_mode`/`dark_mode`), `.btn--primary` "Start Growing" -> `#pricing`; <768px collapses behind `menu` icon into flex-column panel
- hero: `#hero`, full-viewport centered flex column over ambient orbs; large `.card--glass` (deep `--glass`) with eyebrow chip "A LIVING TREE INSTRUMENT", H1 "The synthesizer you grow from a seed." (accent word gradient/glow), subcopy, pure-CSS equalizer (staggered `scaleY` bars + faux `div` knobs/sliders, `aria-hidden="true"`), 2 floating glass stat chips ("Growth engine: active", "128 synth voices"), `.btn--primary` "Start Growing" + `.btn--secondary` (`play_arrow`) "Hear It Play" (opens demo modal), `keyboard_arrow_down` scroll cue
- features: `#features`, eyebrow "FEATURES", H2 "An instrument that grows with you", lead + 3 `.card--glass` in wrapping flex row: "Photosynthetic Synthesis" (`spa`), "Prune to Sculpt" (`content_cut`), "Glass-Grown Visualizer" (`graphic_eq`)
- how_it_works: `#how-it-works`, H2 "From seed to setlist in three moves.", 3 steps in flex row with gradient connector lines (column mobile), large gradient numerals + icons: "01 Plant" (`park`), "02 Tend" (`water_drop`), "03 Perform" (`piano`)
- testimonials: `#testimonials`, H2 "Grown by people who play.", 3 `.card--glass` quote cards: `format_quote`, gradient circular initial avatar, name, role (ambient producer, film composer, sound designer), 1 specific sentence of praise
- pricing: `#pricing`, H2 "Pick your pot.", 3 wrapping tiers: "Seedling - $0" (1 tree, 8 voices, growth tracker, community patch garden, `.btn--secondary` -> `#final-cta`); "Bonsai - $12/mo" (`.card--featured` deep `--glass`, `--border-glow`, `--shadow-glow`, "Most Grown" badge, slight scale-up, `.btn--primary`, unlimited trees, 128 voices, stem & MIDI export, live performance mode); "Grove - $29/mo" (Bonsai + DAW plugin suite, 4-seat studio share, priority "gardener" support, `.btn--secondary` -> `#final-cta`)
- faq: `#faq`, H2 "Questions, answered in the open.", 5 `.faq__trigger` accordion items: real plant involved, music theory or green thumb needed, export formats (stems/MIDI), running without sensor kit, dormant/reshaped tree patches
- cta: `#final-cta`, full-width glowing glass panel, H2 "Your first patch is a seed.", email `.input-group` + privacy microcopy; valid submit runs loading -> success (`check_circle`) with `aria-live="polite"` confirmation
- footer: deep glass, 4 wrapping flex columns (brand + "Sound, cultivated."; Product; Company; Connect social icon buttons with `aria-label`); bottom bar: copyright 2025 Neon Bonsai Labs + Privacy, Terms, Contact (`href="#"`)

## DO / DONT
- do: keep dark glass (`#050608f0`, `#0d141bcc`) strictly paired with light text (`#cfe9f5`/`#9be8ff`), and light surfaces (`#cfe9f5`, `#fefefe`) with dark text (`#050608`); default every flex container to `align-items: center` (comment exceptions)
- dont: render `#9be8ff` as text on light backgrounds (restrict cyan on light to fills, borders, glows, and gradient CTA bg with dark text); use Tailwind arbitrary values for tokens; use CSS Grid outside FAQ `grid-template-rows: 0fr/1fr`; use external images, inline SVGs, or local icon files
