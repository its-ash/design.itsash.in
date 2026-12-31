# THEME: Glitch UI Dystopian Terminal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: urgent, computational, retro-futuristic; dystopian future corrupted terminal under red alert (urgent, chaotic, monitored); clipped system-log copy ("SIGNAL ACQUIRED", "INITIALIZE UPLINK", "CONNECTION MONITORED").
- brand: fictional off-grid counter-surveillance product (suggested: "NULLSEC"); coherent English copy; no lorem ipsum.

## TOKENS
- light: none (dark-only theme; omit light-mode tokens, theme toggle, and localStorage persistence; always render dark regardless of `prefers-color-scheme`).
- dark: `--bg-primary: #050000` (void black); `--bg-secondary: #330000` (dark red panels); `--primary: #FF0000` (alert red); `--secondary: #E0E0E0` (static white); `--text-primary: #FF5050`; `--text-secondary: #E0E0E0`; `--glitch-cyan: #00FFFF`; `--text-success: #00FFFF`; `--text-error: #FF0000`; `--border-default: rgba(255,0,0,0.35)`; `--border-error: #FF0000`; `--border-success: #00FFFF`; contrast: `#050000`/`#330000` backgrounds pair only with `#FF5050`, `#E0E0E0`, or `#00FFFF`; `#FF0000` fills pair only with `#050000` text; body uses `--text-primary` or `--text-secondary` (>=4.5:1); reserve `#FF0000` for display text, borders, fills, non-text accents.
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px` (sharp terminal edges); `--shadow-sm: 0 0 8px rgba(255,0,0,0.2)`; `--shadow-md: 0 0 16px rgba(255,0,0,0.35)`; `--spacing-gap` token in `:root`; `--z-scanlines: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard` token; `@keyframes glitch` (`animation: glitch 1s linear infinite`) on decorative pseudo-layers only; brief one-shot hover/activation flickers (never >3 flashes/sec anywhere); `prefers-reduced-motion: reduce` disables glitch, scanline, flicker, shimmer, and typing animations while keeping static chromatic text-shadows.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-base: 'Share Tech'`; `--font-mono: 'Share Tech Mono'` (boot logs, readouts, labels, terminal elements); Tailwind CSS CDN for layout/spacing/responsive utilities + custom CSS BEM in `style.css`.
- scale: fluid `clamp()` typography; uppercase with letter-spacing on labels.
- icons: Google Material Symbols Outlined variant only (`warning`, chevron, check/error, social icons); decorative `aria-hidden="true"`, functional with accessible names; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`#FF0000` fill, `#050000` text), `.btn--ghost` (transparent, `--text-primary`, `--border-default`), `.btn--danger` (hazard-stripe `repeating-linear-gradient(45deg, #FF0000, #330000)` + `warning` icon); uppercase mono label; hover brightness/shadow shift + one-shot glitch flicker; focus `--glitch-cyan` ring (`outline: 2px solid`, 2px offset); active `scale(0.97)`; loading red/cyan CSS spinner or pulsing Material icon.
- card: `.card` with `--bg-secondary` panel, 1px `--border-default`, HUD corner brackets via pseudo-elements; hover `translateY(-2px)` + shadow/border shift + brief flicker.
- other:
  - input: `.input-group`; `#050000` fill, `#E0E0E0` text, red caret, mono font; focus cyan ring; valid cyan border + check icon; invalid red border + `--text-error` + error icon.
  - modal: optional "SYSTEM ALERT" confirmation for danger actions; panel glitch-in + dark backdrop with scanline texture.
  - effects (CSS-only, `aria-hidden`, `pointer-events: none`): glitch text (`data-text` mirroring headline content, `::before`/`::after` `clip-path` slices + `text-shadow: 2px 0 #FF0000, -2px 0 #00FFFF`, real text static for screen readers); CRT scanlines (fixed full-viewport `repeating-linear-gradient`, opacity <=0.12, `--z-scanlines`); interference lines (thin horizontal red/cyan bars drifting across sections); HUD frames (corner brackets + monospace "SYS.STATUS: ONLINE"); screen burn-in (1 fixed ghost layer, opacity <=0.06).

## SECTIONS
- header: fixed slim HUD status bar; brand mark, anchor links to all sections, one `.btn--primary` CTA, live status readout; hamburger <768px (`aria-expanded`).
- hero: full-viewport HUD frame; boot-log line sequence; glitch `data-text` headline + subheadline; 2 CTAs (`.btn--primary` "INITIALIZE UPLINK", `.btn--ghost`); CSS `steps()` animated terminal readout (static under reduced motion); alert badges.
- features: 3 cards (flex-wrap row -> column mobile); Outlined Material Symbol icon, title, description; `.card` hover.
- how_it_works: 3 numbered steps ("STEP_01 / STEP_02 / STEP_03") connected by an interference line (horizontal desktop -> vertical mobile), icon + text each.
- testimonials: 3 quotes styled as intercepted transmissions; header row ("TRANSMISSION_042 // SECTOR-7"), quote in `--text-secondary`, author + affiliation; `.card` styling.
- pricing: 3 tiers (row -> column); middle tier highlighted (alert border, glow, "PRIORITY ACCESS" badge); name, price, feature list with check/error Material icons, `.btn` CTA (one tier may use `.btn--danger`).
- faq: 5-6 Q&A accessible accordion (`<details>/<summary>` or button + `aria-expanded` + region), rotating chevron, animated open/close.
- cta: warning banner ("FINAL TRANSMISSION" style) with `.input-group` email capture (inline `aria-live` errors, loading, success).
- footer: flex columns; brand + tagline, secondary link groups (Product, Company, Legal: About, Docs, Terms, Privacy, Contact), Material Symbol social icons with labels, bottom status line ("CONNECTION MONITORED - © 2087 NULLSEC"); glitch-underline hover/focus feedback on links.

## DO / DONT
- do: keep real glitch headline text static for screen readers; maintain >=4.5:1 body contrast via `--text-primary`/`--text-secondary`; trigger visible hover/click feedback; enforce BEM exclusively.
- dont: never add light mode, theme toggle, or localStorage persistence; never exceed 3 flashes/sec or animate under `prefers-reduced-motion`; never use `#FF0000` for body copy; never hardcode hex values outside `:root` or mix naming conventions.
