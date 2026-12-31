# THEME: Tableland
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-mode developer infrastructure surface with a single painted lavender-coral mountain hero, whisper-weight Poppins 300 headings, abyss teal interactive voice, mint emphasized headings, green-tinted near-black layered surfaces
- brand: fictional product; invent brand name, product, English copy; forbid "Tableland", real logo, trademarks, or product names

## TOKENS
- light: semantic aliases (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) with contrast pairing; `#fefefe` where light-mode near-white needed
- dark: `--color-void:#101e1e` (page canvas + filled CTA bg); `--color-carbon:#1a1a1a` (code blocks, deepest elevated layers, hero text); `--color-slate:#162929` (mid surface, terminal hairline borders); `--color-graphite:#3b4949` (elevated cards, hover fills); `--color-abyss-teal:#75b6b5` (interactive voice: nav, icons, links, learn-more); `--color-mint-beacon:#0be291` (emphasized section headings only); `--color-coral-ember:#f4706b` (decorative icon accent, hero mountain highlights); `--color-lavender-mist:#e4cbf2` (hero sky atmosphere only, gradients to `#f5d4e8`; never in chrome/components); `--color-fog:#718b8b` (muted text, metadata, inactive nav icons); `--color-ash:#e5e7eb` (universal 1px border); `--color-paper:#ffffff` (primary text + icon fill); activate via `@media (prefers-color-scheme: dark)` / `.dark`
- shape: `--radius-sm:4px` (buttons, code blocks); `--radius-md:8px` (content cards); `--radius-lg:16px` (elevated testimonial cards); `9999px` (tags, ghost nav pills, circular icon containers only); `--shadow-sm:none`, `--shadow-md:none` (depth via surface steps `#101e1e` -> `#162929` -> `#3b4949` -> `#1a1a1a`); max-w 1200px centered, 80px desktop h-pad; section gap 128px; card pad 24px; `--spacing-gap:16px`; scale 8, 16, 24, 32, 40, 80, 128, 144px
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Poppins'` (Google Fonts, 300/400/500/700); `--font-monospace` (JetBrains Mono / IBM Plex Mono / Fira Code / system monospace)
- scale: `--text-display:48px` (300, lh 1.0, `#1a1a1a` on hero; keyword weight 700); `--text-heading-lg:30px` (300 centered in `#0be291` or `#ffffff`); `--text-heading:24px`; `--text-heading-sm:22px`; `--text-subheading:18px` (500 `#ffffff`); `--text-body:16px` (400, lh 1.56, max-w ~640px, no drop cap/first-line indent); `--text-body-sm:14px` (500/400); `--text-caption:12px` (monospace terminal; hero eyebrow 500 uppercase `#718b8b` with bold `#1a1a1a` word; metadata 400 `#718b8b`)
- icons: Google Material Symbols/Icons (1.5px stroke inside 32-40px circle containers with 1px `#75b6b5` or `#e5e7eb` border, transparent or `#101e1e` fill); `→` arrow glyph in primary CTA

## COMPONENT OVERRIDES
- btn: Primary CTA (`#101e1e` fill, `#ffffff` text, 4px radius, `12px 24px` pad, Poppins 500 14px, `→` glyph, no border; hover `#1a1a1a` or 1px `#e5e7eb` outline); Ghost Nav Button (transparent/`#101e1e`, 1px `#e5e7eb` border, `#ffffff` text, 9999px pill, `8px 20px` pad; hover inverts to `#e5e7eb` bg / `#101e1e` text); Nav Link (no underline, Poppins 400 14px `#75b6b5`, 8px v-pad; hover opacity 0.7 or `#0be291`)
- card: Feature Card (transparent on `#101e1e`, no bg/border; 32px `#75b6b5` circle icon, 18px 500 `#ffffff` heading, 14px 400 `#718b8b` body, underlined 14px `#75b6b5` "Learn more"); Testimonial Card (`#3b4949` bg, 1px `#e5e7eb` border, 16px radius, 24px pad, 32px rounded-square avatar with 1px `#e5e7eb` border, 14px 500 `#ffffff` name + `#718b8b` @handle, 14px 400 `#ffffff` quote)
- other: Code Terminal Block (`#1a1a1a` bg, 4px radius, 1px `#162929` border, 24px pad, 12px monospace `#ffffff`, optional top bar with three 8px traffic-light dots `#f4706b`, `#0be291`, `#75b6b5`)

## SECTIONS
- header: `#75b6b5` text nav links + Ghost Nav Button pills (`#e5e7eb` border)
- hero: split layout on `#e4cbf2` lavender bg; left: eyebrow ("READ+WRITE FROM ANYWHERE" style, 12px 500 `#718b8b` with bold `#1a1a1a` word), 48px 300 `#1a1a1a` headline (one 700-weight keyword), 16px `#1a1a1a` body, Primary CTA; right: flat faceted `#f4706b` coral mountain ridge illustration (no outlines, darker shadow planes) on `#e4cbf2`->`#f5d4e8` gradient sky bleeding off right edge
- features: 3-card grid (40px col gap) on `#101e1e` canvas using transparent Feature Cards
- how_it_works: 3 numbered steps on `#101e1e` with teal/mint accents, Poppins headings, `#718b8b` body
- testimonials: `#101e1e` bg, centered 30px 300 `#0be291` heading, `#3b4949` Testimonial Cards overflowing horizontally with edge peek
- pricing: 3 tiers on `#101e1e` using surface steps + `#e5e7eb` borders; highlight one tier with mint accent or elevated surface
- faq: accordion on `#101e1e` canvas
- cta: centered mint or white heading, body copy, Primary CTA
- footer: `#101e1e` bg, `1px #e5e7eb` top border, secondary links, `#718b8b` muted text

## DO / DONT
- do: Poppins 300 for all display/section headings; `#0be291` exclusively for emphasized headings; `#75b6b5` for all interactive voice; layer surfaces `#101e1e` -> `#162929` -> `#3b4949` -> `#1a1a1a`; >=128px section gaps; keep lavender hero as single painted moment
- dont: no weight 600+ on display headings; no `#0be291` on links, icons, or backgrounds; no 9999px pill radius on buttons/cards (tags, ghost nav pill, circular icon containers only); no shadows; no pure `#000000`; no colors beyond teal/mint/coral/lavender; no >1 chromatic color per UI region; no gradients/illustrations in dark interior
