# THEME: ORACLE - The Fortune Ball
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Neumorphism (soft-UI), 2020s Digital; mystical marble-finished soft aesthetic with dual box-shadows, inset pressed states, ambient blurred glows, glassy header, gradient headline and marble orb; keywords: marble, fortune, ball, neumorphism, animated, gradient, blur; Light default with full dark mode
- brand: ORACLE ("ORACLE - the fortune ball"); fictional mystical marble-finished fortune-telling product in a credible 2020s tone; original English copy

## TOKENS
- light: default; `--bg-primary:#d8c8d0`; `--bg-secondary:#e0c8d8`; `--primary:#1c1018`; `--on-primary:#d8c8d0`; `--secondary:#7a5a68`; `--accent:#d8c5a8` (sand: featured tier, glows, gradients); `--text-primary:#1c1018`; `--text-secondary:#7a5a68`; `--text-success:#3f6b52`; `--text-error:#9e3b4f`; `--border-default:rgba(28,16,24,0.14)`; `--border-success:#3f6b52`; `--border-error:#9e3b4f`; `--neu-highlight:rgba(254,254,254,0.85)`; `--neu-shade:rgba(12,7,12,0.22)`; `--focus-ring:2px solid var(--secondary)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` `oracle-theme`, applied only when explicitly stored); `--bg-primary:#0c070c`; `--bg-secondary:#1c1018`; `--primary:#d8c8d0`; `--on-primary:#1c1018`; `--secondary:#b9a0ad`; `--accent:#d8c5a8`; `--text-primary:#d8c8d0`; `--text-secondary:#b39aa8`; `--text-success:#8fc7a6`; `--text-error:#e0879c`; `--border-default:rgba(216,200,208,0.16)`; `--border-success:#8fc7a6`; `--border-error:#e0879c`; `--neu-highlight:rgba(216,200,208,0.06)`; `--neu-shade:rgba(0,0,0,0.6)`
- shape: `--radius-sm:10px`; `--radius-md:18px`; `--radius-lg:32px`; `--shadow-sm`, `--shadow-md`; composite neumorphic shadows built from `--neu-highlight` (top-left) and `--neu-shade` (bottom-right), inverted to `inset` when pressed; `--spacing-gap:1.5rem`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; orb `float` (`translateY +/-10px`, 6s ease-in-out infinite), slow rotating shimmer (40s+), breathing glow pulse; all keyframes, transitions, and `scroll-behavior` disabled under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Cormorant Garamond'` (500-700; italic for quotes); `--font-base:'Manrope'` (400-700); Google Fonts `<link>`
- scale: fluid `clamp()` hero H1 (`clamp(2.25rem, 5vw, 3.75rem)`) and orb (`clamp(220px, 40vw, 340px)`)
- icons: Google Material Symbols Rounded: `auto_awesome`, `diamond`, `lock`, `psychology`, `touch_app`, `sparkle`, `star`, `arrow_forward`, `dark_mode`, `light_mode`, `menu`, `close`, `check`, `error`, `progress_activity`, `chevron_down`, `blur_on`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg, `--on-primary` text); `.btn--secondary` (neumorphic raised `--bg-primary` + dual shadows, `--text-primary`; presses slightly on hover); `.btn--ghost`; focus `--focus-ring`; active `scale(0.97)`; loading swaps in rotating `progress_activity` in reserved space; no `.btn--danger` (`--text-error` reserved for form validation)
- card: flex column, `--radius-lg`, `--bg-secondary` or neumorphic raise, `--border-default`, `--shadow-sm`; hover `translateY(-4px)` + shadow intensify; focus-within highlights border via `--secondary`; `.skeleton` shimmer with fixed `aspect-ratio`; empty state defined in CSS (not rendered live)
- other: Tailwind CDN utilities ONLY for structural layout (flex, gap, padding, breakpoints); all colors/typography/shadows in `style.css`; BEM for custom components; native `<details>`/`<summary>` FAQ (`chevron_down` rotates 180deg + inset shadow when open); no modals/toasts (inline `aria-live` feedback only)

