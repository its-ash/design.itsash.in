# THEME: Alveos One
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 0%-chromatic minimalist hardware editorial; warm linen canvas, bone white cards, nightshade ink, subtle warm spotlight hero, photography-only
- brand: invent fictional brand, product name, and English copy; never use "Alveos One", its logo, trademarks, or product names

## TOKENS
- light: `--color-linen-canvas:#fcf9f7` (`--bg-primary`); `--color-bone-white:#fefefe` (`--bg-secondary`); `--color-graphite-ink:#000000` (`--text-primary`); `--color-nightshade-black:#05060b` (`--primary`); `--color-deep-harbor:#030f1c`; `--color-charcoal-slate:#1d1d1d` (`--secondary`, `--text-secondary`, `--border-strong`); `--color-iron-grey:#262628`; `--color-obsidian:#111112`; `--color-stone-grey:#575757` (`--text-muted`); `--color-ash:#717171`; `--color-pebble:#989695`; `--color-concrete:#a5a5a5`; `--color-dove:#bababa`; `--color-clay-shadow:#d1cfcd` (`--border-default`); `--color-haze:#ecedef`; `--text-success:#2e7d32`; `--text-error:#c62828`; `--border-error:var(--color-text-error)`; `--border-success:var(--color-text-success)`; `--color-spotlight-gradient:radial-gradient(50% 95% at 50% 108.6%, rgb(252, 249, 247) 0%, rgb(168, 156, 138) 100%)`
- dark: canvas `#0a0a0b`, cards `#141416`, text near-white; enforce light-bg/dark-text and dark-bg/light-text contrast pairing
- shape: `--radius-sm:12px` (buttons), `--radius-md:25px` (image/feature/photo cards), `--radius-lg:100px` (pills); `--shadow-sm:rgba(0,0,0,0.06) 0px 1px 5px 0px`; `--shadow-md:rgba(0,0,0,0.05) 0px 2px 10px 0px`; `--shadow-xl:rgba(0,0,0,0.08) 0px 8px 30px 0px, rgba(0,0,0,0.05) 0px 2px 8px 0px`; `--spacing-gap:10px`; spacing scale `--spacing-5`..`--spacing-150` (5,7,8,9,10,14,15,20,24,25,26,30,32,50,80,150 px); max-width 1200px, section gap 80px, card pad 24px, element gap 10px
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Hanken Grotesk','Inter',system-ui,sans-serif`; Google Fonts `Hanken Grotesk` (400,500,600,700) with OpenType `"blwf" on, "cv03" on, "cv04" on, "cv09" on, "cv11" on`; `Inter` (400) fallback; `--font-mono:'SF Mono',ui-monospace,monospace`
- scale: `--text-micro:10px`, `--text-caption:12px`, `--text-body-sm:16px`, `--text-body:18px`, `--text-body-lg:20px`, `--text-subheading:24px`, `--text-heading-sm:28px`, `--text-heading:36px`, `--text-heading-lg:38px`, `--text-display:52px`; `letter-spacing:0.4440em` on 10-12px all-caps labels
- icons: Google Material Symbols/Icons only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary Pre-Order CTA `--color-nightshade-black` fill, `--color-bone-white` text, Hanken Grotesk 16px/500, pad `10px 20px`, `12px` radius, no border/shadow; Outlined Secondary transparent/`--color-bone-white` bg, 1px `--color-charcoal-slate` or `--color-stone-grey` border, matching dark text, 16px/500, `10px 20px`, `12px` radius
- card: Image Feature Card full-bleed photo (`25px` radius, ~3:4 aspect, `--shadow-md`), dark gradient overlay (transparent top to near-black bottom), white headline 28-36px/600 + white body 18px/400 bottom-left with `24px` pad; Two-Column Grid (2xN) ~20px gutter on Bone White or Linen Canvas
- other: Pill Eyebrow Label `--color-bone-white` bg, `--color-iron-grey` text, 1px `--color-clay-shadow` border, 12px/500, pad `7px 14px`, `100px` radius, optional `--shadow-sm`

## SECTIONS
- header: sticky, transparent over hero, linen-toned over content, ~20px v-pad, 40px side gutter, no border; left fictional wordmark 18px/500; center 4 nav links 16px/400; right Pre-Order CTA + theme toggle
- hero: full-viewport `--color-spotlight-gradient`; vertically centered single stack (no horizontal split, dominant breathing room): pill label -> 52px Graphite Ink display headline -> 18px Charcoal Slate subtext (max-w 560px) -> product device image in lower third
- features: 3 Image Feature Cards (or Bone White content cards); all imagery photographic only (no illustrations, 3D renders, abstract graphics)
- how_it_works: 3 steps with numbered indicators in flex row (stacks on mobile)
- testimonials: centered or 2-col cards with quote, author name, role
- pricing: 3 tiers with feature list and CTA; middle tier emphasized via border or shadow
- faq: CSS-animated `<details>`/`<summary>` accordion
- cta: centered Final CTA band with headline, subtext, primary button
- footer: `--color-nightshade-black` bg, Bone White text/borders at reduced opacity, `40-60px` v-pad, secondary nav, legal copy, utility links in 12-14px Hanken Grotesk 400
- extra: Press Logos Bar centered on Linen Canvas or Bone White: `'AS SEEN ON'` 12px/500 `0.4440em` tracking flanked by 1px Charcoal Slate lines (~120px each side); 5 flat black monochrome press logos (24-32px tall, or text placeholders) in Graphite Ink; below `'AND OVER 500 NEWS SITES'` tracked-out caps + 9px SF Mono `'Verified by BrandPush.co'`

## DO / DONT
- do: `25px` radius on all image/feature/photo cards; Nightshade Black primary CTA (`12px` radius, white text); Linen Canvas page bg with Bone White raised cards; Hanken Grotesk with OpenType features; `0.4440em` tracking on 10-12px all-caps labels; warm radial gradient hero only; near-invisible shadows (0.05-0.08 opacity, low blur)
- dont: any chromatic color (no blue/green/red CTAs); 0px/4px radii on feature cards; heavy or layered shadows; multiple gradients; geometric/condensed display font paired with Hanken Grotesk; center-aligned long body paragraphs (left-align body, center only headlines/hero copy/single-line metadata)
