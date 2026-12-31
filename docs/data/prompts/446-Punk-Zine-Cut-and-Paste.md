# THEME: Punk Zine / Cut-and-Paste
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1976-1985 Jamie Reid / Sex Pistols fanzine aesthetic; photocopied degradation, cut-and-paste collage, torn paper scraps, anti-authority DIY punk energy
- brand: irreverent, anti-corporate DIY punk-zine voice; real English copy in every section

## TOKENS
- light: --color-bg:#efefe8; --color-surface:#ffffff; --color-surface-strong:#f5f2e6; --color-border:#0d0d0d; --color-text:#0d0d0d; --color-text-muted:#3d3d3a; --color-primary:#e60023; --color-accent:#f5d000; --color-tape:rgba(245,208,0,0.55); alias standard semantic/layout/z tokens to palette; pair light bg with #0d0d0d text
- dark: bg #111110; surfaces #1a1a18; text #efefe8 (light text on dark #fefefe, never #ffffff); keep --color-primary:#e60023; --color-accent:#f5d000 (verify contrast); hard shadows shift to 3px 3px 0 #f5d000 family or visible light-on-dark equivalents
- shape: --radius-sm/md/lg:0px; --radius-pill:999px; 2px #0d0d0d borders; hard xerox shadows (no blur): 3px 3px 0 #0d0d0d, 5px 5px 0 #0d0d0d, 8px 8px 0 #0d0d0d; --xerox-noise repeating-linear-gradient grain on body; --tape-strip yellow tape token
- motion: --ease-standard:steps(3, end) (choppy photocopier feel); --transition-fast; --transition-normal; honor prefers-reduced-motion:reduce

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via <link>; --font-display condensed display (Oswald or Archivo Black); --font-mono typewriter mono (Space Mono or Courier Prime); system fonts as fallbacks only
- scale: aggressive uppercase display type; pure CSS ransom-note lettering (.ransom__word--clip1 to --clip4) varying font-family, size, weight, letter-spacing, and transform:rotate(-2deg) to 3deg per word/letter
- icons: Google Material Symbols only; inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: hover translate(-2px,-2px) rotate(1deg) + shadow growth; focus-visible 3px --color-accent outline; active translate(2px,2px) + shadow shrink; .btn--danger visually distinct in light and dark modes
- card: slight rotation (rotate(-0.4deg) to rotate(0.7deg)); 2px #0d0d0d border; yellow tape-strip ::before; halftone/scanline ::after overlay; hover lift translateY(-2px) + shadow shift
- other: CSS clip-path polygon torn paper edges on section dividers/card tops; safety-pin/sticker-style .badge; newsletter signup in footer or CTA

## SECTIONS
- header: sticky .nav (rotated, hard shadow, tape detail), ransom-note wordmark logo, nav links, dark-mode toggle
- hero: huge ransom-note headline, mono subheading, .btn--primary + secondary CTA, decorative taped scraps/badges
- features: 3 .card items with Material Symbol icon, title, copy; staggered rotations; hover lift translateY(-2px) + shadow shift
- how_it_works: 3 numbered steps (01/02/03) as visually connected cut-out scraps; stacks vertically on mobile
- testimonials: 3 quote cards styled as photocopied letters/clippings with mono type, names, and tape strips
- pricing: 3 tiers; middle tier highlighted with --color-accent bg + .badge "BEST DEAL" sticker; CTA button per tier
- faq: semantic <details>/<summary> or ARIA disclosure with CSS open/close transition
- cta: full-width high-impact ransom-note headline + primary button (optional newsletter signup)
- footer: multi-column secondary links, copyright, small mono-type colophon (optional newsletter signup)

## DO / DONT
- do: apply --xerox-noise grain to body; bind Tailwind @layer/@apply or BEM classes to tokens; use pure CSS for ransom-note clipping
- dont: no rounded corners on scraps/cards (--radius-sm/md/lg:0px); no blurred shadows; no #ffffff text on dark backgrounds; no JS or images for ransom-note lettering; no inline SVGs or local icon files; no lorem ipsum
