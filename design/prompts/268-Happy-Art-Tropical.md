# THEME: Happy Art Tropical
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cheerful, Tropical, Colorful, Brazilian; Contemporary Happy Art Movement (Playful & Youth) blending Pop Art, Cubism, and Graffiti; vibrant saturated colors, rounded curvy shapes, thick black "sticker outlines", hard offset shadows, repetitive CSS patterns (circles, dots, stripes, hearts).
- brand: Invent a fitting playful creative brand name and wordmark; joyful, youthful English copy (no lorem ipsum).

## TOKENS
- light: `--primary`: `#FF1744` (`--primary-deep`: `#D50030` if needed for AA text), `--secondary`: `#FFD600`, `--accent-blue`: `#00E5FF`, `--accent-pink`: `#FF4081`, `--accent-green`: `#76FF03`, `--accent-orange`: `#FF9100`, `--accent-purple`: `#D500F9`, `--accent-turquoise`: `#1DE9B6`, `--accent-magenta`: `#F50057`, `--accent-cyan`: `#00B8D4`; `--bg-primary`: `#FFF8E1` (warm sunny cream), `--bg-secondary`: `#fefefe` (`#FFFFFF` only for graphic/pattern/icon accents); `--text-primary`: `#1A1A1A`, `--text-secondary`: `#4A4238`, `--text-on-vibrant`: `#000000` (pair `#FFD600`, `#76FF03`, `#FF9100`, `#00E5FF`, `#1DE9B6`, `#00B8D4` with black text; `#FF1744`, `#FF4081`, `#D500F9`, `#F50057` with white text); `--text-success`: `#0B7A3B`, `--text-error`: `#C4001F`; `--border-default`: `#000000`, `--border-error`: `#C4001F`, `--border-success`: `#0B7A3B`.
- dark: `.dark` on `<html>` (`localStorage` + `matchMedia`); `--bg-primary`: `#17102B` (deep tropical-night purple), `--bg-secondary`: `#241A45`, `--text-primary`: `#FFF6DE`, `--text-secondary`: `#CFC3E8`, `--border-default`: `#FFF3C4` (sticker outlines flip to cream), `--shadow-sm`: `3px 3px 0 rgba(0,0,0,0.55)`, `--shadow-md`: `6px 6px 0 rgba(0,0,0,0.6)`.
- shape: `--border-width`: `3px`, `--border-width-strong`: `4px`; `--radius-sm`: `20px`, `--radius-md`: `25px`, `--radius-lg`: `30px`, `--radius-pill`: `999px`; `--shadow-sm`: `3px 3px 0 rgba(0,0,0,0.15)`, `--shadow-md`: `6px 6px 0 rgba(0,0,0,0.2)`; `--spacing-gap`: `1.5rem`; `--z-dropdown`: `100`, `--z-modal`: `1000`, `--z-toast`: `1100`.
- motion: `--transition-fast`: `0.15s cubic-bezier(0.4, 0, 0.2, 1)`, `--transition-normal`: `0.3s cubic-bezier(0.4, 0, 0.2, 1)`, `--ease-standard`: `cubic-bezier(0.4, 0, 0.2, 1)`; gentle float on hero shapes; disabled under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `'Fredoka One', 'Baloo 2', cursive`; `--font-base`: `'Baloo 2', 'Nunito', sans-serif` (Google Fonts `preconnect` + `<link>`).
- scale: Fluid `clamp()` typography across mobile-first breakpoints.
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); decorative circles, dots, stripes, hearts built with pure CSS (`border-radius`, `radial-gradient`, `repeating-linear-gradient`) marked `aria-hidden="true"`.

## COMPONENT OVERRIDES
- btn: `.btn` (`4px solid var(--border-default)`, `--radius-pill`, `--shadow-md`); `.btn--primary` (red), `.btn--secondary` (yellow, black text), `.btn--ghost` (transparent, thick border), `.btn--danger`; hover sticker lift `translate(-2px, -2px)` + larger offset shadow (`8px 8px 0`); active `scale(0.97)` + collapsed shadow.
- card: `.card` (`--bg-secondary`, `4px solid var(--border-default)`, `--radius-lg`, `--shadow-md`); hover `translateY(-2px)` + larger shadow; `:focus-within` border `--accent-blue`; `.card--skeleton` gradient sweep shimmer; `.card--empty` Material Symbol + guidance.
- other: `.input-group` (`box-shadow` focus ring `--accent-blue`, `.is-valid`/`.is-invalid` with icons); `.accordion` (`grid-template-rows: 0fr -> 1fr`, rotating chevron); optional newsletter success modal (`role="dialog"`, `--z-modal`, `close` icon); `aria-live` toast (`--z-toast`). Tailwind allowed only for layout/spacing/responsive utilities; BEM for all custom classes.

## SECTIONS
- header: Sticky; `--font-display` wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon Material Symbol toggle; mobile hamburger dropdown (`--z-dropdown`).
- hero: Full-width CSS `radial-gradient`/`repeating-linear-gradient` dots/stripes background + floating decorative circles/hearts (`aria-hidden`); `h1` display headline; playful subhead; primary + ghost CTAs; trust line/badge.
- features: 3 cards, each a distinct vibrant accent (icon tile, title, description), 3->1 col on mobile.
- how_it_works: 3 steps with vibrant circular numbered badges (thick outlines), title + text, dotted CSS connector line (stacks vertically on mobile).
- testimonials: 3 cards with quote Material Symbol, playful quote, CSS vibrant-gradient initials avatar, Material Symbol star rating (`aria-label`).
- pricing: 3 tiers with playful creative tier names/prices; middle `.pricing-card--featured` ("Most Popular" badge, stronger shadow/scale, vibrant border); `check_circle` feature lists; 1 `.btn` per tier.
- faq: 5-6 questions in button-based ARIA accordion.
- cta: Large vibrant gradient + CSS pattern banner; headline; `.input-group` email capture form with loading -> success/error toast or modal.
- footer: Brand blurb; secondary link columns (Product, Company, Support: About, Contact, Help Center, Privacy Policy, Terms of Service); social Material Symbols (`aria-label`); copyright; `align-items: center` flex columns.

## DO / DONT
- do: Use `-deep` darkened variants (e.g. `--primary-deep: #D50030`) wherever raw vibrant colors fail WCAG AA text contrast; flip sticker outlines to `--border-default: #FFF3C4` in `.dark`; build all patterns via pure CSS gradients.
- dont: Never use pure `#FFFFFF` as page background; never carry brand identity in Tailwind utilities; no inline SVGs, local icon fonts, or emoji as UI icons; no inline CSS/JS; no lorem ipsum.
