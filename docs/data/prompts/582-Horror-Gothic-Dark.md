# THEME: Horror / Gothic Dark
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Gothic Horror era; ominous, dramatic, intense, mysterious, haunted; deep dark `#1A0000` grunge backgrounds, blood-red accents, gothic blackletter display typography, dripping-blood effects, low-key shadows, distressed overlays, drifting fog/mist; dark-only (no light theme, no theme toggle; renders identically dark under both `prefers-color-scheme` values).
- brand: invent one coherent dark-horror fictional brand (e.g., gothic horror game, haunted event, dark-fiction reading platform, or horror streaming service) consistent across all sections; author original clear gothic-horror English copy.

## TOKENS
- light: none (dark-only exception; `:root` defines the dark palette directly).
- dark: `--primary: #FF5050` (blood red; pairs with `#1A0000` text on filled CTAs); `--secondary: #8B0000` (dark crimson); `--bg-primary: #1A0000` (deep blood + grunge texture); `--bg-secondary: #330000` (dark red cards); `--text-primary: #FFFFFF`; `--text-secondary: #C9BDBD` (muted bone-grey, >=4.5:1); `--text-success: #8FD694` (pale spectral green); `--text-error: #FF3B3B` (distinct harsh red); `--border-default: rgba(255, 80, 80, 0.28)`; `--border-success` / `--border-error` matching text tokens.
- shape: `--radius-sm: 0px`, `--radius-md: 2px`, `--radius-lg: 4px` (sharp gothic corners; optional `clip-path` pointed coffin corners on featured elements); `--shadow-sm`, `--shadow-md`: deep black + blood-red glow (`0 8px 24px rgba(0,0,0,0.85)`, `0 0 32px rgba(139,0,0,0.35)`); `--spacing-gap`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional `--ease-eerie`; CSS-only flicker keyframes on hero `h1` & final CTA `h2` (<=3 flashes/sec per WCAG 2.3.1), drip animations on dividers, 20-40s radial-gradient fog/mist drift loops; all disabled under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Pirata One` or `Grenze Gotisch` (`--font-display`, headings ONLY); `IM Fell English` or `Cormorant Garamond` (`--font-base`, body copy, buttons, UI labels; blackletter forbidden on body/buttons/labels).
- scale: fluid `clamp()` display/body; `text-shadow: 0 0 10px rgba(255,0,0,0.5)` on hero `h1`.
- icons: Google Material Symbols (`menu`, `close`, `expand_more`, `check`, `format_quote`, `star`, `mail`, `error`, `progress_activity`); zero inline `<svg>` in HTML (drip SVG shapes permitted ONLY as data-URI masks, `clip-path`, or `background-image` inside `style.css`).

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#FF5050` fill, `#1A0000` text); `.btn--ghost` (transparent, `1px solid var(--primary)`, `var(--primary)` text); `.btn--danger` (`#8B0000` fill, `#FFFFFF` text); hover intensifies blood-red glow (`0 0 16px rgba(255,0,0,0.45)`).
- card: `.card` (`--bg-secondary`, `1px solid var(--border-default)`, optional distressed border); `.card--featured` (`var(--primary)` border, red glow); `.card--skeleton`; `.card--empty`.
- other: Tailwind CDN or custom CSS with BEM only; grunge/distress via CSS-only layered repeating-linear-gradients, radial vignettes, or base64 noise data-URI (no external image files); `filter: contrast(1.2) brightness(0.8)` allowed ONLY on decorative backdrop/texture layers (never text containers); input focus glow `box-shadow: 0 0 0 3px rgba(255,80,80,0.25)`; legal `.modal` (`rgba(10,0,0,0.85)` backdrop, fade + scale from `0.96`, `--z-modal`).

## SECTIONS
- header: sticky solid `#1A0000` bar with red bottom border; `--font-display` brand wordmark; anchor nav (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`); `.btn--primary` CTA; mobile `menu` toggles `--z-dropdown` panel.
- hero: `min-height: 90vh`, layered fog pseudo-elements + grunge bg (`aria-hidden`), flickering blackletter `h1` with red text-shadow, `--text-secondary` subheadline, `.btn--primary` (`#pricing`) + `.btn--ghost` (`#features`), CSS dripping-blood bottom divider, optional scroll cue.
- features: 3 `.card`s (1-col mobile -> 3-col desktop); glowing blood-red Material icon medallion, `h3`, description.
- how_it_works: 3 steps with Roman numerals (`I`, `II`, `III`) in blood-red medallions connected by dripping vein line (horizontal desktop, vertical mobile), icon, `h3`, copy.
- testimonials: static 3-card grid (no auto-rotating carousel); `format_quote`, quote, author + role, 5 `star` icons with `aria-label`.
- pricing: 3 on-theme tiers (e.g., The Novice / The Acolyte / The Necromancer); middle `.card--featured` with `var(--primary)` border, red glow, `Most Cursed` badge; `check` (included) & `close` (excluded) icons; CTA per tier.
- faq: 5-6 `<details>`/`<summary>` or ARIA accordion items (`expand_more` 180deg), gothic voice.
- cta: full-width fog band, flicker-accented `h2`, email `.input-group` (visible label, `.btn--primary` submit -> ~1s `.is-loading` -> success message/`--z-toast` toast).
- footer: brand + tagline; `Explore`, `Company`, `Legal` columns; Material Symbol social links; current-year copyright; `Terms of the Covenant` / `Privacy` links open `.modal`.

## DO / DONT
- do: use BEM across all files; cap hero/CTA flicker at <=3 flashes/sec; build grunge/noise/drips via CSS only.
- dont: add light mode or theme toggle; use blackletter display font for body text, buttons, or UI labels; apply contrast/brightness filters to text-holding containers; put inline `<svg>` in HTML; use auto-rotating testimonial carousels.
