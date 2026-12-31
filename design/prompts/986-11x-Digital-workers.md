# THEME: Cinematic Editorial Desert (11x Digital Workers Style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cinematic editorial desert; full-bleed warm-toned terrain photography paired with monumental serif headlines like a luxury magazine spread; alternating white spreads and deep teal narrative bands
- brand: fictional digital-workers brand, product, and English copy; NEVER use "11x", "11x.ai", "Alice the SDR", "Ask Julian", or any real trademark

## TOKENS
- light: `--color-obsidian: #000000`; `--color-paper-white: #fefefe` (default page canvas, avoid pure white); `--color-deep-teal: #0b252a` (dark narrative band); `--color-bone: #f6f5f5` (cream card surface); `--color-sandstone: #f5ece5`; `--color-ash-blush: #ede2d7`; `--color-stone: #d7cecc` (footer); `--color-iron: #e1dad9` (1px hairline); `--color-pewter: #afaeae`; `--color-charcoal: #222222`; pastel card tints `--color-dusty-sky: #c5d5e8`, `--color-mist-mint: #d4e6eb`, `--color-wisteria: #efe5f9`, `--color-desert-clay: #e7d3bf`; `--color-slate-teal: #406e7a` (dark-band feature pills); `--color-saddle-brown: #4c312b`; warm fade `#f8f9f7 -> #d7cecd` minimally; semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--primary`, `--secondary` paired for contrast
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; invert canvas/surface/text tokens seamlessly while keeping dark-bg/light-text contrast pairing
- shape: `--radius-sm: 8px` (badges/tags/min interactive corner); `--radius-md: 16px` (pastel cards); `--radius-lg: 32px` (portrait worker cards); pill `999px` (buttons); `--shadow-sm`, `--shadow-md` minimal (chat widget only; zero drop shadows on cards/buttons); `--spacing-gap`; max-width `1200px` centered (`hero` + dark bands full-bleed); section gaps `48-80px`; card padding `16-24px`; element gaps `8-16px`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-2px)`; btn active `scale(0.97)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Google Fonts `Bodoni Moda` (400, 500, 700) or `Playfair Display`; zero sans-serif anywhere
- scale: `--text-caption: 14px`, `--text-body-sm: 16px`, `--text-subheading: 19px`, `--text-heading-sm: 28px`, `--text-heading: 46px`, `--text-heading-lg: 64px`, `--text-display: 74px`, `--text-display-xl: 152px`; tracking `-0.045em` (`74px+`), `-0.04em` (`46-64px`), `-0.02em` (`14-32px`); leading `0.85` (`display-xl`), `1.0` (`display`), `1.1` (headings), `1.2` (`subheading`/`heading-sm`), `1.4` (body)
- icons: Google Material Symbols (`<link>`); arrow icon in announcement bar; animated spinner/icon on loading; zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `999px` radius, `12px 24px` padding, weight 500, `16px`, tracking `-0.32px`; primary light: `#000000` fill, white text, `1px` white hairline; primary dark: white fill, `#000000` text
- card: pastel section card (1 of 4 pastel tints, `16px` radius, `24px` padding, no shadow/border, `#000000` text, heading `32-46px` weight 700, body `18px` weight 400); portrait worker card (`32px` radius, `1px` `#e1dad9` border, full-bleed warm portrait photo, top-left status badge)
- other: status badge (pill, `8px` radius, `<32px` height, white or semi-transparent black bg, `14px` weight 500); feature tag pill (`#406e7a` bg, white text, `8px` radius, `4px 12px` padding, `14px` weight 500, dark sections only); dark narrative band (full-bleed `#0b252a`, centered white text, `46-74px` display, `18px` body, white pill CTA, row of slate-teal feature pills, followed by `#f6f5f5` bone card surface); chat widget (fixed bottom-right pill, `~48px` height, dark teal bg, circular avatar, white "Ask [Name]" `14px` weight 500, minimal shadow)

## SECTIONS
- header: announcement bar (`#000000` bg, white `14px` weight 500 centered text, full-width, `~40px` height, arrow Material Icon link) above white nav bar (`8px` vertical padding, `1px` `#e1dad9` bottom hairline, no shadow; left logo `24px` weight 700, center links `16px` weight 500 black, right black pill CTA)
- hero: full-bleed warm-toned desert terrain photography (`https://picsum.photos`, no overlays/duotone); white overlay text; display `74-152px` weight 700 (`-0.045em` tracking); subheadline `18-19px` weight 400 (`1.4` leading); white pill CTA
- features: 3 pastel cards in 2-column grid, alternating tints separated by white space (never stack 2 pastel cards adjacent without white space)
- how_it_works: 3 steps
- testimonials: editorial proof/quote section
- pricing: 3 tiers
- faq: Q&A section
- cta: final editorial CTA band
- footer: `#d7cecc` stone or white bg, multi-column link grid (`14-16px`, black text), logo + legal line bottom
- extra: deep-teal dark narrative band (`#0b252a` + slate-teal pills -> `#f6f5f5` card); fixed bottom-right "Ask [Name]" chat widget pill

## DO / DONT
- do: oversized serif `74px+` weight 700 headlines; `999px` pill buttons `12px 24px` padding; 4 pastel tints as sole light-section color punctuation; alternate white spreads and `#0b252a` bands; full-bleed warm landscape/portrait photos; `-0.045em` display / `-0.02em` body tracking; `#406e7a` pills exclusively on dark sections; left-align body paragraphs `>2` lines
- dont: no sans-serif anywhere; no blue/red/green/yellow functional UI colors; no drop shadows on cards/buttons (chat widget only); no corners `<8px` on interactive elements; never center-align body `>2` lines; no UI gradients except minimal `#f8f9f7 -> #d7cecd`; never stack >1 pastel tint adjacent without white space; no overlays/duotone on imagery
