# THEME: Fintech Elegance
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: clean, professional, developer-friendly; Corporate & SaaS; 2026+ global payments; data-focused layouts, modular elements, modern technical typography, subtle security glows, transaction status micro-interactions, API flow diagrams, money flow animations.
- brand: **Fluxpay** (fictional global payments platform for developers); real English copy; no external image files (build visuals from CSS, Material Symbols, text, initials circles for avatars).

## TOKENS
- light: `--primary: #635BFF` (fintech blue; white text passes AA ~4.6:1); `--primary-hover: #524AE6`; `--primary-soft: rgba(99,91,255,0.10)`; `--secondary: #00C48C` (green indicators/borders/glows); `--accent-warning: #FFC700` (pending status, stars; dark text on chips); `--bg-primary: #FFFFFF` (explicit source exception to `#fefefe`); `--bg-secondary: #F9F9F9`; `--text-primary: #242424`; `--text-secondary: #5B5B66`; `--text-success: #00795A` (AA text; `#00C48C` non-text); `--text-error: #D9263C` (AA text; `#FF4B4B` borders/indicators); `--border-default: #E6E6E6`; `--border-success: #00C48C`; `--border-error: #FF4B4B`; `--color-black: #000000` (footer/deepest surfaces); `--gradient-surface: linear-gradient(to bottom, #F9F9F9, #FFFFFF)`.
- dark: mirror in `.dark {}` and `@media (prefers-color-scheme: dark) { :root:not(.light) {} }`; persisted via `localStorage` (`fluxpay-theme`) + header toggle: `--primary: #7B74FF` (lightened for text/links; solid fills may keep `#635BFF` + white text); `--primary-hover: #8F89FF`; `--primary-soft: rgba(123,116,255,0.16)`; `--secondary: #00D496`; `--bg-primary: #0E0E14`; `--bg-secondary: #17171F`; `--text-primary: #F5F5F7`; `--text-secondary: #A6A6B3`; `--text-success: #00C48C`; `--text-error: #FF6B6B`; `--border-default: #2B2B36`; `--border-error: #FF6B6B`; `--gradient-surface: linear-gradient(to bottom, #17171F, #0E0E14)`.
- shape: `--radius-sm: 4px`; `--radius-md: 6px`; `--radius-lg: 14px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.10)` (dark alpha 0.45); `--shadow-md: 0 12px 32px rgba(0,0,0,0.12)` (dark alpha 0.55); `--glow-primary: 0 0 24px rgba(99,91,255,0.28)` (dark 0.40); `--glow-success: 0 0 24px rgba(0,196,140,0.28)` (dark 0.40); `--spacing-xs: 0.5rem`; `--spacing-gap: 1rem`; `--spacing-md: 1.5rem`; `--spacing-lg: 2rem`; `--spacing-xl: 4rem`; `--z-header: 100`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; container max-width ~1152px.
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: all 0.3s ease-in-out`; `--ease-standard: ease-in-out`; `prefers-reduced-motion` disables flow animations, pulses, transforms, scroll reveals, smooth scrolling with static fallbacks.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + preconnect: `--font-base: 'Inter', sans-serif` (400/500/600/700/800); `--font-mono: 'JetBrains Mono', monospace` (400/500; code snippets, API keys, amounts, stats); framework-free custom CSS in `style.css`; BEM naming except verbatim `.api-flow-animation` and `.transaction-status-indicator`.
- scale: fluid `clamp()` sizing; `scroll-margin-top` on anchored sections.
- icons: Google Material Symbols (one consistent style: Rounded or Outlined): `public`, `code`, `shield`, `key`, `rocket_launch`, `check_circle`, `error`, `schedule`, `star`, `dark_mode`, `light_mode`, `menu`, `close`, `expand_more`, `arrow_forward`, `progress_activity`.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg, white text), `.btn--secondary` (transparent, `1px solid var(--border-default)`, `--text-primary`, hover `--bg-secondary`), `.btn--danger` (if needed, distinct in both themes); `--radius-md`, font-weight 600, `--transition-normal`; `.is-loading` rotating `progress_activity`.
- card: `--bg-primary` surface, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` (interactive/elevated cards); focus-within border `--primary` + `--glow-primary`; `.skeleton` shimmer for initial hero transaction card render.
- other:
  - input: focus border `--primary` + `--primary-soft` ring; valid `--border-success` + `check_circle`; invalid `--border-error` + `error` + `--text-error`.
  - faq: `grid-template-rows: 0fr -> 1fr` CSS expansion, rotating `expand_more`.
  - modal: optional "Contact sales" modal (opening/open/loading/success/error/closing) OR functional `mailto:` anchor on Enterprise CTA.
  - signature_effects: `.api-flow-animation` (flex node chips + CSS connector lines with animated traveling dots, vertical mobile, static reduced motion); `.transaction-status-indicator` (pulsing dot + icon + label cycling `#FFC700`/`schedule`/"Processing" -> green/`check_circle`/"Payment successful" every ~4s with `aria-live="polite"`); security glow (`--glow-success`/`--glow-primary` on security card icon & badges); money flow animation (shared traveling-dot keyframes on How It Works).

## SECTIONS
- header: sticky (`--z-header`); Material Symbol + "Fluxpay" wordmark, nav links (Features, How It Works, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, dynamic `aria-label`), "Get started" primary button, mobile hamburger (`--z-dropdown`, `aria-expanded`), skip link.
- hero: chip badge ("Now supporting 135+ currencies"), `h1` ("Global payments, one API."), subheadline, dual CTAs ("Start integrating" primary / "Read the docs" secondary), 3 trust stat chips (99.99% uptime, 135+ currencies, PCI DSS Level 1), visual cluster: `.api-flow-animation` card (Your app -> Fluxpay API -> Global payout) + `.transaction-status-indicator` card (mono-font amount cycling status) + styled `<pre><code>` API snippet card (mono font, muted token colors, no JS syntax highlighter).
- features: 3 cards: Global Coverage (`public`), Developer-First API (`code`), Bank-Grade Security (`shield` with subtle security glow).
- how_it_works: 3 numbered steps (Create your account -> Integrate in an afternoon -> Go live globally) connected by flow line with traveling money-flow dots (horizontal desktop, vertical mobile).
- testimonials: 3 quote cards with 5-star ratings (`star`, `#FFC700`, `aria-label`), initials avatar circles, name, role, company.
- pricing: 3 tiers: Starter (pay-as-you-go, secondary CTA), Growth ("Most popular" badge, primary CTA, elevated border/shadow), Enterprise (custom, "Contact sales" modal or `mailto:`); `check_circle` feature lists.
- faq: 5-6 items (integration time, countries/currencies, security compliance, fees, refunds/disputes, support); rotating `expand_more` accordion.
- cta: primary-tinted gradient band, headline ("Start accepting payments in minutes"), email capture `.input-group` + submit button (loading -> success/error).
- footer: inverted dark (`#242424` bg, light text in light mode; near-black in dark mode); brand + tagline, 4 link columns (Product, Developers, Company, Legal; `href="#"` stubs ok), "All systems operational" `.transaction-status-indicator` chip with pulsing green dot, dynamic copyright year.

## DO / DONT
- do: preserve `.api-flow-animation` and `.transaction-status-indicator` class names verbatim; pair every status with dot/icon + text (AA contrast in both modes); keep content visible without JS.
- dont: never use CSS frameworks, JS syntax highlighters, external image files, `#ffffff` outside light `--bg-primary`/`--gradient-surface` exception, inline scripts/styles, or dead Enterprise buttons.
