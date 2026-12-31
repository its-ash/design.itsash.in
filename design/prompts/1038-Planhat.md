# THEME: Planhat (Cinematic Monochrome Editorial)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cinematic monochrome editorial; dark photographic hero fading into cool white space below, hairline borders, massive tightly-tracked display type, generous whitespace; chromatic color absent from marketing surfaces except Ember Tag inside product mockups
- brand: fictional SaaS brand in English; never use "Planhat" or any real trademark; invent all copy

## TOKENS
- light: `--color-obsidian:#000000` (`--border-default`); `--color-paper-white:#fefefe` (use `#fefefe`, not `#ffffff`, where near-white needed); `--color-deep-ink:#121211` (`--text-secondary`); `--color-graphite:#575551` (`--text-muted`); `--color-warm-stone:#958d7e` (`--text-warm`); `--color-ember-tag:#e8552b` (mockup illustrations only); `--bg-primary:#ffffff`; `--bg-secondary:#f5f5f3`; `--bg-mockup:#f0eeea`; `--text-primary:#000000`
- dark: invert surfaces (near-black canvas, near-white text), keep 1px hairline borders and contrast pairing
- shape: max-width 1280px centered; base unit 4px (`--spacing-4`..`--spacing-120`); `--radius-sm:4px` (buttons/inputs/tags); `--radius-md:8px` (cards); `--radius-lg:999px` (tags/pills); `--shadow-sm`/`--shadow-md` extremely soft warm-tinted, mockup-only; 1px Obsidian hairline borders
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Inter Tight','General Sans',system-ui,sans-serif` (Geigy LL Duplex Var substitute; OpenType `'blwf' on, 'cv03' on, 'cv04' on, 'cv09' on, 'cv11' on`; negative tracking -0.02em to -0.06em scaled to size for all >=32px); `--font-base:'Inter',system-ui,sans-serif`
- scale: `--text-eyebrow:10px` (uppercase, 0.1em tracking, 16-24px above heading); `--text-caption:12px`; `--text-body-sm:14px`; `--text-body:16px`; `--text-body-lg:18px`; `--text-subheading:24px`; `--text-heading-sm:32px`; `--text-heading:48px`; `--text-heading-lg:60px`; `--text-display:113px` (hero only)
- icons: Google Material Symbols; trailing chevron on directional CTA buttons; nav dropdown carets

## COMPONENT OVERRIDES
- btn: directional CTA text 10-12px Inter 500 uppercase, 0.1em tracking, 4px radius, trailing chevron; Hero CTA outlined light (transparent, 1px white border, white 12px uppercase 0.1em, 12px 20px pad, trailing chevron); Nav pair: filled dark ("LOG IN" style) + outlined ghost ("REQUEST A DEMO" style with chevron)
- card: 8px radius, zero drop shadows (surface color + 1px hairlines only); Feature card uses `#f0eeea` bg, 24-32px pad; Pricing card uses `#f5f5f3` bg + hairline border (highlighted tier via border emphasis only)
- other: stylized UI mockups in Feature cards on `#f0eeea` surface (floating 4px-radius cards, hairline borders, 999px tag pills, occasional `#e8552b` Ember Tag accent)

## SECTIONS
- header: full-width white bar 64-72px, `1px solid #000000` bottom border; left fictional wordmark in Obsidian; center 14px Inter 400 menu items with dropdown carets; right filled dark btn + outlined ghost btn with chevron
- hero: full-viewport dark forest/nature photographic bg with warm golden tones + >=60% black gradient overlay wash; left-aligned text block ~45% vw; 10px white uppercase eyebrow (0.1em tracking, 16-24px above headline); 60px display white headline (ls -2.7px, lh 1.1; `--text-display:113px` hero-scale token); 18px Inter white subtext; outlined light chevron CTA
- features: 3-col grid; 8px radius, `#f0eeea` bg, 24-32px pad, no shadow; top stylized UI mockup with floating 4px cards & Ember Tag accent; bottom 18px Inter Obsidian title + 14px Inter Graphite desc
- how_it_works: centered narrow text blocks or 3-col; number/eyebrow, 24px subheading, 14px body, hairline dividers
- testimonials: centered narrow text blocks; quote 18-24px, attribution 14px Graphite, hairline borders between items
- pricing: 3-col card grid; 8px radius, `#f5f5f3` bg, hairline border; 12px uppercase tier name, 48px display price, 14px feature list, CTA; highlighted tier via border emphasis only
- faq: accordion; questions 16px Inter 500, answers 14px Graphite, hairline dividers
- cta: centered narrow block; 48-60px display headline, short desc, outlined/filled button pair
- footer: hairline top border; vertical link groups 14px Inter 400 Obsidian text, 8px row gap; section titles 12px Inter 500 uppercase 0.1em Graphite

## DO / DONT
- do: Geigy substitute for all display/heading >=32px with -0.02 to -0.06em negative tracking; strict monochrome marketing (black/white/Warm Stone taupe); 10-12px Inter 500 uppercase 0.1em button text + trailing chevron; 4px interactive / 8px card radius; 1px Obsidian hairlines; 48-60px section intros, 113px hero-only; 10px uppercase eyebrow 16-24px above heading
- dont: chromatic color on marketing surfaces (Ember Tag strictly inside mockups); card radius >8px; display type in plain Inter/system font; drop shadows on cards; letter-spacing looser than -0.01em on body or positive tracking below 10px; centered body paragraphs (left-align); text over hero without >=60% black wash
