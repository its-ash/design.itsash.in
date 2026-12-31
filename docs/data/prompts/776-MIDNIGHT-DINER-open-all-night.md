# THEME: MIDNIGHT DINER - open all night
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro-noir 24/7 diner; 2020s Digital Neumorphism (soft-UI); aged-cream light surfaces with extruded dual shadows vs deep midnight dark surfaces with luminous edges; neon-red signage glow, blurred gradient haze, backdrop blur; warm, wry film-noir English copy (e.g. "The griddle never sleeps.").
- brand: MIDNIGHT DINER - open all night; wordmark "MIDNIGHT DINER" with neon glow on "MIDNIGHT"; copyright "© 2025 MIDNIGHT DINER - open all night.".

## TOKENS
- light: `--primary:#ff5d5d` (signage/CTA/glow); `--secondary:#101826` (footer/dark inserts); `--bg-primary:#e8e4d8` (aged cream base); `--bg-secondary:#fefefe` (elevated near-white panels/menus, never `#ffffff`); `--text-primary:#0d1218`; `--text-secondary:#4a5261`; `--text-success:#2e7d32`; `--text-error:#b3261e`; `--border-default:rgba(13,18,24,0.14)`; `--border-success:#2e7d32`; `--border-error:#b3261e`; `--neu-light:rgba(255,255,255,0.9)`; `--neu-dark:rgba(13,18,24,0.25)`; `--shadow-neu:6px 6px 14px var(--neu-dark),-6px -6px 14px var(--neu-light)`; `--shadow-neu-inset:inset 4px 4px 10px var(--neu-dark),inset -4px -4px 10px var(--neu-light)`; `--glow:0 0 18px rgba(255,93,93,0.35)`; `--glow-strong:0 0 30px rgba(255,93,93,0.55)`.
- dark: `.dark` on `<html>`; `--bg-primary:#0d1218`; `--bg-secondary:#101826`; `--secondary:#0a0e14`; `--text-primary:#e8e4d8`; `--text-secondary:rgba(232,228,216,0.68)`; `--text-success:#7ddb92`; `--text-error:#ff8a8a`; `--border-default:rgba(232,228,216,0.16)`; `--border-success:#7ddb92`; `--border-error:#ff8a8a`; `--neu-light:rgba(255,255,255,0.05)`; `--neu-dark:rgba(0,0,0,0.6)`; `--primary:#ff5d5d`; redefine `--shadow-sm`/`--shadow-md` with deeper blacks.
- shape: `--radius-sm:10px`; `--radius-md:18px`; `--radius-lg:28px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`.
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; keyframes (gated under `prefers-reduced-motion: no-preference`): hero accent neon-sign flicker, CTA glow pulse, blurred radial-gradient orb drift, optional menu `translateX` marquee.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `'Bebas Neue', sans-serif` (`--font-display`, diner-signage headings) and `'Inter', sans-serif` (`--font-base`, body).
- scale: hero `h1` `clamp(3rem,8vw,6rem)` in `Bebas Neue`; fluid `clamp()` display/body scaling.
- icons: Google Material Symbols Rounded exclusively (enable `FILL` axis for filled glyphs like `star`); glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `nightlight`, `local_cafe`, `ramen_dining`, `directions_walk`, `receipt_long`, `local_dining`, `star`, `check`, `expand_more`, `error`, social icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `#ff5d5d` fill + `--glow` + `#0d1218` text (~6:1 AA; white on `#ff5d5d` allowed only at large display sizes); `.btn--ghost` uses cream/midnight surface + `--shadow-neu` + 1px `--border-default` hairline; hover `brightness()` shift + stronger glow; active `--shadow-neu-inset` + `scale(0.97)`; focus `2px solid var(--primary)` outline + `--glow`; `.btn--danger` visually distinct in both modes.
- card: neumorphic raised surface matching section bg + `--shadow-neu` + 1px `--border-default` hairline (`--bg-secondary` reserved for inset panels/dark bands); hover `translateY(-2px)` + shadow spread + accent glow; `:focus-within` shifts border to `--primary`.
- other: inputs use `--shadow-neu-inset`; sticky nav and overlays use `backdrop-filter: blur()`; FAQ accordion rotates `expand_more` 180deg and uses `--shadow-neu-inset` on open panel (single-open); `aria-hidden` blurred radial-gradient neon haze orbs behind sections; optional Reserve a Booth dialog.

## SECTIONS
- header: sticky neumorphic bar (`backdrop-filter: blur()`); `Bebas Neue` "MIDNIGHT DINER" wordmark (neon glow on "MIDNIGHT"); section links (`#features`, `#how-it-works`, `#testimonials`, `#pricing`, `#faq`), theme toggle (`dark_mode`/`light_mode`), "Order Now" `.btn--primary`; mobile `menu` hamburger overlay.
- hero: ~85vh min-height, centered flex column over drifting blurred orbs (`aria-hidden`); pill badge "OPEN ALL NIGHT · 24/7" (`nightlight`); `h1` with neon-flicker keyframe on one accent word; subcopy; dual CTAs "Grab a Booth" (`.btn--primary`) and "Browse the Menu" (`.btn--ghost`); optional menu marquee ticker.
- features: 3 `.card--interactive` cards (stacking on mobile): `local_cafe` (bottomless hot coffee), `ramen_dining` (comfort food till sunrise), `nightlight` (noir booths under neon).
- how_it_works: 3 numbered neumorphic circles joined by dashed pseudo-element connector (horizontal desktop, vertical mobile); `directions_walk` -> `receipt_long` -> `local_dining`.
- testimonials: 3 `.card`s with `star` ratings (`aria-label` e.g. "Rated 5 out of 5"), neumorphic initials-only avatar circles (no external photos), night-owl personas (night-shift nurse, touring bassist, insomniac novelist).
- pricing: 3 tiers: "Regular" (free), "Night Owl" (`.card--featured`, glow ring, "MOST POPULAR" badge, `scale(1.03)` desktop-only), "All-Nighter"; `check` feature lists + per-tier CTAs; featured card distinct in both themes.
- faq: 5-6 authored items (hours, walk-ins/reservations, vegetarian options, payment, Wi-Fi/outlets, late-night parking) in single-open accordion.
- cta: full-width `#0d1218` midnight band (dark even in Light mode) with `#e8e4d8` cream text, red neon glow headline, `.btn--primary`, "Join the Night Owl Club" `.input-group` email capture + toast.
- footer: `--secondary` surface (`#101826` light / `#0a0e14` dark) with cream text; link columns (Menu anchors, Company: About/Careers, Support: Contact/Help, Legal: Privacy/Terms, plus distinct `--text-error`/`--border-error` "Unsubscribe from late-night promos" action), Material social icons, copyright line.

## DO / DONT
- do: default to Light mode on first visit ignoring `prefers-color-scheme`, toggle `.dark` and persist in `localStorage` key `midnight-diner-theme`; use `@layer tokens, base, components, utilities;` without inline `tailwind.config`; pair `#ff5d5d` fills with `#0d1218` ink; use `#b3261e` for functional red text on cream; keep `<script defer src="script.js">` as sole script.
- dont: never use raw inline SVGs, local icon files, `#ffffff`, `#ff5d5d` as body text on `#e8e4d8` cream, inline `style` attributes, or lorem ipsum.
