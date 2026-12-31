# THEME: Abel Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: editorial fragrance lookbook; cream paper, near-black ink, whisper-light sans headlines (w300), monospaced uppercase functional microcopy; full-bleed plates alternating w/ white product surfaces (~70/30 image-to-text ratio)
- brand: invent fictional fragrance brand, product names, and English copy; forbid "Abel", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink-black:#030303`; `--color-paper-white:#fefefe` (use `#fefefe`, not `#ffffff`, where near-white needed); `--color-parchment-cream:#f6eada` (single warm tint/hairline accent, never bold fill); `--color-ash-gray:#cccccc`; `--color-stone-gray:#dad9d5` (alt footer bg); `--color-pencil-gray:#807e81`; map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: invert ink/paper under `.dark` & `@media (prefers-color-scheme: dark)` preserving `#f6eada` Parchment Cream accent tint; `localStorage` persistence
- shape: 4px base unit, spacious density; `--spacing-8:8px`; `--spacing-12:12px`; `--spacing-20:20px`; `--spacing-24:24px`; `--spacing-32:32px`; `--spacing-40:40px`; `--spacing-64:64px`; `--spacing-80:80px`; `--spacing-120:120px`; `--spacing-gap:12px`; `--radius-sm/md/lg:0px` (sharp everywhere); `--shadow-sm/md:none`; max-width `1440px` (full-bleed plates unconstrained, text cols `~360-480px`); section gap `72px`; card pad `40px`; element gap `12px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` / `--font-founders-grotesk:'Inter'` (substitute for Founders Grotesk; w300 whisper-light headlines & body, w500 product names & wordmark); `--font-mono` / `--font-founders-grotesk-mono:'JetBrains Mono'` (substitute for Founders Grotesk Mono; w400 uppercase functional copy)
- scale: `--text-caption:12px` (Mono uppercase, lh 1.15, tracking 0.36px / +0.03em); `--text-body:15px` (w300, lh 1.45, tracking 0.15px); `--text-body-lg:18px` (lh 1.35); `--text-subheading:20px` (w500 product title, lh 1.25, +0.02em); `--text-display:28px` (compressed Mono section heading, lh 0.92, tracking -0.56px / -0.02em); `--text-heading:32px` (w500 wordmark, lh 1.2, +0.01em)
- icons: Google Material Symbols/Icons only; max `16px` in navigation, max `20px` in utility contexts

## COMPONENT OVERRIDES
- btn: Solid CTA (`#030303` fill, `#ffffff` text, Mono `12-13px` w400 uppercase `+0.03em`, `10px 40px` pad, `0px` radius; hover inverts to `#ffffff` w/ `#030303` text & `1px` border); Ghost link (inline Mono `12-13px` uppercase `+0.03em`, `#030303`, `1px` underline, no bg/border/pad, `12px` gap)
- card: `0px` radius, flat; Product Detail Card on white canvas: centered Mono `12px` uppercase `'EAU DE PARFUM'` line, `20px` w500 `+0.02em` product name, transparent PNG product image (no bg/border/shadow), centered `15-16px` w300 scent notes, CTA `32px` below (single-column PDP stack)
- other: Text Input (transparent bg, `1px` bottom border `#030303` only, no side borders/radius/focus ring, `10-12px` vertical pad, w300 or Mono `12-14px`); Editorial Caption Block (left-aligned max `~360px`, Mono `13px` uppercase eyebrow, `11-12px` gap, `15-16px` w300 lh `1.45`, `#030303` on light / `#ffffff` on dark); Section Label (Mono `13-14px` w400 uppercase `+0.03em`, `20px` top margin)

## SECTIONS
- header: flush white Announcement Bar (`38-40px` vertical pad, centered Mono `12px` uppercase `+0.03em`, right `x` close, no border); Site Header (transparent over imagery / white on solid, no sticky, `20px` vertical pad): left `MENU` drawer trigger (icon + Mono `12px` uppercase, `12px` gap -> full-screen white overlay w/ large Mono link stack), centered `32px` w500 wordmark (`+0.01em`), right search icon + `CART` (`20px` gap) + theme toggle
- hero: full-bleed plate (`0px` radius, no border); bottom-left caption (`40px` left pad): Mono `13-14px` uppercase title, `15-16px` w300 body, `12px` underlined Mono ghost link; `#ffffff` on dark imagery, `#030303` on light imagery
- features: 3-col cards alternating lookbook plates w/ white surfaces (`40px` card pad, `72px` section gap)
- how_it_works: 3 steps w/ `28px` compressed Mono headings or `13-14px` uppercase Mono labels + `15px` w300 copy
- testimonials: editorial quote blocks (`15px` w300 + Mono `12px` uppercase attribution)
- pricing: 3-tier clean white cards (`0px` radius, single-column stack, `#030303` solid or ghost Mono CTAs)
- faq: Mono `13px` uppercase questions + `15px` w300 answers
- cta: editorial caption block + `#030303` solid CTA (`10px 40px` pad)
- footer: white or `#dad9d5` Stone Gray bg, `38px` top/bottom pad, `40px` col-gap, whitespace grouping (no heavy dividers); Mono `12px` uppercase headers & links

## DO / DONT
- do: set headlines in Inter w300; use uppercase Mono `12-14px` (`+0.03em`) for all buttons/links/nav/labels; `#030303` on `#fefefe` w/ `#f6eada` only as subtle tint/hairline; `72px` section gaps; `0px` sharp corners; alternate full-bleed plates (`placehold.co`) w/ white product surfaces; `28px` (`lh 0.92`, `-0.02em`) mono section headings
- dont: no shadows/elevation; no saturated chromatic colors; no w700/800 headlines; no sentence-case Mono text; no nav icons `>16px` or utility icons `>20px`; no colored button fills; no borders/backgrounds on product images
