# THEME: Pointillism / Stipple Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neo-Impressionist pointillism and stipple art; warm paper surfaces, multi-color radial dot fields, dotted borders, stipple halos instead of drop shadows, dissolving dot dividers, subtle paper grain
- brand: *Stipple*, a fictional browser-based design tool converting photographs into pointillist/stipple art via an adaptive dot engine (targeted at designers, illustrators, art directors); all English copy, zero lorem ipsum

## TOKENS
- light: `--primary: #2E5090` (Stipple Blue), `--secondary: #C0392B` (Stipple Red), `--bg-primary: #FAF8F0` (Warm White; `#ffffff` forbidden, `#fefefe` max), `--bg-secondary: #F5F0E0` (Soft Cream), `--text-primary: #1A1A1A` (Ink Black), `--text-secondary: #5F6D6E` (deepened Warm Grey; raw `#7F8C8D` decorative only), `--text-success: #18703F` (deepened Stipple Green; raw `#27AE60` icon/decor only), `--text-error: #C0392B`, `--border-default: rgba(26,26,26,0.4)`, `--border-error: rgba(192,57,43,0.6)`, `--border-success: rgba(24,112,63,0.6)`; decorative `--accent-yellow: #F1C40F` (dots & stars only, never text on light), `--accent-green: #27AE60`, `--accent-grey: #7F8C8D`; dot tokens `--dot-ink: rgba(26,26,26,0.55)`, `--dot-blue: rgba(46,80,144,0.5)`, `--dot-red: rgba(192,57,43,0.45)`, `--dot-yellow: rgba(241,196,15,0.55)`, `--dot-green: rgba(39,174,96,0.45)`
- dark: via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>` (`localStorage` key `stipple-theme`): `--bg-primary: #1A1A1A`, `--bg-secondary: #262420`, `--text-primary: #FAF8F0`, `--text-secondary: #B7BDC0`, `--primary: #8FA8DC`, `--secondary: #E67E73`, `--text-success: #4CD487`, `--text-error: #E67E73`, `--border-default: rgba(250,248,240,0.35)`; all `--dot-*` tokens flip to warm-white/soft-cream dots at reduced opacity
- shape: `--radius-sm: 4px`, `--radius-md: 12px`, `--radius-lg: 24px`; `--shadow-sm` and `--shadow-md` defined, yet `box-shadow` stays `none` on all surfaces (elevation via stipple halos: pseudo-element radial dot fields faded with `mask-image`); `--spacing-gap: 1.5rem`, `--spacing-section: clamp(4rem, 10vw, 8rem)`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; hover dot drifts/density shifts (200-600ms) and `IntersectionObserver` `.is-visible` coalesce reveals wrapped in `@media (prefers-reduced-motion: no-preference)`; under reduced motion keep only fades <= 200ms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Source Serif Pro` (400/600/700/900, `--font-base`, global voice) and `Inter` (400/500/600, `--font-ui`, restricted to nav links, buttons, badges, form labels, pricing figures)
- scale: body `line-height: 1.8`, `letter-spacing: 0.03em`; headings `line-height: 1.2-1.3`, fluid `clamp()` sizing
- icons: Google Material Symbols Rounded (`grain`, `palette`, `download`, `upload`, `auto_awesome`, `share`, `format_quote`, `star`, `check`, `check_circle`, `error`, `expand_more`, `arrow_downward`, `close`, `dark_mode`, `light_mode`); exception: ONE hidden inline `<svg>` containing single `feTurbulence` grain filter (`id="grain"`) solely for fixed full-page overlay (`0.04-0.08` opacity, `pointer-events: none`)

## COMPONENT OVERRIDES
- btn: `--font-ui`, hover fades fine dot texture into fill, focus `outline: 2px dotted var(--primary); outline-offset: 3px`, loading rotating dotted-ring spinner (`border: 2px dotted; border-radius: 50%`), success/error `check_circle`/`error`, `.btn--danger` Stipple Red
- card: `--bg-secondary`, `--radius-lg`, `2px dotted var(--border-default)`, low-opacity stipple overlay pseudo-element, hover `translateY(-2px)` + stronger stipple halo + dot-overlay density animation; `.card--skeleton` drifting dot-field shimmer
- other: `.dots-fine` (`1px`/`8px`), `.dots-medium` (`1.5px`/`12px`), `.dots-coarse` (`2px`/`18px`) with staggered `background-position`; dot dividers (coarse dissolving to fine radial-gradients); `.input-group` dotted focus ring and valid/invalid dotted borders; `.modal` ink-tinted overlay + CSS pointillist composition; `.accordion` native `<details>/<summary>` with `expand_more` rotating 180deg and dotted dividers

## SECTIONS
- header: Sticky Warm White translucent with `.dots-fine`, `--z-dropdown`; CSS dotted-circle mark + "Stipple" wordmark (`Source Serif Pro` 700), anchor links with dotted-underline hover, theme toggle (`stipple-theme`), compact `.btn--primary` "Start free"; mobile hides anchor links, keeps logo, toggle, CTA
- hero: ~90vh flex-centered; pointillist multi-color dot gradient densening toward corners and clean behind text; dotted-pill eyebrow ("A Neo-Impressionist design tool"), fluid H1, subcopy, primary CTA ("Dot your first photo") + ghost CTA ("See the gallery" opening `.modal`), dotted scroll cue with `arrow_downward`
- features: Kicker + H2 + intro + 3 `.card`s ("Adaptive Dot Engine" `grain`, "Living Palettes" `palette`, "Museum-Grade Export" `download`), dotted-ring icon badges, `Source Serif Pro` titles, dotted-underline "Learn more" links
- how_it_works: 01 Upload (`upload`), 02 Dotify (`auto_awesome`), 03 Export & Share (`share`) in flex row connected by dotted pseudo-element trails between dotted number badges (vertical on mobile)
- testimonials: 3 cards: `format_quote` (Stipple Blue), italic `Source Serif Pro` quote, five `star` icons (`--accent-yellow`), stippled-circle initials avatar, realistic illustrator / gallery curator / brand director
- pricing: "Sketch" $0, "Studio" $12/mo (featured: denser dotted frame, stronger halo, dotted "Most popular" badge), "Atelier" $29/mo; `check` icons (`--text-success`); ghost/primary/ghost CTAs; optional `aria-pressed` billing toggle with `aria-live`
- faq: 5-6 native `<details>/<summary>` items (stippling basics, formats, commercial use, performance, refunds, dark mode)
- cta: Full-width dense pointillist "sunrise" dot gradient (yellow/red/blue), H2, supporting line, email `.input-group` (loading -> "You're on the list" / error), consent microcopy
- footer: Ink-black band (`#1A1A1A` light / deepened ink dark) with Warm White text; columns: brand (logo, tagline, social Material icons in dotted circles), Product, Company, Support; bottom copyright, Privacy, Terms, sign-off; dotted-underline hover links

## DO / DONT
- do: Use Tailwind Play CDN (layout utilities only) or `@layer`/`@apply` with strict BEM; include skip-link first, `aria-labelledby` on sections, `aria-live` for theme & form state
- dont: No `#ffffff`; no `box-shadow` on surfaces (use stipple halos); no solid `hr` or solid borders (dotted only); no smooth `linear-gradient` washes; no `#7F8C8D`, `#27AE60`, or `#F1C40F` as text on light backgrounds; no external images
