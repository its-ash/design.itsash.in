# THEME: Japandi
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Japanese minimalism meets Scandinavian warmth; zen, wabi-sabi, hygge, natural materials, generous white space, Bauhaus-inspired asymmetric yet balanced grid with strong vertical rhythm
- brand: calm, minimal, zen-toned English copy (short sentences, zero hype, no lorem ipsum)

## TOKENS
- light: `--bg-primary: #F5F2ED` (Soft White); `--bg-secondary: #D4C5A9` (Warm Sand, cards/accents); near-white surface `#fefefe` (never `#ffffff`); `--primary: #A0845C` (Natural Wood); `--secondary: #8B9E7E` (Sage Green); `--text-primary: #3A3A3A` (Charcoal); `--text-secondary: #9E9E94` (Stone Grey); accents Dusty Rose `#C9A0A0`, Deep Indigo `#2C3E50`; `--border-default: rgba(58,58,58,0.1)`; semantic `--text-success`, `--text-error`, `--border-success`, `--border-error`
- dark: `--bg-primary: #2C2A26`; `--bg-secondary: #3A3A3A`; `--primary: #C9A678` (lightened wood); `--secondary: #A3B596` (lightened sage); `--text-primary: #F5F2ED`; `--text-secondary: #B8B5AD`; border `rgba(245,242,237,0.12)`
- shape: `--radius-sm: 4px`, `--radius-md: 8px` (organic corners on cards, buttons, inputs), `--radius-lg: 16px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.05)` (minimal elevation only), `--shadow-md: 0 4px 16px rgba(0,0,0,0.08)`; 1px hairline borders; `--spacing-gap: 1.5rem`; section spacing `>= 96px` desktop; container `max-width: 1100px`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; gentle scroll fade-in `600ms` via CSS transitions + `IntersectionObserver`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` + `Noto Sans JP` bound to `--font-base`
- scale: global `line-height: 1.8`, `letter-spacing: 0.02em`
- icons: Google Material Symbols exclusively (spinner, rotating accordion chevron, theme toggle, feature/social icons); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--radius-md` (8px); `transform: scale(0.97)` on active; animated Material Symbol spinner on loading; distinct `.btn-danger` in light and dark modes
- card: `--bg-secondary` or `#fefefe` surface; 1px border (`--border-default`); `--radius-md`; `--shadow-sm`; `transform: translateY(-2px)` on hover
- other: subtle wood-grain background textures built solely with CSS gradients/patterns (no image files); FAQ accordion animates height via `max-height` or `grid-template-rows` with rotating Material Symbol chevron

## SECTIONS
- header: semantic nav bar + Material Symbol theme toggle
- hero: headline, subcopy, primary + secondary CTA, subtle CSS wood-grain texture backdrop within balanced Bauhaus-inspired asymmetric grid
- features: 3 feature cards with Google Material Symbols icons
- how_it_works: 3 numbered steps
- testimonials: 3 quote cards with author names and roles
- pricing: 3 tier cards, middle tier highlighted, optional monthly/annual toggle; tier buttons transition loading -> success/error state
- faq: search input + 5-6 expandable accordion items
- cta: final call to action with email capture form
- footer: brand mark, secondary link columns, social icon links, newsletter form, copyright, theme toggle

## DO / DONT
- do: enforce `>= 96px` desktop vertical breathing room between sections; keep shadows minimal (`--shadow-sm`); substitute `#fefefe` wherever near-white is needed; use calm, minimal English copy
- dont: never use pure `#ffffff`, heavy shadows, inline SVGs, local icon files, image files for wood-grain textures, hype copy, or lorem ipsum
