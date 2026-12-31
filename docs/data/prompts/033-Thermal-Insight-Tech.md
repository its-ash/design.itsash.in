# THEME: Thermal Insight Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Analytical, authoritative, industrial; Future Industrial era, Dark Tech & Cyber; infrared scanner operating UI with deep navy surfaces, HUD framing, emissive spectrum accents, monospaced technical typography.
- brand: Thermal Insight Tech (`THERMAL INSIGHT` wordmark); industrial infrared/thermal-analytics platform; authoritative technical English copy; no lorem ipsum (`href="#"` only for unspecified footer legal/social links).

## TOKENS
- dark: default/canonical in `:root`; `--primary: #FFC800` (thermal amber; pairs with `#050B26` button text); `--secondary: #00FF00`; `--bg-primary: #050B26`; `--bg-secondary: #0A1433`; `--text-primary: #FFFFFF`; `--text-secondary: #B8C4E8`; `--text-success: #00FF66`; `--text-error: #FF4D4D`; `--border-default: #1C2A5E`; `--border-error: #FF4D4D`; `--border-success: #00FF66`; `--spectrum-cool: #0000FF`; `--spectrum-mid: #00FF00`; `--spectrum-hot: #FF0000`; `--spectrum: linear-gradient(90deg, #0000FF, #00FF00, #FF0000)` (decorative only); `--spectrum-text: linear-gradient(90deg, #3D7BFF, #00E676, #FF4D4D)` (clipped text only, `@supports` fallback to `var(--primary)`).
- light: secondary Daylight Calibration mode via `.light` (`localStorage` + `prefers-color-scheme`); `--bg-primary: #EEF1F8` (never pure white); `--bg-secondary: #fefefe`; `--text-primary: #0A1433`; `--text-secondary: #3D4A73`; amber text `#8A6400`; `--spectrum-text: linear-gradient(90deg, #0033CC, #007A00, #C40000)`.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--spacing-gap: 1.5rem`; `--shadow-sm`; `--shadow-md` (dark ambient); `--glow-accent: 0 0 24px rgba(255,200,0,.35)`; `--glow-hot`; `--glow-cool`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; container `max-width: 1200px`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.4,0,.2,1)`; slow hero scanline sweep, blinking `● LIVE` indicator, nav spectrum underline sweep, `IntersectionObserver` scroll-reveal, sticky nav scroll border/shadow; all motion disabled under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `'Share Tech Mono'` (Google Fonts `<link>`, bound to `--font-base`, weight 400 only).
- scale: fluid `clamp()` sizing; hierarchy via size, `letter-spacing`, uppercase labels, and color only (never font weight).
- icons: Google Material Symbols only; glyphs `device_thermostat`, `sensors`, `query_stats`, `insights`, `notifications_active`, `format_quote`, `star`, `check`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `close`.

## COMPONENT OVERRIDES
- btn: `.btn--primary` `#FFC800` fill + `#050B26` label + `--glow-accent` hover; `.btn--spectrum` 1.5px `--spectrum` gradient border (double-background technique), transparent interior, `#FFFFFF` label; `.btn--ghost`; `.btn--danger` hot-red border/glow + warning icon + explicit label; uppercase mono text.
- card: `--bg-secondary`, 1px `--border-default`, `--radius-md`, `::before`/`::after` 1px corner-bracket HUD accents; hover `translateY(-2px)` + border/glow shift; `.card--featured` uses `--spectrum` gradient border, elevation/scale, `RECOMMENDED` badge.
- other: Tailwind CDN structural utilities + BEM component classes resolving to CSS vars; `.spectrum-text` (`background-clip: text; color: transparent`); CSS-only HUD corner brackets, crosshair `+` markers, 1px `linear-gradient` grid, `repeating-linear-gradient` scanlines; optional `View Live Demo` dialog using theme tokens.

## SECTIONS
- header: sticky nav; `device_thermostat` + `THERMAL INSIGHT` wordmark; anchor links with `--spectrum` underline sweep; `Toggle Daylight Calibration mode` toggle (`dark_mode`/`light_mode`); primary CTA; mobile hamburger (`menu`/`close`).
- hero: HUD-framed panel over 1px grid + scanline backdrop + radial thermal glow + slow scanline sweep; mono eyebrow (`// INFRARED INTELLIGENCE - LIVE`); `<h1>` with `.spectrum-text` key phrase; subheadline; `.btn--primary` (`Start Scanning`) + `.btn--spectrum` (`View Live Demo`); 3-metric stats strip (`±0.02 °C` resolution, `24/7` monitoring, `500+` deployed sensors); CSS-only thermal readout visual (layered spectrum radial-gradients, crosshair brackets, blinking `● LIVE` indicator).
- features: 3 HUD-bracketed cards (Predictive Maintenance, Real-Time Thermal Analytics, Automated Reporting) with bracketed icon chips (`sensors`, `query_stats`, `insights`), title, description.
- how_it_works: 3 numbered steps `01 / 02 / 03` (Capture -> Analyze -> Act); icons `sensors` -> `query_stats` -> `notifications_active`; horizontal `--spectrum` connector (vertical on mobile).
- testimonials: 3 quote cards with `format_quote`, 5x `star`, initials avatar in `--spectrum` circle, name, role, company.
- pricing: 3 tiers (`Scan`, `Insight`, `Enterprise`) with `check` feature lists & per-tier CTA; middle tier uses `.card--featured` (`RECOMMENDED` badge).
- faq: 5-question accordion with `expand_more` chevron rotating 180deg.
- cta: full-width panel with `--spectrum` gradient border + emissive glow; headline; email capture form + `.btn--primary`.
- footer: logo + tagline; 4 columns (Product, Company, Resources, Legal); Material Symbol social icons; dynamic copyright year.

## DO / DONT
- do: default to dark tokens in `:root` with `.light` Daylight Calibration swap; pair `#FFC800` fills with `#050B26` text; limit raw `#0000FF/#00FF00/#FF0000` to decorative gradients/borders/dividers and use `--spectrum-text` for clipped text; render all visuals/HUD details in pure CSS + Material Symbols; disable all motion under `prefers-reduced-motion: reduce`.
- dont: use `#0000FF` or `#FF0000` for body text or critical labels; use pure `#FFFFFF` for light `--bg-primary` or card surfaces (use `#EEF1F8` / `#fefefe`); vary font weight; use raster images, local icon files, or inline SVGs; include lorem ipsum.
