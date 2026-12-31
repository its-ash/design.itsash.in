# THEME: Azione
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: sunlit editorial diptych aesthetic pairing warm, imperfect, hazy lifestyle/movement campaign photography with gallery-like serif typography, compact rhythm, and rust editorial blocks; zero gradients or shadows
- brand: invent completely fictional brand name, product, and English copy; forbid "Azione", logo, trademarks, or real product names

## TOKENS
- light: `--color-paper-cream: #fbfaf6` (Level 0 primary canvas, not pure white; use `#fefefe` where white/near-white needed); `--color-card-white: #ffffff` (Level 1 portfolio tile surface); `--color-mist-gray: #e3e3e9` (Level 2 circular utility-control fill at 27% opacity); `--color-gallery-black: #000000` (Level 3 nav, footer, dark overlay surface); `--color-ink-charcoal: #222222` (primary ink on light, 1px utility button border); `--color-input-ash: #dadbdd` (1px contact input bottom rule); `--color-azione-rust: #813413` (copy-bearing editorial split panel bg with `#fbfaf6` type); semantic `--primary`, `--secondary`, `--bg-*`, `--text-*`, `--border-*` contrast-paired
- dark: `@media (prefers-color-scheme: dark)` and `.dark` reverse bg/text pairs seamlessly (`#000000` / `#222222` dark surfaces with `#fbfaf6` text)
- shape: compact density; scale `--spacing-5`, `8`, `10`, `11`, `12`, `16`, `20`, `24`, `28`, `30`, `32`, `40`, `48`, `50`, `--spacing-60` (px); section gap 24px, card padding 16px, element/icon-to-label gap 10px (`--spacing-gap`); radii: cards 16px, links 6px, pills 9999px (1000px outlined work pill), badges 16px, images 24px, inputs 0px, buttons 9999px, utilityButtons 50%, contact submit 7px; `--radius-sm/md/lg`, `--shadow-sm/md` (cards/panels shadowless); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; 20s linear horizontal motion for hero client marquee

## TYPOGRAPHY & ICONS
- fonts: `Cormorant Garamond` (sub for PP Editorial Old, weight 400 only); `Archivo` (sub for Saans TRIAL, weight 400); `IBM Plex Mono` (sub for Favorit Mono, weight 400); `Arial` (sub for system-ui, weights 100, 400) via Google Fonts
- scale: `--text-mono-label`: IBM Plex Mono 400, 14px, 1.2 lh, 0.42px tracking; `--text-nav`: IBM Plex Mono 400, 14px, 1.5 lh (21px), 0.42px tracking; `--text-footer-meta`: IBM Plex Mono 400, 16px, 1.5 lh, 0px; `--text-input`: Archivo 400, 20px, 1.2 lh (24px), 0px; `--text-hero-positioning`: Archivo 400, 28px, 1.1 lh, 0px; `--text-display`: Cormorant Garamond 400, 72px, 1.0 lh, 0px; `--text-marquee-display`: Cormorant Garamond 400, 78px, 1.5 lh (117px), 0px; `--text-navigation-display`: Cormorant Garamond 400, 100px, 1.11 lh (111px), 0px; footer contact link: Cormorant Garamond 400, 40px/40px; overlay close mark: Arial 100, 46px/69px
- icons: Google Material Symbols/Icons only (diagonal-arrow glyphs, circular icons); forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: Outlined Pill / Work Pill (transparent, `#fbfaf6` text & 1px border, 1000px radius, 16px 40px padding, IBM Plex Mono 14px 0.42px tracking + small diagonal-arrow glyph before label); Service Arrow Link (24px circular `#fbfaf6` icon field with dark diagonal arrow + unboxed `#fbfaf6` IBM Plex Mono 14px/21px 0.42px label, 10px gap); Mono Navigation Link (uppercase IBM Plex Mono 14px/21px 0.42px, `#fbfaf6` on dark/photo, 8px 20px hit-area, transparent); Circular Utility Control (`rgba(227,227,233,0.27)`, 50% radius, 0px padding, single centered icon); Text-Only Utility Button (transparent, `#222222` text, 1px `#222222` border, 0px radius/padding); Contact Submit Button (transparent, `#fbfaf6` text, 7px radius, 8px 20px padding, uppercase IBM Plex Mono 14px 0.42px)
- card: Portfolio Image Tile (`#ffffff`, 16px radius, no shadow, 2px h-padding, dominant imagery + large lower metadata space); Split Editorial Feature Panel (16px rounded container, flush halves: tightly cropped campaign photo vs `#813413` rust copy panel with `#fbfaf6` Cormorant Garamond headline & light Archivo paragraph, no shadow)
- other: Underlined Contact Input (transparent, 0px radius, 1px `#dadbdd` bottom rule, `#fbfaf6` Archivo 20px/24px, 11px v-padding, no white boxes); Main Navigation Overlay (`#000000` full surface, 100px/111px Cormorant Garamond nav heading black on `#fbfaf6` inverted to `#fbfaf6` on dark overlay, Arial 46px/69px weight 100 close mark)

## SECTIONS
- header: shallow top bar expandable to full-screen `#000000` Main Navigation Overlay; Mono Navigation Links; theme toggle
- hero: full-bleed warm-toned lifestyle/movement photo (tightly cropped, warm-toned lifestyle `alt` text); oversized `#fbfaf6` Cormorant Garamond 72-100px wordmark over image; centered 28px Archivo `#fbfaf6` positioning line; Outlined Pill with diagonal arrow; Hero Client Marquee across lower edge (78px/117px Cormorant Garamond 400 `#fbfaf6` names, 20s linear horizontal marquee)
- features: 3 Portfolio Image Tile cards (`#ffffff`, 16px radius, no shadow, 2px h-padding, 24px image corners)
- how_it_works: 3 steps using Service Arrow Links and editorial panels
- testimonials: editorial quotes in Cormorant Garamond with IBM Plex Mono attribution
- pricing: 3 tiers on `#ffffff` Card White surfaces, 16px radius, no shadow
- faq: accordion/expandable items using Underlined Contact Input bottom-rule styling
- cta: Split Editorial Feature Panel (`#813413` rust copy panel + tightly cropped photo + Outlined Work Pill)
- footer: `#000000` field; Editorial Footer Contact Link (40px/40px Cormorant Garamond `#fbfaf6`); 16px IBM Plex Mono legal metadata; Mono Navigation Links; theme toggle

## DO / DONT
- do: `#fbfaf6` light canvas & `#000000` full-width nav/footer fields; Cormorant Garamond 72/78/100px weight 400 only; IBM Plex Mono 14px 0.42px tracking for nav/service/button labels; 16px feature-card corners & 24px image corners; 1000px `#fbfaf6` outlined pills (16px 40px padding); `#813413` for copy-bearing editorial panels with `#fbfaf6` display type; 10px icon-label gap & 24px section gap; candid movement-led warm hazy photos filling hero or diptych halves
- dont: no gradients (flat color or raw photography only); no drop shadows on portfolio cards or split panels; never set Cormorant Garamond heavier than 400; never replace 14px IBM Plex Mono or remove 0.42px tracking; no 0px corners on image-led feature panels (keep 16px container / 24px image); don't turn all links into filled buttons; no saturated UI colors beyond `#813413` (color belongs inside campaign photos); no small decorative thumbnails
