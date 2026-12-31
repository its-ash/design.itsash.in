# THEME: KNOLLING PASTEL FLAT LAY
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Organized, instructional, calm overhead flat-lay photography look (Modern Photography era); keywords: knolling, flat lay, organized, pastel, clean, photography, symmetrical, grid; strict 90-degree alignment, 50/50 vertical split, tech-and-analog matte paper stationery aesthetic, soft natural shadows.
- brand: Coherent fictional workspace-organization and flat-lay planning studio; calm, instructional English copy; no lorem ipsum.

## TOKENS
- light: Default (`:root`, `localStorage` persisted, `prefers-color-scheme` fallback); `--bg-primary: #F6D0D6` (pastel pink canvas); `--bg-secondary: #FEFEFE` (matte paper card, never `#ffffff`); `--text-primary: #2D2D2D`; `--text-secondary: #5A5556` (>=4.5:1 on both); `--primary: #2D2D2D` with `--primary-contrast: #FEFEFE` (charcoal matte actions); `--secondary: #CBE4F0` with `--secondary-contrast: #2D2D2D`; `--accent-mint: #D0F0C0`; `--accent-lavender: #E6E6FA` (always paired with `--text-primary`); `--text-success: #2F6B4F`; `--text-error: #A93226`; `--border-default: rgba(45,45,45,0.15)`; `--border-success` / `--border-error` derived; `--shadow-sm: 2px 2px 5px rgba(0,0,0,0.1)`; `--shadow-md: 4px 6px 16px rgba(0,0,0,0.12)`.
- dark: "Dim Flat Lay" under `.dark` + `@media (prefers-color-scheme: dark)` (mandatory despite source spec saying No); `--bg-primary: #221F23`; `--bg-secondary: #2C282E`; `--text-primary: #F2EDEE`; `--text-secondary: #B9B2B6`; `--primary: #CBE4F0` (`--primary-contrast: #2D2D2D`); recognizable pastel accents; `--text-success: #7FC79E`; `--text-error: #E38B82`; `--border-default: rgba(242,237,238,0.16)`; deeper shadows.
- shape: Strict 90-degree small radii: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--spacing-gap: 20px`; `--z-dropdown: 10`; `--z-nav: 40`; `--z-modal: 100`; `--z-toast: 200`; Tailwind `@layer`/`@apply` or clean custom CSS using BEM only (never mix BEM with utility classes on the same element).
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` replaces transforms/spinners/shimmer with opacity changes.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Lato', sans-serif` (Google Fonts `<link>`).
- scale: Fluid sizing across standard breakpoints.
- icons: Google Material Symbols; glyphs: sun/moon toggle, `photo_camera`, `straighten`, `sticky_note_2`, `edit`, `palette`, `content_cut`, `person`, `check`, `error`, `close`, `expand_more`, social icons; zero external/local images or inline SVGs.

## COMPONENT OVERRIDES
- btn: `.btn-primary`, `.btn-secondary`, `.btn-ghost`, `.btn-danger` (distinct in both themes); active `scale(0.97)`; modal confirm demonstrates Loading -> Success flow.
- card: `--bg-secondary` matte paper, `--border-default`, `--shadow-sm`, crisp 2px-8px radii; hover `translateY(-2px)` + shadow shift.
- other: Exception: CSS Grid is permitted exclusively for Hero knolling board (`grid-template-columns: repeat(auto-fill, minmax(100px, 1fr)); gap: var(--spacing-gap)`) while all structural layout uses Flexbox; FAQ accordion (`<details>/<summary>` or button+region) is single-open with 90deg chevron rotation; Pricing CTAs open a plan-selection modal (`role="dialog"`, `aria-modal`, Loading -> Success confirm flow).

## SECTIONS
- header: Sticky matte paper bar with bottom border, wordmark, anchor links, theme toggle, primary CTA, mobile toggle (`aria-expanded`, `aria-controls`).
- hero: 50/50 vertical split (`linear-gradient(90deg, var(--bg-primary) 50%, var(--secondary) 50%)` or equal flex columns: left pink `--bg-primary`, right blue `--secondary`); left has eyebrow, single `h1`, subcopy, primary + secondary CTAs; right has CSS Grid knolling board of 90-degree-aligned CSS stationery tiles (paper cards, polaroid frames, washi-tape strips, ruler/pen bars) in rotating mint/lavender/blue matte fills with `--shadow-sm` + Material Symbols (`photo_camera`, `straighten`, `sticky_note_2`, `edit`, `palette`, `content_cut`).
- features: 3 flex-row cards (column on mobile), each on a distinct pastel (`--accent-mint`, `--accent-lavender`, `--secondary`) with `--text-primary` charcoal text, Material icon tile, title, description.
- how_it_works: 3 symmetrical 90-degree steps with pastel number tiles (`01`/`02`/`03`), thin connecting rule lines, icon + instructional copy.
- testimonials: 3 quote cards on `--bg-secondary` with quote icon, quote, author + role, `person` Material icon inside pastel tile (no external images).
- pricing: 3 tiers; middle tier "Most Popular" with charcoal badge, stronger border/elevation, `btn-primary` (others outlined/secondary); success-colored check icons; every tier CTA opens the plan-selection modal.
- faq: Single-open accordion with 5-6 Q&As (90deg chevron rotation).
- cta: Full-width band repeating the 50/50 vertical split motif; headline; `.input-group` email capture with validation, `aria-live`, button success state, toast.
- footer: `--bg-primary` background; brand, grouped columns (Product, Company, Support), Material Symbol social links, copyright with dynamic year.

## DO / DONT
- do: Implement "Dim Flat Lay" dark mode despite source spec stating No; keep radii tight (`2px`/`4px`/`8px`) for 90-degree knolling alignment; reserve CSS Grid strictly for the hero knolling board; create overhead stationery photography feel purely via CSS tiles and Material Symbols.
- dont: Never use `#ffffff` (`#FEFEFE` instead); never use external/local raster images or inline SVGs; never mix BEM with raw utility classes on the same element; never omit the plan-selection modal on pricing CTAs.
