# THEME: Capacities
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: calm knowledge-work editorial canvas; paper-white space, localized sunlit radial warmth, peripheral floating note objects, tangible connected-idea imagery
- brand: fictional productivity/knowledge-work brand, product, and English copy; NEVER use "Capacities", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper-white:#ffffff` (cards/surfaces; `#fefefe` for near-white canvas); `--color-ink:#1a1a1d`; `--color-charcoal:#454447`; `--color-graphite:#5c5959` (default body copy); `--color-ash:#a7a2a1` (metadata/supporting); `--color-porcelain:#f5f4f3`; `--color-stone:#ecebea`; `--color-butter-paper:#fffbeb`; `--color-sunlit-wash:radial-gradient(100% 70% at 50% 0%, oklch(0.9243 0.1151 95.76 / 0.5) 0%, rgba(0, 0, 0, 0) 100%)`; `--color-honey-line:#fde68a`; `--color-amber-ink:#945424`; `--color-cloud-blue:#eff6ff`; `--color-blue-note-edge:#d2e6fe`; `--color-lilac-note-edge:#f0e2ff`
- dark: `.dark` and `@media (prefers-color-scheme: dark)` map semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) preserving light/dark contrast pairing
- shape: base 4px (`4,8,12,16,20,24,28,32,40,48,56,64,80,96,128px`; compact clusters `6,8,12,16px`; major sections `73px` gap); `--radius-sm:6px`; `--radius-md:8px`; `--radius-lg:16px`; `--radius-xl:20px`; `--radius-pill:9999px`; floating/media cards `12px`/`16px`; `--shadow-subtle:rgba(0,0,0,0.04) 0px 1px 2px 0px`; `--shadow-sm:rgba(0,0,0,0.05) 0px 2px 4px 0px, rgba(0,0,0,0.03) 0px 1px 2px 0px`; `--shadow-md:rgba(0,0,0,0.08) 0px 4px 12px 0px, rgba(0,0,0,0.04) 0px 2px 4px 0px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-inter`), system sans (`--font-ui-sans-serif`), `JetBrains Mono` (mono metadata)
- scale: `--text-micro:400 10px/1.5 ui-sans-serif`; `--text-mono-metadata:400 12px/1.33 'JetBrains Mono',monospace`; `--text-nav:400 14px/1.43 ui-sans-serif` (header links `14px/500`); `--text-eyebrow:600 14px/1.43 ui-sans-serif ls 0.35px`; `--text-body:400 16px/1.5 ui-sans-serif` (Graphite); `--text-heading-small:600 18px/1.56 ui-sans-serif ls -0.45px`; `--text-heading:700 36px/1.25 ui-sans-serif ls -0.9px` (`-0.0250em`); `--text-display:700 48px/1.05 'Inter',sans-serif ls -1.44px`; `--text-hero-display:700 64px/1.05 'Inter',sans-serif ls -1.92px` (`-0.0300em`)
- icons: Google Material Symbols/Icons only; no inline SVGs or local files; faint outline file/note icons drift in whitespace of subsequent sections

## COMPONENT OVERRIDES
- btn: Compact Inverted Header (Ink fill, Paper White `14px/500`, `6px` radius, `6px 10px` pad, `1px` white border on pale surfaces); Filled Conversion (Ink fill, Paper White `16px/500`, `6px` radius, `8px 14px` pad, `6px` gap to arrow icon); Text Discovery (`transparent`, Charcoal `16px/500`, `1px` Charcoal border, `8px` radius, `8px 12px` pad); Pill Audience Filter (Paper White, Ash `14px`, `1px` Porcelain border, `9999px` radius, `8px 14px` pad; selected: Butter Paper fill, Honey Line border, Amber Ink text)
- card: Metric/Trust/Feature (`Paper White`, `1px` Stone `#ecebea` border, `16px` radius, `28px` pad, `--shadow-subtle`; Metric centered `8px` icon tile, Ink `36px/700` val, `14px/600` label, Ash `12px` subcopy); Testimonial (`Paper White`, `1px` Stone border, `16px` radius, `28px` pad, `--shadow-subtle`, Graphite `15px/400` `1.7 lh` quote, oversized Ash quotation glyph in corner); Floating Knowledge Object (hero peripheral slightly rotated mini-cards: `12px`/`16px` radius, `1px` Stone/Blue Note Edge/Lilac Note Edge border, `--shadow-subtle`, `14px/600` Ink title, tiny muted metadata, isolated pastel icon tile); Media Testimonial Frame (`12px` radius bright photo, `--shadow-md`, solid black circle play btn with white triangle, centered italic Graphite caption)
- other: Seasonal Announcement Strip (full-width `--color-sunlit-wash` below nav, `1px` Honey Line top/bottom borders, Amber Ink `14px/500`, `8px` v-pad, `8px` Material icon gap); Publication Logo Row (uppercase Ash `10px/400` label above centered monochrome gray marks, `24px+` separation)

## SECTIONS
- header: `64px` Paper White bar; `18px/700` Ink wordmark, `14px/500` Charcoal links, `8px` radius icon controls on 4px grid, `1px` Porcelain separator where needed, mobile hamburger slide-down + theme toggle; Seasonal Announcement Strip below
- hero: centered multi-line Inter Ink headline (`64px/1.05 -1.92px` tracking), Graphite paragraph, Filled + Text Discovery buttons, Pill Audience Filter row, localized `--color-sunlit-wash` radial glow behind opening statement, peripheral Floating Knowledge Objects around edges
- features: 3 cards in row (stack mobile) with icon tile, heading-small title, body copy, Stone border, `16px` radius, `28px` pad
- how_it_works: 3 steps (numbered indicator, heading, description)
- testimonials: 2-3 col Testimonial Cards + 1 Media Testimonial Frame
- pricing: 3 tiers; middle tier highlighted with `Butter Paper` bg + `Honey Line` border
- faq: keyboard-accessible accordion
- cta: centered headline, supporting copy, Filled Conversion Button, localized `--color-sunlit-wash` glow
- footer: `14px/400` Ash link lists (`8px` gaps) under `14px/600` uppercase `+0.35px` headings, optional Publication Logo Row, `1px` Porcelain rules

## DO / DONT
- do: lead with one centered thought + peripheral object fragments; keep body copy Graphite `16px/1.5` and Ash for metadata only; keep filled/discovery CTAs `6px`/`8px` radius; combine Sunlit Wash + Honey Line + Amber Ink
- dont: no saturated blue/violet/green/red page-wide conversion colors (pastel blue/lilac for object-card accents only); no pill radii on rectangular CTAs; no borderless or heavily elevated cards; no Ink body copy by default; no full-section Sunlit Wash; no loose positive tracking on large headings; no dense above-the-fold dashboard grids; no real "Capacities" name or trademarks
