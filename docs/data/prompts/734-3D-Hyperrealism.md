# THEME: 3D & Hyperrealism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 3D & Hyperrealism; tactile spatial studio with WebGL depth, multi-layer physics lighting, parallax, and skeuomorphic inset highlights; Light = "Studio Daylight" (silver-lit gray), Dark = "Midnight Studio" (deep navy + glowing gold and burgundy rim light); deep-navy hero backdrop in both modes.
- brand: coherent fictional real-time 3D visualization SaaS; original concrete English marketing copy only.

## TOKENS
- light: `--primary: #001F3F` (Deep Navy); `--secondary: #800020` (Burgundy); `--accent-forest: #228B22`; `--accent-gold: #FFD700`; `--accent-silver: #C0C0C0`; `--bg-primary: #ECF0F4` (never `#FFFFFF`); `--bg-secondary: #FEFEFE`; `--text-primary: #001F3F`; `--text-secondary: #3E4E61`; `--text-success: #1A6B1A`; `--text-error: #800020`; `--border-default: rgba(0,31,63,.15)`; `--focus-ring-color: rgba(0,31,63,.55)`; gold text/fills on light use darkened tone `#B8860B` (`#FFD700` on dark surfaces only).
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (theme init at very top of `script.js`, zero inline `<script>`); `--bg-primary: #00162B`; `--bg-secondary: #022B47`; `--text-primary: #EEF3F9`; `--text-secondary: #A3B6C9`; `--text-success: #7DD87D`; `--text-error: #FF8095`; `--border-default: rgba(192,192,192,.18)`; `--focus-ring-color: rgba(255,215,0,.55)`; shadow color `rgba(0,0,0,.55)` (light `rgba(0,16,33,.28)`).
- shape: `--radius-sm: 10px`; `--radius-md: 16px`; `--radius-lg: 26px`; `--shadow-sm`, `--shadow-md` (2-3 stacked physics layers: contact, key, ambient), `--shadow-raised`, `--shadow-pressed`, `--shadow-inset-highlight`; `--spacing-gap: 1.5rem`; 5-10 stop gradients: `--gradient-gold` (`#FFF3C4 -> #FFD700 -> #B8860B -> #FFD700 -> #8A6D00`), `--gradient-silver`, `--gradient-depth` (navy -> forest-tinted navy -> near-black navy + burgundy glow stop).
- motion: `--transition-fast: 180ms`; `--transition-normal: 350ms`; `--ease-standard: cubic-bezier(.4,0,.2,1)`; `--ease-spatial: cubic-bezier(.16,1,.3,1)`; `--z-canvas: 0`; `--z-header: 900`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; `perspective: 1000px`; `translate3d()` via JS-updated `--px`/`--py` CSS vars; `.reveal` + `.is-visible` + `.reveal--d1`..`.reveal--d4`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Sora', sans-serif` (headings); `--font-base: 'Inter', sans-serif` (body).
- scale: fluid `clamp()` sizing (320px->1440px+); metallic gold `background-clip: text` key phrase in hero `h1` with solid `--accent-gold`-derived fallback.
- icons: Google Material Symbols (Rounded) (`light_mode`/`dark_mode`, `progress`, `check_circle`, `error`, `close`, `star`, `check`); Three.js WebGL 3D geometry authorized in hero only; no inline `<svg>` or local icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (metallic gold gradient + navy text), `.btn--secondary`, `.btn--ghost`, `.btn--danger` (burgundy-based in both modes); skeuomorphic raised multi-layer `box-shadow` + 1px `--shadow-inset-highlight`; hover `translateY(-1px)` + deeper shadow; `:focus-visible` `0 0 0 3px var(--focus-ring-color)`; `:active` `scale(0.97)` + `--shadow-pressed`; `.is-loading` CSS spinner or rotating `progress`; `.is-success`/`.is-error` icon swap + `aria-live`.
- card: `--bg-secondary`, `--border-default`, `--shadow-md`, `--radius-lg`; hover `translateY(-2px)` + deeper shadow + feature cards 3D tilt (max `4deg`, `perspective: 1000px`, via `--px`/`--py`, disabled on touch/reduced motion); `.card--skeleton`; `.card--empty`.
- other: Tailwind CSS Play CDN for layout utilities only (no inline `tailwind.config` script); BEM component classes in `style.css`; `filter: drop-shadow()` for icon/depth accents; `.overlay` mobile nav modal (`--ease-spatial`, `--z-modal`); `.faq-item` `grid-template-rows: 0fr -> 1fr` (one open at a time allowed, rotating chevron).

## SECTIONS
- header: sticky; brand wordmark, anchors (Features, How It Works, Testimonials, Pricing, FAQ) with `scroll-margin-top`, theme toggle, primary CTA, mobile hamburger -> `.overlay` menu.
- hero: full-viewport deep-navy backdrop; pinned Three.js UMD WebGL `<canvas aria-hidden="true">` at `--z-canvas` (`pointer-events: none`, `dpr <= 2`, debounced resize, paused when off-screen or tab hidden; 2-4 `MeshPhysicalMaterial` objects e.g. gold torus, glass icosahedron, brushed-silver sphere, gold key light, burgundy rim light, navy ambient, slow auto-rotate + subtle pointer camera drift; WebGL fallback hides canvas; reduced motion renders 1 static frame); 3-5 parallax layers (canvas, glow/orbs, floating glass chips, content) via rAF `--px`; eyebrow badge, `h1` with metallic gold phrase, subcopy, "Start Building Free" primary + secondary ghost CTA (`#how-it-works`), scroll cue.
- features: 3 `.card`s (flex row -> col) with skeuomorphic raised Material Symbol tile + 3D hover tilt.
- how_it_works: 3 equal-height flex step cards with metallic gradient number badges, pseudo-element connecting line, Material Symbol per step.
- testimonials: 3 quote cards: CSS gradient-initial avatar circles, 5 `star` icons (`aria-label="Rated 5 out of 5"`), name + role.
- pricing: 3 tiers (e.g., Starter Free, Pro $29/mo, Studio $99/mo); middle tier featured (gold "Most Popular" badge, elevated scale/shadow); Monthly/Annual segmented toggle (`aria-pressed`, ~20% savings) with `aria-live="polite"` update; `check` feature lists.
- faq: 6 `.faq-item` accordions (product, WebGL requirements, pricing, support, performance, refunds).
- cta: full-width 5+ stop `--gradient-depth` panel + layered glow; headline, subline, `.input-group` email capture with loading -> `aria-live` success.
- footer: brand + tagline; Product / Company / Resources cols; Material Symbol social icons (`aria-label`); copyright + Privacy/Terms.

## DO / DONT
- do: drive dynamic parallax/tilt exclusively via JS-updated CSS custom properties (`--px`, `--py`) and pre-defined `.reveal--d1`..`.reveal--d4` classes; pause Three.js offscreen/hidden.
- dont: add an inline `tailwind.config` or inline `<head>` script, use `#FFFFFF`, use `#FFD700` on light surfaces, or run WebGL loops/parallax under `prefers-reduced-motion`.
