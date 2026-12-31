# THEME: Apple HIG (pre-Liquid flat)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cupertino / iOS 7-18 / macOS pre-Tahoe (2013-2025); Deference (content over chrome), translucent vibrancy nav, `0.5px` hairline separators, subtle depth, blur/vibrancy accents, generous spacing, flat system controls
- brand: `"Cadence"` - calm, focused productivity app for individuals and small teams; Apple marketing voice: short declarative sentence-case headlines, zero exclamation marks, zero hype, `"Learn more >"` chevron link pattern

## TOKENS
- light: `:root` (`color-scheme: light`); `--primary: #007aff`; `--secondary: #34c759`; `--bg-primary: #f2f2f7`; `--bg-secondary: #ffffff` (explicit exception for card/surface fills only; any other near-white must be `#fefefe`); `--bg-tertiary: #f9f9fb`; `--text-primary: #1c1c1e`; `--text-secondary: #6e6e73`; `--text-success: #1a7a34`; `--text-error: #d70015`; `--fill-success: #34c759`; `--fill-error: #ff3b30`; `--border-default: rgba(60,60,67,0.29)`; `--border-success: #34c759`; `--border-error: #ff3b30`; `--vibrancy: rgba(255,255,255,0.72)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`color-scheme: dark`; `localStorage` key `cadence-theme` + live system listener when unset); `--primary: #0a84ff`; `--secondary: #30d158`; `--bg-primary: #000000`; `--bg-secondary: #1c1c1e`; `--bg-tertiary: #2c2c2e`; `--text-primary: #f2f2f7`; `--text-secondary: #98989d`; `--text-success: #30d158`; `--text-error: #ff453a`; `--fill-success: #30d158`; `--fill-error: #ff453a`; `--border-default: rgba(84,84,88,0.65)`; `--border-success: #30d158`; `--border-error: #ff453a`; `--vibrancy: rgba(28,28,30,0.72)`
- shape: `--radius-sm: 8px; --radius-md: 14px; --radius-lg: 20px; --radius-pill: 999px`; light shadows `--shadow-sm: 0 1px 3px rgba(0,0,0,.06); --shadow-md: 0 4px 14px rgba(0,0,0,.08); --shadow-lg: 0 12px 32px rgba(0,0,0,.12)`; dark shadows `0 1px 3px rgba(0,0,0,.4)` / `0 4px 14px rgba(0,0,0,.45)` / `0 12px 32px rgba(0,0,0,.55)`; `--blur-backdrop: 20px`; `--hairline: 0.5px solid var(--border-default)`; `--spacing-gap: 16px`, `--space-1`..`--space-24` (4-96px); `.container { max-width: 1100px; }`; sections `padding-block: clamp(64px, 10vw, 96px)`; `--z-nav: 100; --z-dropdown: 200; --z-modal: 300; --z-toast: 400`
- motion: `--transition-fast: 150ms; --transition-normal: 250ms; --ease-standard: cubic-bezier(0.25, 0.1, 0.25, 1)`; `.reveal` -> `.is-visible` scroll-reveal (`opacity 0->1`, `translateY(12px)->0`); optional gentle hero window float; reduced motion disables reveals, shimmer, float, smooth scroll, and chevron rotation

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400/500/600/700) fallback after native SF Pro: `--font-base: -apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Helvetica Neue', Arial, sans-serif; --font-display: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Inter', sans-serif; --font-mono: 'SF Mono', ui-monospace, monospace`; tracking `-0.02em` at `--text-2xl`+
- scale: `--text-xs`..`--text-5xl` (`0.75rem`..`4rem`); H1 `clamp(2.5rem, 6vw, 4rem)`
- icons: Google Material Symbols Rounded (`opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200`, base `'FILL' 0, 'wght' 500, 'GRAD' 0, 'opsz' 24`: `dark_mode`/`light_mode`, `menu`, `chevron_right`, `close`, `format_quote`, `check`, `expand_more`)

