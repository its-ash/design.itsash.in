# THEME: Raw Grid
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Neo-Brutalist, scrappy, graphic, direct; thick 3px borders, pink offset shadows, sage accents, dense grid, compact spacing; copy tone: short declarative sentences, punchy benefit-led headlines (anchor: "Work fast. Ship loud."); English only.
- brand: Invent one short, punchy fictional product name used consistently across header wordmark, hero, footer, and copy.

## TOKENS
- light: `--primary: #111111` (borders, button ink, black offset shadows; primary btn text `#FEFEFE`); `--secondary: #F472B6` (hard pink offset shadows, highlights); `--bg-primary: #FAFAFA` (never `#ffffff`); `--bg-secondary: #FEFEFE` (cards); `--bg-tertiary: #F5F5F5` (gray chips, badges, meta strips); `--text-primary: #0A0A0A`; `--text-secondary: #555555`; `--text-success: #2F6B3F`; `--text-error: #D7263D`; `--pink-tint: #F2D4CF`; `--sage: #86A882`; `--sage-tint: #E5EDD6`; `--border-default: 3px solid #111111`; `--border-error: 3px solid #D7263D`; `--border-success: 3px solid #2F6B3F`; `--shadow-sm: 3px 3px 0 #111111`; `--shadow-md: 5px 5px 0 #F472B6`. Contrast: light surfaces (`#FAFAFA`, `#FEFEFE`, `#F5F5F5`, `--pink-tint`, `--sage-tint`) pair only with dark `--text-primary`; `--secondary` and `--sage` never sit behind body text (borders, offset shadows, icons, chips only).
- dark: Mandatory inverted ink-on-paper variant under `@media (prefers-color-scheme: dark)` and `.dark` on `<html>` (class wins): `--primary: #FAFAFA`; `--bg-primary: #0A0A0A`; `--bg-secondary: #161616`; `--bg-tertiary: #212121`; `--text-primary: #FAFAFA`; `--text-secondary: #A6A6A6`; `--text-success: #7FC98B`; `--text-error: #FF6B7E`; `--pink-tint: #3B2530` (light text only); `--sage: #9DBE99`; `--sage-tint: #252F26` (light text only); `--border-default: 3px solid #FAFAFA`; `--border-error: 3px solid #FF6B7E`; `--border-success: 3px solid #7FC98B`; `--shadow-sm: 3px 3px 0 #FAFAFA`; `--shadow-md: 5px 5px 0 #F472B6` (pink stays).
- shape: `--radius-sm: 0` (default sharp corners); `--radius-md: 2px`; `--radius-lg: 4px`; `--spacing-gap: 1.2rem`; fluid container `min(100% - 2.5rem, 72rem)`; breakpoints `48em` (768px), `1024px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `@layer tokens, base, layout, components, utilities`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 150ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Space Grotesk', sans-serif` (weights 400, 500, 700; overrides source `Segoe UI`/`system-ui` headline directive).
- scale: Body 400 / 1.5 leading; headings & buttons 700; uppercase kickers with slight positive tracking; hero display with tight negative tracking; hero `h1` `clamp(2.75rem, 7vw, 5rem)`.
- icons: Google Material Symbols Sharp (`'FILL' 1`). Signature glyphs: `bolt`, `grid_view`, `rocket_launch`, `shield`, `speed`, `check`, `close`, `expand_more`, `format_quote`, `mail`, `arrow_forward`, `error`, `task_alt`, `progress_activity`, `dark_mode`, `light_mode`.

