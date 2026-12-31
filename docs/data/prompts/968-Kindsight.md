# THEME: Kindsight
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm editorial SaaS on cream linen canvas with deep olive hero, terracotta CTAs, and hand-drawn chartreuse underline accents.
- brand: Fictional brand, product, and copy in English; never use "Kindsight", its logo, trademarks, or product names.

## TOKENS
- light: `--primary:#de7653` (terracotta); `--secondary:#e1f079` (chartreuse); `--bg-primary:#faf5f1` (cream, never `#ffffff` for canvas/surfaces); `--bg-secondary:#fefffa` (linen); `--bg-tertiary:#e5e1d6` (warm sand); `--bg-dark:#3d4128` (olive hero); `--text-primary:#0e0f0a` (ink); `--text-secondary:#0a0a0a` (midnight); `--text-on-dark:#faf5f1`; `--text-success`, `--text-error`; `--border-default:rgba(14,15,10,0.10)` to `rgba(14,15,10,0.15)`; `--border-error`, `--border-success`; coral accent `#e7573d`; deep olive input `#24280f`. Pure `#ffffff` reserved only for text on terracotta buttons.
- dark: Switch bg/text tokens under `.dark` & `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairings.
- shape: `--radius-sm:3px`; `--radius-md:10px`; `--radius-lg:24px`; `--radius-pill:50px`; `--radius-badge:18px`; `--shadow-sm:0 1px 2px rgba(14,15,10,0.04)`; `--shadow-md:none` (tonal contrast for depth); 4px scale `--spacing-4`..`--spacing-96`, `--spacing-gap:24px`; max-width 1200px, section gaps 80-120px, card pad 40px, element gaps 12-24px.
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Playfair Display (Times Now substitute); `--font-base`: Inter (Founders Grotesk substitute).
- scale: Display Playfair Display w200-300 (never >w400), 30-120px, leading 0.78-1.00, tracking -0.017em to -0.064em; body Inter w400 16px, leading 1.40, tracking -0.008em (w500 UI emphasis). Italic emphasis: exactly one climax word per display headline is italicized + underlined with hand-drawn `#e1f079` stroke (on `#3d4128` hero: chartreuse text + underline; on cream: `#0e0f0a` ink text + chartreuse underline).
- icons: Google Material Symbols only (checkmarks, accordion expand, close, status).

## COMPONENT OVERRIDES
- btn: Primary filled CTA: `#de7653` bg, `#ffffff` text, 10px radius, Inter 16px w400, 14px 24px pad, no border; Hero outline/secondary: `#e1f079` bg, `#0e0f0a` text, 10px radius, 14px 24px pad; Outlined coral pill: 2px solid `#e7573d`, `#e7573d` text, transparent fill, 50px radius, Inter 14-16px w400, 12px 24px pad; Login outlined: 1px solid `#0e0f0a` border, transparent fill, `#0e0f0a` text, 10px radius, 8px 20px pad.
- card: Feature cards: transparent on cream, no border, 0px card radius, inner screenshot 24px radius + `--shadow-sm`. Testimonial/Pricing cards: `#fefffa` linen bg, 24px radius, hairline border.
- other: Inputs: 1px solid `#24280f`, transparent or `#fefffa` fill, 10px radius, 12px 16px pad, Inter 16px `#24280f`, 40% opacity placeholder, focus 2px `#e1f079` outline/border shift. Notification Badge: `#fefffa` bg, 18px radius, subtle border, 16px 20px pad, 10px w500 caps label at 60% opacity, 16px w500 name, 14px detail, 8px `#e7573d` alert dot. Score Circle: 120px diameter, 6px stroke, `#e5e1d6` track, `#e1f079` arc fill, center Playfair Display 40px w300 `#0e0f0a` number, 14px Inter label below.

## SECTIONS
- header: Top Promo Banner (~48px height, full-width `#faf5f1`, centered 14px Inter `#0e0f0a` text + right `#e1f079` pill button) above non-sticky `#faf5f1` nav with hairline bottom border: logo left, center links (Products, Who We Serve, Pricing, Resources, Company), right Login outlined + Get a Demo filled + dark mode toggle.
- hero: Full-bleed `#3d4128` olive, 2-col split: left (40-50%) oversized Playfair Display headline with one italic chartreuse-underlined word + `#e1f079` & `#de7653` buttons; right (50-60%) layered mockup with overlapping `#fefffa` 24px-radius hairline cards, charts/badges in `#e1f079` & `#de7653`, faint shadow.
- features: `#faf5f1` bg, 80px v-pad, 3-col row (stack mobile): 24px-radius screenshot left/top, 50-60px Playfair Display headline with one italic chartreuse-underlined word, 16-18px Inter body max-width 480px.
- how_it_works: `#e5e1d6` warm-sand block, 3 numbered steps with Material Symbols, Playfair Display subheadings, Inter body.
- testimonials: `#faf5f1` bg, 2-3 `#fefffa` 24px-radius quote cards with `#0e0f0a` text & attribution.
- pricing: 3 tiers on `#faf5f1`; `#fefffa` 24px-radius hairline cards, Playfair Display tier name, price display, check-icon feature list, `#de7653` filled CTA on recommended tier, outlined on others.
- faq: `#faf5f1` bg, hairline-bordered accordion with Material Symbols expand icon.
- cta: `#3d4128` olive or `#e5e1d6` warm-sand block, Playfair Display headline with italic chartreuse emphasis, `#de7653` filled button.
- footer: `#faf5f1` bg, hairline top border, logo, link columns, copyright, Inter 14px.
- extra: Logo Trust Bar (after hero): `#faf5f1` bg, centered, 60px v-pad, 40px w300 Playfair Display headline ("Driving these missions forward"), single row of 5-6 monochrome `#0e0f0a` logos (32px height, evenly spaced).

## DO / DONT
- do: Pair `#faf5f1` canvas with `#fefffa` cards and `#3d4128` olive hero; keep display serif weight 200-300; italicize and chartreuse-underline one climax word per display headline; left-align all body copy.
- dont: Never use "Kindsight" brand/marks; never use `#ffffff` for light-mode backgrounds/surfaces (terracotta button text only); never use `#e1f079` as body text color; never center-align body paragraphs.
