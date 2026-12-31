# THEME: Spatial Elegance
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss spatial computing (2026+); frosted glass, soft parallax, floating elements, tactile micro-interactions, strict grid, generous negative space, restrained color, minimal ornamentation; Dark mode is signature presentation (Light mode is full counterpart)
- brand: Invented premium spatial computing device; all user-facing strings, class names, comments in English/ASCII; realistic invented copy (no lorem ipsum)

## TOKENS
- light: `--bg-primary:#F0EAD6` (Starlight, never pure white); `--bg-secondary:#fefefe`; `--bg-hero:linear-gradient(135deg, #F0EAD6, #E0E0E0)`; `--text-primary:#1C1C1E` (Space Grey); `--text-secondary:#581845` (Deep Purple, muted); `--primary:#000080` (Midnight Blue) / `--primary-contrast:#fefefe`; `--accent-soft:#E8C3BA` (Rose Sand); `--accent-rich:#581845`; `--text-error:#D70015`; `--border-error:#FF3B30` (Product Red); `--border-default:rgba(28,28,30,0.12)`; `--text-success:#1B7A3D`; `--border-success:#34C759` (semantic green extension); `--glass-bg:rgba(254,254,254,0.55)`
- dark: signature default (`localStorage` -> `prefers-color-scheme` -> Dark); `--bg-primary:#1C1C1E`; `--bg-secondary:#2C2C2E`; `--bg-hero:linear-gradient(135deg, #1C1C1E, #000000)`; `--text-primary:#E0E0E0` (Silver); `--text-secondary:rgba(224,224,224,0.65)`; `--primary:#000080` / `--primary-contrast:#E0E0E0`; `--accent-soft:#F0EAD6` (Starlight highlights); `--text-error:#FF3B30`; `--text-success:#34C759`; `--border-default:rgba(224,224,224,0.14)`; `--glass-bg:rgba(255,255,255,0.08)`
- shape: `--glass-border`; `--glass-blur:blur(20px) saturate(1.5)` (always w/ `-webkit-backdrop-filter` + `transform:translateZ(0)`); `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm:0 4px 12px rgba(0,0,0,0.12)`; `--shadow-md:0 10px 30px rgba(0,0,0,0.3)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:0.2s`; `--transition-normal:0.4s`; `--ease-standard:cubic-bezier(0.25, 0.8, 0.25, 1)`; ambient hero float + soft scroll parallax (rAF or CSS scroll-driven, disabled under `prefers-reduced-motion`); press scale, card lift, hover icon nudge

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk'`; `--font-base:'Inter'`; Google Fonts `<link>` w/ `preconnect`; system stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) allowed ONLY as appended fallback chain
- scale: Swiss scale contrast; flush-left sans-serif; uppercase eyebrows `letter-spacing:0.12em`; large display headings w/ tight leading; fluid `clamp()` sizing; centered ~1200px max-width container
- icons: Google Material Symbols only (`view_in_ar`, `progress_activity`, sun/moon toggle, check, chevron, social); no inline SVGs, local icon files, or emojis

## COMPONENT OVERRIDES
- btn: `.btn--primary` Midnight Blue (`--primary`/`--primary-contrast`); `.btn--ghost` frosted glass; `.btn--danger` Product Red (distinct in both themes); `.is-loading` uses CSS spinner or rotating `progress_activity` symbol
- card: frosted glass (`--glass-bg`, `--glass-border`, `--glass-blur` + `-webkit-backdrop-filter` + `translateZ(0)`), `--radius-lg`, `--shadow-sm`; hover `--shadow-md`; `.card--featured` accent border + "Recommended" badge + elevated scale/shadow; card bodies top-aligned (documented flex exception)
- other: pre-order modal triggered from pricing CTAs (blurred backdrop at `--z-modal`); `.faq__question` accordion w/ 180deg rotating chevron; Tailwind (CDN/build) or custom CSS `@layer`/`@apply` mapped back to tokens

## SECTIONS
- header: sticky frosted-glass bar; wordmark logo; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon toggle; compact CTA; mobile hamburger (`--z-dropdown`); skip link
- hero: full viewport on `--bg-hero`; 2-3 floating abstract glass shapes w/ ambient float + soft scroll parallax; eyebrow, display H1, subcopy, dual CTAs (primary "Pre-order", ghost "Explore features"), scroll cue
- features: 3 glass cards (icon, title, copy) in flex row -> column on mobile
- how_it_works: 3 numbered steps (`01`/`02`/`03`) w/ hairline connectors, icons, copy; row -> column
- testimonials: 3 `<blockquote>` glass cards; monogram-initial avatars in glass circles; `<cite>` name + role
- pricing: 3 tiers w/ price, `check` Material Symbol feature list, CTA opening pre-order modal; middle tier `.card--featured`
- faq: 5 realistic Q&As in accessible accordion
- cta: full-width glass panel, headline, email-capture `.input-group`, button success state, `aria-live` status message
- footer: secondary links (About, Support, Privacy, Terms, Contact), Material Symbol social icons, copyright, small print

## DO / DONT
- do: resolve initial theme via `localStorage` -> `prefers-color-scheme` -> Dark; apply `-webkit-backdrop-filter` + `translateZ(0)` on all glass layers; use BEM consistently (`.card`, `.card__title`, `.card--featured`, `.btn--primary`, `.faq__question`)
- dont: never use `#ffffff` (use `#fefefe`); never use system fonts as primary (fallback only); never ship parallax, floating, or shimmer active under `prefers-reduced-motion`; never use inline SVGs, local icons, or emojis as icons
