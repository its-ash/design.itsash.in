# THEME: Kitsch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: bright, exaggerated, ironic, nostalgic, tacky-as-art, bold, campy, over-the-top; 1950s to Present pop culture & space-age diner vibes ("tacky is an art form")
- brand: original campy English copy; no lorem ipsum, no unrequested placeholders

## TOKENS
- light: `:root`; `--primary: #FF69B4` (Hot Pink); `--secondary: #CCFF00` (Electric Lime); `--accent-orange: #FF6600`; `--accent-cyan: #00FFFF`; `--accent-yellow: #FFFF00`; `--accent-magenta: #FF00FF`; `--accent-red: #FF0000` (decorative/large display only); `--accent-blue: #4169E1`; `--bg-primary: #FFF8E1` (buttery cream, never `#ffffff`); `--bg-secondary: #FEFEFE`; `--text-primary: #111111`; `--text-secondary: #4169E1`; `--text-success: #2E7D32`; `--text-error: #D32F2F`; `--border-default: #FF6600`; `--border-error: #D32F2F`; `--border-success: #2E7D32`; `--shadow-color: #000000`; footer `#4169E1` bg + `#FEFEFE` text
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` (`localStorage` key `kitsch-theme`; minimal `<=3` line inline `<head>` script exception permitted to prevent FOUC); `--bg-primary: #1A0B2E` (deep campy purple); `--bg-secondary: #2A1245`; `--text-primary: #FEFEFE`; `--text-secondary: #00FFFF` (Vivid Cyan); `--text-success: #CCFF00`; `--text-error: #FF6B6B`; `--border-error: #FF6B6B`; `--border-success: #CCFF00`; `--shadow-color: #FF00FF` (magenta hard shadows); keeps neon accents; footer `#11051F` bg + cyan accents
- shape: explicit exception: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px`; `--border-thick: 4px`; `--shadow-sm: 4px 4px 0 var(--shadow-color)`; `--shadow-md: 8px 8px 0 var(--shadow-color)` (zero blur); `--gradient-tacky: linear-gradient(45deg, #FF69B4, #CCFF00, #00FFFF)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `body { overflow-x: clip }`; custom CSS (no Tailwind), BEM only, 7 comment-delimited sections in `style.css`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy pop); keyframes `bounce` (0.5s pop), `pop-in`, `rotate-slow` (10-15s linear infinite), `marquee`, `shimmer`; `prefers-reduced-motion` disables bounce, rotation, marquee, shimmer (keep simple opacity fades)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`, `display=swap`): `--font-display: 'Bungee'` (display, headings, buttons, badges, prices); `--font-base: 'Comic Neue'` weights 400, 700 (body copy)
- scale: fluid `clamp()` H1 with hard `text-shadow: 4px 4px 0 var(--accent-magenta)`
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `star`, `check`, `close`, plus/minus); inline SVGs and local icons forbidden

## COMPONENT OVERRIDES
- btn: `.btn` uppercase Bungee, `border: 4px solid #111`, `--shadow-md`, `border-radius: 0`, `--transition-fast` `--ease-standard`; variants `.btn--primary` (`#FF69B4`), `.btn--secondary` (`#CCFF00`), `.btn--cyan` (`#00FFFF`), `.btn--danger` (`#FF0000`) all paired with `#111111` text; hover `translate(-2px, -2px)` + `12px 12px 0` shadow; focus-visible 4px solid (`--accent-blue` light, `--accent-cyan` dark), `outline-offset: 3px`; active `scale(0.97) translate(2px, 2px)` + `2px 2px 0` shadow; `.btn--loading`, `.btn--success`, `.btn--error`
- card: `.card` `border: 4px solid` rotating orange/magenta/blue, `--shadow-md`, `border-radius: 0`; `.card--tilt-left { transform: rotate(-3deg) }`, `.card--tilt-right { transform: rotate(2deg) }`; hover straightens `rotate(0) translateY(-2px)` + `12px 12px 0` shadow; `:focus-within` shifts border to `--accent-magenta`; `.card--skeleton` shimmer + empty state
- other: `.input-group` 4px focus ring; `.faq__item` `<h3><button>` + `role="region"` with `grid-template-rows: 0fr -> 1fr` and 45deg rotating plus/minus icon; optional modal (if unused, omit completely; never `alert()`/`confirm()`)

## SECTIONS
- header: fixed top-right tilted sticker theme-toggle button (thick border, hard shadow, `--z-dropdown`, `dark_mode`/`light_mode`)
- hero: `--gradient-tacky` + `::before` `radial-gradient` halftone dot overlay (`aria-hidden`); Bungee `<h1>` with `4px 4px 0 var(--accent-magenta)` shadow; slowly rotating CSS `clip-path`/stacked-square starburst sticker badge ("100% CAMP CERTIFIED"); Comic Neue subheadline and all body text on solid `--bg-secondary` thick-bordered sticker panels (never directly on gradient); `.btn--primary` (`#pricing`) + `.btn--secondary`; staggered `0.5s` pop-in; floating `aria-hidden` rotating Material stars
- features: 3 `.card`s with Material icon in neon badge, Bungee title, Comic Neue copy, alternating border colors & tilts (`-3deg`, `2deg`, `-1deg`)
- how_it_works: 3 steps; oversized Bungee `01`/`02`/`03` numerals in alternating accent colors + hard text-shadows; pseudo-element dashed connectors (hidden on mobile); Material icons
- testimonials: 3 quote `.card`s with alternating tilts & borders; Material `star` ratings (`aria-label="Rated 5 out of 5 stars"`); CSS neon-circle initials avatar + name + role
- pricing: 3 `.card`s; middle `.pricing__card--featured` (`scale(1.05)` desktop only, magenta border, larger shadow, absolutely positioned rotated starburst badge "MOST POPULAR"); Bungee prices; `check` icon lists; `.btn--primary` on featured, `.btn--secondary` on others
- faq: 5-6 `.faq__item` accordion items
- cta: `--gradient-tacky` + halftone banner; Bungee `<h2>`; `.input-group` + `.btn--primary` (`preventDefault`, loading -> "You're on the list!" / error, `aria-live`); secondary `#pricing` anchor
- footer: high-contrast band (`#4169E1` / `#FEFEFE` light; `#11051F` / `#00FFFF` dark); brand block, `<nav aria-label>` columns (Product, Company, Support), 44px Material social links, copyright, "Back to top"
- extra: decorative CSS-only infinite `marquee` strip (`aria-hidden`, e.g. "★ TOTALLY TACKY ★ 100% CAMP ★ ZERO APOLOGIES ★"), paused on reduced motion

## DO / DONT
- do: always pair neon fills (`--primary`, `--secondary`, accents) with `#111111` text; place all hero body text on solid sticker panels; use `overflow-x: clip` on `body`
- dont: put white text on neon fills; use `#FF0000` for small body/error text; use `border-radius > 0` or blurred shadows; use inline SVGs or `alert()`/`confirm()`
