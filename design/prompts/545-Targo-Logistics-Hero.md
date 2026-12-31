# THEME: Targo Logistics Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 premium logistics/transport brand; 100% opacity cinematic hero video (no overlay), brand red `#EE3F2C`, geometric 10-12px diagonal corner-cut clip-path buttons, liquid-glass surfaces (`blur(40px) saturate(180%)`), Rubik bold uppercase, compact layout
- brand: "TARGO" / Targo Logistics; English logistics copy (freight, fleet, warehousing, dispatch, shipment tracking, free consultation); no lorem ipsum

## TOKENS
- light: none; dark-only sole theme (light mode Not Recommended; omit toggle and light tokens, ensure `prefers-color-scheme` never introduces light mode); if near-white ever needed use `#fefefe`, never `#ffffff`
- dark: `--primary: #EE3F2C`; `--bg-primary: #000000`; `--bg-secondary: #1A1A1A`; `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.72)`; WCAG-AA `--text-success`, `--text-error`, `--border-default` (`rgba(255,255,255,0.10)` on cards), `--border-error`, `--border-success`; `--glass-bg: rgba(255,255,255,0.05)`; `--glass-border: rgba(255,255,255,0.12)`; `--glass-shine: rgba(255,255,255,0.1)`; `--glass-inner-shadow: rgba(0,0,0,0.2)`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--clip-size: 12px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` pauses/removes video autoplay and disables shimmer/decorative animations

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Rubik (400, 500, 700) bound to `--font-base`
- scale: hero headline `clamp(42px, 5vw + 1.5rem, 64px)` (42px mobile / 64px desktop), Rubik 700, uppercase, `letter-spacing: -0.04em`; buttons Rubik 700, uppercase, `letter-spacing: 0.02em`
- icons: Google Material Symbols (truck, warehouse, radar/tracking, support headset, `check_circle`, `cancel`, `star`, `arrow_forward`, `expand_more`, `menu`, `progress_activity`, `call`, `mail`)

## COMPONENT OVERRIDES
- btn: diagonal top-right/bottom-left cut `clip-path: polygon(0 0, calc(100% - var(--clip-size)) 0, 100% var(--clip-size), 100% 100%, var(--clip-size) 100%, 0 calc(100% - var(--clip-size)))`; `.btn--primary` (`--primary` fill, white text), `.btn--glass` (glass tokens, `--glass-border`, white text), `.btn--danger` (darker red fill or red outline); hover `brightness(1.1)` + `--shadow-md`; focus-visible MUST use inset ring `box-shadow: inset 0 0 0 2px var(--text-primary)` (optional two-tone `--bg-primary` inner gap) because `clip-path` clips `outline`; loading uses spinning `progress_activity` in reserved slot
- card: `.card` (`--bg-secondary`, `1px solid rgba(255,255,255,0.10)`, `--radius-md`, `--shadow-sm`), focus-within shifts border to `--primary`; `.skeleton` diagonal white-alpha shimmer; `.card--empty` defined; liquid-glass hero card uses `backdrop-filter: blur(40px) saturate(180%)` + `-webkit-`, `--glass-bg`, `--glass-border`, `::before` diagonal shine `linear-gradient(135deg, var(--glass-shine), transparent 60%)`, inset `--glass-inner-shadow`
- other: Tailwind (`@layer components`/`@apply`) or custom CSS with BEM; `.field__input` on glass (`rgba(0,0,0,0.35)`, `1px solid var(--glass-border)`, white text, `rgba(255,255,255,0.4)` placeholder, `--radius-sm`, focus 2px `--primary` `box-shadow`, valid `--border-success`+`check_circle`, invalid `--border-error`+`cancel`); FAQ uses native `<details>`/`<summary>` with CSS `grid-template-rows: 0fr -> 1fr`, rotating `expand_more`, optional JS single-open

## SECTIONS
- header: slim sticky glass header at `--z-dropdown` ("TARGO" wordmark with red accent, section anchors, CTA button)
- hero: full-viewport `<video autoplay muted loop playsinline preload="metadata" poster="assets/hero-poster.jpg" aria-hidden="true">` (`assets/hero-video.mp4`, `object-fit: cover`, `opacity: 1`, NO overlay/scrim; CSS fallback dark gradient `#000000 -> #1A1A1A` + subtle red radial accent; headline-only text-shadow if needed for AA); headline, subheadline, dual CTAs + floating liquid-glass consultation card with lead form (Full name, work email, optional phone, select: Freight/Warehousing/Fleet/Other, submit "GET MY FREE CONSULTATION", `aria-live` success "Request received - a Targo logistics specialist will contact you within one business day"); mobile stacks headline above card
- features: 3 cards with red clip-path icon badge, Material Symbol, title, description
- how_it_works: 3 numbered steps
- testimonials: 3 glass cards; 5 `star` icons, quote, monogram initials circle on `--primary`, name, role
- pricing: 3 tiers; middle featured with `--primary` border, "MOST POPULAR" badge, elevated scale/shadow; `check` list + `.btn` CTA
- faq: 5-6 `<details>` logistics items (pricing model, coverage area, tracking, cargo insurance, onboarding time)
- cta: full-width conversion band
- footer: 4 secondary link columns (Services, Company, Legal, Contact; white 60% opacity -> `--primary` hover), Material Symbol social icons, legal/copyright line

## DO / DONT
- do: use inset `box-shadow` focus rings on `clip-path` buttons; keep hero video at `opacity: 1` with gradient fallback and headline-only text-shadow if needed
- dont: add light mode or theme toggle; place any full-screen overlay/scrim over hero video; use `#ffffff` for any light surface; omit `-webkit-backdrop-filter` on glass cards
