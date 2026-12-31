# THEME: Modern Gradient SaaS
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2019-present startup landing page; vibrant gradient hero + soft blurred blobs, rounded cards, subtle shadows, gradient buttons, friendly geometric sans, optimistic, clean, conversion-focused, flat-platform
- brand: invented realistic B2B SaaS product (e.g., workflow/analytics platform "Pulseboard") with conversion-focused English copy; no lorem ipsum

## TOKENS
- light: default; `--color-bg: #fefefe` (`#ffffff` permitted only for elevated card/surface fills); `--color-surface`, `--color-surface-strong`, `--color-border`, `--color-text`, `--color-text-muted`, `--color-primary` (`#6d5bf6`), `--color-accent` (`#ff6fa5`); `--color-nav-bg: color-mix(in srgb, var(--color-surface) 75%, transparent)` (solid fallback before `color-mix()`); `--text-success: #12805c`; `--text-error: #d64550`; `--border-success: #12805c`; `--border-error: #d64550`; semantic aliases `--primary: var(--color-primary)`, `--secondary: var(--color-accent)`, `--bg-primary: var(--color-bg)`, `--bg-secondary: var(--color-surface-strong)`, `--text-primary: var(--color-text)`, `--text-secondary: var(--color-text-muted)`, `--border-default: var(--color-border)`; `--btn-gradient`; `--blob-field` with tokenized blob opacities; text-bearing gradients use contrast-safe stops (`linear-gradient(120deg, #6d5bf6, #ef4d8e)` or darkened accent via `color-mix`, >= 4.5:1 buttons, >= 3:1 large headline spans)
- dark: `html.dark` + `@media (prefers-color-scheme: dark)` scoped to `html:not(.dark):not(.light)`; `--color-bg: #14121f`; `--color-surface: #1b1830`; `--color-surface-strong: #252047`; `--color-border: #34305c`; `--color-text: #f5f4ff`; `--color-text-muted: #aba6c9`; `--color-primary: #8b7bff`; `--color-accent: #ff8fb8`; darkened shadow tokens and softened blob opacities; `localStorage` key e.g. `mgs-theme`
- shape: `--radius-lg`, `--shadow-md`, `--spacing-gap: var(--space-6)`, ~1200px max-width container, `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard`; blob drift >= 20s; progressive `IntersectionObserver` fade-up reveal (visible without JS; disabled on reduced motion)

## TYPOGRAPHY & ICONS
- fonts: `--font-sans` & `--font-display`: `Manrope` (400-800), fallback `Inter`; `JetBrains Mono` for numeric/stat accents; Google Fonts `<link>` + `preconnect`
- scale: fluid `clamp()` hero type mapped to `--text-*` scale
- icons: Google Material Symbols Rounded (`font-variation-settings` sizing; `light_mode`, `dark_mode`, `menu`, `star`, `check`, `expand_more`); no inline SVGs, icon fonts, or local icon files (including logos, avatars, social links)

## COMPONENT OVERRIDES
- btn: pill radius; hover `translateY(-2px)` + shadow shift; active `scale(0.97)`; `.btn--loading` CSS border-circle spinner (`aria-busy="true"`); `.btn-danger` distinct in both themes; success swaps to check icon
- card: `.card` uses `--color-surface` (never hardcoded `#fff`), subtle border, `--shadow-md`, `--radius-lg`; hover `translateY(-2px)` on interactive cards only; omit dead skeleton/empty CSS if unused
- other: custom CSS organized with `@layer` (base, components, sections, utilities); BEM extending `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`; `.input` focus uses `box-shadow: 0 0 0 4px color-mix(...)` on `--color-primary` with solid fallback before `color-mix()`

## SECTIONS
- header: sticky pill `.nav` (`--color-nav-bg`, backdrop blur, `--z-dropdown`), Material icon + wordmark, links, theme toggle (`aria-pressed`, dynamic `aria-label`, `light_mode`/`dark_mode`), "Get started" `.btn--primary`; mobile `menu` disclosure panel (focus first link on open; `Esc`/link click closes & returns focus)
- hero: animated blurred `--blob-field` (>= 20s drift, disabled on reduced motion), `.badge` announcement, `h1` with gradient-text span, subheadline, dual CTA (`.btn--primary` + secondary `.btn`), trust line ("No credit card required"), pure-CSS product mockup panel (gradient border, faux stat chips, gradient bars; no images/SVG), text-based social-proof strip
- features: eyebrow, `h2`, subcopy + 3 `.card`s with Material icon in gradient-tinted chip, title, description
- how_it_works: 3 numbered steps (gradient "01/02/03" badges), Material icons, connecting line on desktop, stacked on mobile
- testimonials: 3 cards on `--color-surface-strong`; CSS gradient-circle initial avatars; 5 filled Material `star` icons; quote, name, role
- pricing: Monthly/Annual segmented toggle (`aria-pressed`, "Save 20%" badge, `aria-live="polite"` price updates); 3 tiers, middle `.price-card--featured` with double `background-clip: padding-box/border-box` gradient border + "Most popular" badge + `.btn--primary`; Material `check` lists
- faq: `<details>`/`<summary>` `.faq-item` cards; `expand_more` rotates 180deg when `[open]`; animated reveal; optional JS exclusive-open + `Esc` close
- cta: gradient panel (`--btn-gradient`/blob field on `--color-surface-strong`), `h2`, subcopy, email `.input-group` (validate -> loading -> success check/`--text-success` or inline error; no reload/network call)
- footer: `--color-surface-strong` bg; brand column + 3-4 secondary columns (Product, Company, Resources, Legal); text-pill social links (no brand SVGs); copyright

## DO / DONT
- do: declare solid fallback before every `color-mix()`; de-hardcode `#fff` and `rgba(255,255,255,0.75)` into tokens; use contrast-safe gradient stops on text-bearing elements; validate Light and Dark contrast before delivery
- dont: put white text on un-darkened `#ff6fa5`; use inline SVGs for logos, avatars, or social icons; ship unused skeleton/empty CSS; use `#ffffff` for `--color-bg`
