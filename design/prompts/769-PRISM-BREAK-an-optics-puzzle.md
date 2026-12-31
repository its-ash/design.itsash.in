# THEME: PRISM BREAK - an optics puzzle
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary interactive optics-puzzle game; refracted light, crisp geometry, glassy soft-blue surfaces, warm gold "light beam" accent, generous border radius, playful hover micro-interactions (Transitions, Transforms, Border Radius)
- brand: PRISM BREAK - an optics puzzle; authored English copy themed to the game (e.g. "Bend light. Break every rule.", "True Refraction Physics", "120 Handcrafted Puzzles", "Level Editor & Sandbox"; tiers Beam / Prism / Spectrum); no lorem ipsum, TBD, or TODO

## TOKENS
- light: base/default (`color-scheme: light`): `--bg-primary: #e8eef8` (never `#ffffff`); `--bg-secondary: #fefefe`; `--primary: #0a0c12`; `--secondary: #c8d2e0`; `--text-primary: #0a0c12`; `--text-secondary: #3f4a5f` (darkened from `#7a8aa0`); `--accent: #ffd98a`; `--accent-ink: #0a0c12`; `--text-success: #1e7a46`; `--text-error: #c72c2c`; `--border-default: #c8d2e0`; `--border-success: #1e7a46`; `--border-error: #c72c2c`
- dark: `.dark` on `<html>` + guarded `@media (prefers-color-scheme: dark)` (`color-scheme: dark`; `localStorage` -> `prefers-color-scheme` -> Light, applied pre-paint): `--bg-primary: #0a0c12`; `--bg-secondary: #1c2230`; `--primary: #e8eef8`; `--secondary: #7a8aa0`; `--text-primary: #e8eef8`; `--text-secondary: #c8d2e0`; `--accent: #ffd98a`; `--accent-ink: #0a0c12`; `--text-success: #57c58a`; `--text-error: #ff7a7a`; `--border-default: #2b3444`; `--border-success: #57c58a`; `--border-error: #ff7a7a`
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` tinted `rgba(10,12,18,...)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; playful hover transforms on buttons, cards, nav links, steps, badges, footer links; slow float on pure-CSS hero prism shapes; optional progressive-enhancement IntersectionObserver reveal; `prefers-reduced-motion: reduce` disables transforms, beam-sweeps, floats, shimmer, auto-scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display`: Space Grotesk (500/700); `--font-base`: Inter (400/500/600)
- scale: body >=16px, line-height >=1.5, fluid `clamp()`, `scroll-margin-top` on sections
- icons: Google Material Symbols Rounded (FILL/wght axes): `change_history` (rotated prism mark), `flare`, `blur_on`, `extension`, `auto_fix_high`, `check`, `close`, `arrow_forward`, `expand_more`, `format_quote`, `star`, `menu`, `light_mode`, `dark_mode`, `progress_activity`, `mail`, `error`, `play_arrow`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost`, `.btn--danger` (distinct in both themes); hover gold "beam-sweep" (`::after` gradient `--secondary -> --accent` translating across) + brightness/shadow shift; `:focus-visible` `--accent` `box-shadow` ring + offset; active `scale(0.97)`; `.is-loading` rotating `progress_activity` icon without dimension change; `.btn--success` / `.btn--error`
- card: `.card` + `.feature-card`, `.step-card`, `.testimonial-card`, `.pricing-card`, `.card--empty`; hover `translateY(-4px)` + `--shadow-md` + gold accent edge or facet-shine pseudo-element (feature icons also `rotate(-6deg) scale(1.08)`); focus-within `--accent` border; `.skeleton` shimmer (testimonials ~800ms load, modal poster ~1s load)
- other: Tailwind CDN for layout primitives only + `@layer components` BEM in `style.css`; `.input-group` (`.input-group__error`, `aria-invalid`, `aria-describedby`); `.modal` `#demo-modal` (animated fade + `scale(0.95->1)`, dimmed/blurred backdrop, permitted poster `https://picsum.photos/seed/prism-break/960/540.jpg` with ~1s `.skeleton`); `.toast` fixed bottom `--z-toast`, slide-up, success/error variants, auto-dismiss + close button

## SECTIONS
- header: sticky nav (gains `--shadow-sm` on scroll); rotated `change_history` prism logo + "PRISM BREAK" wordmark; anchor links (Features, How It Works, Testimonials, Pricing, FAQ) with center-out gold->blue gradient underline on hover; theme toggle (`light_mode`/`dark_mode`, `aria-pressed`); mobile `menu` button dropdown (`--z-dropdown`, `aria-expanded`, `aria-controls`, closes on link/`Esc`)
- hero: centered full-width flex column; eyebrow badge ("An optics puzzle, 2025"), `<h1>` with gradient-clipped text (`--secondary -> --accent`), tagline, `.btn--primary` "Play the Demo" (opens `#demo-modal`) + `.btn--ghost` "Explore Levels" (smooth-scrolls to Features); 2-3 pure-CSS decorative prism shapes (rotated rounded triangles/squares, subtle gradients, `position: absolute`, `pointer-events: none`, `aria-hidden="true"`, slow float)
- features: 3 `.feature-card` items in wrapping flex row (`flex: 1 1 300px`); icons `flare`, `extension`, `auto_fix_high`; title, 2-3 line copy; hover elevation + icon rotate/scale
- how_it_works: 3 `.step-card` stages with numbered gold badges (`--accent` bg + `--accent-ink` text), icons, titles, copy, joined by horizontal beam line pseudo-element on desktop (stacks on mobile); hover scales badge and brightens connector
- testimonials: 3 `.testimonial-card` items: `format_quote` icon, 5 `star` icons in `--accent` + `aria-label` rating text, quote, CSS initials avatar circle (no external images); JS applies `.skeleton` for ~800ms on load then reveals (`aria-busy`, polite announcement)
- pricing: 3 tiers: Beam (Free), Prism (recommended), Spectrum (studio); Monthly/Yearly segmented toggle (2 buttons with `aria-pressed`, `data-monthly`/`data-yearly`, `aria-live="polite"` savings announcement e.g. "Yearly billing selected - save 20%"); Prism gets gold "Most Popular" badge (`--accent`/`--accent-ink`), `--accent` border, modest desktop scale-up, `.btn--primary`; others `.btn--ghost`; `check` feature lists
- faq: 6 authored Q&As (gameplay, platforms, difficulty, accessibility, level editor, refunds); `<button aria-expanded aria-controls>` + `grid-template-rows: 0fr -> 1fr` panel + 180deg `expand_more` chevron
- cta: gradient "beam" panel, `<h2>`, supporting copy, `.input-group` email form; invalid focuses input; valid -> `.is-loading` ~1.2s -> `.btn--success` ("You're on the list") + success `.toast` + `aria-live="polite"`
- footer: gold->blue gradient top border beam; heading row + 3-4 flex-wrap columns (`<h3>` Game, Company, Support, Community) with section anchors or `href="#"`; bottom bar copyright + small print

## DO / DONT
- do: use Flexbox exclusively (`flex-wrap` + `flex-basis` e.g. `1 1 300px`); apply hover effects across all buttons, cards, nav links, steps, badges, footer links; resolve `.dark` pre-paint; organize `style.css` Tokens -> Base/Reset -> Components -> Sections -> Utilities -> Dark Mode -> Reduced Motion
- dont: do NOT use CSS Grid for layout (`grid-template-rows` is for FAQ panel collapse only); never use `#ffffff`; never use `#7a8aa0` as light-mode text on light backgrounds; no external resources beyond Google Fonts, Material Symbols, Tailwind CDN, and the single modal `picsum.photos` poster
