# THEME: Workflow (Editorial Manuscript)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light editorial-manuscript aesthetic; white paper canvas, whisper-weight serif headlines, near-monochrome palette, single dusty-sage accent (`#547e69`), generous whitespace
- brand: fictional brand/product in English; never use "Workflow", its logo, trademarks, or product names; realistic fictional copy

## TOKENS
- light: `--color-ink-black:#1a1a1a` (primary text/icon strokes/borders/nav); `--color-paper-white:#ffffff` (page canvas per spec; use `#fefefe` for generic near-white surfaces); `--color-graphite:#6a6a6a` (secondary text/helper/muted borders); `--color-warm-charcoal:#4d3f32` (warm text/borders); `--color-fog:#f6f6f6` (subtle section bg/btn hover/nav border/badges); `--color-linen:#ececec` (card tint/secondary panels); `--color-hairline:#e3e3e3` (dividers/soft borders); `--color-pebble:#8d8d8d` (tertiary icon strokes); `--color-sage:#547e69` (outline accent for tags/dividers/active tab underlines/focus edges); `--color-mint-wash:#f1fcf6` (semantically positive status only)
- dark: invert via `.dark` + `@media (prefers-color-scheme: dark)` + `localStorage` toggle preserving contrast pairing
- shape: base 4px, comfortable density; spacing `4,8,12,16,20,24,32,40,44,48,56,72,80,100,104,164`; `--page-max-width:1080px`; section gap 80px; card pad 24px; element gap 16px; radii: badges 4px, buttons 8px, cards/images 12px, pills 9999px; shadows: sm `rgba(0,0,0,0.06) 0px 2px 6px 0px`, stacked `rgba(0,0,0,0.03)` layers (elevation under rgba 0.06)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-crimson-pro:'Crimson Pro'` (wt 300 for all headlines/section titles); `--font-inter:'Inter'` (wt 400 body/UI, wt 500 button labels & active nav emphasis only); `--font-georgia:'Georgia'` (wt 400, 13px, inline editorial body in article-preview blocks only)
- scale: caption 11px/1.4; body-lg 16px/1.5; heading-sm 26px/1.00; heading 32px/1.00
- icons: Google Material Symbols; Sage `#547e69` reaction/functional icon tints

## COMPONENT OVERRIDES
- btn: Primary CTA is ghost text btn (Ink Black Inter 500, no fill, no border, arrow glyph); Secondary is outlined (white fill, `1px solid #1a1a1a`, 8px radius); Approve action is outlined Sage pill (`1px solid #547e69`, 9999px radius, 6px 12px pad); zero filled colored CTAs
- card: Feature Card has white surface, no border, subtle multi-layer `rgba(0,0,0,0.03)` shadow stack, 12px radius, 24px pad, title Crimson Pro 300 26px Ink Black, body Inter 400 15px Graphite, optional nested preview panel
- other: Pill Badge (Fog `#f6f6f6` bg, Graphite 12-13px Inter 400, 4px radius, 4px 8px pad); Sage Status Pill (white fill, 1px Sage border, Sage 13px Inter 500, 9999px radius); Tabs (no bg, Inter 400 14px, 24px gap, 16px h / 8px v pad; active Ink Black + 2px Sage underline; inactive Graphite); Product Preview Panel (white, 8px radius, `1px solid #e3e3e3`, optional soft shadow, browser-chrome bar with traffic-light dots + Inter 12px tab labels); Comment Thread Panel (white, 1px Hairline border, 8px radius, 16px pad, 24px circular avatar, Inter 400 13-14px, Sage reaction row); Walkthrough Video Card (white 48px circular avatar thumb, 1px Hairline border, centered on Fog panel, duration badge Inter 500 12px Ink Black on white 4px-radius pill inside Feature Card); Share/Approve Action Row ('Share' ghost Inter 500 14px Ink Black + outlined Sage pill 'Approve' 9999px radius)

## SECTIONS
- header: white bg, `1px solid #f6f6f6` bottom border; wordmark Inter 500 16px Ink Black; flat horizontal nav Inter 400 14px Ink Black, 16px gap, no dropdowns
- hero: 1080px centered column on full-width white canvas (no sidebars or asymmetric comps); Crimson Pro 300 headline -> supporting paragraph -> ghost CTA -> tab bar -> product preview panel
- features: 3 cards in 2x2-ish grid with 80px gaps, hosting nested preview/video/comment/share-approve panels
- how_it_works: 3 steps in centered 1080px column, 80px section gap
- testimonials: centered 1080px editorial section
- pricing: 3 tiers in centered 1080px column
- faq: accordion in centered 1080px column
- cta: centered final CTA (ghost/outlined buttons only)
- footer: white section with secondary links, 1080px centered
- extra: Trust Logo Grid: centered title Inter 400 14px Graphite + 5-column grid of monochrome brand wordmarks in Warm Charcoal `#4d3f32` / Graphite `#6a6a6a`, equal sizing/spacing

## DO / DONT
- do: set every headline in Crimson Pro 300; Inter 400 body/UI & 500 only for buttons/active nav; surfaces Paper White/Fog/Linen (Mint Wash only for positive status); Sage only for active underlines, approval pills, functional icon accents; strict radii (4px badges, 8px buttons, 12px cards/images, 9999px pills); `1px` hairline separation (`#e3e3e3`/`#f6f6f6`), shadow only on product preview card; 1080px centered column with 80px gaps
- dont: filled colored CTAs; new hues; bold/semibold serif or sans headlines; large drop shadows or colored glows (elevation >= rgba 0.06); 0px or 16px+ card radius; color for decorative shapes/washes; Georgia outside inline editorial article-preview blocks
