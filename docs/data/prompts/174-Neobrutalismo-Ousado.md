# THEME: Bold Neobrutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Provocative, raw, experimental, high-contrast neobrutalist design agency; 0px sharp corners, thick 3px black borders, hard clashing offset shadows, deliberate asymmetry
- brand: Disruptive design agency with punchy, provocative English copy; plain custom CSS (no framework); BEM naming exclusively (`.card__title`, `.card--featured`, `.btn--danger`, `.oversized-text`, `.overlapping-element`)

## TOKENS
- light: default; `--primary: #000000`; `--secondary: #FFD700`; `--accent-red: #FF0000`; `--bg-primary: #FFFFFF` (stark white only where neobrutalist spec demands, else `#fefefe` or `#FFFFF0`); `--bg-secondary: #FFFFF0`; `--text-primary: #000000`; `--text-secondary: #333333`; `--text-success: #32CD32`; `--text-error: #FF0000`; `--border-default: #000000`; `--border-error: #FF0000`; `--border-success: #32CD32`; accents `--electric-blue: #00BFFF`, `--lime: #32CD32`, `--deep-purple: #8A2BE2`, `--dark-gray: #333333`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark` class, overriding light-focused source); `--bg-primary: #111111`; `--bg-secondary: #1a1a1a`; `--text-primary: #fefefe`; `--border-default: #fefefe`; keep saturated yellow/red hard shadows; yellow backgrounds always pair with `#000000` text
- shape: `--radius-sm: 0`; `--radius-md: 0`; `--radius-lg: 0`; `--shadow-sm: 3px 3px 0 var(--primary)`; `--shadow-md: 5px 5px 0 var(--secondary)`; `--shadow-lg: 8px 8px 0 var(--accent-red)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 0.1s`; `--transition-normal: 0.2s ease-in-out`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; CSS-only keyframe glitch on `.oversized-text` hero headline hover via red/blue `text-shadow` offsets (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`: `"Archivo Black"` or `"Anton"` bound to `--font-display` (replaces system Impact font); `"Space Grotesk"` bound to `--font-base`; monospace-feel bold input labels
- scale: `clamp()` fluid sizing on `.oversized-text` headlines; uppercase bold button labels
- icons: Google Material Symbols only; zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `3px solid var(--border-default)` border, hard `5px 5px 0` shadow, flat bg, uppercase bold text; hover grows shadow offset and/or swaps clashing bg; focus thick offset outline in `--secondary` or `--electric-blue`; active slam `transform: translate(5px, 5px); box-shadow: 0 0 0;`; `.btn--danger` `#FF0000` bg + white text
- card: `3px solid` black border, hard shadow in clashing accent colors, `--bg-secondary` bg, alternating slight asymmetry (e.g., `transform: rotate(-1deg)`); hover lifts `translateY(-2px)` or grows shadow; focus-within thickens/recolors border; thick-bordered shimmer skeleton
- other: chunky neobrutalist theme toggle (thick border, hard shadow); inputs styled with thick borders, hard shadows, monospace-feel bold labels; modal if used has thick-bordered backdrop overlay

## SECTIONS
- header: oversized wordmark logo, nav links, chunky theme toggle, CTA button
- hero: `.oversized-text` fluid headline (CSS-only red/blue glitch on hover), provocative subhead, primary + secondary CTAs, `.overlapping-element` rotated decorative shapes/badges layered over hero
- features: 3 cards with Material Symbol, bold title, punchy copy, alternating clashing accent shadow colors
- how_it_works: 3 numbered steps with oversized numerals connected visually with offset/asymmetric alignment
- testimonials: 3 thick-bordered quote cards with client name, role, bold initials avatar block on clashing color (no external images)
- pricing: 3 tiers; middle tier `.card--featured` elevated with larger shadow and "MOST WANTED" badge overlapping card top edge; feature list + CTA
- faq: thick-bordered `<details>`/`<summary>` or ARIA accordion with animated open/close
- cta: full-width high-impact yellow (`--secondary`) or red (`--accent-red`) band with black oversized text + email signup form
- footer: secondary links, Material Symbol social links, copyright, small print

## DO / DONT
- do: justify deliberate asymmetric `align-items` exceptions in CSS comments; pair yellow backgrounds strictly with black text
- dont: any `border-radius > 0`, soft shadow blurs, white text on yellow backgrounds, system Impact font, or `#FFFFFF` as the sole page background
