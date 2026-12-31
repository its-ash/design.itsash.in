# THEME: Vibrant Educational Flat Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful & Youth e-learning; 2026+ Dynamic Learning; engaging, interactive, modern, vibrant, clear, structured, accessible; flat UI with CSS+icon illustrations, vibrant category colors (electric blue & sun yellow emphasis), progress-feedback micro-interactions, smooth functional transitions
- brand: invented coherent e-learning platform name; original English copy for all headlines, descriptions, 3 testimonials, 3 pricing tiers, 5-6 FAQ Q&As, footer links; zero lorem ipsum

## TOKENS
- light: default presentation (light-mode-only source); `--primary: #007BFF` (Electric Blue); `--primary-deep: #0066CC` (AA-compliant for small text/links on light); `--accent-yellow: #FFD700` (Sun Yellow); `--accent-green: #2ECC40` (Emerald Green); `--secondary: #FF8C00` (Vibrant Orange); `--accent-purple: #9370DB` (Soft Purple); `--accent-pink: #FF00CC` (Shock Pink); `--bg-primary: #FEFEFE` (never `#FFFFFF` for page/section bg; `#FFFFFF` reserved for card fills/text-on-color); `--bg-secondary: #F5F5F5`; `--text-primary: #333333`; `--text-secondary: #5B5B66`; `--text-success: #1E8E3E`; `--text-error: #D93025`; `--border-default: #E3E3E8`; `--border-success: #2ECC40`; `--border-error: #D93025`; contrast rules: never `#FFD700`/`#2ECC40` as light-bg text (fills/borders only with `#333333` text, or `--text-success`); blue/orange/purple fills pair with white bold/large text
- dark: full dark mode required via `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #0F1522`; `--bg-secondary: #1A2233`; `--text-primary: #F5F7FA`; `--text-secondary: #AEB6C6`; `--primary: #4D9FFF`; `--primary-deep: #8ABAFF`; `--accent-green: #3DDC84`; `--secondary: #FFA940`; `--accent-purple: #B39DDB`; `--accent-pink: #FF6BD6`; `--border-default: #2B3550`; `--text-success: #5BD68A`; `--text-error: #FF8A80`; offset shadows `rgba(0,0,0,0.45)`; fixed category chips (`#FFD700`, `#FF8C00`) keep `#333333` text in both modes
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--radius-pill: 999px`; baseline `border: none; box-shadow: none`; zero-blur solid offset hover/focus shadows `--shadow-sm: 4px 4px 0 rgba(51,51,51,0.10)`, `--shadow-md: 6px 6px 0 rgba(51,51,51,0.16)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; container `~1200px`
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: 0.3s ease-in-out`; `--ease-standard: ease-in-out`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: "Roboto", sans-serif` (weights 400, 500, 700, 900) + one playful display font `--font-display` (e.g. `"Fredoka"` or `"Baloo 2"`) for headings
- scale: fluid `clamp()` typography
- icons: Google Material Symbols Rounded (`FILL 1`); zero raw inline SVGs or local icon files; "animated vector illustrations" built strictly as CSS-animated compositions of Material Symbols + pure CSS shapes (circles, blobs, bars); loading uses `progress_activity`; form valid/invalid uses `check_circle`/`error`; pricing uses `check_circle`/`cancel`; theme toggle `dark_mode`/`light_mode`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-ghost`, `.btn-danger`; pill radius; hover brightness shift and/or `--shadow-sm`; focus 3px solid `--primary` (yellow in dark mode) with offset; active `scale(0.97)`
- card: flat baseline (`border: none; box-shadow: none`), `#FEFEFE` or `--bg-secondary` fill, category-coded top bar or icon chip; hover `translateY(-2px)` + solid offset shadow + accent-color shift; `.course-card-flat` includes `@keyframes` shimmer skeleton; empty state uses Material Symbol + guidance text
- other: clean hand-written CSS (no framework), kebab-case classes including mandatory `.course-card-flat`, `.animated-illustration`, `.progress-bar-flat`, plus `.feature-card-flat`, `.pricing-card-flat`, `.testimonial-card-flat`, `.input-group`, `.btn`, and state classes `.is-loading`, `.is-visible`, `.is-open`, `.is-error`, `.is-success`; `.progress-bar-flat` animates fill when scrolled into view

## SECTIONS
- header: sticky; Material Symbol + wordmark logo, anchor links (`scroll-margin-top`), theme toggle (`aria-label="Toggle dark mode"`), compact CTA; mobile hamburger -> dropdown at `--z-dropdown`
- hero: left: eyebrow badge, `H1` with accent-colored highlighted words, subheadline, primary CTA ("Start Learning Free") + secondary CTA, trust/stats row; right: `.animated-illustration` CSS-composed scene of floating `.course-card-flat` elements (color-coded Material Symbol, course title, animating `.progress-bar-flat`) + flat geometric palette shapes
- features: 3 `.feature-card-flat` cards; Material Symbol icon chips in category colors (blue/yellow/green or orange/purple/pink), title, description; staggered scroll-reveal
- how_it_works: 3 numbered steps (01/02/03) linked by a `.progress-bar-flat` track filling sequentially via `IntersectionObserver` on scroll; icon, title, short text; vertical column on mobile
- testimonials: 3 `.testimonial-card-flat` cards; CSS-circle initial avatars on category colors, name, role, 5 filled `star` Material Symbols (`aria-label` e.g. "Rated 5 out of 5 stars"), quote
- pricing: 3 `.pricing-card-flat` tiers; middle highlighted "Most Popular"; Monthly/Annual `role="switch"` (`aria-checked`) toggle updating prices via CSS transition; `check_circle`/`cancel` feature icons; 1 CTA per tier
- faq: 5-6 single-open-at-a-time accordion items (`<button aria-expanded>`, `role="region"`, 180deg chevron rotation)
- cta: full-bleed vibrant primary blue band, white bold text, yellow accents, headline, email-capture `.input-group` (loading -> success/error, never `alert()`)
- footer: grouped secondary link columns (Platform, Company, Support, Legal), Material Symbol social links, brand recap, dynamic copyright year

## DO / DONT
- do: include and meaningfully use `.course-card-flat`, `.animated-illustration`, `.progress-bar-flat`; keep kebab-case + `.is-*` naming consistent; pair `#FFD700`/`#2ECC40` fills with `#333333` text
- dont: use `#FFFFFF` for page/section backgrounds, inline SVGs for illustrations, blurry drop shadows, `alert()`, or `#FFD700`/`#2ECC40` as light-mode text
