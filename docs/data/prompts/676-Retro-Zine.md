# THEME: Retro Zine
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Riso-print, lo-fi, underground, crafted, 1980s editorial; "Daylight Edition" (light) / "Midnight Edition" (dark)
- brand: "PAPER RIOT", DIY zine publishing kit (templates, riso-style printing, indie distribution); punchy underground-zine English copy; `localStorage` key `retro-zine-theme`

## TOKENS
- light: `--primary: #4A7A50` (forest green, sole decorative accent); `--secondary: #C8B99A` (darker beige band); `--primary-deep: #3A6340` (AA green surface for text-on-green panels); `--bg-primary: #EDE5CC` (beige paper); `--bg-secondary: #F4EFE6` (cream card surface, theme's "white"); `--text-primary: #1A1A1A` (ink); `--text-secondary: #5C5344` (muted warm ink); `--text-success: #008F4D`; `--text-error: #B3362B`; `--border-default: #1A1A1A`; `--border-success: #008F4D`; `--border-error: #B3362B`; `--shadow-ink: #1A1A1A`; `#FEFEFE` only if pure highlight unavoidable
- dark: Midnight Edition (`@media (prefers-color-scheme: dark)` + `.theme-dark`): `--bg-primary: #211E18`; `--bg-secondary: #2C2820`; `--secondary: #171510`; `--text-primary: #F4EFE6`; `--text-secondary: #B8A98A`; `--primary: #00A85D` (>=4.5:1 on dark paper); `--primary-deep: #008F4D`; `--text-error: #E85D4A`; `--border-default: #F4EFE6`; `--border-error: #E85D4A`; `--border-success: #00A85D`; `--shadow-ink: rgba(244, 239, 230, 0.35)`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; default border `2px solid var(--border-default)`; `--shadow-sm: 2px 2px 0 var(--shadow-ink)`; `--shadow-md: 5px 5px 0 var(--shadow-ink)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 200ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2, 0, 0.2, 1)`; reduced-motion removes lifts, rotations, spins, shimmer (color/opacity only)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bebas Neue', sans-serif`; `--font-hand: 'Caveat', cursive`; `--font-body: 'Space Mono', monospace`; Google Fonts `<link>` + `preconnect`
- scale: hero `clamp(3.5rem, 10vw, 7rem)` Bebas uppercase (`letter-spacing: 0.02em`); section headings `clamp(2rem, 5vw, 4rem)`; Caveat subheads `clamp(1.4rem, 3vw, 2rem)` (`transform: rotate(-2deg)` on decorative annotations); Space Mono body `1rem / 1.7`, max `65ch`; `#4A7A50` text on `#EDE5CC` only >=24px or >=19px bold; optional display hover 2px-offset green `text-shadow` (riso misregistration)
- icons: Google Material Symbols (Outlined) only; glyphs: `dark_mode`, `light_mode`, `expand_more`, `progress_activity`, `check_circle`, `error`

## COMPONENT OVERRIDES
- btn: Bebas uppercase labels, `2px solid var(--border-default)`, `--shadow-sm`; `.btn--primary` green bg + cream text; `.btn--secondary` transparent + ink border; `.btn--danger` error-red border/text (never green); hover shadow grows + `translate(-2px, -2px)` (200ms); focus-visible 3px green outline with offset; active `scale(0.97)`; loading spins `progress_activity`
- card: `--bg-secondary` cream, 2px ink border, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within border switches to green; `.card--featured` `--primary-deep` bg + `#F4EFE6` text (body >=16px or bold) + "Most Popular" sticker; `.card--loading` shimmer skeleton; `.card--empty` Material Symbol + guidance
- other: custom CSS + strict BEM (no utility framework); `body::after` fixed riso grain overlay (SVG `feTurbulence` data-URI allowed in CSS `background`, `opacity <= 0.08`, `mix-blend-mode: multiply` light / `soft-light` dark, `pointer-events: none`); CSS halftone divider strip (`radial-gradient` ink dots); native `<details>/<summary>` FAQ (`expand_more` rotates 180deg on `[open]`); `.input-group` Space Mono uppercase labels; toast auto-dismiss ~4s

## SECTIONS
- header: sticky solid `--bg-primary`, 2px ink bottom border; skip link; Bebas wordmark "PAPER RIOT"; anchor nav (Features, How It Works, Pricing, FAQ); theme toggle (`dark_mode`/`light_mode`)
- hero: Caveat kicker + massive Bebas headline with green CSS gradient "marker" stripe behind one word; `.btn--primary` ("Start Your Issue") + `.btn--secondary` outline ("See the Pricing"); CSS-only decorative zine-cover card (rotated ~3deg, 2px ink border, hard shadow, Caveat "Issue No. 01" price sticker); halftone divider strip exit
- features: 3 `.card`s (hand-made templates, riso-style print engine, indie newsstand distribution); green square Material Symbol badge (2px ink border, cream icon), Bebas title, Space Mono body
- how_it_works: 3 flex columns on `--secondary` beige band; giant Bebas numerals `01 / 02 / 03` outlined in green (`-webkit-text-stroke: 2px var(--primary); color: transparent;`); dashed 2px ink connector line (stacks vertically on mobile)
- testimonials: 3 cream cards with CSS `::before` rotated washi-tape corners; Caveat quotes; Space Mono uppercase attributions with role/issue number
- pricing: 3 tiers; middle `.card--featured` (`--primary-deep`, `#F4EFE6` text, "Most Popular" sticker); outer cream outline tiers; large Bebas prices; CTAs anchor to Final CTA
- faq: native `<details>/<summary>` accordions, 2px ink borders, Space Mono bold questions, rotating `expand_more`, `scroll-margin-top`
- cta: large ink-bordered panel on `--primary-deep` field with cream text, Caveat handwritten aside, email signup form + inline confirmation & toast
- footer: `--secondary` band, 2px ink top border; flex-wrapped columns (Product, Company, Resources, Social with Material Symbols), mono small print, back-to-top link

## DO / DONT
- do: auto-apply dark mode via `@media` on first visit and apply `.theme-dark`/`.theme-light` only after toggle (zero inline `<script>` in `<head>`, single deferred `script.js` only); pair light surfaces (`#EDE5CC`, `#F4EFE6`, `#C8B99A`) with `#1A1A1A`/`#5C5344` and `--primary-deep`/ink panels with `#F4EFE6`; contain rotated stickers/shadows to prevent horizontal scroll; breakpoints 768px and 480px
- dont: never use pure `#FFFFFF`; never use blurry drop shadows; never use Bebas Neue for paragraphs; never use `#4A7A50` for small body text on `#EDE5CC`; never put inline SVGs in HTML; never use `alert()`
