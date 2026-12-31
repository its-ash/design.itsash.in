# THEME: OpenServ
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Crisp pure-white editorial-tech aesthetic; delicate 300-weight serif editorial display headlines paired with 400-weight functional neo-grotesque UI; subtle tint-wash sparkles; flat border-defined cards with vivid signal-violet CTAs and neon mint closing stripes.
- brand: Invent a fictional brand name, product, and all English copy; NEVER use "OpenServ", its logo, trademarks, or product names anywhere.

## TOKENS
- light: `--color-pure-white:#ffffff` (canvas exception per reference, card surface, button text on violet); `--color-ink-black:#000000` (primary text, headings, hairlines, footer ink); `--color-signal-violet:#5f79ff` (primary CTA, active nav, icon accent, focused border); `--color-mint-pulse:#01fe93` (success, highlights, closing stripe); `--color-fog-gray:#f5f5f5` (card lift, subtle blocks, card border); `--color-mist-gray:#a6a6a6` (muted nav, secondary borders, placeholders); `--color-ash-gray:#4d4d4d` (secondary body text); `--color-smoke-gray:#9c9c9c` (tertiary borders, disabled outlines); `--color-slate-gray:#707070` (helper text, metadata); `--color-tint-wash:#d9defc` (subtle violet surface, sparkles at 10-20% opacity).
- dark: Define dark tokens under `@media (prefers-color-scheme: dark)` and/or `.dark` preserving light/dark contrast pairing.
- shape: Radius 16px (nav, cards, images), 100px (badges, buttons), 12px (inputs); `--shadow-xl:0px 0px 48px 0px rgba(0,0,0,0.1)` (floating nav ONLY; cards flat, zero shadows); 4px base scale `4,8,12,16,20,24,28,32,40,48,60,64,80,120px` (`--spacing-*`); max-width 1200px, section gap 80px, card pad 24px, element gap 10-20px.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: `--font-os-studio-grotesk` (subs: Inter, Manrope, DM Sans; weight 400 only, 12-72px, tracking -0.02em to -0.017em at 20-24px); `--font-os-chronik` (subs: Cormorant Garamond Light, Playfair Display Light, EB Garamond Light; weight 300 only, 18/24/34/72px, tracking -0.020em at 72px, -0.015em at 24-34px); `--font-sans-serif` (12px sans, 400, lh 1.2); OpenType `"blwf" on, "cv03" on, "cv04" on, "cv09" on, "cv11" on` on primary fonts; bind `--font-base`.
- scale: `--text-caption:12px/1.2`; `--text-body:15px/1.4`; `--text-subheading:20px/1.25`; `--text-heading-sm:24px/1.2`; `--text-heading:30px/1.18`; `--text-heading-lg:40px/1.1`; `--text-display:72px/0.9/-1.44px`.
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Violet Pill CTA (`#5f79ff` fill, `#ffffff` grotesque 15px text, 100px radius, pad 10px 20px, trailing arrow glyph); Ghost Nav Link (text-only grotesque 15px `#000000`, 8px horiz pad, no underline/fill, hover `#5f79ff`); Expand Button (circular 40px, 1px `#a6a6a6` border, `#ffffff` fill, thin `+` `#000000`).
- card: Content Card (`#ffffff` bg, 1px `#f5f5f5`/`#a6a6a6` border, 16px radius, 24px pad, zero shadow; `#5f79ff` caption header, grotesque 20-24px `#000000` title, 15px `#4d4d4d` body; footer: left violet pill CTA + right 40px circular expand `+` button); Highlight Card (same, except top half is full-bleed 0-pad 16px-radius `#0a0a0a` image area with green-teal neural network graph in mint/violet at 60% opacity, bottom half 24px pad).
- other: Logo Lockup (black circular concentric ring icon + grotesque 400 `#000000` 15px wordmark, 8px gap); Decorative Sparkles (4-pointed stars + small circles in `#d9defc` at 10-20% opacity scattered asymmetrically around display text).

## SECTIONS
- header: Floating Nav Bar (`#ffffff` pill, 16px radius, centered, 24px top margin, `--shadow-xl`; left logo lockup, center 15px black links with 16px gaps, right violet pill CTA).
- hero: Centered Editorial Headline Block on `#ffffff` (serif 300 at 72px `#000000`, lh 0.9, ls -1.44px; grotesque 18-20px `#4d4d4d` subtitle with 16-20px gap) + `#d9defc` decorative sparkles + violet pill CTA.
- features: 3 Content/Highlight Cards in a row, 20px gaps.
- how_it_works: 3 steps matching editorial serif + functional grotesque pairing.
- testimonials: Flat 16px-radius cards with 1px `#f5f5f5`/`#a6a6a6` borders.
- pricing: 3 tiers with flat 16px cards and 100px pill CTAs.
- faq: Accordion Q&A with subtle mist/fog borders.
- cta: Centered editorial block + violet pill CTA.
- footer: Secondary links in `#000000` ink typography.
- extra: Section Divider Stripes (2-4px tall full-bleed band segmented into `#01fe93` mint, `#5f79ff` violet, `#000000` black) used exclusively as closing bands.

## DO / DONT
- do: Keep `#ffffff` canvas per reference; use serif 300 exclusively for editorial moments and grotesque 400 for all functional UI; restrict `--shadow-xl` to floating nav; reserve 100px pills for buttons/badges; use mint-violet-black stripe only as closing bands.
- dont: No shadows on cards; no font weights outside serif 300 and grotesque 400; no real "OpenServ" branding; no mint-violet-black stripe as mid-card decoration or primary fill.
