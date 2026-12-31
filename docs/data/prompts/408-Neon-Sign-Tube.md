# THEME: Neon Sign / Tube
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Heritage neon-tube signage; glowing tube strokes on dark ground, saturated pink/cyan/orange light bloom, subtle flicker & reflection; retro-vivid bar/nightlife mood with synthwave energy; signature moves: layered `text-shadow` bloom (`--tube-text-glow`) on display headlines + tube-stroke border & `box-shadow` bloom (`--tube-stroke`) on nav, primary buttons, and cards; dark = canonical, light = tuned "dayglow" variant.
- brand: Fictional custom neon sign studio (designs, hand-bends, ships custom neon signs for bars, venues, homes); confident, vivid, nightlife-flavored English copy, never corporate; no lorem ipsum.

## TOKENS
- light: Tuned "dayglow" (never `#ffffff`; use `#fefefe` max): `--bg-primary: #f2ecfa`; `--bg-secondary: #fefefe`; `--bg-surface-strong: #f8f3ff`; `--glass-tube: #ece2f9`; `--text-primary: #241636`; `--text-secondary: #5d4b78`; deepened text/border ink `--primary: #c90ea8`; `--secondary: #0890b0`; `--text-error: #c81e3c`; `--text-success: #067a92`; keep vivid `#ff2ee0`/`#24f0ff` only inside glow shadow layers; reduced-alpha glow shadows; dark focus ring.
- dark: Canonical mode: `--bg-primary: #0a0710`; `--bg-secondary: #150e22`; `--bg-surface-strong: #1f1530`; `--glass-tube: #2a1e3d`; `--primary: #ff2ee0` (neon pink); `--secondary: #24f0ff` (cyan); `--accent-orange: #ff9d2e`; `--text-primary: #fbeaff`; `--text-secondary: #c6a9d6`; `--border-default: rgba(255, 79, 216, 0.35)`; `--text-success: #24f0ff`; `--text-error: #ff3355`; `--border-success: rgba(36, 240, 255, 0.5)`; `--border-error: rgba(255, 51, 85, 0.5)`; white focus ring; `--text-error` must stay visually distinct from pink `--primary` in both modes.
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--radius-pill: 999px`; `--tube-stroke: 2px solid var(--primary)`; `--shadow-sm: 0 0 6px rgba(255,46,224,0.55), 0 0 2px rgba(255,46,224,0.9)`; `--shadow-md: 0 0 18px rgba(255,46,224,0.55), 0 0 40px rgba(255,46,224,0.30)`; `--shadow-lg: 0 0 32px rgba(36,240,255,0.45), 0 0 70px rgba(255,46,224,0.30)`; `--spacing-gap: 16px`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; CSS-only neon flicker keyframe on one hero word (brief opacity/glow dips, long steady loop); hover glow pulse on tube elements; smooth anchor scroll (`prefers-reduced-motion: no-preference`) with `scroll-margin-top`; disable flicker, glow pulses, transforms, and smooth scroll under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Poppins', system-ui, sans-serif` (400/500/600/700); `--font-display: 'Pacifico', cursive` (400); Google Fonts `<link>` only (drop `Futura` and `Brush Script MT`).
- scale: `--text-xs`..`--text-5xl`; `--tube-text-glow: 0 0 4px #fff, 0 0 12px var(--primary), 0 0 28px var(--primary), 0 0 48px rgba(255,46,224,0.5)`.
- icons: Google Material Symbols (Rounded): `menu`, `close`, `dark_mode`, `light_mode`, `star`, `check`, `expand_more`, `error`, `check_circle`, `mail`, `arrow_forward`, `progress_activity`, `person`, feature icons.

## COMPONENT OVERRIDES
- btn: pill radius (`--radius-pill`), `--tube-stroke` border + glow `box-shadow`; `.btn--primary` (pink tube stroke + pink glow), `.btn--secondary` (cyan tube stroke); hover brightness/shadow shift + `translateY(-1px)`; loading via rotating `progress_activity` or CSS spinner (~1.2s demo on pricing CTAs); no destructive actions on page (`.btn-danger` distinct in both modes if added).
- card: `--glass-tube` bg, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` to `--shadow-md`; `.card--skeleton` shimmer; `.card--empty` with Material icon.
- other: `.input` focus cyan ring via `box-shadow`, `.is-valid` cyan border + `check_circle`, `.is-invalid` error border + `error` icon + red text; Tailwind Play CDN for layout/spacing/responsive utilities only (no `tailwind.config` inline block, no Tailwind color utilities); BEM in `style.css`; no modal (FAQ = native `<details>`, feedback = inline + toast at `--z-toast`).

## SECTIONS
- header: sticky pill-shaped tube-stroke container; display-font wordmark with tube glow; anchors (Features, How It Works, Pricing, FAQ); theme toggle; CTA; mobile Material `menu` button (`aria-expanded`/`aria-controls`) opening panel at `--z-dropdown`.
- hero: badge chip; display headline with `--tube-text-glow` + flicker animation on exactly one accent word; subcopy; 2 CTAs (primary -> Pricing, secondary -> How It Works); CSS-only decorative neon tube element (glowing rounded tube ring or underline); low-opacity pink/cyan/orange radial-gradient light blooms; subtle reflection gradient below headline.
- features: 3 cards, Material icon inside tube-stroke ring, title, 2-3 sentences.
- how_it_works: 3 steps with numbered tube-circle badges (`01`/`02`/`03`) connected by glowing gradient tube line; title, copy.
- testimonials: 3 quote cards; 5-star ratings (`star` icons + accessible label), quote, name, role, initials avatar inside neon-ringed circle (no external images).
- pricing: 3 tiers with concrete prices, `check` icon feature lists, middle tier highlighted with orange (`--accent-orange`) "Most Popular" `.badge`, per-tier CTA triggering ~1.2s loading state then confirmation toast.
- faq: 5 real questions (production time, indoor/outdoor use, power draw, custom logos, warranty) as native `<details>`/`<summary>` with rotating `expand_more` chevron; no modal.
- cta: email capture form (label + input + button) with real-time validation, inline error/success, and toast confirmation.
- footer: brand blurb, 3 secondary link columns (in-page anchors or `href="#"` with accessible names), Material icon social links, copyright.

## DO / DONT
- do: validate both dark (canonical) and light ("dayglow") modes; keep `--text-error` distinct from pink `--primary` in both modes; confine vivid `#ff2ee0`/`#24f0ff` to glow layers in light mode.
- dont: use `#ffffff`; add `tailwind.config` or Tailwind color utilities; use inline SVGs, local icons, `Futura`, `Brush Script MT`, or modals; invent destructive actions.
