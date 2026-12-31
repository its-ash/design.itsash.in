# THEME: SUSPENSION: a study of beautiful waiting
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary, interactive/animated, calm anticipation; keywords: fluid, spinner, loader, interactive, animated, gradient; light mode is canonical hero presentation with full dark counterpart (`localStorage` key `suspension-theme`)
- brand: "Suspension", fictional motion-design toolkit turning loaders, queues, and delays into calm choreographed experiences; real on-theme English copy only; zero external images (all visuals via CSS gradients, typography, Material Symbols); gradient monogram circles for avatars

## TOKENS
- light: `--primary: #ff7a3d`; `--secondary: #ffb43d`; `--gradient-accent: linear-gradient(135deg, #ff7a3d, #ffb43d)`; `--ink-on-accent: #17181c`; `--bg-primary: #fefefe` (layered with subtle warm radial-gradient body tint, never `#ffffff`); `--bg-secondary: #f4f5f8` (tint of `#c9cbd4`); `--text-primary: #17181c`; `--text-secondary: #6a6d78`; `--border-default: #d8dae0`; `--text-success: #0f8a5f`; `--text-error: #d64545`; `--border-success`; `--border-error`; palette refs `#101116`, `#c9cbd4`
- dark: `--bg-primary: #101116`; `--bg-secondary: #17181c`; `--text-primary: #fefefe`; `--text-secondary: #9a9dab` (lightened from `#6a6d78` for 4.5:1 AA on `#101116`); `--border-default: #2b2d36`; `--text-success: #34d399`; `--text-error: #ff6b6b`; light text `#fefefe`/`#c9cbd4` on `#101116`/`#17181c`
- shape: `--radius-sm: 10px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--shadow-sm`; `--shadow-md`; `--glow-accent: 0 8px 32px rgba(255,122,61,.35)`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 10vw, 7rem)`; `--z-header: 900`, `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`; max container `1128px`, breakpoints `768px` / `1024px`
- motion: `--transition-fast: 150ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; keyframes `spin`, `float`, `drift`, `breathe`, `shimmer`, `gradient-pan`, `rise`, `draw`; `.reveal` (`opacity: 0; translateY(24px)` -> `.is-visible` via `IntersectionObserver`, unobserve on fire)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Sora` (600-800, `--font-display`) for headings; `Inter` (400-600, `--font-base`) for body
- scale: fluid `clamp()` sizing across headings and body
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); glyphs: `light_mode`, `dark_mode`, `progress_activity`, `hourglass_top`, `schedules`, `expand_more`, `blur_on`, `animation`, `rocket_launch`, `format_quote`, `star`, `check`, `close`, `menu`, `mail`, `public`

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--gradient-accent` + `--ink-on-accent` (`#17181c`); `.btn--secondary` bordered ghost; `.btn--danger` distinct in both themes; hover `filter: brightness(1.05)` + `translateY(-1px)` + shadow shift; active `scale(0.97)`; loading uses `progress_activity` with `spin`
- card: `--bg-secondary`, `--radius-md`, `--border-default`; hover "suspension lift" (`translateY(-2px)` + `--shadow-md`); focus-within border `--primary`
- other: "Watch the Study" modal (`scale(0.96)->1` + fade, blurred backdrop at `--z-modal`) choreographs ~2s progress bar fill -> loading rows -> content card reveal with `aria-live` stage narration

## SECTIONS
- header: sticky `backdrop-filter: blur` (`.is-scrolled` shadow); wordmark "Suspension"; anchors (Features, How It Works, Testimonials, Pricing, FAQ) with animated gradient-underline hover; theme toggle (`light_mode`/`dark_mode`); compact `.btn--primary`; mobile `menu` collapse
- hero: eyebrow "A study of beautiful waiting"; H1 "Make every moment of waiting worth watching." (one phrase clipped with `background-clip: text` gradient); subcopy; CTAs "Start for free" -> `#pricing`, "Watch the study" -> modal; centerpiece: masked `conic-gradient` ring (`spin`) over `breathe` radial-gradient orb + 3 floating icon chips (`progress_activity`, `hourglass_top`, `schedules`, staggered `float`), hover accelerates spin + `scale(1.02)`; drifting blurred gradient blobs (`drift`); `expand_more` scroll cue
- features: 3 cards: "Choreographed Loaders" (`progress_activity`), "Breathing Skeletons" (`blur_on`, includes live CSS-only animated `shimmer` demo), "Wait-State Choreography" (`animation`); tinted gradient icon badges scale/rotate on hover; cards lift `--shadow-md`
- how_it_works: 3 steps with numbered gradient circles: `01 Suspend` (`hourglass_top`), `02 Animate` (`animation`), `03 Release` (`rocket_launch`); desktop 3-col horizontal with `draw` (`scaleX`) gradient connector; mobile left-rail timeline (`align-items: flex-start` exception commented)
- testimonials: 3 cards with `format_quote`, 5 `star`s, fictional quotes/name/role, gradient monogram circles (`--ink-on-accent`), hover lift + gradient border glow
- pricing: 3 tiers: **Drift** (Free), **Hover** ($12/mo, featured: gradient border, "Most popular" badge, `--glow-accent`, `.btn--primary`), **Levitate** ($29/mo); Monthly/Yearly segmented toggle with moving gradient thumb (`aria-pressed`), yearly $10/$24 + "billed annually" note, cross-fade + `aria-live="polite"`; `check` icons
- faq: 5 real questions (performance impact, custom brand colors, motion preset a11y, free tier, framework support); `expand_more` rotating 180deg; `grid-template-rows: 0fr->1fr`; single-open, Esc closes focused item
- cta: dark contrast band (`#101116` light mode; `#17181c` dark mode) with drifting gradient glow + light text; headline "Give your users something beautiful to wait for."; email input (`you@studio.com`), "Get early access" (~1.2s simulated loading -> "You're on the list, beautifully done.")
- footer: "Suspension" + one-line tagline; 3 link columns (Product, Resources, Company, `#` hrefs); `© 2025 Suspension. All waits reserved.`; `mail`/`public` icons

## DO / DONT
- do: keep `--ink-on-accent: #17181c` on every orange/amber/gradient surface; pair light text (`#fefefe`/`#c9cbd4`) on `#101116`/`#17181c`; use `@layer tokens, base, layout, components, animations, utilities;`; keep loading perceivable via text under `prefers-reduced-motion: reduce`
- dont: put white text on orange/amber/gradient (~2.6:1 contrast fail); use `#ffffff` for `--bg-primary` or raw `#6a6d78` on `#101116`; use external images, photo avatars, raw inline SVGs, local icon files, brand SVGs, or lorem ipsum
