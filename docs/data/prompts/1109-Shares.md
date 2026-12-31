# THEME: Shares (Ivory Terminal with Violet Pulse)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: clinical monochrome fintech interface on near-white porcelain surfaces; single vivid violet (`#594ff4`) marks deliberate actions; static, flat, zero gradients, zero chromatic ornamentation, zero shadow theatrics (98% monochrome)
- brand: fictional fintech brand; invent brand name, product name, tagline, and all English copy; never use "Shares" or any real brand name, logo, trademark, or product name

## TOKENS
- light: `--color-signal-violet:#594ff4` (primary actions/active states/brand icons only); `--color-inkstone:#1f1f1f`; `--color-graphite:#333333`; `--color-slate:#5d5d5d`; `--color-smoke:#888888`; `--color-ash:#b0b0b0`; `--color-mist:#e7e7e7`; `--color-cloud:#f6f6f6` (card surface tint); `--color-porcelain:#ffffff` (`#fefefe` where near-white needed instead of pure white); `--color-obsidian:#000000`; muted green (`#1AAB8B` approx) chart accent inside dashboard mockup only; map semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted); invert bg/text tokens with strict contrast pairing
- shape: base `4px`; spacing `4,8,12,16,20,24,28,32,48,52,96px`; max-width `1200px` centered; section gap `64px`; card padding `32px`; element gap `24px`; radius: tags/buttons `99px` (pill), cards `36px`, images `10px`, inputs/accordion `16px`; shadows: `--shadow-xl: rgba(0, 0, 0, 0.12) 0px 0px 60px -13px` exclusively on floating product mockups (zero shadow on buttons/cards/inputs); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; static clinical system, zero parallax or scroll-triggered effects beyond state transitions

## TYPOGRAPHY & ICONS
- fonts: `--font-base` bound to `Inter` (Google Fonts, Aeonik substitute; `DM Sans` or `Manrope` allowed, `Inter` specified in scale), weights `500` (body/UI) and `700` (headings) only; OpenType `"ss01" on, "cv11" on`
- scale: `--text-caption` `14px/1.5`; `--text-heading-sm` `20px/1.33` tracking `1.5px`; `--text-heading` `26px/1.2` tracking `1.95px`; `--text-heading-lg` `36px/1.15` tracking `2.7px`; `--text-display` `56px/1.1` tracking `4.2px`; `--text-display-lg` `72px/1.05` tracking `5.4px`; allowed sizes `14,15,16,17,18,20,26,36,56,72px`; lh `1.00-1.50`; `0.075em` tracking on uppercase eyebrows and display headlines
- icons: Google Material Symbols/Icons only, monoline monocolor `1.5-2px` stroke; `32px` Signal Violet on feature cards; zero inline SVG, zero emoji, zero multicolor icon sets

## COMPONENT OVERRIDES
- btn: Pill Primary (`#594ff4` fill, white text, `500` `16px`, `99px` radius, `12px 28px` or `16px 28px` padding, no shadow, e.g. "Get started"); Ghost Nav (transparent/white bg, `#594ff4` border + text, `99px` radius, `500` `16px`, `10px 24px` padding)
- card: Feature Highlight (transparent/white bg, no border, `32px` Signal Violet `2px`-stroke icon top, `700` `20px` Inkstone heading, `500` `16px` Slate body, `16-24px` rhythm); Product Showcase (white or `#f6f6f6` Cloud bg, `36px` radius, `32px` padding; left: `700` `36px` Inkstone heading, `500` `16px` Slate body, pill CTA; right: layered product mockup with `--shadow-xl`)
- other: FAQ Accordion (`#f6f6f6` Cloud bg, `16px` radius, `20px 24px` padding, `500` `16px` Inkstone question, Inkstone chevron right, Slate answer, instant quiet toggle); Layered Product Mockup Cluster (3 overlapping screens: phone front-left, dashboard center-right with `#1AAB8B` line chart, code/JSON back-right; `10-16px` radius, `--shadow-xl`); Stats Display Block (`700` `26-36px` Inkstone figure, muted green delta below, `500` `14-16px` Smoke label above, `24-32px` horizontal gaps); Section Eyebrow (`500` `14-16px`, `0.075em` tracking, uppercase, Inkstone/Smoke); Stat Badge/Tag (`99px` radius, `4px 12px` padding, `500` `14px`, Signal Violet/white active or Cloud/Inkstone neutral)

## SECTIONS
- header: sticky white bg, `64-80px` height, hairline Ash bottom border or none; left: Signal Violet geometric mark + wordmark; center: `500` `16px` Inkstone links with dropdown chevrons; right: Ghost/Primary pill CTA + theme toggle
- hero: centered `700` `72px` Inkstone headline (`1.05` lh, `0.075em` tracking) + `500` `17px` Slate subtext (`1.50` lh); layered 3-screen product mockup cluster below
- features: 3-column grid of Feature Highlight Cards (icon + heading + body)
- how_it_works: 3 steps with numbers/icons, headings, descriptions
- testimonials: quote cards with author name/role
- pricing: 3 tiers with price, feature list, CTA pill
- faq: centered single column (`~720px` max-width) of FAQ Accordion Items
- cta: centered headline + subtext + primary pill button
- footer: full-bleed dark band (`#000000` Obsidian or `#1f1f1f` Inkstone bg, white/Slate text, `48-64px` vertical padding), logo, multi-column nav links (`500` `16px`), legal text, secondary links

## DO / DONT
- do: use `#594ff4` exclusively for primary actions/active states/brand icons; `99px` radius on buttons/tags; `36px` radius + `32px` padding on cards; Inter `500`/`700` only; `0.075em` tracking on uppercase eyebrows and display headlines; `#f6f6f6` Cloud surface tint for card elevation; `--shadow-xl` on floating mockups only; `64px` section / `24px` element gaps
- dont: no extra chromatic colors; no sharp corners (`0-4px`) on cards/images (require `16px+`); no heavy drop shadows on UI elements; no gradients; no serif/slab/display fonts; no body text >16px or headings <26px; no emoji/multicolor icons; no parallax or scroll-triggered effects
