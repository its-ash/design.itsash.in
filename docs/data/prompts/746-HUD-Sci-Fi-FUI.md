# THEME: HUD / Sci-Fi FUI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s Sci-Fi HUD/FUI; futuristic, technical, wireframe, neon, data, transparent black, Iron Man interface; dark canonical default + Daylight Ops light mode; mandatory effects: glow, scanning animations, ticker text, blinking markers, fine 1px line drawing.
- brand: fictional mission-control/telemetry product; invent product, feature, step, testimonial names/roles, FAQ answers, prices; English copy only; `localStorage` key `hud-theme`.

## TOKENS
- light: `[data-theme="light"]` ("Daylight Ops", plus `@media (prefers-color-scheme: light)` fallback when no `data-theme`); `color-scheme: light`; `--primary: #0066CC`; `--secondary: #004C99`; `--bg-primary: #EEF3F6` (never `#ffffff`; `#fefefe` only if white unavoidable); `--bg-secondary: #E3EBF0`; `--text-primary: #0A141B`; `--text-secondary: #3E5A68`; `--text-error: #C40000`; `--border-default: rgba(0,102,204,0.45)`; `--grid-line: #C9D4DA`; `--glow-cyan: none`; `--glow-blue: none`; `--shadow-sm`/`--shadow-md`: soft neutral `rgba(10,30,50,0.15)`; subtle scanlines, lightened grid.
- dark: canonical default (`:root`), `color-scheme: dark`; `--primary: #00FFFF`; `--secondary: #0080FF`; `--alert: #FF0000` (decorative borders/glows/markers only); `--bg-primary: #030608`; `--bg-secondary: #0A1118`; `--panel-bg: rgba(0,0,0,0.8)`; `--text-primary: #DFF7FF`; `--text-secondary: #8FB8C6`; `--text-success: #00FF9C`; `--text-error: #FF5C5C`; `--border-default: rgba(0,255,255,0.5)`; `--border-subtle: rgba(0,255,255,0.25)`; `--border-error: rgba(255,0,0,0.7)`; `--border-success: rgba(0,255,156,0.6)`; `--grid-line: #333333`; `--glow-cyan: 0 0 5px rgba(0,255,255,0.8)`; `--glow-blue: 0 0 8px rgba(0,128,255,0.6)`; `--shadow-sm: 0 0 8px rgba(0,255,255,0.15)`; `--shadow-md: 0 0 20px rgba(0,255,255,0.3)`.
- shape: `--radius-sm: 2px`; `--radius-md: 2px`; `--radius-lg: 4px`; `--spacing-gap: 1.5rem`; 1px borders throughout; `clip-path` corner chamfers allowed; `--z-header: 900`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2,0.8,0.2,1)`; hero scanline 4-6s loop + hover one-shot scan sweep; `steps(2)` blinking markers paired with text; ticker `translateX(-50%)` pausing on hover/focus; connector line draw-in; `prefers-reduced-motion: reduce` disables ticker, scan, blink, draw-in, spinner rotation.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Orbitron', 'Share Tech Mono', monospace` (Orbitron 500, 700 for display headings, numerals, prices); `--font-base: 'Share Tech Mono', 'Courier New', monospace` (Share Tech Mono 400; satisfies monospace via Google Fonts, never system monospace alone).
- scale: fluid `clamp()` typography and spacing; breakpoints 640px, 768px, 1024px, 1280px.
- icons: Google Material Symbols Outlined via `<link>`; `dark_mode`/`light_mode`, `progress`, `check_circle`, `close`, feature/chevron/social icons; CSS-only decorative glyphs (brackets, `+` crosshairs, corner ticks, scanlines, data bars, `aria-hidden="true"`).

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--primary` fill + `--bg-primary` text), `.btn--ghost` (transparent + 1px `--border-default`), `.btn--danger` (alert-red family, distinct in both themes); hover brightness/glow + one-shot scan sweep; `:focus-visible` `outline: 2px solid var(--primary); outline-offset: 2px` + glow; `.is-loading` conic-gradient ring or rotating `progress`; `.is-success`/`.is-error` via `--text-success`/`--text-error`.
- card: `.hud-panel` / `.hud-panel--featured`; `--panel-bg` (dark) / `--bg-secondary` (light); 1px `--border-subtle`; L-shaped corner brackets via pseudo-elements; optional mono index header (`MODULE // 01`) + blinking marker; hover `--border-default`, `--shadow-md`, `translateY(-2px)`, single scanline sweep; `.is-loading` shimmer; `.is-empty` ("NO TELEMETRY AVAILABLE").
- other: custom CSS `@layer tokens, base, components, sections, utilities` (no external frameworks); `[data-theme]` on `<html>` (default dark, `[data-theme="light"]`); `.input-group` (commented `align-items: stretch` exception); documented `align-items` exceptions: `.input-group`, panel long-form text (`flex-start`), accordion answer text; conditional `<dialog>` (`rgba(0,0,0,0.8)` backdrop, `--z-modal`); FAQ must be accordion; BEM exclusively.

