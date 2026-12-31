# THEME: Exaggerated Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s loud minimal; ultra-clean, spacious, bold-type, restrained; oversized typography, extreme negative space, black/white + ONE accent hue; typography IS the visual
- brand: invent ONE coherent fictional English product across all sections; short bold statement headlines; zero lorem ipsum

## TOKENS
- light: `--bg-primary:#FEFEFE`; `--bg-secondary:#F4F4F2`; `--text-primary:#000000`; `--text-secondary:#454545`; `--accent:#FF4D00` (only accent hue); `--accent-deep:#C63C00` (AA for body-size accent text on light bg); `--border-default:#E6E6E3`; `--text-success:#0A7A00`; `--text-error:#C0001E`; `--border-success:#0A7A00`; `--border-error:#C0001E`; pure `#FFFFFF` allowed only as fg text on black for pixel-pure white wordmark if required, never as bg
- dark: equal parity via `@media (prefers-color-scheme: dark)` + `.dark` (class wins); `--bg-primary:#000000`; `--bg-secondary:#0C0C0C`; `--text-primary:#FEFEFE`; `--text-secondary:#A8A8A6`; `--border-default:#232323`; `--accent:#FF4D00`; `--text-success:#4ADE80`; `--text-error:#FF6B6B`; `--border-success:#4ADE80`; `--border-error:#FF6B6B`; shadows near-invisible in dark
- shape: sharp corners override (`--radius-sm:0px; --radius-md:0px; --radius-lg:0px`; keep tokens defined); `--shadow-sm:0 1px 2px rgb(0 0 0 / 0.04)`; `--shadow-md:0 4px 12px rgb(0 0 0 / 0.06)`; `--spacing-gap:clamp(1.5rem, 4vw, 3rem)`; `--space-section:clamp(8rem, 16vw, 16rem)` (never below 8rem); `--z-dropdown:100; --z-modal:200; --z-toast:300`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.16, 1, 0.3, 1)`; optional IntersectionObserver `.is-visible` scroll reveal (honors reduced motion)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (Google Fonts weights 400, 500, 700, 900); 900 weight is the theme identity
- scale: `--display-size:clamp(3rem, 10vw, 12rem)`, `--display-weight:900`, `--display-tracking:-0.05em`, `--display-leading:0.92` (`overflow-wrap:break-word`); `--h2-size:clamp(2.25rem, 6vw, 5.5rem)`; `--body-size:clamp(1rem, 1.1vw, 1.125rem)`, measure `max-width:36rem`
- icons: Google Material Symbols (`arrow_forward`, `check`, `expand_more`, `dark_mode`, `light_mode`, `format_quote`, `progress_activity`)

## COMPONENT OVERRIDES
- btn: `.btn--solid` (token-inverted: black bg / `--bg-primary` text), `.btn--accent` (accent bg, black text, >=6:1 contrast in both themes), `.btn--ghost` (transparent, 1px border); bold, small, uppercase, slightly tracked label; focus ring `outline:3px solid var(--accent); outline-offset:2px`; loading spinner via rotating `progress_activity`; no destructive `.btn--danger`
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg` (0px), padding `clamp(2rem, 4vw, 3rem)`; hover `translateY(-2px)` + border shifts to `--accent` (elevation via borders, NOT shadows); `.card--skeleton` + `.card--empty` defined in CSS
- other: choose ONE styling approach (Tailwind mapped to CSS vars via arbitrary values/`@layer`/`@apply`, OR pure custom CSS in `style.css`, never mix); BEM naming; <=5-line `<head>` no-FOUC theme bootstrap script allowed (sole inline script exception); no modal/popup (out of scope)

## SECTIONS
- header: sticky, solid bg + backdrop blur, hairline bottom border; text-only 900-weight uppercase tight-tracked wordmark; anchors (Features, How It Works, Pricing, FAQ) hidden <768px; Material theme toggle; compact "Get started" anchor CTA; no scroll-shrink gimmicks
- hero: `min-height:100svh`, flex-centered, vertical padding >=8rem; small uppercase kicker; `h1` at `--display-size` (1-4 words, ONE word in `--accent`); subline <=36rem; two buttons (primary + ghost); zero imagery
- features: `--space-section` padding; header = numbered kicker ("01 - Features", accent) + `h2` (`--h2-size`); 3-col (>=1024px) to 1-col grid; each card: large Material icon in `--accent`, `h3`, `--text-secondary` body, hairline border, no shadows
- how_it_works: 3 steps; oversized numerals `01` / `02` / `03` (`clamp(4rem, 8vw, 8rem)`, weight 900, `--accent`); `h3` + one-line copy per step; hairline separators; stacked on mobile
- testimonials: 3 quote cards; quote text `clamp(1.25rem, 2vw, 1.75rem)` weight 700 + oversized `format_quote` mark; author in small caps + role in `--text-secondary`; zero avatars or photos
- pricing: 3-tier grid; middle tier highlighted with 2px `--accent` border + uppercase accent "Most popular" text tag; large 900-weight price numerals; feature lists with small `check` icons; per-period label & fine print in `--text-secondary`; middle CTA `.btn--accent`, outer CTAs `.btn--ghost`
- faq: 5-6 items using native `<details>`/`<summary>` (no JS required; exclusive-open optional); bold summary + trailing `expand_more` rotating 180deg on `[open]`; hairline dividers; generous padding; summary hover text to `--accent-deep`
- cta: full-bleed inverted band (`--invert` modifier swapping bg/text: black bg / `#FEFEFE` text in light; `#FEFEFE` bg / black text in dark); `--space-section` padding; display statement line (ONE accent word) + single large `.btn--accent`
- footer: top hairline border; columns (stacked on mobile): wordmark + 1-line tagline; link groups (Product: real anchors Features/Pricing/FAQ; Company & Legal: `href="#"` stubs allowed); icon-only Material social links with `aria-label`; JS-injected current year copyright

## DO / DONT
- do: restrict `--accent` strictly to 1 highlighted word per display headline, focus rings, hover/active borders, primary CTA, step numerals, "Most popular" tag, and small index kickers; use `--accent-deep` for body-size accent text on light bg
- dont: add photos, illustrations, gradients, decorative shapes, second accent hue, drop-shadow elevation on cards, modals/popups, or pure `#FFFFFF` backgrounds
