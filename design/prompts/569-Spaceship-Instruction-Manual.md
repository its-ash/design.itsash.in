# THEME: Spaceship Instruction Manual
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2025-2026 Sci-Fi Technical; engineering blueprint, deconstructed exploded-view schematics, callout lines, monospace-only credibility
- brand: Coherent fictional spacecraft-themed deployment/infrastructure platform (e.g., `ORBITAL`); dry, precise English manual voice; anchor copy: `"OPERATIONS MANUAL - REV. 2026.1"`, `"EVERY DEPLOYMENT IS A LAUNCH."`, `"ALL SYSTEMS NOMINAL"` / `"CALIBRATING"`, `"INITIALIZE SYSTEM"`, `"TRANSMISSION RECEIVED - CHECK YOUR INBOX."`

## TOKENS
- light: "TECHNICAL PAPER" (`:root`, `html.theme-light`); `--bg-primary: #E8ECF1` (Technical White); `--bg-secondary: #fefefe`; `--text-primary: #0A1628`; `--text-secondary: #55677A` (AA darkened Annotation Gray); `--primary: #0069B0` (AA text/link cyan); `--secondary: #8A5A00` (AA Alert Yellow text); `--text-success: #00714A`; `--text-error: #C62800`; `--border-default: rgba(10, 22, 40, 0.35)`; `--border-success: #00714A`; `--border-error: #C62800`; `--grid-line: rgba(10, 22, 40, 0.06)`; `--callout: #0069B0`; `--primary-fill: #00D4FF` (fills/borders only, pair with `#0A1628` text); `--shadow-sm: 0 2px 8px rgba(10, 22, 40, 0.12)`; `--shadow-md: 0 8px 24px rgba(10, 22, 40, 0.16)`
- dark: "BLUEPRINT" (canonical showcase; `@media (prefers-color-scheme: dark)` & `html.theme-dark`; `localStorage` key `ssm-theme`); `--bg-primary: #0A1628` (Blueprint Blue); `--bg-secondary: #10233F`; `--text-primary: #E8ECF1`; `--text-secondary: #8FA0B5` (AA lightened Annotation Gray); `--primary: #00D4FF` (Line Cyan); `--secondary: #FFB800` (Alert Yellow); `--text-success: #00E676` (Status Green); `--text-error: #FF3D00` (Critical Red); `--border-default: rgba(0, 212, 255, 0.30)`; `--border-success: #00E676`; `--border-error: #FF3D00`; `--grid-line: rgba(0, 212, 255, 0.05)`; `--callout: #00D4FF`; `--primary-fill: #00D4FF`; `--shadow-sm: 0 2px 8px rgba(0, 212, 255, 0.10)`; `--shadow-md: 0 8px 24px rgba(0, 212, 255, 0.14)`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 6px`; `--spacing-gap: 0.5rem` (larger gaps via `calc()`); `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; dashed borders `1px dashed var(--border-default)`; body blueprint grid `linear-gradient(var(--grid-line) 1px, transparent 1px), linear-gradient(90deg, var(--grid-line) 1px, transparent 1px)` at `32px 32px`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` `.is-visible` draws SVG callouts (`stroke-dashoffset`) and reveals sections; subtle pulse on green status dots only; `prefers-reduced-motion` disables callout draw-ins, dot pulses, shimmer, transforms, and scroll reveals

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'JetBrains Mono', 'Fira Code', 'Space Mono', monospace`; load `JetBrains Mono` (400, 500, 700) + optional `Space Mono` (700) via Google Fonts; 100% monospace (no secondary sans-serif); CSS `@layer tokens, base, layout, components, utilities`
- scale: fluid `clamp()` sizing; `--tracking-label: 0.15em`; `--tracking-wide: 0.2em`; uppercase + `--tracking-label` on labels/eyebrows/badges/CTAs; micro-annotations `0.75rem` + `--tracking-wide`; sentence case body paragraphs; sections indexed `01.` to `08.` + uppercase title
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `check`, `error`, `expand_more`); inline SVG permitted ONLY for `aria-hidden="true"` decorative callout paths (`stroke: var(--callout); stroke-width: 1; fill: none`), arrowheads, crosshairs, and schematic geometry

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `var(--primary-fill)` (`#00D4FF`) with `#0A1628` text in both themes; `.btn--ghost` uses `1px dashed var(--border-default)`, transparent bg, `var(--primary)` text; `.is-loading` uses CSS border-spinner with fixed `min-width`; `:focus-visible` `2px solid var(--primary); outline-offset: 2px`
- card: `1px dashed var(--border-default)`, `--radius-md`; hover solidifies border to `var(--primary)` + `translateY(-2px)` + `--shadow-md`; `.card--skeleton` demonstrated on hero schematic and revealed by JS (reduced-motion safe)
- other: 8px status dots (green `NOMINAL`, yellow `CALIBRATING`, red `CRITICAL`) always paired with text label; documentary garnish (`FIG. 01`, `SCALE 1:1`, `REV. C`, corner registration marks, crosshairs, `DO NOT FOLD`) with `aria-hidden="true"`; `.toast` at `--z-toast`; theme toggle `aria-label` `"Activate light mode"` / `"Activate dark mode"`

