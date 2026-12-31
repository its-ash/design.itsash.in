# THEME: KP 7 - aurora forecast
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s Digital; frosted translucent glass panels over slowly drifting aurora gradients, layered blur, generous radii, subtle glow; keywords: aurora, borealis, report, glassmorphism, animated, glass, translucent, gradient, blur; Light default (`prefers-color-scheme: dark` honored unless `localStorage` `kp7-theme` is set)
- brand: KP 7 (fictional aurora-borealis forecast & geomagnetic KP 0-9 alert service; KP 7 = strong geomagnetic storm); English copy only

## TOKENS
- light: default (`color-scheme: light`); `--primary:#0a1a33`; `--secondary:#071026`; `--bg-primary:#dce6f2`; `--bg-secondary:#eef3fa` (`#fefefe` only where near-white needed); `--text-primary:#060a18`; `--text-secondary:rgba(6,10,24,0.68)`; `--text-success:#0d7a55`; `--text-error:#b3261e`; `--border-default:rgba(6,10,24,0.14)`; `--border-error:#b3261e`; `--border-success:#0d7a55`; `--accent-aurora:#2fd6a4`; `--focus-ring:#0a1a33`; `--aurora-1:#35e0b0`; `--aurora-2:#57d0e0`; `--aurora-3:#dce6f2`; `--glass-bg:rgba(254,254,254,0.45)`; `--glass-border:rgba(6,10,24,0.10)`; `--shadow-sm:0 2px 8px rgba(3,5,14,0.08)`; `--shadow-md:0 12px 32px rgba(3,5,14,0.16)`; aurora blobs use `mix-blend-mode: soft-light` at reduced opacity
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (with `.light` override); `color-scheme: dark`; `--primary:#dce6f2`; `--secondary:#0a1a33`; `--bg-primary:#03050e`; `--bg-secondary:#0b1220`; `--text-primary:#dce6f2`; `--text-secondary:rgba(220,230,242,0.72)`; `--text-success:#3fe0ac`; `--text-error:#ff7d74`; `--border-default:rgba(220,230,242,0.16)`; `--border-error:#ff7d74`; `--border-success:#3fe0ac`; `--accent-aurora:#3fe0ac`; `--focus-ring:#3fe0ac`; `--glass-bg:rgba(10,26,51,0.45)`; `--glass-border:rgba(220,230,242,0.14)`; `--shadow-sm:0 2px 10px rgba(0,0,0,0.45)`; `--shadow-md:0 14px 40px rgba(0,0,0,0.55)`; aurora blobs use `mix-blend-mode: screen`; optional CSS starfield dot pattern hidden in light
- shape: `--glass-blur:16px`; `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:28px`; `--spacing-gap:1.5rem`; `--z-nav:900`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`; `@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px)))` raises glass alpha >=0.85
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; keyframes: aurora drift (`blur()` + slow `hue-rotate()`), status-dot pulse, `.skeleton` shimmer, spinner; `prefers-reduced-motion: reduce` disables drift/pulses/spins/reveals/transforms while keeping static gradients visible and swapping spinner to opacity pulse

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk', var(--font-base)` (500/600/700); `--font-base:'Inter', system-ui, sans-serif` (400/500/600); Google Fonts `<link>` with `preconnect` + `display=swap`
- scale: fluid `clamp()` sizing; `section[id]{scroll-margin-top:96px}`
- icons: Google Material Symbols Rounded (`display=block`, `font-variation-settings:'FILL' 0,'wght' 400,'GRAD' 0,'opsz' 24`; `.icon--filled` sets `'FILL' 1` for rating stars); glyphs: `flare`, `dark_mode`, `light_mode`, `menu`, `monitoring`, `travel_explore`, `notifications_active`, `pin_drop`, `satellite_alt`, `bolt`, `check`, `check_circle`, `expand_more`, `close`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn--primary` aurora gradient fill with `--bg-primary`-family dark text; `.btn--ghost` glass surface + `--border-default`; `.btn--danger` distinct in both themes; 2px `--focus-ring` outline + offset; active `scale(0.97)`
- card: `--glass-bg` + `backdrop-filter: blur(var(--glass-blur))` (+ `-webkit-`), 1px `--glass-border`, `--radius-lg`, `--shadow-sm`; `.card--featured` adds gradient border, stronger elevation, "Most popular" ribbon; empty state = Material Symbol in glass circle + 1 guidance sentence
- other: clean custom CSS with Tailwind-style `@layer reset, tokens, base, layout, components, utilities` (no Tailwind Play CDN); BEM only; `.js-enabled` gates scroll-reveal initial states; `.toast` (`--z-toast`, 4s auto-dismiss); optional "What is KP?" glass modal from hero badge (`--z-modal`)

## SECTIONS
- header: sticky glass navbar (`--z-nav`); "KP 7" + `flare`; links (Features, How It Works, Pricing, FAQ); icon-only toggle (`dark_mode`/`light_mode`, `aria-label="Toggle dark mode"`, `aria-pressed`); compact "Start free" CTA; <768px collapses to `menu`-controlled glass dropdown
- hero: `#hero`; full animated aurora background; live-status glass badge ("Live KP index: 7 - Strong storm" + pulsing dot); `h1`; subcopy; primary gradient CTA + ghost glass CTA; stats strip ("27-day solar outlook · 40,000+ locations · 4.9/5 from chasers"); optional pure-CSS mini bar chart of tonight's KP values in glass panel (`aria-hidden` + `sr-only` summary)
- features: `#features`; 3 glass cards: Live KP index tracking (`monitoring`), Hyperlocal visibility windows (`travel_explore`), Storm alerts that beat the rush (`notifications_active`), each with glass icon circle, title, 1 sentence
- how_it_works: `#how-it-works`; 3 numbered step cards (01 `pin_drop` "Set your location", 02 `satellite_alt` "We watch the solar wind", 03 `bolt` "Your phone lights up first") with desktop-only horizontal connector line
- testimonials: `#testimonials`; 3 glass quote cards: 5 filled stars, quote, gradient glass initials circle, name + location (Tromso, Fairbanks, Reykjavik)
- pricing: `#pricing`; 3 tiers: Stargazer ($0), Aurora Chaser ($9/mo, featured: "Most popular" ribbon, elevated glass, gradient border, primary CTA), Expedition ($29/mo, ghost CTA); 4-5 `check` rows each; optional Monthly/Yearly `role="group"` segmented toggle (`aria-pressed`)
- faq: `#faq`; 6-item single-open accordion (first open by default, `grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg): What does "KP" mean?, How accurate is the forecast?, Do I need total darkness?, When is aurora season?, Can I cancel anytime?, Which countries are covered?
- cta: `#cta`; centered glass panel over aurora glow; `h2` "Never miss a storm again."; email signup (1200ms loading -> success + toast, resets after 4s); microcopy "Free to start. No spam. Unsubscribe anytime."
- footer: brand blurb; 3 columns (Product: Features/Pricing/FAQ; Company: About/Blog/Contact; Legal: Privacy/Terms/Cookies); social links as text pills (do not fake brand logos with Material Symbols); auto-updating copyright year

## DO / DONT
- do: reserve `#3fe0ac`/`--accent-aurora` for gradients, glows, focus rings, success states; use `#fefefe` over `#ffffff`; clip horizontal overflow on `body` and aurora container (`overflow-x: clip`)
- dont: use aurora green for body text; load Tailwind Play CDN; fake social brand logos with Material Symbols; use pure `#ffffff`
