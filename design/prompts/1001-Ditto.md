# THEME: Ditto-Inspired Warm Cream & Yellow Pill
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Friendly playful editorial SaaS on warm cream canvas (`#f9fbf2`) with green-tinted Soft Meadow surfaces (`#eff2e5`), vivid Hi-Yellow primary CTAs (`#ffe228`), deep navy-violet ink (`#130e30`), organic decorative blobs, and oversized pill geometry
- brand: Invent fictional brand, product, copy, customer names, testimonials, pricing, and FAQ in English; NEVER use real brand name, logo, trademarks, or copied marketing copy

## TOKENS
- light: `--color-deep-ink:#130e30`; `--color-hi-yellow:#ffe228`; `--color-moss-green:#59e25d` (decorative blobs only); `--color-fuchsia:#e261e5` (decorative blobs only); `--color-slate:#5f5c6e`; `--color-canvas:#f9fbf2` (page canvas, no pure white); `--color-soft-meadow:#eff2e5`; `--color-charcoal:#222222`; `--color-onyx:#000000`; `--color-success:#1b5e20`; `--color-error:#b00020`; near-white surfaces/cards/inputs `#fefefe` (never `#ffffff`); meta aliases: `--primary:var(--color-hi-yellow)`, `--secondary:var(--color-deep-ink)`, `--bg-primary:var(--color-canvas)`, `--bg-secondary:var(--color-soft-meadow)`, `--text-primary:var(--color-deep-ink)`, `--text-secondary:var(--color-slate)`, `--text-success:var(--color-success)`, `--text-error:var(--color-error)`, `--border-default:var(--color-deep-ink)`, `--border-error:var(--color-error)`, `--border-success:var(--color-success)`
- dark: `--bg-primary:#0f0b24`; `--bg-secondary:#1a1538`; `--text-primary:#f9fbf2`; `--text-secondary:#b8b5c9`; `--border-default:#f9fbf2`; `--primary:var(--color-hi-yellow)`; `--secondary:#f9fbf2`; preserve yellow primary CTA with `#130e30` button text
- shape: `--radius-sm:12px`; `--radius-md:24px`; `--radius-lg:48px`; `--radius-pill:1440px`; `--shadow-sm:0 1px 2px rgba(19,14,48,0.06)`; `--shadow-md:0 8px 24px rgba(19,14,48,0.08)` (no drop shadows on cards or buttons; reserve shadows for overlays, dropdowns, modals, toasts); `--spacing-8`..`--spacing-96`, `--spacing-gap:16px`; max-width `1200px`; section gap `48-80px`; card padding `24-48px`; element gap `12-16px`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.2, 0.8, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Hedvig Letters Serif` (`400, 700`; fallback `DM Serif Display`, `Source Serif 4`, or `Libre Caslon Text`) for `--font-display`, and `Inter` (`400, 500, 600`, OpenType `"ss01" on, "cv11" on`) for `--font-base`
- scale: `--text-display:64px` (`lh:1`); `--text-heading-lg:48px` (`lh:1.1`); `--text-heading:32px` (`lh:1.15`); `--text-heading-sm:22px` (`lh:1.25`); `--text-subheading:18px` (`lh:1.5`); `--text-body:16px` (`lh:1.5`); `--text-body-sm:14px`; `--text-caption:10px` (`lh:1.2`, small caps `-0.02em` tracking); headings & body `-0.01em` tracking; strict role boundary: `--font-display` ONLY at `>=22px`, `--font-base` for everything else
- icons: Google Material Symbols (`expand_more`, `chevron_right`, `language`, `check`, `dark_mode`/`light_mode`, arrows); exception: flat organic background blobs may be inline SVG or CSS shapes, while all functional icons must be Material Symbols

## COMPONENT OVERRIDES
- btn: All pill-shaped (`--radius-pill:1440px`), no drop shadows; Primary CTA `#ffe228` bg + `#130e30` text, Inter `500` `16px`, `12px 24px` (max 1 primary yellow CTA per viewport); Secondary Dark Pill `#130e30` bg + `#ffffff` text, Inter `500` `16px`, `12px 22px`; `.btn-danger` distinct in both themes
- card: `#eff2e5` (`--bg-secondary`) surface layer, `24px` radius, `24-48px` padding, no drop shadow or border by default; hover `translateY(-2px)` + border-color change (not shadow); focus-within highlights border; CSS shimmer skeleton
- other: Email input `#fefefe` bg, `1px solid #000000` border, `#130e30` text, `#5f5c6e` placeholder, Inter `400` `16px`, `--radius-pill`, `12px 22px` padding

## SECTIONS
- header: Non-sticky top bar on `#eff2e5` flush on canvas (no shadow); left logo, centered nav links (`Inter 500 16px #130e30`, chevron-down icons for dropdowns), right globe language icon + CTA pair + `.theme-toggle`
- hero: Two-column split: left `Hedvig Letters Serif 700 48-64px` (`lh:1.0-1.1`) `#130e30` headline, `Inter 16-18px` `#5f5c6e` subtext, pill email capture + yellow CTA, invented trust badge; right `#fefefe` `24px`-radius product mockup card floating over flat, irregular, overlapping decorative blobs in `#59e25d`, `#e261e5`, `#ffe228`, and `#130e30`
- extra: Customer Logo Trust Strip (right after Hero): full-width `#eff2e5` band, `48px` vertical padding, horizontal row of 8 monochrome invented client logos in `#130e30`, each with small-caps `CASE STUDY` link (`Inter 500 10px #5f5c6e`) + right chevron below
- features: 3 equal columns (`1 col` mobile); `#eff2e5` cards (`24px` radius, `24-48px` padding), small logo mark at top, `Hedvig Letters Serif 700 22-32px` heading, `Inter 400 16px` `#5f5c6e` body
- how_it_works: 3 steps in responsive flex row (stack mobile) with number, Hedvig/Inter heading, Inter body
- testimonials: Horizontal carousel with 3 visible `#eff2e5` cards (`24px` radius, `32px` padding) on desktop; quote (`18-32px` Hedvig/Inter), `40px` circular avatar + `Inter 500 14px` name + `400 12px` `#5f5c6e` title; arrow controls (Material Symbols), pagination dots (inactive `#5f5c6e` line/rect, active `#ffe228` pill), `aria-live` region
- pricing: 3 `#eff2e5` tier cards (`24px` radius, `24-48px` padding), price, `check` list, CTA; recommended tier uses distinct border or badge (no shadow) + yellow CTA (others dark pill/secondary)
- faq: Semantic accordion (`aria-expanded`, `aria-controls`) matching surface system
- cta: Centered with generous whitespace, headline, subtext, 1 primary yellow CTA (+ optional email form)
- footer: Multi-column flex (stacked mobile) with logo, invented secondary links, copyright

## DO / DONT
- do: Differentiate surfaces with `#f9fbf2` canvas + `#eff2e5` Soft Meadow layer rather than shadows, enforce `Hedvig Letters Serif` for `>=22px` headings and `Inter` (`ss01`, `cv11`) for UI/body, keep max 1 primary yellow CTA per viewport, keep `#130e30` text on `#ffe228` in dark mode
- dont: Never use `#ffffff` as page/card background (`#fefefe` for near-white), never put drop shadows on cards or buttons, never use `Inter` for display headlines or `Hedvig` for UI labels, never use `#59e25d`/`#e261e5` outside decorative blobs, never use real brand names/logos/copy
