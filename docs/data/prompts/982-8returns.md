# THEME: 8returns
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp Steel Mist SaaS canvas paired with deep-ocean dark bands, electric lime primary CTAs, cobalt iris tags, and shadowless white cards
- brand: invent fictional SaaS/returns-management brand, product, logo, and English copy; never use "8returns", its logo, trademarks, or product names; BEM naming

## TOKENS
- light: canvas `--bg-primary:#eef0f2` (Steel Mist, never `#ffffff`); cards `--bg-secondary:#ffffff` (`#fefefe` for near-white needs); `--text-primary:#051923`; `--text-secondary:#525252`; `--text-tertiary:#a1a1aa`; `--border-default:#e0e0e0`; `--border-strong:#051923`; `--primary:#cfff69` (`--accent-lime`); `--secondary:#6289ff` (`--accent-cobalt`); `--text-success`; `--text-error`
- dark: `--bg-dark:#051923` (hero/dark bands); `--bg-dark-card:#004853`; `--text-on-dark:#ffffff`; `--border-on-dark:#ffffff`; `--border-hero-frame:#1e3039`; gradients (never on text, primary CTAs, or multi-component spans): dark teal radial `radial-gradient(80% 80%, rgb(0,102,112) 0%, rgb(0,72,83) 50%, rgb(0,56,64) 100%)` on dark hero; navy diagonal `linear-gradient(135deg, rgb(5,25,35) 0%, rgb(10,42,56) 100%)` on dark cards; cobalt diagonal `linear-gradient(135deg, rgb(98,137,255) 0%, rgb(74,111,224) 100%)` on cobalt accents
- shape: `--radius-tag:6px`; `--radius-input:12px`; `--radius-card:16px`; `--radius-hero-frame:24px`; `--radius-pill:32px`; `--shadow-xl:rgba(0,0,0,0.25) 0px 25px 50px -12px`; `--shadow-subtle:rgba(0,0,0,0.07) 0px 1px 2px 0px`; `--shadow-subtle-2:rgba(0,0,0,0.1) 0px 1px 3px 0px, rgba(0,0,0,0.06) 0px 1px 2px 0px`; 4px spacing base (`--spacing-4` to `--spacing-160`: 4,8,12,16,20,24,32,40,48,64,80,96,120,128,160); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Google Fonts substitute for roobert); weights 400, 500, 600, 700; single font family only
- scale: sizes 10,11,13,14,16,18,20,22,26,48,56,60,64px; lh 1.07-1.63; positive tracking 0.0050em-0.0360em (strongest at small sizes); tokens: caption 11px/1.5/0.31px, body 16px/1.56/0.58px, body-lg 18px/1.5/0.58px, subheading 20px/1.45/0.1px, heading-sm 26px/1.27/0.1px, heading 48px/1.16/0.1px, heading-lg 56px/1.12/0.1px, display 64px/1.07/0.1px
- icons: Google Material Symbols/Icons; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary CTA (`#cfff69` fill, `#051923` text, 32px pill radius, 12px/24px padding, 600 14px, max 1 per viewport); ghost outline (transparent bg, `1px solid #ffffff` on dark / `#051923` on light, matching text, 32px radius, 12px/20px padding)
- card: feature card (`#ffffff` bg, 16px radius, `1px solid #e0e0e0`, 32px padding, no shadow); testimonial card (full-bleed photo, 16px radius, no border, overlaid bottom-left 700 48-60px white stat + 400 14px white caption, white brand logo top-left); product return item card (`#ffffff`, 12px radius, `1px solid #eef0f2`, 16px padding, left 48px square thumb 8px radius, middle 500 14px name + 400 12px `#525252` variant, right 600 14px price, status dot indicator above)
- other: tab nav item (500 14px, inactive `#051923` ~60% opacity, active `#051923` with 2px `#cfff69` underline, slightly bolder); section pill tab (inactive transparent `#525252` 500 14px, active `#051923` bg `#ffffff` text 24px pill radius 8px/20px padding, 8px gap); highlight chip/tag (`#6289ff` ~15% opacity bg or solid `#6289ff` white text, 6px radius, 4px/10px padding, 500 12px); inputs 12px radius

## SECTIONS
- header: transparent on hero; logo 700 18px white; nav links (Platform, Pricing, Integrations, Resources, Company) 400 14px white with dropdown chevrons; right: 'Log in' plain white text + 'Book a demo' ghost outline button
- hero: full-bleed `#051923` (or dark teal radial); centered stack: 56px 600 `#ffffff` lh 1.12 headline, 18px 400 `#ffffff` 70% opacity subtitle, `#cfff69` pill CTA; below: product demo frame (24px radius, `1px solid #1e3039`, `--shadow-xl`, white return-portal mockup over muted landscape painting)
- extra: full-bleed `#051923` dark section tab bar below hero (16px vertical padding, inline module tabs with 2px `#cfff69` underline); brand logo strip on white centered max-width (monochrome `#051923` at 50-60% opacity, ~120px wide each, no dividers/animation)
- features: 3 feature cards in grid on `#eef0f2` canvas; heading + body + small product UI mockup
- how_it_works: 3 numbered steps, centered text stack, Material Symbols icons + descriptions
- testimonials: horizontal carousel with left/right arrow controls; full-bleed photo testimonial cards with large stat overlay + brand logo
- pricing: 3 tiers with feature lists, price, CTA; highlight recommended tier
- faq: accordion Q&A with CSS transitions
- cta: dark `#051923` band with headline + `#cfff69` CTA button
- footer: secondary links, logo, copyright on `#eef0f2` or `#051923`

## DO / DONT
- do: use `#eef0f2` Steel Mist canvas; cap lime primary CTA at 1 per viewport; pair light/dark contrast strictly; keep consistent radius per component type
- dont: no pure `#000000` anywhere; no pure `#ffffff` as page background; no shadows on feature cards; no mixing radius within a component type; no second font family; no `#cfff69` or `#6289ff` on white canvas without dark canvas behind; no multiple vivid accents together
