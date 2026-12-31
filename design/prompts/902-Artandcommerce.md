# THEME: Artandcommerce Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: stark monochrome gallery editorial; bone paper canvas, true black ink, flush-left Garamond/Grotesk pairing, zero radius/shadow
- brand: invent fictional brand name, product, and English copy; never use "art+commerce", "Artandcommerce", or real trademarks

## TOKENS
- light: `--color-ink:#000000`; `--color-bone:#e7e7e7`; `--color-charcoal:#121212`; `--bg-primary:#e7e7e7`; `--bg-secondary:#e7e7e7`; `--text-primary:#000000`; `--text-secondary:#121212`; `--text-success:#000000`; `--text-error:#000000`; `--border-default:#000000`; `--border-error:#000000`; `--border-success:#000000`
- dark: `--bg-primary:#121212`; `--bg-secondary:#000000`; `--text-primary:#e7e7e7`; `--text-secondary:#e7e7e7`; `--border-default:#e7e7e7`; matching monochrome success/error tokens
- shape: max-width `1440px` centered; spacing scale `4,8,12,16,24,32,36,44,60,80,160px`; `--spacing-gap:12px`; section-gap `44px`; element-gap `12px`; card-padding `16px`; `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px`; `--shadow-sm:none`; `--shadow-md:none` (elevation via whitespace only)
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'EB Garamond','Cormorant Garamond',serif` (weight `400` only, no bold or italic); `--font-ui:'Inter','Helvetica Neue',sans-serif` (weights `400,500,700`)
- scale: `--text-display:56px` (Garamond 400, lh `1.10`, tracking `-1.0px` / `-0.018em`); `--text-subheading:20px` (Garamond 400, lh `1.30`, tracking `-0.36px`); `--text-body:16px` (Garamond 400, lh `1.30`, tracking `-0.29px` / `-0.018em`); `--text-micro:10px` (Inter 500 uppercase, tracking `0.033em`); section labels `8px` (Inter 700 uppercase, tracking `0.038em`); UI sans tracking `0.027em-0.038em`
- icons: Google Material Symbols (search, close, chevron); no inline SVGs

## COMPONENT OVERRIDES
- btn: `0px` radius; `1px` `#000000` border; `#e7e7e7` bone bg; `#000000` ink text; monochrome only (no filled accent CTA color); links/nav hover: `1px` solid ink bottom border only (no fills or color shifts)
- card: transparent container, `0px` radius, no border/shadow, `16px` padding (`44px` top/bottom padding on feature cards)
- other: strict 3-color palette (`#000000`, `#e7e7e7`, `#121212`) across all UI/status states; flush-left layout anchored to left edge

## SECTIONS
- header: full-width `#e7e7e7` bg, `~44px` height, `16px` horizontal padding, no border-bottom/shadow; logo Garamond `400 16px` ink flush-left; nav Inter `500` uppercase `10px` tracking `0.033em` flush-right (`16-23px` gaps), hover `1px` ink bottom border; Material search icon far right
- hero: edge-to-edge full-bleed editorial image (zero margin, padding, radius, border, shadow, no text overlay); `44px` gap below to full-width caption row: artist credit left (Garamond `16px` ink), project tag right (Inter `500` uppercase `10px` tracking `0.033em` ink)
- features: 3 magazine-cover-style cards; single centered image per card, transparent container, no border/shadow/radius, `44px` top/bottom padding, no text overlay on image; Garamond `16px` caption + Inter `10px` uppercase label below
- how_it_works: 3 steps (flex row desktop, column mobile), `44px` gaps, flush-left; `8px` Inter `700` uppercase label + Garamond `56px` or `20px` title + Garamond `16px` body
- testimonials: single editorial block (no card chrome/borders); quote Garamond `20px`, attribution Inter `10px` uppercase tracking `0.033em`
- pricing: 3 columns desktop / stacked mobile; uppercase section label, Garamond `56px` price, Garamond `16px` feature list, monochrome `1px`-border `0px`-radius CTA btn
- faq: accordion (question Inter `500` uppercase `10px` or Garamond `16px`, answer Garamond `16px`), CSS transitions, `aria-expanded`
- cta: Garamond `56px` display headline + short body + monochrome btn, `44px+` breathing room, centered or flush-left
- footer: full-width `#e7e7e7` bg, no top border/shadow; single row pairing Garamond/Grotesk with small uppercase metadata (copyright, legal, social), `12-16px` gaps

## DO / DONT
- do: restrict entire palette to `#000000`, `#e7e7e7`, `#121212`; keep body/nav flush-left; uppercase Inter labels with positive tracking
- dont: never use other colors, tints, accents, gradients, or status hues; never bold/italicize Garamond; never add border-radius (`>0px`) or box-shadows; never center body text or nav; never overlay text on hero/feature images
