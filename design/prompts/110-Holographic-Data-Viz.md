# THEME: HoloGrid Holographic Data-Viz
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: futuristic holographic analytics HUD; deep navy/cyan glassmorphism; CSS-built 3D isometric panels; sophisticated, analytical, visionary
- brand: fictional product "HoloGrid" (real-time holographic analytics rendering live datasets as interactive 3D visualizations); English copy; no lorem ipsum; `href="#"` allowed only for unspecified footer links

## TOKENS
- light: NONE; dark-only by design (`color-scheme:dark` unconditionally at `:root`; no `@media (prefers-color-scheme)` wrapper, no light palette, no theme toggle, no localStorage)
- dark: `--primary:#00E5FF` (accent cyan); `--secondary:#40C4FF` (holo blue); `--bg-primary:#020712`; `--bg-secondary:#010408` (deep navy); `--bg-glass:rgba(2,7,18,0.9)`; `--glass-surface:rgba(255,255,255,0.125)` (`#FFFFFF20`); `--text-primary:#E1F5FE`; `--text-secondary:#9FB8C8`; `--text-on-primary:#010408` (mandatory on `--primary`); `--text-success:#00E676`; `--text-error:#FF6B6B`; `--border-default:rgba(0,229,255,0.3)`; `--border-error:rgba(255,107,107,0.6)`; `--border-success:rgba(0,230,118,0.6)`; pure `#ffffff` forbidden except `--glass-surface`; WCAG AA vs `#020712`/`#010408`
- shape: `--radius-sm:4px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.4)`; `--shadow-md:0 12px 40px rgba(0,0,0,0.55)`; `--glow-sm:0 0 12px rgba(0,229,255,0.25)`; `--glow-md:0 0 32px rgba(0,229,255,0.35)`; `--spacing-gap:1.5rem`; `--z-header:900`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200` (define all 4 z-tokens); breakpoints 768px & 1024px; `scroll-margin-top` on anchored sections
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.22,1,0.36,1)`; CSS cascade `@layer tokens,base,layout,components,effects,utilities;`; `prefers-reduced-motion:reduce` disables float/particle/scanline/shimmer/reveal animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Rajdhani',sans-serif` (weights 400/500/600/700); `--font-mono:'Share Tech Mono',monospace` (HUD eyebrows, stats, prices, badges, data labels)
- scale: fluid type/spacing; `.btn` Rajdhani 600 uppercase letter-spaced; mono for HUD/stats/prices/badges/labels
- icons: Google Material Symbols Outlined (`material-symbols-outlined`); glyphs: `progress`, `check_circle`, `error`, `expand_more`, `view_in_ar`, `psychology`, `security`, `database`, `hub`, `insights`, `format_quote`, `star`, `arrow_upward`; no inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` (`--primary` bg, `--text-on-primary` text); `.btn--ghost` (transparent, `1px solid --border-default`, `--primary` text); hover brightness + `--glow-sm`; focus `outline:2px solid --primary; outline-offset:3px`; loading CSS ring (`currentColor`) or `progress` icon; `.btn--success`/`.btn--error` auto-revert ~2.5s
- card: `--bg-glass`, `backdrop-filter:blur(5px)` (`@supports` fallback to solid `--bg-secondary`), `1px solid --border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + border toward `--primary` + `--glow-md`; `.card--featured` accent border + `--glow-md` + top-edge mono "Most Popular" badge; `.card--hud` corner brackets via pseudo-elements
- other: `.input-group` focus `box-shadow:0 0 0 3px rgba(0,229,255,0.2)`, `.is-valid`/`check_circle`, `.is-invalid`/`error` + message; `.faq__item` first open by default, multi-open, `expand_more` 180deg rotate, `grid-template-rows:0fr->1fr`; `.toast` bottom-center (bottom-right >=768px) glass at `--z-toast`, 4s auto-dismiss; CSS Holo Effects (`.particles` ~24 `.particle` dots via `:nth-child()` only, hexagon `clip-path:polygon(25% 0,75% 0,100% 50%,75% 100%,25% 100%,0 50%)`, isometric `perspective` + `rotateX/Y` + `translateZ` float `+-10px` 6-8s staggered, `repeating-linear-gradient` scanlines, radial glows, wireframe `psychology`/`hub` outline/glow or CSS node network; decorative layers `aria-hidden="true"` + `pointer-events:none`)

## SECTIONS
- header: fixed glass blur (`--z-header`), `1px` bottom `--border-default`, hexagon logo + "HOLOGRID" wordmark, anchor links (Features, How It Works, Pricing, FAQ), compact `.btn--primary`, optional subtle scroll shrink
- hero: full-viewport glass; mono eyebrow `/// REAL-TIME HOLOGRAPHIC ANALYTICS`, H1, subline, primary "Launch Free Console" (click -> `.btn--loading` 1.5s -> `.btn--success` + toast) + ghost "See How It Works" (`#how-it-works`); 3 mono stats ("12B+ data points/day", "99.99% uptime", "40ms render latency") w/ IntersectionObserver count-up; behind-content CSS isometric panels w/ gradient bars/sparklines, orbiting rings, particle stream, wireframe neural core
- features: `.section-head` (mono eyebrow, H2, support line); 3 `.card`s (1->3 cols) w/ glowing hexagon icon (`view_in_ar`, `psychology`, `security`), title, desc, hover-animated mini CSS sparkline
- how_it_works: 3 steps w/ mono hexagon badges (`01`/`02`/`03`), icons (`database`, `hub`, `insights`), copy (Connect sources -> Render live 3D model -> Explore & share insights), luminous CSS line (horizontal >=1024px, vertical mobile)
- testimonials: 3 `.card`s w/ `format_quote`, quote, 5 `star` icons (`aria-label="Rated 5 out of 5"`), hexagon initials avatar, name, role, fictional company; render `.card--skeleton` shimmer ~800ms on load then fade in (instant under reduced motion)
- pricing: 3 `.card`s: Scout (Free, ghost), Operator ($49/mo, `.card--featured` "Most Popular", primary), Commander (Custom, ghost); mono price, billing note, 5-6 `check_circle` features; CTA loading 1.2s -> success + toast
- faq: 6 real Q&As (security, integrations, latency, pricing, on-prem, support), 2-3 sentences each, first open
- cta: `.card--hud` glass panel w/ radial accent glow, headline, subline, email `.input-group` + primary submit (validate -> invalid error; valid -> loading 1.5s -> success + toast + reset), secondary "Talk to sales" ghost link
- footer: 4 cols: Product (Features, Pricing, FAQ anchors), Resources (Documentation, API Reference, Changelog `#`), Company (About, Careers, Contact `#`), Legal (Privacy, Terms `#`); hover glow-underline; bottom bar © 2025 HoloGrid, tagline, `arrow_upward` back-to-top

## DO / DONT
- do: pair `--primary` exclusively with `--text-on-primary`; use `@layer` + BEM; `:nth-child()` for stagger/particle positions; CSS-only holographic art; progressive-enhancement vanilla JS (`script.js` only)
- dont: no `#ffffff` except `--glass-surface`; no light palette/theme toggle; no inline CSS/JS/SVGs or emoji icons; no JS height math for FAQ; no external JS libraries