## SECTIONS
- header: sticky glassy header (`--z-dropdown`, `backdrop-filter: blur(12px)` + rgba fallback); `blur_on` + "ORACLE" (`--font-display`); anchors (Features, How It Works, Testimonials, Pricing, FAQ); neumorphic pill toggle containing both `light_mode`/`dark_mode` (CSS toggles visibility, `aria-pressed`, dynamic `aria-label` "Activate dark mode"/"Activate light mode"); `.btn--primary` "Ask the Oracle"; mobile `menu`/`close` trigger (`Esc` closes, returns focus)
- hero: 2-col flex; left: eyebrow ("The cosmos answers"), gradient-clipped H1 (`--primary` -> `--secondary` -> `--accent`, solid `--text-primary` `@supports` fallback), subcopy, `.btn--primary` "Reveal My Fortune" + `.btn--secondary` "View Pricing"; right: `<button class="hero__orb">` (`aria-label="Ask the Oracle for a fortune"`) CSS-only marble sphere (`aspect-ratio:1/1; border-radius:50%`, layered radial/repeating-radial gradients `#e0c8d8`/`#d8c8d0` + veins `#7a5a68`/`#d8c5a8` + `#fefefe` highlight at ~30%/25%, inset rim, <=2 `blur(60px+)` `aria-hidden` glow blobs); hover `saturate(1.15) brightness(1.05)`; click triggers `.is-loading` -> reveals random fortune from ~10-string array into `aria-live="polite"` line below orb + one-shot glow pulse
- features: 3 `.card--feature` with neumorphic icon circle: `auto_awesome` "Fate-Tuned Readings", `diamond` "Hand-Finished Marble", `lock` "Sealed in Privacy"
- how_it_works: 3 steps with oversized `--font-display` neumorphic numeral badges (01/02/03) + icons (`psychology` "Focus Your Question", `touch_app` "Consult the Orb", `sparkle` "Receive Your Fate"), desktop-only dotted connector line
- testimonials: 3 `.card--testimonial`: 5 `star` icons (`aria-label="Rated 5 out of 5 stars"`), italic `--font-display` quote, neumorphic initials avatar circle, name + role (designer, musician, founder)
- pricing: 3 tiers: Apprentice (Free: 3 questions/mo, classic orb, daily insight, `.btn--secondary` "Start Free"), Seer ($9.99/mo: featured `--accent` gradient border, "Most Popular" pill, `translateY(-4px)` + larger desktop scale, unlimited questions/history/priority, `.btn--primary` "Choose Seer"), Oracle ($19.99/mo: live seer sessions + early features, `.btn--secondary` "Go Oracle"); `check` lists + "Prices in USD · Cancel anytime."
- faq: 6 `<details class="faq__item">` items (accuracy, privacy, askable questions, device support, cancellation, serious vs fun)
- cta: full-width neumorphic panel, faint marble gradient + 1 ambient sand glow, `--font-display` "Your fate is one question away.", email `.input-group` (~800ms loading -> `check` + `aria-live` confirmation)
- footer: `--bg-secondary`; brand block; 3 columns (Explore -> section anchors; Company -> About/Careers/Press; Support -> Help Center/Contact/Privacy/Terms); circular neumorphic social icon buttons; copyright line; alternate `--bg-primary`/`--bg-secondary` across sections

## DO / DONT
- do: compose neumorphic shadows solely from `--neu-highlight`/`--neu-shade` tokens; cap hero ambient blur blobs at 2 (`pointer-events:none`); use `#fefefe` rgba tints for marble sheen; set `scroll-padding-top` for sticky header
- dont: use Tailwind color utilities or hardcoded hex in HTML; use `#ffffff` fills; add modals, popups, or toasts; rely on color alone for FAQ/form states
