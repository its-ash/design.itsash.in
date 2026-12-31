# THEME: Captions
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: sunlit editing desk aesthetic; grain-textured paper-white canvas, frosted floating header, pale-air-blue editor surfaces, charcoal editorial serif headlines, tight creator footage
- brand: fictional product name, wordmark, and English copy; NEVER use "Captions", its logo, trademarks, or product names

## TOKENS
- light: `--color-paper-white:#ffffff` (`#fefefe` where near-white needed); `--color-air-wash:#effbff`; `--color-mist-border:#e8eff2`; `--color-steel-inset:#d0d6d7`; `--color-ash-copy:#7e8486`; `--color-graphite-copy:#434647`; `--color-editorial-ink:#2a2c2d`; `--color-charcoal:#1d1f20`; `--color-prism-cyan:#00d0ff`; `--color-sky-fade:linear-gradient(180deg, #effbff 40%, #a6ecff 100%)`; `--color-cyan-halo:#ccf6ff`
- dark: `.dark` and `@media (prefers-color-scheme: dark)` switch semantic tokens (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`) preserving light/dark contrast pairing
- shape: base 4px (`4,8,12,16,20,24,32,36,40,44,52,60,64,80,100,160px`); section gap `160px`; card pad `20px`; element gap `16px`; radii: `12px` cards/inputs/buttons/prism chips/style thumbs, `20px` images/inner vertical video, `30px` floating header, `40px` pale blue feature media cards, `58px` editor utility buttons, `9999px` pills; shadows: `--shadow-subtle` (`0.5px` inset `#d0d6d7`), `--shadow-md` (`rgba(0,0,0,.05) 0 4px 10px`), `--shadow-xl` (`rgba(190,210,235,.45) 0 0 80px`), `--shadow-subtle-2` (cyan halo inset)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; fine grain/noise filter (CSS SVG filter or pseudo-element) over Paper White and pale-blue backgrounds

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Libre Baskerville` (Exposure serif substitute, `--font-display`) and `Inter` (DenimINK sans substitute, `--font-base`)
- scale: `--text-utility:Inter 500 11px lh 1.45 ls 0.22px`; `--text-caption:Inter 400 13px lh 1.38 ls 0.3px` (footer legal `13px/18px +0.325px`); `--text-editor-label:Inter 500 14px lh 1.71 ls 0.14px`; `--text-nav:Inter 400 16px lh 1.2 ls 0`; `--text-body:Inter 400 16px lh 1.33 ls 0` (feature copy `20.8px` lh Ash Copy); `--text-feature-label:Inter 500 18px lh 1.3 ls 0`; `--text-card-heading:Inter 400 24px lh 1 ls -0.24px`; `--text-feature-heading:Inter 400 32px lh 1 ls 0`; `--text-hero-display:Libre Baskerville 400 48px lh 1.41 ls -0.48px` (`67.68px` lh); `--text-section-display:Libre Baskerville 400 48px lh 1 ls -0.48px`; `--text-display-xl:Libre Baskerville 400 72px lh 1.1 ls 0`
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Outlined Sign-up Pill (Paper White, Charcoal `Inter 500 16px`, `1px` Charcoal border, `9999px` radius, `11px 16px` pad); Dark Ink (Charcoal fill, Paper White text, `12px` radius, `0.5px` inset edge among pale controls); Editor Utility (Paper White, Editorial Ink text, `0.5px #d0d6d7` border, `58px` radius, `11px 12px 11px 16px` pad)
- card: Style Thumbnail (portrait video imagery, `12px` radius, Charcoal border on selected, compact Inter label below, 4-up tight rhythm); Pale Blue Feature Media (`Air Wash`, `20px` side/top pad, `40px` bottom pad, `40px` radius, `20px`-radius vertical video inside, fades to `--color-sky-fade` downward)
- other: Floating Frosted Header (fixed, inset from edges, translucent white, `120px` backdrop blur, `1px #d0d6d7` outline, `30px` radius, logo left, centered `16px` nav with `16px` gaps + ink Material chevron dropdowns, Outlined Sign-up Pill right + theme toggle); Prism Tool Chip (`Air Wash` fill, `12px` radius, Cyan Halo inset, `Prism Cyan` label); Video Upload Workspace (Paper White editor shell on `Air Wash` workspace, `12px` radius, `1px` Mist Border, centered stacked-footage illustration + `14px/500` upload prompt, narrow control strip below with `12px` gaps); Feature Copy Stack (`32px/32px` Charcoal titles, `16px/20.8px` Ash Copy body, `1px` Mist Border between stacked points)

## SECTIONS
- header: Floating Frosted Header + theme toggle
- hero: grain-textured Paper White canvas; centered 2-line `Libre Baskerville 48px/67.68px -0.48px` Editorial Ink headline above Video Upload Workspace (`Air Wash`, `12px` radius) + 4-up Style Thumbnail Cards
- features: 3 flat bordered/inset `12px`-radius cards (`Air Wash` or white) with Material Symbol, title, body; Pale Blue Feature Media Cards + Feature Copy Stack
- how_it_works: 3 steps (numbered markers, titles, descriptions)
- testimonials: quote cards (avatar, name, role)
- pricing: 3 tiers (outlined/standard, highlighted, Dark Ink)
- faq: full-width Paper White rows, `1px` Mist Border bottom rule, Charcoal `Inter 400` question, right-aligned small ink plus, spacious, no shadow or filled hover
- cta: centered headline + button on Paper White or Air Wash band
- footer: Paper White dense link columns (Charcoal links) + legal row (`Ash Copy 13px/18px +0.325px` tracking)

## DO / DONT
- do: apply subtle grain/noise texture over Paper White and pale-blue backgrounds; restrict Prism Cyan to product-editing chips; keep FAQ rows flat with bottom Mist Border only; ask user before inserting extra HTML wrappers/tags or adding unrequested popup/validation JS
- dont: never leave surfaces sterile without grain; never add shadows or filled hover to FAQ rows; never silently insert unrequested HTML tags or real "Captions" brand/trademarks
