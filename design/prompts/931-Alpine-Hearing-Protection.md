# THEME: Alpine Hearing Protection
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Sunlit Scandinavian editorial; light-mode-first; sharp corners; flat elevation via background shifts; English copy only
- brand: fictional brand name, products, and copy; never use "Alpine Hearing Protection", its logo, trademarks, or product names

## TOKENS
- light: `--color-cocoa-ink:#200e0e` (primary text/filled action/borders); `--color-signal-red:#ed212d` (brand bar, guarantee bar, product status badges only); `--color-canvas-white:#ffffff`; `--color-blush-cream:#f8f0ec` (alternating bg, highlighted tier, final CTA); `--color-rose-stone:#f3e7e2`; `--color-apricot-wash:#fde3d6`; `--color-warm-gray:#d2cfcf` (FAQ dividers); `--color-deep-espresso:#202020`; use `#fefefe` near-white over pure white default
- dark: mandatory `.dark` and `@media (prefers-color-scheme: dark)` tokens; light text paired on dark surfaces
- shape: `--radius-sm:2.23px` (buttons, cards, badges, inputs, images; sharp corners non-negotiable); zero box-shadows globally; max-width 1280px; section gap 64px; card padding 15px; element gap 8px; spacing scale 4,5,6,7,8,10,11,12,14,15,16,20,24,25,30,64px
- motion: `transition: var(--transition-normal)` respecting `prefers-reduced-motion`; no hover lift on cards

## TYPOGRAPHY & ICONS
- fonts: Google Fonts DM Sans or Sohne (Antarctica substitute) bound to `--font-base`; weights 400, 500, 545, 600
- scale: sizes 10, 12, 13, 14, 16, 18, 24, 27, 42px; lh 1.10-1.60; ls -0.01em to -0.02em at 18px+ (normal below); display -0.02em (-0.84px at 42px)
- icons: Google Material Symbols/Icons only (right-arrow, hamburger, shopping bag, chevron, 5-star); no inline SVGs

## COMPONENT OVERRIDES
- btn: primary filled Cocoa Ink `#200e0e`, white text 500 14px, padding 12px 20px, radius 2.23px, right-arrow icon; ghost pill 1px Cocoa Ink border, transparent fill, radius 2.23px; never Signal Red
- card: product card has 2.23px Cocoa Ink border, 2.23px radius, no shadow, padding 15px, bg-shift hover only (no translateY); advice card has no border/bg, image is container
- other: "Top Seller" badge (white bg, 2.23px radius, 500 12px Cocoa Ink, padding 5px 10px); 4-5 color swatches (~16px squares, 2.23px radius); circular outlined arrow buttons (32px, 1px Cocoa Ink border, 2.23px radius, transparent); BEM naming throughout

## SECTIONS
- extra: Guarantee Announcement Bar (top narrow Cocoa Ink band, white centered uppercase 10-12px 500, single line, no close button); Category Navigation Bar (between Hero and Features: centered row of 7 text-only links 500 16px Cocoa Ink, 64px vertical padding, 40px horizontal gap, no underlines/bgs/active state; below it ghost "Help Me Choose" pill: 1px Cocoa Ink border, 2.23px radius, 500 14px + right-arrow, padding 10px 20px)
- header: Red Brand Bar: full-width Signal Red `#ed212d` ~48px tall, 10px top/bottom padding; white hamburger left, centered white wordmark 600, language selector + shopping bag right
- hero: full-bleed 100vw lifestyle photo; bottom-left white headline 500 42px ls -0.84px, subhead 400 16px at 90% opacity, filled Cocoa Ink CTA; carousel dot indicator bottom-right
- features: 3 product cards; square image on solid colored bg; below image: title 600 16px, feature line 400 13px, tagline 13px, 5-star rating + count 13px, price 600 16px, color swatch row; "Top Seller" badge on one card
- how_it_works: 3 steps in editorial advice-card style (full-bleed/near-full-bleed image container, title 600 18px, body 400 14px lh 1.5); alternate white and Blush Cream `#f8f0ec` section bgs
- testimonials: advice-card style with portrait photo, quote 400 14px, attribution 600 13px; horizontal scroll with 32px circular outlined arrow buttons
- pricing: 3 tier cards (2.23px Cocoa Ink border, 2.23px radius, padding 15px, no shadow); tier name 600 16px, price 600 24px, features 400 13px, CTA (filled Cocoa Ink primary, ghost others); highlight one tier with Blush Cream `#f8f0ec` bg
- faq: accordion items; question 500 16px Cocoa Ink, answer 400 14px, 1px Warm Gray `#d2cfcf` bottom border; Material Symbols chevron
- cta: centered stack on Blush Cream `#f8f0ec` bg; headline 600 27px, subhead 400 16px, filled Cocoa Ink CTA
- footer: white bg, multi-column secondary links, Cocoa Ink 400 13px, Signal Red `#ed212d` only for brand mark, no shadows

## DO / DONT
- do: enforce 2.23px radius everywhere; use Cocoa Ink `#200e0e` as sole filled action color; alternate white and Blush Cream section backgrounds; use bg shifts for elevation
- dont: never use `#ed212d` on buttons, links, or hover states; never add box-shadows or hover lift to cards; never reuse real Alpine trademarks/product names