## COMPONENT OVERRIDES
- btn: `--radius-pill`, weight 600, min 44x44px; `.btn--primary` (`--primary` fill, white text), `.btn--secondary` (`--bg-tertiary`, `--primary` text), `.btn--link` (transparent, `--primary` text + trailing `chevron_right`), `.btn--danger` (`--fill-error`, white text); hover `opacity: 0.85`; `:focus-visible { outline: 3px solid color-mix(in srgb, var(--primary) 50%, transparent); outline-offset: 2px; }`; `:active { transform: scale(0.97); }`; `.btn--success`/`.btn--error` use `--fill-success`/`--fill-error` icons
- card: `--bg-secondary`, `--radius-lg`, `--space-6` padding, `--shadow-md`, `--hairline` border; feature cards static (deference), `.card--interactive:hover` `translateY(-2px)` + `--shadow-lg`; `:focus-within` border `--primary`; `.skeleton` shimmer over `--bg-tertiary`
- other: `.input` focus `box-shadow: 0 0 0 4px color-mix(in srgb, var(--primary) 20%, transparent)`; `<dialog class="modal">` with `::backdrop` dim + `backdrop-filter: blur(var(--blur-backdrop))`, max-width 480px, fade+scale `0.96` open/close; `.toast` fixed top-center, vibrancy + blur, `--radius-pill`, `--shadow-lg`, `--z-toast`, 4s auto-dismiss; `style.css` structured via `@layer tokens, base, layout, components, utilities;` (no Tailwind CDN)

## SECTIONS
- header: fixed `--z-nav`, `background: var(--vibrancy); backdrop-filter: blur(var(--blur-backdrop)) saturate(1.8)` + `-webkit-` + `@supports` solid `--bg-secondary` fallback, `--hairline` bottom border; Material Symbol + `"Cadence"`, links (`opacity: .7` hover), theme toggle, `.btn--primary` `"Get started"`, mobile `menu` dropdown at `--z-dropdown` with hairline separators
- hero: centered, `--space-24` top padding, fluid H1, subhead max-width `34rem`, `.btn--primary` `"Get started"` + `.btn--link` `"Learn more >"`; below: CSS-only `.hero__visual` app-window mockup (hairline border, `--radius-lg`, `--shadow-lg`, traffic lights `#ff5f57`/`#febc2e`/`#28c840`, sidebar, skeleton content bars, subtle radial `color-mix(in srgb, var(--primary) 8%, transparent)` backdrop tint)
- features: 3 static `.card`s in `.grid-3` (`gap: --space-6`), 48px tinted icon square (`--radius-md`, `color-mix(in srgb, var(--primary) 12%, transparent)`), `h3`, body
- how_it_works: 3 steps, 32px tinted numeral circle (600 weight `--primary`), `h3`, text, desktop-only hairline connector
- testimonials: 3 `.card`s with `format_quote`, `--text-lg` quote, 44px CSS monogram circle (`color-mix(in srgb, var(--primary) 15%, transparent)`), name + role
- pricing: iOS segmented billing control (`--bg-tertiary` pill, `--hairline`, sliding white selection pill with `--shadow-sm`, `aria-pressed`, `aria-live` price updates); 3 tiers (Free / Pro / Team); middle card `1px solid var(--primary)` + `--shadow-lg` + tokenized `.badge` `"Most Popular"` (`color-mix(in srgb, var(--secondary) 15%, var(--bg-secondary))`, `--text-success`); hairline feature separators + `--secondary` `check`
- faq: centered max-width `720px`, 5-6 Q&As, `expand_more` chevron + `grid-template-rows: 0fr -> 1fr`, hairline separators, `"Contact us >"` `.btn--link` opens `<dialog>` contact modal
- cta: centered H2 + inline `.input` (`flex: 1; min-width: 240px`) + `.btn--primary` `"Get early access"` + `.toast`
- footer: `--hairline` top border on `--bg-primary`, brand blurb + 3 link columns (Product, Company, Legal), copyright `"© 2025 Cadence."` + muted legal links

## DO / DONT
- do: use `color-mix()`, `--vibrancy` + `backdrop-filter` with `@supports` fallback, and `--hairline` borders; keep `<script src="script.js" defer></script>` as the single script tag
- dont: load Tailwind CDN or inline scripts, use exclamation marks or hype in copy, use external images or inline SVGs, or add hover lift to static feature cards
