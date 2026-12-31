# THEME: Cybergoth
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cybergoth / rivethead-adjacent; 1990s-2010s industrial/rave-goth fusion; aggressive, futuristic, niche; near-black ground + toxic neon (`#b6ff1a` lime, `#ff2fd0` UV pink, `#33f0ff` UV cyan), PVC/industrial cues; signature toxic-neon edge glow on nav border, card borders, and button hover
- brand: Invent one coherent fictional dark-tech product (e.g., underground live-streaming/event platform for the industrial rave scene); uppercase Orbitron display, terminal mono micro-labels (`//`, `SYS:`, `[ONLINE]`), readable sentence-case English body

## TOKENS
- dark: **Dark-First default (`:root`)**: `--color-bg: #08070a`, `--color-surface: #131018`, `--color-surface-strong: #1c1724`, `--color-border: #3a2f47`, `--color-text: #f1e9ff`, `--color-text-muted: #b9a9d6`, `--color-primary: #b6ff1a`, `--color-accent: #ff2fd0`, `--color-uv: #33f0ff`, `--color-toxic-glow: rgba(182, 255, 26, 0.35)`; semantic aliases `--primary: var(--color-primary)`, `--secondary: var(--color-accent)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--border-default: var(--color-border)`, `--text-success` / `--border-success` (toxic lime `#b6ff1a`), `--text-error` / `--border-error` (hot red `#ff3b3b`, distinct from `#ff2fd0`); `--neon-edge: 1px solid var(--color-primary)`; `--hazard-stripe: repeating-linear-gradient(45deg, var(--color-accent) 0 6px, transparent 6px 12px)`
- light: Override via `.light` / `[data-theme="light"]` on `<html>` + `@media (prefers-color-scheme: light)` (`localStorage` key `cybergoth-theme`, fallback `prefers-color-scheme`): smoky lavender-tinted surfaces, never pure white (`#fefefe` max): bg `#ece7f4`, surface `#f4f0fa`, surface-strong `#fefefe`, text `#17121f`, muted `#5c5170`, border `#6b5b85`; darkened AA "ink" neon for text/thin borders (lime -> `#3d6600`, magenta -> `#a10063`, cyan -> `#00697a`), vivid fills keep near-black text; reduced glow shadows; `color-scheme` matches active theme
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 6px`, `--radius-pill: 999px`; `--shadow-sm: 0 0 6px var(--color-toxic-glow)`, `--shadow-md: 0 0 16px var(--color-toxic-glow), 0 4px 12px rgba(0,0,0,0.6)`, `--shadow-lg: 0 0 32px var(--color-toxic-glow), 0 8px 24px rgba(0,0,0,0.7)`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`; `--spacing-gap: 16px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; CSS Grid permitted only for evenly-tiled card grids (Features, Testimonials, Pricing)
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.7, 0, 0.3, 1)`; `prefers-reduced-motion: reduce` disables transitions, transforms, glow pulses, and smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Orbitron', 'Rubik', sans-serif`; `--font-sans: 'Rubik', 'Eurostile', system-ui, sans-serif` (`'Eurostile'` local fallback only, never load); `--font-mono: 'Share Tech Mono', ui-monospace, monospace` via Google Fonts `<link>`
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; custom CSS `@layer reset, tokens, base, components, sections, utilities` (no framework)
- icons: Google Material Symbols (`dark_mode`, `light_mode`, `menu`, `check`, `error`, `expand_more`, `add`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--danger` (distinct in dark and light); uppercase, 700, `letter-spacing: .04em`, `min-height: 44px`; hover neon border shift + `--shadow-md` + `translateY(-1px)`; `:focus-visible` `--color-uv` outline; active override: `transform: scale(0.97)` replacing `translateY(0)`; `.btn--loading` pure-CSS spinner
- card: `.card` (`--color-surface`, `--neon-edge`, `--radius-lg`, `--shadow-md`), hover `translateY(-2px)` + intensified glow; static page (do not fake skeleton or empty states)
- other: `.nav`, `.input`, `.badge`; `.faq__question` `<button aria-expanded aria-controls>` + `role="region"` (`grid-template-rows: 0fr -> 1fr`, rotating `expand_more`/`add`); no modal required (if added, `--z-modal`)

## SECTIONS
- header: sticky `.nav` with neon border; Orbitron uppercase wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`), CTA; mobile `<768px` `menu` hamburger -> `--z-dropdown` panel
- hero: mono kicker badge (e.g., `SYS://ONLINE - TRANSMISSION 001`); Orbitron uppercase `h1` with one `--color-primary` keyword + subtle glow `text-shadow`; muted subhead; dual CTAs (`.btn--primary` + outline `.btn`); 3-item mono stat strip; bg: layered low-alpha lime+magenta `radial-gradient`, faint `repeating-linear-gradient` scanline/grid overlay, `--hazard-stripe` accent bar
- features: 3 `.card` grid; Material Symbol in neon-bordered tile, bold title, body copy
- how_it_works: 3 steps with `01 / 02 / 03` in Share Tech Mono, icon, title, description; neon/hazard desktop connector line, stacked mobile
- testimonials: 3 items in static grid; quote, pure-CSS monogram avatar circle (initials in `--font-mono` + neon border), name, role/handle
- pricing: 3 tiers with mono/display price, `check` feature list, per-tier CTA; middle `.pricing__tier--featured` with `.badge` "MOST POPULAR", `--neon-edge` primary border, `--hazard-stripe` top bar, elevated shadow
- faq: 5-6 Q&A pairs
- cta: full-width `--color-surface-strong` band with neon edge, Orbitron headline, `.input-group` email capture + `.btn--primary` submit (loading -> `aria-live` success or inline error with icon)
- footer: neon top border or `--hazard-stripe`; brand blurb, 2-3 columns of secondary links, Material Symbol social icons, current-year copyright in muted text

## DO / DONT
- do: restrict neon glow to borders, shadows, and one hero keyword (never body text); use `--hazard-stripe` sparingly (featured pricing bar, section dividers, footer); compose all visuals in pure CSS (no external images)
- dont: use `#ffffff` in light mode; fake skeleton/empty states on static content; load `'Eurostile'` remotely; conflate `#ff3b3b` error red with `#ff2fd0` accent magenta
