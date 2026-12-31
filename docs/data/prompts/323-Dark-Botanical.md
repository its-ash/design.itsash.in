# THEME: Dark Botanical
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Premium Elegant era, Luxury & Editorial; dark, sophisticated, artistic, botanical warmth; built from typography, whitespace, abstract blurred gradient circles, thin vertical accent lines, italic signature type
- brand: 1 coherent premium botanical concept (e.g., rare-plant atelier or botanical design studio); refined minimal editorial English copy; zero lorem ipsum; zero purposeless `href="#"` stubs

## TOKENS
- light: NONE; explicit dark-only exception (source: Light No / Dark Full); do NOT build light mode, theme toggle, or `localStorage` persistence; map `:root`, `.dark`, and `@media (prefers-color-scheme: dark)` to identical dark tokens
- dark: `--primary: #d4a574` (Warm Accent); `--secondary: #e8b4b8` (Soft Pink); `--accent-gold: #c9b896`; `--accent-terracotta: #c4856a`; `--bg-primary: #0f0f0f` (Deep Black); `--bg-secondary: #171512` (warm-tinted elevated surface); `--text-primary: #e8e4df` (Warm Text); `--text-secondary: #9a9590` (Muted Text); `--text-success: #9db98a` (muted sage, `>= 4.5:1` on `--bg-primary`); `--text-error: #e08573` (warm terracotta-red, `>= 4.5:1` on `--bg-primary`); `--border-default: rgba(232, 228, 223, 0.14)`; `--border-error: rgba(224, 133, 115, 0.6)`; `--border-success: rgba(157, 185, 138, 0.6)`; `--primary` button surface pairs exclusively with `#0f0f0f` text
- shape: subtle editorial corners `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.35)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.5)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`; container max-width ~72rem centered
- motion: `--transition-fast: 150ms`, `--transition-normal: 350ms` (per style spec), `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional slow circle float; `prefers-reduced-motion` disables transforms, circle float, shimmer (opacity-only fades kept)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Cormorant', serif` (400, 600, italic 400); `--font-base: 'IBM Plex Sans', sans-serif` (300, 400); Google Fonts `<link>` + `preconnect`
- scale: Cormorant 600 headings, Cormorant italic 400 `.signature-text`, IBM Plex Sans 300/400 body with refined letter-spacing; `scroll-margin-top` on anchored sections
- icons: Google Material Symbols (Rounded, weight 300); used in feature cards, step markers, testimonial quote marks, FAQ chevrons, form valid/invalid indicators, footer social links, mobile menu (`menu`/`close`); zero photos, zero illustrations, zero inline SVGs

## COMPONENT OVERRIDES
- css_arch: hand-written custom CSS in `style.css` (vanilla JS); BEM (`block__element--modifier`) plus ONLY 3 permitted global utility classes: `.abstract-circle` (`position: absolute; border-radius: 50%; filter: blur(60px); opacity: 0.3; pointer-events: none;`), `.accent-line` (`width: 1px; height: 80px; background: var(--primary);`), `.signature-text` (`font-family: var(--font-display); font-style: italic; font-weight: 400;`)
- btn: `var(--primary)` bg, `#0f0f0f` text, IBM Plex Sans 400, refined letter-spacing, `--radius-sm`, 350ms transition; focus `outline: 2px solid var(--primary); outline-offset: 3px;`; `.btn--ghost` (transparent, 1px `--border-default`, `--text-primary`); `.btn--danger` terracotta-based distinct on `#0f0f0f`
- card: `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + border shift toward `--primary`
- other: `.abstract-circle` + `.accent-line` are `aria-hidden="true"`, `pointer-events: none`, clipped inside `position: relative; overflow: hidden` sections (content wrappers `position: relative; z-index: 1`; limit ~4 circles per section); optional Pricing dialog ("View full plan details") at `--z-modal`

## SECTIONS
- header: sticky `.header` legible over circles (solid or subtle `backdrop-filter`) + hairline bottom border; Cormorant wordmark, anchor nav, primary CTA, mobile `menu`/`close` dropdown at `--z-dropdown` (no theme toggle)
- hero: near-full-viewport (`min-height: ~90vh`) centered flex column; overlapping `.abstract-circle` cluster (pink `#e8b4b8`, gold `#c9b896`, terracotta `#c4856a`); thin `.accent-line` above and below headline; small-caps letter-spaced eyebrow, Cormorant 600 H1, italic `.signature-text` subline in `--primary`, primary + ghost CTAs, short trust line
- features: heading + italic `.signature-text` intro; 3 equal-height `.card`s (row->col); Material Symbol inside thin-bordered pure-CSS circular holder, Cormorant title, IBM Plex Sans body, 1 warm accent variation (pink / gold / terracotta) via icon color or top hairline
- how_it_works: 3 steps with oversized Cormorant `01 / 02 / 03` numerals (muted or accent), optional Material Symbol, title, short body, vertical `.accent-line` connectors on desktop
- testimonials: 3 `.card`s (`figure`/`blockquote`/`figcaption`) row->col; Cormorant italic or IBM Plex Sans 300 quote, oversized decorative quote mark (CSS/Material Symbol), CSS circle initials-only avatar with warm gradient border (no photos), name + role
- pricing: 3 tiers with on-brand names (e.g., The Cutting / The Collection / The Conservatory); middle tier highlighted ("Most popular" badge, accent border, slight elevation, primary CTA; others ghost CTA); Cormorant name & large price, billing note, Material Symbol check list, fine-print/guarantee line; optional `aria-pressed` monthly/yearly toggle
- faq: 5-6 real Q&As; native `<details>`/`<summary>` preferred (rotating Material Symbol chevron, 350ms `grid-template-rows`/`max-height` animation)
- cta: centered flex column with `.abstract-circle` backdrop + `.accent-line`; Cormorant headline + italic `.signature-text` subline; email `.input-group` with client-side validation + simulated ~1200ms async loading -> success/error + `aria-live`
- footer: hairline top border, muted text; brand + 1-line signature statement, secondary link groups (Company, Resources, Legal), Material Symbol social links in `>= 44px` circular hover targets, copyright + optional back-to-top link

## DO / DONT
- do: enforce dark-only tokens in `:root`; clip `.abstract-circle` inside `overflow: hidden` sections (`~4` max per section, `z-index: 1` on content); use exact `.abstract-circle`, `.accent-line`, `.signature-text` classes alongside BEM; simulate ~1200ms async CTA submit
- dont: build a light theme, light/dark toggle, or `localStorage` theme persistence; include photos, illustrations, inline SVGs, or purposeless `href="#"` stubs
