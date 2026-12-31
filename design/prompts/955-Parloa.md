# THEME: Parloa
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat print-editorial aesthetic on warm cream canvas with ink-black fills, sharp 0-4px corners, Exposure30 light serif display, warm-lit portrait hero, and surgical highlighter-orange stroke accents
- brand: fictional brand, product, and English editorial copy; never use "Parloa", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink-black: #1f1c1b` (primary text, filled buttons, dark surfaces); `--color-paper-white: #ffffff` (cards, button text on dark); `--color-canvas-cream: #ebe9e1` (page bg); `--color-linen: #f5f4f0` (nav, section banding); `--color-stone: #a69b92` (muted text, input borders); `--color-hairline: #d9d6ce` (link underlines, card borders, dividers); `--color-espresso: #2d2724` (announcement bar, secondary dark surfaces); `--color-charcoal: #000000` (icon fills only); `--color-cobblestone: #c7c1b7` (secondary borders); `--color-highlighter-orange: #ff7714` (accent: outlines, links, icon strokes only, never fills); map to `--primary` (`#1f1c1b`), `--secondary` (`#a69b92`), `--bg-primary` (`#ebe9e1`), `--bg-secondary` (`#f5f4f0`), `--text-primary` (`#1f1c1b`), `--text-secondary` (`#a69b92`), `--text-success`, `--text-error`, `--border-default` (`#d9d6ce`), `--border-error`, `--border-success` with contrast pairing
- dark: invert canvas to warm dark surface, retain `#ff7714` accent, swap text to light cream while preserving contrast pairing
- shape: `--radius-sm: 2px`, `--radius-md: 2px`, `--radius-lg: 4px` (max 4px anywhere; 0px on feature/pricing cards); `--shadow-sm: none`, `--shadow-md: none` (zero shadows anywhere, depth via color contrast + 1px hairline borders only); 4px base spacing (`--spacing-4` to `--spacing-72`: 4, 8, 12, 16, 20, 24, 32, 40, 48, 60, 64, 72px); max-width 1200px centered (hero and announcement full-bleed), section gap 80px, card pad 24px, element gap 16px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Exposure30 substitute (Fraunces, Playfair Display, or DM Serif Display) as `--font-display`; Geist substitute (Inter, Manrope, or system-ui) as `--font-base`
- scale: `--text-caption` (10px/1.2/0.2px), `--text-body` (16px/1.5/0.16px, weight 400, 0.01em tracking), `--text-subheading` (18px/1.4/0.18px), `--text-heading-sm` (24px/1.3/0.24px), `--text-heading` (42px/1.1/-0.42px), `--text-heading-lg` (82px/1.05/-0.82px), `--text-display` (96px/1/-0.96px); display headings >=42px set at weight 350 (`-0.01em` tracking in hero)
- icons: Google Material Symbols/Icons only, exclusively thin outlined/stroked in ink-black/black (never filled, never multicolor); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: flat `#1f1c1b` ink-black filled buttons with `#ffffff` text (`<=4px` radius); nav outlined "Book a demo" (1px `#ffffff` border, `#ffffff` text, 2px radius, pad 8px 12px)
- card: `#ffffff` on `#ebe9e1` cream, 0px radius, 1px `#d9d6ce` hairline border, 24px pad, zero shadows; leftmost feature card carries a small `#ff7714` orange outlined/dot accent top-left
- other: flat elevation philosophy throughout (zero shadows anywhere; depth solely via cream/white/dark contrast + 1px hairline borders)

## SECTIONS
- header: full-bleed `#2d2724` announcement bar (Geist 14px 400 `#ff7714` headline, `#ffffff` body, `#ff7714` "Learn more ->" link right, 8px vertical pad, single line) + sticky `#1f1c1b` nav bar (fictional wordmark left, white 14px 400 center links with 2px gaps, right: search icon, language selector, outlined "Book a demo" button, 8px vertical / 11-12px horizontal item pad, theme toggle)
- hero: 100vh warm-lit golden-hour portrait photo (placeholder URL) with diagonal gradient overlay (`transparent` to `#ebe9e1`); bottom-left Exposure30 82-96px weight 350 `#1f1c1b`, `-0.01em` tracking, zero card chrome
- features: 3 `#ffffff` cards (0px radius, 24px pad, 1px `#d9d6ce` border); top outlined ink-black icon, Exposure30 24px heading, Geist 14px `#a69b92` body; leftmost card has small `#ff7714` dot/outlined accent top-left
- how_it_works: 3 steps, 2-col split: left Exposure30 42px heading + Geist 16px body + dark filled CTA; right white card with blue circular abstract graphic + description
- testimonials: `#ffffff` cards on `#ebe9e1` cream, serif quote, `#a69b92` stone attribution, zero shadows
- pricing: 3 `#ffffff` cards, 0px radius, 1px `#d9d6ce` hairline borders, dark filled CTA on recommended tier
- faq: accordion with keyboard support, `aria-expanded`, smooth transitions
- cta: dark surface band, white serif heading, `#ff7714` orange outlined link, dark filled button
- footer: dark bg, secondary links Geist 14px, `#ff7714` orange hover on links
- extra: Logo Trust Bar (after hero: 7-8 grayscale partner logos on `#ebe9e1` cream, 2-8px gaps, no card bgs); imagery strictly warm-lit golden-hour portrait photo in hero + blue circular abstract graphic inside product preview cards only (no other illustrations or abstract graphics)

## DO / DONT
- do: Exposure30 weight 350 for headings >=42px; `#1f1c1b` filled buttons with `#ffffff` text; `#ff7714` strictly for outlines/links/icon strokes; `#ffffff` cards on `#ebe9e1` with 1px `#d9d6ce` borders at 0px radius; Geist 16px 400 body (`0.01em` tracking, 1.50 lh); 4px base spacing; hero portrait photography
- dont: never use `#ff7714` as filled button or large bg; zero box-shadows/drop-shadows; no bold (600+) heading weights; no border-radius >4px; no pure `#000000` for body text or large surfaces; no colored bgs beneath cards; no vivid body text colors; no filled/multicolor icons; no "Parloa" assets
