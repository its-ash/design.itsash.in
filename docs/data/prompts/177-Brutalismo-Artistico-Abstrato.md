# THEME: Artistic Abstract Brutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: artistic, experimental, unconventional, post-modern digital art (2026+); keywords: digital art, experimental, portfolio, abstract, unconventional, raw, bold, artistic, disruptive, unique
- brand: fictional experimental digital-art studio (suggested: RAWFORM STUDIO); authentic English copy

## TOKENS
- light: `--primary:#8B0000` (Blood Red); `--secondary:#0047AB` (Cobalt Blue); `--bg-primary:#A9A9A9` (Concrete Gray); `--bg-secondary:#fefefe` (pure `#ffffff` forbidden); `--text-primary:#000000`; `--text-secondary:#3d3d3d`; `--text-success:#6B8E23` (Moss Green); `--text-error:#8B0000`; `--border-default:#000000`; `--border-error:#8B0000`; `--border-success:#6B8E23`; `--accent-cobalt:#0047AB`; `--accent-ochre:#CC7722`; `--accent-moss:#6B8E23`; `--accent-burnt-orange:#CC5500`; `--shadow-color:#000000`; pairing: Concrete Gray bg + black text; Blood Red and Cobalt for accents, borders, large display only (fail 4.5:1 body contrast on gray)
- dark: `--bg-primary:#0a0a0a`; `--bg-secondary:#1c1c1c`; `--text-primary:#fefefe`; `--text-secondary:#c0c0c0`; `--shadow-color:#fefefe`; brighten Blood Red (e.g. `#c43a3a`) and Cobalt (e.g. `#3a6fd8`) for >=3:1 large text
- shape: `--border-width:4px`; `--shadow-sm:4px 4px 0 0 var(--shadow-color)`; `--shadow-md:8px 8px 0 0 var(--shadow-color)` (hard offset, zero blur); `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px`; `--spacing-gap`
- motion: `--transition-fast:80ms`; `--transition-normal:150ms`; `--ease-standard:cubic-bezier(0.7, 0, 0.2, 1)` (abrupt via short duration + sharp curve); `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; collage overlaps use z-index 1-10

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo Black` (`--font-display`, replaces Arial Black), `Space Grotesk` (`--font-base`), `Space Mono` (`--font-mono`, labels/numerals/step counters)
- scale: rough misaligned typography via CSS only: mixed font sizes on one line, rotated spans, negative `letter-spacing`, hard `text-shadow` offsets (e.g. `4px 4px 0 var(--primary)`)
- icons: Google Material Symbols (Outlined) only; `format_quote`, rotating 45deg plus icon in FAQ, theme toggle icon

## COMPONENT OVERRIDES
- btn: `.btn` variants `.btn-primary`, `.btn-secondary`, `.btn-ghost`, `.btn-danger`; `4px` border, `--shadow-md`, `0px` radius, uppercase display font; hover `translate(2px, 2px)` + shadow shrinks to `--shadow-sm`; focus `outline:3px solid var(--accent-cobalt); outline-offset:2px` (bright accent in dark); active `scale(0.97)` + shadow collapse; `.btn-danger` distinct in both themes
- card: `.card` + `.broken-grid-item` (`--bg-secondary`, `4px` border, `--shadow-md`, `0px` radius); hover `translateY(-2px)` + `.distort-hover` (`skewX(-2deg) rotate(0.5deg)`) + larger shadow; focus-within border shifts to `--accent-cobalt`; skeleton uses hard-edged gray sweeping shimmer blocks
- other: `.cropped-image` (`clip-path` aggressive crop), `.tilt-left`, `.tilt-right`, `.marquee`, `.texture-concrete`, `.texture-metal` (pure CSS gradient textures); `.toast` hard-bordered black block with white text (`--z-toast`); modal with solid black backdrop at 80% opacity and abrupt `--transition-fast` transitions

## SECTIONS
- header: sticky full-width bar, 4px black bottom border, slightly rotated `Archivo Black` wordmark, anchor links to all sections, dark mode toggle, skip link
- hero: full-viewport Flexbox broken-grid collage (`.broken-grid-item` via `flex-wrap`, `rotate(-2deg)`/`rotate(1.5deg)`, `translateX`/`translateY`, negative margins, z-index 1-10); oversized mixed-size rotated headline; 2 overlapping `.cropped-image` picsum photos (`https://picsum.photos/seed/<seed>/<width>/<height>.jpg`); CSS gradient `.texture-concrete`/`.texture-metal`; CTAs `.btn-primary` ("View the Work") + `.btn-ghost` ("Commission a Piece"); optional full-width `.marquee` ticker strip below hero
- features: 3 `.card.broken-grid-item.distort-hover` cards offset ±1-2deg + staggered `translateY`; distinct accent per card (cobalt, ochre, burnt orange); Material Symbol, title, studio service copy
- how_it_works: 3 steps (`01`/`02`/`03` oversized `Space Mono` numerals), alternating left/right alignment, connected by raw dashed borders; `.card` base with title, copy, Material Symbol
- testimonials: 3 staggered, slightly rotated quote cards with oversized `format_quote` Material Symbols, fictional artist/client quotes, name + role
- pricing: 3 `.card` tiers with distinct accent per tier; middle tier highlighted: thicker Blood Red border, rotated "MOST RAW" badge, `scale(1.02)` / `rotate(-1deg)`, distinct in both themes; check/close Material Symbols + `.btn` CTA per tier
- faq: 5-6 real Q&As; `<button aria-expanded>` + `role="region"` panel, abrupt open/close, Material Symbol plus icon rotating 45deg
- cta: Blood Red bg + white text (verified both themes), oversized rotated headline, email `.input-group` + `.btn` (toast feedback), plus "Start a Project" `.btn-secondary` opening modal contact form
- footer: 4px top border, grouped secondary links (About, Process, Journal, Contact, Privacy, Terms), Material Symbol social links, copyright

## DO / DONT
- do: Tailwind CSS (Play CDN ok) for layout utilities + `style.css` `@layer`/custom classes; Flexbox-only layout (no CSS Grid for broken grid); flat kebab-case vocabulary throughout (`.btn`, `.card`, `.broken-grid-item`, `.cropped-image`, `.distort-hover`, `.section-hero`); flatten offsets/rotations on mobile; disable rotations, `.distort-hover`, marquee, shimmer under `prefers-reduced-motion`
- dont: pure `#ffffff` (use `#fefefe`); system Arial/Arial Black; external texture files or inline SVGs; CSS Grid for broken grid; mixing naming conventions; horizontal overflow from decorative transforms
