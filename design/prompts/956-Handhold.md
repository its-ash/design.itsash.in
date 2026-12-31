# THEME: Handhold Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: strictly monochrome editorial canvas; whisper-weight serif headings over regular sans body on warm cream paper; zero shadows, structure via radius and whitespace; single chromatic blue/gold decorative wave illustration
- brand: invent fictional brand, product, realistic English copy (no lorem-ipsum-only); never use "Handhold" name, logo, trademarks, or product names; Edit Mode constraint: if editing existing markup, add no HTML tags/DOM nodes, style existing classes only, omit modal/validation JS unless requested

## TOKENS
- light: `--color-ink-black:#000000` (primary text, headings, card borders, filled CTA bg); `--color-paper-cream:#f2f1ed` (page canvas/default bg, never `#ffffff`; use `#fefefe` only when near-white needed); `--color-warm-border:#dbd7cd` (elevated surfaces, hairline dividers); `--color-stone-gray:#737373` (secondary text, muted labels); `--color-ash-gray:#999999` (tertiary text, helper copy, disabled); `--color-pure-white:#ffffff` (text on dark CTAs, card surfaces); mapped: `--primary:#000000`; `--secondary:#737373`; `--bg-primary:#f2f1ed`; `--bg-secondary:#ffffff`; `--text-primary:#000000`; `--text-secondary:#737373`; `--text-success:#000000`; `--text-error:#000000`; `--border-default:#dbd7cd`; `--border-error:#000000`; `--border-success:#000000`
- dark: invert monochrome palette under `@media (prefers-color-scheme: dark)` and `.dark`: canvas `#000000` or near-black; text `#f2f1ed` or `#ffffff`; card surfaces `#1a1a1a` or dark neutral; borders `#333333`; preserve contrast pairing
- shape: `--radius-sm:8px`; `--radius-md:24px`; `--radius-lg:32px`; `--shadow-sm:none`; `--shadow-md:none`; spacing `--spacing-4:4px`, `--spacing-8:8px`, `--spacing-12:12px`, `--spacing-16:16px`, `--spacing-20:20px`, `--spacing-24:24px`, `--spacing-28:28px`, `--spacing-32:32px`, `--spacing-40:40px`, `--spacing-48:48px`, `--spacing-72:72px`, `--spacing-80:80px`, `--spacing-128:128px`; `--spacing-gap:16px`; page max-width `1200px` centered; section gap `48px`; card padding `28-32px`; element gap `16px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:2000`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Google Font weight 400 only); `--font-display:'Cormorant Garamond',serif` (Google Font weight 300 only, substitute for bureauSerif)
- scale: `--text-caption:12px` (lh 1.33, ls -0.013em); `--text-body-sm:14px` (lh 1.43, ls -0.011em); `--text-body:16px` (lh 1.50, ls -0.009em); `--text-subheading:20px`; `--text-heading-sm:28px`; `--text-heading:40px`; `--text-display:72px`; serif display: weight 300, lh 1.0, ls -0.03em, OpenType `"liga" on, "kern" on`; sans body: weight 400, ls 0em at 16px+; display headline 40-72px centered; body subtitle Inter 16px `#000000` (no muted color) centered under display headlines
- icons: Google Material Symbols/Icons via Google Fonts `<link>`

## COMPONENT OVERRIDES
- btn: primary filled CTA `#000000` bg, `#ffffff` text, Inter 14px 400, `9999px` pill radius, `10px 18px` padding, no border/shadow; ghost nav link Inter 14px 400 `#000000`, transparent bg, `8px` radius indicator; sign-in link Inter 14px 400 `#000000`, no bg/border, right-aligned equal weight to nav link
- card: `#ffffff` bg, `24-32px` radius, `28-32px` padding, no shadow, no border
- other: top announcement bar full-width flush strip, Inter 12-14px 400 `#000000`, transparent bg, ~8px vertical padding

## SECTIONS
- header: transparent bg over `#f2f1ed` canvas, ~56-64px height, no bottom border/fill; logo left, nav links + sign-in right (Inter 14px 400 `#000000`); flush announcement bar above
- hero: centered single-column on `#f2f1ed`: announcement bar, nav, 72px serif display headline, 16px `#000000` subtitle, pill CTA, full-width edge-to-edge blue/gold decorative wave illustration placeholder
- features: 3 cards (`#ffffff`, `32px` radius, `32px` padding): 28px serif headline, 16px sans body, `24px` gap between headline and body
- how_it_works: 3 steps with numbered indicators (Material Icons or numerals), serif subheadings, sans body
- testimonials: 2-3 cards with quote (serif or sans), author name, role
- pricing: 3 tiers with feature lists, price display, CTAs
- faq: CSS-driven keyboard-accessible accordion
- cta: centered headline, subtitle, primary CTA
- footer: minimal layout with secondary links, logo, copyright
- extra: partner logo strip: 5 monochrome fictional logos (Inter 16px wordmarks or grayscale marks in `#000000`), centered row, `32-40px` gap (`40px` target), `48px` vertical padding

## DO / DONT
- do: keep UI 0% chromatic monochrome (only signature blue/gold wave illustration has color); convey hierarchy via serif/sans switching, size steps, and tracking; enforce `#f2f1ed` cream page canvas
- dont: no chromatic UI colors; no bold/semibold weights in either font; no drop shadows, glows, or elevation; no `#ffffff` page/section background; never mix serif and sans inside one text block; no unrequested modal/validation JS
