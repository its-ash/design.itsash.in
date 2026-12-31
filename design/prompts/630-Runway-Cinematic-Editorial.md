# THEME: Runway Cinematic Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 AI cinematic creative; editorial magazine layout; full-bleed photography/video as primary UI; single typeface across all sizes; film-title typography; intentionally invisible interface with zero shadows and minimal 1px borders; cool neutrals; dark-first cinematic default.
- brand: Runway-inspired AI video generation platform; real English editorial copy; photography via `https://picsum.photos` with seeds, explicit dimensions, and `?grayscale` for cool monochrome consistency.

## TOKENS
- dark: canonical default (`.dark` + `@media (prefers-color-scheme: dark)` fallback; first visit defaults dark when no preference): `--bg-primary: #000000`; `--bg-secondary: #1a1a1a`; `--text-primary: #ffffff`; `--text-secondary: #767d88` (Cool Slate; muted `#7d848e`); `--border-default: #27272a`; `--primary: #ffffff` (inverted white button, black text); `--text-error: #e5484d`; `--text-success: #30a46c` (+ `--border-error`, `--border-success`).
- light: `--bg-primary: #e9ecf2` (Cool Cloud, never pure white); `--bg-secondary: #fefefe`; `--text-primary: #000000`; `--text-secondary: #404040` (Charcoal; muted `#767d88` uppercase/large text only); `--border-default: rgba(0,0,0,0.15)`; `--primary: #000000`; `--text-error: #e5484d`; `--text-success: #30a46c`.
- shape: `--radius-sm: 4px`; `--radius-md: 4px` (buttons, inputs, cards, imagery); `--radius-lg: 16px` (alerts/modals only); `--shadow-sm: none`; `--shadow-md: none` (explicit zero-shadow theme; elevation via 1px borders and bg shifts only); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`.

## TYPOGRAPHY & ICONS
- fonts: single typeface only for everything: `--font-base: 'Inter', sans-serif` (variable font from Google Fonts; replaces commercial `abcNormal` and overrides `system-ui`; no secondary font at any size).
- scale: Display XL `clamp(48px, 9vw, 96px)`, `line-height: 1.0`, `letter-spacing: -1.2px`, weight 500; section titles 32-40px, `letter-spacing: -0.9px`; body 16px, `line-height: 1.6`, `letter-spacing: 0`; micro labels 11px, uppercase, `letter-spacing: 0.35px`, weight 450 (variable axis). Every section opens with a numbered micro-label eyebrow ("01 - Features").
- icons: Google Material Symbols Outlined only, used sparingly (`dark_mode`/`light_mode`, `play_arrow`, `check`, `expand_more`, `close`).

## COMPONENT OVERRIDES
- btn: 4px radius, zero shadows; primary inverted (`--primary` bg / `--bg-primary` text); secondary transparent with `1px --border-default`; focus uses distinct 2px `outline` with offset (never `box-shadow`); `.btn-danger` distinct in both themes.
- card: `--bg-secondary`, `1px --border-default`, 4px radius, zero shadow; hover shifts border toward `--text-secondary` and/or `translateY(-2px)` (never a shadow).
- other: modal ("Watch the film" video modal, triggered from hero) uses `rgba(0,0,0,0.7)` backdrop and `--radius-lg` (16px); inputs 4px radius, 1px border, zero shadow; mixed-size editorial flex grids use `align-items: stretch` exception with differing `flex-grow`/`flex-basis` collapsing `<768px`.

## SECTIONS
- header: sticky minimal, max-width 1200px container, `1px` bottom border, backdrop blur allowed; wordmark in uppercase micro-label style, anchor links, theme toggle, header CTA.
- hero: full-viewport, full-bleed `1920x1080` grayscale photo with dark gradient scrim and white text in both themes; bottom-left editorial anchor; Display XL film-title H1; CTAs: primary "Start creating" + secondary "Watch the film" (`play_arrow`, opens modal).
- features: 3 cards in mixed-size editorial image grid (first card wider `flex-basis` than other two); grayscale image, uppercase micro label, tight title, one-line body (text-to-video generation, motion brush, camera control).
- how_it_works: 3 steps in flex row collapsing to column on mobile; oversized `01`/`02`/`03` numerals in Cool Slate (`#767d88`) display type, step title, description.
- testimonials: mixed-size editorial grid (1 featured large quote + 2 smaller); quotes in 24-32px tight type, authors as uppercase micro labels with roles, optional grayscale avatars.
- pricing: 3 tiers (Free, Pro, Unlimited) with `check` feature lists, display prices, per-tier CTA; featured middle tier inverted (`--primary` bg, `--bg-primary` text) with uppercase micro label "Most popular".
- faq: 5-6 AI video platform questions with `expand_more` chevron accordion.
- cta: full-bleed image band or bold typographic block; Display headline; inline-flex email capture (input + button).
- footer: secondary link columns (Product, Company, Resources, Legal), wordmark, copyright, small print; `--text-secondary` links shifting to `--text-primary` on hover.

## DO / DONT
- do: default to dark mode when no `prefers-color-scheme` is set; use `Inter` variable weight 450 for 11px uppercase labels; enforce zero shadows everywhere; use grayscale seeded `picsum.photos` images.
- dont: never use `box-shadow` anywhere (not even on focus rings); never add a second font family or load `abcNormal`; never use pure `#ffffff` for light `--bg-primary` (must be `#e9ecf2` Cool Cloud).
