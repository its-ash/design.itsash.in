# THEME: Wealth Video Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Fintech Premium; dark luxury, glassmorphism, full-screen cinematic video backdrop
- brand: Fictional fintech / wealth-management platform; realistic English copy; no lorem ipsum

## TOKENS
- light: secondary toggleable mode; near-white surface `#fefefe` (never pure `#FFFFFF` bg); soft black `#111111` surfaces with light glass overlays allowed; tokens `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` enforce dark-text-on-light / light-text-on-dark contrast pairing
- dark: default presentation (`.dark` + `@media (prefers-color-scheme: dark)`); Deep Black `#000000`, Soft Black `#111111`, Dark Gray `#1A1A1A`, Medium Gray `#888888`, Light Gray `#CCCCCC`, Pure White `#FFFFFF`, Translucent Glass `rgba(0,0,0,0.7)`, Subtle Border `rgba(255,255,255,0.1)`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-pill: 9999px` (pill badges/buttons), `--radius-card: 16px` (glass cards); `--shadow-sm`, `--shadow-md`; `--spacing-gap`; z-index `--z-dropdown`, `--z-modal`, `--z-toast`, `--z-video-bg` (below all content)
- motion: `--transition-fast: 200ms`, `--transition-normal`, `--ease-standard`; pill CTA hover `scale(1.05)` (`transition: transform 200ms`); card hover `translateY(-2px)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` or `Poppins` bound to `--font-base`
- scale: massive white hero H1; subtle gray subtitle; standard section scale
- icons: Google Material Symbols only; inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: white pill CTA (`--radius-pill`) with `transform: scale(1.05)` on hover (`200ms`); `.btn-danger` visually distinct in both themes if used
- card: `.glass-card` (`--bg-secondary` / `rgba(0,0,0,0.7)`, `backdrop-filter: blur(24px)`, `1px solid rgba(255,255,255,0.1)`, `--radius-card: 16px`)
- other: `.pill-badge` (`border-radius: 9999px`, glass background, subtle white border); Tailwind CSS (`@layer`/`@apply`) mapped to CSS vars and `.btn`, `.card`, `.glass-card`, `.pill-badge`, `.input-group`; one consistent naming convention (BEM or fixed utility set)

## SECTIONS
- header: transparent navbar over hero video; switches to glassmorphic styling on scroll; visible theme toggle (`aria-pressed`, `aria-label`, `localStorage`)
- hero: full-screen `<video>` (`autoplay`, `loop`, `muted`, `playsinline`, `object-fit: cover`, scaled `150%`, `transform-origin: top left`) using hosted dark/gold financial/corporate stock URL (or CSS-animated dark/gold gradient fallback if unavailable) + dark gradient overlay; centered stack: translucent `.pill-badge`, massive white headline, subtle gray subtitle, white pill CTA; bottom floating glassmorphic card (`rgba(0,0,0,0.7)`, `blur(24px)`, `1px solid rgba(255,255,255,0.1)`, `16px` radius) with 4-column feature grid (icon + short label; 2 cols tablet, 1 col mobile)
- features: 3 glassmorphic cards with Material Symbols
- how_it_works: 3 numbered steps with connecting visual flow
- testimonials: 3 glass cards with avatar placeholder, quote, name, role
- pricing: 3 tiers; middle tier visually elevated/highlighted; CTA per tier
- faq: accessible accordion (`aria-expanded`, keyboard operable; optional modal/search if interactive)
- cta: full-width glass section with headline and pill CTA (plus newsletter/input if present)
- footer: secondary links, social icons (Material Symbols), copyright

## DO / DONT
- do: default to dark mode; zoom hero `<video>` to 150% from `top left` with dark gradient overlay; use `#fefefe` instead of pure white in light mode; use CSS-animated dark/gold gradient fallback if no stock video URL is available
- dont: use pure `#FFFFFF` backgrounds in light mode; use inline SVGs or local icon/video files; omit the bottom 4-column floating glass feature grid in hero
