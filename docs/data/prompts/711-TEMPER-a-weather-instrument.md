# THEME: TEMPER: A Weather Instrument
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Weather/Nature, 2020s Contemporary; metaphor: "an instrument floating in the sky" (frosted-glass panels over slowly drifting atmospheric gradient); keywords: weather, nature, animated, glass, translucent, gradient, blur, grid-layout; effects: Blur, Glow, Glass Effect, Neumorphism, Gradients, Hover Effects; CSS techniques: CSS Grid, Flexbox, Backdrop Filter, Blend Modes, CSS Filters, Keyframes, Transitions, Transforms, Gradients, Box Shadows, Text Shadows, Border Radius, Aspect Ratio; CSS stack: hand-authored CSS via `@layer` (`tokens`, `base`, `layout`, `components`, `utilities`), no frameworks.
- brand: TEMPER; precision home weather instrument reading temperature, humidity, pressure, air quality into calm, glanceable insight; real English copy, no lorem ipsum; default mode: Light (Dark mandatory); `localStorage` key: `temper-theme`.

## TOKENS
- light: palette source `#DCE3F2`, `#7C87A6`, `#9FD8FF`; `--primary: #7C87A6`; `--secondary: #9FD8FF`; `--accent: #9FD8FF`; `--bg-primary: #DCE3F2` (never pure white); `--bg-secondary: #EDF2FA`; `--bg-elevated: #FEFEFE` (near-white only where needed); `--text-primary: #1A2238`; `--text-secondary: #4E5872` (darkened `#7C87A6` for >=4.5:1 on `#DCE3F2`); `--text-success: #1E7A5F`; `--text-error: #A93226`; `--border-default: rgba(124,135,166,.28)`; `--border-success: rgba(30,122,95,.55)`; `--border-error: rgba(169,50,38,.55)`; `--glass-bg: rgba(254,254,254,.55)`; `--glow-accent: 0 0 32px rgba(159,216,255,.45)`; `--shadow-sm: 0 1px 3px rgba(26,34,56,.10)`; `--shadow-md: 0 8px 28px rgba(26,34,56,.14)`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; palette `#1A2238`, `#141B2E`, `#070A14`; `--bg-primary: #070A14`; `--bg-secondary: #141B2E`; `--bg-elevated: #1A2238`; `--text-primary: #DCE3F2`; `--text-secondary: #9FD8FF`; `--text-success: #5BC8A6`; `--text-error: #FF8A7A`; `--border-default: rgba(159,216,255,.20)`; `--glass-bg: rgba(20,27,46,.55)`; `--shadow-sm: 0 1px 3px rgba(0,0,0,.40)`; `--shadow-md: 0 10px 32px rgba(0,0,0,.50)`.
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--spacing-gap: clamp(1rem, 2vw, 1.5rem)`; `--z-nav: 100`; `--z-dropdown: 200`; `--z-modal: 300`; `--z-toast: 400`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.4, 0, .2, 1)`; ambient orbs 20-30s drift loops; hero instrument panel 3-6s translateY float; all keyframes/transitions gated behind `@media (prefers-reduced-motion: no-preference)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Space Grotesk` (`--font-display`), `Inter` (`--font-base`).
- scale: fluid sizing via `clamp()`; breakpoints `640px`, `768px`, `1024px`, `1280px`.
- icons: Google Material Symbols (Outlined, variable font); glyphs: `thermostat`, `air`, `water_drop`, `partly_cloudy_day`, `radar`, `insights`, `check_circle`, `error`, `star`, `arrow_forward`, `close`, `light_mode`, `dark_mode`, `progress`.

## COMPONENT OVERRIDES
- btn: `.btn--primary` gradient `#9FD8FF` to `#7C87A6` with `--text-primary` label; `.btn--ghost` glass surface with `--border-default`; `.is-loading` renders border-based or animated Material Symbol `progress` pseudo-element spinner without dimension shift.
- card: `.card--glass` uses `--glass-bg`, `backdrop-filter: blur(14px) saturate(140%)`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; `@supports not (backdrop-filter: ...)` swaps `--glass-bg` for solid `--bg-secondary`; `.card--skeleton` + `.card--empty` defined.
- other: Ambient background layer: fixed behind content inside `isolation: isolate` wrapper with 3-4 blurred gradient orbs (`filter: blur()` + `mix-blend-mode: soft-light`/`overlay`) in `#9FD8FF`, `#7C87A6`, `#DCE3F2` (dark mode dims orbs and shifts blend to `screen`); Neumorphism: soft dual box-shadows from `--bg-primary` on theme toggle, step dials, stat chips in light mode, inner-glow in dark mode; Preorder modal (`--z-modal`, blurred dark backdrop, Material `close` icon, focus trap, Esc/overlay close, CSS-animated opening/open/loading/success/error/closing).

## SECTIONS
- header: sticky glass bar (`backdrop-filter`, `--z-nav`); TEMPER wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle (`light_mode`/`dark_mode`, `aria-live="polite"`), compact "Preorder" `.btn--primary`.
- hero: CSS Grid 2-col -> 1-col mobile; left: eyebrow chip ("Precision weather instrument"), H1 with subtle accent `text-shadow` (e.g., "Know the sky before it changes"), subheadline, "Preorder TEMPER" primary + "See how it works" ghost, micro-trust row; right: floating glass instrument panel (`aspect-ratio`, `--glow-accent`) with large readout (e.g., "21.4 deg"), CSS-only keyframe waveform/dial bars, stat chips (humidity, pressure, wind) with Material Symbols.
- features: 3 `.card--glass` (`repeat(3, 1fr)` -> `1fr` <768px); icon chip, title, copy covering sensing precision, atmospheric intelligence/forecasting, calm-by-design alerts.
- how_it_works: 3 steps with numbered neumorphic dials (`01`/`02`/`03`), desktop CSS pseudo-element connector line, stacked mobile; steps: place/sense -> interpret -> inform.
- testimonials: 3 glass quote cards; Material `star` ratings; CSS-generated gradient-circle initials avatars (no external images), quote, name, role.
- pricing: 3 weather-named tiers (e.g., Stratus / Cirrus / Cumulus); Monthly/Yearly toggle (`aria-pressed`, `aria-live`, yearly 20% off); middle tier featured ("Most popular" badge, `--glow-accent`, subtle desktop scale-up); `check_circle` feature lists; featured CTA opens Preorder modal.
- faq: 5-6 accordion items (`<details>/<summary>` or button + `aria-expanded`/`aria-controls`), chevron rotation, animated height.
- cta: full-width glass panel with gradient glow; email-capture `.input-group` exercising all states, simulated loading -> success/error in `aria-live`.
- footer: multi-col CSS Grid: brand blurb, 3 link groups (Product, Company, Support), Material icon social links (`aria-label`), legal bar with copyright.

## DO / DONT
- do: derive all tints/gradients/translucency solely from the 6 palette hexes (`#DCE3F2`, `#7C87A6`, `#9FD8FF`, `#1A2238`, `#141B2E`, `#070A14`); use CSS Grid for macro layout and Flexbox (`align-items: center` default) for internals; provide `@supports not (backdrop-filter: ...)` solid fallback.
- dont: place `#9FD8FF` text on light backgrounds; use inline SVGs, local icon files, emoji-as-icons, external images, or CSS frameworks.
