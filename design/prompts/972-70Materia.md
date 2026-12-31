# THEME: 70Materia (Achromatic Material-Library Frame)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Permanently achromatic material-library gallery; museum-walk rhythm (`100-180px` vertical pacing); sharp `0px` geometry except `3px` buttons; zero shadows, gradients, or chromatic color.
- brand: Invent fictional brand name, product name, and English copy. Never use "70Materia", product code "AT.OLO", or any real trademark/logo.

## TOKENS
- light: `--color-obsidian: #000000` (primary text, `1px` borders); `--color-bone: #ffffff` (inset paper/highlights, card surfaces, text on dark; `#fefefe` where near-white needed); `--color-graphite: #1e1e1e` (filled dark buttons, footer, dark UI blocks); `--color-ash: #bababa` (dominant page canvas, muted dividers; never pure white canvas). Light bg pairs with dark text and vice versa.
- dark: `.dark` and `@media (prefers-color-scheme: dark)` swapping bg/text tokens seamlessly while maintaining contrast pairing.
- shape: Base unit `8px`; `--spacing-4: 4px`, `--spacing-8: 8px`, `--spacing-12: 12px`, `--spacing-24: 24px`, `--spacing-100: 100px`, `--spacing-180: 180px`; `--spacing-gap: 8px`. Radii: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 3px` (buttons only; `0px` on cards, images, inputs, sections). `--shadow-sm: none`; `--shadow-md: none`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard` defined in `:root`.

## TYPOGRAPHY & ICONS
- fonts: `--font-matter` (Google Font `Inter`; Söhne/Untitled Sans substitute) weight `400` ONLY (never bold/semibold); `--font-matter-mono` (Google Font `JetBrains Mono`; IBM Plex Mono/Berkeley Mono substitute) weight `400`, OpenType `"tnum"` on all numeric text.
- scale: `--text-caption: 10px` (lh `1.3`, ls `0.4px` / `0.04em` mono uppercase); `12px` mono labels/buttons (ls `0.02em`); `--text-body: 15px` (lh `1.2`); `--text-subheading: 19px` (lh `1.2`); `20px` hero/logo.
- icons: Google Material Symbols/Icons exclusively, monochrome (no colored icons); no raw inline SVGs or local files.

## COMPONENT OVERRIDES
- btn: Outlined primary style: `1px solid #000000`, transparent bg, `3px` radius, `8px 24px` pad, Matter Mono `12px` 400 uppercase `0.02em` ls `#000000`, stays outlined (no hover fill). Filled dark btn: `#1e1e1e` bg, white Matter Mono `12px`, `3px` radius, `8px 24px` pad for high-intent actions and recommended pricing tier.
- card: `0px` radius, no border, no shadow; images sit directly on `#bababa` canvas or `#ffffff` panel with sharp corners.
- other: Newsletter/form inputs underlined only: transparent bg, `0px` radius, `1px solid #000000` bottom border only, `#000000` Matter `15px` placeholder.

## SECTIONS
- header: Floats transparently over hero image (no nav bg). Fictional brand logo left in Matter `20px` `#000000`; right-aligned nav items (`MATERIALS`, `APPLICATIONS`, `PRODUCTS`, `PROJECTS`, `JOURNAL`, `COMPANY`, `NEWS`, `CONTACTS` or fictional equivalents) in Matter Mono `10px` uppercase `0.04em` ls `#000000`.
- hero: Full-viewport edge-to-edge photograph, no overlay, no gradient, no text within image area; nav floats on top.
- features: 3 cards in centered 2-col grid (`max-width: 960px`) on `#bababa` canvas, `24px` row gap, separated by canvas (no dividers). Each column: sharp full-bleed image, Matter Mono `10px` uppercase label, Matter `15px` `#000000` paragraph, outlined button.
- how_it_works: 3 steps in vertical sequence of full-bleed editorial moments (image or 2-col image+text block), generous `100-180px` vertical padding (museum-walk rhythm).
- testimonials: Left-aligned editorial blocks on canvas/paper, Matter `15px` quotes, Matter Mono `10px` attribution labels, no card chrome.
- pricing: 3 cols on canvas, sharp corners, no shadows; Matter Mono `10px` label, Matter `19px` price (`"tnum"`), Matter `15px` feature list, outlined btn (filled `#1e1e1e` btn on recommended tier).
- faq: Accordion with Matter `15px` question and answer, underline separators only.
- cta: Centered block on canvas, Matter `19px` headline, Matter `15px` supporting text, filled `#1e1e1e` dark btn.
- footer: Dark band `#1e1e1e`, `#ffffff` text in Matter Mono `10-12px`; links, address, legal.
- extra: Persistent Product Caption fixed bottom-left of viewport: Matter Mono `10px` uppercase, `0.04em` ls, `#000000`, fictional product code, no bg, no border.

## DO / DONT
- do: Use weight `400` on all Matter headings/body (hierarchy via size/space); Matter Mono `10-12px` (`0.02-0.04em` ls) for labels/nav/buttons/codes; edge-to-edge hero photos with zero crop/frame/overlay; `1px` outlined `3px`-radius `8px x 24px` buttons; `#bababa` canvas (`#ffffff` only as inset paper or text on dark); `3px` radius buttons, `0px` everywhere else; `"tnum"` on numeric text; left-align descriptions/labels.
- dont: No chromatic accent colors; no drop shadows, gradients, or glows; no rounded corners on cards/images/sections; no bold/semibold Matter; no colored text/icons/borders on functional UI; no centered body copy in editorial sections; no filled white box inputs with full borders.
