# THEME: Mystical Western
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Indie Western fusion (retro & pop mood) blending cowboy desert aesthetics with cosmic, spiritual, celestial symbolism (moonlight, stars, tarot, boho-western); English mystical-western voice (e.g., "Where the Desert Meets the Stars", "Saddle Up Under the Moon")
- brand: original cohesive mystical-western brand (no real trademarks)

## TOKENS
- light: "Desert Daylight" (`#F5EBD8`-family parchment tans, `#fefefe` only if near-white needed, never `#ffffff`); paired with Warm Black / Midnight Blue text; daylight hero horizon gradient; core brand palette in `:root`: `--primary:#C2A878` (Desert Tan), `--secondary:#191970` (Midnight Blue), `--accent:#E97451` (Burnt Sienna), `--gold:#FFD700` (Starlight Gold), `--cactus:#5F7A4A` (Cactus Green), `--silver:#C4C4D4` (Moonstone Silver), `--purple:#7B6B8A` (Dusty Purple), `--warm-black:#1A1A2E`
- dark: canonical mood "Midnight Desert" via `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted, fallback `prefers-color-scheme`); Warm Black (`#1A1A2E`) / Midnight Blue (`#191970`) backgrounds with Desert Tan / Starlight Gold / Moonstone Silver text; hero gradient `linear-gradient(to bottom, #1A1A2E, #191970, #C2A878)`
- shape: sharp tarot corners: `--radius-sm:2px` (signature), `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm`, `--shadow-md`, `--glow-gold:0 0 30px rgba(255,215,0,0.15)`, `--glow-text:0 0 10px rgba(255,215,0,0.3)`; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; starfield drift/twinkle keyframes; subtle scroll parallax on celestial elements (CSS scroll-driven or minimal rAF); all animations disabled/paused under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Rye` (`--font-display`, western slab display for hero/section/card/step/tier titles & wordmark) and `Cinzel` (`--font-base`, mystical serif for body, quotes, FAQ answers)
- scale: fluid sizing, zero horizontal overflow
- icons: Google Material Symbols; glyphs: `dark_mode`, `light_mode`, `star`, `auto_awesome`, `nights_stay`, `brightness_3`, `check_circle`, `expand_more`; inline SVG strictly forbidden even for celestial ornaments (use Material Symbols + pure-CSS shapes/crescents/borders)

## COMPONENT OVERRIDES
- btn: tarot signature `border:2px solid var(--gold); border-radius:var(--radius-sm)`; primary fill Desert Tan `#C2A878` with Midnight Blue `#191970` text; secondary/ghost transparent with gold border & gold text; hover intensifies `var(--glow-gold)` + brightness; `.btn--danger` Burnt Sienna (`#E97451`) based, distinct in both modes
- card: `.card--tarot` framing (`background:var(--bg-secondary)`, `border:2px solid var(--gold)`, `border-radius:var(--radius-sm)`, `box-shadow:var(--glow-gold)`), optional pseudo-element double border + celestial corner Material Symbol ornaments; hover `translateY(-2px)` + moonlight glow; skeleton + empty state classes
- other: `.input-group` with gold focus outline; optional translucent Midnight Blue modal overlay; FAQ uses accordion (not modal)

## SECTIONS
- header: slim sticky/fixed bar (`--z-dropdown`-level), Rye wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), `.btn` dark-mode toggle (`dark_mode`/`light_mode`, `aria-pressed`, `aria-label:"Toggle dark mode"`)
- hero: full-viewport desert gradient horizon + multi-layer CSS `box-shadow` / radial-gradient starfield + large CSS crescent moon + Material Symbol constellations with subtle parallax; Rye H1 with `--glow-text`, Cinzel subheadline, `.btn--primary` + `.btn--ghost`, bottom scroll cue
- features: 3 `.card--tarot` cards, each with Material Symbol inside gold-bordered medallion, Rye title, Cinzel description
- how_it_works: 3 numbered steps (01/02/03) connected by pure-CSS celestial dotted line (hidden or vertical on mobile), Material Symbol + Rye title + Cinzel copy
- testimonials: 3 `.card--tarot` quote cards: oversized decorative quote glyph, Cinzel italic quote, CSS initials inside gold-bordered circle, name/role, Moonstone Silver (`#C4C4D4`) accents
- pricing: 3 `.card--tarot` tiers (e.g., "Drifter", "Rider", "Moon Chaser"); middle tier highlighted ("Most Popular" badge, brighter gold border, `translateY(-4px)` elevation, intensified glow; stacks first on mobile); Rye tier name, price, `check_circle` feature list, `.btn` CTA
- faq: 5-6 accessible accordion items (`<button aria-expanded>`, rotating `expand_more`, gold focus rings, Cinzel answers; no modals)
- cta: centered `.card--tarot` panel over starfield backdrop; Rye headline, Cinzel line, email form (loading->success with `--text-success` + `aria-live`)
- footer: subtle gold top border; brand wordmark + tagline, secondary link groups (About, Journey, Support, Legal), Material Symbol social links, copyright

## DO / DONT
- do: craft all moons, stars, constellations, and double-borders purely with CSS shapes and Material Symbols; maintain sharp `2px` tarot corners
- dont: never use inline SVGs (even for celestial symbols) or external images; never use `#ffffff` in light mode; never use modals for FAQ
