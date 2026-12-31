# THEME: Glassmorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern frosted glass, translucent surfaces, vibrant blurred background orbs, subtle borders, top light reflections, layered Z-depth
- brand: single coherent fictional SaaS product (consistent name & value prop across all sections); realistic English copy; no lorem ipsum

## TOKENS
- light: soft tinted base (e.g., pale blue-lavender wash; never `#ffffff`, use `#fefefe` if near-white needed) + pastel orbs; dark text (`#1a1c2e`-family) on light glass; `--primary:#0080FF`; `--secondary:#8B00FF`; `--accent-blue:#0080FF`; `--accent-purple:#8B00FF`; `--accent-pink:#FF1493`; `--accent-teal:#20B2AA`; `--glass-bg:rgba(255,255,255,0.15)` (raise alpha on nav/text-heavy cards for >=4.5:1 AA); `--glass-bg-strong`; `--glass-border:rgba(255,255,255,0.2)`; `--glass-blur:15px` (always `10-20px`); `--glass-highlight:rgba(255,255,255,0.3)`; `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` + `<meta name="color-scheme" content="light dark">` + CSS `color-scheme`; deep base (`#0a0b1e`-family) + fully saturated orbs; light text (`#f4f5fa`-family) on dark translucent fill (`rgba(13,15,38,0.5)` or white at `0.06-0.1` alpha); `script.js` applies stored `localStorage` theme as first action
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; breakpoints `1024px`, `768px`, `480px`; `@supports not (backdrop-filter...)` raises bg alpha `>=0.85`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; slow transform-only float keyframes on 3-4 blurred color orbs (`filter:blur(60-100px)`); `scroll-behavior:smooth` + `scroll-padding-top`; `prefers-reduced-motion` disables orb float, entrance anims & non-essential transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poppins` (`600/700`, `--font-heading`) + `Inter` (`400/500/600`, `--font-base`)
- scale: H1 w/ one keyword in blue->purple gradient text; fluid sizing across breakpoints
- icons: Google Material Symbols (Rounded) (`light_mode`, `dark_mode`, `menu`, `star`, `check`, `expand_more`, `check_circle`, `error`, social & feature icons)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (blue->purple gradient darkened as needed for >=4.5:1 white text contrast), `.btn--glass` (translucent + blur + border), `.btn--ghost`, `.btn--danger` (distinct in both themes); active `scale(0.97)`; `.is-loading` CSS spinner or rotating Material icon without dimension shift
- card: `.glass` / `.glass-panel` (`backdrop-filter:blur(15px)`, `-webkit-backdrop-filter:blur(15px)`, `1px solid rgba(255,255,255,0.2)`, `--radius-lg`, light reflection `box-shadow:inset 0 1px 0 rgba(255,255,255,0.3)` and/or `::before` diagonal sheen); hover `translateY(-2px)` + shadow/border glow; `:focus-within` border highlight; `.card--skeleton` shimmer + `.card--empty` (Google Icon + guidance text)
- other: `.input-group` w/ `aria-live`/`role="alert"` error container; mobile nav glass overlay modal w/ blurred backdrop, focus trap, body scroll lock, `Esc`/overlay close; FAQ `<details>/<summary>` or button w/ `expand_more` 180deg rotation & `grid-template-rows:0fr -> 1fr`

## SECTIONS
- header: sticky glass bar (blur + bottom border), Material Symbol + wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, "Get Started" `.btn--primary`, skip link first; mobile (`<=768px`) `menu` button opens glass modal
- hero: fixed vibrant bg gradient + 3-4 floating blurred orbs behind content; two-layer composition (headline block + layered floating glass stat/dashboard cards at staggered Z-depths w/ light reflections); H1 w/ blue->purple gradient keyword, subheadline, `.btn--primary` ("Get Started") + `.btn--glass` ("Learn More"), small trust row w/ Material icon
- features: 3 glass cards (3 cols -> 1 mobile); Material icon in tinted glass circle rotating blue/purple/teal, title, 2-line desc
- how_it_works: 3 steps `01`/`02`/`03` w/ gradient numerals connected by glass gradient line desktop (stacked mobile), icon, title, desc
- testimonials: 3 glass cards; 5 filled Material `star` icons w/ `aria-label`, quote, initials avatar in accent-gradient circle, name, role
- pricing: 3 tiers; middle tier highlighted ("Most Popular" badge, stronger border glow, slight elevation/scale, `.btn--primary`; side tiers `.btn--glass`), monthly price, `check` icon feature lists
- faq: 5-6 realistic Q&As in accessible CSS-animated accordion
- cta: large glass panel w/ inner light reflection, headline, subcopy, email capture form (~1s simulated async submit -> loading -> `aria-live` success)
- footer: glass panel w/ brand + tagline, secondary link groups (Product, Company, Resources), Material Symbol social row, dynamic JS year copyright

## DO / DONT
- do: Tailwind Play CDN (`@layer`/`@apply`) or clean custom CSS mapped to CSS vars w/ BEM (`.card__title`, `.btn--primary`); tune glass opacity per component for AA contrast; include `@supports not (backdrop-filter...)` >=0.85 fallback
- dont: white text on light glass; `#ffffff` bg; inline SVGs, local icons, or emojis as icons; blur outside `10-20px` on glass panels; hardcoded conflicting `z-index` values
