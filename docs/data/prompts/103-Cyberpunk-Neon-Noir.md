# THEME: Cyberpunk Neon Noir
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technological, urgent, high-contrast Future Synth dark-tech/cyber noir; luminescent cyan/pink/purple neon emission, CRT scanlines, hex grids, digital noise, glitch headings, and 3D holographic wireframes
- brand: Invent ONE coherent fictional urgent high-tech English product (e.g., neural-interface analytics or cyber-defense platform); zero lorem ipsum

## TOKENS
- light: NONE (`Dark-only theme`: `Light: No / Dark: Full`; overrides `common.md`: do NOT define a light palette, theme toggle, or `localStorage` persistence; `prefers-color-scheme` must never override dark tokens; if a near-white surface were ever introduced, use `#fefefe`, never `#ffffff`)
- dark: `--primary: #00FFFF` (Neon Cyan); `--secondary: #FF00FF` (Neon Pink); `--accent-purple: #BC13FE` (Neon Purple); `--bg-primary: #050512` (Noir base); `--bg-secondary: #020205` (Dark City cards/surfaces); `--text-primary: #FFFFFF`; `--text-secondary: #A9B4C9` (>=4.5:1 on both bg tokens); `--text-success: #00FF9C`; `--text-error: #FF2A6D`; `--border-default: rgba(0, 255, 255, 0.35)`; `--border-success: rgba(0, 255, 156, 0.6)`; `--border-error: rgba(255, 42, 109, 0.6)`; `--glow-text: 0 0 10px #00FFFF`; `--glow-primary: 0 0 10px rgba(0, 255, 255, 0.75)`; `--glow-primary-strong: 0 0 20px rgba(0, 255, 255, 0.9), 0 0 45px rgba(0, 255, 255, 0.35)`; `--glow-secondary: 0 0 10px rgba(255, 0, 255, 0.75)`; raw hex only inside `:root`
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (or consistent chamfered `clip-path` corners); `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.6)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.7), var(--glow-primary)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`, `--z-scanlines: 400`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `scroll-behavior: smooth` + all ambient/decorative animations (glitch, scanline flicker, noise, shimmer, wireframe rotation) gated inside `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Orbitron', sans-serif` (Google Fonts, mandatory for display/headings/brand/buttons); optional single complementary `--font-body` (`Rajdhani` or `Exo 2`) for long-form body legibility; load only used weights
- scale: fluid sizing down to 320px; display headings use `text-shadow: var(--glow-text)`; never glow long-form body copy
- icons: Google Material Symbols Outlined only; signature glyphs: `psychology`, `psychology_alt`, `settings`, `memory`, plus `bolt`, `shield`, `terminal`, `check_circle`, `error`, `close`, `menu`, `expand_more`, `star`, `arrow_upward`, `alternate_email`, `progress_activity`; no raw SVGs, images, or emojis

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (`--text-error`, `--border-error`, red glow); uppercase Orbitron label, 1px neon border, `--glow-*` intensifying on hover; `.is-loading` swaps label for CSS spinner or animated `progress_activity`
- card: `.card--feature`, `.card--pricing`, `.card--testimonial`, `.card--featured`; `--bg-secondary` (`#020205`), 1px `--border-default`, `--shadow-sm`, `--radius-md` or chamfered `clip-path`; hover `-2px` toward `--shadow-md`; cyan-tinted `.skeleton` shimmer
- other: `.toast` fixed bottom-right at `--z-toast` with neon border; `.faq__panel` animated via CSS `grid-template-rows` + `expand_more` 180deg rotation; `scroll-margin-top` on sections for sticky nav; optional pricing confirmation modal

## SECTIONS
- header: sticky backdrop-blur dark surface, 1px cyan bottom border; Orbitron wordmark (glitch-on-hover), anchor links, primary CTA; mobile `menu` hamburger (`aria-expanded`, animated slide-down panel, closes on link click & `Esc`)
- hero: full-viewport; CSS hex-lattice grid (`mask-image: radial-gradient(...)`) + rotating 3D `preserve-3d` wireframe cube/conic-gradient rings (`aria-hidden`, `pointer-events: none`); `<h1>` glitch via `attr(data-text)` cyan/pink `text-shadow` & `clip-path` slice bursts (readable at rest); urgent subheadline; `.btn--primary` + `.btn--ghost`; compact stats/trust strip
- features: 3 equal-height `.card--feature` cards (`psychology`, `memory`, `shield`/`bolt` icons, Orbitron title, copy)
- how_it_works: 3 steps `01 / 02 / 03` in Orbitron neon accent, icon + copy, animated neon connector line on desktop (vertical on mobile)
- testimonials: 3 `.card--testimonial` cards (one optionally featured); CSS-built initials avatar inside neon-bordered shape (no images), quote, fictional name/role, `star` rating
- pricing: 3 `.card--pricing` tiers (entry, featured middle with `--secondary`/`--accent-purple` glow + "MOST POPULAR" badge + `.btn--primary`, enterprise with `.btn--ghost`); `check_circle` feature lists; accessible Monthly/Annual toggle (`aria-pressed`, `aria-live` price updates)
- faq: 5-6 themed Q&As in CSS-animated accordion
- cta: strongest glow band; headline, supporting line, `.input-group` email capture (format validation + simulated async submit -> `.is-success` + `.toast` or inline error), 1-line privacy microcopy
- footer: brand block, 2-3 link columns (Product, Company, Legal; `href="#"` permitted), Material-symbol social links (`aria-label`), copyright, back-to-top (`arrow_upward`)
- extra: CSS-only ambient layers: `body::after` fixed CRT scanlines (`repeating-linear-gradient`, `--z-scanlines: 400`, opacity <=0.15, `pointer-events: none`) and subtle animated CSS digital noise grain

## DO / DONT
- do: keep all raw hex inside `:root` and style exclusively via CSS vars; gate all ambient motion under `prefers-reduced-motion: no-preference`; keep decorative overlays `pointer-events: none` and non-focusable; restrict neon pink/purple to headings, borders, and glows
- dont: do NOT add a light theme, theme toggle, or `localStorage` persistence; never use Tailwind color utilities bypassing `:root`; never glow body copy; never use raw SVGs, external images, or emoji icons
