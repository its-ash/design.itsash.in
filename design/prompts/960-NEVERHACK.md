# THEME: NEVERHACK Sovereign Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp enterprise cybersecurity and AI sovereign tech; 95% cool neutrals with subtle purple-tinted shadows, hairline bands, floating interactive AI chat hero widget, and strict color rationing
- brand: invent fictional brand, product, square negative-space letter monogram, and realistic English copy; never use "NEVERHACK", its logo, monogram, trademarks, or product names

## TOKENS
- light: `--color-sovereign-ink:#0a0f1f` (primary text, headlines, nav, dark fills; never `#000000` for body text); `--color-signal-white:#ffffff` (card surfaces, elevated panels, dark-fill button text; `#fefefe` near-white canvas alternative); `--color-mist-surface:#f6f7fc` (page canvas, soft cards, wash bands); `--color-cool-hairline:#e5e7eb` (borders, dividers, inputs); `--color-shadow-lichen:#d8d7e2` (card inset shadow tint); `--color-carbon-gray:#4e4e4e` (secondary text, muted labels); `--color-ash-gray:#999999` (tertiary text, disabled); `--color-sovereign-violet:#6b2bea` (brand accent, AI highlights, chat AI bubble, badge dots, icon accents); `--color-violet-wash:#afa9fd` (AI capability tags/wash); `--color-cyber-cyan:#28d3fe` (decorative accent, max 1 use/page); `--color-alert-crimson:#dc2626` (critical/CERT/crisis state only); `--color-crimson-glow:#f4baba` (red decorative detail); `--color-info-blue:#2563eb` (info badges, neutral data callouts)
- dark: `@media (prefers-color-scheme: dark)` and `.dark` overrides enforcing contrast pairing
- shape: `--radius-sm:6px`; `--radius-md:10px` (inner cards); `--radius-lg:14px` (cards; highlight cards `16-20px`; chat surface ~`18px`); `--radius-nav-pill:18px`; `--radius-pill:9999px`; shadows: `--shadow-subtle:rgba(0,0,0,0.4) 0px 0px 1px 0px, rgba(0,0,0,0.08) 0px 4px 8px 0px`; `--shadow-md:rgba(40,30,93,0.04) 0px 4px 12px -4px, rgba(0,0,0,0.03) 0px 1px 2px 0px`; `--shadow-xl:rgba(40,30,93,0.25) 0px 30px 45px -30px, rgba(0,0,0,0.1) 0px 18px 36px -18px`; `--shadow-lg:rgba(220,38,38,0.32) 0px 12px 24px -10px, rgba(0,0,0,0.08) 0px 4px 8px 0px` (emergency only); base `4px` spacing `--spacing-4` to `--spacing-144` (`4,8,12,16,20,24,28,32,40,48,56,64,80,96,128,144`); max-width `1200px` centered; section gap `80px`; card padding `32px`; element gap `12px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Google Fonts weights 400, 500; free substitute for Roobert)
- scale: `--text-caption:11px`; `--text-body-sm:14px`; `--text-body:16px`; `--text-body-lg:18px`; `--text-subheading:22px`; `--text-heading-sm:24px`; `--text-heading:32px`; `--text-heading-lg:40px`; `--text-display:52px`; `--text-display-xl:72px`; tighten tracking aggressively at large display sizes; open `+0.08-0.12em` on ALL-CAPS eyebrows/badges
- icons: Google Material Symbols/Icons via Google Fonts

## COMPONENT OVERRIDES
- btn: Primary Filled `#0a0f1f` fill, `#ffffff` text, `9999px` pill, `12px 24px` padding, 15px 500, `--shadow-subtle`; Ghost Outlined transparent fill, 1px `#0a0f1f` border, `#0a0f1f` text, `9999px` pill, `12px 24px` padding, 15px 500, no shadow; Nav Pill Active `18px` radius, `8px 16px` padding, `#0a0f1f` fill, `#ffffff` text, 13px 500; Alert Emergency `9999px` pill, `#dc2626` fill, `#ffffff` text, `12px 24px` padding, 15px 500, `--shadow-lg` (CERT/crisis only)
- card: Capability Card `14px` radius, `#ffffff` surface, 1px `#e5e7eb` border, `32px` padding, `--shadow-md`, 12px ALL-CAPS +0.08em eyebrow, 22-24px heading, body, `"Learn more →"` link in `#6b2bea`; Highlight Card `16-20px` radius, `#f6f7fc`/`#ffffff` fill, 1px `#e5e7eb` border, `32-40px` padding, violet dot indicator, heading, description, embedded `10px` radius lighter sub-card with `01`/`02`/`03` numbered list; Principle Card borderless/bg-less typographic card with `2-3px` tall ~`24px` wide top-underline (violet/blue/cyan), 24-32px heading, body
- other: AI Chat Widget ~`18px` radius, `#ffffff` surface, `--shadow-xl`, user bubble `#e5e7eb` fill / `#0a0f1f` text (`14px` radius, 14px), AI bubble `#6b2bea` fill / `#ffffff` text (`14px` radius, 14px 500), pill `999px` input (`#ffffff`, 1px `#e5e7eb` border, `12-16px` padding, `"Enter your message"` in 14px `#4e4e4e`, right-edge 32x32 up-arrow submit & mic buttons); Eyebrow 12px 500 ALL-CAPS +0.12em (`#6b2bea` or `#4e4e4e`, no bg/border); Category Badge inline `6px` radius, `10px 12px` padding, 11-12px 500 ALL-CAPS +0.08em (AI on `#afa9fd`, MSP neutral, CRITICAL crimson)

## SECTIONS
- header: sticky `#ffffff` bg, 1px `#e5e7eb` bottom border, ~64-72px height; left fictional wordmark + square negative-space letter monogram; center 6-7 nav items 15px 500 `#0a0f1f`; right ghost `"Sign in"`, 3 text nav items, dark `"Cyber AI"` Nav Pill Active, `"Contact"` text
- hero: 2-column split: left eyebrow + 52-72px display headline + body + 2-button group; right floating AI chat widget vertically centered against headline
- features: alternating full-width `#ffffff` and `#f6f7fc` bands separated by hairlines; 3-column equal-width Capability Card grid (`12-24px` gutters)
- how_it_works: 3 steps (can use Highlight Card `01/02/03` sub-card or borderless 3-col Principle typographic grid)
- testimonials: alternating band with customer quotes
- pricing: 3 tiers
- faq: accordion FAQ
- cta: final CTA band
- footer: footer with secondary links
- extra: Top Notification Banner (~40px tall, white/light bg, 1px bottom border, centered 12-13px text, violet sparkle/dot icon, violet `"Access the report →"` link); Sector Ticker Bar (borderless white row between hero and content, 1px top/bottom `#e5e7eb` hairlines, 13-14px 400 `#4e4e4e` labels with `24-32px` horizontal padding)

## DO / DONT
- do: enforce 95% neutral / 5% accent color rationing (~3.5% `#6b2bea` AI surface, ~1.5% `#dc2626` critical only, <0.5% `#28d3fe` max 1 use/page); keep body text `#0a0f1f`
- dont: never use `#000000` for body text; never pair `#6b2bea` and `#dc2626` in the same component; never use `#dc2626` for non-critical actions, marketing copy, or decorative emphasis; never exceed 1 Cyber Cyan `#28d3fe` accent per page
