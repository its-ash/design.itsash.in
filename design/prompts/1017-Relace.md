# THEME: Relace
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial developer-tooling aesthetic; warm cream paper, 1px hairline-ruled 1-2 column flows, compressed display type, rationed amber signal, zero shadows
- brand: invent fictional brand name, product name, and real English copy; never use "Relace", its logo, trademarks, or product names; no lorem ipsum

## TOKENS
- light: `--color-page-cream:#fffef2` (universal page/card bg, never `#ffffff`; `#fefefe` only where near-white needed); `--color-ink-black:#191918` (primary text, dark surfaces, code windows); `--color-rule-black:#000000` (1px structural hairlines/borders); `--color-warm-stone:#75756f` (muted body, secondary borders, inactive links); `--color-linen-beige:#edece0` (secondary elevated surface, tags, hover washes); `--color-ash-gray:#bab9b0` (tertiary dividers, inactive UI); `--color-amber-signal:#fcaa2d` (rationed accent); mapped `--primary:var(--color-amber-signal)`, `--secondary:var(--color-linen-beige)`, `--bg-primary:var(--color-page-cream)`, `--bg-secondary:var(--color-linen-beige)`, `--text-primary:var(--color-ink-black)`, `--text-secondary:var(--color-warm-stone)`, plus warm-toned `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` toggle; invert pairing (`--bg-primary`/`--color-page-cream` -> `#191918`, `--text-primary`/`--color-ink-black` -> `#fffef2`, `--color-amber-signal:#fcaa2d` preserved)
- shape: `--radius-sm:2px`, `--radius-md:2px`, `--radius-lg:2px` (buttons, cards, inputs, code windows); `--radius-badge:800px`, `--radius-icon:800px` (badges/icon containers only); `--shadow-sm:none`, `--shadow-md:none`; spacing `--spacing-4`..`--spacing-96` (4,8,12,16,20,24,32,40,48,60,64,96 px); max-width 1200px centered, ~40px horizontal padding, 40-60px section gaps
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; active button `transform:scale(0.97)`; card hover `transform:translateY(-2px)` without shadow; FAQ toggle via CSS + minimal JS

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Instrument Sans` (400, 500) -> `--font-base`; `JetBrains Mono` (400) -> `--font-mono` for UI chrome, version labels, timestamps, metadata tags, code
- scale: `--text-mono-xs` 10px/1.2/0.4px; `--text-mono-sm` 12px/1.2/0.36px; `--text-caption` 14px/1.5/-0.42px; `--text-body-sm` 16px/1.5/-0.64px; `--text-body` 18px/1.5/-0.72px; `--text-subheading` 20px/1.06/-0.6px; `--text-heading` 36px/1.1/-1.8px; `--text-heading-lg` 40px/1.1/-1.6px; `--text-display` 64px/1.1/-3.2px (`-0.05em` display compression)
- icons: Google Material Symbols/Icons only (no raw inline SVGs or local icon files); ↗ arrow on CTAs, 20px `+` on FAQ rows, small square logo mark, 8px traffic-light dots in code window

## COMPONENT OVERRIDES
- btn: Amber CTA (`#fcaa2d` bg, `#191918` text, 2px radius, `10px 20px` padding, JetBrains Mono 12px tracking `0.04em` or Instrument Sans 500 14px, optional ↗ icon, no hover elevation); Ghost Outline (transparent/`#fffef2` bg, 1px `#000000` border, `#191918` text, 2px radius, `10px 20px` padding, same label typography, never standalone)
- card: `--bg-secondary` (`#edece0`) or `#fffef2`, 2px radius, subtle 1px hairline border, no shadows, hover `translateY(-2px)`
- other: left-align all headlines and body copy; separate sections with 1px `#000000` hairlines; constrain layout to 1-2 column editorial flows

## SECTIONS
- header: sticky full-width `#fffef2`, 60-80px height, ~40px horizontal padding, 1px `#000000` bottom border; left small square icon + Instrument Sans wordmark; left-of-center 16px Instrument Sans nav links; far right amber CTA + `APP` text link + theme toggle
- hero: two-column split (left 60% headline, right 40% body text + CTA pair); 64px Instrument Sans 400 `#191918` tracking `-3.2px` leading `1.10`, left-aligned, single `#fcaa2d` accent word in headline; no hero image
- features: 3 cards in 1-2 column editorial flow; `--bg-secondary` surface, 2px radius, hairline borders, hover `translateY(-2px)`
- how_it_works: 3-step editorial left-aligned stack; numbered steps with `#fcaa2d` left-border indicators or JetBrains Mono labels
- testimonials: left-aligned editorial rows separated by 1px `#000000` hairlines
- pricing: 3 left-aligned tiers with 1px hairline borders, no shadows, amber CTA on recommended tier
- faq: full-width rows, `20px 40px` padding, 1px `#000000` bottom border, 16-18px Instrument Sans question left-aligned, 20px `+` icon right-aligned, 16px answer body, no hover bg change; CSS + minimal JS expand/collapse only
- cta: left-aligned headline with single `#fcaa2d` accent word + CTA pair (amber + ghost)
- footer: secondary links, JetBrains Mono labels, 1px `#000000` hairline top border
- extra:
  - Brand Trust Strip: 12px JetBrains Mono label `"Trusted by the best leading brands"` + horizontal row of grayscale logos (~60% opacity), 40-60px gaps, no dividers
  - Code Window with Image Overlay: full-bleed warm landscape photograph band with flat `#191918` code window (2px radius, no shadow) center-left; three 8px traffic-light dots top-left; 12px JetBrains Mono code (`#fcaa2d` keywords, `#edece0` strings, `#75756f` comments)
  - Concentric Circles Diagram: three nested circles with thin `#000000` borders (innermost solid `#75756f`, outer two `#edece0`/transparent), small center logo glyph, 12px Instrument Sans labels outside each ring, 2px radius on hard edges
  - Horizontal Timeline Strip: full-width band with dense 1px vertical tick marks, short `#fcaa2d` tick markers at key positions, 10px JetBrains Mono corner version labels (e.g. `v3.001`, `v3.851`)

## DO / DONT
- do: use `#fffef2` cream ground (`#fefefe` only for near-white); use 1px `#000000` hairlines and 2px radii (`800px` only on badges/icon containers); left-align all text in 1-2 column editorial flows; ration `#fcaa2d` to filled CTAs, single headline accent words, and left-border indicators; use JetBrains Mono for UI chrome and metadata
- dont: never use `#ffffff`, drop shadows, cool grays/blues, or system sans-serif for headlines; never center text blocks or build card grids/masonry/multi-column matrices; never use `#fcaa2d` for body text, large fills, or decoration; never include "Relace" trademarks/names or raw inline SVGs
