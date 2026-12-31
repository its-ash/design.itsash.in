# THEME: AURORA: After-Dark Sign-In
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism + light-mode neumorphism; 2020s digital; nocturnal, luminous, translucent deep night sky pierced by drifting aurora ribbons (mint -> violet -> pink) refracted through frosted-glass panels
- brand: `AURORA`; fictional privacy-first sign-in/authentication product for night-owl teams; English copy

## TOKENS
- light: `:root` default (Light-first spec exception); `--bg-primary: #E8ECF8` (never `#ffffff`, `#fefefe` if near-white needed); `--bg-secondary: #F4F6FD`; `--text-primary: #060918`; `--text-secondary: #4A5178` (darkened from `#8B93B5` for AA); `--primary: #8A6CFF`; `--secondary: #3EE6C4`; `--accent: #FF5FD2`; `--text-success` mint-tinted; `--text-error: #D64550` (distinct from `#FF5FD2`); `--border-default`, `--border-success`, `--border-error`; `--gradient-aurora: linear-gradient(135deg, #3EE6C4, #8A6CFF, #FF5FD2)` (gradient buttons MUST use `#060918` text); `--glass-bg`, `--glass-border`, `--glass-blur` (12-24px + saturate, `-webkit-` prefix, `@supports` solid fallback), inner-highlight token, dual light+dark neumorphic shadow tokens
- dark: `@media (prefers-color-scheme: dark)` + trailing `[data-theme="dark"]` / `[data-theme="light"]` overrides (no inline boot script); `--bg-primary: #060918`; `--bg-secondary: #0B1026`; `--text-primary: #E8ECF8`; `--text-secondary: #8B93B5`; primary/secondary/accent lightened ~10%; `--text-error: #FF7A85`; aurora orbs `mix-blend-mode: screen` (`normal`/low-opacity `multiply` on Light) inside `isolation: isolate`
- shape: `--radius-sm`/`md`/`lg`, `--shadow-sm`/`md`, `--spacing-gap`, `--z-header` (below dropdown), `--z-dropdown`, `--z-modal`, `--z-toast`; `body { overflow-x: clip }`; CSS Grid for section scaffolding, Flexbox inside components
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard` (`cubic-bezier(.4,0,.2,1)`); orb drift keyframes 20-30s alternate infinite; hero glass card rAF-throttled pointer tilt <= 4deg (disabled on coarse pointers); scroll parallax orbs; `html.js` gated `.reveal` -> `.is-visible` IntersectionObserver; never animate `backdrop-filter`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect` (no `@import`): `--font-display: 'Space Grotesk'` (display/headings/wordmark); `--font-base: 'Inter'` (body)
- scale: `h1` with one gradient-clipped word (`background-clip: text`) + subtle text-shadow on glowing display headings; composite glass backdrop for AA text contrast
- icons: Google Material Symbols Outlined (`arrow_forward`, `check_circle`, `error`, `visibility`, `visibility_off`, `expand_more`, `dark_mode`, `light_mode`, `close`, `menu`, `star`, `format_quote`, `progress_activity`, `auto_awesome`, `mail`, `lock`, `bolt`, `shield`, `alternate_email`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (aurora gradient, `#060918` text, gradient sheen sweep on hover), `.btn--glass`, `.btn--ghost`, `.btn--danger` (distinct in both themes)
- card: Glass surfaces (`--glass-bg`, `--glass-border`, `--glass-blur` + `@supports` fallback), `translateY(-2px)` + glow shift on hover; `.skeleton` shimmer keyframes + `.empty-state` fallback defined in CSS
- other: Hero live sign-in form (blur+submit validation, `visibility`/`visibility_off` toggle with `aria-pressed`, `aria-live` feedback); "Forgot password?" glass modal (`role="dialog"`, `aria-modal`, blurred scrim, focus trap, Esc/scrim/close, email + "Send reset link" loading->success); FAQ single-open button+region accordion (`grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg); optional glass toast at `--z-toast`; fixed `pointer-events: none` `.aurora-field` (`z-index: 0`) with 3 blurred radial-gradient orbs, content at `z-index: 1`; JS hooks use `js-` classes or `data-*`

## SECTIONS
- header: Sticky glass header, "AURORA" wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`), "Sign in" CTA; mobile `menu` + slide-down glass panel (keyboard + Esc operable, `aria-expanded`)
- hero: `min-height: 100svh`, CSS Grid 2-col (copy | live glass sign-in card); left: eyebrow pill, H1 with gradient word, subcopy, CTA row, trust row; right: pointer-tilted glass sign-in card (email, password + toggle, "Sign in" loading->success, "Continue with Google" glass button, "Forgot password?" modal trigger, "Create an account" link to CTA)
- features: `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))` 3 glass cards (e.g. one-tap passkeys, E2E encryption, night-shift support) with neumorphic icon chip, `h3`, copy
- how_it_works: 3 steps with `background-clip: text` gradient numerals `01`/`02`/`03`, Material icon, title, copy, horizontal gradient connector line (stacks vertically on mobile)
- testimonials: 3 glass quote cards: `format_quote`, quote, 5 filled `star` icons, initials in aurora-gradient circle avatar (no external images), name + role
- pricing: 3 tiers (Starter free / Pro featured / Enterprise); Pro has padding-box/border-box gradient border, "Most popular" badge, larger padding or slight scale; `check_circle` (`--text-success`) feature lists; ghost "Contact sales" on Enterprise
- faq: Button+region single-open accordion with 5 Q&As about the sign-in product
- cta: Full-width glass panel over aurora burst; `h2`, subcopy, primary "Create your account" + secondary "Back to pricing"
- footer: CSS Grid columns: brand + tagline + neutral Material contact icons (`mail`, `alternate_email`, no brand SVGs), Product/Company/Legal link groups, bottom bar with copyright year, Sign in, Privacy, Terms, Status

## DO / DONT
- do: Support `-webkit-backdrop-filter` and `@supports` solid fallbacks; gate `.reveal` animations behind `html.js` for progressive enhancement; verify composited glass text contrast
- dont: Do NOT animate `backdrop-filter`; do NOT use `#ffffff` or brand SVGs; do NOT add inline `<script>` boot snippets (media query handles first paint)
