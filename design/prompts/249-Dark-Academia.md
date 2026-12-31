# THEME: Dark Academia
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; moody browns, oxblood, forest green, cream; serif typography; old books, candlelight, tweed, Gothic/Ivy-League architecture motifs; scholarly, nostalgic, melancholic (mood of Dead Poets Society & The Secret History)
- brand: Fictional Cultural & Heritage product (e.g., "The Athenaeum", private digital society for classical study: rare texts, annotated lectures, weekly reading circles); original English Dark Academia voice; no lorem ipsum

## TOKENS
- dark: Native default (`:root`): `--bg-primary: #1c1712`; `--bg-secondary: #26201a`; `--bg-tertiary: #332a20`; `--text-primary: #e8ddc7`; `--text-secondary: #a99a7f`; `--primary: #8b5e34`; `--secondary: #5a6b4f`; `--text-success: #a3b78c`; `--text-error: #d98c80`; `--border-default: #4a3f30`; `--border-success: #6d8159`; `--border-error: #a34a42`; `--accent-gold: #b89b5e`; `--oxblood: #6e2b2b`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.5)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.45)`
- light: Parchment (`[data-theme="light"]` + `@media (prefers-color-scheme: light) { :root:not([data-theme]) }`): `--bg-primary: #ece3cd`; `--bg-secondary: #f6f0e0`; `--bg-tertiary: #e0d3b4`; `--text-primary: #2b2117`; `--text-secondary: #6d5f49`; `--secondary: #4f5f45`; `--text-success: #4f6135`; `--text-error: #8a2f2a`; `--border-default: #c6b795`; `--border-success: #7d8f66`; `--border-error: #b0564d`; `--accent-gold: #9a7c3f`; `--shadow-sm: 0 2px 8px rgba(43,33,23,0.12)`; `--shadow-md: 0 8px 24px rgba(43,33,23,0.16)`; use `#fefefe` (never `#ffffff`) for near-white text on `.btn--primary`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 6px`; `--radius-pill: 999px`; `--radius-arch: 12rem 12rem 0 0` (gothic arch motif); `--spacing-gap: 1rem` (`--space-1` to `--space-24`, `--space-24` between sections, `--space-12` internal gaps, centered container max-width `72rem`); `--z-header: 100`, `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`; framework-free custom CSS extending base classes with BEM
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; reduced motion disables transforms, decorative animation, and shimmer (swap spinner for text such as "Enrolling...")

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'EB Garamond', Georgia, serif`; `--font-display: 'Cormorant Garamond', 'EB Garamond', serif`; `--font-mono: 'Courier Prime', monospace` (all via Google Fonts)
- scale: `--text-xs` to `--text-5xl`; fluid `clamp()` display sizing
- icons: Google Material Symbols Outlined (`font-size` sized, `currentColor`); glyphs: `menu`, `dark_mode`, `light_mode`, `auto_stories`, `history_edu`, `forum`, `format_quote`, `check`, `expand_more`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (leather brown `#8b5e34`, `#fefefe` text), `.btn--ghost` (transparent, hairline border), `.btn--danger` (oxblood `#6e2b2b`, define even if unused); hover brightness/shadow shift; `:focus-visible` 2px `--accent-gold` on dark / `--primary` on light, offset 2px; active `scale(0.97)`
- card: `.card` uses `--bg-secondary`, hairline `--border-default`, `--radius-md`, `--shadow-sm`, padding `--space-6`; hover `translateY(-2px)` + `--shadow-md`; focus-within gold border; `.card--featured` uses gold border, `.badge`, `--shadow-md`; define `.skeleton` shimmer & empty-state layout
- other: modal/drawer (e.g., mobile nav overlay or detail dialog) uses dark backdrop + `backdrop-filter: blur(4px)` at `--z-modal` and Material `close` button; `.input` focused 2px `--primary` outline, simulated ~900ms async newsletter submit

## SECTIONS
- header: sticky `.nav` with wordmark, section anchor links, theme toggle, "Apply" CTA anchoring to Pricing; mobile `menu` overlay/drawer
- hero: mono eyebrow (e.g., "EST. MMXXIV · A SOCIETY OF READERS"), Cormorant Garamond display headline, subcopy, primary + ghost CTAs; CSS-only low-opacity gold candlelight radial glow, hairline rules, and gothic arch frame (`--radius-arch`) holding oversized drop cap or Material Symbol (no external images)
- features: consistent section heading pattern (mono eyebrow + Cormorant H2 + optional intro); 3 cards with `auto_stories` (rare text collection), `history_edu` (annotated lectures), `forum` (reading circles)
- how_it_works: 3 steps with Courier Prime gold numerals `01` / `02` / `03` connected by a hairline rule
- testimonials: 3 quote cards with `format_quote` icon, italic serif quote, attribution with epithet (e.g., "Fellow, Class of MMXIX")
- pricing: 3 tiers (Reader, Scholar, Fellow) with Courier Prime prices & `check` lists; middle tier featured with gold border, `.badge` "Most Chosen", `--shadow-md`
- faq: 5 Q&As, `expand_more` icon rotating on toggle
- cta: panel with candlelight glow, headline, copy, newsletter `.input-group`
- footer: wordmark + tagline, 3 columns (Society, Library, Legal), bottom bar with "© MMXXV ..." small print

## DO / DONT
- do: default `:root` to dark mode and honor OS light mode via `:root:not([data-theme])`; pair light/dark tokens strictly; add `scroll-margin-top` on anchored sections
- dont: use Tailwind; use `#ffffff` (use `#fefefe`); use external images or inline SVGs
