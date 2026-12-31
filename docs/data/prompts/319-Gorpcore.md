# THEME: Gorpcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical outdoor apparel as everyday style (Arc'teryx/Salomon-driven, 2017-present); outdoorsy, techwear-lite, rugged, utilitarian; reads like a technical outerwear spec sheet turned fashion editorial
- brand: Coherent fictional Gorpcore apparel brand with authentic outdoor-tech English copy (e.g. "3L LAMINATE · 20K/20K · 80D RIPSTOP"); no lorem ipsum

## TOKENS
- light: `:root` `--color-bg` / `--bg-primary: #e8e4d8`; `--color-surface` / `--bg-secondary: #f2efe6`; `--color-surface-strong: #ddd7c4`; `--color-border` / `--border-default: #4a4638`; `--color-text` / `--text-primary: #24221b`; `--color-text-muted` / `--text-secondary: #565243`; `--color-primary` / `--primary: #3c5a3e`; `--color-accent` / `--secondary: #e8630a`; `--color-hi-vis: #d7ff3f`; `--text-success`/`--border-success` forest-green derived (e.g. `#2f6b34`); `--text-error`/`--border-error` harmonizing brick red (e.g. `#b3401f`); `--stitch-line: repeating-linear-gradient(90deg, var(--color-hi-vis) 0 6px, transparent 6px 12px)`; `--ripstop: repeating-linear-gradient(0deg, rgba(36,34,27,0.035) 0 1px, transparent 1px 8px), repeating-linear-gradient(90deg, rgba(36,34,27,0.035) 0 1px, transparent 1px 8px)`; never pure white (`#fefefe` if near-white needed)
- dark: "Technical black outerwear" via `.dark` on `<html>` + `prefers-color-scheme` fallback + `localStorage`: `--color-bg: #16150f`; `--color-surface: #201f17`; `--color-surface-strong: #2a281e`; `--color-border: #6b6650`; `--color-text: #ece8da`; `--color-text-muted: #a39d87`; `--color-primary: #7fae7d` (lightened for text contrast; button fills may keep `#3c5a3e` under light text); `--color-accent: #ff7a26`; `--color-hi-vis: #d7ff3f`; MUST redefine `--ripstop` with light grid lines (e.g. `rgba(236,232,218,0.04)`) and re-tune shadows for dark surfaces
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 6px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(36,34,27,0.2)`; `--shadow-md: 0 4px 12px rgba(36,34,27,0.24)`; `--shadow-lg: 0 10px 24px rgba(36,34,27,0.28)`; `--spacing-gap` (8px step); `--space-1`..`--space-24`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; clean custom CSS (no Tailwind build step) extending `.nav`, `.btn`, `.card`, `.input`, `.badge`
- motion: `--transition-fast: 160ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400/500/700 -> `--font-sans` & `--font-base`, fallback `'Helvetica Neue', Arial, sans-serif`), `Bebas Neue` (400 -> `--font-display`, fallback `'Oswald', Arial, sans-serif`), `JetBrains Mono` (400/700 -> `--font-mono`, fallback `ui-monospace, monospace`)
- scale: `--text-xs`..`--text-5xl` + fluid `clamp()`; `Bebas Neue` uppercase for all headlines; `Inter` for body; `JetBrains Mono` for spec labels, prices, and step numbers
- icons: Google Material Symbols (Outlined); glyphs: `light_mode`/`dark_mode` (nav toggle, "Switch to dark mode"/"Switch to light mode"), `hiking`, `water_drop`, `thermostat` (features), `star` (testimonials), `check` (pricing/valid), `expand_more` (FAQ), `progress_activity` (loading)

## COMPONENT OVERRIDES
- btn: `.btn` uppercase; hover lift + `--shadow-md`; active returns from lift to baseline + `scale(0.97)`; focus ring `--secondary`/accent; `.btn--danger` distinct in both themes
- card: `.card` surface + `--ripstop` texture on `body` and cards + `--stitch-line` hi-vis dashed top seam + `--shadow-md`; focus-within accent border; `.card--skeleton` shimmer; `.empty-state` fallback
- other: Repeat `--stitch-line` across nav, cards, buttons, inputs, section dividers; hi-vis `.badge`; `.faq-item` accordion (`expand_more` rotates on open); `.toast` at `--z-toast`

## SECTIONS
- header: Sticky `.nav` with `--stitch-line` top seam, Bebas Neue wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` toggle, primary CTA; collapses <768px to hamburger (`--z-dropdown`, Esc closes)
- hero: Hi-vis `.badge` (e.g. "NEW SEASON DROP"), Bebas Neue display H1, subcopy, `.btn--primary` + secondary `.btn`, mono-font spec strip (e.g. "20K/20K · 3L · 80D RIPSTOP"); imagery optional (`https://picsum.photos` seeded placeholders with alt text only)
- features: 3 `.card`s with stitch seam, Material Symbols (`hiking`, `water_drop`, `thermostat`), title, description; one card carries a hi-vis badge
- how_it_works: 3 steps with mono numerals `01`/`02`/`03`, icon, short copy; linked by dashed stitch-line connector (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards with Material `star` ratings, quote, name, role/location (e.g. "Trail Runner - Chamonix"), initials-in-circle avatars
- pricing: 3 `.card` tiers; middle tier featured (`--featured` / hi-vis "MOST POPULAR" badge, stronger border, elevation, readable in both themes); mono prices, `check` feature lists, per-tier CTA
- faq: 5-6 Q&As, CSS-animated accordion (`grid-rows` or `max-height`) with rotating `expand_more`
- cta: Full-width `--primary` green band with light text, Bebas headline, email signup form (`.input` + `.btn--primary` + `aria-live="polite"` feedback -> loading / "You're on the list" or inline error)
- footer: Brand blurb, 3 link columns (Shop, Support, Company), social links via Material Symbols icons, mono legal/copyright line

## DO / DONT
- do: Redefine `--ripstop` with light grid lines in dark mode; repeat `--stitch-line` and `--ripstop` motifs across components; keep headlines Bebas Neue uppercase and specs/prices/step numbers JetBrains Mono
- dont: Use a Tailwind build step, pure `#ffffff`, inline SVGs, or leave light-mode `--ripstop` invisible on dark surfaces
