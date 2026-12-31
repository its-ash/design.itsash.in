# THEME: Coastal Mist
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Contemporary Coastal; serene coastal, misty atmosphere, clean typography, generous breathing room, calm and trust; slow gentle motion, airy rhythm, zero hype
- brand: one fictional calm-tech guided breathing & mindfulness platform (e.g., `"Tidewell"`, `"Mistline"`, or `"Seafoam"`); consistent short English sentences; no lorem ipsum

## TOKENS
- light: `--primary: #263C59` (Deep Current); `--secondary: #6D89A6` (Coastal Slate, icons and large text `>= 18px` / `14px` bold only); `--bg-primary: #F2F4F6` (Mist Gray, NEVER `#ffffff`); `--bg-secondary: #FEFEFE`; `--bg-accent: #E6DED4` (Driftwood Pale); `--accent-seafoam: #C8D9E6` (Seafoam Cloud); `--accent-pearl: #AFC3D4` (Ocean Pearl); `--text-primary: #263C59`; `--text-secondary: #52708F` (darkened slate for AA body copy); `--text-on-primary: #F2F4F6`; `--text-success: #3E7C6B` (sea sage); `--text-error: #B4533E` (driftwood terracotta); `--border-default: #AFC3D4`; `--border-success: #3E7C6B`; `--border-error: #B4533E`; `--mist-gradient: linear-gradient(180deg, #C8D9E6 0%, #AFC3D4 45%, #263C59 100%)`
- dark: `"Ocean Night"` via `.dark` and `@media (prefers-color-scheme: dark)` (without `.dark`), `localStorage` key `coastal-mist-theme`; `--bg-primary: #16243A` (never pure black); `--bg-secondary: #1F3350`; `--primary: #C8D9E6`; `--text-on-primary: #16243A`; `--text-primary: #EAF0F5`; `--text-secondary: #AFC3D4`; `--secondary: #8FA9C4`; `--bg-accent: #24334A`; `--border-default: rgba(175,195,212,0.28)`; `--text-success: #7FBFA8`; `--text-error: #E58A76`; `--border-success: #7FBFA8`; `--border-error: #E58A76`
- shape: `--radius-sm: 8px`, `--radius-md: 14px` (default), `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md`, `--shadow-mist: 0 18px 45px rgba(38,60,89,0.25)`; `--spacing-gap`; section padding `>= 96px` desktop / `>= 64px` mobile; container `max-width: ~1140-1200px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; `1px` `--border-default` hairlines
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; calm motion doctrine (`150-400ms`, no bounce/spring, no autoplaying carousels); `prefers-reduced-motion: reduce` disables transforms, scroll-reveals, spinner motion, and smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Manrope` (500-800, `--font-display`) + `Inter` (400-600, `--font-base`)
- scale: body line-height `>= 1.6`, display `1.1-1.2`, uppercase eyebrows `0.08-0.12em` tracking; hero light-to-mid zone uses `--text-primary`, lower navy band switches to `#EAF0F5` on `#263C59` (add subtle scrim if ambiguous)
- icons: Google Material Symbols Rounded (`waves`/`air`, `self_improvement`, `check`, `grade`, `expand_more`, `arrow_forward`, `dark_mode`/`light_mode`, `close`, menu, socials); no inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary` (ghost), `.btn--light` (for dark zones), `.btn--danger` (if added); `--radius-md`, weight 600, active `scale(0.97)`
- card: `.card` with `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `.card--featured` uses `--shadow-mist`
- other: Tailwind CSS Play CDN for flex/spacing/responsive utilities + `style.css` for all components/tokens (arbitrary CSS var utilities like `bg-[var(--bg-primary)]`, NO hardcoded Tailwind palette colors, NO inline Tailwind config `<script>`); BEM classes (`.container`, `.section`, `.btn`, `.card`, `.card--featured`, `.input-group`, `.badge`, `.accordion-item`, `.theme-toggle`, `.skeleton`); photos get `filter: saturate(0.9) blur(0.2px)` + mist overlay `linear-gradient(180deg, rgba(200,217,230,0.28), rgba(38,60,89,0.38))`; blurred radial mist washes on decorative elements only

## SECTIONS
- header: sticky translucent `--bg-primary` with backdrop blur + `--border-default` bottom hairline; logo (`waves`/`air` + wordmark), links (Features, How It Works, Testimonials, Pricing, FAQ), `.theme-toggle`, primary CTA; mobile menu dropdown (`--z-dropdown`)
- hero: `--mist-gradient` background, blurred decorative mist shapes, optional visual (`saturate(0.9) blur(0.2px)` + mist overlay); uppercase eyebrow, `h1`, subheadline, primary + ghost CTA, trust row (star rating + social proof), optional bottom scroll cue in `#EAF0F5`
- features: heading + 1-line intro; 3 `.card`s with seafoam circle icon chips (`air`, `waves`, `self_improvement`), title, 2-3 sentence copy
- how_it_works: on `--bg-accent` (Driftwood Pale) band; steps `01`/`02`/`03` with number badge, Material Symbol, title, description, visual connecting rail on desktop
- testimonials: 3 quote cards with `grade` stars, quote, name + role, CSS monogram avatar (initials, seafoam circle + deep navy text, no external avatar images)
- pricing: 3 tiers; middle `.card--featured` (`--shadow-mist`, distinct border/header band, `"Most popular"` `.badge`, `.btn--primary`; others ghost); CTA clicks show loading->success feedback (or optional plan-details modal)
- faq: 5-6 product Q&As in `.accordion-item`s with `expand_more` chevron rotating 180deg
- cta: full-width band on `--primary` (light) / lifted ocean surface (dark) with `#EAF0F5` text, blurred mist shapes, `.input-group` + `.btn--light`
- footer: `--border-default` top hairline, logo + tagline, 4 link columns (Product, Company, Resources, Legal), Material social icons (`aria-label`), copyright

## DO / DONT
- do: use `coastal-mist-theme` `localStorage` key; darken `#6D89A6` to `#52708F` for body AA compliance; split hero text contrast between light top and navy bottom; set `scroll-margin-top` for sticky header
- dont: use `#ffffff` or pure black `#000000`; hardcode Tailwind palette colors or add inline Tailwind config scripts; use external testimonial avatars, autoplaying carousels, bounce easing, or blur on text/interactive elements
