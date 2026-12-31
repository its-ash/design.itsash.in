# THEME: Altius
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: thermal volcanic editorial; Obsidian Ember & Dark Cocoa dark sections alternating with Vapor Peach light breaks, Flare Orange single accent, inset ember glow on primary buttons, hairline Signal Red/Warm Ash borders, zero card drop shadows
- brand: invent fictional brand, product, and English copy; never use "Altius", its logo, trademarks, or product names

## TOKENS
- light: `--color-vapor-peach:#feeae6` (light section bg; use `#fefefe` where near-white needed, never `#ffffff` page bg); `--color-linen:#f7f6ff` (problem card bg); `--color-obsidian-ember:#190501` (text on light); `--color-warm-ash:#baadab` (muted borders/text on light); `--color-mist:#cccccc` (input borders on light); `--color-signal-red:#951c04` (light-mode eyebrow tag)
- dark: `--color-obsidian-ember:#190501` (dark canvas); `--color-dark-cocoa:#340a01` (elevated surface); `--color-molten-core:#631303` (inset glow source); `--color-signal-red:#951c04` (outlined action/card/input border); `--color-flare-orange:#fa5838` (single chromatic accent); `--color-warm-blush:#fcac9c` (soft wash); `--color-linen:#f7f6ff` (text on dark); `--color-pure-black:#000000` (decorative fills)
- shape: base `4px`; scale 4,8,12,16,20,24,32,40,48,64,80,108,128 px; max-width 1200px, section gap 80px, card pad 32px, element gap 10px; radius `4px` (tags/inputs/buttons), `8px` (cards); `--shadow-lg:rgb(99,19,3) 0px 0px 20px 0px inset` (filled buttons only; no drop shadows on cards)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-matter` (`Inter`, 400/500/700, tight tracking); `--font-fabrikatmono` (`JetBrains Mono`, 400/500); `--font-base` bound to `Inter`
- scale: caption 14px, body 16px, subheading 20px, heading-sm 24px (`-0.8px` ls), heading 48px (`-1.92px` ls), display 60px (Matter 700, `-2.58px` ls); Fabrikatmono tags 14px uppercase `-0.05em` ls
- icons: Google Material Symbols only (no inline SVGs or local icons); social icons 32x32 outlined `4px` radius with 1px `#fa5838` border

## COMPONENT OVERRIDES
- btn: Filled Primary (`#340a01` -> `#631303` bg, `#f7f6ff` text 16px/500, `8px 20px` pad, `4px` radius, inset `--shadow-lg`, no border); Outlined Ghost (transparent bg, 1px `#f7f6ff` or `#951c04` border, matching text, `8px 20px` pad, `4px` radius, no shadow)
- card: Solutions Feature Card (`#340a01` bg, `8px` radius, `32px` pad, 1px `#951c04` border, top-left `"01/02/03"` Fabrikatmono 14px `#fa5838`, top-right small `#fa5838` line-art icon, center 24px `#f7f6ff` heading `-0.8px`, body 16px `#f7f6ff` 80% opacity, no drop shadow); Problem Statement Card (`#f7f6ff` bg on `#feeae6` section, `40px` pad, `8px` radius, 1px `#baadab` border, coral wireframe left + 16px `#190501` body right)
- other: Input (transparent or `#feeae6` bg, 1px `#cccccc` light / `#951c04` dark border, `10px 12px` pad, `4px` radius, 16px/400, placeholder 60% opacity); Eyebrow Tag (Fabrikatmono 14px uppercase `-0.05em`, `#fa5838` dark / `#951c04` light, optional 12x12 outlined square icon); Section Header (tag + 16px gap + 48px heading `-1.92px` ls)

## SECTIONS
- header: full-width ~64px `#190501` bg, no border-bottom; left `#fa5838` logo; right `#f7f6ff` 16px/500 nav links + 2 icon-only social buttons + theme toggle
- hero: full-viewport `#190501` bg; centered stack: 60px `#f7f6ff` headline (`-2.58px` ls) -> 16px subtext (70% opacity) -> dual CTAs (filled primary + outlined ghost); below: 11-13 (12) vertical `#fa5838` bars (`40-80px` wide, `240px` tall) with center-to-edge opacity fade
- features: 3 Solutions Feature Cards in grid
- how_it_works: 3 steps using Section Header + numbered cards
- testimonials: cards on `#feeae6` Vapor Peach section
- pricing: 3 tier cards; middle tier highlighted with 1px `#951c04` Signal Red border
- faq: accordion (inputs optional)
- cta: centered on `#190501` with dual buttons
- footer: `#190501` bg, 64px+ v-pad, minimal text, two 32x32 outlined X & LinkedIn buttons (1px `#fa5838` border, `4px` radius, `#fa5838` icons)
- extra: Investor Logo Grid (4-col responsive 2-3 on `#190501`, centered eyebrow `"TRUSTED BY LEADING INVESTORS AND BUILDERS"` in `#fa5838` Fabrikatmono 14px uppercase, `#f7f6ff` logos at 70% opacity); Thermal Section Rhythm (alternate `#190501` and `#feeae6`, never >2-3 dark sections without a `#feeae6` break)

## DO / DONT
- do: `#190501` default dark canvas; 60px Matter 700 `-2.58px` display; `#fa5838` sparingly as punctuation; inset ember glow on filled buttons; alternate dark/Vapor Peach sections; 4px button / 8px card radius; Fabrikatmono 14px uppercase `#fa5838` tags
- dont: drop shadows on cards; blue/cool tones; Flare Orange filled buttons; display <48px or >60px; >2-3 dark sections without peach break; generic sans fallbacks as primary; colored body text (Linen on dark / Obsidian Ember on light); edit-mode new DOM nodes or unsolicited JS validation/modal/helper code
