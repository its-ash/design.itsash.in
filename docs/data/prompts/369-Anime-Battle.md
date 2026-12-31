# THEME: Anime Battle
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dynamic, intense, action-packed, manga/shonen-inspired (1990s-present); speed lines, energy bursts, diagonal drama, screen shake, thick manga panel borders.
- brand: Shonen/anime-battle product (tournaments, power-ups, arenas, fighters); English copy only; Tailwind CSS utilities + `@layer` custom effects in `style.css` mapped to `:root` tokens; reusable `.btn`, `.card`, `.input-group`, `.section`, `.container`; BEM naming.

## TOKENS
- light: NONE (explicit dark-only exception: omit light-mode overrides, `prefers-color-scheme` logic, theme toggle, and theme `localStorage` persistence).
- dark: Default and sole theme in `:root`: `--primary:#DC143C` (Crimson Red); `--secondary:#0066FF` (Electric Blue); `--bg-primary:#0A0A0A` (Deep Black); `--bg-secondary:#15151C`; `--text-primary:#FFFFFF` (Lightning White); `--text-secondary:#B9B9C9`; `--text-success:#FFD700` (Energy Gold); `--text-error:#FF4757`; `--border-default:rgba(255,255,255,0.18)`; `--border-error:#FF4757`; `--border-success:#FFD700`; accents `--accent-gold:#FFD700`, `--accent-purple:#9B30FF` (Plasma Purple), `--accent-orange:#FF6600` (Impact Orange).
- shape: Sharp manga panels: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px`; `--border-panel:4px` (3-4px solid borders, optional double-panel via border + offset outline); `--shadow-sm:0 2px 8px rgba(0,0,0,0.5)`; `--shadow-md:0 8px 24px rgba(0,0,0,0.6)`; `--glow-primary:0 0 30px rgba(220,20,60,0.55)`; `--glow-secondary:0 0 30px rgba(0,102,255,0.55)`; `--glow-gold:0 0 30px rgba(255,215,0,0.5)`; `--glow-purple:0 0 30px rgba(155,48,255,0.55)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`.
- motion: `--transition-fast:0.15s`; `--transition-normal:0.3s`; `--ease-standard:cubic-bezier(0.22, 1, 0.36, 1)`; `@keyframes shake` (0.3s small translate/rotate jitter on interactive card/CTA hover); optional primary CTA energy-pulse; reduced-motion disables shake, pulse, speed-line drift, and scroll-reveal movement while keeping color/opacity transitions.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Bangers` (`--font-display`, cursive) for impact headlines, prices, step numbers; `Chakra Petch` (`--font-base`, sans-serif) for body and UI.
- scale: Fluid `clamp()` sizing; Bangers uppercase, letter-spaced, -2deg to -4deg tilt on key headlines, `text-shadow:0 0 20px` accent glow; Chakra Petch bold uppercase letter-spaced buttons; body copy uses `--text-primary`/`--text-secondary` (accents restricted to large/bold display, borders, glows, white-text buttons).
- icons: Google Material Symbols Rounded (`bolt`, `flash_on`, `sports_martial_arts`, `star`, `format_quote`, `check`, `expand_more`, `menu`, `close`).

## COMPONENT OVERRIDES
- btn: 3px solid manga border, sharp radius, Chakra Petch bold uppercase; `.btn--primary` (crimson bg, white text, `--glow-primary`, optional `skewX(-4deg)` with counter-skewed inner span `skewX(4deg)`, hover energy-pulse), `.btn--secondary` (electric blue bg, white text, `--glow-secondary`), `.btn--ghost` (transparent, white border), `.btn--danger` distinct; focus `outline:3px solid var(--accent-gold); outline-offset:3px`; active `scale(0.97)`; disabled `opacity:0.5; filter:grayscale(1)`.
- card: `--bg-secondary`, `var(--border-panel)` solid manga border, sharp radius, `--shadow-sm`; hover `translateY(-2px)` + `0 0 30px` accent glow + 0.3s `@keyframes shake`; focus-within shifts border to accent + glow.
- other: `.input-group` focus gold outline ring + glow, valid `--border-success` + check, invalid `--border-error` + `--text-error`; optional "Watch Trailer" modal (`--z-modal`, scale + fade + brief energy flash); CSS-only effects: masked `repeating-conic-gradient`/`repeating-radial-gradient` speed lines on `::before`/`::after`, `skewY(-3deg)`/`clip-path:polygon()` diagonal panels with `skewY(3deg)` content, action-pose dividers with glowing Material Symbol badge (`bolt`/`flash_on`/`sports_martial_arts`), radial spotlight vignettes, optional radial-gradient halftone dots.

## SECTIONS
- header: Sticky nav, slightly tilted `Bangers` text logo, section anchor links, primary CTA ("Enter the Arena"), 3px bottom manga border; mobile Material Symbol menu button toggles flex-column dropdown.
- hero: Full-viewport; centered radiating speed lines + energy-burst glow behind headline; eyebrow tag; huge tilted `Bangers` headline with glow; subtext; `.btn--primary` ("Start the Battle") + `.btn--ghost`/`.btn--secondary` ("Watch Trailer"); stats row ("12M+ Fighters", "4.9/5 Rating" + `star`, "120+ Arenas").
- features: Tilted section header; 3 `.card`s in wrapping flex row; glowing accent icon badge alternating crimson, electric blue, plasma purple; `Bangers` title, description, "Learn more" link (real-time combat, character progression, global tournaments).
- how_it_works: Diagonal section (`skewY(-3deg)` or `clip-path` edges, counter-skewed inner content); 3 steps; oversized glowing Energy Gold `Bangers` step numbers, titles, descriptions; speed-line/energy connectors between steps.
- testimonials: 3 manga-bordered quote cards; `format_quote` icon, gold `star` ratings, fighter name + role, CSS-gradient circular initials avatar.
- pricing: 3 `.card` tiers with large `Bangers` price, `check` feature list, CTA; middle tier featured with plasma purple glow (`--glow-purple`), gold border, slight desktop scale, angled `clip-path` "MOST POWERFUL" ribbon.
- faq: 5-6 items (`<details>`/`<summary>` or `aria-expanded` button) with animated open/close and rotating `expand_more` icon.
- cta: Energy-burst radial background; huge tilted `Bangers` headline with glow; subtext; email `.input-group` + `.btn--primary` submit (loading -> `--text-success` + `aria-live`).
- footer: Manga top border; brand + tagline; link groups (Product, Company, Support); Material Symbol social icons; copyright.

## DO / DONT
- do: Keep dark-only palette directly in `:root`; counter-skew inner text inside `skewX`/`skewY` containers; degrade diagonal skew gracefully on mobile (smaller angles or `clip-path`); disable shake, pulse, and drift under `prefers-reduced-motion`.
- dont: Add light mode, `prefers-color-scheme` overrides, theme toggle, or theme `localStorage`; use crimson/blue/purple/orange for dark-ground body copy; use external images or inline SVGs.
