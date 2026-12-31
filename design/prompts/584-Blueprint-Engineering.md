# THEME: Blueprint / Engineering
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical precision, white lines on blueprint blue, drafting grid overlays, dimension markers, architectural symbols, semi-circular timeline arcs, flat vector iconography, engineering-draft aesthetics, flat uniform technical lighting
- brand: Invent a fitting fictional precision-engineering product; realistic on-theme English copy; zero lorem ipsum

## TOKENS
- light: "Drafting Paper"; `--primary: #1E5DA2`; `--secondary: #5B9BD5`; `--bg-primary: #EEF3F9`; `--bg-secondary: #FEFEFE`; `--text-primary: #2E4053`; `--text-secondary: #52657A`; `--text-success: #1F7A3D`; `--text-error: #B3261E`; `--border-default: rgba(30, 93, 162, 0.45)`; `--border-error: #B3261E`; `--border-success: #1F7A3D`; `--line-technical: #1E5DA2`; `--grid-line: rgba(30, 93, 162, 0.08)`; `--accent-light: #A8D5FF`; `--btn-primary-bg: #1E5DA2`; `--btn-primary-text: #FFFFFF`; `--btn-secondary-text: #1E5DA2`
- dark: "Classic Blueprint"; `--bg-primary: #1E5DA2`; `--bg-secondary: #17497F`; `--text-primary: #FFFFFF`; `--text-secondary: #C9E4FF` (`#A8D5FF` reserved for large labels/accents only); `--text-success: #9CE8B5`; `--text-error: #FFDAD6`; `--border-default: rgba(255, 255, 255, 0.45)`; `--border-error: #FFDAD6`; `--border-success: #9CE8B5`; `--line-technical: #FFFFFF`; `--grid-line: rgba(255, 255, 255, 0.10)`; `--btn-primary-bg: #FEFEFE`; `--btn-primary-text: #17497F`; `--btn-secondary-text: #FFFFFF`; `localStorage` key `blueprint-theme`; allow 1-line `<head>` theme-init script to prevent FOUC
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 6px`; `--shadow-sm: 0 1px 2px rgba(46, 64, 83, 0.10)` (dark: `0 1px 2px rgba(10, 25, 45, 0.40)`); `--shadow-md: 0 6px 16px rgba(46, 64, 83, 0.14)` (dark: `0 6px 16px rgba(10, 25, 45, 0.50)`); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; sharp corners (2-6px), 1px solid technical borders, max-width ~1200px container
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; fixed full-viewport drafting grid (`repeating-linear-gradient`, minor ~24px, major ~120px, `--grid-line`, `pointer-events: none`) fades in 0->1 (~600ms); `IntersectionObserver` adds `.is-drawn` to trigger CSS `stroke-dasharray`/`stroke-dashoffset` line-drawing; dimension markers fade/slide on scroll; section transitions stagger fade + slight `translateY`; `prefers-reduced-motion` reduces transforms/draws to opacity fades or none

## TYPOGRAPHY & ICONS
- fonts: `--font-technical: 'IBM Plex Mono', monospace` (400-700, Google Fonts) for headings, nav, labels, prices, dimension markers (uppercase, letter-spaced); `--font-base: 'Inter', sans-serif` (400-600, Google Fonts) for body
- scale: fluid `clamp()` typography
- icons: Google Material Symbols (Outlined); glyphs: `architecture`, `straighten`, `square_foot`, `design_services`, `precision_manufacturing`, `grid_on`, `timeline`, `engineering`, `verified`, `check_circle`, `cancel`, `arrow_forward`, `expand_more`, `menu`, `close`, `light_mode`, `dark_mode`, `person`, `star`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (filled), `.btn--secondary` (outlined transparent), `.btn--ghost`, `.btn--danger`; mono uppercase label, sharp corners, 1px solid border; loading swaps in rotating `progress_activity` or CSS spinner
- card: `.card--featured` pricing tier adds dimension-marker "MOST POPULAR" badge, stronger border and elevation
- other: Tailwind Play CDN for layout/spacing; BEM only (`block__element--modifier`); CSS-driven dimension markers (1px lines, pseudo-element arrowheads, mono uppercase labels e.g. "1440 UNITS", "SCALE 1:1", "REV A") and corner crosshairs; `.modal` with backdrop of darkened `--bg-primary` triggered by header CTA and pricing "Request Demo" CTAs

## SECTIONS
- header: sticky; `architecture` icon + mono wordmark; smooth-scroll anchors (Features, How It Works, Testimonials, Pricing, FAQ) with `scroll-margin-top`; theme toggle (`light_mode`/`dark_mode`); `.btn--primary` "Request Demo" (opens modal); mobile `menu`/`close` slide-down panel (`--z-dropdown`)
- hero: 100vh on drafting grid; mono kicker, `--font-technical` `h1`, subhead; `.btn--primary` "Start Building" (scrolls to Pricing) + `.btn--secondary` "View Documentation"; flanking dimension markers, corner crosshairs, decorative animated inline SVG blueprint schematic (isometric structure/bridge/gear) drawing on load
- features: mono kicker, `h2`, dimension-line underline; 3 `.card`s each with Material Symbol inside bordered technical square, mono `h3`, body, small "spec" footer line
- how_it_works: 3 steps with numbered technical badges (`01`/`02`/`03`), icon, `h3`, copy; connected by semi-circular timeline arcs (decorative inline SVG or CSS half-borders) drawing on scroll; collapses to vertical dashed connector on mobile
- testimonials: 3 `.card`s each with `star` icons, quote, avatar (initials in bordered circle or `person` icon), mono name + role
- pricing: 3 blueprint tiers (e.g. DRAFT / BLUEPRINT / FABRICATE); mono name, price, `check_circle` feature list, "Request Demo" CTA opening modal (loading->success); middle `.card--featured` with "MOST POPULAR" dimension-marker badge
- faq: 4-6 accordion items inside bordered technical panel; `<button>` + rotating `expand_more` + labelled answer region
- cta: full-width inverted band (light: `--primary` blue + white text; dark: `#FEFEFE` + blueprint-blue text), `h2`, email `.input-group` + submit (loading->success + `aria-live`)
- footer: multi-column: brand + tagline, Product / Company / Resources columns, Material Symbol social icons, copyright with mono "REV A" version label

## DO / DONT
- do: permit inline SVG (`aria-hidden="true"`, purely presentational) solely for decorative technical drawings (hero schematic, timeline arcs) needing `stroke-dasharray` animation; drive grid, crosshairs, and dimension markers via CSS
- dont: use `#ffffff` as background (use `#FEFEFE`); use inline SVG or local files for functional icons; hardcode hex values inside component classes; mix BEM with non-BEM classes