## SECTIONS
- header: sticky Title Block (`--z-dropdown`), skip link first, wordmark, `DOC. NO. SSM-2026-001 // REV. C`, anchor nav, theme toggle, compact primary CTA
- hero: `01. OVERVIEW`; 2-col flex; left: eyebrow `OPERATIONS MANUAL - REV. 2026.1`, H1 `EVERY DEPLOYMENT IS A LAUNCH.`, spec copy, dual CTAs (primary `INITIALIZE SYSTEM` -> `#pricing`; ghost `READ MANUAL` -> `#how-it-works`), 3 labeled status dots (2 green `NOMINAL`, 1 yellow `CALIBRATING`); right: CSS + decorative SVG exploded-view schematic (`aria-hidden="true"`, `.card--skeleton` reveal) inside `overflow: hidden` wrapper, corner marks, 3-4 callout lines (`THRUSTER ARRAY - FIG. 1A`, `HULL INTEGRITY 100%`, `CORE: ONLINE`)
- features: `02. SYSTEMS`; 3 cards (1->3 col), Material Symbol inside dashed "port" square, `FIG.` number, title, description, spec footer with labeled status dot
- how_it_works: `03. OPERATING PROCEDURE`; 3 entries (`STEP 01`/`02`/`03`) joined by dashed connector rule, number, title, description, optional mini schematic
- testimonials: `04. FLIGHT LOGS`; 3 log-entry cards with log ID, quote, author (name + role), green status dot labeled `VERIFIED FLIGHT LOG`
- pricing: `05. PROCUREMENT OPTIONS`; 3 tiers (`MK-I SCOUT` ghost CTA; `MK-II VOYAGER` featured solid cyan border, Alert Yellow `RECOMMENDED` badge + yellow dot, higher elevation, primary CTA; `MK-III FLAGSHIP` `CONTACT MISSION CONTROL` ghost CTA); code name, price, billing note, `check` icon spec list
- faq: `06. TROUBLESHOOTING`; 5-6 manual-voice Q&A accordion items (`.faq__trigger` `aria-expanded` + `.faq__panel` `role="region"`, `grid-template-rows: 0fr -> 1fr`, rotating `expand_more`, `Esc` closes)
- cta: `07. IGNITION SEQUENCE`; centered dashed-border panel over intensified grid backdrop, `.input-group` email capture, `REQUEST LAUNCH CLEARANCE` primary btn, `.toast` `TRANSMISSION RECEIVED - CHECK YOUR INBOX.`
- footer: `08. APPENDIX`; wordmark + colophon (`DOC. NO. / REV. / SHEET 1 OF 1`), Product/Company/Legal link groups, copyright, green `ALL SYSTEMS NOMINAL` status, labeled Material Symbol social links

## DO / DONT
- do: read `localStorage` `ssm-theme` first in `script.js`; wrap callout SVGs in `overflow: hidden` (or hide below breakpoint); keep all copy English
- dont: use `#ffffff`, raster images, non-monospace fonts, or raw `#00D4FF`/`#FFB800` text on light `#E8ECF1`/`#fefefe` surfaces
