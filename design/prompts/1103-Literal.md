# THEME: Literal-Inspired Literary Reading Room
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: quiet printed-page reading room; soft-gray canvas, flat hairline-bordered paper-white cards, literary serif display headings, book-cover collage color, sole forest-green CTA note
- brand: invent fictional brand, product, and English copy; never use "Literal", its logo, trademarks, or product names

## TOKENS
- light: `--color-soft-gray:#f8f8f8` (canvas & section bg; use `#fefefe` for near-white, never `#ffffff` canvas); `--color-paper-white:#ffffff` (card surfaces, button text, input fills); `--color-hairline-gray:#eeeeee` (card/component borders, dividers); `--color-charcoal:#444340` (primary body/UI text, icon strokes, default borders); `--color-warm-gray:#9a988b` (muted helper text, metadata, de-emphasized links); `--color-ink-black:#000000` (headings, dark App Store button, heavy featured-heading borders); `--color-forest-green:#278458` (primary CTA fill & brand asterisk glyph; sole chromatic note); plus semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `.dark` & `@media (prefers-color-scheme:dark)` + `localStorage` + visible toggle (`aria-pressed`/`aria-label`); invert canvas to dark warm tone, cards to slightly lighter dark surface, text to light, borders to subtle dark dividers, preserve `--color-forest-green:#278458` accent w/ WCAG contrast
- shape: `--radius-sm:4px` (buttons, images); `--radius-md:8px` (cards); `--radius-lg:16px` (large media blocks); never intermediate 6px/12px or >16px; `--shadow-sm:0 1px 3px rgba(0,0,0,0.04)`; `--shadow-md:0 1px 3px rgba(0,0,0,0.04)`; base unit 4px, density comfortable; max-width 1200px, section gap 80px, card pad 20px, element gap 20px; `--spacing-8:8px`,`--spacing-16:16px`,`--spacing-20:20px`,`--spacing-24:24px`,`--spacing-28:28px`,`--spacing-40:40px`,`--spacing-80:80px`,`--spacing-160:160px`,`--spacing-180:180px`; `--z-dropdown:100`,`--z-modal:200`,`--z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; Tailwind `@layer`/`@apply` mapped to vars + BEM; JS strictly limited to theme toggle, mobile hamburger nav, FAQ accordion (if not `<details>`), smooth anchor scroll (no validation/modal/helper JS)

## TYPOGRAPHY & ICONS
- fonts: `--font-inter:'Inter',system-ui,-apple-system,Segoe UI,Roboto,sans-serif` (body/UI/buttons); `--font-libre-baskerville:'Libre Baskerville',Lora,'Source Serif Pro','Crimson Text',serif` (headings only, weight 500)
- scale: `--text-caption:14px` (lh 1.45); `--text-body:16px` (lh 1.45; body 15-16px w400, lh 1.45-1.50); `--text-subheading:22px` (lh 1.4); `--text-heading:28px` (lh 1.35); `--text-display:40px` (lh 1.35)
- icons: Google Material Symbols line-based single-stroke in `#444340` or `#9a988b` (magnifying glass, verified check, platform glyph, Apple glyph, right-arrow, social icons); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary CTA (`#278458` bg, `#ffffff` text, Inter 15px w500, `4px` radius, `14px 28px` pad, trailing right-arrow glyph, 100% mobile / auto desktop); Dark App Store (`#000000` bg, `#ffffff` text, Inter 15px w500, `4px` radius, `14px 28px` pad, leading Apple glyph + two-line "Download on the App Store"); Ghost Nav (`transparent`, `#444340` text, Inter 15px w400, no border, underline on hover)
- card: `#ffffff` bg, `1px solid #eeeeee` border, `8px` radius, `20px` pad, max shadow `0 1px 3px rgba(0,0,0,0.04)`; Feature Card (Inter 22px w700 or Libre Baskerville 28px w500 subheading + clean unbulleted text stack at `10px` vertical gap or `4px`-radius unframed product screenshot); Testimonial Card (`40px` circular avatar + Inter 15px w500 name + verified check + platform glyph row, Inter 15px w400 quote below)
- other: Nav Search Input (borderless, transparent bg, `#444340` placeholder, leading magnifying glass, flush in nav bar w/ no visible container)

## SECTIONS
- header: sticky `#ffffff` bar, ~60px height, `1px solid #eeeeee` bottom border; left Inter 22px w700 wordmark + `#278458` asterisk glyph; center full-width borderless search input; right "Sign in" ghost link + `#278458` "Join ->" CTA; no sidebar, mega-menu, or sticky in-page nav
- hero: centered vertical stack; Libre Baskerville 40px w500 `#000000` 2-line headline (8-12 words, `lh 1.35`), Inter 16px w400 subtext, side-by-side Primary CTA + Dark App Store button; below: overlapping collage of 4px-radius book-cover thumbnails (slight rotation variation, zero shadow, no background tint or frame; covers supply all color)
- features: centered Libre Baskerville 28px w500 `#000000` heading; 3-col grid of Feature Cards on `#f8f8f8` canvas
- how_it_works: centered serif heading; 3-col numbered steps (large number, Inter 22px w700 or Libre Baskerville 28px title, Inter 15px w400 desc)
- testimonials: centered Libre Baskerville 28px heading; 3-col grid of Testimonial Cards
- pricing: 3-col `#ffffff` pricing cards on `#f8f8f8` canvas (tier name, price, feature list, CTA; middle tier highlighted w/ `#278458` border/accent)
- faq: semantic `<details>`/`<summary>` or accessible accordion (Inter 16px w500 question, Inter 15px w400 answer)
- cta: `#f8f8f8` canvas, centered serif headline, short subtext, Primary CTA
- footer: `#ffffff` bg, `1px solid #eeeeee` top border, multi-col desktop -> stacked mobile secondary links, copyright, Material Symbol social links

## DO / DONT
- do: reserve `#278458` strictly for primary CTA, middle pricing highlight, and brand asterisk (never decorative text/icon/general border accent); keep `#f8f8f8` canvas & `#ffffff` `1px solid #eeeeee` cards; lock radii strictly to 4px/8px/16px; center all headings & keep symmetric 3-col grids; maintain 80px section rhythm
- dont: no second chromatic color; never use Libre Baskerville for body/captions/buttons/UI; never use `#000000` for primary CTA; no heavy shadows/glows/gradients/glassmorphism/card bg images; no pill buttons or radii >16px or intermediate 6px/12px; no stock photos, abstract gradient art, or illustrations; no asymmetric/left-aligned hero
