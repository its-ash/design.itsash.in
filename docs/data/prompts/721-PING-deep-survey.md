# THEME: PING - Deep Survey
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s interactive/animated scientific instrument panel fused with modern SaaS; sonar metaphor with abyssal teal surfaces, expanding concentric ping rings, radial aqua glows, fine sonar-screen grain, strict grid layout; keywords: sonar, deep, interactive, animated, gradient, grid-layout
- brand: "PING - Deep Survey", fictional acoustic-sonar deep-ocean survey SaaS; original English copy (acoustic mapping, seafloor telemetry, hadal-zone surveys, ping rates, depth ratings; headline direction: "Map the abyss. One ping at a time."); Tailwind Play CDN/utilities for layout+spacing only + `@layer components`; strict BEM (`.hero__title`, `.card--featured`, `.faq__item`, `.btn--primary`); `localStorage` key `ping-theme`

## TOKENS
- light: default; `--primary:#0f4a45`; `--text-on-primary:#edf5f3`; `--secondary:#39e6cf`; `--accent-strong:#1d7f74`; `--bg-primary:#edf5f3`; `--bg-secondary:#fefefe`; `--text-primary:#071318`; `--text-secondary:#0e2b30`; `--text-success:#1d7f74`; `--text-error:#e0525e`; `--border-default:rgba(14,43,48,.18)`; `--border-success:rgba(29,127,116,.55)`; `--border-error:rgba(224,82,94,.55)`; `--focus-ring:#1d7f74`; `--shadow-sm`/`--shadow-md` abyss-tinted
- dark: `.dark` + `prefers-color-scheme:dark`; `--primary:#39e6cf`; `--text-on-primary:#04090b`; `--secondary:#39e6cf`; `--accent-strong:#39e6cf`; `--bg-primary:#04090b`; `--bg-secondary:#071318`; `--text-primary:#e9fbf8`; `--text-secondary:#9cc8c2`; `--text-success:#39e6cf`; `--text-error:#ff8b93`; `--border-default:rgba(57,230,207,.22)`; `--border-success:rgba(57,230,207,.5)`; `--border-error:rgba(255,139,147,.5)`; `--focus-ring:#39e6cf`; theme-invariant deep tokens (hero/CTA/footer): `--bg-abyss:#04090b`, `--bg-deep:#071318`, `--bg-abyss-teal:#0e2b30`, `--text-on-deep:#e9fbf8`, `--text-on-deep-secondary:#9cc8c2`, `--gradient-deep`: vertical `#04090b -> #071318 -> #0e2b30`, `--glow-ping`: radial `rgba(57,230,207,.35) -> transparent`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:24px`; `--radius-pill:999px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`; two-layer focus ring `box-shadow` with `--bg-primary` gap + `--focus-ring`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; keyframes: ping rings (`scale(0.2->1)` + fade, 3-4 staggered ~800ms, infinite), pulse dot (aqua glow shadow), `.skeleton` shimmer, spinner, float; reduced motion renders static concentric borders, static spinner icon, immediate reveals

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (500, 700) -> `--font-display`; Inter (400, 500, 600) -> `--font-base`
- scale: H1 gradient text with solid-color fallback; vertical section rail labels (`writing-mode:vertical-rl` on >=1024px, e.g. "01 - FEATURES", hidden/horizontal on mobile)
- icons: Google Material Symbols Rounded; filled variant on feature tiles (`font-variation-settings:'FILL' 1`); glyphs: `light_mode`, `dark_mode`, `menu`, `format_quote`, `star`, `check_circle`; no brand glyphs in footer

## COMPONENT OVERRIDES
- btn: `--radius-pill`, `--primary` bg + `--text-on-primary`; `.btn--primary`, `.btn--secondary`, `.btn--danger` (coral-red family); `.is-loading` CSS-animated Material Symbol spinner
- card: `.card--featured`, `.card--empty`; `--bg-secondary`, `--border-default`, `--radius-md`+; icon tiles use `aspect-ratio:1/1`, aqua glow, hover ring pulse
- other: CSS Grid for macro layouts, Flexbox (`align-items:center` default) for internals; CSS-only noise/grain (`repeating-radial-gradient`/`repeating-linear-gradient` 2-3px scale, `opacity:0.05-0.08`, `mix-blend-mode:overlay`, `pointer-events:none` above bg / below text); `--glow-ping` uses `mix-blend-mode:screen` on deep surfaces; pseudo-element link underline grow; modal unused (tokens reserved)

## SECTIONS
- header: sticky, scroll shadow/backdrop; wordmark "PING" + animated ping-dot; anchors (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; mobile `menu` dropdown (`--z-dropdown`); skip link
- hero: full-viewport theme-invariant `--gradient-deep` + `--glow-ping` (`mix-blend-mode:screen`) + grain; centered `aspect-ratio:1` sonar visual (3-4 staggered concentric aqua rings + pulsing center dot); eyebrow "Acoustic intelligence for the deep", gradient H1, subcopy, 2 CTAs ("Start a survey" primary, "See it in action" anchor secondary), status ticker ("Rated to 6,000 m · 99.2% ping success · Live telemetry" + Material icons)
- features: 3 cards (`repeat(3,1fr)` -> `1fr` <768px); filled Material icon tile (`aspect-ratio:1/1`, aqua glow, hover ring pulse), `h3`, copy (hadal-grade sensors, real-time seafloor rendering, adaptive acoustic filtering)
- how_it_works: 3 steps ("01 Deploy -> 02 Ping -> 03 Read"), number, icon, title, copy; desktop `writing-mode:vertical-rl` rail labels + gradient connector line with animated traveling pulse dot; IntersectionObserver `.in-view` stagger
- testimonials: 3-col -> 1-col; `format_quote`, quote, CSS initials tile (aqua gradient + dark text), name, role, 5 `star` icons (`aria-label="Rated 5 out of 5"`)
- pricing: 3 tiers ("Shoal" / "Ridge" / "Abyss"), 3-col -> 1-col; middle "Ridge" featured (desktop scale elevation, aqua border glow, "Most popular" pill, primary CTA; others secondary outline); price + period, `check_circle` feature list
- faq: 5-6 items (depth rating, calibration, data ownership, offline mode); `grid-template-rows:0fr->1fr`
- cta: full-width theme-invariant deep panel (gradient + blend glow + grain + smaller ping rings); headline, 1-line copy, email `.input-group` with ~1.2s local loading -> `.is-success`
- footer: theme-invariant deep panel; Product (Features, Pricing, Changelog), Resources (Docs, API reference, System status), Company (About, Contact, Careers), secondary legal row (Privacy, Terms); text-based social links; "All systems operational" + pulsing aqua dot; auto copyright year

## DO / DONT
- do: restrict brand colors to the 6 sanctioned hex values (`#04090b`, `#071318`, `#0e2b30`, `#39e6cf`, `#1d7f74`, `#0f4a45`) + coral-red error family; pair dark text on aqua initials tiles; genuinely use Grid, Flex, blend modes, keyframes, transforms, gradients, radius, `aspect-ratio`, `writing-mode`
- dont: use `#39e6cf` for light-mode body text or sole state indicator (decorative only on light bg); use `#ffffff` (`#fefefe` max); fake brand icons with Material Symbols; use Tailwind default palette colors
