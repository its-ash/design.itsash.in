# THEME: macOS Vibrancy / Translucency
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: frosted-glass desktop OS translucency; Apple-toned native macOS software clarity; layered vibrancy sampling fixed gradient wallpaper
- brand: fictional macOS-native productivity/desktop app; concise Apple-toned English marketing copy; no lorem ipsum

## TOKENS
- light: `--color-bg: #dfe6ee`; `--color-surface: rgba(255,255,255,0.55)`; `--color-surface-strong: rgba(255,255,255,0.78)`; `--color-border: rgba(0,0,0,0.08)`; `--color-text: #1d1d1f`; `--color-text-muted: rgba(29,29,31,0.6)`; `--color-primary: #007aff` (darken e.g. `#0066d6` if white-on-primary fails contrast); `--color-on-primary: #ffffff`; `--color-accent: #ff9f0a`; `--color-scrim: rgba(255,255,255,0.4)`; `--color-success: #34c759`; `--color-error: #ff3b30`; `--color-border-success: rgba(52,199,89,0.55)`; `--color-border-error: rgba(255,59,48,0.55)`; `--surface-fallback: #f2f5f9`; `--bg-image: linear-gradient(160deg, #a7c6f2 0%, #dfe6ee 45%, #f3d9c4 100%)`; near-white `#fefefe` (never `#ffffff` as page bg)
- dark: `--color-bg: #1c1c1e`; `--color-surface: rgba(44,44,46,0.55)`; `--color-surface-strong: rgba(58,58,60,0.78)`; `--color-border: rgba(255,255,255,0.12)`; `--color-text: #f5f5f7`; `--color-text-muted: rgba(245,245,247,0.6)`; `--color-primary: #0a84ff`; `--color-accent: #ff9f0a`; `--color-scrim: rgba(0,0,0,0.45)`; `--color-success: #30d158`; `--color-error: #ff453a`; `--color-border-success: rgba(48,209,88,0.55)`; `--color-border-error: rgba(255,69,58,0.55)`; `--surface-fallback: #26282c`; `--bg-image: linear-gradient(160deg, #16233f 0%, #1c1c1e 45%, #33241b 100%)`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.4)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.45)`; `--shadow-lg: 0 20px 48px rgba(0,0,0,0.55)`; `--shadow-inset-hi: inset 0 1px 0 rgba(255,255,255,0.08)`
- shape: `--radius-sm: 8px`; `--radius-md: 10px`; `--radius-lg: 14px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.06)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.10)`; `--shadow-lg: 0 20px 48px rgba(0,0,0,0.14)`; `--shadow-inset-hi: inset 0 1px 0 rgba(255,255,255,0.6)`; `--blur-backdrop: 20px`; `--blur-backdrop-strong: 30px`; `--vibrancy: blur(var(--blur-backdrop)) saturate(1.8)`; `--vibrancy-strong: blur(var(--blur-backdrop-strong)) saturate(1.8)`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; local window tokens `--tl-red: #ff5f57`; `--tl-yellow: #febc2e`; `--tl-green: #28c840`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans: 'Inter', -apple-system, 'SF Pro Text', 'Helvetica Neue', system-ui, sans-serif`; `--font-display: 'Inter', -apple-system, 'SF Pro Display', system-ui, sans-serif`; `--font-mono: 'Roboto Mono', 'SF Mono', ui-monospace, monospace`; Google Fonts Inter (400-800) + Roboto Mono mandatory primary with Apple stack retained as fallback
- scale: fluid `clamp()` on display scale (`--text-4xl`/`--text-5xl`), tight tracking
- icons: Google Material Symbols Rounded; glyphs `dark_mode`, `light_mode`, `menu`, `expand_more`, `star`, `check`

## COMPONENT OVERRIDES
- btn: glass recipe + `--radius-md` + weight 500; hover `--shadow-md` + `filter: brightness(1.03)`; `.btn--primary` solid `--color-primary` + `--color-on-primary` (no translucency); `.btn--danger` from `--color-error`
- card: *panel* material (`--color-surface` + `--vibrancy` + `--shadow-md` + 1px `--color-border` + `--shadow-inset-hi`), `--radius-lg`, `padding: var(--space-6)`; interactive hover `translateY(-2px)` + `--shadow-lg`; focus-within `--color-primary` border + 3px ring; `.skeleton` sweeping `--color-scrim` shimmer; `.card--empty` in CSS
- other: glass recipe = translucent bg + `backdrop-filter` (`-webkit-` prefixed) + 1px `--color-border` + `--shadow-inset-hi`; tiers: *menu* (`--color-surface` + `--vibrancy` + `--shadow-sm`), *panel* (`--color-surface` + `--vibrancy` + `--shadow-md`), *HUD* (`--color-surface-strong` + `--vibrancy-strong` + `--shadow-md`/`--shadow-lg`); `@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px)))` and `@media (prefers-reduced-transparency: reduce)` swap to solid `var(--surface-fallback)` with filters disabled; `.input` focus uses `--color-primary` border + `color-mix` 3px glow; cascade order `:root` light -> `@media (prefers-color-scheme: dark)` -> `.light`/`.dark` explicit classes

## SECTIONS
- header: floating sticky glass `.nav` (*menu* tier) centered in max-width container; brand mark (icon + wordmark), anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, "Get Started" CTA to `#pricing`; collapses `<=820px` into `menu` trigger opening *menu* dropdown (`--z-dropdown`)
- hero: column mobile -> row desktop; text block (glass badge pill with accent dot, display `h1`, muted subhead, `.btn--primary` + secondary `.btn` to How It Works) + *HUD* glass app window (`role="img"`, `aria-label`) with traffic-light dots (`--tl-red`, `--tl-yellow`, `--tl-green`, `aria-hidden`), fake sidebar, `.skeleton` content bars
- features: heading + subheading; 3 interactive `.card` items (`flex: 1 1 300px`, wrap); Material Symbol in glass circle, title, description, "Learn more" link
- how_it_works: 3 steps row (desktop) -> column (mobile); numbered glass badges (`01`/`02`/`03`), title, description; decorative hairline connectors desktop-only
- testimonials: 3 non-interactive glass cards (no hover lift, no false affordance); quote, glass circle initials avatar (no external images), name, role, 5 `--color-accent` stars (`aria-hidden` + sr-only "Rated 5 out of 5")
- pricing: 3 tiers; tier name, price, `--color-success` check list, CTA (loading -> success flow); middle `.pricing-card--featured` uses *HUD* tier + `--shadow-lg` + accent "Most Popular" badge + `.btn--primary`
- faq: 5-6 native `<details>`/`<summary>` glass panels; `expand_more` rotates 180deg on `[open]`, hover bg shift, fade/slide body; optional single-open JS
- cta: full-width *panel* glass container; headline, subhead, email capture form (`aria-live="polite"`)
- footer: top hairline, muted text; flex-wrap brand + tagline, Product/Company/Resources link groups, 44x44 social icon buttons; bottom bar copyright + Privacy/Terms (`href="#"` stubs permitted only here)

## DO / DONT
- do: apply `background: var(--bg-image); background-attachment: fixed;` on `body` so materials sample wallpaper; verify contrast on composited glass in both themes (darken light `--color-primary` e.g. `#0066d6` if needed); implement `@supports` + `prefers-reduced-transparency` fallbacks; use canonical BEM blocks (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`, `.pricing-card--featured`, `.faq__item`)
- dont: use `#ffffff` as page bg; add hover lift to testimonial cards; make `.btn--primary` translucent; use inline SVGs or `style=""`
