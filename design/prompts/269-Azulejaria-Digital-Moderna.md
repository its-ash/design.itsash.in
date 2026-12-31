# THEME: Azulejaria Digital Moderna
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Geometric, Modular, Dynamic, Artistic (2026+ Brazilian Art & Technology); collaborative digital art platform inspired by Brazilian modernist azulejo tilework; the page behaves as a wall of digital azulejos that rotate, combine, and assemble into place.
- brand: Suggested name **"Tessela"** (or equally fitting short evocative name); real English copy for a collaborative digital art platform (no lorem ipsum).

## TOKENS
- light: `--primary`: `#0047AB` (Cobalt Blue); `--secondary`: `#FFD700` (Sun Yellow; always pair yellow fills with black text); `--accent-emerald`: `#2ECC40`; `--accent-coral`: `#FF6F61`; `--bg-primary`: `#fefefe` (pure `#FFFFFF` reserved exclusively for azulejo tile faces and elevated surfaces); `--bg-secondary`: `#F0F0F0` (grout/section surface); `--text-primary`: `#000000`; `--text-secondary`: `#6C757D`; `--text-success`: `#1E8E3E` (AA-darkened emerald); `--text-error`: `#D14334` (AA-darkened coral); `--border-default`: `#E0E0E0`; derived `--border-success`/`--border-error`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` (`localStorage` key `tessela-theme`, applied before paint); `--primary`: `#0047AB` fills / `#5B9BFF` text & interactive accents; `--secondary`: `#FFD700`; `--accent-emerald`: `#2ECC40`; `--accent-coral`: `#FF6F61`; `--bg-primary`: `#0A1224` (deep cobalt-black); `--bg-secondary`: `#14213A`; `--text-primary`: `#F0F0F0`; `--text-secondary`: `#9FB0C7`; `--text-success`: `#2ECC40`; `--text-error`: `#FF8A7E`; `--border-default`: `#2A3A57`; invert tile dialogue to deep cobalt tile faces with light geometric patterns.
- shape: `--radius-sm`: `4px`, `--radius-md`: `8px`, `--radius-lg`: `16px`; `--shadow-sm`: `0 1px 3px rgba(0,0,0,0.08)`, `--shadow-md`: `0 8px 24px rgba(0,0,0,0.12)`; `--spacing-gap`: `1.5rem`, `--spacing-section`: `clamp(4rem, 8vw, 7rem)`; `--z-header`: `900`, `--z-dropdown`: `1000`, `--z-modal`: `2000`, `--z-toast`: `3000`.
- motion: `--transition-fast`: `all 0.15s ease-in-out`, `--transition-normal`: `all 0.3s ease-in-out`, `--ease-standard`: `ease-in-out`; `.pattern-rotate-hover` rotates 90deg or 8deg + inverts/shifts pattern over `0.3s ease-in-out`; selected decorative tiles spin 20-40s linear infinite; `IntersectionObserver` (~20% visibility) adds `.is-assembled` behind `html.js` gate from `opacity: 0; translateY(24px); rotate(-6deg)` with CSS `nth-child` stagger delays; disabled under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: `'Inter', sans-serif` (weights 400, 500, 600, 700, 800 via Google Fonts `preconnect` + `<link>`).
- scale: Fluid `clamp()` sizing, ~1200px `max-width` containers.
- icons: Google Material Symbols Rounded (`font-variation-settings: 'FILL' 1` for filled feature icons); pure-CSS azulejo patterns via repeating/conic gradients, transforms, pseudo-elements.

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-sm` 4px, weight 600); `.btn--primary` (cobalt + white), `.btn--secondary` (white tile + cobalt border/text), `.btn--ghost`, `.btn--danger` (coral); `.is-loading` spins Material Symbol `progress`; `.is-success`/`.is-error`.
- card: `.card` / `.geometric-module` (`1px solid var(--border-default)`, `--radius-sm`, `--shadow-sm`, `align-items: stretch` for equal-height tiles); hover `translateY(-2px)` + `--shadow-md` + `.pattern-rotate-hover`; `.card--skeleton` shimmer; `.empty-state` Material Symbol in geometric tile.
- other: Preserve canonical verbatim classes `.azulejo-grid` (CSS Grid permitted only here and equal-height card rows; Flexbox everywhere else), `.geometric-module`, `.pattern-rotate-hover` alongside BEM; CSS in commented `@layer` (tokens -> base -> layout -> components -> utilities); `.input-group` (Material Symbol state icons in CSS pseudo-elements); `.modal` / `.modal__overlay` / `.modal__dialog` (`rgba(10,18,36,0.6)` backdrop, focus trap).

## SECTIONS
- header: Sticky (`--z-header`); CSS geometric tile mark (rotates on hover) + wordmark; anchors (Features, How It Works, Pricing, FAQ); theme toggle (`dark_mode`/`light_mode`); "Start Creating" CTA; `menu` hamburger dropdown (`--z-dropdown`).
- hero: Two-column (stacks on mobile); Left: eyebrow, `h1` ("Paint the future, one tile at a time."), subheadline, `.btn--primary` "Start Creating Free" + `.btn--ghost` "Explore the Gallery", social proof ("12,000+ artists building together"); Right/backdrop: `aria-hidden` `.azulejo-grid` wall of 12-24 `.geometric-module` tiles in cobalt/white/emerald/coral CSS patterns, slow rotation + `.pattern-rotate-hover`, staggered load assembly.
- features: 3 equal-height `.card` tiles: Collaborative Canvas (`group`), Modular Pattern Library (`auto_awesome_mosaic`), Live Exhibitions (`view_in_ar`), icons in geometric tile badges, `.pattern-rotate-hover`.
- how_it_works: 3 numbered geometric tiles + dashed/pattern connector: 1. Assemble your modules (`extension`), 2. Create together in real time (`sync`), 3. Publish to the gallery (`publish`); sequential scroll assembly.
- testimonials: 3 quote cards with CSS geometric initials tile, artist name/role (e.g. "Digital Artist, São Paulo"), decorative Sun Yellow `star` icons (`aria-hidden`), hover pattern shift.
- pricing: 3 tiers: Aprendiz (Free $0: 3 tile walls, community patterns, basic exports), Artista (featured middle $12/mo: "Most Popular" badge, cobalt ring, unlimited walls, real-time co-op, HD/AR exports, priority support, `.btn--primary`), Ateliê ($39/mo: team workspaces, brand kits, API access, dedicated manager); emerald `check_circle` icons; optional monthly/annual `role="switch"` toggle.
- faq: 5-6 real questions accordion + "Still have questions?" + "Talk to the Team" button opening the contact modal (name, email, message, validation, loading, in-modal success).
- cta: Full-bleed cobalt band (stays cobalt in dark mode with adjusted pattern opacity) + subtle CSS azulejo pattern overlay; white headline ("Your wall is waiting."); `.input-group` email capture + `.btn--primary` "Claim Your Wall" + loading -> toast + consent microcopy.
- footer: 4-col footer: brand block (tile logo, mission, labeled tile social links: Instagram, Behance, YouTube), Platform (Features, Pricing, Gallery, Updates), Resources (Help Center, Pattern Library, Community Guidelines, Blog), Company/Legal (About, Contact, Privacy Policy, Terms of Service); "© 2026 [Brand]. All rights reserved." + "Made with azulejos in São Paulo".
- extra: Toast system (`--z-toast`, bottom-right / bottom-center mobile, `role="status"`, auto-dismiss ~5s, close button); thin azulejo repeating-gradient section dividers.

## DO / DONT
- do: Preserve `.azulejo-grid`, `.geometric-module`, `.pattern-rotate-hover` verbatim with BEM; gate entrance animations behind `html.js`; use CSS `nth-child` for stagger delays; apply dark theme before paint.
- dont: Never use JS inline styles for stagger/state; never use pure `#FFFFFF` as `--bg-primary` (`#fefefe` only); never use CSS Grid outside `.azulejo-grid` and equal-height card rows; no inline SVGs or local image/icon files.
