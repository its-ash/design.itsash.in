# THEME: Outseta
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: sunset marketplace at golden hour; full-bleed 145deg pink-to-gold hero gradient, bold condensed display headlines, aubergine purple ink, single fuchsia-signal CTA per viewport, hand-drawn hero annotations, UI-dominant (no photography, 3D, or decorative illustrations)
- brand: invent fictional brand name, product, and English copy; forbid "Outseta", its logo, trademarks, or product names

## TOKENS
- light: `--color-aubergine:#240029` (primary text, icon strokes, hairline borders, dark-section fill); `--color-fuchsia-signal:#df37a7` (primary CTA fill only, max 1 element per viewport); `--color-heather:#6d526d` (outlined btn border, linked labels, input placeholder); `--color-glowstick:#ffcc11` (hero gradient terminal only); `--color-plum-tinted:#d4ccd4` (default hairline border, dark-section body); `--color-ink:#222222` (icon strokes, link text); `--color-smoke:#bbadbb` (secondary dividers); `--color-charcoal:#333333` (body fallback); `--color-frost:#767676` (input resting border); `--color-forest:#15803d` (success text); `--color-mint:#bbf7d0` & `--color-mango:#22c55e` (green outline accents); `--color-honeydew:#dcfce7` (success badge bg); `--color-strawberry:#ef4444` (red outline accent); `--color-canvas:#ffffff` (card/nav surface; `#fefefe` near-white for light mode bg rule); `--color-hero-glow:linear-gradient(145deg,#ffbdd3,#fff1bd 40%,#fff1bd 60%,#ffcb0f)` (full-bleed hero bands only)
- dark: invert bg/text tokens under `prefers-color-scheme:dark` / `.dark` preserving contrast pairing (dark-section motif: `#240029` bg, `#ffffff` headline, `#d4ccd4` body)
- shape: base 4px (`4,8,12,16,24,32,48,96px`); radii: inputs 3px, buttons/images 6px, cards 14px, pills/badges 999px; shadows (purple-tinted, never neutral black): card `0 0 0 1px rgba(41,0,41,0.11), 0 2px 2px rgba(32,0,36,0.05)`, button `inset 0 0 0 1px rgba(255,255,255,0.2), 0 1px 2px rgba(0,0,0,0.05)`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`/`--font-inter-var`:`Inter` (400/500/600/700); `--font-kaio`:`Boldonse` or `Inter Tight` (700/800, display headlines 56-80px); `--font-jetbrains-mono`:`JetBrains Mono` (400, 12px 0.10em tracking section eyebrows above every H1/H2); `--font-permanent-marker`:`Permanent Marker` (400, 1-3 hero annotations only)
- scale: eyebrows 12px mono 0.10em tracking; hero H1 Kaio 80px 700; final CTA H2 Kaio 56px 700; subhead Inter 20px; body Inter 16px; testimonial quote Inter 14px/1.5
- icons: Google Material Symbols/Icons default (explicit exception clause for source-specified Phosphor icons in Features, Font Awesome 6 Brands in Footer, and hand-drawn SVG arrows paired with Permanent Marker hero annotations)

## COMPONENT OVERRIDES
- btn: Primary Filled (`#df37a7` bg, `#ffffff` text, 6px radius, 12px 24px padding, Inter 16px 600, inset white hairline shadow); Ghost Outlined (transparent bg, 1px solid `#6d526d`, `#240029` text, 6px radius, 12px 24px padding, Inter 16px 500)
- card: `#ffffff` bg, 14px radius, 24px padding (32px testimonials), purple-tinted card shadow
- other: Input (`#ffffff` bg, 1px solid `#767676`, 3px radius, 12px 16px padding, Inter 16px 400 `#240029`, `#6d526d` placeholder); Hero Annotations (1-3 Permanent Marker notes pointing to hero elements with hand-drawn arrows)

## SECTIONS
- header: sticky white nav, 1px bottom `#d4ccd4` border, max-width 1200px centered, 16px vertical padding; left: concentric-circle mark + Kaio 20px wordmark; center: Inter 14px 500 dropdown links; right: GitHub icon, Log in ghost link, Primary CTA; sub-bar right link "Migrating from another platform?" with arrow
- hero: full-bleed `--color-hero-glow` 145deg sunset gradient; centered max-width 800px stack (JetBrains Mono 12px eyebrow, Kaio 80px 700 `#240029` headline, Inter 20px subhead, Primary + Ghost CTA row); 3-column showcase UI card row offset upward into gradient (16px gap); 1-3 Permanent Marker annotations with arrows
- features: 3 cards (14px radius, 24px padding, purple-tinted shadow, Phosphor/Material icon, heading, body)
- how_it_works: 3 numbered steps (24px `#240029` circle with `#ffffff` 12px 600 number, 12px gap, Inter 16px 500 `#240029`, no card bg)
- testimonials: 3-up white card grid (14px radius, 32px padding, card shadow; 40px circular `#240029` avatar with white initial, Inter 16px 600 `#240029` name, Inter 14px 400 `#6d526d` role, Inter 14px/1.5 quote)
- pricing: 3 tier cards (14px radius, 24px padding, highlight middle tier, price, feature list, CTA)
- faq: accordion with CSS expand/collapse transitions
- cta: full-bleed `#240029` bg, 80px vertical padding; Kaio 56px 700 `#ffffff` headline, Inter 16px `#d4ccd4` body, right-aligned Primary CTA, 14px-radius product screenshot card on right edge
- footer: `#ffffff` bg, 1px top `#d4ccd4` border, max-width 1200px centered; concentric-circle mark + Kaio 20px wordmark left, nav links, social icons, secondary links

## DO / DONT
- do: use Kaio 700 for 56-80px display headlines; tint every shadow with brand purple `rgba(32-41,0,36,x)`; place JetBrains Mono 0.10em tracking eyebrows above every H1/H2; keep 14px card / 6px button / 3px input radii; limit `#df37a7` to 1 Primary CTA per viewport; restrict Permanent Marker annotations to hero
- dont: never use "Outseta" or real marks; never pair Kaio with a second bold display font; never use `#000000` neutral black for text/borders/shadows; never use `#df37a7` for links, borders, or text accents; no 3D, photography, or decorative illustrations (UI-dominant only); no 145deg sunset gradient outside full-bleed hero bands
