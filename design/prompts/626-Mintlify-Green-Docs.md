# THEME: Mintlify Green Docs
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 developer-documentation aesthetic; white canvas, Brand Green (`#18E299`) accents, atmospheric radial gradient hero, ultra-round corners
- brand: developer documentation platform; realistic English docs copy (e.g. "Instant Search", "Auto-generated API Reference", "MDX-powered Components", pricing `$0` / `$20` / custom)

## TOKENS
- light: canonical presentation: `--primary: #18E299` (Brand Green); `--primary-deep: #0fa76e`; `--primary-light: #d4fae8`; `--bg-primary: #fefefe`; `--bg-secondary: #f7f7f7`; `--text-primary: #0d0d0d`; `--text-secondary: #666666`; `--text-tertiary: #333333`; `--text-success: #0fa76e`; `--text-error: #d33`; `--border-default: rgba(0,0,0,0.05)`; `--border-error`, `--border-success`; green buttons pair `#18E299` with `#0d0d0d` text
- dark: mandatory fallback (spec marks Not Recommended): `--bg-primary: #0d0d0d`; `--bg-secondary: #1a1a1a`; `--text-primary: #f5f5f5`; `--text-secondary: #a3a3a3`; `--border-default: rgba(255,255,255,0.08)`; keep `--primary: #18E299` paired with near-black text on green buttons; `@media (prefers-color-scheme: dark)` + `html.dark` (`localStorage` key `theme`)
- shape: `--radius-sm: 12px`; `--radius-md: 16px` (containers/cards); `--radius-lg: 24px` (featured cards/hero preview); `--radius-pill: 9999px` (buttons); `--shadow-sm`, `--shadow-md` (soft green-tinted hover `rgba(24,226,153,0.15)`); `--spacing-gap`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; wrap motion in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (weights 400, 500, 600); `--font-mono: 'Geist Mono', monospace` (Google Fonts)
- scale: display headings `64px`/600, `letter-spacing: -1.28px`; section headings ~`40px`/600, `letter-spacing: -0.8px`; body `400`; UI labels `500`; technical eyebrows/labels (`v2.4 · DOCS`) in Geist Mono uppercase, 12-13px, `letter-spacing: 0.6px`
- icons: Google Material Symbols exclusively (`dark_mode`/`light_mode`, check, chevron, social icons)

## COMPONENT OVERRIDES
- btn: `--radius-pill` (`9999px`); primary `--primary` fill + `#0d0d0d` text; secondary/ghost transparent + `var(--border-default)`; hover brightness shift + `--shadow-md` green shadow; focus `outline: 2px solid var(--primary); outline-offset: 2px;`; active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary` or `#fefefe`/`white`, `1px solid var(--border-default)`, `--radius-md` (16px) default, `--radius-lg` (24px) featured; hover `translateY(-2px)` + shadow shift; `:focus-within` green border; feature cards use Material Symbol inside `--primary-light` rounded badge + Geist Mono eyebrow + 600 heading + 400 body
- other: Tailwind CDN (`https://cdn.tailwindcss.com`) mapped to tokens or custom CSS (single convention: BEM or fixed utility set); FAQ `<button aria-expanded>` toggling panel via `max-height` transition (`--transition-normal`) + rotating chevron Material Symbol

## SECTIONS
- header: navbar with fixed top-right theme toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: full-width atmospheric green-white gradient (layered radial gradients `--primary-light` -> transparent soft cloud, no images); Geist Mono eyebrow (`DOCS · v2.4`); 64px/600/-1.28px headline; `--text-secondary` subtitle; primary + ghost buttons; floating mock code/docs preview card (`--radius-lg`, `--shadow-md`, Geist Mono)
- features: 3 cards (col -> multi-col at 768px/1024px) with `--primary-light` icon badge, mono eyebrow, 600 heading, 400 body
- how_it_works: 3 numbered steps responsive at 768px/1024px
- testimonials: 3 cards with realistic names and roles
- pricing: 3 tiers (`$0` / `$20` / custom); middle tier featured with `--radius-lg`, `1.5px solid var(--primary)` border, Geist Mono `MOST POPULAR` badge, check Material Symbols, CTA button
- faq: 5-6 realistic questions in `<button aria-expanded>` accordion
- cta: final conversion band matching green/light aesthetic
- footer: mobile col / desktop row; brand mark, secondary link groups (`Product`, `Resources`, `Company`), bottom bar with copyright + Material Symbol social links

## DO / DONT
- do: pair `#18E299` buttons with `#0d0d0d` dark text for WCAG AA contrast; build atmospheric hero depth with layered `--primary-light` radial gradients and the floating Geist Mono docs preview card
- dont: place white/light text on `#18E299` buttons, add hero raster images, mix BEM and non-BEM naming, or skip the mandatory dark-mode fallback
