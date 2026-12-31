# THEME: Atelier Deux-Cé
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm earth-tone editorial gallery; flat 0px-radius tonal bands, Helvetica + serif contrast, positive tracking, full-bleed photography
- brand: Fictional brand, product, and English copy; never use "Atelier Deux-Cé", its logo, trademarks, or product names; no lorem-ipsum-only copy

## TOKENS
- light: `--color-ink-black: #000000` (`--primary`, `--text-primary`, `--text-error`, `--border-default`, `--border-error`); `--color-canvas-white: #ffffff` (`--bg-primary`; `#fefefe` for near-white); `--color-warm-linen: #eee5da` (`--bg-secondary`); `--color-pale-sage: #d8ddc6` (`--secondary`); `--color-driftwood: #d8d0c5`; `--color-olive-stone: #afb371`; `--color-weathered-taupe: #9c978a` (`--text-secondary`); `--color-soft-pebble: #aaaaa4`; `--color-garden-green: #259558` (`--text-success`, `--border-success`; footer only); light bands pair with Ink Black text, Garden Green footer pairs with Canvas White text
- dark: `@media (prefers-color-scheme: dark)` & `.dark`: invert warm neutral palette to dark equivalents while preserving flat editorial aesthetic, contrast pairing, and Garden Green `#259558` footer accent
- shape: `--radius-sm: 0px; --radius-md: 0px; --radius-lg: 0px` (`0px` everywhere); `--shadow-sm: none; --shadow-md: none`; `--spacing-gap: 24px; --spacing-8: 8px; --spacing-12: 12px; --spacing-18: 18px; --spacing-24: 24px; --spacing-40: 40px; --spacing-48: 48px`; `--z-dropdown: 10; --z-modal: 20; --z-toast: 30`
- motion: `--transition-fast: 150ms ease; --transition-normal: 250ms ease; --ease-standard: ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-helvetica: "Helvetica Neue", Helvetica, Arial, sans-serif` (UI/metadata); `--font-minion-3: "Cormorant Garamond", "EB Garamond", "Minion Pro", serif` (Google Fonts minion-3 substitute, editorial body); positive tracking `0.02em` (`0.34px`) body, `0.04em` (`0.64px`/`0.8px`/`0.96px`) nav/labels/caps
- scale: `--text-caption: 16px; --text-subheading: 20px; --text-heading: 24px`; strict 4-size scale `16 / 17 / 20 / 24px` only (`17px` body, lh `1.2`, tracking `0.34px`)
- icons: Google Material Symbols/Icons; single minimal `1px` black-stroke hamburger icon only, no additional icons

## COMPONENT OVERRIDES
- btn: no filled, ghost, or pill buttons; `.btn` is an inline text link with `1px` black underline on hover only
- card: `0px` radius, no border, no shadow, no padding around images (the image is the card)
- other: no borders thicker than `1px` hairlines in neutral scale; no gradients

## SECTIONS
- header: transparent overlay (no bg fill); wordmark top-left (Helvetica 600 `20px` `#000000` tracking `0.8px`); `1px` black-stroke hamburger icon top-right
- hero: split-screen full-bleed, two edge-to-edge photos meeting at hard vertical center seam (no gap/border, `0px` radius) over `#ffffff` canvas; floating caption on one half: small white mark (`~32px`), title (Helvetica 600 `16px` `#ffffff` tracking `0.64px`), supporting lines (400 `16px` `#ffffff`)
- features: 2- or 3-col grid on Pale Sage `#d8ddc6` or Warm Linen `#eee5da`, `48px` col gap; full-bleed `0px` image, title below (Helvetica 600 `16px` `#000000` tracking `0.64px`), description below (Helvetica 400 `16px` `#000000` tracking `0.64px`); no card bg/border/shadow
- how_it_works: narrow col (`480-600px`) on warm neutral band; `HOW IT WORKS` label (Helvetica 600 `16px` uppercase tracking `0.64px`), `24px` gap; 3 numbered steps (text numerals only, no icons) with title (Helvetica 600 `16px`), body (minion-3/Helvetica `17px` lh `1.2` tracking `0.34px`), `24px` step gap
- testimonials: full-bleed Driftwood `#d8d0c5` or Olive Stone `#afb371` band, narrow col; quote (`17px` lh `1.2` tracking `0.34px`), attribution (Helvetica 600 `16px` tracking `0.64px`); text only, no quote marks/avatars/cards
- pricing: 3-col grid on Canvas White or Warm Linen, `48px` col gap; no card bg/shadow, hairline borders max; tier name (Helvetica 600 `16px`), price (Helvetica 600 `24px`), features (Helvetica 400 `16px` tracking `0.64px`), uppercase text-link CTA (`GET STARTED`/`CHOOSE PLAN`, Helvetica 600 `16px`, `1px` black underline on hover)
- faq: narrow col (`480-600px`) on warm neutral band; `FAQ` uppercase label (`16px` 600 tracking `0.64px`), questions (`16px` 600), answers (`17px` lh `1.2` tracking `0.34px`), `24px` gap; plain text, no accordion chrome or icons
- cta: full-bleed Pale Sage or Olive Stone, narrow col; headline (Helvetica 600 `20px` or `24px`, tracking `0.8px` or `0.96px`), supporting line (`17px`), uppercase text-link CTA (`16px` 600, `1px` black underline on hover)
- footer: full-width `#259558` Garden Green band, `0px` radius, no border, `40-48px` vertical padding; Canvas White `#ffffff` Helvetica 400 `16px` tracking `0.64px` links (About, Contact, Privacy, Terms) and credits

## DO / DONT
- do: alternate warm neutral section bands; contrast Helvetica UI with minion-3 serif body; use `0.02em` body / `0.04em` nav/caps tracking; keep `0px` radius and `16/17/20/24px` scale; restrict `#259558` to footer
- dont: use shadows, gradients, glows, saturated colors outside footer green, rounded corners, filled/ghost/pill buttons, extra icons beyond hamburger, negative letter-spacing, or borders `>1px` / outside neutral scale
