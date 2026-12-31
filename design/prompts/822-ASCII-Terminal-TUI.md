# THEME: ASCII / Terminal / TUI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1970s-present monospace text-only terminal TUI; box-drawing characters (`│ ─ ┌ └ ═ ├`), green/amber phosphor on black, blinking cursor, ASCII art, command-line framing, utilitarian hacker aesthetic, phosphor glow shadows, subtle CRT scanline overlay & blur
- brand: invent one coherent fictional terminal-first developer product (e.g. CLI deploy tool) with hacker/utilitarian English copy; no lorem ipsum

## TOKENS
- dark: canonical default (`:root` & `@media (prefers-color-scheme: dark)`): `--bg-primary: #0a0e0a`; `--bg-secondary: #0f150f`; `--text-primary: #33ff66`; `--text-secondary: #1f9944` (verify >=4.5:1 on `#0a0e0a`, lighten if needed); `--primary: #33ff66`; `--secondary: #ffb000`; `--accent: #ffb000`; `--text-on-primary: #111111`; `--text-success: #33ff66`; `--text-error: #ff4d4d`; `--border-default: #33ff66`; `--border-error: #ff4d4d`; `--border-success: #33ff66`; `--shadow-sm: 0 0 2px rgba(51,255,102,0.35)`; `--shadow-md: 0 0 4px rgba(51,255,102,0.7)`; `--scanline: repeating-linear-gradient(0deg, rgba(51,255,102,0.08) 0 1px, transparent 1px 2px)`; `--glow-text: 0 0 4px rgba(51,255,102,0.7)`
- light: `.light` & `[data-theme="light"]` paper terminal: `--bg-primary: #eef2ec` (never `#ffffff`); `--bg-secondary: #fefefe`; `--text-primary: #0a3d1a`; `--text-secondary: #2f6b3f`; `--primary: #0a7a33`; `--secondary: #8a5a00`; `--accent: #8a5a00`; `--text-on-primary: #fefefe`; `--text-success: #0a7a33`; `--text-error: #b3001b`; `--border-default: #0a3d1a`; `--border-error: #b3001b`; `--border-success: #0a7a33`; `--shadow-md: 0 2px 8px rgba(10,61,26,0.18)`; soften/recolor scanlines, glow, and blur for legibility
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px` (sharp corners); `ch` spacing scale: `--spacing-gap: 1ch`; `--space-1: 0.5ch`; `--space-2: 1ch`; `--space-3: 1.5ch`; `--space-4: 2ch`; `--space-6: 3ch`; `--space-8: 4ch`; `--space-12: 6ch`; `--space-16: 8ch`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: steps(1, end)` (intentional TUI flicker); `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; decorative `<span class="cursor" aria-hidden="true">▌</span>` blinking at 1s via `steps` (<=3 blinks/s); reduced-motion freezes cursor, scanline motion, typing, spinners, transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `IBM Plex Mono` (400, 500, 600, 700), `--font-base: 'IBM Plex Mono', 'Courier New', monospace`; entire page monospace
- scale: `--text-xs: 0.75rem`; `--text-sm: 0.875rem`; `--text-base: 1rem`; `--text-lg: 1.125rem`; `--text-xl: 1.25rem`; `--text-2xl: 1.5rem`; `--text-3xl: 2rem`; `--text-4xl: 2.5rem`; `--text-5xl: 3rem`; `clamp()` on ASCII art & headings
- icons: Google Material Symbols Outlined (`light_mode`, `dark_mode`, `progress`, `check_circle`, `error`, `inbox`, `expand_more`, `close`); keep icons sparse, monochrome, scaled to mono grid; box-drawing chars (`│ ─ ┌ └ ═ ├ ├─ └─`) allowed as copy; zero SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn` (2px solid `--border-default`, `--bg-secondary`, glow), `.btn--primary` (solid `--primary`, `--text-on-primary`), `.btn--ghost` (text-link secondary CTA), `.btn--danger` (error colors); hover `translateY(-1px)` + brightness + stronger glow; focus-visible 2px `--accent` amber ring (2px offset); active `scale(0.97)`; `.is-loading` uses `progress` spinner without resizing
- card: `.card` (`--bg-secondary`, 2px `--border-default`, `0px` radius, `--shadow-md`, `--space-6` padding); hover `translateY(-2px)` + stronger glow; focus-within shifts border to `--accent`; `.card--featured` amber border + `.badge` ("RECOMMENDED", uses `--text-on-primary`); `.card--skeleton` & `.card--empty` (`inbox`) defined
- other: fixed full-viewport `body::after` scanline overlay (`--scanline`, `pointer-events: none`); `.input-group` flex column (`align-items: stretch` commented exception), read-only dashed border, `.is-valid` (`check_circle`), `.is-invalid` (`error`); Tailwind CDN permitted for layout utilities only; strict BEM; `<meta name="color-scheme" content="dark light">`

## SECTIONS
- header: sticky (`--bg-secondary`, `backdrop-filter: blur(4px)`, `border-bottom: 2px solid var(--border-default)`, `--z-dropdown`), text brand `~/product-name`, anchor links, theme toggle (`aria-live="polite"` announcement), compact `.btn--primary` CTA
- hero: `<pre aria-hidden="true">` clamp-scaled ASCII-art wordmark (hidden below overflow breakpoint if needed), `<h1>` tagline with `--glow-text` ending in blinking cursor `▌`, supporting copy in `--text-secondary`, `.btn--primary` + `.btn--ghost` to pricing, mock terminal `.card` showing static `$ command -> output` lines with box-drawing dividers
- features: command-framed heading (`$ ls ./features`), 3 equal-height `.card`s (`align-items: stretch` exception), Material Symbol, `<h3>`, description, one-line mono detail (`--flag: enabled`)
- how_it_works: ordered list as command sequence (`step-01`, `step-02`, `step-03` with `$` prompt), connected by CSS box-drawing borders, vertical on mobile
- testimonials: 3 `.card`s styled as terminal session output (`user@host:~$ cat reviews/01.txt`), `<blockquote>` in `--text-primary`, author/role in `--text-secondary`
- pricing: 3 `.card`s (Free / Pro / Team); middle `.card--featured` + `.badge`; feature list with box-drawing bullets (`├─`, `└─`); `.btn--primary` on featured, `.btn` outline on others
- faq: >=5 native `<details>`/`<summary>` man-page entries, `expand_more` rotating 180deg when `[open]`, zero JS
- cta: full-width 2px-bordered panel with glow + scanlines, imperative headline ending in blinking cursor, email `.input-group` + `.btn--primary` submit flow
- footer: brand block (small ASCII mark + one-liner), 2-3 link columns (Product, Resources, Legal), status line (`[ ok ] all systems operational`), copyright line

## DO / DONT
- do: default to dark phosphor mode; validate `--text-secondary` >=4.5:1; pair solid `--primary` fills and `.badge` with `--text-on-primary` (never hardcode `#111111`); mark all `<pre>` ASCII art `aria-hidden="true"` with real semantic text nearby
- dont: use `#ffffff`, inline `style=`, inline `<script>` (no flash-prevention inline script), SVGs, or allow `<pre>` ASCII art to cause horizontal scroll at 320px
