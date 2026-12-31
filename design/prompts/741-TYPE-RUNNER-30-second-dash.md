# THEME: TYPE RUNNER - 30 second dash
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s Web Brutalism; keywords: brutal, typography, speedrun, brutalism, animated, blur, grid-layout; raw, loud, fast mood with exposed CSS Grid lines (thin `rgba` repeating `linear-gradient` backgrounds), harsh ink-on-cream contrast, signal red urgency, blinking carets, marquee tickers, blurred speed streaks
- brand: TYPE RUNNER; browser-based typing-speed game for racing a 30-second typing sprint ("the dash"), posting WPM to global leaderboards, and replaying ghost runs; English copy only

## TOKENS
- light: `--primary:#141414`; `--secondary:#e32636`; `--bg-primary:#f2efe6` (cream paper); `--bg-secondary:#fefefe`; `--bg-inverted:#141414` (ink block->cream text); `--text-primary:#141414`; `--text-secondary:rgba(20,20,20,0.72)`; `--text-success:#1a7f4b`; `--text-error:#e32636`; `--border-default:#141414`; `--border-error:#e32636`; `--border-success:#1a7f4b`; `--overlay:#141414f0` (exact); `--shadow-neu` soft dual dark/light shadows on cream/`#fefefe` only
- dark: Light-default spec, full dark mandatory via `.dark` + `@media (prefers-color-scheme:dark)`, `localStorage("theme")`; `--primary:#f2efe6`; `--secondary:#ff4d5c`; `--bg-primary:#141414`; `--bg-secondary:#1e1e1c`; `--bg-inverted:#f2efe6` (cream block->ink text); `--text-primary:#f2efe6`; `--text-secondary:rgba(242,239,230,0.72)`; `--text-success:#4ade80`; `--text-error:#ff4d5c`; `--border-default:#f2efe6`; `--border-error:#ff4d5c`; `--border-success:#4ade80`; `--overlay:rgba(0,0,0,0.8)`; dark neu: subtle inset shadow + 1px light highlight border
- shape: `--radius-sm/--radius-md/--radius-lg:0px` (exception: `999px` pill radius on neumorphic theme/billing toggle tracks only); `--shadow-sm:3px 3px 0 0 var(--primary)`; `--shadow-md:6px 6px 0 0 var(--primary)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; mandatory CSS techniques: Grid, Flexbox, Filters (`blur(40px)` speed streaks), Keyframes, Transitions, Transforms, Box Shadows, Text Shadows

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`: `Archivo Black` (`--font-heading`, uppercase display + hard offset `text-shadow`), `Space Grotesk` (`--font-base`), `Space Mono` (`--font-mono`, stats/data/labels)
- scale: fluid `clamp()` display headings with tight leading; mobile-first expanding at `768px`/`1024px`, min `320px`
- icons: Google Material Symbols Outlined only; glyphs: `dark_mode`, `light_mode`, `progress_activity`, `close`, `check`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (ink fill), `.btn--accent` (red fill), `.btn--outline` (transparent + hard shadow), `.btn--danger` (distinct red treatment in both themes); focus ring `0 0 0 3px var(--bg-primary), 0 0 0 6px var(--secondary)`; active combines `scale(0.97)` with brutalist ~2px translate into shrinking hard shadow; `.btn--loading` renders rotating border square or animated `progress_activity`
- card: `--bg-secondary`, `2px solid var(--border-default)`, hard shadow tokens; hover `translateY(-2px)` + shadow step-up + red border accent; `.card--skeleton` shimmer + `.empty-state` genuinely exercised in Testimonials
- other: Tailwind Play CDN allowed for structural utilities only (`flex`, `grid`, `gap-*`, responsive prefixes; color/type utilities must use arbitrary token values like `text-[var(--text-primary)]`, NO `dark:` variants); strict BEM in `style.css`; scoped neumorphism ONLY on demo terminal, `.input-group` inputs (light inset), and `999px` toggle switches; "START YOUR DASH" modal (triggered by Hero, Pricing, Final CTA): nickname input (2-16 chars), Begin button loading->success (`"LOCKED IN."` + `check`)->4s auto-dismiss toast

## SECTIONS
- header: sticky, `backdrop-filter:blur(8px)` over `--bg-primary` with solid fallback, 3px bottom border, `--z-dropdown`; wordmark `"TYPE RUNNER"` + animated blinking block caret (`aria-hidden`); nav (`FEATURES / HOW IT WORKS / PRICING / FAQ`, collapsed <768px); theme toggle; compact CTA; `scroll-margin-top` on targets
- hero: exposed CSS Grid backdrop + skewed blurred animated ink/red speed streaks (`filter:blur(40px)`, `aria-hidden="true"`, `pointer-events:none`); mono kicker `"// THE 30-SECOND TYPING SPRINT"`; giant uppercase `h1` with hard `text-shadow`; 1-line subcopy; `.btn--accent` `"START YOUR DASH"` (modal) + `.btn--outline` `"HOW IT WORKS"` (`#how-it-works`); mono stat strip with JS count-up (dashes run / avg WPM / seconds on clock); beside it: neumorphic demo terminal (`role="img"`, descriptive `aria-label`) with self-typing sentence loop + blinking caret + animated WPM bar + `"00:30"` countdown chip; bottom edge: infinite CSS marquee ticker of brutalist slogans separated by `✕` (duplicated track `aria-hidden="true"`)
- features: 3-card CSS Grid (1->3 cols at `768px`): 30-second dash engine, live WPM/accuracy telemetry, global leaderboards & ghost replays; each `.card`: Material icon in red square badge, `h3`, copy, mono micro-tag footer
- how_it_works: 3 steps: oversized mono `01 / 02 / 03` connected by thick grid border lines (pick wordset -> beat clock -> post time); staggered `IntersectionObserver` scroll-reveal with base state fully visible
- testimonials: client-rendered from JS array into `.card`s (1/2/3-col grid, `role="list"` / `role="listitem"`) after ~600ms `.card--skeleton` shimmer: quote, name, handle, mono red-border WPM stat chip
- pricing: 3 tiers: `STREET RUNNER` (free), `DASH PRO` (highlighted `--bg-inverted`, rotated red `"MOST BRUTAL"` badge, slightly larger on desktop), `CREW LICENSE`; neumorphic segmented monthly/yearly billing toggle (`999px` track, `aria-pressed`, quick price-swap transition, `"SAVE 17%"` yearly chip); large mono prices; `check` icon feature lists; CTAs open Start Dash modal
- faq: 5-question custom accordion (dash rules, scoring formula, leaderboards, keyboard support, free-tier limits); `expand_more` rotates 180deg; grid-rows or max-height transition; first item open by default
- cta: full-bleed `--bg-inverted` block (inverts to cream in dark mode); giant headline with hard red `text-shadow`; email `.input-group` (visible mono label, input, submit); loading->success (`"You're on the starting line."`) + toast; `"No spam. Ever."` microcopy
- footer: ink strip (inverts in dark mode); cols: wordmark + one-liner, Product/Company/Legal links (Privacy/Terms `#`), Material icon links with `aria-label`s, JS-injected year copyright (static fallback), back-to-top link

## DO / DONT
- do: verify AA contrast for small red-on-cream text (embolden/darken as needed); pair `--secondary`/`--text-error` states with icon + message; snap count-ups and show final typing sentence under `prefers-reduced-motion:reduce`
- dont: never use `#ffffff` (use `#fefefe`/cream); never use Tailwind `dark:` variants; never apply neumorphic shadows to ink surfaces; never hardcode hex outside `:root`/`.dark`
