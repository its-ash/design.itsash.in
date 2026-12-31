# THEME: Shortverse
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: independent cinema and curated short-film catalog; crisp white gallery screen with sharp 0px film stills, monospace metadata, and lavender/ultraviolet accents
- brand: invent fictional film/streaming brand, product, and English copy; never use "Shortverse", its logo, trademarks, or product names

## TOKENS
- light: `--color-white-screen:#ffffff` (explicit white page bg, nav, hero utility buttons, light text on imagery), `--color-charcoal-ink:#262626` (headings, body, nav, film titles, dark icons), `--color-mist-tile:#f1f1f1` (commenter strips, quiet tiles, secondary surfaces), `--color-lilac-wash:#e4eaff` (pale icon tiles, highlighted utility surfaces), `--color-divider-ash:#eaeaea` (hairline borders, search outlines, footer base, separators), `--color-metadata-gray:#999999` (metadata, timestamps, muted helper copy), `--color-lavender-projector:#a77eff` (brand mark, section icons, violet CTA field), `--color-ultraviolet-type:#6c00f4` (submission/account labels, violet icon details)
- dark: define under `.dark` & `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairing
- shape: 4px base `--spacing-4` (4,8,12,16,20,24,32,40,60,64,140); section gap 27px, card padding 16px, element gap 16px; radius: cards 8px, icons/pills 9999px, badges 0px, inputs/buttons 5px, imageTiles 0px; elevation flat via 1px `#eaeaea` or `rgba(0,0,0,0.15)` borders; icon separation `0 2px 0 rgba(0,0,0,0.25)`; no diffuse card shadows
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Barlow Semi Condensed (300,500,600,700,800; CooperHewitt substitute) + IBM Plex Mono (300,400,700,800; JetBrainsMono substitute)
- scale: `--text-film-metadata` Mono 300 12px/1.4 +0.144px; `--text-nav-label` Mono 800 14px/1.0 +1.12px uppercase; `--text-body` Sans 300 16px/1.4 0; `--text-film-title` Sans 700 18px/1.3 0; `--text-footer-heading` Sans 700 32px/1.5 +0.608px; `--text-hero-display` Sans 800 54px/1.0 +0.594px; `--text-section-display` Sans 800 54px/0.88 0
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Lavender Submission Button (`#e4eaff` bg, `#6c00f4` Mono 800 14px uppercase +1.12px, 5px radius, `4px 24px` padding); White Watch-Film Button (`#ffffff` bg, `#262626` Mono 800 14px uppercase +1.12px, 1px `rgba(0,0,0,0.15)` border, 5px radius, `0 20.88px` padding, solid `#262626` play triangle before label)
- card: Film Thumbnail Card (sharp 0px-corner still, 8px image-to-text separation, `#262626` Sans 700 18px title, smaller creator line, `#999999` Mono 300 12px uppercase metadata; 12px card gaps); Pricing card (8px radius, 1px `#eaeaea` border, `#f1f1f1` surface, 9999px Pill Utility Marker 8px padding)
- other: Nav Search Field (`#ffffff` bg, 1px `#eaeaea` border, 5px radius, `0 14px` padding, `#999999` placeholder, compact `#262626` search icon); Hero Slide Dots (9999px `#ffffff`/`#999999` circular indicators, 4px rhythm); Commenter Activity Strip (`#f1f1f1` bg, 5px radius, 16px padding, `#262626` name, `#999999` metadata)

## SECTIONS
- header: Top Catalog Navigation on `#ffffff`, 1px `#eaeaea` bottom border; `#262626` Mono 800 14px uppercase +1.12px category/account labels, 16px gaps, search field, Lavender Submission Button
- hero: Hero Spotlight Frame; full-bleed cinematic still, black-to-transparent left overlay, `#ffffff` text over right-visible still: 24px/700 Sans spotlight line, 54px/800 Sans 1.0 leading +0.6px tracking title, 12px/300 Mono uppercase metadata, White Watch-Film Button, Hero Slide Dots
- features: 3 Film Thumbnail Cards with sharp 0px-corner stills and 12px card gaps
- how_it_works: 3 text-first columns beneath Editorial Section Header (54px/800 Sans `#262626` 0.88 leading, 8px-radius `#e4eaff` icon tile with `#6c00f4` outlined section icon, Mono uppercase see-all link nearby)
- testimonials: Comment Column (Sans 18px/700 `#262626` title + Sans 16px/300 `#262626` copy, 12px stacked text spacing, no outer card outline) + `#f1f1f1` Commenter Activity Strip
- pricing: 3 tiers (`#f1f1f1` bg, 8px radius, 1px `#eaeaea` border) with 9999px Pill Utility Markers; differentiated/destructive tier visually distinct
- faq: keyboard-accessible flex accordion
- cta: Violet Join Banner (distinct from footer); broad `#a77eff` field, `#ffffff` Sans 32px/700 48px leading +0.6px tracking
- footer: `#eaeaea` base surface, `#262626` secondary links, theme toggle

## DO / DONT
- do: use `#ffffff` explicitly for white-screen bg; keep film stills 0px corners; use flat 1px `#eaeaea` or `rgba(0,0,0,0.15)` border hierarchy
- dont: no rounded corners on film stills/image tiles; no diffuse card shadows; no card outlines around main comment copy
