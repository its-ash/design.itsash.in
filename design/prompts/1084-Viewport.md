# THEME: Viewport
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp clinical product-first showcase; white canvas alternating with mint-whisper product stages and cyan-to-indigo voltage CTAs
- brand: fictional SaaS product, English copy; NEVER use "Viewport", its logo, trademarks, or product names; no lifestyle photos, people, or hero illustrations (product UI screenshots are the hero)

## TOKENS
- light: default canvas `--color-paper-white:#ffffff` (`#fefefe` acceptable near-white); `--color-indigo-voltage:linear-gradient(0deg, rgb(0,202,242) 0%, rgb(77,77,255) 100%)` (primary CTA only); `--color-mint-whisper:radial-gradient(102% 82% at 50% 107.7%, rgba(0,202,242,0.3) 0%, rgb(241,243,245) 100%)` (carousel surface); `--color-mint-surface:#c5fbee` (full-bleed feature panels only); `--color-cyan-pulse:#00caf2`; `--color-cyan-mist:#66dff7`; `--color-ink-black:#000000`; `--color-fog-veil:#f8f9fa`; `--color-ash-border:#c8c9cf`; `--color-graphite-depth:#333333`; `--color-steel-caption:#7f8087`; `--color-haze-card:#e3e6ec`; `--color-indigo-accent:#4d4dff`; `--color-danger:#ff4d4d`
- dark: functional `.dark`/`@media (prefers-color-scheme: dark)` exception override re-theming canvas/text while keeping white canvas as default spec aesthetic
- shape: base 4px comfortable; scale 8,12,16,20,24,32,40,60,72,80,100,120px; max-width 1200px; section gap 64px; card pad 24px; element gap 12px; radius: tags 100px, inputs 8px, buttons 12px, cards 16px, featureFrames 20px; hairline borders 1px `#000000` or `#c8c9cf` only; shadows: `md`=`rgba(0,202,242,0.6) 0px 4px 12px 0px` (cyan link glow), `md-2`=`rgba(0,0,0,0.25) 0px 8px 16px 0px` (CTA), `lg`=`rgba(0,0,0,0.1) 0px 15px 20px -5px` (product frames)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: display Manrope 700 (subst HK Sentiments Bold); body/UI Inter (subst Silka Regular/Medium/SemiBold) + Inter Italic; negative tracking at all display sizes and SemiBold 14-16px (-0.036em)
- scale: caption 12px/1.2/0; body-sm 14px/1.2/-0.144px; body 16px/1.3/-0.176px; subheading 18px/1.2/-0.198px; heading-sm 24px/1.2/-0.144px; heading 28px/1.2/-0.476px; display 32px/1.1/-0.576px; heading block 16px vertical rhythm
- icons: minimal outlined Google Material Symbols in `#4d4dff` or `#000000` matching surrounding text

## COMPONENT OVERRIDES
- btn: Primary CTA: vertical gradient `#00caf2` to `#4d4dff`, `#ffffff` text, Inter 500 16px, 12px radius, 12px 24px pad, shadow `md-2`, max 1/section; Outlined Sign-In: transparent, 1px `#000000` border, 12px radius, Inter 500 14px `#000000`, 8px 16px pad; Ghost Link: Inter 400 14px `#7f8087`, 1px dotted `#7f8087` underline, hover `md` cyan glow
- card: Before/After Comparison Card: 16px radius, `#f8f9fa` fill, 24px pad, 40px circular Status Icon Badge (`#ff4d4d` X or `#4d4dff` check, white icon) floating 8px above center, screenshot inside, Inter 400 14px `#333333` caption below; Product Screenshot Frame: `#ffffff` card, 16px radius, 1px `#c8c9cf` border, 0 pad (bleed image), shadow `lg`; Brand Showcase Carousel Card: wide multi-image grid, 20px radius, `--color-mint-whisper` radial wash bg, white 12px-radius labeled sub-panels
- other: Section Tag Pill: 100px radius, `#e3e6ec` bg, uppercase Inter 600 12px `#4d4dff`, 6px 14px pad; Mint Feature Panel: full-bleed `#c5fbee` bg, 64px v-pad, centered Product Screenshot Frame; Section Heading Block: centered Manrope 700 28-32px `#000000` (-0.476 to -0.576px) + optional 1-line Inter 400 18px `#7f8087`

## SECTIONS
- header: sticky `#ffffff` 64px bar, no border/sidebar/mega-menu; left logo, center Inter 500 14px `#333333` links, right CTA pair
- hero: centered single column; Manrope 700 32px title, 1-sentence Inter 400 18px `#7f8087` subtitle, gradient CTA, two-column Before/After comparison row (24px gap)
- features: alternating `#ffffff` and full-bleed `#c5fbee` Mint Feature Panels (64px v-pad); optional tag pill + centered heading + 1 wide product frame or 3 feature cards (low density, 1 block/section)
- how_it_works: 3 steps
- testimonials: customer testimonials
- pricing: 3 tiers
- faq: FAQ section
- cta: Final CTA with gradient CTA
- footer: stacked Inter 400 14px `#7f8087` links (10px row gap, 24px column gap), group headings Inter 600 12px uppercase `#333333`, secondary links
- extra: Brand Showcase Carousel section over `--color-mint-whisper` radial cyan wash

## DO / DONT
- do: cyan-to-indigo gradient only on single highest-priority CTA/section; `#c5fbee` only for full-bleed feature panels behind screenshots; Manrope 700 28-32px headings (-0.476 to -0.576px); radii 16px cards / 12px btns / 100px pills; 1px `#000000`/`#c8c9cf` hairlines; center heading blocks; Inter SemiBold 14-16px tracking -0.036em; real UI screenshots only
- dont: add new saturated colors (chromatic system is `#4d4dff`, `#c5fbee`, gradient cyan, `#ff4d4d` negative badge); `#c5fbee` on white cards as hover/chip; shadows on text/nav/tags; serif/script headings; stacked feature blocks/section; flat `#4d4dff` hero CTA; lifestyle photos/people/overlays on screenshots; "Viewport" brand/trademarks
