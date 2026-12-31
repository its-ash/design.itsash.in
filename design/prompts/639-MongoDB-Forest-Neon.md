# THEME: MongoDB Forest Neon
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: forest-dark teal-black (`#001e2b`, not space-dark), single electric bioluminescent neon-green accent (`#00ed64`), editorial serif hero, technical monospace labels, alternating dark-teal and light section rhythm plus dual-mode site-wide theme toggle
- brand: original document database product (e.g., "CanopyDB"); real English copy covering collections, documents, queries, horizontal scale; no lorem ipsum

## TOKENS
- light: `:root` light-mode tokens; `--primary: #00ed64` (neon MongoDB green); `--secondary: #006cfa` (action blue); `--blue-hover: #3860be`; `--forest-black: #001e2b`; `--green-deep: #00684a` (green accents on light sections); `--white: #ffffff` (text on dark and card surfaces inside dark sections only); `--teal-gray: #b8c4c2` (secondary text on dark); `--cool-gray: #5c6c75` (secondary text on light); `--bg-section-light: #fefefe` (never pure `#ffffff` for page/section backgrounds); `--bg-section-dark: #001e2b`; define `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` + pre-first-paint `localStorage` application + header toggle (`dark_mode`/`light_mode`); light sections shift to elevated teal `#0a3040`, dark sections keep `#001e2b`; text on dark `#ffffff` / `#b8c4c2`
- shape: `--radius-sm: 8px`; `--radius-md: 16px` (cards); `--radius-lg: 24px`; `--radius-pill: 100px` (buttons); teal-tinted shadows `--shadow-sm: rgba(0,30,43,0.08) 0 8px 20px`, `--shadow-md: rgba(0,30,43,0.12) 0 26px 44px`; `--spacing-gap`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; disable transforms and glow pulses under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Source Code Pro` -> `--font-label`; allowed system exceptions: `Georgia` -> `--font-hero`, `system-ui` stack -> `--font-base`
- scale: hero `Georgia` weight 400 up to 96px (`clamp()`), line-height ~1.05; section headlines Georgia 32-48px; labels `Source Code Pro` uppercase 12-13px, letter-spacing 1px-3px; body weight 300, 16-18px, line-height 1.6
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `format_quote`, `check`, chevron, social, menu); no inline `<svg>`, local icon files, or emoji icons

## COMPONENT OVERRIDES
- btn: `--radius-pill` (100px), `min-height: 44px`, `padding: 0 32px`, weight 500; `.btn--primary` (`#00ed64` fill + `#001e2b` text on dark; `#00684a` fill + `#ffffff` text on light; hover subtle `#00ed64` alpha glow), `.btn--outline` (1.5px `#00ed64` on dark / `#00684a` on light), `.btn--ghost` (text link + green underline hover), `.btn-danger` (defined in CSS for both themes)
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md` (16px), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `.card--featured` (forest-black `#001e2b`, `2px solid #00ed64`, neon Source Code Pro badge, `--shadow-md`)
- other: Tailwind or clean custom CSS with strict BEM; signature short `#00ed64` (dark) / `#00684a` (light) underline bar motif per section; FAQ must be an accordion (no modals unless requested); `.input-group` with `aria-live="polite"`

## SECTIONS
- header: sticky translucent/blurred adapting per theme; brand wordmark (e.g., CanopyDB), anchor links, theme toggle pill (`dark_mode`/`light_mode`), mobile Material menu button (`aria-expanded`/`aria-controls`)
- hero: dark teal (`#001e2b`); Source Code Pro kicker ("DOCUMENT DATABASE | BUILT FOR SCALE"); Georgia 96px headline with 1 keyword underlined `#00ed64`; weight-300 subcopy; primary + outline pills; pure CSS soft radial `#00ed64` low-alpha bioluminescent glow behind headline
- features: light section; 3 cards (Material icon in neon-ringed circle, Source Code Pro mini-label, Georgia title, weight-300 description)
- how_it_works: dark teal section; 3 steps `01 / 02 / 03` wide-tracked Source Code Pro connected by thin CSS `#00ed64` pseudo-element line (hidden on mobile), icon, title, copy
- testimonials: light section; 3 quote cards (`format_quote`, weight-300 quote, CSS initials avatar circle, name + role in Source Code Pro small caps)
- pricing: dark teal section; 3 tiers; middle "Most Popular" card elevated (`#001e2b`, 2px `#00ed64`, neon badge, `--shadow-md`); Source Code Pro tier label, Georgia price, `check` list, pill CTA (neon primary on featured)
- faq: light section; 5-6 database Q&As in animated CSS accordion (`grid-template-rows`/height transition, chevron rotating 180deg)
- cta: dark teal with neon glow; Georgia headline, weight-300 subcopy, email `.input-group` + primary pill submit (loading -> success feedback)
- footer: deepest teal (`#00141d`); brand + tagline, 4 link columns (Product, Company, Resources, Legal) in `--secondary` blue (`--blue-hover` on hover), Material social icons, copyright

## DO / DONT
- do: enforce strict accent contrast (`#00ed64` only on dark-teal backgrounds; switch all green accents to `#00684a` on light sections); apply stored theme before first paint
- dont: place `#00ed64` text on white/light backgrounds; use pure `#ffffff` for page or section backgrounds (use `#fefefe`)
