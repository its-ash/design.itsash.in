# THEME: Ecosia-Inspired Warm Neutral & Lime
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm neutral monochrome punctuated by a single lime-green accent (#d7eb80) and full-bleed nature photography; no gradients, soft 20px corners
- brand: invent fictional brand name, product, logo, English copy; never use "Ecosia", its logo, trademarks, or product names

## TOKENS
- light: `--primary`: #d7eb80 (sole chromatic accent); `--secondary`: #333333; `--bg-primary`: #ffffff (dominant canvas; use #fefefe for secondary near-white); `--bg-secondary`: #f8f8f6; `--bg-tertiary`: #f0f0eb; `--text-primary`: #333333 (never #000000); `--text-secondary`: #6c6c6c; `--border-default`: #bebeb9; `--border-strong`: #333333; `--text-success`, `--text-error`, `--border-error`, `--border-success`; hero stats overlay `rgba(0,0,0,0.2-0.4)`; donut segments #2d8c3a, #e44b4b, #f5c542, #3aa8e0, #f0a0a0
- dark: define dark tokens under `@media (prefers-color-scheme: dark)` and `.dark`; light bg pairs with dark text, dark surfaces/hero overlay pair with light text
- shape: `--spacing-gap`: 16px, `--spacing-section`: 80px, `--spacing-card`: 24px; `--radius-sm`: 4px, `--radius-md`: 20px (cards/images), `--radius-pill`: 9999px (buttons/inputs/chips); `--shadow-xl`: `rgba(0, 0, 0, 0.2) 0px 11px 33px 0px` (single shadow token, ONLY on hero stats card)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base`: Inter (400, 500, 600, 700) with OpenType features `"cv11", "ss01"`; `--font-display`: Inter Tight or Space Grotesk (400, 600, 700, Founders Grotesk substitute)
- scale: eyebrow Inter 12-14px w700 uppercase tracking 0.1-0.15em #6c6c6c; section title display 36-48px; hero headline display 48-54px white; wordmark Inter 18-20px w700 uppercase tracking 0.05em #333333; donut center label Inter 24-36px w700
- icons: Google Material Symbols/Icons only; 16px leading button icon; 16px magnifying-glass left input icon; 20px stat icons in #d7eb80; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary pill CTA: #d7eb80 bg, #333333 text, Inter 14-16px w600, 11-15px 16-24px padding, 9999px radius, no border, optional 16px leading icon; outlined ghost secondary: transparent bg, 1px #333333 border, #333333 text, Inter 14-16px w500, 11-15px 19-24px padding, 9999px radius
- card: 20px radius, #f8f8f6 / #f0f0eb surfaces, no borders/shadows (except `--shadow-xl` on hero stats card); photo card: full-bleed nature photo, bold Inter title, muted Inter body
- other: pill search input: 9999px radius, #ffffff bg, ~56-64px height, 16px magnifying-glass icon left, #6c6c6c placeholder; chips/tags: 9999px pill, light neutral bg or outlined

## SECTIONS
- header: wordmark top-left (Inter 18-20px w700 uppercase +0.05em #333333); top-right Switch CTA pill (#d7eb80, "Switch to [Brand] - it's free") + theme toggle
- hero: full-bleed nature photo backdrop; centered display headline 48-54px white; white pill search bar; dark translucent stats card (`rgba(0,0,0,0.2-0.4)`, 20px radius, `--shadow-xl`) with 2-3 stats, each with 20px #d7eb80 icon
- features: 3 cards (spec supports 4-column photo-card grid style with 24-32px gap, 20px radius, full-bleed nature photo, bold Inter title, muted Inter body; also 50/50 split text + 20px-radius image blocks)
- how_it_works: 3 steps following 80px section rhythm, centered eyebrow + 36-48px title
- testimonials: warm neutral testimonial cards
- pricing: 3 tiers with pill buttons and #d7eb80 primary accent
- faq: accordion list
- cta: final CTA band
- footer: secondary links grid, wordmark, copyright
- extra: optional financial donut chart (`#2d8c3a`, `#e44b4b`, `#f5c542`, `#3aa8e0`, `#f0a0a0`) with Inter 24-36px w700 center label

## DO / DONT
- do: keep #d7eb80 as sole chromatic punctuation across warm neutrals; restrict `--shadow-xl` solely to hero stats card; enable Inter `"cv11", "ss01"`; use #fefefe for secondary near-white surfaces
- dont: use gradients anywhere; use square corners below 10px on cards/images; use pure #000000 (use #333333); use Ecosia name or trademarks
