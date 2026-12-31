# THEME: ClearInvoice SaaS Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 conversion-focused dark SaaS; full-opacity HLS video hero without overlay, 5px multicolor top bar, glowing orange CTA with sliding arrow
- brand: ClearInvoice (invoicing for freelancers & agencies: get paid faster, automated payment reminders, AI invoice drafting, real-time payment tracking); English only; dark-only (`:root` is dark; no light tokens, no theme toggle)

## TOKENS
- dark: `:root` (only theme); `--primary: #FF3300`; `--secondary: #EA580C`; `--gradient-primary: linear-gradient(135deg, #FF3300 0%, #EE7926 100%)`; `--gradient-topbar: linear-gradient(90deg, #ccccff 0%, #e7d04c 50%, #31fb78 100%)`; `--bg-primary: #000000`; `--bg-secondary: #0a0a0a`; `--surface-light: rgba(255,255,255,0.9)`; `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.65)`; `--text-on-light: #000000`; `--text-success: #31FB78`; `--text-error: #FF6B6B`; `--border-default: rgba(255,255,255,0.2)`; `--border-subtle: rgba(255,255,255,0.1)`; `--border-dark: rgba(0,0,0,0.05)`; `--border-error: #EF4444`; `--border-success: #31FB78`; star gold `#e7d04c`
- light: none (dark-only; if a near-white surface is ever needed use `#fefefe`, never `#ffffff`)
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.45)`; `--shadow-md: 0 12px 32px rgba(0,0,0,0.55)`; `--glow-primary: 0 0 48px rgba(234,88,12,0.35)`; `--spacing-gap: 1.5rem`
- motion: `--transition-fast: 200ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`; `--z-topbar: 1200`; `fade-up` (`opacity 0->1`, `translateY(16px)->0`) with `0 / 80 / 160 / 240 / 320ms` hero staggers; `IntersectionObserver` `.is-visible` on steps

## TYPOGRAPHY & ICONS
- fonts: `--font-heading: 'Switzer', 'Inter', sans-serif` (500-700 via Fontshare CDN `api.fontshare.com/v2/css?f[]=switzer@400,500,600,700&display=swap`); `--font-base: 'Geist', 'Inter', sans-serif` (400-600 via Google Fonts)
- scale: fluid `clamp()` headings; hero content max-width ~48rem, `min-height: 100svh`
- icons: Google Material Symbols Rounded (`font-variation-settings` for filled variants); glyphs: `receipt_long`, `arrow_forward`, `progress_activity`, `check_circle`, `close`, `menu`, `star`, `auto_awesome`, `notifications`, `insights`, `format_quote`, `expand_more`; photos allowed via documented placeholders (`i.pravatar.cc`, `picsum.photos`)

## COMPONENT OVERRIDES
- btn: `--radius-md`, weight 600, `--transition-fast` (200ms); `.btn--primary` (`--gradient-primary`, `--text-primary`, `1.5px solid var(--border-default)` inner stroke, `::before` glow `blur(24px); opacity: 0.2`, hover `scale(1.05)` + glow `opacity: 0.6` + sliding `arrow_forward` `translateX(-8px)->0` with reserved gap, focus `2px solid var(--text-primary)` `outline-offset: 3px`, loading rotating `progress_activity`); `.btn--secondary` (`--surface-light`, `--text-on-light`, `backdrop-filter: blur(12px)`, `1.5px solid var(--border-dark)`); `.btn--ghost` (transparent + `--border-default`); `.btn--danger` (`--text-error`/`--border-error`, distinct from orange primary)
- card: `--bg-secondary`, `1px solid var(--border-subtle)`, `--radius-lg`, `--shadow-sm`, `padding: 1.5rem`; `.card--skeleton` shimmer `linear-gradient(90deg, #111 25%, #1c1c1c 50%, #111 75%)`; `.card--empty` (`receipt_long` + 1-line guidance)
- other: Tailwind Play CDN for layout/spacing only (no inline `tailwind.config` script); BEM custom classes (`.btn--primary`, `.card--pricing`, `.faq__item`, `.hero__title`); input focus ring `0 0 0 3px rgba(234,88,12,0.35)`; "Watch demo" `.modal` (`rgba(0,0,0,0.7)`, `blur(8px)`, `--z-modal`, `200ms` open/close, buffering spinner, stream-error retry)

## SECTIONS
- extra: `gradient_topbar` fixed `height: 5px`, `--gradient-topbar`, `--z-topbar`, always above nav
- header: sticky nav, transparent over hero -> after 24px scroll `rgba(0,0,0,0.7)`, `backdrop-filter: blur(12px)`, `border-bottom: 1px solid var(--border-subtle)`; left `receipt_long` + "ClearInvoice" (Switzer 700); links (Features, How It Works, Testimonials, Pricing, FAQ); right compact `.btn--primary` "Start free"; mobile `menu` panel at `--z-dropdown`
- hero: full-bleed `<video>` (`inset: 0; object-fit: cover; opacity: 1; z-index: 0`, abstract dark fluid shapes ~14s loop, dark poster, NO dark overlay or scrim layer; subtle `text-shadow` on H1 allowed); `hls.js` pinned CDN + `const HLS_SRC` public test `.m3u8`, Safari native fallback, animated dark CSS gradient error fallback; content max-w ~48rem: eyebrow `.badge` ("New: AI invoice drafting"), Switzer H1 ("Invoices that get paid twice as fast"), Geist `--text-secondary` subcopy, `.btn--primary` ("Start free - 14-day trial") + `.btn--secondary` ("Watch demo" -> modal), social proof row (5 overlapping 40px circular avatars `margin-left: -12px`, `2px solid var(--bg-primary)` + "Trusted by 12,000+ freelancers and agencies" + 5 filled `star` icons `#e7d04c`), staggered `fade-up` 0/80/160/240/320ms
- features: 3-col -> 1-col; `.card` with Material icon in gradient-tinted rounded square (`auto_awesome`, `notifications`, `insights`), title, invoicing copy
- how_it_works: 3 steps; oversized Switzer numerals `01`/`02`/`03` with `--gradient-primary` `background-clip: text`, icon, short copy; desktop row joined by `--border-subtle` line, `.is-visible` staggered reveal
- testimonials: 3 `.card`s; `format_quote` icon, quote, 5 `#e7d04c` stars, avatar + name + role
- pricing: Starter (Free), Pro ($19/mo, highlighted), Agency ($49/mo); `check_circle` feature icons, missing features as `-`; Pro card has `1.5px` `--gradient-primary` double-background border, gradient "Most popular" `.badge`, desktop elevation, `.btn--primary` (others `.btn--ghost`)
- faq: 5-6 items; `<button aria-expanded aria-controls>`, `expand_more` rotating 180deg, `grid-template-rows: 0fr` -> `1fr`
- cta: `--bg-secondary` band with subtle radial orange glow (`opacity <= 0.2`) behind Switzer headline + subcopy; `.input-group` ("Work email", email input, `.btn--primary` "Get started") -> loading -> success + fixed bottom toast (`--z-toast`, `role="status"`, auto-dismiss 4s, `close` button)
- footer: brand + tagline; Product, Company, Resources, Legal columns; bottom bar "© 2025 ClearInvoice. All rights reserved." + Privacy/Terms/Status; text links or Material icons (no SVG brand marks)

## DO / DONT
- do: keep hero video at 100% opacity with zero scrim/overlay; reserve gap for sliding `.btn--primary` arrow so width stays fixed; pair `--surface-light` with `--text-on-light` (`#000000`)
- dont: add any dark overlay/gradient scrim over hero video; add inline `tailwind.config` script; ship light mode or theme toggle; use inline SVG brand marks
