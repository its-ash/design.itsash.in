# THEME: CQCM
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: verdant cooperative megaphone; flat, saturated solid chromatic blocks alternating with crisp white/mint reading surfaces; bold uppercase display type and circular photography
- brand: invent fictional brand, product, and English copy; never use "CQCM", its logo, trademarks, or product names

## TOKENS
- light: `--color-cooperative-green:#44d991` (dominant hero/stat/dot surface); `--color-civic-blue:#4c92e9` (news card upper image surface); `--color-sunset-coral:#ff6a51` (single-use stat/accent); `--color-mint-whisper:#eaf9f2` (soft card/nav surface); `--color-ink-black:#000000` (buttons, borders, text); `--color-paper-white:#ffffff` (use `#fefefe` where near-white needed); `--color-steel-gray:#666666` (dates/meta); mapped to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `.dark` and `@media (prefers-color-scheme:dark)`; pair light text on dark backgrounds seamlessly
- shape: base `4px`; spacing `--spacing-8/20/40/60/80/100/120/200`; `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:100px` (pill); `--shadow-sm`, `--shadow-md`, `--shadow-lg:rgba(0,0,0,0.1) 0px 0px 20px 0px` (nav halo only); max-width `1280px`; section gap `60-80px`; card grid gutter `20px`
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-athletics`: `'Archivo Black', sans-serif` (Athletics substitute; weights `400, 500`; tracking `0.04em` at `>=22px`, `0.004em` at `<=16px`); `--font-base` / `--font-manrope`: `'Manrope', sans-serif` (weight `400`; tracking `0.01em` at `12-18px`, `0.011em` at `20-22px`)
- scale: `--text-caption:12px/1.3/0.12px`; `--text-body-sm:14px/1.3/0.14px`; `--text-body:16px/1.4/0.16px`; `--text-subheading:18px/1.3/0.18px`; `--text-subheading-lg:20px/1.3/0.22px`; `--text-heading-sm:22px/1/0.88px`; `--text-heading:48px/1/1.92px`; `--text-heading-lg:59px/1/2.36px`; `--text-display:78px/1/3.12px`
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Pill Filled `#000000` bg, `#ffffff` text, Manrope `14-16px` `400`, `0.01em` tracking, uppercase, `100px` radius, `10px 20px` padding; Pill Ghost `#ffffff` bg, `1px` `#000000` border, `#000000` text, Manrope `14px` uppercase, `100px` radius, `10px 20px` padding; never fill buttons with chromatic colors
- card: News Card `8px` radius, no shadow, `#4c92e9` upper image area with centered circular photo (`50%` radius, `~240-280px` diameter, `4px` subtle edge), `#ffffff` lower text area (`20px` padding), Category Tag (`#ffffff` bg, `#000000` text, uppercase Athletics `12px` `0.04em`, `0-4px` radius, `0` or `7px 10px` padding) + Manrope `12px` `#666666` date, `16-18px` headline, `14px` body, black pill "LIRE"-style CTA
- other: Stat Block `8px` radius, `20px` padding, rotating solid fill (`#44d991`, `#eaf9f2`, `#4c92e9`, `#ffffff`, `#ff6a51`), Athletics `48-78px` `500` `0.04em` `#000000` number + vertical/stacked `12-14px` uppercase label, 5-block staircase (`~30px` X/Y offset); Section Heading Manrope `22-24px` mixed-case left-aligned (no underline) paired right with "See All" link (`8px` black dot + `12px` uppercase Athletics, no underline); BEM naming enforced

## SECTIONS
- header: single non-sticky `#ffffff` bar, no border or `1px` `#000000` bottom border, `15-20px 40px` padding, left wordmark + green geometric mark, uppercase Manrope `14px` `#000000` links (`20-30px` gap), right ghost pill "PLUS"-style CTA
- hero: split layout (stacks on mobile); left full-bleed photo (`0px` radius, flush to left viewport and green panel) overlaid with regular grid of `~30px` `#44d991` dots bleeding off edges; right solid `#44d991` panel (`0` border/shadow) with uppercase Athletics `48-78px` `500` `0.04em` `#000000` headline + bottom-left `100px` black pill CTA
- features: 3 news-style cards (`#4c92e9` upper + circular image + `#ffffff` lower) in 3-column grid (`20px` gutters)
- how_it_works: 3 steps with stat-block or card styling
- testimonials: cards with `50%` circular image frames inside `#4c92e9`
- pricing: 3 tier cards
- faq: CSS-driven accordion (ask user before writing JS for validation, popups/modals, or helper utilities)
- cta: solid `#44d991` green panel with uppercase Athletics headline + black pill CTA
- footer: `#ffffff` background with secondary links
- extra: optional 5-block staircase stats band (`~30px` staggered vertical/horizontal offset)

## DO / DONT
- do: use Athletics `400-500` (`0.04em`) for display/badges and Manrope `400` (`>=0.01em`) for body/headings; keep `100px` black/ghost pill buttons; reserve `#44d991` for hero/stat blocks/dots and circular crops for `#4c92e9` imagery; use `#eaf9f2` when white feels clinical; ask before adding unrequested markup or validation/modal JS
- dont: never use chromatic colors as button fills; never add shadows to cards/buttons (nav halo only); never mix Athletics into body or Manrope into hero headlines; never use `#ff6a51` more than once per surface; never use square buttons, gradients, blurs, or glass effects
