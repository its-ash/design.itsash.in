# THEME: NEON HORIZON (Retro-Futurism)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s synthwave / cyberpunk / vaporwave; neon glow, CRT scanlines, glitch effects, geometric grids, monospace typography; dark mode primary
- brand: coherent fictional SaaS product (e.g., retro-futuristic developer/analytics platform); realistic English copy; no lorem ipsum

## TOKENS
- dark: `:root` default (dark-focused; `.light` + `prefers-color-scheme:light` fallback, `localStorage` key `"theme"`, applied to `<html>` pre-paint); `--primary:#0080FF` (Neon Blue, `.btn--primary` pairs with `#0A0A1E` text); `--secondary:#FF006E` (Hot Pink); `--accent-cyan:#00FFFF`; `--accent-purple:#5D34D0`; `--accent-gold:#FFD700`; `--accent-silver:#C0C0C0`; `--bg-primary:#1A1A2E`; `--bg-secondary:#23234A`; `--text-primary:#EAEAFF`; `--text-secondary:#A5A5CC`; `--text-success:#39FF14`; `--text-error:#FF3B3B` (clearly distinct from `--secondary` pink); `--border-default`, `--border-error`, `--border-success`; glows `--glow-primary` (e.g. `0 0 10px rgba(0,128,255,0.8)`), `--glow-secondary`, `--glow-accent`, `--glow-sm`, `--glow-md`, `--glow-lg`; `--scanline-color`
- light: `.light` override (darkened accents for >=4.5:1 body / >=3:1 UI AA contrast; reduced glow intensity); `--bg-primary:#F2EFFF` (pale lavender, never `#FFFFFF`); `--bg-secondary:#fefefe`; `--text-primary:#14142B`; `--text-secondary:#4A4A6A`; `--primary:#0057D8`; `--secondary:#C4005B`; `--accent-cyan:#007A8A`; `--text-success:#00875A`; `--text-error:#C62828`
- shape: sharp angular radii `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown:1000`, `--z-modal:1100`, `--z-toast:1200`, `--z-scanlines:9990`; `overflow-x:clip` on `body`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard`, `--ease-retro:steps(3,end)` (glitch motion); optional slow `filter:hue-rotate()` on decorative accents only; `prefers-reduced-motion` disables glitch keyframes, scanline flicker, hue-rotate, grid scroll, and reveals; no flashing >3Hz

## TYPOGRAPHY & ICONS
- fonts: `'Orbitron'` (`--font-display`, headings with uppercase + wide tracking), `'Space Mono'` (`--font-base`, body), `'VT323'` (`--font-pixel`, pixel accents/labels) via Google Fonts
- icons: Google Material Symbols (`dark_mode`, `light_mode`, `menu`, `format_quote`, `expand_more`, stars, check, etc.); no inline SVG, local icon files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: uppercase mono/display; `.btn--primary` (neon blue fill + `#0A0A1E` text + glow), `.btn--secondary` (hot pink), `.btn--outline` (transparent, cyan border + glow), `.btn--danger` (distinct red in both themes); hover brightness/glow; active `scale(0.97)`
- card: `--bg-secondary`, `1px solid var(--border-default)`, sharp radius; hover `translateY(-2px)` + neon border glow; `.card--skeleton` shimmer; `.card--empty` fallback pattern
- other: CRT scanlines via `body::before` fixed overlay (`repeating-linear-gradient` 2-4px rhythm, `pointer-events:none`, `z-index:var(--z-scanlines)`, opacity <=0.12, `--scanline-color`; optional vignette on `body::after`); `.glitch` using `data-text` + `::before`/`::after` cyan/pink chromatic offsets animated via `clip-path` + `skew()`/`translate()` without horizontal overflow; CSS synthwave perspective floor grid (`linear-gradient` + `perspective() rotateX()`) on hero pseudo-element; FAQ `<details>`/`<summary>` or button accordion with CSS `grid-template-rows` animation + `expand_more`

## SECTIONS
- header: sticky; text logo (`.glitch` on hover), anchor links, theme toggle (`dark_mode`/`light_mode`), primary CTA, mobile hamburger (`menu`, closes on `Esc` and link click)
- hero: full-viewport CSS synthwave perspective floor grid + geometric gradient shapes; status badge ("SYSTEM ONLINE"); `.glitch` `<h1>`; tagline; `.btn--primary` + `.btn--outline`; optional terminal-style typing line
- features: 3 cards with Material Symbol in neon badge, title, 2-3 sentence copy
- how_it_works: 3 numbered geometric badges (`01`/`02`/`03`) joined by CSS line, icon + title + text, vertical on mobile
- testimonials: 3 cards with `format_quote`, CSS initials avatar in neon ring, name + role, Material Symbol star rating
- pricing: 3 tiers with 5-6 `check` items + CTA; middle tier has `--accent-gold` "MOST POPULAR" badge + elevated glow
- faq: 5-6 Q&As per accordion spec
- cta: full-width neon-bordered panel, headline, email `.input-group` + submit loading -> success state
- footer: 3-4 link columns (Product, Company, Resources, Legal), Material Symbol/text social row, copyright, optional back-to-top; neon hover/focus links

## DO / DONT
- do: use BEM only for custom classes (Tailwind for structural layout only); keep `--text-error` visually distinct from `--secondary` pink; pair `.btn--primary` with `#0A0A1E` text
- dont: apply `hue-rotate()` to text content; flash >3 times/sec; let glitch offsets or grid trigger horizontal scroll; use external images, inline SVGs, or emoji-as-icons
