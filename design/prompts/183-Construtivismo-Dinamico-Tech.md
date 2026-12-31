# THEME: Dynamic Constructivist Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Agile Innovation; functional, geometry-driven, asymmetric layouts with strong movement, prominent CSS geometric shapes, B&W photo collages over vibrant fills, angular click micro-interactions, fast linear transitions.
- brand: agile software-development startup (speed, iteration, structured innovation); English copy, realistic fictional names/prices/FAQ; `https://picsum.photos` allowed for B&W collage/portraits (`grayscale(1) contrast(1.1)`). Framework exception: raw custom CSS in `style.css` ONLY (no Tailwind, no frameworks, no build tools). Strict BEM + only 3 non-BEM utilities: `.geometric-shape`, `.collage-effect`, `.skewed-section`.

## TOKENS
- light: `--primary: #FF4136; --secondary: #0074D9; --accent-yellow: #FFDC00; --accent-green: #2ECC40; --black: #000000; --dark-gray: #333333; --gray: #AAAAAA; --bg-primary: #fefefe; --bg-secondary: #F2F1ED; --text-primary: #000000; --text-secondary: #333333; --text-success: #187A28; --text-error: #D32F23`; `--border-default`, `--border-error`, `--border-success`. Pairings: Red/Yellow/Green/`#AAAAAA` fills -> black text; Blue fills -> white text; dark surfaces -> `#fefefe` text; `#FFFFFF` reserved for text on dark/colored fills and shape fills; `#FF4136` light-bg text only at >=24px (or >=19px bold).
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #0D0D0D; --bg-secondary: #1A1A1A; --text-primary: #fefefe; --text-secondary: #AAAAAA`; keep `--primary`, `--secondary`, `--accent-yellow` unchanged; borders `#333333`; feedback text `#2ECC40` / `#FF4136`; hard shadows swap to `--dark-gray` or `--primary`.
- shape: `--radius-sm: 0; --radius-md: 2px; --radius-lg: 4px; --shadow-sm: 4px 4px 0 var(--black); --shadow-md: 8px 8px 0 var(--black); --spacing-gap: 1.5rem; --z-dropdown: 1000; --z-modal: 2000; --z-toast: 3000`; `overflow-x: clip` on `body` and skewed/geometric sections; pure-CSS shapes (`clip-path`, borders, `transform`, never SVG).
- motion: `--transition-fast: 120ms linear` (micro-interactions); `--transition-normal: 300ms ease-in-out` (surfaces); `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables skews, transforms, shimmer, smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`: `Oswald` (400/500/600/700, `--font-display`, uppercase, tight tracking, bold for headings/nav/buttons/badges/numerals) + `Inter` or `Roboto` (400/500/600, `--font-base`, body).
- scale: fluid `clamp()` sizing; single hero `h1`; `#FF4136` on light bg >=24px or >=19px bold.
- icons: Google Material Symbols Outlined variable font (`dark_mode`, `light_mode`, `menu`, `close`, `expand_more`, `check`); no inline SVGs, local icons, or emojis.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (red fill, black text), `.btn--secondary` (blue fill, white text), `.btn--ghost` (transparent, 2px currentColor border), `.btn--danger` (red border/fill, distinct in both themes); shell `skewX(-5deg)` with inner `<span>` counter-skewed `skewX(5deg)`, Oswald uppercase, hard offset shadow; hover `translate(2px, -2px)` + shadow growth; active `translate(3px, 3px)` + shadow collapse (`--transition-fast`); focus `outline: 3px solid var(--secondary); outline-offset: 3px`; loading angular rotating square border or Material icon.
- card: `.card`, `.card--feature`, `.card--pricing`, `.card--testimonial`, `.card--featured`; `--bg-secondary`, `2px solid var(--border-default)`, hard shadow, sharp corners; hover `translateY(-2px)` + shadow growth; `:focus-within` border `var(--primary)`; shimmer skeleton + empty state (large Google icon + 1-line text).
- other: `.geometric-shape` (`aria-hidden="true"`, `pointer-events: none`, behind content); `.collage-effect` (overlapping `grayscale(1) contrast(1.1)` photos, polygon `clip-path`, hard offset borders); `.skewed-section` (`skewX(-5deg)` wrapper + counter-skewed `skewX(5deg)` direct text, clipped overflow); `.input-group`/`.input`/`.input--valid`/`.input--invalid`/`.error-text` (2px `--secondary` focus ring); `.faq-item`/`.faq__question`/`.faq__answer` (button + animated height/clip + `expand_more` 180deg); modals explicitly out of scope.

## SECTIONS
- header: sticky `--bg-primary`, `--text-primary`, `border-bottom: 2px solid var(--primary)`; CSS geometric logo + Oswald wordmark; links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; compact CTA; `<768px` collapses to hamburger (`menu`/`close`) dropdown at `--z-dropdown` (`Esc` closes).
- hero: asymmetric split; left: oversized Oswald `h1` with one word on skewed red block, subhead, primary + secondary CTAs, trust row; right: `.collage-effect` B&W picsum photos (`clip-path` polygons) over `.geometric-shape` (red circle, black bar, blue diagonal stripe, yellow square); diagonal red divider band via `.skewed-section`.
- features: heading with skewed accent bar; 3 `.card--feature` cards with Material icon in clipped geometric frame rotating accent color (red, blue, yellow), Oswald title, 2-line desc.
- how_it_works: steps `01 / 02 / 03` as oversized skewed Oswald numerals on colored blocks connected by CSS diagonal lines; icon, title, short copy; staggered asymmetric desktop layout, vertical on mobile.
- testimonials: 3 `.card--testimonial` (B&W grayscale picsum portrait, quote, name, role) arranged as offset collage with geometric accents (never flat equal row on desktop).
- pricing: 3 `.card--pricing` tiers; middle `.card--featured` (2px red border, slight elevation, skewed yellow "MOST POPULAR" badge with black text, `.btn--primary`; others `.btn--ghost`); Material `check` feature lists.
- faq: 5-6 `.faq-item` button accordions in section with geometric background accent.
- cta: full-bleed band with polygon `clip-path` top/bottom edges; vibrant red bg + black Oswald headline + black text in both themes; email-capture form + yellow `.btn` (black text) submit.
- footer: `#0D0D0D` band with light text in both themes; logo mark, columns (Product, Company, Resources), Material social icons, copyright.

## DO / DONT
- do: author raw custom CSS only; counter-skew text inside `.btn` and `.skewed-section`; enforce hard offset shadows and exact fill/text contrast pairings; clip overflow on `body` and skewed sections.
- dont: use Tailwind/libraries/build tools; add any modals; render geometric shapes as SVG; use `#ffffff` as page bg or soft blur shadows; arrange testimonials as a flat equal row on desktop.
