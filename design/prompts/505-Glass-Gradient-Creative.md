# THEME: Glass Gradient Creative
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Glassmorphism Creative; fullscreen vertical white-to-magenta gradient, tall glass columns, blurred purple/pink triangles, magenta base glow, minimal centered serif typography
- brand: one coherent fictional creative design platform with polished English copy; no lorem ipsum

## TOKENS
- light: `--primary: #FF00C3`; `--secondary: #7000FF`; `--accent-pink: #FF0080`; `--accent-purple-light: #C38CFF`; `--bg-primary: #FDFDFD` (NEVER `#ffffff`); `--bg-secondary: #F5F1FB`; `--text-primary: #1A0B2E`; `--text-secondary: #5D5470`; `--text-on-accent: #FDFDFD`; `--text-success: #0E8A5F`; `--text-error: #C4004F`; `--border-default: rgba(26,11,46,0.14)`; `--border-error: #C4004F`; `--border-success: #0E8A5F`; `--hero-gradient: linear-gradient(to bottom, #FDFDFD 0%, #FF00C3 75%, #7000FF 100%)`; `--glass-bg: rgba(255,255,255,0.16)`; `--glass-border: rgba(255,255,255,0.45)`; `--glass-blur: 30px`; `--glow: radial-gradient(ellipse at center, rgba(255,0,195,0.45), transparent 70%)` (secondary palette also includes Light Gray `#E3E3E3`)
- dark: `.dark` and `@media (prefers-color-scheme: dark)` fallback; `--bg-primary: #120722`; `--bg-secondary: #1D1035`; `--text-primary: #FDFDFD`; `--text-secondary: #BCA9DC`; `--secondary: #A66BFF`; `--text-success: #3DD68C`; `--text-error: #FF5C8A`; `--border-default: rgba(255,255,255,0.16)`; `--border-error: #FF5C8A`; `--border-success: #3DD68C`; `--hero-gradient: linear-gradient(to bottom, #1A0B2E 0%, #5C0A57 70%, #7000FF 100%)`; `--glass-bg: rgba(255,255,255,0.07)`; `--glass-border: rgba(255,255,255,0.18)`; `--shadow-md: 0 28px 80px rgba(0,0,0,0.55)`; keep `--primary: #FF00C3`
- shape: `--radius-sm: 10px`, `--radius-md: 14px`, `--radius-lg: 18px`; `--shadow-sm: 0 8px 24px rgba(0,0,0,0.12)`, `--shadow-md: 0 28px 80px rgba(0,0,0,0.35)`, `--shadow-glow: 0 18px 60px rgba(255,0,195,0.35)`; `--spacing-gap: clamp(1.25rem, 3vw, 2rem)`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`; `max-width: ~1200px` flex container
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables triangle float, reveals, and scale transforms; optional `IntersectionObserver` reveals must never permanently hide content

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (500-700, `--font-display`) + `Inter` (400-700, `--font-base`)
- scale: hero headline `>= 3rem`, subheadline `>= 1.25rem` (AA large text `>= 3:1`; body white text `>= 4.5:1`); white hero copy anchored over magenta/purple zone or scoped scrim `rgba(26,11,46,0.3)`
- icons: Google Material Symbols Outlined only (sun/moon, stars, hamburger, check); no inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`linear-gradient` `#FF0080 -> #7000FF`, white text `>= 1.125rem/700`); `.btn--glass` (`--glass-bg`, `--glass-border`, `backdrop-filter: blur(var(--glass-blur))`); `.btn--danger`; hover brightness/shadow shift + `--shadow-glow`; active `scale(0.97)`
- card: `.glass-card` with `--glass-bg`, `backdrop-filter: blur(30px)`, `border: 1px solid var(--glass-border)`, `--radius-lg` (`18px`), `--shadow-md` on `--bg-secondary` surfaces; hover `translateY(-2px)` + glow shift; focus-within border `--primary`; `.glass-card--featured`
- other: custom CSS organized with `@layer` (`tokens`, `base`, `components`, `utilities`), BEM naming; decorative CSS-only triangles (`clip-path` polygons + `filter: blur()`, `aria-hidden="true"`, `pointer-events: none`) contained in `overflow: hidden` hero

## SECTIONS
- header: sticky glass nav with serif brand wordmark, anchor links, primary CTA, theme toggle; mobile glass dropdown (`--z-dropdown`)
- hero: fullscreen `--hero-gradient`, blurred purple/pink `clip-path` triangles, 3 tall glass columns behind content, centered white `Playfair Display` headline + subheadline, prominent CTA over `--glow` base
- features: 3 glass cards (Material icon, title, copy)
- how_it_works: 3 numbered steps with CSS connector line
- testimonials: 3 cards (quote, author name, role, Material star icons + text/ARIA rating)
- pricing: 3 tiers; middle `.glass-card--featured` (badge + magenta glow border); CTAs demonstrate loading state on click
- faq: accessible accordion (5-6 Q/A items; never popups)
- cta: headline, subcopy, email capture `.input-group`
- footer: About, Privacy, Terms, Contact links, labeled Material social icons, brand, copyright

## DO / DONT
- do: keep `#FDFDFD` as light base; initialize theme first in deferred `script.js` with `prefers-color-scheme` fallback; contain decorative blurred triangles inside `overflow: hidden` hero
- dont: use `#ffffff` for light bg; implement FAQ as popups/modals; use inline SVGs, local icon files, or emoji icons
