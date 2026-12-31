# THEME: Apple iPhone Duo Inspired
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Crisp light-gallery white `#ffffff` canvas with `#f5f5f7` Highlights Stage, shadowless `28px` rounded frames, editorial asymmetry, and zero gradients
- brand: Invent fictional brand, product name, and English copy; forbid "Apple", Apple logo, trademarks, "iPhone", "Mac", or "SF Pro"

## TOKENS
- light: Primary canvas `#ffffff` (use `#fefefe` where near-white needed); `--color-gallery-white` / `--color-studio-mist` (`#f5f5f7` Highlights Stage); `--color-ink:#1d1d1f`; `--color-apple-blue:#0071e3`; `--color-pricing-blue:#0071e3`; `--color-launch-orange:#b64400`; outlines `#86868b`; hairline `#d6d6d6`; opened global nav `#fafafc` (`1px` `#e6e6e8` edge, `backdrop-filter: blur(20px)`); global nav labels `rgba(0,0,0,0.8)`; carousel track `rgba(210,210,215,0.64)` with `rgba(0,0,0,0.56)` glyphs
- dark: `@media (prefers-color-scheme: dark)` and/or `.dark` class; contrast pairing enforced both themes
- shape: section gap `90px`; card padding `28px`; element gap `20px`; radius: cards/images `28px`, navigation `20px`, links `10px`, pills `36px`, badges `0px`, inputs `980px`, buttons `9999px`; shadows: only `--shadow-subtle` / `--shadow-subtle-2` (`1px` outlines); no drop shadows on cards/capsules/editorial blocks
- motion: `--spacing-gap`, `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (primary substitute for `--font-sf-pro-display` / `--font-sf-pro-text`, fallback `Helvetica Neue, Arial`); `13px` Arial for Rounded Search Input
- scale: Hero product label `21px/600`; Hero display `80px/600` (`84px` lh, `-1.2px` tracking); Product local nav `19px/600`; Section Anchor Nav `17px/500` (`-0.374px`); Feature Media Card `24px/600` or `40px/600`; Editorial body `17px/400` (`21px` lh, `-0.374px`); Floating Pricing Callout `14px/600`; Outlined Explore Pill / Pricing Blue Pill `12px/400`; Launch Status Label `12px/600` (`16px` lh, `-0.12px`); Search input `13px` Arial
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Outlined Explore Pill (transparent, `#1d1d1f` text, `1px` `#86868b` outline, `9999px` radius, `12px/400`); Pricing Blue Pill (`#0071e3` fill, `#ffffff` `12px` text, `9999px` radius)
- card: Feature Media Card (`#ffffff`, `28px` radius, no border/shadow, `24px/600` or `40px/600` statement above, media may crop)
- other: Floating Pricing Callout (`#ffffff` `28px` capsule, `14px/600` `#1d1d1f` pricing + Pricing Blue pill inside, no shadow); Carousel Playback Control (`rgba(210,210,215,0.64)` track, `36px` radius, `rgba(0,0,0,0.56)` glyphs); Editorial Feature Block (small Ink kicker, large left display, `17px/400` `21px` lh `-0.374px` body, oversized opposite-side image); Rounded Search Input (`#ffffff` fill, `#1d1d1f` `13px` Arial, `24px` left / `45px` right padding, `1px` `#86868b` outline, `980px` radius); Launch Status Label (`#b64400` `12px/600` `16px` lh `-0.12px`, plain text, `0px` radius, no pill)

## SECTIONS
- header: Global store nav (`44px`, `#ffffff`, compact links, `rgba(0,0,0,0.8)` labels; opened `#fafafc`, `1px` `#e6e6e8` edge, `blur(20px)`) + dark-mode toggle; Product local nav (`#ffffff` bar, `19px/600` product name, pill controls, `20px` radius, `#d6d6d6` hairline); Section Anchor Navigation (horizontal `17px/500`, `-0.374px`, transparent, `28px` vertical padding, no underline)
- hero: Full-bleed `#ffffff` Hero Product Stage, centered `21px/600` product label, `80px/600` (`84px` lh, `-1.2px`) display, device render below (no card) + Floating Pricing Callout (`#ffffff` `28px` capsule with `#0071e3` pill)
- features: 3 Feature Media Cards in Highlights Stage (`#f5f5f7` section, Ink `#1d1d1f` heading, `#0071e3` link, `#ffffff` `28px` shadowless cards, Carousel Playback Control)
- how_it_works: 3 steps using Editorial Feature Block layout (Ink kicker, left display, `17px/400` body, oversized opposite-side image)
- testimonials: Shadowless `#ffffff` `28px` cards with Ink `#1d1d1f` text
- pricing: 3 tiers with Pricing Blue Pill, Outlined Explore Pill, plain-text Launch Status Label `#b64400`
- faq: Accessible accordion + optional Rounded Search Input (`980px` radius)
- cta: Centered Final CTA with Pricing Blue Pill
- footer: Secondary links + metadata

## DO / DONT
- do: Keep `#ffffff` canvas and `#f5f5f7` Highlights Stage flat; use `#fefefe` where near-white needed; `90px` section gaps, `28px` card padding, `20px` element gaps; plain-text `#b64400` launch label
- dont: No gradients; no shadows on cards/capsules/editorial blocks; no `#0071e3` as large hero background; no bold `700` hero headlines; no colored status pills for launch labels; no real Apple/iPhone/Mac/SF Pro names or trademarks; no lorem-ipsum-only where real copy is implied
