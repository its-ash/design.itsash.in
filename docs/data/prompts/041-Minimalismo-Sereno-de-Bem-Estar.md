# THEME: Serene Wellness Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Digital Wellness (Minimalism & Swiss); airy Swiss-minimal layout with generous negative space, soft rounded type, pure-CSS nature illustrations, slow background waves/clouds, tactile micro-interactions, serene calm
- brand: meditation & wellness app "Serena" ("Find your calm."); warm, quiet, second-person concise English copy; no jargon, urgency tricks, raster photos, or inline SVGs

## TOKENS
- light: default presentation mood: `--primary: #A8DADC` (Soft Aqua); `--secondary: #87CEEB` (Sky Blue); `--bg-primary: #FDF6E3` (Light Beige, never `#ffffff`); `--bg-secondary: #fefefe`; `--text-primary: #333333`; `--text-secondary: #5C6B6A`; `--text-on-primary: #2F4858`; `--text-success: #2E7D5B`; `--text-error: #B3453C`; `--border-default: #E0E0E0`; `--border-success: #98FB98`; `--border-error: #B3453C`; `--tint-lavender: #E6E6FA`; `--tint-mint: #98FB98`; `--tint-tan: #D2B48C`
- dark: mandatory override despite source "Dark: No" (`localStorage` key `serena-theme`): `--bg-primary: #14201E` (never pure black); `--bg-secondary: #1D2B28`; `--text-primary: #EAF3F0`; `--text-secondary: #A7BDB8`; `--text-success: #98FB98`; `--text-error: #E5837A`; `--border-default: #31443F`; `--primary`/`--secondary` stay light; `--text-on-primary` stays `#2F4858`; deeper shadows
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 20px`; `--radius-full: 999px`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.03)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.07)`; `--spacing-gap: 1.5rem`; `--z-header: 50`, `--z-dropdown: 100`, `--z-modal: 400`, `--z-toast: 500`; section padding `clamp(4rem, 10vw, 7.5rem)`, max-width `72rem`
- motion: `--transition-fast: 0.2s ease-in-out`; `--transition-normal: 0.4s ease-in-out`; `--ease-standard: ease-in-out`; ambient loops 18s+ (`transform`/`opacity` only: 45-60s cloud drift, 18s alternate waves, 7s float); 1.6s `.card-skeleton` shimmer; IntersectionObserver `.is-visible` fade-up; reduced-motion disables ambient loops/reveals and zeros transitions

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: "Nunito", sans-serif` (weights 300-800)
- scale: body weight 400, `line-height: 1.7`; headings 600-700; H1 `clamp(2.25rem, 1.5rem + 3vw, 3.5rem)`; H2 `clamp(1.75rem, 1.3rem + 1.5vw, 2.5rem)`; eyebrows `0.8125rem`, uppercase, `letter-spacing: 0.12em`, weight 700; breakpoints `30rem`/`48rem`/`64rem`
- icons: Google Material Symbols Rounded: `spa`, `self_improvement`, `bedtime`, `balance`, `tune`, `trending_up`, `format_quote`, `star`, `check`, `close`, `check_circle`, `error`, `expand_more`, `arrow_forward`, `arrow_upward`, `menu`, `light_mode`, `dark_mode`, `cloud`, `water_drop`, `forest`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (`--primary` bg, `--text-on-primary` text), `.btn-outline`, `.btn-ghost`, `.btn-danger` (muted terracotta); `--radius-full`, padding `0.8rem 1.75rem`, weight 600; focus-visible `2px solid var(--secondary)` + `3px` offset; active `scale(0.97)`; `.is-loading`/`.is-success`/`.is-error`
- card: `.feature-card`, `.step-card`, `.testimonial-card-soft`, `.pricing-card` (`--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`, padding `2rem` / `1.5rem` mobile, hover `translateY(-2px)` + `--shadow-md`, `:focus-within` border `var(--secondary)`); `.card-skeleton` (800ms JS reveal on testimonials) & `.card-empty`
- other: mandatory verbatim kebab-case classes `.hero-animation-subtle`, `.illustration-minimal`, `.testimonial-card-soft` plus `.is-*` state classes (`.is-loading`, `.is-open`, `.is-visible`, `.is-valid`, `.is-invalid`); CSS organized with `@layer tokens, base, components, utilities`; `.toast-container` bottom-right (`--z-toast`, 4s auto-dismiss); conditional modal becomes bottom sheet below `30rem` (`backdrop: rgba(20,32,30,0.45)`)

## SECTIONS
- header: sticky `4rem` translucent `--bg-primary` + `blur(10px)` (`--z-header`), `scroll-padding-top: 5rem`; `spa` in aqua circle + "Serena"; anchors (Features, How It Works, Testimonials, Pricing, FAQ); `light_mode`/`dark_mode` toggle; mobile `menu` panel (`--z-dropdown`)
- hero: 2-col `>=48rem`; left: pill "Mindfulness, made simple", H1 "Find your calm, one breath at a time.", primary "Start free trial" (`arrow_forward`) + ghost "See how it works", trust line `star` "4.8 · Loved by 12,000+ calm seekers"; `.hero-animation-subtle` (2-3 drifting clouds, 2 aqua/mint bottom waves, tan sun); `.illustration-minimal` (CSS hill ellipses, clouds, tan sun, concentric ripples, floating `self_improvement` center circle)
- features: H2 "Everything you need to slow down."; 3 `.feature-card` (`>=64rem` row), 56px tinted circles: "Guided Meditations" (`self_improvement`), "Sleep Support" (`bedtime`), "Mindful Habits" (`balance`)
- how_it_works: H2 "A calmer you in three gentle steps."; 3 `.step-card` with tan 01/02/03 chips over dashed connector line (horizontal `>=64rem`, vertical mobile): "Set your intention" (`tune`), "Breathe daily" (`spa`), "Grow gently" (`trending_up`)
- testimonials: H2 "Loved by people learning to breathe."; 3 `.testimonial-card-soft` (alternating pastel tints over `--bg-secondary`, `format_quote`, divider, 44px initials circle, five `star`s) for Maya (new parent), Daniel (software engineer), Priya (yoga teacher); 800ms `.card-skeleton` reveal
- pricing: H2 "Choose your pace."; 3 `.pricing-card`s: Calm ($0), Balance ($9/mo, `.pricing-card-featured`, 1.5px aqua border, `--shadow-md`, "Most popular" badge), Serenity ($17/mo); `check` (success) vs muted `close` (excluded) icons; CTA triggers 1.2s loading -> success + toast; USD/cancel-anytime footnote
- faq: 2-col `>=64rem` (left heading + support link, right `<details>/<summary>` accordion `max-width: 40rem` with JS single-open nicety); 5 Q&As (beginner-friendliness, free plan, offline use, privacy, cancellation)
- cta: full-width aqua->lavender->mint gradient `--radius-lg` container; H2 "Your calm is one breath away."; `.input-group` ("you@example.com") + "Begin your journey"; loading -> `check` "Welcome in" + toast; "Free 7-day trial · No credit card · Cancel anytime."
- footer: soft tan wash + top border; brand + mission + 3 link cols (Product, Company, Support); bottom bar with dynamic year, "Made with calm.", `arrow_upward` back-to-top

## DO / DONT
- do: preserve `.hero-animation-subtle`, `.illustration-minimal`, `.testimonial-card-soft` verbatim and `.is-*` states; use `--text-on-primary: #2F4858` on aqua/sky surfaces; honor `#333333` text, `0 1px 3px rgba(0,0,0,0.03)` shadow, `8px` radius, `0.4s ease-in-out` timing
- dont: never use BEM `__`/`--` notation (use kebab-case + `.is-*`); never use `--primary`, `--secondary`, or `#98FB98` as light-mode text; never use `#ffffff`, pure black, raster photos, or inline SVGs
