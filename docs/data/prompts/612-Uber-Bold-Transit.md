# THEME: Uber Bold Transit
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bold Minimalism with stark black-white duality, 999px pill interactive geometry, transit-map typography & density, billboard headlines, warm CSS illustration accents, whisper-soft shadows (2024-2026 urban mobility aesthetic); Tailwind (CDN/build) or `@layer`/`@apply` custom CSS; BEM only
- brand: Fictional urban mobility product ("Uber Bold Transit" theme) with real English copy; never load proprietary `UberMove`

## TOKENS
- light: `--primary:#000000` (Uber Black); `--secondary:#ffffff`; `--bg-primary:#fefefe` (`#ffffff` allowed ONLY on interactive pill surfaces, card fills, and stark black-white duality panels); `--bg-secondary:#ffffff`; `--bg-chip:#efefef` (Chip Gray); `--surface-hover:#e2e2e2` (Hover Gray); `--text-primary:#000000`; `--text-secondary:#4b4b4b` (Body Gray); `--text-muted:#afafaf` (Muted Gray, decorative/non-essential ONLY); `--border-default:#e2e2e2`; accessible `--text-success`, `--text-error`, `--border-success`, `--border-error`
- dark: Mandatory despite source "Not Recommended" flag (`.dark` + `prefers-color-scheme:dark`, `localStorage`); `--bg-primary:#0a0a0a`; `--bg-secondary:#161616`; `--bg-chip:#262626`; `--surface-hover:#333333`; `--text-primary:#ffffff`; `--text-secondary:#b3b3b3`; `--text-muted:#767676`; `--border-default:#2e2e2e`; deeper shadows; lighter accessible success/error tokens; primary pill button inverts to white fill/black text; black sections (Final CTA, Footer) become elevated dark surfaces with border separation
- shape: `--radius-pill:999px` (mandatory on ALL interactive elements: buttons, chips, nav pills, selectors, inputs); `--radius-sm:8px` (cards); `--radius-md:12px` (featured cards/panels); `--radius-lg:16px` (hero illustration panel); whisper-soft shadows ONLY (`--shadow-sm:0 4px 16px rgba(0,0,0,0.12)`, `--shadow-md:0 8px 24px rgba(0,0,0,0.16)`); container max-width ~1200px; `--spacing-gap`; `--z-dropdown` (sticky header), `--z-modal`, `--z-toast`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Archivo', system-ui, sans-serif` (Google Fonts 500, 700 as UberMove stand-in)
- scale: Billboard headlines weight 700, tracking `-0.02em`, hero `clamp(2.75rem, 6vw, 3.25rem)` (~52px desktop); body weight 500
- icons: Google Material Symbols (Rounded) exclusively; glyphs: `light_mode`/`dark_mode`, `format_quote`, `check`, `expand_more`, social pill icons

## COMPONENT OVERRIDES
- btn: `--radius-pill`, weight 500; `.btn--primary`: black fill/white text (inverted in dark); `.btn--secondary`: white fill/black text + `--shadow-sm`; `.btn--ghost`: 1px black border, transparent; `.btn--danger` distinct in both themes
- card: `--bg-secondary`, 1px `--border-default`, `--radius-sm` (8px), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`
- other: `.chip`/`.nav-pill`: active inversion (black fill/white text in light, inverted in dark) + `aria-current`; `.input-group`: pill input (`--radius-pill`); FAQ custom accordion (`<button>` with `aria-expanded`/`aria-controls`, `role="region"`/`aria-labelledby`, full-width `--radius-pill` trigger row, `expand_more` rotating 180deg, CSS `grid-template-rows` transition, consistent one-open vs multi-open); NO modals/popups (out of scope)

## SECTIONS
- header: Sticky (`--z-dropdown`), gains whisper shadow or border-bottom on scroll via `script.js`; weight-700 wordmark, category pill nav (Ride / Drive / Fleet / Business) with active inversion + `aria-current`, pill theme toggle ("Toggle dark mode"), primary pill CTA ("Get the app"); mobile category pills become contained horizontal scroll strip (`overflow-x:auto` on strip only)
- hero: 2-col flex (stacks <768px); left: 52px weight-700 billboard headline, `--text-secondary` subcopy, dual pill CTAs, category pill selector row; right: `--radius-lg` `--shadow-sm` warm illustration panel (CSS-composed layered radial/linear gradients in amber, coral, terracotta; warm hues permitted ONLY here, UI chrome stays monochrome)
- features: 3 cards (`--radius-sm`); Material Symbol in `--bg-chip` circle, weight-700 title, `--text-secondary` copy (upfront pricing, live transit-style tracking, safety)
- how_it_works: 3 steps; transit-map numbered black circle/pill badges (`01`, `02`, `03`) connected by dashed CSS line (horizontal desktop, vertical mobile); weight-700 titles, dense copy (`align-items:flex-start` commented exception)
- testimonials: 3 cards (`--radius-sm`, `--shadow-sm`); oversized typographic quote mark or `format_quote`, `--text-primary` quote, initials in `--bg-chip` circle, weight-700 name + `--text-secondary` role
- pricing: 3 tiers + Monthly/Annual pill toggle (sliding active inversion, `aria-pressed`, JS price update + `aria-live="polite"`); middle tier featured (`--radius-md` 12px, inverted black fill/white text in light / token-inverted in dark, "Most popular" pill badge, `--shadow-md`, `.btn--primary` vs `.btn--secondary`); `check` feature lists, weight-700 billboard prices
- faq: 5-6 Q&As in ~720px centered column using pill trigger rows
- cta: Full-width black band in light mode (white 52px headline, light-gray subcopy, inverted white pill button) / elevated dark surface with `border-top` in dark mode; includes email-capture `.input-group`
- footer: Full-width `#000000` bg in light / elevated `--bg-secondary` + `border-top` in dark; flex link columns (Company / Product / Support / Legal), Material Symbol social pill buttons, bottom copyright + legal bar

## DO / DONT
- do: Keep shadows whisper-soft max; confine warm hues (amber, coral, terracotta) to Hero illustration panel; restrict `--text-muted` (`#afafaf`) to decorative/non-essential text
- dont: Load `UberMove` font; introduce modals or popups; allow page-level horizontal scroll on mobile pill strip; use heavy shadows
