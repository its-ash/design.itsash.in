# THEME: Synthwave (1980s Retro-Futurism Revival)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: neon sunset gradients & retro-futuristic 80s outrun arcade; sunset orange, neon pink, deep purple, horizon blue; perspective grid floor, palm silhouettes, neon monoline borders with glow, chrome text, retro scanline overlay
- brand: original confident English copy for one consistent fictional retro-futuristic SaaS platform

## TOKENS
- dark: canonical default on first visit regardless of `prefers-color-scheme`; `--primary: #FF6B35`; `--secondary: #FF1493`; `--accent-cyan: #00FFFF`; `--accent-magenta: #FF00FF`; `--chrome: #C0C0C0`; `--deep-purple: #2D1B69`; `--horizon-blue: #1B1464`; `--bg-primary: #0A0A2E`; `--bg-secondary: #2D1B69`; `--text-primary: #00FFFF`; `--text-secondary: #C0C0C0`; `--text-success: #00FF9D`; `--text-error: #FF3355`; `--border-default: rgba(255, 20, 147, 0.8)`; `--border-error: #FF3355`; `--border-success: #00FF9D`
- light: `.theme-light` "Daytime Retro" override; warm retro tinted surfaces (`#FEF6EC`, `#EDE7FF`, `#fefefe` near-white, never `#ffffff`); darkened neon borders/text for WCAG AA contrast; softened glows
- shape: sharp/retro `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.4)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.5)`; `--glow-pink: 0 0 20px rgba(255,20,147,0.5)`; `--glow-cyan: 0 0 15px rgba(0,255,255,0.5)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`, `--z-scanline: 4000` (`pointer-events: none`)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; GPU-friendly grid scroll & pulsing sun glow paused under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `Orbitron` (400-900, `--font-display`) & `Rajdhani` (400-700, `--font-base`)
- scale: fluid `clamp()` display/body; Orbitron uppercase with letter-spacing on buttons/eyebrows
- icons: Google Material Symbols (`dark_mode`, `light_mode`, `bolt`, `tune`, `rocket_launch`, `format_quote`, `person`, `check`, `close`, chevrons); exception: palm tree silhouettes & retro sun may be `aria-hidden="true"` inline SVG or pure CSS

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (sunset gradient `#FF6B35 -> #FF1493` + `--glow-pink`), `.btn--secondary` (transparent + 2px `--accent-cyan` monoline border), `.btn--icon`, `.btn--danger` (if added); Orbitron uppercase tracked label; 2px `--accent-cyan` outline + glow on focus
- card: `--bg-secondary`, 1-2px monoline `--border-default`, `--radius-md`, `--shadow-sm`; hover shifts to `--glow-pink`/`--glow-cyan`; `:focus-within` cyan glow border
- other: `style.css` organized with native CSS `@layer` (`tokens -> base -> components -> utilities`), no utility-framework classes; `localStorage` key `synthwave-theme` applied pre-paint; fixed full-viewport scanline overlay (`repeating-linear-gradient` 2-3px lines, opacity 0.04-0.08, `pointer-events: none`, `--z-scanline`)

## SECTIONS
- header: slim translucent bar (`backdrop-filter: blur`, monoline bottom border), Orbitron chrome wordmark, anchor nav (hidden on mobile), theme toggle (`dark_mode`/`light_mode`), compact `.btn--primary` CTA
- hero: full-viewport scene; sky `linear-gradient(to bottom, #FF6B35, #FF1493, #2D1B69, #0A0A2E)`; centered CSS retro sun (orange->magenta gradient, horizontal slit stripes, slow pulse); perspective grid floor (`perspective: 500px; overflow: hidden`, plane `rotateX(60deg); transform-origin: top`, cyan/pink `repeating-linear-gradient`, slow GPU scroll); `aria-hidden` flanking palm silhouettes; chrome `background-clip: text` H1 with solid fallback; `--text-primary` subhead with `text-shadow: 0 0 15px rgba(0,255,255,0.5)`; 2 CTAs
- features: Orbitron eyebrow + `h2` + intro; 3 cards with neon-ringed Material Symbol tiles (`bolt`, `tune`, `rocket_launch`)
- how_it_works: steps `01 / 02 / 03` (Orbitron chrome gradient), Material Symbol per step, glowing gradient connector (horizontal desktop, vertical mobile)
- testimonials: 3 cards with neon `format_quote`, `--text-secondary` quote, gradient avatar circle (initials or `person`), name, role
- pricing: 3 tiers; middle tier featured with "MOST POPULAR" Orbitron badge, stronger border glow, slight desktop elevation, `.btn--primary` CTA (others `.btn--secondary`); large Orbitron price, `--text-success` `check` icons
- faq: 4-6 items, button + `aria-expanded`/`aria-controls`, rotating chevron, one panel open at a time
- cta: full-width sunset-gradient panel with faint grid motif, `h2`, support line, email `.input-group`
- footer: `--bg-primary`, brand + tagline, 2-3 link columns, social Material Symbols, dynamic copyright year, legal links; hover glow + underline

## DO / DONT
- do: default to dark mode on first visit regardless of `prefers-color-scheme`; clip 3D grid floor with `overflow: hidden`; enforce WCAG AA contrast in `.theme-light` (body >= 4.5:1, display >= 3:1)
- dont: use `#ffffff` in light mode; use raw inline SVGs for UI icons (only palm trees/sun); mix utility-framework classes with `@layer` custom CSS
