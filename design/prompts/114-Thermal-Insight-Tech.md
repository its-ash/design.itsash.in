# THEME: Thermal Insight Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; Future Industrial; calibrated infrared camera HUD / thermal analysis console; monospaced telemetry labels, crosshair reticles, spectrum temperature bars, emissive glows, wireframe overlays
- brand: "Thermal Insight Tech" (`THERMAL//INSIGHT` wordmark), industrial thermal-imaging and infrared analytics platform; realistic English copy, no lorem ipsum

## TOKENS
- light: none (Dark-Only exception: `color-scheme: dark` in `:root`; no light tokens, no theme toggle, no `localStorage` persistence, no `prefers-color-scheme` branching; `#fefefe` rule void)
- dark: `:root` unconditional; `--primary: #FFC800` (thermal amber; CTAs, highlights, focus, HUD labels; fills pair with `#050B26` text); `--secondary: #0000FF` (decorative gradient/glow only, never text on dark); `--bg-primary: #050B26` (deep space navy); `--bg-secondary: #0A1238` (elevated panel); `--text-primary: #FFFFFF`; `--text-secondary: #A9B4D8`; `--text-success: #00FF00`; `--text-error: #FF5C5C` (accessible hot red; raw `#FF0000` decorative only); `--border-default: rgba(255,255,255,0.14)`; `--border-error: #FF5C5C`; `--border-success: #00FF00`; `--spectrum-cool: #0000FF`, `--spectrum-mid: #00FF00`, `--spectrum-hot: #FF0000`; `--spectrum-gradient: linear-gradient(90deg, #0000FF, #00FF00, #FF0000)` (bars/borders); `--spectrum-gradient-text: linear-gradient(90deg, #4D7CFF, #00FF66, #FF4D4D)` (brightened stops for >=3:1 text); `--glow-primary: 0 0 24px rgba(255,200,0,0.25)`; `--glow-spectrum: 0 0 24px rgba(0,255,127,0.20)`; `::selection` `--primary` bg + `#050B26` text; faint fixed body grid via `repeating-linear-gradient` ~3% white opacity
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.40)`, `--shadow-md: 0 8px 32px rgba(0,0,0,0.50)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; container ~1200px
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables scanlines, shimmer, reveals, spinners, transforms, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Share Tech Mono', 'Courier New', monospace` (Google Fonts Share Tech Mono for headings, body, HUD labels)
- scale: fluid `clamp()` sizing; breakpoints ~768px, ~1024px; `.text-spectrum` clips `--spectrum-gradient-text` to hero H1 and partial wordmark
- icons: Google Material Symbols (Outlined); signatures: `thermostat`, `sensors`, `psychology`, `notification_important`, `format_quote`, `check_circle`, `cancel`, `error`, `close`, `menu`, `mail`, `rss_feed`, `public`

## COMPONENT OVERRIDES
- btn: `--radius-md`, uppercase mono with letter-spacing; `.btn--primary` (`--primary` bg, `#050B26` text, `--glow-primary` hover), `.btn--ghost` (transparent, `--border-default`), `.btn--danger` (`--border-error` + red-tinted glow); `:focus-visible` `2px solid var(--primary)`
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`, HUD corner brackets via `::before`/`::after`; `.card--featured` for middle pricing tier; `.card--skeleton` shimmer
- other: `.hud-panel` pure-CSS thermal readout (layered `radial-gradient`s red->green->blue, scan grid, crosshair `+` pseudo-elements, readout rows, `--spectrum-gradient` 20C->120C scale bar); `.modal` Demo Modal (fade+scale, "CALIBRATING..." shimmer -> rendered thermal readout); decorative telemetry (`aria-hidden="true"`, e.g. `MODULE 01 // CAPABILITIES`, `ΔT +42.6°C`, `SCAN 00:12:47`)

## SECTIONS
- header: sticky translucent `--bg-primary` + `backdrop-filter: blur`, bottom border; text logo `THERMAL//INSIGHT` (partial `.text-spectrum`); nav (Features, Process, Pricing, FAQ) + primary CTA; mobile `menu` dropdown (`--z-dropdown`); `scroll-margin-top` on anchors
- hero: full-viewport flex col; eyebrow `INFRARED INTELLIGENCE PLATFORM // v4.2`; H1 `.text-spectrum` ("SEE THE HEAT. KNOW THE TRUTH."); `.btn--primary` "Start Free Analysis" + `.btn--ghost` "View Live Demo" (opens `.modal`); `.hud-panel` thermal readout; mono stats (`2.4M SCANS`, `99.7% ACCURACY`, `38 COUNTRIES`)
- features: eyebrow `MODULE 01 // CAPABILITIES`; 3 `.card`s (`sensors` Real-Time Thermal Capture, `psychology` AI Anomaly Detection, `notification_important` Predictive Maintenance Alerts), 3px `--spectrum-gradient` top border, HUD corner brackets
- how_it_works: eyebrow `MODULE 02 // PROCESS`; `01 CAPTURE`, `02 ANALYZE`, `03 ACT` mono numerals + icon + copy, connected by horizontal `--spectrum-gradient` line on desktop (hidden/vertical mobile)
- testimonials: eyebrow `MODULE 03 // FIELD REPORTS`; 3 analysis-log quote cards with CSS monogram avatar (dark `#050B26` text on amber/light fill), name, role/company, `format_quote`, `VERIFIED` badge (`check_circle` + text)
- pricing: eyebrow `MODULE 04 // ACCESS LEVELS`; `SCOUT` (free, `.btn--ghost`), `ANALYST` (featured, `--primary` border, `--glow-primary`, `RECOMMENDED` badge, `.btn--primary`), `ENTERPRISE` (custom, `.btn--ghost`); `check_circle` `--text-success` included, `cancel` `--text-secondary` + strikethrough excluded; optional functional monthly/annual toggle (`aria-pressed`, `aria-live`)
- faq: eyebrow `MODULE 05 // KNOWLEDGE BASE`; 5-6 questions in `.faq__item` accordion
- cta: full-width panel with `--spectrum-gradient` border (`padding-box`/`border-box` double-background), `.input-group` email capture (idle -> ~1.2s loading spinner -> `--text-success` + icon or `--border-error` + icon + `aria-live`), optional `.toast`, microcopy "No credit card required. 14-day full-spectrum trial."
- footer: brand + tagline; Product/Company/Resources/Legal columns; `mail`, `rss_feed`, `public` or text social links; `© 2025 Thermal Insight Tech. All rights reserved.` + decorative `SYS STATUS: OPERATIONAL`

## DO / DONT
- do: build all thermal scans, reticles, and HUD brackets in pure CSS; mark decorative telemetry `aria-hidden="true"`; pair `#FFC800` fills with `#050B26` text
- dont: add light mode, a theme toggle, or `localStorage` theme code; use `#0000FF` or raw `#FF0000` for body text; use inline SVGs or external images
