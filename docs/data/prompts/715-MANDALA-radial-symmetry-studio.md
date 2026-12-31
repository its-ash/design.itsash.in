# THEME: MANDALA: Radial Symmetry Studio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary Glassmorphism, Artistic/Creative; radial symmetry with concentric rings, centered compositions, circular glow badges, translucent glass panels over luminous indigo/periwinkle aurora fields; CSS stack: hand-authored custom CSS (zero-build 3-file deliverable, no Tailwind or framework CDNs).
- brand: Mandala (fictional radial-symmetry design studio); serene, precise, poetic-minimal English studio copy, no lorem ipsum; default mode: Light (Dark mandatory); `localStorage` persisted, `.dark`/`.light` class on `<html>`.

## TOKENS
- light: `:root`; `--primary: #1d2140`; `--text-on-primary: #c9cdea`; `--secondary: #7f84ad` (never body text in Light mode, fails AA on `#e9ecf7`); `--bg-primary: #e9ecf7` (never pure white; near-white `#fefefe`); `--bg-secondary: rgba(254,254,254,0.55)` (glass); `--text-primary: #171a2b`; `--text-secondary: #4a4f78`; `--text-success: #1e6f4f`; `--text-error: #b3261e`; `--border-default: rgba(23,26,43,0.14)`; `--border-success: #1e6f4f`; `--border-error: #b3261e`; `--glass-border: rgba(127,132,173,0.35)`; `--glow-primary: rgba(127,132,173,0.35)`; `--bg-inverse: #171a2b` (footer); `--focus-ring: #1d2140`; theme-tuned `--shadow-sm`/`--shadow-md` and `--gradient-text` stop pair.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (identical blocks); `--primary: #c9cdea`; `--text-on-primary: #141628`; `--secondary: #7f84ad`; `--bg-primary: #0d0e1c`; `--bg-secondary: rgba(20,22,40,0.55)`; `--text-primary: #c9cdea`; `--text-secondary: #7f84ad`; `--text-success: #63d6a5`; `--text-error: #f28b82`; `--border-default: rgba(201,205,234,0.16)`; `--border-success: #63d6a5`; `--border-error: #f28b82`; `--glass-border: rgba(201,205,234,0.18)`; `--glow-primary: rgba(201,205,234,0.16)`; `--bg-inverse: #141628`; `--focus-ring: #c9cdea`.
- shape: `--radius-pill: 999px`; `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--spacing-gap: 1.5rem`; `--z-header: 30`; plus `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; mandala ring rotates 60-90s linear infinite; `prefers-reduced-motion: reduce` disables rotation, shimmer, transforms, and smooth scrolling (instant opacity changes only).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Fraunces` (`--font-display`) and `Inter` (`--font-base`).
- scale: H1 `clamp(2.6rem, 6vw, 4.5rem)`; `scroll-padding-top` for sticky header offset.
- icons: Google Material Symbols (`Material Symbols Rounded`); glyphs: `flare`, `dark_mode`, `light_mode`, `arrow_forward`, `filter_center_focus`, `blur_on`, `auto_awesome`, `format_quote`, `star`, `star_half`, `check`, `expand_more`, `check_circle`, `error`, `alternate_email`, `rss_feed`, `link`, `arrow_upward`.

## COMPONENT OVERRIDES
- btn: pill radius, weight 600; hover gated behind `@media (hover: hover) and (pointer: fine)`; `:focus-visible` 2px outline + soft glow shadow; `.is-loading` CSS-only conic-gradient pseudo-element spinner (label dims to 0.35 opacity); `.btn--danger` distinct in both themes.
- card: glass surface `background: var(--bg-secondary)` (>=0.5 alpha), `backdrop-filter: blur(18px) saturate(140%)` (`-webkit-` prefix), `1px solid var(--glass-border)` + inset top highlight; `@supports not (backdrop-filter...)` raises bg alpha to `0.92`; hover `translateY(-2px)` + glow; `.skeleton` linear-gradient shimmer utility (no empty state needed).
- other: Fixed background aurora layer (pseudo-element, 3-4 blurred radial-gradient orbs, `filter: blur(80px+)` in `#c9cdea`, `#7f84ad`, `#1d2140` alphas); pure-CSS mandala ring (`repeating-conic-gradient` + `repeating-radial-gradient` masked with radial-gradient `mask`, rotating 60-90s); gradient H1/H2 (`background-clip: text` inside `@supports` with solid `--text-primary` fallback); never apply `filter` to ancestors of glass elements (breaks `backdrop-filter`).

## SECTIONS
- header: sticky glass `.header` (`--z-header`); "Mandala" wordmark + `flare` icon in glowing circular badge, anchor links (Features, Process, Testimonials, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`), small `.btn--primary` "Start a project" -> `#cta`; mobile hides middle nav links (no hamburger menu, modals, overlays, or carousels).
- hero: `min-height: 92svh`, centered flex column; eyebrow "The Radial Symmetry Studio", H1 "Design in perfect balance.", 1-2 sentence lede, "Start a project" primary + "See how it works" `.btn--ghost`, rotating mandala ring behind headline, 3 glass stat chips ("120+ brands centered", "9 design awards", "98% retention").
- features: `.section__eyebrow`, `.section__title`, `.section__lede`; 3 glass cards: `filter_center_focus` ("Radial Composition"), `blur_on` ("Layered Translucency"), `auto_awesome` ("Luminous Gradients"), 1-sentence descriptions, "Explore" link + `arrow_forward`.
- how_it_works: 3 steps ("01 Compose", "02 Layer", "03 Illuminate") with glowing numbered circles, short descriptions, CSS dotted guide line (horizontal desktop -> vertical mobile).
- testimonials: 3 glass quote cards: `format_quote`, quote, `star`/`star_half` row (`aria-label` e.g. "Rated 5 out of 5"), CSS initials-avatar circles, fictional names + roles (e.g., "Iris Chen, Creative Director, Studio Lumen").
- pricing: 3 glass tiers: "Sprout $290/mo", "Bloom $540/mo" (featured: `--card--featured`, glow ring, desktop-only scale, "Most loved" badge, primary button; others ghost), "Radiance $1,180/mo"; `check` lists; footnote.
- faq: 5 items via native `<details>`/`<summary>`; custom `expand_more` chevron rotating 180deg on open, native marker removed.
- cta: large glass panel over intensified radial glow burst; H2 "Ready to find your center?"; email `.input-group` (`novalidate` form, ~1.2s simulated loading -> success "You're on the list, check your inbox." or invalid email error, `role="status"`/`aria-live="polite"`) + `.btn--primary` "Request an invite".
- footer: `--bg-inverse` with `--text-on-inverse`; brand blurb ("Crafted in radial symmetry, every pixel in orbit."), 3 link columns (Studio, Resources, Company), icon-only social links (`alternate_email`, `rss_feed`, `link`), Privacy/Terms, dynamic copyright year, back-to-top (`arrow_upward`), hover underline transition.

## DO / DONT
- do: build all layout with Flexbox (`align-items: center` default, document exceptions like stretched pricing cards in CSS comments); keep glass alpha >=0.5 for AA contrast; generate all ornaments with pure CSS gradients.
- dont: add modals, overlays, hamburger menus, carousels, `<img>` tags, inline SVGs, Tailwind/frameworks, or `filter` on ancestors of glass elements; never use `--secondary` (`#7f84ad`) for body text in Light mode.
