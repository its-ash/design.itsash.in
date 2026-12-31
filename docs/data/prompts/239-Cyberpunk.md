# THEME: Cyberpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: neon-noir dark-tech default (validated light mode mandatory); glow the borders not the fills; hard clipped corners via `.clip` polygon; fixed CRT scanline overlay; subtle glitch text-shadow & HUD corner brackets
- brand: Cyberpunk product/platform; original English cyberpunk-tone copy ("Jack in", "Sync your deck", "Choose your implant tier"); no lorem ipsum; no external images required

## TOKENS
- dark: default theme: `--color-bg: #05010d; --color-surface: #0d0221; --color-surface-2: #160a2b; --color-text: #e8f9ff; --color-text-muted: #7a8fa6; --color-primary: #00fff5; --color-accent: #ff003c; --color-magenta: #ff00e6; --color-yellow: #faff00; --color-border: #00fff5; --shadow-glow-cyan: 0 0 6px #00fff5, 0 0 18px rgba(0,255,245,0.6); --shadow-glow-magenta: 0 0 6px #ff00e6, 0 0 18px rgba(255,0,230,0.6); --scanline: repeating-linear-gradient(0deg, rgba(0,255,245,0.05) 0 1px, transparent 1px 3px); --neon-border: 1px solid #00fff5`; semantic map `--primary: var(--color-primary); --bg-primary: var(--color-bg); --text-primary: var(--color-text); --text-secondary: var(--color-text-muted); --text-error: var(--color-accent); --text-success: var(--color-yellow); --border-default: var(--neon-border); --border-error: 1px solid var(--color-accent); --border-success: 1px solid var(--color-yellow)`
- light: `.light` class + `@media (prefers-color-scheme: light)`: desaturated near-white surfaces (`#fefefe`, `#f2f4f8`, never pure white), dark text (`#0d0221`), darkened cyan/magenta for AA contrast (e.g. `#007a75`, `#b300a0`), solid borders instead of glowing, scanline overlay reduced or removed
- shape: `--radius-sm: 0px; --radius-md: 2px; --radius-lg: 4px; --radius-pill: 999px; --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px; --space-6: 24px; --space-8: 32px; --space-12: 48px; --space-16: 64px; --space-24: 96px; --z-dropdown: 100; --z-modal: 200; --z-toast: 300`; `.clip` polygon corners; `body::after` fixed scanlines (`pointer-events: none; z-index: 9999`)
- motion: `--ease-standard: steps(3, end); --ease-glitch: steps(2, jump-none); --transition-fast: 100ms var(--ease-standard); --transition-normal: 200ms var(--ease-standard)`; `prefers-reduced-motion: reduce` disables animations, button transitions, and `body::after` scanline overlay

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display: 'Orbitron', 'Rajdhani', sans-serif` (display, headings, buttons); `--font-sans: 'Rajdhani', 'Chakra Petch', system-ui, sans-serif` (body); `--font-mono: 'Share Tech Mono', ui-monospace, monospace` (labels, code, HUD text, prices, testimonial attribution, footer copyright)
- scale: `--text-xs: 0.75rem; --text-sm: 0.875rem; --text-base: 1rem; --text-lg: 1.125rem; --text-xl: 1.375rem; --text-2xl: 1.75rem; --text-3xl: 2.25rem; --text-4xl: 3rem; --text-5xl: 4rem`; fluid `clamp()`; single column <768px
- icons: Google Material Symbols only (`dark_mode`/`light_mode`, `sync`, `check`, `error`)

## COMPONENT OVERRIDES
- btn: uppercase Orbitron, `letter-spacing: .08em`, transparent bg, 1px cyan border, `--shadow-glow-cyan`; hover fills `--color-primary` with `--color-bg` text; `:focus-visible` 2px magenta outline, 2px offset; active `scale(0.97)`; loading rotating `sync` Material Symbol; `.btn--danger` red accent border + magenta/red glow; `.btn--primary` filled cyan with glow
- card: `.card` + `.clip` polygon corners, `--color-surface` bg, `--neon-border`, `--shadow-glow-cyan`, `--space-6` padding, HUD corner brackets; hover `translateY(-2px)` + intensified glow; `:focus-within` border shifts to magenta
- other: `.input` mono font, focus cyan glow ring, valid yellow border + `check`, invalid red border + `error`; holographic gradient section dividers; Tailwind CDN (mapped to CSS vars + `.btn`, `.card`, `.input`, `.badge`, `.nav`, `.clip`) or custom CSS `@layer`; BEM naming

## SECTIONS
- header: nav bar collapsing to menu button <768px; theme toggle (`dark_mode`/`light_mode`, `aria-label="Toggle light mode"`, `aria-pressed`)
- hero: subtle glitch `text-shadow` on headline, hero scanlines, stacks vertically on mobile
- features: 3 cards (icon + title + description)
- how_it_works: 3 steps
- testimonials: 3 quotes with mono-font attribution, avatar initials in a clipped hexagon, no external images
- pricing: 3 tiers; middle tier featured with "MOST WANTED" badge, mono price, feature list, CTA button
- faq: native `<details>/<summary>` or ARIA accordion, rotating chevron, `--transition-normal`
- cta: `.btn--primary` filled cyan + newsletter signup `.input` (mono font, `aria-live="polite"`)
- footer: secondary link columns (Product, Company, Legal), Material Symbol social links, mono copyright

## DO / DONT
- do: default to dark neon-noir (`#05010d`); glow borders instead of fills; remove `body::after` scanlines under `prefers-reduced-motion: reduce`
- dont: use pure white (`#ffffff`) in light mode; rely on color alone for states; use inline SVGs or local icon files
