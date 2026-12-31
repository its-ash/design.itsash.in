# THEME: André Cândido Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 97% achromatic editorial portfolio; Ink Black and Paper White with grayscale neutrals, dramatic radius contrast (8/24/800px), shadow-free surfaces, single `#fef199` yellow accent in dark CTA/footer only
- brand: fictional brand, product, and English copy only; never use "André Cândido" or real trademarks

## TOKENS
- light: `--color-ink-black:#111118` (primary text, dark footer, filled btn bg); `--color-paper-white:#fefefe` (canvas, cards, inverted btn text; use `#fefefe` not `#ffffff`); `--color-soft-ash:#dddddd` (muted borders, placeholders, secondary dividers); `--color-stone-gray:#bdbdbd` (list dividers, body borders, tertiary lines); `--color-slate:#7c7c7c` (helper text, de-emphasized copy, metadata); `--color-graphite:#333333` (body link text & borders); `--color-true-black:#000000` (hard list/structural dividers); `--color-night-forest:#283338` (nav borders & text); `--color-highlighter-yellow:#fef199` (highlight wash & dark footer/CTA accent only); mapped to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); seamless bg/text inversion with contrast pairing
- shape: `--radius-sm:8px`; `--radius-md:24px`; `--radius-lg:800px`; `--radius-nav:80px`; `--radius-badge:50px`; `--radius-heading:150px`; `--shadow-sm`/`--shadow-md` defined unused (shadow-free); `--spacing-gap`; section gaps `80-120px`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `Inter`, `Manrope`, or `DM Sans` (PP Mori substitute); `--font-display`: `Playfair Display`, `DM Serif Display`, or `Libre Caslon Display` (Editorial New substitute, weight 200)
- scale: `--text-caption` `12px`/1.4/`1.28px`; `--text-body-sm` `14px`/1.4/`1.5px`; `--text-body` `16px`/1.4/0; `--text-subheading` `18px`/1.4; `--text-heading-sm` `24px`/1.2; `--text-heading` `48px`/1.1; `--text-heading-lg` `72px`/1.1; `--text-display` `160px`/1.0; apply `0.107em` letter-spacing to all PP Mori text at `12-15px`; Editorial New weight 200 strictly at `>=48px` only
- icons: Google Material Symbols/Icons only; down-arrow on About label, arrow inside circular CTA capsule

## COMPONENT OVERRIDES
- btn: Filled Pill (`#111118` fill, `#fefefe` text, 1px `#111118` border, `24px` radius, `16px 10px` pad, sans 600 `14-15px` uppercase, `0.107em` tracking); Ghost Pill (transparent, 1px `#111118` border, `#111118` text, `24px` radius, `16px 10px` pad); Capsule Link (`8px` radius, 1px `#333333`/`#111118` border, sans 400 `14-15px`)
- card: Work Card (`8px` radius, `800px` capsule bleeding image regardless of aspect ratio, overlaid sans 600 project name, no shadow); About Card sidebar (portrait image, uppercase sans `12-14px` "YOUR NEW PARTNER" + down-arrow icon, sans 16px intro, embedded ghost btn); Project Detail Image Card (`800px` capsule/lozenge, no pad/border/shadow)
- other: floating circular "AVAILABLE NOW" text badge; horizontal monochrome service/client logo row (`24-40px` gaps, grayscale filters, no borders)

## SECTIONS
- header: sticky white bar, 1px bottom border, `80px` nav container radius at breakpoints; left logo block, centered links (Work, Services, About) in sans `15-16px`, right capsule CTA
- hero: full-width Editorial New weight 200 display headline at `70-160px` (no max-width); sans subheadline; filled pill primary + ghost pill secondary CTAs; single floating circular "AVAILABLE NOW" badge
- features: 3 Work Cards in asymmetric editorial grid, `800px` capsule images, overlaid project names
- how_it_works: 3 numbered steps with sans headings & body copy
- testimonials: client quotes with monochrome attribution
- pricing: 3 tiers with feature lists, 1 highlighted tier
- faq: keyboard-accessible accordion Q&A
- cta: dark `#111118` panel; massive pill btn (`150px` radius, `#fef199` outline, display/sans `48-72px` text) touching separate `50px`-radius circular arrow capsule
- footer: dark `#111118` panel, `#fef199` yellow accent reappearance, secondary links, horizontal monochrome logo row

## DO / DONT
- do: preserve `80-120px` section gaps; keep page 97% achromatic; run display headlines full-width without max-width; preserve `8px`/`24px`/`800px` radius scale
- dont: never use display serif below `48px` or above weight 200; never use `#fef199` outside dark CTA/footer; zero drop shadows anywhere
