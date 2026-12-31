# THEME: Chalkboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Hand-drawn, educational, textured, nostalgic classroom board; deep green/slate surface, chalk-white handwritten text, 2px dashed hand-drawn borders, wobble sketch radii, chalk-dust texture, eraser smudges, pastel chalk colors; **Dark-only** (no light theme, no theme toggle).
- brand: Fictional interactive online learning platform (e.g. **Chalkboard Academy**); warm, teacherly, nostalgic English copy.

## TOKENS
- light: none (explicit dark-only exception: do NOT build a light palette, theme toggle, or `localStorage` persistence; keep all colors in `:root` variables so theming stays decoupled).
- dark: `--bg-primary: #2D4A3E` (Chalkboard Green); `--bg-secondary: #1A1A2E` (Deep Slate); `--text-primary: #F5F5DC` (Chalk White); `--text-secondary: rgba(245, 245, 220, 0.75)` (>=4.5:1); `--primary: #FFF59D` (Pastel Chalk Yellow); `--secondary: #81D4FA` (Chalk Blue); `--accent-yellow: #FFF59D`; `--accent-pink: #F48FB1`; `--accent-blue: #81D4FA`; `--accent-orange: #FFAB91`; `--text-success: #B9F6CA`; `--text-error: #EF9A9A`; `--border-default: rgba(245, 245, 220, 0.45)`; `--border-error: rgba(239, 154, 154, 0.7)`; `--border-success: rgba(185, 246, 202, 0.7)`; never `#ffffff` (`#F5F5DC` or `#fefefe`); dark slate `#1A1A2E` text on yellow `--primary` fills; pastel accents only for icons, borders, and large display text.
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px` + wobble sketch radius `255px 15px 225px 15px / 15px 225px 15px 255px` on buttons, cards, badges, inputs; 2px dashed chalk borders; `--shadow-sm`, `--shadow-md` (soft dark + faint chalk glow); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; chalk dust drift keyframes; `prefers-reduced-motion` disables dust particles, transforms, and smooth scrolling.

## TYPOGRAPHY & ICONS
- fonts: **Caveat** (600/700, `cursive, sans-serif`) on `--font-heading`; **Patrick Hand** (400, `cursive, sans-serif`) on `--font-base`.
- scale: fluid `clamp()` typography.
- icons: Google Material Symbols (Rounded variant); glyphs: `school`, `menu`, `close`, `check`, `star`, `format_quote`, `arrow_forward`, `help`, `mail`, `groups`, `insights`, `cast_for_education`, `error`, `check_circle`, `progress_activity`, `add`/`expand_more`. Explicit exception: ONE hidden inline `<svg>` in `index.html` defining `<filter id="chalk-texture">` (`feTurbulence` + `feDisplacementMap`), applied via `filter: url(#chalk-texture)` ONLY to decorative elements (chalk frames, dividers, badges, doodles), never body copy or icons.

## COMPONENT OVERRIDES
- btn: `.btn` (2px dashed chalk border, wobble radius, Caveat label); `.btn--primary` (`#FFF59D` fill + `#1A1A2E` text); `.btn--ghost` (transparent, chalk border/text); `.btn--danger` (pastel red border/text); focus `box-shadow` ring using `--accent-yellow`; `.btn--loading` spinner or rotating `progress_activity`; `.btn--success` / `.btn--error`.
- card: `.card` (`--bg-secondary` or transparent, 2px dashed chalk border, wobble radius, `--shadow-sm`); hover `translateY(-2px)` + glow shift; focus-within brightens chalk border; chalk-toned `.is-skeleton` shimmer.
- other: Tailwind Play CDN for layout/spacing/responsive + strict BEM (`.chalk-frame`, `.faq__trigger`, `.chalk-dust__particle`, `.input-group__error`, `.pricing-card--featured`); signature effects: chalk glow `text-shadow: 0 0 3px rgba(255, 255, 255, 0.3)` on headings/display, board grain (`feTurbulence` data-URI or layered gradients), eraser smudges (blurred lighter radial-gradient patches), `aria-hidden` drifting chalk dust dots, dashed chalk underlines and border/pseudo-element arrows/stars; optional Demo Modal from Hero (`--bg-secondary` backdrop, `--z-modal`, `close` icon, focus trap, `Esc`/backdrop close); FAQ `<button>` accordion with rotating 180deg `add`/`expand_more` and `grid-template-rows`/`max-height` transition.

## SECTIONS
- header: sticky translucent `--bg-secondary` with blur; Caveat wordmark; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); CTA; mobile hamburger (`menu`/`close`, `--z-dropdown`); `scroll-margin-top`.
- hero: full-viewport board; Caveat `<h1>` with chalk glow + dashed chalk underline; `--text-secondary` subheadline; `.btn--primary` "Get Started" + `.btn--ghost` "See How It Works"; hand-drawn CSS arrow doodle pointing at primary CTA; drifting chalk dust particles.
- features: 3 cards (1-col -> 3-col `>=768px`); Material icons tinted in rotating pastel accents (yellow, pink, blue), Caveat `<h3>`, body copy.
- how_it_works: 3 steps with chalk-circled Caveat numbers (wobble-radius circles), Material icon per step, dashed chalk connector line (horizontal desktop, vertical mobile).
- testimonials: 3 quote cards, rotating pastel accents; `format_quote` icon, 5 `star` icons in `--accent-yellow`, name + role; eraser-smudge section background variation.
- pricing: 3 classroom-flavored tiers ("Student" free, "Star Student" featured, "Faculty"); middle featured with hand-drawn "Most Popular" badge, thicker/double dashed accent border, slight elevation/scale, `.btn--primary` (others `.btn--ghost`); Caveat price, `check` feature rows, chalk-note guarantee line.
- faq: 5-6 button accordion items with answers in `--text-secondary`.
- cta: `--bg-secondary` panel inside sketch-filtered `.chalk-frame`; headline + email `.input-group` (44px min height, dashed border, wobble radius, dark translucent fill) -> loading -> "You're on the list!" + `check_circle` (`aria-live`) + toast at `--z-toast`.
- footer: `--bg-secondary`, stacks on mobile; brand + one-liner, Product/Company/Support columns (About, Contact, Privacy, Terms), Material social icons, copyright; links in `--text-secondary` brightening with glow on hover.

## DO / DONT
- do: apply `filter: url(#chalk-texture)` only to decorative chalk frames, dividers, badges, and doodles; pair pastel colors with icons/labels; use Rounded Material Symbols.
- dont: build a light theme, theme toggle, or `localStorage` persistence; apply `#chalk-texture` filter to body copy; use `#ffffff` or small pastel text; use inline SVG illustrations or replace Material Symbols with SVGs.
