# THEME: Safepal-Style Cosmic Violet
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cosmic violet cosmos; deep indigo night canvas, electric violet mid-page section bands, mint-green as sole chromatic accent; flat elevation via color contrast and floating elements
- brand: invent fictional brand name, logo wordmark, product, English copy; never use "Safepal", its logo, trademarks, or product names

## TOKENS
- light: `--bg-card`: #ffffff (paper); `--bg-card-tint`: #f7f6ff (lavender mist); use #fefefe where near-white bg is needed (never pure #ffffff page bg); `--text-primary`: #1d1d1d (carbon); `--text-secondary`: #666666 (steel gray); `--primary`: #4a21ef (violet signal field); `--secondary`: #79efbd (mint); `--text-success`: #18d26e (terminal green, supporting accent only); `--text-error`: #ff4d4f; `--border-accent`: #79efbd; `--border-error`, `--border-success`; light bg pairs with dark text
- dark: default and mandatory theme; `--bg-primary`: #0d0b33 (deep indigo hero/dark base); `--bg-secondary`: #4a21ef (violet signal field); `--text-on-dark`: #ffffff; `--text-accent`: #79efbd (mint); `--border-default`: rgba(255,255,255,0.12); hero gradient `linear-gradient(124.15deg, rgb(13,11,51) 0%, rgb(75,62,211) 218.07%)`; signal gradient `linear-gradient(154.24deg, rgb(191,255,228) 11.19%, rgb(74,33,239) 62.38%)`; dark bg pairs with light/mint text
- shape: max-width 1200px (full-bleed section bgs, constrained content); spacing base 4px, `--spacing-gap`: 16px, element gap 12-16px, card padding 24px, section gap 80-113px; `--radius-sm` (nav): 12px, `--radius-md` (cards): 24px, `--radius-lg` (other): 48px, `--radius-pill` (buttons): 100px; `--shadow-sm`: none, `--shadow-md`: none (flat system)
- motion: `--transition-fast`: 150ms; `--transition-normal`: 250ms; `--ease-standard`: cubic-bezier(0.4,0,0.2,1); `--z-dropdown`: 100; `--z-modal`: 1000; `--z-toast`: 2000

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Inter or Poppins (Google Fonts substitute for AlibabaPuHuiTi-2); weights 400, 700, 800, 900; headlines 700+ only, body 400
- scale: caption 12px; body-sm 14px; body 16px (lh 1.57); subheading 18px; heading-sm 24px; heading 32px (lh 1.2); heading-lg 48px (lh 1.17); display 80px (lh 1.0)
- icons: Google Material Symbols only; sparkle/star marks as Material Symbols; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: pill primary 100px radius, mint (#79efbd) fill, deep indigo (#0d0b33) text, w700, 16px, 12px 24px padding; pill ghost 100px radius, transparent/white fill, 1-2px mint border, white/mint text
- card: wallet/product card 24px radius, #ffffff fill, no shadow, 24px padding; testimonial card 24px radius, #ffffff fill, 24-32px padding, no border/shadow, quote + 40px avatar + name (14px w700) + role (14px w400 #666666); feature card 24px radius, #f7f6ff or #ffffff fill, generous padding, icon top, heading + body
- other: badge tag: pill or 12px radius, #79efbd fill, dark text, 12px, 4-8px padding

## SECTIONS
- header: transparent nav over hero; 12px radius on nav elements
- hero: full-bleed deep indigo gradient; 80-113px vertical padding; centered display headline 80px w800 white; subtext 18px w400 mint; floating isometric-style illustration via CSS shapes and Material Symbols (no inline SVGs), radial-gradient decorative orbs, sparkle/star glyphs
- features: violet (#4a21ef) band; centered heading 48px w800 white; body 16px white 0.8 opacity; 3-column grid of white cards (24px radius, 24px padding)
- how_it_works: 3 steps with numbered mint badges, centered headings, generous spacing
- testimonials: 3-column grid of testimonial cards
- pricing: 3 tiers, pill buttons, mint (#79efbd) accent on recommended tier
- faq: accordion with keyboard support and `aria-expanded`
- cta: violet band, centered headline, pill primary button
- footer: white/dark surface, 48-64px padding, logo, multi-column secondary link grid, social icons (Material Symbols)

## DO / DONT
- do: default to dark mode (#0d0b33); keep mint (#79efbd) as sole chromatic accent with #18d26e supporting only; use flat elevation via color contrast and floating CSS/icon visuals
- dont: use any box-shadows anywhere; use pure #ffffff as light-mode page background (use #fefefe); use inline SVGs or local icons; use Safepal name or trademarks
