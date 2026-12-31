# THEME: CleanShot X
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp, product-led macOS utility aesthetic; Paper White & Studio Black bands, Electric Capture Blue sweep accents, layered window depth
- brand: fictional brand name, product, and English copy; NEVER use "CleanShot X", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper-white:#ffffff` (page canvas); `#fefefe` where near-white surface needed; `--color-absolute-ink:#000000`; `--color-graphite:#161618`; `--color-soft-charcoal:#6a6a6b`; `--color-studio-black:#0f0f12`; `--color-electric-capture-blue:#0d44e8`; `--color-electric-blue-sweep:linear-gradient(90deg, #161618 0%, #161618 60%, #174ef2 100%)`; light backgrounds pair with dark text; Studio Black pairs with `--color-paper-white`
- dark: `.dark` and `@media (prefers-color-scheme: dark)` map dark surface/light text contrast tokens seamlessly
- shape: base 4px; `--spacing-4` (`4px`) through `--spacing-200` (`200px`); `--radius-sm:14px`; `--radius-md:20px`; `--radius-lg:40px`; `--radius-pill:9999px`; dark-surface input radius `16px`; shadows: `--shadow-sm`, `--shadow-sm-2`, `--shadow-sm-3`, `--shadow-lg`, `--shadow-card` (four-layer graphite shadow), `--shadow-button-blue` (blue inset shadow)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Google Sans Flex` weights `400,450,550,600` bound to `--font-base`, fallback `Inter`
- scale: `--text-micro-label:13px/1.23 w550`; `--text-caption:13px/1.23 w450`; `--text-metadata:14px/1.43 w550`; `--text-body-small:14px/1.43 w450`; `--text-nav:15px/1.6 w550`; `--text-body:18px/1.67 w450 +0.18px tracking` (Soft Charcoal, `30px` lh, never Absolute Ink); `--text-feature-heading:20px/1.4 w600`; `--text-section-heading:40px/1.2 w600 -0.8px tracking` (`48px` lh); `--text-display:60px/1.1 w600 -1.2px tracking` (`66px` lh, Absolute Ink, final key word only in Electric Blue Sweep gradient text)
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Electric Purchase (`#0d44e8` fill, white text, `14px` radius, `16px` horiz pad, `1px` white border, `--shadow-button-blue`); White Outline Demo (white fill, graphite text/border, `14px` radius, `20px` horiz pad, play icon `8px` gap); Transparent Outline Nav (`transparent`, `1px` graphite border, `14px` radius, `16px` left / `13px` right pad); Circular Icon Control (`40px` circle, `rgba(22,22,24,0.05)` fill, `9999px` small chips / `48px` larger)
- card: `20px` radius, `--shadow-card` (4-layer graphite shadow); Testimonial card (white, `20px` radius, `--shadow-card`, `16px` internal spacing, graphite `14px/550` metadata, Absolute Ink quotes)
- other: Studio Announcement Badge (`Studio Black` fill, white text `14px/550 +0.14px` tracking, `14px` radius, `8/8/8/13` pad); Light Utility Badge (white fill, graphite text, `14px` radius, `8/8/8/13` pad, graphite shadow); Dark Surface Input (`transparent`, white text, `1px rgba(255,255,255,0.24)` border, `16px` radius, `18px` horiz pad, on Studio Black)

## SECTIONS
- header: nav bar with Transparent Outline Nav button + theme toggle
- hero: centered white canvas; Studio Announcement Badge above 2-line headline (`60px/600 -1.2px` tracking, final word Electric Blue Sweep); Soft Charcoal description (`18px/450 30px lh`); side-by-side Electric Purchase + White Outline Demo buttons; guarantee line; pale blue atmospheric glow contained behind hero (not section bg); Trust logo strip (muted gray marks, `8px/15px` gaps, white bg)
- features: 3 cards (`20px` radius, `--shadow-card`) + product-led `20px` rounded media cards with layered macOS-window depth
- how_it_works: 3 steps
- testimonials: horizontal carousel of 3 white `20px`-radius cards (`--shadow-card`), `14px/550` author labels, graphite quote copy, small circular arrow controls
- pricing: 3 tiers
- faq: accordion
- cta: Final CTA
- footer: secondary links
- extra: Studio Black product band (left-to-right `Studio Black` to `Electric Blue Sweep` accent, Dark Surface Input, white text)

## DO / DONT
- do: use `#fefefe` for near-white surfaces; frame product imagery in `20px` rounded media cards with layered macOS-window depth; set supporting paragraphs in Soft Charcoal
- dont: never use Absolute Ink for supporting paragraphs; never include unframed screenshots or generic decorative illustrations; never use real "CleanShot X" name, logo, or trademarks
