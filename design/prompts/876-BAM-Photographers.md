# THEME: BAM Photographers
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark, cinematic, gallery-projection aesthetic; raw cinematic photography, abstracted blurred grayscale opener, flush surfaces separated by black gutters and crop rather than borders or shadows
- brand: invent fictional photography-studio brand, product names, and realistic English copy; forbid "BAM Photographers", logo, trademarks, or real product names

## TOKENS
- light: light mode background must not default to pure white (use `#fefefe` only where white/near-white needed); semantic tokens `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` contrast-paired (note theme forbids light page canvas / off-white card surface by default)
- dark: `--color-gallery-black: #000000` (page bg, nav field, gallery gutters, media-stage canvas); `--color-projection-white: #ffffff` (nav, editorial labels, captions, logo lettering, image-overlay text); `--color-index-gray: #999999` (muted secondary index text, subdued metadata); map semantic `--bg-*`, `--text-*`, `--border-*` with light text on dark bg
- shape: base 8px; scale `--spacing-15: 15px`, `--spacing-20: 20px`, `--spacing-25: 25px`, `--spacing-72: 72px`, `--spacing-144: 144px`; `--spacing-gap`; 20px caption inset & immediate element gap; 72px separation between major gallery groups; `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 15px` (featured media only); `--shadow-sm`, `--shadow-md` minimal/none; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-helveesti` substituted by Google Font `Inter` (weight 400 only) bound to `--font-base`; custom high-contrast serif display wordmark for hero/identity lockup (do not use Helveesti/Inter for display mark)
- scale: `--text-navigation-and-editorial-label`: 14px / 1.3 lh (18.2px) / 0.84px tracking, weight 400, uppercase (used for all nav, captions, project identifiers, labels)
- icons: Google Material Symbols/Icons only; forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: `.btn` flush to `#000000`; no filled conversion buttons, no colored accents, no filled nav buttons; nav labels transparent, 0px radius, no border
- card: 0px internal padding; no borders, drop shadows, or floating surface layers; 0px radius on ordinary gallery tiles; 15px radius (`--radius-lg`) only to clip featured media containers
- other: photo overlays use bare `#ffffff` Projection White text directly on media with no backing chip or translucent panel; image separation via `#000000` gutters, crop, and 15px outer clipping

## SECTIONS
- header: 48px `#000000` bar, 15px vertical / 25px horizontal edge padding; 4-column full-width distributed nav groups in `#ffffff` Inter/Helveesti 14px/18.2px weight 400 0.84px tracking uppercase; active label has thin white underline beneath, transparent bg, 0px radius; inactive transparent, no border; theme toggle with `aria-pressed`/`aria-label`
- hero: full-viewport `#000000` opening; blurred grayscale photographic field fading into black; oversized centered `#ffffff` custom high-contrast serif display wordmark + smaller 14px uppercase Inter/Helveesti descriptor beneath; no backing panel or shadow
- features: 3 cards flush on `#000000`, 0px padding, no borders/shadows, 15px radius only if featured media; Material Icon, title, short description
- how_it_works: 3 numbered steps; 14px uppercase Inter/Helveesti labels with 0.84px tracking; 72px separation between major groups
- testimonials: bare `#ffffff` quote text on `#000000`, no backing chip or translucent panel; author name and role in `#999999` Index Gray
- pricing: 3 tiers flush on `#000000`, no shadows/borders; highlight recommended tier via subtle border or underline only; `.btn` controls
- faq: accordion, keyboard operable, `aria-expanded`/`aria-controls`, smooth CSS transitions
- cta: centered statement + `.btn`, `#000000` bg, `#ffffff` text
- footer: minimal secondary links, 14px uppercase Inter/Helveesti, 0px radius, no filled buttons
- extra: Featured Portfolio Pair (hero-adjacent): two tall edge-to-edge campaign photos separated by narrow `#000000` gutter inside one shared 15px rounded outer crop with hard internal image edges; bare `#ffffff` 14px/18.2px weight 400 0.84px tracking uppercase project labels; centered white display lockup + 14px uppercase descriptor overlay above, no backing panel/shadow

## DO / DONT
- do: keep `#000000` uninterrupted across page, nav, and gutters; use 14px/18.2px weight 400 0.84px tracking uppercase Inter/Helveesti for all interface text; enforce 25px/15px nav padding in 48px 4-col bar; keep 20px caption inset/element gap & 72px group separation; reserve 15px radius for clipped featured media; keep photography oversized, raw, cinematic, nearly edge-to-edge
- dont: no light page canvas or off-white card surface; no colored accents, gradients, semantic badges, or filled conversion/nav buttons; no interface labels above/below 14px or heavy font weights on nav/captions/labels; no rounding on nav controls, captions, or ordinary tiles; no card borders, drop shadows, or floating layers around photos; never replace oversized serif display wordmark with Helveesti/Inter
