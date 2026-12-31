# THEME: Steampunk Nebula Explorer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro-Future; adventurous, industrial, imaginative; steampunk, space, nebula, gear, brass, copper, cosmic, vintage sci-fi; foundational style `background-color:#0d1b33; color:#b5a642; font-family:'Rye', cursive; border:2px solid #cd7f32; box-shadow:0 0 15px #5d3a9b`
- brand: English vintage sci-fi explorer voice; zero lorem ipsum (`href="#"` allowed only for unspecified footer/social links)

## TOKENS
- light: none; dark-only build ("Light: No / Dark: Full"); omit `.light` class, theme toggle, and `localStorage` persistence
- dark: all tokens in `:root`: `--primary:#cd7f32` (bronze accent); `--secondary:#b5a642` (brass); `--copper:#b87333` (copper piping); `--nebula:#5d3a9b` (nebula purple); `--bg-primary:#0d1b33` (cosmic void); `--bg-secondary:#142445` (raised deck panel); `--bg-parchment:#e9dcb5` (weathered parchment); `--text-primary:#ffffff` (Star White, dark surfaces only); `--text-secondary:#b5a642` (brass, dark surfaces only); `--text-ink:#2b1d0e` (parchment/brass surfaces ONLY, never on dark void); `--text-success:#8fae8b` (verdigris patina); `--text-error:#e07856` (ember red); `--border-default:#cd7f32`; `--border-success:#8fae8b`; `--border-error:#e07856`
- shape: sharp riveted frames: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px`; `--shadow-sm:0 2px 6px rgba(0, 0, 0, 0.45)`; `--shadow-md:0 6px 18px rgba(0, 0, 0, 0.55)`; `--glow-nebula:0 0 15px #5d3a9b` (featured elements only); `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; staggered alternating gear rotations, star twinkle opacity keyframes, nebula-fog shimmer; all paused/disabled under `prefers-reduced-motion:reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Rye', cursive` (wordmark, headlines, buttons, tier names, fallback stack); `--font-base:'Crimson Text'` or `'Alegreya'` (Google serif for body copy)
- scale: fluid `clamp()` scale; single `h1`; `scroll-margin-top` on anchor target sections
- icons: Google Material Symbols (`settings` for interlocking gears, `rocket_launch`, `telescope`, `explore`, `public`, `star`, `check`, `close`, `help`, `mail`); decorative glyphs `aria-hidden="true"`; no raw inline SVGs or images

## COMPONENT OVERRIDES
- btn: `.btn--primary` brushed brass/bronze plate (layered linear-gradients over `--primary`/`--secondary`), `2px solid var(--border-default)`, corner rivet dots via pseudo-element radial-gradients, `--text-ink` label; `.btn--secondary` bronze outline + brass label on void; `.btn--danger` ember red; hover brightness + intensified `--glow-nebula`; focus `box-shadow:0 0 0 3px var(--nebula)`; active `scale(0.97)` + inset shadow; loading renders spinning `settings` icon or CSS spinner
- card: `.card--parchment` (`--bg-parchment`, `--text-ink`, torn edges via `clip-path` polygon or irregular border-radius, weathered grain `repeating-linear-gradient`, faint stain/vignette `radial-gradient`, optional stitched dashed bronze outline); `.card--void` (`--bg-secondary`, 2px bronze border, brass/white text, `--glow-nebula`); `.skeleton` nebula-fog shimmer sweep
- other: brass-framed `.input-group` (`--bg-secondary` well, 2px bronze border, brass text/caret) or parchment field with `--text-ink`; brushed bronze texture (`--primary` -> `--secondary` -> `--primary` + fine `repeating-linear-gradient`) on buttons, header, badges, tier frames; modal with cosmic-void backdrop, nebula tint, blur, and `--glow-nebula`

## SECTIONS
- header: slim sticky brushed-bronze bar with 2px bronze border/corner rivets; Rye wordmark + `settings` gear icon; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); compact `.btn--primary` CTA; wraps/collapses cleanly on mobile
- hero: near-full-viewport cosmic void (multi-layered `--nebula` radial-gradients + faint copper tint + radial-gradient twinkling star field, `aria-hidden`, `pointer-events:none`); slowly interlocking `settings` gears (`--secondary`, `--copper`, `--primary`, staggered alternating rotation, `overflow:hidden`); Rye `h1`, `--font-base` copy, `telescope` or `rocket_launch` in gear badge; `.btn--primary` ("Board the Expedition" -> opens signup modal) + `.btn--secondary` ("Study the Star Charts" -> Features)
- features: 3 `.card` items (parchment and/or void); Material icon inside overlapping brass gear badge; Rye title; real copy (charting nebula, brass-driven propulsion, expedition logistics)
- how_it_works: 3 numbered steps with brass gauge/gear badges (1-3); joined by pure-CSS copper piping (copper linear-gradient segments, flange joints, rivet dots via pseudo-elements; horizontal desktop, vertical mobile)
- testimonials: 3 "explorer's log" `.card--parchment` cards; brass `star` rating with `aria-label` ("Rated 5 out of 5"); `--text-ink` quote; invented name/rank (e.g. "Captain E. Blackwood, Airship Aurora")
- pricing: 3 tiers: "Stoker" (entry), "Navigator" (featured: larger padding, `--glow-nebula`, "Most Popular" brass badge, `.btn--primary`), "Captain" (premium); others use `.btn--secondary`; Rye names, real price + billing period, `check` icon feature list
- faq: 4-6 on-theme questions; `.faq-item` cards with `<button aria-expanded>` and rotating chevron/gear indicator
- cta: centered band with intensified nebula glow + gear ornament; Rye headline; `.btn--primary` opening signup modal with `.input-group` email form (loading -> success "Your berth is reserved" / inline error via `aria-live`)
- footer: brand block + tagline; grouped columns (Expedition: Features/Pricing/FAQ; Company: About/Careers/Contact; Support: Help/Terms/Privacy); Material social icon links with `aria-label`; copyright on cosmic void

## DO / DONT
- do: achieve cosmic void, star field, interlocking gears, copper piping, torn parchment, rivets, and brushed metal strictly via CSS gradients, pseudo-elements, and Material Symbols; pair `#2b1d0e` strictly with parchment/brass
- dont: build any light-mode variant, `.light` class, theme toggle, or `localStorage` theme persistence; place `#2b1d0e` on `#0d1b33`/`#142445` dark surfaces; use inline SVGs or raster images
