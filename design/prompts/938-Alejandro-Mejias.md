# THEME: Alejandro Mejias
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Acid-lit brutalist atelier; high-contrast obsidian/bone canvas flips, acid-lime floating pills, compact geometric framing
- brand: Invent fictional brand name, product, and English copy; never use "Alejandro Mejias", its logo, trademarks, or product names

## TOKENS
- light: `--primary: #ebff00` (acid lime: actions, status badges, CTAs only); `--secondary: #080707` (obsidian: text, borders, dark canvas); `#000000` (high-frequency borders/icons); `--bg-primary: #ffffff` (bone canvas; use `#fefefe` where near-white needed); `--bg-secondary: #c8c8c8` (fog plate, placeholders, muted bg); `--text-primary: #080707`; `--text-secondary: #383838` (slate: dark surfaces, subdued text); `--border-default: #000000`; semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`; pair `#080707` on `#ffffff` (light), `#ffffff` on `#080707` (dark)
- dark: `@media (prefers-color-scheme: dark)` and `.dark` class flipping bone `#ffffff` canvas and `#080707` obsidian ground with `#383838` slate cards
- shape: `--radius-sm: 4px` (buttons, tags, outlined, video card); `--radius-md: 24px` (images, project cards); `--radius-lg: 84px` (pills: 72-84px); no 8/12px intermediate radii or <4px/square corners; `--shadow-sm`, `--shadow-md` (no soft shadows except Floating CTA `0 4px 12px rgba(0,0,0,0.15)` and Video Watch Card `0 2px 8px rgba(0,0,0,0.08)`); spacing scale 4, 8, 10, 16, 20, 24, 48, 80, 100px; compact density: section gap/padding 48px, card padding 16px, element gap 10px; full-bleed edge-to-edge (no max-width container); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-display` Archivo Black (90% width transform, FK Raster Grotesk substitute); `--font-mono` IBM Plex Mono (500/600); `--font-body` Be Vietnam Pro (400); `--font-button` Inter (500); system sans 12px fallback; Tailwind CSS (`@layer`/`@apply`) or custom CSS mapped to variables
- scale: display/section headings 32/48px Archivo Black (90% width), weight 400, lh 1.0, ls 0.042em, uppercase; labels/tags/nav/metadata 10-11px IBM Plex Mono 500/600, ls 0.086-0.109em, uppercase; body 16px Be Vietnam Pro 400, lh 1.4 (max 18px, never centered); button 16px Inter 500, ls -0.012em; project card meta 14px mono 500
- icons: Google Material Symbols; mono-stroke 1.5-2px; no inline SVGs or local icons

## COMPONENT OVERRIDES
- btn: Outlined Action Button transparent bg, 1px `#000000` border, 4px radius; Book a Call Floating CTA fixed bottom-right `#ebff00` pill (72-84px radius), 24px avatar, label, arrow, shadow `0 4px 12px rgba(0,0,0,0.15)`
- card: Project Cards full-width image 24px radius, 1px `#000000` border, rectangular mockup on `#c8c8c8` fog bg, name left + year right in 14px mono 500; Video Watch Card ~180px, 4px radius, 1px border, candid portrait thumbnail + bottom strip, shadow `0 2px 8px rgba(0,0,0,0.08)`
- other: Time Status Badge `#ebff00` pill with live time, 84px radius; Metadata Bracket Tags `[TAG]` in mono 600; Social Link icon + name mono 600; Contact Row two-column on `#080707` canvas, label left, value right, 48px gap, hairline dividers

## SECTIONS
- header: sticky three-zone top bar across full bleed: left brand label `[BRAND]` in 10px mono 600, center nav links, right `#ebff00` live time status pill
- hero: centered glossy black abstract 'A' 3D-sculpture placeholder (CSS-styled, SVG-free) at ~280-340px; `SCROLL ↓` indicator centered at bottom
- features: 3 cards with 24px rounded monochrome/desaturated project mockups on `#c8c8c8` fog plates
- how_it_works: 3 steps with `[TAG]` mono metadata and immediate white/black canvas flips
- testimonials: flat monochrome/slate cards, max two text weights per component
- pricing: 3 tiers with 4px radius buttons, 24px card radius, `#ebff00` reserved strictly for pill/status chrome
- faq: accessible accordion matching obsidian/bone surface polarity
- cta: full-bleed `#080707` canvas, 48px Archivo Black uppercase heading, two-column Contact Row (48px gap, hairline dividers)
- footer: secondary links + social links (icon + mono 600 name) on full-bleed ground
- extra: fixed chrome including Book a Call floating pill (bottom-right) and rotated Corner Tab (`W. Honors`, right edge)

## DO / DONT
- do: IBM Plex Mono 500-600 at 10-11px positive tracking uppercase for all labels/tags/metadata; `#ebff00` strictly on time badge, Book a Call CTA, avatar pills; strict radii (4px buttons/tags, 24px images/cards, 72-84px pills); three-zone top bar; immediate white-to-black canvas transitions; 48px section padding
- dont: no extra chromatic colors; no soft shadows/blurs/gradients beyond the two specified elevations; no 16px+ radius on buttons/tags or intermediate 8/12px or <4px/square corners; no body type >18px; no centered body copy; no >2 text weights per component; no centered max-width wrapper
