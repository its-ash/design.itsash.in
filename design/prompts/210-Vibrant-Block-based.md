# THEME: Vibrant & Block-based (Retro & Pop)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Vibrant & Block-based, 2020s Modern, Retro & Pop neo-pop; chunky sticker color blocks, 3px solid borders, hard offset shadows (no blur), candy-stripe/checkerboard CSS patterns, marquee, duotone
- brand: Fictional youth-focused startup product (e.g. creator-collaboration app); original English marketing copy; no lorem ipsum

## TOKENS
- light: default (`:root`); `--bg-primary: #FFFDF2` (warm cream, never `#ffffff`); `--bg-secondary: #FEFEFE`; `--bg-tertiary: #F6F1E3`; `--text-primary: #14141B`; `--text-secondary: #45454F`; `--border-default: #14141B`; `--shadow-color: #14141B`; `--focus-ring: #14141B`; `--text-success: #157A00`; `--text-error: #C0003C`; `--primary-deep: #157A00`; `--secondary-deep: #7A00B8`; `--accent-magenta-deep: #B00050`
- dark: `.dark` on `<html>` (<=6-line inline `<head>` snippet permitted solely to apply stored/preferred class before paint); `--bg-primary: #0D0D14`; `--bg-secondary: #17171F`; `--bg-tertiary: #1F1F2A`; `--text-primary: #F6F6FA`; `--text-secondary: #B9B9C6`; `--border-default: #F6F6FA`; `--shadow-color: #F6F6FA`; `--focus-ring: #FEFEFE`; `--text-success: #39FF14`; `--text-error: #FF5C7A`; deep tokens may resolve to bright neons on dark surfaces; accents invariant in both themes with paired text: `--primary: #39FF14` (`#0A0A0F`), `--secondary: #BF00FF` (`--text-on-accent-alt: #FEFEFE`), `--accent-pink: #FF1493` (`#0A0A0F`), `--accent-cyan: #00FFFF` (`#0A0A0F`), `--accent-sunburst: #FFAA00` (`#0A0A0F`), `--accent-orange: #FF7F00` (`#0A0A0F`), `--accent-magenta: #FF006E` (`#0A0A0F`), `--accent-lime: #CCFF00` (`#0A0A0F`), `--text-on-accent: #0A0A0F`
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--shadow-sm: 4px 4px 0 0 var(--shadow-color)`; `--shadow-md: 8px 8px 0 0 var(--shadow-color)`; `--spacing-gap: 48px` (`24px` mobile); `--z-header: 30`; `--z-dropdown: 40`; `--z-modal: 50`; `--z-toast: 60`; `overflow-x: clip` on `body`; CSS Grid only for 3-col card/tier rows and footer columns; `@layer` order: `tokens, base, layout, components, sections, utilities`
- motion: `--transition-fast: 200ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-pop: cubic-bezier(0.34, 1.56, 0.64, 1)`; continuous CSS-only pattern drift (`repeating-linear-gradient(45deg,...)` stripes, `repeating-conic-gradient(...)` checkerboard), 2-4 floating geometric shapes (8-24s loop), marquee (`translateX(-50%)`, pauses on hover); `.js` IntersectionObserver reveals (`translateY(16px)` -> 0); `scroll-snap-type: y proximity` + `scroll-snap-align: start` + `scroll-padding-top`; `prefers-reduced-motion` disables marquee, pattern drift, floating shapes, reveals, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo Black` as `--font-display`; `Space Grotesk` (400/500/700) as `--font-base`
- scale: hero `h1` `clamp(2.75rem, 8vw, 6rem)` uppercase; all section `h2` >= `2rem` (32px); body >= `1.0625rem`
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `menu`, `close`, `rocket_launch`, `arrow_forward`, `format_quote`, `check_circle`, `expand_more`, `arrow_upward`, `error`) paired with text labels; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Space Grotesk 700 uppercase, `3px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover swaps to another accent with same text pairing (e.g. `#39FF14 -> #CCFF00`), grows shadow, `translate(-2px, -2px)` via `--ease-pop`; focus `3px solid var(--focus-ring)`, `outline-offset: 3px`; active `translate(2px, 2px) scale(0.97)` collapsing shadow to 0
- card: `--bg-secondary` or accent block (`.card--green`, `.card--purple`, `.card--pink`), `3px` `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` (optional `-1deg` tilt) + `--shadow-md`; focus-within border shifts to `--secondary`
- other: pure CSS geometric shapes (circle, `clip-path` triangle, square); `.field` email capture row (col on mobile); `.plan` / `.plan--featured` pricing cards

## SECTIONS
- header: sticky ~72px, `--bg-primary`, `3px` bottom border, `z-index: var(--z-header)`; Archivo Black wordmark with accent block/dot; anchor nav (hover color shift + animated underline); `.theme-toggle`; `.btn--primary`; mobile `menu`/`close` dropdown
- hero: `min-height: calc(100svh - 72px)`, centered flex col; animated stripe/checkerboard bg + 3-4 floating CSS shapes (`aria-hidden`); `h1` with sticker accent keyword (`rotate(-2deg)`); subheadline <=60ch; `.btn--primary` (`rocket_launch`) + `.btn--ghost` (`#how-it-works`); bottom keyword marquee strip (`aria-hidden`)
- features: kicker + `h2` >=32px + intro; 3-col grid (`gap: 48px`), each card using a different accent (e.g. green/purple/pink or cyan/sunburst/magenta) with paired text, Material icon inside contrasting shape, `h3`, 2-3 lines
- how_it_works: 3-col row; giant numeral (`01/02/03`, Archivo Black `4rem+` on accent block), title, copy on `--bg-secondary` bordered hard-shadow block; connected by `arrow_forward` icons (hidden or rotated 90deg on mobile); alternating accents
- testimonials: 3 cards on `--bg-secondary` (one optionally inverted to accent block); duotone CSS geometric avatar (accent bg + Archivo Black initials + `mix-blend-mode` overlay), `format_quote` icon, quote, name + role
- pricing: 3-col grid; `.plan` card with Archivo Black price, `check_circle` list (`--primary-deep`/`--primary`), CTA; middle `.plan--featured` with thicker border, `--shadow-md`, slight scale, text "MOST POPULAR" badge
- faq: 4-6 accordion items as bordered blocks with hard shadows; open item shifts border to accent
- cta: full-width `--secondary` (`#BF00FF` + `#FEFEFE`) block with animated low-opacity stripe/checkerboard pattern (`aria-hidden`); 3rem+ display heading, supporting line, email capture form
- footer: inverted `#14141B` + light text in light mode; `--bg-secondary` + `3px` top border in dark mode; wordmark + tagline, Product/Company/Support columns, social row (text or generic Material icons, no brand SVGs), copyright, "Back to top" (`arrow_upward`)

## DO / DONT
- do: rotate 4-6 contrasting accents across sections; use deep variants (`--primary-deep`, etc.) for colored small text on light surfaces; use `scroll-snap-type: y proximity`
- dont: no blurred shadows; no inline SVGs; no neon small text on `--bg-primary`/`--bg-secondary`; no `scroll-snap-type: y mandatory`; no modal dialogs
