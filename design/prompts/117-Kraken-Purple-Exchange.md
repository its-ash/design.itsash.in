# THEME: Kraken Purple Exchange
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 crypto trading; clean near-white canvas, commanding Kraken Purple accent, cool blue-gray neutral scale, whisper shadows, 12px radius (rounded, never pill), green success badges, purple-subtle tinted buttons; Dark Tech & Cyber variant (crisp 1px borders, mono-style stat numerals, glowing purple-on-near-black dark mode)
- brand: "Kraken" wordmark ("Kraken Purple Exchange"); all user-facing copy in polished, realistic English (translate Portuguese source guidance to English); plausible metrics; no lorem ipsum

## TOKENS
- light: default `:root`; `--primary: #7132f5` (Kraken Purple); `--primary-dark: #5741d8`; `--primary-deep: #5b1ecf`; `--primary-subtle: rgba(133,91,251,0.16)`; `--bg-primary: #fefefe` (canvas override over source `#ffffff`); `--bg-secondary: #ffffff` (elevated card surfaces); `--text-primary: #101114`; `--text-secondary: #686b82` (darken to ~`#55586e` if needed for WCAG AA on `#fefefe`); `--text-muted: #9497a9`; `--text-success: #149e61`; `--text-error: #d92d20`; `--success-subtle: rgba(20,158,97,0.16)`; `--border-default: #dedee5`; `--border-error`; `--border-success`
- dark: mandatory despite source "Not Recommended"; `@media (prefers-color-scheme: dark)` + `.dark` class + header toggle (`localStorage`, `prefers-color-scheme` fallback); `--bg-primary: #101114`; `--bg-secondary: #17181d`; `--text-primary: #f4f4f7`; `--text-secondary: #9497a9`; `--border-default: #26272e`; retain `#7132f5` fills/surfaces, lighten purple text (e.g. `#9d7bff`) for WCAG AA; re-tuned shadows (`rgba(0,0,0,0.5)` or purple glow `rgba(113,50,245,0.25)`)
- shape: `--radius-sm: 8px`; `--radius-md: 12px` (signature Kraken radius, rounded never pill); `--radius-lg: 16px`; `--shadow-sm: 0 4px 24px rgba(0,0,0,0.03)` (whisper shadow); `--shadow-md: 0 8px 32px rgba(0,0,0,0.06)`; `--spacing-gap`; `1200px` max-width container; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` scroll-reveal (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only (`system-ui` only as final fallback, overriding source `system-ui`); `--font-display: Space Grotesk` (500, 700); `--font-base: Inter` (400, 500, 600, 700); optional `Roboto Mono` for tickers/stat numerals
- scale: display headings `48px` (`clamp()` fluid), weight `700`, `letter-spacing: -1px`; body/UI `16px`, weights `400-600`
- icons: Google Material Symbols (Rounded); signature glyphs `dark_mode`, `light_mode`, `progress_activity`, `close`, `shield`, `lock`, `trending_up`, `bolt`, `payments`

## COMPONENT OVERRIDES
- btn: `padding: ~0.75rem 1.5rem`; `border-radius: 12px`; weight `600`; active `scale(0.97)`; `.btn--primary` (`--primary` bg, white text, hover `--primary-dark` + shadow lift); `.btn--subtle` (`rgba(133,91,251,0.16)` bg, `--primary-dark` text, hover deepens tint); `.btn--outline` (`1px --border-default`); `.btn--danger` (distinct red in both themes); loading uses spinning `progress_activity` or CSS spinner
- card: `--bg-secondary`; `1px --border-default`; `12px` radius; `--shadow-sm` (hover `-2px` + `--shadow-md`); focus-within highlights border to `--primary`
- other: Tailwind CSS (`@layer`/`@apply`) or clean custom CSS mapped to CSS variables; BEM exclusively; green success badges (`rgba(20,158,97,0.16)` bg, `#149e61` text + check icon); mobile nav & optional "Watch demo" modal drawer

## SECTIONS
- header: sticky; "Kraken" wordmark in `--font-display`; anchor links (Features, How It Works, Pricing, FAQ); `.btn--subtle` "Sign In"; `.btn--primary` "Get Started"; Material theme toggle; hamburger -> modal drawer on mobile
- hero: subtle low-opacity purple radial glow behind hero (pure CSS, no SVG/images); green success live badge ("Live: 24/7 global trading"); `48px/700/-1px` display H1 + subcopy; primary CTA "Create Free Account" + subtle CTA "Explore Markets"; trust stat bar ("$207B quarterly volume", "200+ supported assets", "10M+ clients", "24/7 support"); CSS-built trading panel visual (gradient chart bars, ticker rows, no SVG)
- features: 3 cards: Security & Custody (`shield`/`lock`), Deep Liquidity & Pro Execution (`trending_up`/`bolt`), Low Transparent Fees (`payments`); each icon in purple-subtle tinted badge
- how_it_works: 3 steps: 1. Create & verify your account, 2. Deposit fiat or crypto, 3. Trade with pro-grade tools; purple numbered markers with connector line; stack on mobile
- testimonials: 3 quote cards with 5-star Material Symbol ratings, CSS initial-circle avatars, English names and roles
- pricing: 3 tiers: Starter (Free), Pro (highlighted with purple "Most Popular" badge), Institutional; included features use `#149e61` check icons, excluded muted; per-tier CTAs
- faq: accessible accordion with 5-6 real Q&As (fees, security, deposit methods, supported assets, support, regulation)
- cta: full-bleed purple gradient band (`#7132f5` -> `#5741d8`), white display headline, white button with purple text, optional email capture input
- footer: brand + tagline; 4 secondary link columns (Product, Company, Support, Legal); Material Symbols social icons; copyright + short crypto-risk disclaimer in muted text

## DO / DONT
- do: default to light mode on `#fefefe`; keep `12px` rounded signature radius (never pill); build trading panel and hero glow in pure CSS
- dont: use pure `#ffffff` as page canvas; omit dark mode or theme toggle; use raw inline SVGs or local icon files
