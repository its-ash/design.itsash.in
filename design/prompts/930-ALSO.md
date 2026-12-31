# THEME: ALSO
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: print-zine industrial mobility; 2.5-color Cream Paper + Carbon Black + Electric Violet system, Acid Lime/Signal Blue rare micro-accents, hard 2px Shadow Plum drop shadows on pills only, isolated cutout rider photography, alternating compressed sans vs tracked uppercase mono rhythm
- brand: invent fictional brand, product name, and English copy; never use "ALSO", its logo, trademarks, or product names

## TOKENS
- light: `--color-cream-paper:#fcf7fa` (`--bg-primary`, never `#ffffff` page canvas); `--color-pure-card:#ffffff` (`--bg-secondary`, cards/panels/text on violet); `--color-ash-mist:#f1f1f1` (tertiary/muted dividers); `--color-carbon-black:#000000` (`--text-primary`, default borders, icon strokes); `--color-graphite-input:#212121` (input borders, secondary dark); `--color-obsidian-pill:#1a1a1a` (dark CTA fill); `--color-electric-violet:#ac74fc` (single primary accent: links/active/icon highlights/story canvas/focus border); `--color-lilac-pill:#c181ff` (primary CTA fill); `--color-deep-plum:#381b5e` (dark violet text/borders); `--color-shadow-plum:#48316a` (hard shadow color); `--color-acid-lime:#b1ff8f` (sparingly urgency CTA/banner); `--color-signal-blue:#1276a9` (outlined action border)
- dark: `.dark` and `@media (prefers-color-scheme: dark)` overrides enforcing light/dark contrast pairing
- shape: strict `8px` base unit (`--spacing-8`..`--spacing-80`: 8,16,24,32,40,48,56,64,72,80 px; never 4px/12px base); max-width 1200px, section gap 80px, card pad 24px, element gap 16px; radius `9999px` (pill CTAs), `12px` (feature cards, inputs), `0px` (hero product cutouts, purple story cards); single system shadow `--shadow-subtle:rgb(72,49,106) 0px 2px 0px 0px` (hard 2px, zero blur, never stacked)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-abccameraplainvariable` (`Inter`, `--font-base`, compressor: negative ls `-0.05em` body to `-0.016em` large, collapsing lh `1.5` at 12px to `0.93` at 60px); `--font-serialc-heavy` (`Space Grotesk` Bold/900, expander: always uppercase, positive ls `0.036-0.063em`, 12-20px only); never overlap size ranges
- scale: `--text-caption:12px/1.5/-0.6px`, `--text-body-sm:16px/1.2/-0.75px`, `--text-subheading:20px/1.09/-0.9px`, `--text-heading-sm:24px/1.13/-1px`, `--text-heading:32px/1.17/-0.8px`, `--text-heading-lg:44px/1/-0.7px`, `--text-display:60px/0.93/3px`; SerialC-Heavy CTAs 14px/900 uppercase `0.05em` ls; Eyebrows 14px/400 uppercase `0.063em` ls
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: all CTAs `9999px` pill + `--shadow-subtle` (`0px 2px 0px 0px #48316a`), SerialC-Heavy 900 14px uppercase `0.05em` ls, `20px 40px` pad (`12px 20px` compact): Lilac Pill (`#c181ff` bg, `#000000` text), Obsidian Pill (`#1a1a1a` bg, `#ffffff` text), Acid Lime (`#b1ff8f` bg, `#000000` text, rare urgency); Ghost Nav Link text-only `16px/400` `#000000` (active `#ac74fc` or 1px `#ac74fc` underline)
- card: Hero Product Card `0px` radius, no border/shadow, isolated rider cutout on `#fcf7fa`, `280-340px` wide, top-left SerialC-Heavy 14px `#000000` counter; Feature Card `12px` radius, full-bleed daylight photo, no border/shadow, bottom-left 32px `-0.8px` title + compact Lilac Pill CTA (middle card inverts to `#ac74fc` fill + white product photo); Story Card `0px` radius, full `#ac74fc` bg, top-left 20-24px `#000000` title + 14px uppercase tracked date, bottom 50% sharp-cornered photo
- other: Input `12px` radius, 1px `#212121` border, transparent bg, `12px 16px` pad, 16px `#000000` text (`#212121` 50% placeholder), focus `#ac74fc` border with zero glow/shadow; Rider Counter Tag SerialC-Heavy 14px comma-formatted; Section Eyebrow 14px uppercase `0.063em` `#000000`; Pagination `"01/03"` + 32px circle buttons (1px `#000000` border, `#ac74fc` arrow, no fill/shadow/hover-fill); Fixed Chat Bubble bottom-right `24px` margin, 48px circle, `#ac74fc` fill, white icon, 1px `#000000` border, no shadow

## SECTIONS
- header: Top Announcement Bar full-bleed `#ac74fc` or `#b1ff8f`, `10-12px` v-pad, centered SerialC-Heavy 14px uppercase `0.05em` `#000000`; below, static top bar (no sticky/mega-menu/sidebar): left wordmark `24px/400` `#000000` with trailing period (`.` part of logo), center nav links, right utility icon + theme toggle
- hero: horizontal procession of isolated rider cutouts (may extend past 1200px container) -> centered 60px headline (fictionalized equivalent) -> single pill CTA
- features: 3-col equal Feature Card grid (middle card inverted `#ac74fc` with white product shot)
- how_it_works: 3 steps separated by Section Eyebrow labels (no visible dividers, 80px gaps)
- testimonials: zine editorial cards
- pricing: 3 tiers with pill CTAs and `8px`-grid spacing
- faq: keyboard-accessible accordion
- cta: centered Final CTA with pill button
- footer: minimal single row, wordmark + few secondary links
- extra: Purple Stories Section flipping full viewport to `#ac74fc` with 3-col Story Card grid + top-right `"01/03"` carousel pagination; fixed bottom-right `#ac74fc` chat bubble

## DO / DONT
- do: `#fcf7fa` Cream Paper canvas (`#ffffff` cards only); 2.5-color system (Cream + Black + `#ac74fc`; Acid Lime/Signal Blue max 1x/page); strict 8px base unit; single hard 2px `#48316a` shadow on pills only; alternate SerialC-Heavy uppercase 12-20px eyebrows/CTAs with compressed ABCCamera headlines; isolated cutout rider photography in bright daylight
- dont: `#ffffff` as page canvas; second chromatic accent; soft blurred or stacked shadows; 4px/12px base spacing; 3D renders, illustrations, or abstract graphics; SerialC-Heavy >20px; edit-mode new DOM nodes or unsolicited JS validation/modal/helper scripts
