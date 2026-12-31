# THEME: WILDLINE - a savanna that draws itself
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism fused with organic savanna/vector aesthetic, 2020s Digital; signature pure-CSS self-drawing choreography (staggered reveals, growing lines, rising grass); keywords: vector, safari, glass, translucent, blur; Light default with warm-espresso dark counterpart (never grayscale inversion)
- brand: WILDLINE ("a savanna that draws itself"); generative vector-art experience where users pick a horizon and watch sun, grass, and wildlife outlines draw line by line to frame and export; original English copy

## TOKENS
- light: default; `--primary:#4a3a28`; `--secondary:#6a5a44`; `--accent:#a08c6a` (decorative strokes, borders, icon fills only, NEVER text); `--bg-primary:#f2e8d4` (never `#ffffff`; use `#fefefe` if near-white needed); `--bg-secondary:#c9b896`; `--text-primary:#4a3a28`; `--text-secondary:#5a4a32`; `--text-success:#2f6b45`; `--text-error:#a23e2a`; `--border-default:rgba(90,74,50,0.18)`; `--border-success:rgba(47,107,69,0.5)`; `--border-error:rgba(162,62,42,0.5)`; `--glass-bg:rgba(242,232,212,0.55)`; `--glass-border:rgba(255,255,255,0.45)`; `--shadow-sm:0 2px 10px rgba(74,58,40,0.10)`; `--shadow-md:0 12px 32px rgba(74,58,40,0.16)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (warm espresso, pre-paint `localStorage` restore); `--primary:#c9b896`; `--secondary:#a08c6a`; `--accent:#c9b896`; `--bg-primary:#241c13`; `--bg-secondary:#33291d`; `--text-primary:#f2e8d4`; `--text-secondary:#c9b896`; `--text-success:#7ec99b`; `--text-error:#e8947c`; `--border-default:rgba(242,232,212,0.16)`; `--border-success:rgba(126,201,155,0.5)`; `--border-error:rgba(232,148,112,0.5)`; `--glass-bg:rgba(42,33,23,0.55)`; `--glass-border:rgba(242,232,212,0.14)`
- shape: `--glass-blur:16px`; `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; glass uses `backdrop-filter: blur(var(--glass-blur)) saturate(140%)` with `@supports` higher-opacity solid fallback
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `IntersectionObserver` adds `.in-view` to `.reveal` elements with custom-property stagger delays (visible without JS; pre-hidden only after JS loads); `prefers-reduced-motion` disables draw-in choreography, cloud drift, shimmer, transforms without hiding content

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Fraunces", serif` (italic accents allowed); `--font-base:"Inter", sans-serif`; Google Fonts `<link>` + `preconnect`
- scale: body >=16px, line measure <=70ch, fluid `clamp()` sizing, `scroll-margin-top` on sections
- icons: Google Material Symbols Rounded for every icon (`gesture`, `format_quote`, `person`, `check`, `expand_more`, `progress_activity`, `mail`, `share`, `rss_feed`, `language`, sun/moon); zero `<svg>` or external images (scenery is pure CSS gradients, pseudo-elements, border-radius, Material Symbols)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`background: var(--primary); color: var(--bg-primary)`), `.btn--glass` (frosted), `.btn--ghost`, `.btn--danger` (distinct clay on light, brighter clay on espresso); `--radius-md`; active `scale(0.97)`; loading swaps in rotating `progress_activity`
- card: `.glass-panel`/`.card` uses `--glass-bg`, `blur(var(--glass-blur)) saturate(140%)`, 1px `--glass-border`, `--radius-lg`, `--shadow-sm`, inset top-edge glass rim highlight; hover `translateY(-2px)`
- other: Tailwind `@layer components`/`@apply` or equal custom CSS with reusable classes only in HTML (never scatter raw utility strings in HTML); BEM exclusively; `.modal` demo dialog (`role="dialog"`, `aria-modal="true"`, focus trap, `Esc` + backdrop close, states: opening/open/loading/content/error/closing) showing pure-CSS looping self-drawing mini savanna

## SECTIONS
- header: sticky frosted glass bar; Fraunces "WILDLINE" + `gesture`; section anchors; theme toggle (`aria-pressed`, dynamic `aria-label` "Switch to dark mode"/"Switch to light mode"); primary CTA; mobile hamburger (`aria-expanded`/`aria-controls`) glass dropdown (`--z-dropdown`, `Esc` + link-click close)
- hero: full-viewport pure-CSS savanna (`aria-hidden="true"`): layered gradient sky (`#f2e8d4` -> `#c9b896` -> deeper tan), glowing radial-gradient sun, pseudo-element horizon hills, blurred drifting clouds, staggered scale-up grass blades; floating `.glass-panel` with eyebrow pill, Fraunces H1 with self-drawing animated `background-size` gradient underline, subcopy, `.btn--primary` "Start drawing", `.btn--glass` "Watch it draw" (opens `.modal`), scroll cue
- features: 3 glass cards (3->1): frosted icon badge, H3, description (Self-Drawing Vectors, Glass Layering, Living Scenes)
- how_it_works: 3 steps (1. Choose your horizon, 2. Watch it draw, 3. Frame & export) with numbered glass badges, Material Symbol, and dashed connector that grows (`scaleX`) when scrolled into view
- testimonials: 3 glass quote cards: `format_quote`, quote, glass-circle initials/`person` avatar, fictional designer name + role
- pricing: 3 tiers (Wanderer free, Explorer "Most popular" via stronger border + glass glow + badge text + `.btn--primary`, Cartographer pro); `check` lists, `.btn--ghost` elsewhere; accessible Monthly/Annual `.segmented` toggle (`aria-pressed`, `data-*` price swap, `aria-live="polite"`)
- faq: 5-6 native `<details class="faq__item">` / `<summary>` glass rows; `expand_more` rotates 180deg on `[open]`
- cta: full-width `.glass-panel` over deeper savanna gradient band; H2, supporting line, email `.input-group` (loading -> success `check` + e.g. "Welcome to the herd - check your inbox.")
- footer: flex columns: brand blurb; Product/Company/Resources groups; social/contact Material Symbols (`mail`, `share`, `rss_feed`, `language`) with `aria-label`; Privacy/Terms; dynamic copyright year

## DO / DONT
- do: raise local glass opacity over bright sun glow so body text meets >=4.5:1; wrap `backdrop-filter` in `@supports` with solid fallback; activate `.reveal` pre-hidden states only after JS loads
- dont: use `--accent` (`#a08c6a`) for informational text; use `#ffffff`, inline `<svg>`, or external images (including scenery); scatter raw Tailwind utility strings in HTML; turn dark mode into flat grayscale
