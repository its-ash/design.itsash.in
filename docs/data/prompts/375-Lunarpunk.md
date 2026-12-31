# THEME: Lunarpunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nocturnal eco-futurism / retrofuturism (2020s-present); soft glowing edges, mystical over corporate, quiet bioluminescence
- brand: fictional nocturnal eco-tech product; real thematic English copy throughout

## TOKENS
- light: derived moonlit-day counterpart (`:root`); pale moon-silver/lavender `--color-bg` and `--color-surface` (never pure white; `#fefefe` only where near-white needed); deep indigo `--color-text` (`#12182b`); keep `#2dd4bf` and `#a78bfa` primary/accent with contrast-adjusted glow shadows
- dark: default source palette (`@media (prefers-color-scheme: dark)` and `.dark` class); `--color-bg: #0a0e1a`; `--color-surface: #12182b`; `--color-surface-2: #1a2340`; `--color-text: #e8ecf7`; `--color-text-muted: #9aa4c4`; `--color-primary: #2dd4bf`; `--color-accent: #a78bfa`; `--color-moonsilver: #c7d2e0`; `--color-nightbloom: #5b4b8a`; `--text-success: #2dd4bf`; `--text-error: #f87171`; `--border-default: #1a2340`; `--border-error: #f87171`; `--border-success: #2dd4bf`; `--bg-image: radial-gradient(120% 90% at 85% -10%, #1a2340 0%, #0a0e1a 55%, #060811 100%)`
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.35)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.4)`; `--shadow-glow-teal: 0 0 24px rgba(45,212,191,0.35), 0 8px 24px rgba(0,0,0,0.4)`; `--shadow-glow-violet: 0 0 20px rgba(167,139,250,0.30), 0 8px 20px rgba(0,0,0,0.4)`; `--blur-soft: 18px`; `--spacing-gap: 24px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--moonlight-gradient: radial-gradient(circle at 80% 0%, rgba(199,210,224,0.18), transparent 45%)`; `--bioluminescent-veil: linear-gradient(180deg, rgba(45,212,191,0.08), rgba(167,139,250,0.08))`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.22, 0.61, 0.36, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Cormorant Garamond', 'Spectral', serif` (hero title and all section headings); `--font-sans: 'Spectral', 'Cormorant Garamond', system-ui, serif` (body)
- scale: fluid sizing, editorial serif contrast
- icons: Google Material Symbols using nocturnal eco motifs (moths, moonflowers, star charts, glow-lanterns, solar batteries, quiet machinery)

## COMPONENT OVERRIDES
- btn: `.btn--primary` teal `#2dd4bf` fill, dark indigo text, `--shadow-glow-teal`; hover soft bioluminescent glow shift (`--shadow-glow-violet` / intensified `--shadow-glow-teal`) + `translateY(-1px)`; focus-visible `--color-moonsilver` outline; `.btn-danger` distinct in both themes
- card: `--color-surface` + `--moonlight-gradient` overlay, `--radius-lg`, subtle `--color-surface-2` border, `--shadow-glow-violet`; hover `translateY(-2px)` + glow shift; `:focus-within` highlights border in `--color-primary`
- other: Tailwind CSS (CDN or build) or clean custom CSS (`@layer`/`@apply`) mapped to CSS tokens; `.badge`; form focus uses teal glow ring; FAQ `<details>`/`<summary>` or ARIA disclosure animated via CSS; any modal uses `--blur-soft` backdrop

## SECTIONS
- header: nav with fixed visible theme toggle (`aria-pressed`, `aria-label`)
- hero: `--bg-image` + `--bioluminescent-veil` + `--moonlight-gradient` washes; `--font-display` headline; decorative star-chart/moonflower/moth Material Symbols
- features: 3 `.card` items with nocturnal eco/quiet-tech Material Symbols
- how_it_works: 3 steps
- testimonials: 3 cards with names and quotes
- pricing: 3 tiers with feature lists
- faq: 6+ Q&As
- cta: `--bioluminescent-veil` + `--moonlight-gradient` wash; newsletter `.input-group`
- footer: secondary links

## DO / DONT
- do: keep glowing edges soft; validate both light (moonlit-day) and dark themes for WCAG AA; pair glow states with icons/text; disable transforms and glows under `prefers-reduced-motion: reduce`
- dont: use hard neon or corporate aesthetics; use `#ffffff`; use inline SVGs or local icon files
