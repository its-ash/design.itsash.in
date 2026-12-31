# THEME: Goodnotes
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: paper-white command canvas; near-zero visual noise, zero shadows, no gradients, border-defined surfaces, single saturated aqua CTA
- brand: invent fictional note-taking/productivity brand, product, feature names, and English copy; never use "Goodnotes", its logo, trademarks, or product names

## TOKENS
- light: `--color-pure-canvas: #ffffff` (page/card bg, CTA text); warm off-white `#f6f5ee`; `--color-midnight-ink: #000000` (headlines, body, borders); `--color-deep-charcoal: #1e1e1e` (ghost btn text/border, secondary headings); `--color-graphite: #111213` (dark nav/footer, dark-context links); `--color-slate: #565656` (card body); `--color-ash: #666666` (tertiary); `--color-fog: #888889` (muted helper); `--color-steel: #333333` (badge text); `--color-border-medium: #e8e8e8` (tab underlines, nav separators); `--color-border-soft: #bebebe` (card/modal borders); `--color-aqua-spark: #57d2ee` (primary CTA fill, selected nav); `--color-teal-deep: #45bfdb` (brand wash); `--color-cyan-mist: #bcedf8` (outlined btn borders); `--color-cyan-text: #6dd9f2` (teal-section link accent); `--color-sky-link: #0299e0` (white-context links); `--color-highlighter-yellow: #f2e6b3` (inline highlight); teal tab bg `rgba(87,210,238,0.1)`, border `rgba(87,210,222,0.4)`, text `#222222`
- dark: dark shell `#111213`; use `#fefefe` instead of `#ffffff` on dark surfaces where near-white needed; contrast-paired generic tokens (`--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`)
- shape: radius `10px` (`--radius-sm`/`md`/`lg` on buttons, cards, inputs, tags, UI chrome, screenshot edges); `4px` on focus/link rings; `0px` on tab strips and highlighter spans; `--shadow-sm`/`md: none` (elevation via `0.5-1px` `#bebebe`/`#e8e8e8` borders); base unit `4px`; max-width `1200px` centered; section gap `80px` desktop; card padding `24px`; element gap `24px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; marquee keyframe `marquee-scroll 28s linear infinite`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Plus Jakarta Sans` (weights `400, 500, 600, 700`; Roobert substitute) bound to `--font-base`
- scale: `--text-caption: 10px/1.6`; `--text-body-sm: 14px/1.43`; `--text-body: 16px/1.4`; `--text-subheading: 18px/1.38`; `--text-heading-sm: 22px/1.25` (`-0.35px` / `-0.016em` at `20-22px`); `--text-heading: 24px/1.2` (`-0.48px` / `-0.02em`); `--text-heading-lg: 40px/1.11` (`-1.68px` / `-0.042em`); `--text-display: 48px/1.0` (`-2.4px` / `-0.05em`); normal tracking at body/small
- icons: Google Material Symbols only; inline SVGs, local icon files, Font Awesome 6 Brands, and Simple Icons SVG are forbidden

## COMPONENT OVERRIDES
- btn: Primary CTA (`#57d2ee` bg, `#111213` text, `10px` radius, `8px 16px` pad, `500` `15-16px`, no shadow); Ghost Nav (`transparent`, `#1e1e1e` text, `1px solid #1e1e1e`, `10px` radius, `10px 12px`, `400` `14-15px`); Teal Tinted Feature Tab (`rgba(87,210,238,0.1)` bg, `1px solid rgba(87,210,222,0.4)`, `#222222` text, `0px` radius, `20px 30px`, `500` `16px`, full-width tabs); "Learn More ->" link (`#0299e0` on white / `#6dd9f2` on teal, `500` `14-16px`, no default underline, `4px` focus ring)
- card: `#ffffff` bg, `0.5px solid #bebebe`, `10px` radius, `24px` pad, no shadow; hover shifts border color (no shadow); headline `#000000` `20-24px` `600`; body `#565656` `16px/1.4`
- other: Tab Navigation Strip (`border-bottom: 1px solid #e8e8e8`, `0px` radius; active `600` `16px` `#000000` `border-bottom: 2px solid #000000`, `10px 20px`; inactive `400` `16px` `#666666`, `10px 20px`); Section Heading Block (`700` `40px` `#000000` `-1.68px` lh `1.11` centered + `400` `18px` `#666666` lh `1.4` `max-width: 560px`, `16px` gap); Highlighter Text Accent (inline `#f2e6b3` bg, `0px` radius); Product UI Screenshot Card (`10px` rounded edges, `1px solid #bebebe` or floating on white, no shadow)

## SECTIONS
- header: sticky top nav; logo left, links center-right, ghost nav buttons for dropdowns (Product, Built For, Resources), cyan CTA pinned far right
- hero: centered `700` `48px` (`-0.05em`, lh `1.0`) headline, 1-sentence subtext, single cyan CTA; tabbed product screenshot panel below spanning ~70% content width
- features: 3-column white content cards with headline, body, "Learn more ->" link
- how_it_works: 3 steps; alternating 2-column text-left/product-right on desktop, centered stack on mobile, `80px` gap
- testimonials: white cards (`#bebebe` border) with quote, author, role
- pricing: 3 tiers with feature lists; primary cyan CTA for recommended tier, ghost for others
- faq: semantic `details`/`summary` or ARIA accordion with smooth CSS transitions
- cta: centered heading, subtext, cyan CTA button
- footer: dark shell `#111213` bg, logo, secondary links, Material Symbols social icons
- extra: Logo Marquee Strip above footer (white bg, no border, `#000000`/grayscale logos, `marquee-scroll 28s linear infinite`, `20px 0` padding, `40px+` gap, no card wrapping, subtle overflow mask)

## DO / DONT
- do: restrict `#57d2ee` fill to primary CTA; express elevation purely via `0.5-1px` borders; use `10px` radius globally (`4px` focus/links, `0px` tabs/highlighter)
- dont: zero `box-shadow`, zero gradients; no inline SVGs, Font Awesome, or Simple Icons; no card wrappers inside logo marquee
