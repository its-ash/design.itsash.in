# THEME: Peppermint
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bold alternating Midnight Sapphire and Warm Cream bands with giant compressed display type, zero drop shadows, flat hand-drawn illustrations, flowing pastel ribbon strokes, and 4-pointed sparkles.
- brand: Fictional brand, product, and English copy only; never use real brand name ("Peppermint"), logo, trademarks, or product names.

## TOKENS
- light: Alternating warm bands (`--color-warm-cream:#fcf6ea`, `--color-sand:#faedd2`, `--color-blush:#ffe9f4`) paired with `--color-midnight-sapphire:#0a1d4b` dark text; use `#fefefe` instead of `#ffffff` where near-white surface is needed.
- dark: Primary canvas `--color-midnight-sapphire:#0a1d4b` (`--primary`, `--bg-primary`); `--color-deep-indigo:#162d67` (`--bg-secondary`); `--color-bright-violet:#9c8bf9` (`--secondary`, rare accent only); `--color-slate-violet:#3a486b` (`--text-secondary`); `--color-graphite:#474b60` (`--border-default`); `--color-khaki:#b4ad98`; `--color-pure-white:#ffffff` (`--text-primary` on dark); `--color-coral-pink:#ffb8d9` (`--text-error`, `--border-error`); `--color-mint-wave:#68dacb` (`--text-success`, `--border-success`); `--color-ice-blue:#bcdff0`; `--color-pale-mint:#a1e8df`.
- shape: `--radius-sm:16px`; `--radius-md:24px`; `--radius-lg:48px` (interactive buttons; `100px` for full pills); `--shadow-sm:none`; `--shadow-md:none` (zero drop shadows; differentiate via color stepping); `--spacing-gap:16px` (`--spacing-10`..`--spacing-120` scale), max-width 1200px, section gap 40px, card padding 24px.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`.

## TYPOGRAPHY & ICONS
- fonts: `--font-excon:'Space Grotesk','Archivo',sans-serif` (display/headings >=24px only); `--font-generalsans:'Inter','DM Sans',sans-serif` (`--font-base`, all body & UI 14-18px).
- scale: `--text-caption:14px` (lh 1.43); `--text-body-sm:16px` (lh 1.5); `--text-body:18px` (lh 1.43); `--text-subheading:24px` (lh 1.22, `-1.32px` tracking); `--text-heading:48px` (lh 1.09, `-2.21px` tracking); `--text-heading-lg:90px` (lh 0.92, `-3.96px` tracking); `--text-display:128px` (lh 0.87, `-5.12px` tracking).
- icons: Google Material Symbols/Icons; zero raw inline SVGs or local icon files. Decorative motifs: 2-3px pure-stroke hand-drawn ribbons (Coral Pink, Mint Wave, Ice Blue, Pale Mint) and 8-12px 4-pointed sparkles (white or Mint Wave).

## COMPONENT OVERRIDES
- btn: Pill CTA (Light on Dark: `48px` radius, `#fcf6ea` fill, `#0a1d4b` text, Generalsans 16px/500, `16px 28px` padding, no shadow); Pill CTA (Dark on Light: `48px` radius, `#0a1d4b` fill, `#ffffff` text, 16px/500, `16px 28px` padding).
- card: `24px` radius, `24px` padding, zero shadows/borders, flat solid color stepping (`#fcf6ea`, `#162d67`, `#68dacb`, `#ffe9f4`); feature card hosts centered flat illustration (~60% card size) + optional 14px label.
- other: FAQ accordion items: closed (`16px` radius, `#fcf6ea` bg, `20px 28px` padding, 16px/500 `#0a1d4b`, `+` icon right, optional 1px hairline); open (shifts to `#faedd2` Sand bg, 16px/400 `#0a1d4b` lh 1.5, `-` icon).

## SECTIONS
- header: No visible nav bar or menu; top of hero has centered monogram + wordmark (Generalsans 500 `#ffffff`) and accessible dark/light toggle.
- hero: Full-bleed `#0a1d4b` band, centered Excon 90-128px/700 `#ffffff` headline, Generalsans 18px/400 subtext, Light-on-Dark Pill CTA, edge-bleeding flat hand-drawn character illustration + 2-4 ribbon strokes + sparse 4-pointed sparkles.
- features: Continuing `#0a1d4b` band, 90px Excon heading (optional Coral Pink/Mint Wave underline), 3-col grid (1-col mobile, 16-20px gap) of solid Warm Cream/Deep Indigo/Mint Wave/Blush cards with ~60% flat illustrations.
- how_it_works: `#fcf6ea`/`#faedd2` band, 90px `#0a1d4b` Excon heading, 3 color-stepped steps (24px+ Excon titles, 18px Generalsans descriptions).
- testimonials: `#0a1d4b` band, 90px `#ffffff` Excon heading, `24px` radius `#162d67` cards, `#ffffff` Generalsans 16-18px text, no shadows.
- pricing: `#fcf6ea` band, 90px `#0a1d4b` Excon heading, 3 solid `24px` cards (highlighted tier uses `#162d67` or `#9c8bf9` accent), Dark-on-Light Pill CTAs.
- faq: `#faedd2` band, 90px `#0a1d4b` Excon heading, single-column accordion shifting `#fcf6ea` -> `#faedd2` on open.
- cta: `#0a1d4b` band, centered 90px `#ffffff` Excon heading + subtext + Light-on-Dark Pill CTA.
- footer: `#0a1d4b` band, centered logo + secondary links (14-16px `#ffffff` or `#3a486b`), no nav bar.

## DO / DONT
- do: Excon for 48px+ display (`-2px` to `-5px` tracking); `#0a1d4b` primary dark canvas; `48px` buttons / `100px` full pills; alternate dark navy and warm cream bands; Generalsans 16-18px body/UI; color stepping instead of shadows/borders; flat hand-drawn illustrations + ribbon strokes.
- dont: Zero drop shadows; never use Excon below 24px; no photography or 3D renders; no mixing rounded and sharp corners; never use `#9c8bf9` Bright Violet as a large surface (rare accent only); no gradients; no visible navigation bar or menu; no real brand name/trademarks.
