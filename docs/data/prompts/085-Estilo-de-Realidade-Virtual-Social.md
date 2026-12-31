# THEME: Social Virtual Reality
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Immersive, Futuristic, Social; 2026+ Interconnected Metaverse (Fantasy & Sci-Fi); sci-fi vocabulary (portals, dimensions, explorers, portal keys) with credible English marketing
- brand: NEXA / NEXA Labs; strict English only (translate all Portuguese brief concepts; zero Portuguese in UI, classes, or file names)

## TOKENS
- light: none (dark-only exception: source excludes light mode; do NOT build light tokens, theme toggle, or `localStorage` theme switching)
- dark: all tokens in `:root`; `--primary:#0078F4` (Social Blue: CTAs, links, focus, primary glow); `--secondary:#3A0CA3` (Dark Purple: gradient partner, washes, elevated surfaces); `--accent-cyan:#00FFFF` (portal rims, highlights, active); `--accent-magenta:#FF00FF` (errors, alert accent, `.btn--danger`, secondary glow); `--accent-green:#00FF00` (success, live presence); `--bg-primary:#000000`; `--bg-secondary:#150533` or `rgba(58,12,163,0.35)` (cards/glass); `--text-primary:#FFFFFF`; `--text-secondary:#E0E0E0`; `--text-success:#00FF00`; `--text-error:#FF00FF`; `--border-default:rgba(224,224,224,0.18)`; `--border-error:rgba(255,0,255,0.6)`; `--border-success:rgba(0,255,0,0.6)`; if near-white surface ever needed use `#fefefe` (never `#ffffff` bg); neon accents reserved for large text, icons, glows (body copy uses `--text-primary`/`--text-secondary`)
- shape: `--radius-sm:8px`, `--radius-md:14px`, `--radius-lg:24px`; `--shadow-sm`, `--shadow-md`, `--shadow-glow-primary:0 0 24px rgba(0,120,244,0.45)`, `--shadow-glow-cyan`, `--shadow-glow-magenta`; `--spacing-gap`; `--z-header:900`, `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `@keyframes metaverse-pulse` (`8s infinite alternate` breathing scale/opacity/glow); staggered `translateY` float keyframes; scroll-reveal fade+rise+perspective tilt via `IntersectionObserver` (gate hidden state behind `html.js` class); disabled under `prefers-reduced-motion` (keep opacity fades only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Orbitron` (500, 700; `--font-display`, headings, numerals, wordmark) and `Inter` (400, 500, 600, 700; `--font-base`, body)
- scale: fluid `clamp()` typography, `minmax()`/`auto-fit` card grids
- icons: Google Material Symbols (Rounded); glyphs: `view_in_ar`, `smart_toy`, `hub`, `face`, `travel_explore`, `groups`, `format_quote`, `favorite`, `check_circle`, `star`, `menu`, `close`; zero inline SVGs or external images (all visuals CSS-constructed)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (social-blue gradient + `--shadow-glow-primary`), `.btn--ghost` (glass border), `.btn--danger` (magenta-based, defined even if unused), `.btn--loading`
- card: glassmorphism `background:var(--bg-secondary); backdrop-filter:blur(15px) saturate(1.8)`; hover glow border + subtle 3D tilt (`perspective:1000px`); `.card--skeleton` shimmer + empty state pattern
- other: `.input-group` (magenta error border + `--text-error`); trailer modal (`role="dialog"`, `aria-modal="true"`, opening/open/closing transitions, blurred backdrop, 44x44 `close` button, focus trap, scroll lock); twinkling particle field (CSS-only `aria-hidden` elements or lightweight `<canvas>`)

## SECTIONS
- header: sticky glass nav (`backdrop-filter:blur(15px) saturate(1.8)`), Orbitron wordmark, links (Features, How It Works, Testimonials, Pricing, FAQ), primary CTA "Enter Now", mobile drawer `<768px`, no theme toggle
- hero: full-viewport; `linear-gradient(180deg, #000000, #3A0CA3)` canvas + layered blue/cyan/magenta radial glows; left: pulsing `--accent-green` dot + "2.4M explorers online now", Orbitron H1 ("Step Into a Universe Built for Connection", `text-shadow:0 0 10px rgba(0,120,244,0.5)`), subheadline, primary "Enter the Metaverse" + ghost "Watch the Trailer" (opens modal), trust row (stacked CSS avatar orbs + "Trusted by 2M+ creators and communities" + 5 stars + "4.9/5"); right (`aria-hidden="true"`): dimensional portal (conic-gradient rings, `box-shadow:inset 0 0 20px rgba(0,0,0,0.7)`, slow rotation + `metaverse-pulse`), 3D orbiting CSS avatar orbs (`perspective:1000px; transform-style:preserve-3d`), particle field; floating stat chips ("10k concurrent dimensions", "512 ms cross-reality sync") + bottom scroll cue
- features: 3 glass cards with Material Symbol inside glowing orb + "Learn more" arrow link: (1) Holographic Spaces (`view_in_ar`), (2) Expressive AI Avatars (`smart_toy`), (3) Cross-Reality Presence (`hub`)
- how_it_works: 3 numbered nodes (01/02/03) on gradient connector line, staggered scroll-reveal: (1) Forge Your Avatar (`face`), (2) Enter a Dimension (`travel_explore`), (3) Connect & Co-Create (`groups`)
- testimonials: 3 quote cards (`format_quote`, CSS gradient avatar orb, name/role, 5 stars) + interactive `favorite` reaction button with pop animation, counter, `aria-pressed`, `aria-live`
- pricing: 3 tiers: Explorer (Free) / Creator ($19/mo, featured: gradient border, glow, "Most Popular" badge, slight scale, primary CTA) / Pioneer ($49/mo); `check_circle` feature lists
- faq: 6 accordion items (headset requirements, AI avatar mechanics, safety/moderation, no-code world building, supported devices, cancellation)
- cta: full-width portal band (radial gradient + portal ring + particles); H2 "Ready to Leave Flat Reality Behind?"; email `.input-group` + "Claim My Portal Key" (~1.2s `.btn--loading` -> `--accent-green` check + "Portal key claimed, check your inbox."); microcopy "Join 120,000+ explorers on the waitlist."
- footer: brand + tagline + social Material Symbols; 4 columns: Product (Features, Pricing, FAQ), Company (About, Careers, Blog), Community (Guidelines, Events, Creators), Support (Help Center, Contact, Status); "© 2026 NEXA Labs · Privacy · Terms"

## DO / DONT
- do: keep dark-only palette in `:root`; gate initial scroll-reveal styles behind `html.js`; build portals/avatars/particles in pure CSS (or optional `<canvas>` particles)
- dont: never add light mode tokens, theme toggle, or `localStorage` theme persistence; no Portuguese copy/identifiers; no inline SVGs, external images, or 3D libraries; no body copy in neon cyan/green/magenta