## COMPONENT OVERRIDES
- btn: Uppercase 700, `var(--border-default)`, 150ms transition; `.btn--primary` uses `--primary` fill, `#FEFEFE` (light) / inverted (dark) ink, `--shadow-md`; `.btn--secondary` uses `--bg-secondary`, `--text-primary`, `--shadow-sm`; hover shifts fill (`.btn--secondary` flips to `--secondary` pink + ink text) with `translate(-2px, -2px)` and shadow growth (7px pink / 4px ink); active slams into shadow (`translate(3px, 3px)`, `box-shadow: 0 0 0`); `:focus-visible` uses `3px solid var(--primary)` with `3px` offset.
- card: `--bg-secondary`, `--border-default`, `--shadow-sm`, `--radius-sm` (0), `gap: var(--spacing-gap)`, equal height via `align-items: stretch`; interactive cards (features, pricing) hover `translate(-2px, -2px)` + shadow growth and shift border to `--secondary` or `--sage` on `:focus-within`; testimonial cards are non-interactive (no hover transform).
- other: `.theme-toggle` 44x44px bordered `.btn` in header swapping `dark_mode`/`light_mode`; `.input-group` focus shifts border to `--secondary`, valid/invalid use `--border-success`/`--border-error` with `task_alt`/`error` icons; `.faq__question` open state highlights border with `--secondary` and rotates `expand_more` 180deg (150ms); no modal built (keep `--z-modal` unused).

## SECTIONS
- header: Slim sticky bar (`--bg-primary`, `border-bottom: var(--border-default)`, `--z-dropdown`), bordered wordmark chip, anchor links `#features`, `#how`, `#pricing`, `#faq` (hidden below 768px, no JS menu), `.theme-toggle` right.
- hero: Dense CSS `linear-gradient` grid-line background (adapted for dark mode, zero images); mobile column, desktop 2-part row; `h1` in Space Grotesk 700 with one word in `.highlight` (`--pink-tint` fill, 3px border, slight rotate); 1-2 sentence subhead; `.btn--primary` + `.btn--secondary`; proof strip with `check` icons; right CSS-built graphic cluster of bordered stat/label chips with pink and black offset shadows.
- features: Kicker chip + `h2`; 3 equal `.card`s (1-up mobile, 3-up >=768px), each with Material Symbol in bordered `--sage-tint` badge, `h3`, direct description, "Learn more" text link with icon.
- how_it_works: 3 bordered step cards with oversized Space Grotesk numerals ("01", "02", "03") in pink/sage bordered chips, icon, title, short copy; column mobile, row desktop connected by CSS pseudo-element rule line.
- testimonials: 3 non-interactive `.card`s with `format_quote` icon, realistic quote (first name + role), author row with bordered initials chip (alternating pink/sage tints), name, role.
- pricing: 3 `.card`s; middle `.card--featured` uses `--pink-tint` bg, `--shadow-md`, rotated (-2deg) "MOST POPULAR" badge chip, larger padding, `.btn--primary`; side tiers use `.btn--secondary`; each lists name, big price, 3-4 `check` items; no monthly/yearly toggle.
- faq: Bordered container stack (`--spacing-gap`), 4-5 genuine accordion items (2-3 sentence answers), first item open (`aria-expanded="true"`).
- cta: High-impact panel (`--pink-tint` bg, 3px border, `--shadow-md`), `h2`, 1 direct line, `.input-group` email capture + `.btn--primary` submit (invalid shows `.form-error` in `--text-error` + `aria-live`; valid triggers 800ms `.btn--loading` then `.btn--success` + live confirmation).
- footer: `border-top: var(--border-default)`; flex-wrap columns: wordmark + one-liner, Product (`#features`, `#pricing`, `#faq`), Company (About, Careers, Contact `href="#"`), Legal (Privacy, Terms `href="#"`); bottom bar with `© 2025` + product name and "Back to top" link; no newsletter form.

## DO / DONT
- do: Enforce hard 3px borders, solid offset shadows (`5px 5px 0 #F472B6` / `3px 3px 0`), sharp 0px default radius, press-into-shadow active state, CSS-only hero grid and chip cluster, `align-items: center` flex default (commented `stretch` / `flex-start` exceptions), `script.js` scoped strictly to theme toggle, FAQ accordion, and CTA form demo.
- dont: No raster images, no soft blurs/gradients/glassmorphism, never use `#ffffff` for `--bg-primary` or `--secondary`/`--sage` behind body text, no hover transform on testimonials, no monthly/yearly pricing toggle, no modal, no newsletter form in footer.
