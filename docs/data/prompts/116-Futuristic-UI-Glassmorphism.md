# THEME: Futuristic UI Glassmorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Futuristic, Analytical, Cinematic; Future Glass era; Glass & Soft UI; dark-only; pure-CSS isometric 3D panels, glowing circuit traces, blur, internal luminescence
- brand: Invent one fictional real-time analytics intelligence platform (e.g., NexaFlow, Lumina, Aetheris); realistic English metrics, personas, prices; zero lorem ipsum

## TOKENS
- light: none (dark-only canonical `:root`; omit light palette, `prefers-color-scheme` light variant, theme toggle, `localStorage` persistence)
- dark: `--bg-primary:#020814`; `--bg-secondary:rgba(255,255,255,0.05)`; `--primary:#00F0FF`; `--secondary:#FFFFFF10`; `--text-primary:#FFFFFF`; `--text-secondary:rgba(255,255,255,0.72)`; `--text-success:#00FFA3`; `--text-error:#FF4D6D`; `--border-default:rgba(255,255,255,0.1)`; `--border-error:rgba(255,77,109,0.5)`; `--border-success:rgba(0,255,163,0.5)`; `--glass-bg:rgba(255,255,255,0.05)`; `--glass-bg-hover:rgba(255,255,255,0.10)`; `--glass-border:rgba(255,255,255,0.1)`; `--glow:#00F0FF80`; `--glow-strong:#00F0FF`; `--shadow-color:#000000`; placeholder `>=rgba(255,255,255,0.55)`; near-white surfaces `#fefefe` (never `#ffffff`); contrast pairing: `#00F0FF` fills use `#020814` text
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:24px`; `--radius-pill:999px`; `--blur-glass:10px`; `--blur-glass-strong:20px`; `--shadow-sm`; `--shadow-md:0 8px 32px rgba(0,0,0,0.4)`; `--glow-sm:0 0 12px rgba(0,240,255,0.25)`; `--glow-md:0 0 24px rgba(0,240,255,0.45)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.22,1,0.36,1)`; `.reveal`->`.is-visible` only after JS marks `<html>`; `prefers-reduced-motion` disables transforms, parallax, pulses (opacity fades allowed)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Exo 2',sans-serif` (Google Fonts weights 300-800)
- scale: H1 `clamp(2.5rem,6vw,4.5rem)` weight 700/800 with gradient-clipped neon accent span; body 400/500
- icons: Google Material Symbols (Rounded) via Google Fonts; glyphs: `monitoring,insights,shield_lock,hub,rocket_launch,star,check,close,expand_more,menu,arrow_forward,mail,progress_activity,error,check_circle`

## COMPONENT OVERRIDES
- btn: `--radius-pill`, Exo 2 600; `.btn--primary` fill `--primary` (`#00F0FF`), text `#020814`, `--glow-md`; `.btn--glass` glass recipe, white text; `.btn--ghost` transparent, `--primary` text; `.btn--danger` neon-red border/glow
- card: `.glass-card` exact recipe (`rgba(255,255,255,0.05)`, `backdrop-filter:blur(10px)`, `1px solid rgba(255,255,255,0.1)`, `border-radius:16px`, `--shadow-md`); hover `--glow` border + glow shadow; `@supports not (backdrop-filter:blur(10px))` opaque fill fallback
- other: `.input-group` glass fill/border (`--glass-bg`, `--glass-border`), white text, `--text-success`/`--text-error` feedback; Demo `.modal` backdrop `rgba(2,8,20,0.7)` + `blur(8px)`, `--blur-glass-strong` + `--glow` panel revealing pure-CSS animated mini-dashboard bars after ~800ms load; `.accordion` glass items (`grid-template-rows:0fr->1fr`, `expand_more` 180deg); `.toast` glass at `--z-toast`

## SECTIONS
- header: sticky glass navbar (wordmark + Material Symbol, anchors: Features/How It Works/Testimonials/Pricing/FAQ, "Get Started" `.btn` -> Pricing); stronger blur/border on scroll; mobile `menu` -> glass dropdown (`--z-dropdown`)
- hero: full-viewport; status badge chip, `h1` w/ gradient neon span, subheadline, dual CTAs (`.btn--primary` "Get Started" -> Pricing; `.btn--glass` "Watch Demo" -> Demo Modal), optional 3 glass stat chips ("99.99% uptime", "2M+ events/sec", "150+ integrations"); pure-CSS isometric 3D dashboard mock (`perspective`, `rotateX/rotateY`, `preserve-3d`) of layered glass panels, floating metric chips, animated glowing circuit traces, ambient glow orbs, faint grid backdrop
- features: 3 `.glass-card`s in flex-wrap row (column <768px); Material Symbol in glowing glass tile + title + 2-3 sentences: Real-Time Analytics (`monitoring`), Predictive Intelligence (`insights`), Zero-Trust Security (`shield_lock`)
- how_it_works: 3 numbered `01/02/03` glass panels joined by CSS pseudo-element glowing circuit-trace connectors (horizontal >=1024px, vertical mobile): Connect (`hub`) -> Analyze (`monitoring`) -> Deploy (`rocket_launch`)
- testimonials: 3 glass quote cards: 5 filled `star` icons, quote, CSS monogram avatar (initials in glowing glass circle), name, role/company
- pricing: Monthly/Annual segmented toggle (`aria-pressed`, "Save 20%", `aria-live` updates); 3 glass tiers (Starter $0, Pro $29/mo, Enterprise Custom); middle Pro card highlighted with `--glow` border + "Most Popular" badge; `check` feature lists + per-tier CTA
- faq: 5-6 `.accordion` glass items covering pricing, security, integrations, data privacy, onboarding, cancellation
- cta: full-width glass panel with internal luminescence (inset accent `box-shadow`, radial gradient, gradient border), headline, supporting line, inline email `.input-group` + glowing submit `.btn`
- footer: brand block + tagline, 4 anchor-linked columns (Product/Company/Resources/Legal), Material Symbol icon links, copyright + legal bottom bar

## DO / DONT
- do: Flexbox layouts only (`align-items:center` default, `flex:1 1 320px` card rows, no CSS Grid); pure-CSS 3D, circuit traces, and glow orbs; `@supports not (backdrop-filter:blur(10px))` fallback; `#020814` text on `#00F0FF` fills; animate `transform`/`opacity` only; deliberate non-nested `backdrop-filter`
- dont: Light-mode palette, theme toggle, or `localStorage` persistence; white text on `#00F0FF`; `#ffffff` near-white fills; inline SVG, `<img>` files, local icons, emoji-as-icons, CSS Grid, lorem ipsum