## SECTIONS
- header: fixed (`--z-header`), `rgba(0,0,0,0.8)` + blur with opaque fallback; bracketed mono wordmark; nav links (Features, How It Works, Testimonials, Pricing, FAQ) with 1px underline draw; theme toggle; mobile flex-column panel (`Esc` close, body scroll lock).
- hero: `min-height: calc(100svh - header height)`, column to row >=1024px; left: blinking marker + mono eyebrow (`SYSTEM v4.2 // ONLINE`), `--font-display` H1 with `--glow-cyan` on key phrase, `--text-secondary` mono subhead, `.btn--primary` ("Initialize System") + `.btn--ghost` ("View Specifications"); right: `.hud-panel` telemetry module with JS counters (nodes, uptime, latency throttled ~1s), CSS gradient sparkline/waveform, sweeping scanline, corner brackets, blinking markers; below: duplicated ticker (`ALL SYSTEMS NOMINAL // 12,804 NODES ACTIVE // UPLINK STABLE //`).
- features: `SEC.01 // CAPABILITIES` + H2 + intro; 3 `.hud-panel` cards in flex-wrap row: bracketed Material Symbol, `FEAT_01` to `FEAT_03`, title, copy, decorative data bar, staggered scroll reveal.
- how_it_works: `SEC.02 // PROTOCOL`; 3 steps with `01 02 03` inside bracket frames; 1px connector line (horizontal >=768px, vertical mobile) with animated draw-in on reveal.
- testimonials: `SEC.03 // TRANSMISSIONS`; 3 quote `.hud-panel`s with quote, CSS-only bracketed initials avatar, mono name + role, 5 tick markers rating.
- pricing: `SEC.04 // ACCESS LEVELS`; 3 `.hud-panel` tiers; middle `.hud-panel--featured` with `--border-default`, `--shadow-md`, blinking `RECOMMENDED` tag; `--font-display` price + period; `check_circle`/`close` icons; `.btn--primary` featured / `.btn--ghost` others; optional monthly/annual toggle (`aria-pressed` + animated price).
- faq: `SEC.05 // QUERIES`; 5 `.faq-item` accordion rows with rotating chevron + grid-rows or max-height expansion.
- cta: `SEC.06 // INITIALIZE`; full-width `.hud-panel` with strongest glow; H2, copy, `.input-group` email capture + `.btn--primary` ("Request Access"); submit simulates loading then `.is-success` + `aria-live` "ACCESS REQUEST TRANSMITTED" or inline invalid state.
- footer: 4 flex-wrap secondary columns (Product / Company / Resources / Legal) with underline draw; Material Symbols social row; `SYS.STATUS: ONLINE` + blinking success marker; bottom bar with year, legal/secondary links, back-to-top.
- extra: fixed 4-corner 1px HUD viewport frame (`pointer-events: none`, `aria-hidden`, hidden <480px); fixed 1px `var(--grid-line)` repeating-gradient background + radial vignette + optional subtle scanline overlay.

## DO / DONT
- do: tune dark mode first; apply `--glow-cyan` only to headings, labels, UI accents; degrade light mode gracefully (glows off, lighter grid, subtle scanlines); clip/hide viewport frame <480px for zero scroll at 320px; throttle JS telemetry ~1s.
- dont: use `#ffffff`; use `#FF0000` for readable error text (use `--text-error`); use body text glows; use inline SVGs, local icon files, emoji icons, or chart libraries.
