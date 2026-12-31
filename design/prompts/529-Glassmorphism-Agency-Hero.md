# THEME: Glassmorphism Agency Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 premium dark digital agency; dark glassmorphism, 3-stop purple-pink gradient (`#FA93FA` -> `#C967E8` -> `#983AD6`), `mix-blend-mode: screen` HLS video overlapping behind headline, infinite white-inverted logo marquee, Zap glow badge
- brand: fictional premium digital agency (suggested: "Prisma Studio"); confident English agency copy (brand systems, web experiences, growth marketing); no lorem ipsum; only permitted placeholder is `HLS_SOURCE` constant

## TOKENS
- light: none; dark-only exception (`color-scheme: dark` in `:root`; no theme toggle or `localStorage` persistence required)
- dark: `--primary:#FA93FA` (pink); `--secondary:#C967E8` (medium purple); `--tertiary:#983AD6` (dark purple); `--gradient-brand:linear-gradient(135deg,#FA93FA,#C967E8,#983AD6)` (decorative fills, borders, glows, large display text >=3:1 only); `--gradient-cta:linear-gradient(135deg,#FA93FA,#C967E8)` (button-safe: `#010101` text >=4.5:1 on both stops); `--bg-primary:#010101`; `--bg-secondary:rgba(28,27,36,0.15)` (dark glass); `--bg-elevated:#0a0a10`; `--overlay-black:#010101`; `--text-primary:rgba(255,255,255,0.95)`; `--text-secondary:rgba(255,255,255,0.8)`; `--text-muted:rgba(255,255,255,0.55)`; `--text-success:#4ADE80`; `--text-error:#F87171`; `--border-default:rgba(255,255,255,0.05)`; `--border-strong:rgba(255,255,255,0.14)`; `--border-success:rgba(74,222,128,0.6)`; `--border-error:rgba(248,113,113,0.6)`; use `#fefefe` where white is needed (never pure `#ffffff` for surfaces)
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:20px`; `--radius-pill:999px`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.4)`; `--shadow-md:0 8px 32px rgba(0,0,0,0.5)`; `--glow-primary:0 0 48px rgba(201,103,232,0.35)`; `--glow-strong:0 0 64px rgba(250,147,250,0.45)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; marquee `translateX(-50%)` ~35s linear infinite (pause on hover); `prefers-reduced-motion` disables marquee, reveal transforms, and pauses video autoplay

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`); `--font-display:'Space Grotesk',sans-serif` (500-700); `--font-base:'Inter',sans-serif` (400-600)
- scale: H1 `clamp(2.75rem,7vw,5rem)` in `--font-display`; subhead `max-width:60ch`; Tailwind Play CDN `<script>` in `<head>` (no inline `tailwind.config`; utilities for layout/spacing/responsive only, custom BEM classes in `style.css` using `var(--...)`; arbitrary values like `-mt-[150px]` allowed for one-off effects)
- icons: Google Material Symbols Rounded via `<link>` (`font-variation-settings` FILL 1); Zap -> `bolt`; spinner `progress_activity`; mobile nav `menu`; FAQ `expand_more`; testimonials `format_quote`, `star`; pricing `check_circle`; CTA arrow `arrow_forward`; footer `alternate_email`, `rss_feed`, `chat_bubble`

## COMPONENT OVERRIDES
- btn: `--radius-pill`, font-weight 600; `.btn--primary` uses `--gradient-cta` + `#010101` text + hover brightness shift & `--glow-primary`; focus-visible `outline:2px solid var(--primary); outline-offset:3px` + glow; `.btn--ghost` glass bg + `--border-default` + light text; `.btn__icon-circle` gradient circle holding `arrow_forward` translating on hover
- card: `.card--glass` uses `--bg-secondary`, `backdrop-filter:blur(16px) saturate(140%)`, `1px solid var(--border-default)`, `--radius-lg`; hover `translateY(-2px)` + `--border-strong` + `--glow-primary`; `.card--skeleton` shimmer; place low-opacity purple/pink radial gradient ambient glow orbs (`aria-hidden="true"`) behind card grids so glass blur reads against `#010101`
- other: `.badge-pill` glass pill; FAQ uses `<details>`/`<summary>` with rotating `expand_more` on `[open]` (multiple items open allowed); email capture validates client-side with >=800ms simulated async loading -> success/error icon + text; no modals required

## SECTIONS
- header: sticky glass navbar (`backdrop-filter`, subtle bottom border, `--z-dropdown`); gradient logo mark + wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ) with `scroll-margin-top`, `.btn--primary` "Start a project", mobile `menu` toggling accessible slide-down glass panel
- hero: full-viewport centered flex column above video (`z-index` layering); `.badge-pill` containing ~10px-rounded `--gradient-cta` box (`--glow-primary`) with `#010101` `bolt` glyph + label; H1 gradient fill `linear-gradient(180deg,#fefefe 15%,#C967E8 70%,#FA93FA 100%)` with `-webkit-background-clip:text; background-clip:text; color:transparent` + `@supports` solid fallback; `--text-secondary` subhead; `.btn--primary` (with `.btn__icon-circle`) + `.btn--ghost`; below CTAs: HLS `<video muted autoplay loop playsinline>` (`width:100%; height:auto; mix-blend-mode:screen; margin-top:-150px; pointer-events:none; aria-hidden="true"`) pulling behind text, plus absolute overlay `linear-gradient(to bottom,#010101,transparent,#010101)` fading edges; `hls.js` v1 CDN with `HLS_SOURCE` (e.g. `https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8`, commented `// REPLACE with Cloudflare Stream HLS URL`), native Safari fallback, hide gracefully on fatal/unsupported error
- features: 3 `.card--glass` agency service cards (flex wrap -> column); glass gradient-tinted icon tile + Material Symbol, `<h3>`, description, hover lift + glow
- how_it_works: 3 steps (flex row -> column) with gradient step numerals (01/02/03) or gradient connector line, Material Symbols, concise copy
- testimonials: 3 `.card--glass` cards; `format_quote`, quote, 5 `star` glyphs (`aria-label` e.g. "Rated 5 out of 5"), gradient circle avatar with initials (no external images), name + role
- pricing: 3 tiers (flex row -> column); middle tier featured via padding-box/border-box gradient border (`background:linear-gradient(...) padding-box,var(--gradient-brand) border-box; border:1px solid transparent`), "Most popular" pill, `--glow-primary`, subtle lift, `.btn--primary` (flanking `.btn--ghost`); `check_circle` feature lists
- faq: 5-6 `<details>`/`<summary>` items with realistic agency Q&A
- cta: large glass panel with ambient gradient glow orbs; `<h2>` (gradient fill allowed), supporting copy, email capture form with `.btn--primary` submit + inline feedback
- footer: subtle top border; brand blurb + Material Symbol social row (`alternate_email`, `rss_feed`, `chat_bubble`), Company/Resources/Legal columns, dynamic year copyright, mini logo
- extra: infinite logo slider `.marquee` closing hero (`overflow:hidden`, transparent -> visible -> transparent edge mask); two identical groups (second `aria-hidden="true"`); fictional `--font-display` letter-spaced wordmarks + optional Material Symbols rendered pure white via `filter:brightness(0) invert(1)`, opacity 0.7 -> 1 on hover

## DO / DONT
- do: use strict BEM (`block__element--modifier`) for custom classes alongside Tailwind utilities; keep `overflow-x:clip` on `body` at 320px; keep page visually complete if HLS video fails
- dont: add an inline `tailwind.config` script; use raw inline SVGs or local icon files; use pure `#ffffff` surfaces; apply 3-stop `--gradient-brand` to small text or buttons
