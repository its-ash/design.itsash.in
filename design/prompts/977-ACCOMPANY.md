# THEME: ACCOMPANY Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome editorial broadside on bone-white canvas; zero elevation; heavy image-to-text ratio where photography is the sole carrier of color
- brand: invent fictional brand, product names, and English copy; forbid "ACCOMPANY", its logo, trademarks, or product names

## TOKENS
- light: `--color-bone-white:#ffffff` (sole page/surface canvas); `--color-obsidian-ink:#000000` (all text, headings, nav, borders, icons); `--color-carbon-edge:#0a0a0a` (structural dividers); `--primary:#000000`; `--secondary:#0a0a0a`; `--bg-primary`/`--bg-secondary:#ffffff`; `--text-primary`/`--text-secondary`/`--text-success`/`--text-error:#000000`; `--border-default`/`--border-error`/`--border-success:#000000`
- dark: invert under `.dark` & `@media (prefers-color-scheme: dark)` (`#000000` bg, `#ffffff` text, `#ffffff` borders); `localStorage` persistence
- shape: `--spacing-10:10px`; `--spacing-14:14px`; `--spacing-21:21px`; `--spacing-35:35px`; `--spacing-71:71px`; `--spacing-gap:10px`; `--radius-sm/md/lg:0px` (sharp everywhere); `--shadow-sm/md:none`; max-width `1200px` centered single-column scroll; section gap `71px`; card pad `14px`; element gap `10px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:1000`

## TYPOGRAPHY & ICONS
- fonts: `--font-items-light:'Cormorant Garamond',serif` (w300, substitute for Items-Light); `--font-syndicatgroteskmedium:'Inter',sans-serif` (w500, substitute for SyndicatGroteskMedium); `--font-arial:Arial,Helvetica,sans-serif`; `--font-base:var(--font-syndicatgroteskmedium)`
- scale: `--text-caption:13px` (Arial uppercase, lh 1.2, tracking 0; metadata, labels, footer); `--text-body-sm:16px` (Inter w500, lh 1.0, tracking -0.48px; body blocks lh 1.20, max 50-60ch); `--text-subheading:18px` (lh 1.2, tracking -0.54px); `--text-heading:44px` (Items-Light, lh 1.1, tracking -1.32px); `--text-display:80px` (Items-Light w300, lh 0.90, tracking -1.6px; 48px on mobile)
- icons: Google Material Symbols Outlined

## COMPONENT OVERRIDES
- btn: `0px` radius; typographic text-based actions only; no filled backgrounds, no pill shapes
- card: `0px` radius, no card bg, no padding box; image and text sit directly on white canvas; `1px #000000` vertical hairline dividers separate columns; `10-14px` image-to-caption gap
- other: form/input states communicated via hairline borders and typography only (no green/red semantic state colors)

## SECTIONS
- header: fictional wordmark top-left; `WORK / ABOUT / SERVICES / CONTACT` top-right in Inter `16px` w500 uppercase tracking `-0.48px` `#000000`, `35px` gap + theme toggle; no bg, border, or shadow
- hero: `80px` Items-Light left-aligned display headline (2-3 lines, wide col, no max-width on type); below: `16px` Inter w500 body (`lh 1.20`, `-0.48px`, `~50-60ch`); full-bleed landscape image frame (`0px` radius, no border/shadow) w/ vertical-center `<-` / `->` controls on left/right edges and `'1/6'` `13px` Arial counter below-left
- features: 3 equal cols w/ `1px #000000` vertical hairline dividers; full-bleed square/landscape `0px` image, uppercase Arial `13px` label, 2-3 line `16px` Inter w500 description
- how_it_works: 3 steps; uppercase Arial `13px` step numbers + `16px` body blocks; hairline dividers; `71px` vertical gaps
- testimonials: `16px` body quotes + uppercase Arial `13px` attribution; hairline dividers
- pricing: 3 hairline-bordered cols; uppercase Arial `13px` tier names, `44px` Items-Light prices, `16px` feature lists, typographic CTAs only
- faq: uppercase `13px` section-label questions + `16px` body answers; hairline dividers
- cta: `80px` Items-Light left-aligned 2-line headline (`We'd love to talk about how we can [fictional verb]. Get in touch.`); headline IS the CTA; no button
- footer: 3 cols (`13px` uppercase Arial `#000000` on `#ffffff`, no borders, `10px` row gap); left: address; center: `EMAIL / INSTAGRAM / LINKEDIN / BEHANCE`; right: `BACK TO TOP` + secondary links

## DO / DONT
- do: `#000000` on `#ffffff` exclusively; `80px` Items-Light (`lh 0.90`, `-1.6px`) headlines; `1px solid #000000` hairline rules between sections; Arial `13px` uppercase metadata/tags/footer; `0px` radius everywhere; `71px` section gaps; large editorial plates (`placehold.co` w/ cinematic alt text)
- dont: no UI colors, grays, tints, or gradients (color lives only in photos); no shadows/elevation; no rounded corners; never set body copy in Items-Light (reserved for `80px`/`44px`); no green/red semantic state colors; no filled button backgrounds
