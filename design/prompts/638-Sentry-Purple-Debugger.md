# THEME: Sentry Purple Debugger
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Developer Error Monitoring; deep purple-black dark IDE (`#1f1633`/`#150f23`, never pure black), high-impact lime green (`#c2ef4e`), muted purple tactile inset buttons (`#79628c`), frosted glass, dual display/UI fonts, uppercase 0.2px-tracked labels, ambient purple glow
- brand: "Traceback" (fictional Sentry-inspired error-monitoring and debugging platform); developer-literate English copy; copyright 2025 Traceback; no lorem ipsum

## TOKENS
- light: none; dark-only exception (permanent dark default, visible toggle may be omitted, keep variable-driven architecture so a light theme can be added via CSS alone)
- dark: `:root` mirrored under `.dark` (and/or `prefers-color-scheme: dark`); `--primary: #c2ef4e` (lime green); `--secondary: #6a5fc1` (Sentry purple); `--bg-primary: #1f1633`; `--bg-secondary: #150f23`; `--bg-elevated: #2a2044`; `--text-primary: #ffffff`; `--text-secondary: #bfb3dd` (lavender, AA); `--text-success: #c2ef4e`; `--text-error: #fa7faa`; `--border-default: rgba(255,255,255,0.10)`; `--border-error: #fa7faa`; `--border-success: #c2ef4e`; `--accent-coral: #ffb287` (warnings/syntax); `--accent-pink: #fa7faa` (errors/syntax); `#79628c` (button/surface only, never text on dark)
- shape: `--radius-sm: 8px`; `--radius-md: 12px` (cards); `--radius-lg: 16px`; `--radius-button: 13px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.25)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.35)`; `--shadow-inset: rgba(0,0,0,0.1) 0px 1px 3px 0px inset`; `--shadow-inset-highlight: rgba(255,255,255,0.06) 0px 1px 0px inset`; `--glow-ambient: 0px 4px 4px 9px rgba(22,15,36,0.9)`; `--glow-lime: 0 0 24px rgba(194,239,78,0.25)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; disable transforms, shimmer, glow pulses, floating mock, and pulsing status dot under `prefers-reduced-motion` (keep opacity fades)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `Rubik` (400/500/600/700) -> `--font-base`; `Space Grotesk` (500/700) -> `--font-display`; `JetBrains Mono` (400/600) -> `--font-mono`
- scale: hero `h1` `clamp(2.75rem, 6vw + 1rem, 5.5rem)` (up to 88px), weight 700, white with 1 lime-highlighted word; uppercase label system: Rubik `0.75-0.875rem`, `uppercase`, `letter-spacing: 0.2px`, lime or `--text-secondary`
- icons: Google Material Symbols Rounded (variable-font axis `<link>`); `bug_report`, `terminal`, `notifications_active`, `play_arrow`, `arrow_forward`, `content_copy`, `rocket_launch`, `bolt`, `format_quote`, `person`, `star`, `check_circle`, `expand_more`, `menu`, `close`, `progress_activity`; no inline `<svg>` or emoji icons

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-button)` (13px), Rubik 500; `.btn--primary` (`--primary` bg, `#150f23` text, hover `--glow-lime`), `.btn--secondary` (`#79628c` bg, `#ffffff` text, `--shadow-inset` + `--shadow-inset-highlight`), `.btn--ghost` (1px `--border-default`, frosted hover), `.btn--danger` (`--accent-pink` bg, `#150f23` text); `:focus-visible` 2px lime outline + 2px offset; `.is-loading` rotates `progress_activity`
- card: frosted glass (`backdrop-filter: blur(18px) saturate(180%)`, `-webkit-` prefix, `@supports` fallback `rgba(31,22,51,0.92)`), `rgba(255,255,255,0.04)` bg, `--border-default`, `--radius-md`; hover `-2px`, `--shadow-md`, border `rgba(194,239,78,0.35)`; focus-within lime border; `.card--featured` (1.5px lime border, `--glow-lime`, "MOST POPULAR" badge, slightly elevated scale)
- other: hand-authored CSS in native `@layer` blocks (`tokens`, `base`, `layout`, `components`, `utilities`), strict BEM; `.input-group` fields `rgba(255,255,255,0.05)` bg, `--font-mono` for email/code; `.toast` bottom-right (`--z-toast`, frosted, `--radius-md`, success/error, `aria-live="polite"`); modal (`rgba(21,15,35,0.7)` blurred backdrop, `--radius-lg`, `--z-modal`)

## SECTIONS
- header: skip link; sticky frosted (`blur(18px) saturate(180%)`), `bug_report` lime-tinted chip + `--font-display` wordmark, nav links (Features, How It Works, Pricing, FAQ) with lime hover underlines, "Get started" `.btn--primary`, mobile `menu`/`close` slide-down panel; JS toggles scrolled border and shadow
- hero: 2-col desktop (stacked mobile), optional radial purple gradient; left: mono uppercase lime eyebrow, 88px `h1` with 1 lime word, ~34ch subcopy, `.btn--primary` "Start free" + `.btn--secondary` "Live demo" (`play_arrow`), micro-trust; right: frosted `--font-mono` "issue stream" card (stack-trace colored `--accent-coral`/`--accent-pink`/`--secondary`, lime "Resolved" badge, stat chips) + `--glow-ambient` + subtle float
- features: eyebrow + `h2` + subcopy; `auto-fit / minmax(280px, 1fr)` grid of 3 cards (`bug_report` Real-time error detection, `terminal` Complete stack traces, `notifications_active` Smart alerts and release tracking); lime-tinted chip `rgba(194,239,78,0.12)`, optional "Learn more" + `arrow_forward`
- how_it_works: 3 steps horizontal (vertical mobile) joined by dashed connector: `01` Install the SDK (`--font-mono` snippet + `content_copy` toast + `aria-live`), `02` Deploy and watch (`rocket_launch`), `03` Fix faster (`bolt`); lime mono numbers, frosted cards
- testimonials: 3 cards with lime `format_quote`, quote, `person` avatar on `--secondary`-tinted circle, white name, `--text-secondary` role/company, 5 `star` icons (filled lime vs dimmed)
- pricing: 3 tiers (Developer free, Team monthly `.card--featured`, Enterprise custom); lime `check_circle` feature lists; `.btn--primary` on featured, `.btn--secondary`/`.btn--ghost` elsewhere; short note beneath grid
- faq: 5-6 Q&As in native `<details>/<summary>` (optional 2-col desktop: header left, accordion right); custom summary marker removed + `expand_more` rotating 180deg on `[open]`
- cta: `--bg-secondary` + `--glow-ambient` + radial purple gradient + frosted inner panel; display heading, copy, large `.btn--primary`, `.btn--ghost` "Talk to sales", optional email `.input-group` with client validation + `aria-live`
- footer: `--bg-secondary` + top border; brand block (logo, tagline, Material social icon buttons), 4 link columns (Product, Company, Resources, Legal), bottom bar with copyright 2025 Traceback and "All systems operational" pill with pulsing lime dot

## DO / DONT
- do: enforce contrast pairings (`#150f23` on lime, `#ffffff` on `#79628c`, `#ffffff`/`#bfb3dd` on purple-black); use `#fefefe` if near-white surface is ever needed; use `IntersectionObserver` scroll-reveal that keeps content visible when JS is off
- dont: use `#000000` or `#ffffff` as background; use `#79628c` as text color on dark surfaces (fails contrast)
