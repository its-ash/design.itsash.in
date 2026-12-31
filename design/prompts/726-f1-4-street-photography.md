# THEME: f/1.4 - Street Photography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital glassmorphism; frosted translucent panels floating over candid monochrome street imagery; soft rust-red accents, cool gray gradients, camera-technical EXIF microcopy (e.g., `ISO 400 · 1/250s · f/1.4`); candid, confident English editorial voice
- brand: "f/1.4", fictional street-photography community & creative toolkit; no real trademarks, no lorem ipsum, no "coming soon" stubs

## TOKENS
- light: default presentation (`✓ Light / ○ Dark`); `--primary:#141416` (ink black); `--secondary:#c23b22` (rust red accent); `--bg-primary:#ececee` (soft gray base, pure `#ffffff` forbidden, use `#fefefe`-family tints); `--bg-secondary:#d8d8dc`; `--bg-glass:rgba(254, 254, 254, 0.55)`; `--border-glass:rgba(255, 255, 255, 0.38)`; `--text-primary:#141416`; `--text-secondary:#5a5a64` (`#7a7a84` reserved for borders/muted meta only); `--text-success:#1e7a46`; `--text-error:#b3261e`; `--border-default:rgba(20, 20, 22, 0.12)`; `--border-success:#1e7a46`; `--border-error:#b3261e`; `--text-on-accent:#fefefe` (flips in dark mode)
- dark: mandatory via `.dark` class & `@media (prefers-color-scheme: dark)` (`localStorage` key `"theme"`); `--bg-primary:#141416`; `--bg-secondary:#1e1e23`; `--bg-glass:rgba(30,30,35,0.5)`; `--border-glass:rgba(236,236,238,0.12)`; `--text-primary:#ececee`; `--text-secondary:#d8d8dc`; `--secondary:#e0563a` (lightened for AA contrast); `--text-on-accent:#141416` (light accent surface pairs with dark text); `--text-success:#4ade80`; `--text-error:#ff9b8f`; matching border tokens
- shape: `--radius-sm:10px`; `--radius-md:18px`; `--radius-lg:28px`; `--shadow-sm:0 2px 8px rgba(20, 20, 22, 0.08)`; `--shadow-md:0 12px 32px rgba(20, 20, 22, 0.16)`; `--glass-blur:18px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; aspect ratios: `3/2` street shots, `1/1` avatars
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; IntersectionObserver reveal + `.skeleton` shimmer wrapped in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Bebas Neue', sans-serif` (oversized street-poster headlines); `--font-base:'Inter', sans-serif` (400-700); `--font-mono:'JetBrains Mono', monospace` (EXIF/metadata microcopy)
- scale: fluid `clamp()` typography; hero H1 `~3rem->6.5rem`; breakpoints ~640/768/1024px
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">`); key glyphs: `aperture`, `menu`, `location_on`, `tune`, `emoji_events`, `photo_camera`, `cloud_upload`, `workspace_premium`, `star`, `check`, `add`

## COMPONENT OVERRIDES
- btn: `.btn` (min 44x44px, active `scale(0.97)`); `.btn--primary` (`--secondary` bg, `--text-on-accent` text); `.btn--ghost` (glass surface, hairline `--border-glass`); `.btn--danger` (distinct error tokens in both themes); `.btn--lg`; `.btn--loading` (CSS/icon spinner without dimension shift); `.btn--success`/`.btn--error`
- card: `.card` glass panels: `background:var(--bg-glass)`, `backdrop-filter:blur(var(--glass-blur)) saturate(140%)` (with `-webkit-` fallback), `1px solid var(--border-glass)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` to `--shadow-md`; `:focus-within` accent border highlight; `.skeleton` shimmer cleared on `img` `load` (`.is-loaded`); `.empty-state`
- other: pure custom CSS in `style.css` using `@layer tokens, base, layout, components, utilities;` (no build step, no Tailwind CDN); BEM + `.btn`, `.card`, `.input-group`, `.chip`, `.skeleton`, `.empty-state`, `.toast`; pure Flexbox layout (`align-items:center` default); picsum imagery (`https://picsum.photos/seed/<seed>/<w>/<h>.jpg`) styled with `filter: grayscale(100%) contrast(1.1)`; `.toast` (`--z-toast`, `role="status"`/`aria-live="polite"`); no modals required (follow standard accessible overlay spec if introduced)

## SECTIONS
- header: sticky frosted glass bar (`backdrop-filter`, `--z-dropdown`); "f/1.4" mono/display wordmark; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; `<768px` `menu` icon button opening accessible disclosure panel (`aria-expanded`, `Esc` closes)
- hero: `min-height:90vh` flex column centered; layered backdrop: seeded picsum street photo (grayscale, slight scale) under gradient mesh (2+ soft radial gradients: rust `#c23b22` at 0.25-0.35 alpha + cool gray `#d8d8dc`) + subtle vignette; large glass panel with mono EXIF chip (`ISO 400 · 1/250s · f/1.4`), oversized `--font-display` H1 (e.g., "The street doesn't pose. Neither do we."), subline, CTAs (`.btn--primary` "Join the hunt", `.btn--ghost` "See the gallery" anchor); 1-2 floating glass "polaroid" chips; pure-CSS aperture-ring motif built from `conic-gradient` + `border-radius` (no SVG)
- features: 3 glass cards: Curated Street Spots (`location_on`), Wide-Open Presets (`tune`), Weekly Challenges (`emoji_events`)
- how_it_works: 3 steps (row -> column mobile): 01 Shoot wide open (`photo_camera`) -> 02 Share your frames (`cloud_upload`) -> 03 Get featured (`workspace_premium`); oversized mono numerals + connecting line
- testimonials: 3 glass quote cards with `1/1` initial-monogram avatar circles, name + role, five `star` symbols (`aria-hidden` + visually hidden "Rated 5 out of 5"); mobile scroll-snap rail (`scroll-snap-type:x mandatory`, `scroll-snap-align:center`), 3-column grid `>=1024px`
- pricing: 3 tiers: Rookie (`$0`), Street Pro (`$12/mo` - highlighted: rust border, "Most popular" badge, slight scale/elevation, `.btn--primary`), Studio (`$29/mo`); feature lists with `check` icons; `.btn--ghost` on non-featured
- faq: 5-6 native `<details>/<summary>` accordions in glass container (gear requirements, preset compatibility, selling shots, challenges, cancellation) with rotating `add` icon
- cta: wide glass panel over fresh gradient blobs; headline + email `.input-group` (~1.2s loading -> `.btn--success` + `.toast`)
- footer: inverted surface (`--primary` bg + light text); brand, tagline, 2-3 secondary link columns, labeled generic Material Symbol social/contact icon buttons, EXIF sign-off microcopy, JS current year

## DO / DONT
- do: keep pure `#ececee`/`#fefefe` tints; flip `--text-on-accent` to `#141416` in dark mode; apply `grayscale(100%) contrast(1.1)` to picsum photos; preserve cascade `@layer` order
- dont: use `#ffffff`, Tailwind CDN, raw inline SVGs, local icon files, SVG aperture rings, or full-page scroll trapping
