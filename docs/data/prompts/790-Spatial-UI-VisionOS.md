# THEME: Spatial UI (VisionOS)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024 spatial computing (VisionOS); frosted glass panels floating in an ambient depth scene, 15-30% translucency, vibrant system accents, gaze-hover scale effects, dynamic pointer lighting, full light/dark immersion.
- brand: invent one consistent fictional spatial-computing brand (e.g. `Aether`, no real trademarks); original English copy only; no lorem ipsum; no images anywhere.

## TOKENS
- light: soft ambient sky gradient scene (e.g. `#eef3fa -> #dfe8f5`, never `#ffffff`, `#fefefe` only if unavoidable); `--primary: #0A84FF` (system blue active/CTA); `--secondary: #BF5AF2` (system purple accents/gradients); `--bg-primary`; `--bg-secondary`; `--text-primary: #1d1d1f`; `--text-secondary`; `--text-success: #30D158`; `--text-error: #FF453A`; `--border-default`, `--border-success`, `--border-error`; `--glass-bg: rgba(255,255,255,0.22)` (15-30% opacity), `--glass-bg-strong`, `--glass-bg-subtle`, `--glass-border`, `--glass-highlight`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` + OS fallback); deep immersive scene gradient (e.g. `#050510 -> #14142b` with violet hint); `--glass-bg: rgba(28,28,32,0.40)`; `--text-primary: #f5f5f7`; darker shadows (`rgba(0,0,0,0.45)`); system colors preserved.
- shape: `--radius-sm: 12px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--glass-blur: blur(40px) saturate(180%)`; `--shadow-sm`, `--shadow-md: 0 8px 32px rgba(0,0,0,0.10)`, `--shadow-glass`, `--shadow-depth` (near-plane); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; 3 depth plane utilities: `far` (more blur, lower opacity, faint shadow), `mid` (standard glass), `near` (sharp material, `--shadow-depth`, strongest hover).
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.32, 0.72, 0, 1)`; `--ease-gaze: cubic-bezier(0.34, 1.56, 0.64, 1)` (springy scale only); `--pointer-x`, `--pointer-y` (rAF-throttled hero pointer lighting sheen, disabled on coarse pointers); rAF scroll parallax on orbs/panes + idle float (`translateY +-6px`, 6-8s ease-in-out infinite alternate); IntersectionObserver staggered fade + rise + scale-in; `prefers-reduced-motion` disables parallax, float, pointer lighting, scale transforms, and reveals.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`; `--font-base`: `'Inter'` (400/500/600/700, approximates Apple system typeface).
- scale: fluid `clamp()` typography (320px-1440px+); clean custom CSS (or Tailwind `@layer`/`@apply` mapped back to variables); strict BEM.
- icons: Google Material Symbols (Rounded variable font); verifiable glyphs: `view_in_ar`, `blur_on`, `layers`, `gesture`, `touch_app`, `rocket_launch`, `check`, `check_circle`, `error`, `expand_more`, `format_quote`, `person`, `alternate_email`, `dark_mode`, `light_mode`, `progress`; no inline SVGs, local files, or emoji icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` with soft glow shadow); `.btn--glass` (full glass recipe); `.btn--danger` distinct in both themes; gaze-hover `scale(1.02-1.05)` with `--ease-gaze` on both `:hover` and `:focus-visible` + shadow deepen + top-edge highlight brighten; `:focus-visible` ring via `box-shadow` using `--primary`.
- card: full glass recipe (`background: var(--glass-bg)`, `backdrop-filter: var(--glass-blur)` + `-webkit-`, `@supports not` opaque fallback, `1px solid var(--glass-border)`, `--radius-lg`, `--shadow-glass`); gaze-hover `translateY(-2px)` + `scale(1.02)`; `:focus-within` border shifts toward `--primary`; `.skeleton` shimmer + empty pattern defined in CSS only (not rendered on page).
- other: `.input-group` email capture (`.is-loading` -> `.is-success` + status message); FAQ accordion (`grid-template-rows: 0fr/1fr`, `expand_more`); fixed glass pill theme toggle (`dark_mode`/`light_mode`); NO modals or unrequested popups.

## SECTIONS
- header: slim fixed floating glass header (inset margin, glass recipe) with brand wordmark, section anchors (hidden on small screens), glass pill theme toggle; `scroll-padding-top`.
- hero: `min-height: 100vh` (`100svh` fallback), centered flex col; ambient backdrop + parallax orbs + 2-3 floating glass windows at `far`/`mid`/`near` depth planes (3-dot chrome, abstract CSS bars/dots/tiles, pointer radial sheen); glass eyebrow pill, `clamp()` `<h1>`, supporting copy, `.btn--primary` `"Get Started"` + `.btn--glass` `"See How It Works"` (anchors to How It Works, no fabricated video), scroll cue.
- features: 3 glass cards (3 -> 1 col) with gradient glass icon tile + Material Symbol + `<h3>` + description + gaze-hover.
- how_it_works: 3 numbered glass circles (`01`/`02`/`03`) with horizontal desktop -> vertical mobile connector line, icon, `<h3>`, text.
- testimonials: 3 glass quote cards (`format_quote`, quote, glass avatar circle with `person`, name, role; 1 card may sit on `near` depth plane).
- pricing: 3 tiers; middle `.card--featured` with vibrant border/glow + `"Most Popular"` glass badge + `.btn--primary`; others `.btn--glass`; `check` feature lists; CTAs anchor to Final CTA.
- faq: 4-6 Q&A pairs in glass accordion items.
- cta: full-width `--glass-bg-strong` panel with large radius + glow; `<h2>`, copy, email `.input-group` + `.btn--primary`, privacy note, `aria-live` status region.
- footer: glass `<footer>` with brand + tagline, 3 link columns (`Product`, `Company`, `Resources`, e.g. About, Careers, Blog, Privacy, Terms, Contact as `href="#"`), bottom copyright row.
- extra: fixed full-viewport ambient backdrop (`aria-hidden="true"`, `pointer-events: none`, gradient + blurred color orbs in `--primary`/`--secondary`/teal) so glass panels always have backdrop contrast to blur; limit stacked `backdrop-filter` layers for performance.

## DO / DONT
- do: ensure >=4.5:1 text contrast on 15-30% translucent glass in both light and dark modes; pair `:focus-visible` with gaze-hover scale; rAF-throttle pointer/scroll handlers and disable pointer sheen on coarse pointers.
- dont: add unrequested modals/popups or fabricate a hero video; use pure `#ffffff` background, any images, inline SVGs, or emoji icons.
