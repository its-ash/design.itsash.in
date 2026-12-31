# THEME: Pinterest Warm Discovery
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm, cozy, craft-like visual discovery & moodboard platform (2024-2026); warm white canvas, singular Pinterest Red accent, plum black type, olive/sand neutrals, photography-first masonry layout. Light-first default (overrides source "Not Recommended" dark mode flag).
- brand: Invent a short, consistent English discovery/moodboard product name; `https://picsum.photos` allowed with fixed seeds, explicit dimensions, and meaningful `alt` text (no lorem ipsum).

## TOKENS
- light: `--primary: #e60023` (Pinterest Red, singular accent); `--primary-hover: #ad081b`; `--bg-primary: #fefefe` (renders source `#ffffff` as near-white); `--bg-secondary: #e5e5e0` (Sand Gray); `--bg-tertiary: #e0e0d9` (Warm Light); `--text-primary: #211922` (Plum Black); `--text-secondary: #62625b` (Olive Gray); `--text-muted: #91918c` (Warm Silver); `--text-success: #4e7a43`; `--text-error: #e60023`; `--border-default: #e0e0d9`; `--border-error: #e60023`; `--border-success: #4e7a43`; `--badge-bg: hsla(60, 20%, 98%, 0.5)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)`: `--bg-primary: #211922`; `--bg-secondary: #33332e` (Dark Surface); `--bg-tertiary: #2a2a25`; `--text-primary: #fefefe`; `--text-secondary: #91918c`; `--text-muted: #7a7a74`; `--text-success: #8fbf7f`; `--text-error: #ff5f70` (lightened red `#ff5f70`/`#ff4d64` for small text AA on dark; `#e60023` on dark allowed only for >=24px text & non-text graphics); `--border-default: #3d3d37`; `--badge-bg: hsla(60, 10%, 20%, 0.6)`
- shape: `--radius-sm: 8px`; `--radius-md: 16px` (buttons); `--radius-lg: 24px` (cards, >=20px rule, image tiles); `--radius-circle: 50%` (circular controls, avatars); `--shadow-sm`, `--shadow-md` warm-tinted (e.g., `rgba(33, 25, 34, 0.08)`)
- motion: `--spacing-gap: 1.5rem`; `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 10` (sticky header); `--z-modal: 100`; `--z-toast: 1000`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Onest'` (Google Fonts weights 400, 500, 600, 700 as Pin Sans stand-in; never `system-ui` primary)
- scale: Hero h1 `70px` (fluid `clamp()`), weight `600`, tight negative tracking (`-1.2px` at 28px, proportionally tighter at 70px); section headings ~`40px`, weight `600`, `-1.2px` tracking at 28px+; body `16-18px`, weight `400` in `--text-secondary`
- icons: Google `Material Symbols Rounded` (`<span class="material-symbols-rounded">`), e.g., `star`, `check`, `expand_more` (no inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: `--radius-md: 16px`, min-height 48px; `.btn--primary` (`--primary` bg, white text); `.btn--secondary` (`--bg-secondary` sand, `--text-primary` plum black; inverted in dark); `.btn--ghost`; `.btn--danger`; `.btn--circle` (`--radius-circle: 50%` for `.theme-toggle`, icon actions, social buttons)
- card: `--radius-lg: 24px`, `--bg-secondary`/`--bg-primary`, `--border-default`, warm shadow; `.card--featured` (middle pricing tier: `#211922` plum black surface + red CTA in light mode, warm-light surface in dark mode); `.card--skeleton`; `.card--empty`
- other: photo tiles use `object-fit: cover`, `--radius-lg: 24px`, hover `scale(1.02)`; badges use `--badge-bg` warm wash + plum black text; strict BEM naming; no modals in scope

## SECTIONS
- header: sticky (`--z-dropdown: 10`), wordmark, anchor links (Features, How It Works, Pricing, FAQ), circular `.theme-toggle` (`--radius-circle`), red "Sign up" `.btn--primary`; mobile collapses to wordmark + toggle + CTA only (no hamburger/modal menu)
- hero: warm-wash `--badge-bg` badge above 70px/600 plum black headline + `--text-secondary` subcopy; red `.btn--primary` + sand `.btn--secondary` (stacked mobile); desktop pairs copy with 5-6 tile `picsum.photos` CSS-grid masonry collage (varied row spans, 24px radii, warm neutral gaps; 2-col or single row on mobile)
- features: 3 equal-height cards (1 col mobile -> 3 desktop), circular warm icon container (`--radius-circle`, Material Symbol), title, description
- how_it_works: 3 steps with circular red-numbered badges (`01`/`02`/`03`), title, olive gray description; desktop connecting line, stacked mobile
- testimonials: CSS `columns` masonry (3 -> 2 -> 1 col, `break-inside: avoid`), varied-height quote cards, circular `picsum.photos` avatars (`--radius-circle`), plum black names, olive gray roles or warm-wash badges, red Material `star` icons
- pricing: 3 tiers + accessible monthly/yearly toggle (`aria-pressed`, `aria-live="polite"`, yearly discount) + Material `check` lists; middle `.card--featured` has "Most popular" warm-wash badge + red `.btn--primary`; outer tiers use `.btn--secondary`
- faq: 5-6 Q&As in accordion (`<button aria-expanded aria-controls>`, CSS height animation, rotating `expand_more`)
- cta: full-width plum black band in light mode / warm light band in dark mode; headline, copy, `.input-group` email capture + red submit button (`.is-loading` `aria-busy` -> success icon + `aria-live="polite"`)
- footer: `--bg-secondary` sand (light) / dark surface (dark); 3-4 link columns (Product, Company, Support, Legal), circular social `.btn--circle` buttons with Material Symbols, current-year copyright

## DO / DONT
- do: keep `#e60023` as singular bold accent (primary CTAs, highlights, step badges, stars); ship light mode as default with full plum/dark-surface dark mode; use BEM exclusively
- dont: do NOT add modals or a mobile hamburger menu; do NOT dilute `#e60023` on decorative elements; do NOT put `#e60023` on dark backgrounds for small text (use `--text-error: #ff5f70`); do NOT put raw Tailwind utility classes in HTML
