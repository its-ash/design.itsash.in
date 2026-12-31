# THEME: Folk Art / Naive Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 18th-20th century self-taught folk & naive art (Grandma Moses farm scenes, Henri Rousseau jungles, Pennsylvania Dutch hex signs); flat perspective, zero photographic realism, saturated flat color fields, 3px hand-drawn ink outlines, hard offset carved shadows, warm handmade charm.
- brand: Fictional handcrafted-goods marketplace or folk-craft school; complete real English copy in a warm, plain-spoken handmade voice.

## TOKENS
- light: `--color-bg:#fbf1de`; `--color-surface:#fff8ec`; `--color-surface-2:#f3e2bf`; `--color-text:#3a2317`; `--color-text-muted:#6b4a35`; `--color-primary:#d63b2f` (`#c43227` behind `#fff8ec` text in nav/primary CTA to clear AA 4.5:1 since `#d63b2f` measures ~4.4:1); `--color-accent:#2f7a63`; `--color-mustard:#e0a629`; `--color-outline-ink:#2b1a10`; `--color-success:#27654f`; `--color-error:#b3261e`; `--border-default`, `--border-error`, `--border-success`; near-white `#fefefe` (never `#ffffff`).
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--color-bg:#241811`; `--color-surface:#2f2015`; `--color-surface-2:#3d2b1c`; `--color-text:#fbf1de`; `--color-text-muted:#d6bd9c`; `--color-primary:#e2574b`; `--color-accent:#4da587`; `--color-mustard:#e6b04a`; `--color-outline-ink:#f3e2bf` (outlines & hard shadows flip to warm cream); `--color-success:#6fbf9e`; `--color-error:#ff9d94`.
- shape: `--radius-lg`; `--outline-stroke` (3px ink outline); `--shadow-outline` & `--shadow-outline-sm` (hard offset carved shadows); `--motif-border` (8px quilt-strip band via `repeating-linear-gradient`); `--spacing-gap:16px`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`.
- motion: `--transition-fast:120ms`, `--transition-normal:240ms`, both using bouncy `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Baloo 2` (`--font-display`, headlines & step numerals) and `Fredoka` (`--font-sans`, body).
- scale: fluid `--text-*` scale; `scroll-margin-top` on sections for sticky nav offset.
- icons: Google Material Symbols Rounded (`local_florist`, `agriculture`, `handyman`, `workspace_premium`, `favorite`, `star`, `check`, `close`, `menu`, `mail`, `arrow_forward`, `light_mode`, `dark_mode`, `expand_more`).

## COMPONENT OVERRIDES
- btn: `--outline-stroke` border, hard `--shadow-outline`; hover `translateY(-2px)` + shadow growth; focus-visible `--color-mustard` ring + ink outline offset; active carved-stamp press `translateY(2px)` collapsing to `--shadow-outline-sm`; `.btn--primary` (flat red), `.btn--secondary` (mustard), `.btn--danger` (distinct in both modes).
- card: `--color-surface`, `--outline-stroke`, `--radius-lg`, 8px `--motif-border` strip via `::before`; hover `translateY(-2px)` + shadow shift.
- other: custom CSS-only design system (no Tailwind/frameworks); refactor all hardcoded hex in `--shadow-outline`, `--shadow-outline-sm`, `--motif-border`, `.btn--primary`, `.badge` to `var(--color-*)`; `.input` focus uses mustard ring; `.badge` uses `--color-accent` green or mustard; pure-CSS decorative shapes only (quilt strips via `repeating-linear-gradient`, hex-sign rosettes via layered `repeating-conic-gradient`/`radial-gradient` circles w/ thick ink borders, scalloped edges via `radial-gradient` repeats, dashed stitch dividers, flat sun/hills/barn/flowers blocks).

## SECTIONS
- header: sticky `--color-primary` red bar, ink bottom border, `--motif-border` (`::after`), Baloo 2 wordmark, section links, `light_mode`/`dark_mode` toggle (apply `localStorage` theme first in `script.js`), `.btn` CTA; mobile `menu` toggle (`--z-dropdown`).
- hero: Baloo 2 display headline, warm subcopy, primary + secondary CTAs, `.badge`, flat CSS hex-sign rosette & farm-scene composition; repeating flower motif strip divider.
- features: 3 `.card`s, each w/ circular Material Symbol medallion (thick ink border, alternating flat colors), title, copy.
- how_it_works: 3 numbered CSS-circle medallions (ink outline, Baloo 2 numerals) connected by dashed stitch line; vertical stack on mobile.
- testimonials: 3 quote cards w/ 5 `star` Material Symbols, quote, name/role, initial-medallion avatars (no photos).
- pricing: 3 `.card` tiers w/ price, `check` icon feature lists, per-tier CTAs; middle tier featured (`--color-mustard` or `--color-surface-2` bg, "Most Popular" `.badge`, stronger shadow/elevation).
- faq: 5-6 items, `expand_more` icon, CSS `grid-template-rows` transition, one panel open at a time.
- cta: full-width band w/ motif borders, headline, email `.input-group` (label + input + button), loading -> success/error sequence, `aria-live` feedback.
- footer: `--color-surface-2` band, ink top border, motif strip, brand blurb, 3-4 link columns (Product, Company, Support, Legal), labeled Material Symbol social icon buttons, small print; single-column mobile stack.

## DO / DONT
- do: keep every surface flat, never shaded; flip `--color-outline-ink` to `#f3e2bf` in dark mode; verify WCAG AA contrast in both modes.
- dont: no photographic realism, gradients-as-depth, gloss, or blur (except optional subtle `backdrop-filter` on sticky nav); no inline SVG, local icon files, emoji icons, `#ffffff`, or Tailwind/external frameworks.
