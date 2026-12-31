# THEME: Cyberprep
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: optimistic cyberpunk; retrofuturism (1990s-present, Frutiger-adjacent); clean, bright, safe high-tech future; white/aqua/green palette; glossy top-lit gradient sheen (bright highlight fading to aqua surface) on nav, cards, primary buttons; refs: Mirror's Edge, early-2000s tech ads
- brand: fictional consumer AI companion / smart-living platform "Halcyon"; friendly, calm everyday tone; original English copy only

## TOKENS
- light: preserve full Cyberprep token sheet (`--color-*`, `--glossy-fill`, `--aqua-gradient`, `--shadow-inset-hi`) with `--color-surface: #fefefe` (adjusted from `#ffffff`); `--color-on-gradient: #052226` (dark teal ink on `--aqua-gradient` & `.badge`); semantic map `--primary: var(--color-primary); --secondary: var(--color-accent); --bg-primary: var(--color-bg); --bg-secondary: var(--color-surface-strong); --text-primary: var(--color-text); --text-secondary: var(--color-text-muted); --border-default: var(--color-border); --text-success: #0f7a3d; --text-error: #b3261e; --border-success: #2f9e63; --border-error: #e0655a`
- dark: mandatory (`.dark` on `<html>` + `@media (prefers-color-scheme: dark) { :root:not(.light) }`, `localStorage` key `cyberprep-theme`): `--color-bg: #062a2e; --color-surface: #0b3a40; --color-surface-strong: #10494f; --color-border: #21646c; --color-text: #e0f6f8; --color-text-muted: #9cc9ce; --color-primary: #2fd0de; --color-accent: #4ae08f; --color-glossy-hi: rgba(255,255,255,0.10); --glossy-fill: linear-gradient(180deg, rgba(255,255,255,0.08) 0%, var(--color-surface) 45%, var(--color-surface-strong) 100%); --shadow-sm: 0 2px 8px rgba(0,0,0,0.35); --shadow-md: 0 8px 20px rgba(0,0,0,0.40); --shadow-lg: 0 16px 36px rgba(0,0,0,0.45); --shadow-inset-hi: inset 0 1px 0 rgba(255,255,255,0.12); --text-success: #5eeaa0; --text-error: #ff9d94; --border-success: #2c8f63; --border-error: #c9645c; --color-on-gradient: #052226`
- shape: `--radius-*`, `--shadow-*`, `--space-*`, `--spacing-gap: var(--space-6)`, `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; framework-free CSS in `@layer` (`tokens`, `base`, `components`, `sections`, `utilities`); BEM extending `.nav`, `.btn`, `.card`, `.input`, `.badge`
- motion: `--ease-standard`, `--transition-fast: 150ms var(--ease-standard)`, `--transition-normal: 250ms var(--ease-standard)`; `scroll-behavior: smooth` inside `prefers-reduced-motion: no-preference`; `scroll-margin-top` on anchored sections; optional `IntersectionObserver` reveals

## TYPOGRAPHY & ICONS
- fonts: Google Fonts v2 (`preconnect`) replacing Segoe/Frutiger/Eurostile; `--font-base: 'Nunito Sans', 'Segoe UI', system-ui, sans-serif` (400/600/700/800); `--font-display: 'Michroma', 'Segoe UI', sans-serif` (logo, hero H1, section titles, tier names; uppercase, slight tracking); `--font-mono: 'Space Mono', ui-monospace, monospace` (eyebrows, step numbers, prices, chips)
- scale: `--text-*` with moderate `clamp()` on `--font-display` (Michroma is wide); breakpoints ~640px, 768px, 1024px (no overflow at 320px)
- icons: Google Material Symbols Outlined only; toggle `light_mode`/`dark_mode`; mobile nav `menu`/`close`; feedback `check_circle`, `error`, `expand_more`; features `bolt`, `shield`, `eco`; testimonials `format_quote`, `person`, stars

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--aqua-gradient` with `--color-on-gradient` (`#052226`) ink; hover `translateY(-1px)` + `--shadow-md`; active `translateY(0) scale(0.97)`; `.btn--ghost`, `.btn--danger` (`--text-error`/`--border-error`); `.btn--loading` pure-CSS `::after` spinner
- card: `--glossy-fill`, `--border-default`, `--radius-lg`, `--shadow-md` + `--shadow-inset-hi`; hover `translateY(-2px)` / `--shadow-lg`; `:focus-within` `--primary` border; variants `.card--feature`, `.card--testimonial`, `.card--pricing`, `.card--pricing--featured`, `.card--cta`, `.card--skeleton`, `.card--empty`
- other: `.badge` uses `--color-on-gradient` ink; `.input` focus `--primary` border + 3px aqua ring; FAQ `.faq-item__toggle` + `.faq-item__panel` (`grid-template-rows: 0fr -> 1fr`)

## SECTIONS
- header: sticky glossy pill `.nav` (`--z-dropdown`), Michroma "HALCYON", links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, "Get started" CTA; <768px disclosure menu (`menu`/`close`)
- hero: Space Mono eyebrow `.badge`, Michroma H1, subcopy, primary CTA + `.btn--ghost`; CSS-only artwork (`aria-hidden="true"`): glossy aqua-sheen panel with stylized assistant mock (bubbles in `--color-surface-strong`) + floating Space Mono/icon chips (e.g. "AIR QUALITY · GOOD"), repositioned/hidden on mobile
- features: 3 `.card--feature` cards (seamless integration, privacy by design, sustainable living) with glossy icon chips (`bolt`, `shield`, `eco`)
- how_it_works: 3 steps with Space Mono glossy chips (`01`/`02`/`03`), Material Symbol, title + copy; CSS dashed connector on desktop, vertical stack on mobile
- testimonials: 3 `.card--testimonial` cards with `format_quote`, quote, star rating (`aria-hidden` icons + accessible text e.g. "Rated 5 out of 5"), glossy circular `person` avatar chip, name + role
- pricing: 3 tiers (Free, Plus, Pro) with Space Mono prices & `check_circle` lists; middle "Plus" `.card--pricing--featured` adds "Most popular" `.badge`, elevated shadow, `--aqua-gradient` top bar, primary CTA
- faq: 5-6 accordion items inside max-width glossy `.card`
- cta: large `.card--cta` with glossy sheen, Michroma headline, email `.input-group` (simulated ~900ms loading -> success "You're on the list, welcome to the future." + `check_circle` or inline error, `aria-live`)
- footer: brand + tagline, 3 link columns (Product, Company, Support; `#` hrefs allowed), optional social icon buttons (`aria-label`), copyright with current year

## DO / DONT
- do: enforce `--z-dropdown`/`--z-modal`/`--z-toast` (no raw z-index); use `cyberprep-theme` in `localStorage`; verify AA contrast in both modes
- dont: add any CSS framework; use white text on `--aqua-gradient`; use inline SVGs, local icons, or external avatar images
