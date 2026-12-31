# THEME: Chat for impact
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm, healthcare-optimistic visual system on full-bleed lavender canvas with deep canopy-green hero/footer bands, pastel rotating feature cards, single coral CTA accent, documentary human portraits, and WhatsApp-style chat mockups.
- brand: Fictional brand name, product, and English copy; never use "Chat for impact", real brand names, logos, or trademarks.

## TOKENS
- light: `--color-canopy-green:#0a3922` (`--secondary`); `--color-coral-pulse:#ff643b` (`--primary`, `--text-error`, `--border-error`); `--color-indigo-bloom:#460095`; `--color-leaf-bright:#1dbf73` (`--text-success`, `--border-success`); `--color-deep-teal:#003642`; `--color-orchid-tint:#f3b3fe`; `--color-sky-signal:#00b4dc`; `--color-aubergine:#47264c`; `--color-ink-black:#000000` (`--text-primary`); `--color-paper-white:#ffffff` (`--bg-secondary`; use `#fefefe` where near-white needed); `--color-ash:#a6a6a6`; `--color-slate:#7a7a7a`; `--color-graphite:#3d3d3d` (`--text-secondary`); `--color-charcoal:#333333`; `--color-frost-gray:#e0e0e0` (`--border-default`); `--color-cloud-gray:#f2f2f2`; `--color-lavender-mist:#eee2ff` (`--bg-primary`); `--color-mint-wash:#d2f2e3`; `--color-sky-wash:#ccf0f8`; `--color-sage-wash:#e4f7ee`; `--color-lilac-wash:#fdf0ff`; `--color-peach-wash:#ffede8`; `--color-cream:#faf7e8`; `--color-sand:#f4ece9`; chat mockups use white incoming, `#dcf8c6` outgoing, `#1dbf73` sender names.
- dark: Under `@media (prefers-color-scheme: dark)` and `.dark`: invert canvas to deep dark (`#0a1a12` / `#1a1a2e` range), cards `#1a2a1f`, text `#f5f5f5`/`#e0e0e0`, borders `#2a3a2f`; keep `#ff643b` and `#1dbf73` readable.
- shape: `--radius-sm:8px`, `--radius-md:16px`, `--radius-lg:24px`, button `40px`, tag `9999px`; `--shadow-sm:rgba(0,0,0,0.05) 0px 1px 1px 0px` (sparingly on form-field separation only); `--spacing-4:4px..--spacing-120:120px` (4,8,12,16,20,24,32,40,48,56,64,80,120), `--spacing-gap:8px`; max-width `~1280px` centered, `64px` section gaps, `~80px` desktop horizontal pad; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:ease`; card hover `translateY(-2px)`; active `scale(0.97)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"DM Sans", sans-serif` (weights 400, 500, 600, 700; single-family system; `font-feature-settings:"ss03"` on every instance).
- scale: `--text-caption:12px`, `--text-body-sm:14px`, `--text-body:16px`, `--text-body-lg:18px`, `--text-subheading:20px`, `--text-heading-sm:24px`, `--text-heading:32px`, `--text-heading-lg:48px`, `--text-display:72px`, `--text-display-xl:116px`; tracking `-0.028em` at display (>=52px), `-0.019em` at 32-48px, normal at body; hero/section openers 69-116px.
- icons: Google Material Symbols/Icons; monochrome outlined/flat-filled in `#0a3922` or `#000000` at `20-24px`.

## COMPONENT OVERRIDES
- btn: Coral Filled CTA: `#ff643b` bg, white 16px 600 text, `12px 24px` pad, `40px` radius, no border/shadow; always paired beside Ghost Outline (`transparent` bg, `1px solid #ffffff` on dark hero or `#000000` on light, 16px 500, `12px 24px` pad, `40px` radius). Outline Nav Button: white bg, `1px solid #000000`, 14px 500, `8px 20px` pad, `40px` radius.
- card: Pastel Feature Card: bg cycling `#d2f2e3`, `#e4f7ee`, `#ccf0f8`, `#faf7e8`, `#fdf0ff`, `#ffede8`; `32px` pad, `24px` radius, no border/shadow; headline 32px 700 `#0a3922` or `#003642`, body 16px `#3d3d3d`. White Product Card: white bg, `24px` pad, `16px` radius, optional `1px #e0e0e0` hairline.
- other: Pill Tag Chip: section pastel bg, 12px 600, `4px 12px` pad, `9999px` radius, dark heading text. Checklist Feature Item: `24px` filled icon left, 20px 500 `#0a3922` label, `8px` gap, `16px` vertical spacing; active item in `#eee2ff` block `16px` radius. Sticky Bottom Notification: fixed bottom-right `24px`, `#0a3922` bg, `16px 20px` pad, `16px` radius, 16px 600 white title, 14px 400 `#d2f2e3` subtitle, inline monospaced countdown (`24d/5h/1m/45s`), `#faf7e8` cream mini-button, close X top-right.

## SECTIONS
- header: Sticky full-width white bar, `32px` vertical pad, no shadow; left logo, center links (Product, Community, Resources, Pricing at 14px 500 `#0a3922`), right EN selector + Log in + outlined Book a Call.
- hero: Full-bleed `#0a3922` canopy green, `80px+` vertical pad; left `69-80px` 500 white headline with highlighted word in `#1dbf73`, `18px` `#d2f2e3` body, coral CTA + ghost button; right overlapping WhatsApp phone mockup + documentary healthcare worker portrait, no card chrome.
- features: White band; 3 Pastel Feature Cards in responsive grid.
- how_it_works: Lavender `#eee2ff` toolkit band; 3 steps using Checklist Feature Items or numbered cards + overlapping product mockups.
- testimonials: Cards with quote, name, role + documentary portraits.
- pricing: 3 tiers with feature lists and CTA buttons.
- faq: Accordion-style questions.
- cta: Dark `#0a3922` band with headline + coral button.
- footer: Secondary links.
- extra: Logo Strip partner band (centered monochrome `#3d3d3d` logos, `~24px` height, `48px` gap, `12px` 500 `#a6a6a6` label above) after hero; Sticky Bottom Notification fixed overlay across all sections.

## DO / DONT
- do: Use DM Sans at all sizes with `"ss03"`; rotate pastel fills on feature cards; reserve `#ff643b` solely for primary CTAs and pair every coral button with a ghost outline button; set radii `40px` buttons, `24px` feature cards, `16px` product/notification cards, `9999px` chips; if editing existing markup, preserve existing DOM and omit form/modal JS unless asked.
- dont: No box-shadow elevation; no second typeface; no `#ff643b` on non-CTA elements; no `#000000` fill on dark green or lavender backgrounds; no sharp `0-2px` corners on feature cards/buttons; no >1 vivid accent per section; no body text <14px or gray-on-gray contrast; no abstract gradients, 3D renders, or decorative illustrations.
