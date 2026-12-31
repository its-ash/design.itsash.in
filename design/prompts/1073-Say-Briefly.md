# THEME: Say Briefly
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: creative agency sketchbook on warm cream paper; flat, ink-driven, text-dominant with ~30% opacity hand-drawn line texture
- brand: invent fictional brand, product, and real English marketing copy; never use "SayBriefly", logo, trademarks, or product names; BEM naming throughout

## TOKENS
- light: `--color-forest-ink:#1a3300` (`--primary`, `--text-primary`, 90% interface weight: text, filled CTAs, links, nav/card borders); `--color-cream-paper:#fcfaf5` (`--secondary`, `--bg-primary`, `--bg-secondary`, yellow-shifted canvas, never pure white); `--color-highlighter-yellow:#ffe95c` (headline keyword marker wash, badge bg, accent fills; never CTA); `--color-pencil-gray:#b6b6b6` (`--border-default` hairlines); `--color-whisper-gray:#f1f1f1` (`--text-secondary` muted helper/labels); `--color-sticky-note-teal:#a8e5e5` (filled action btn, selected nav, focused conversion); `--color-sticky-note-mint:#d5f5c2` (`--text-success`, `--border-success`, filled action btn, selected nav); `--color-sticky-note-blush:#f6d0ff` (sprinkle decorative btn/card fill); `--color-terracotta:#cb5521` (`--text-error`, `--border-error`, decorative card accent)
- dark: invert cream/forest relationship: dark forest-tinted bg with light cream text, preserving structural roles and contrast pairing; `.dark` + `prefers-color-scheme:dark` + `localStorage` toggle
- shape: base 8px; spacing 8,16,24,32,40,48,56,64,80,96,120px (`--spacing-gap:16px`); max-w 1200px; section-gap 64-80px; card-pad 24px; elem-gap 16px; radii: `--radius-sm:6px` (btns), `--radius-md:12px` (cards, 12-16px sticky notes), `--radius-lg:16px` (nav); shadows: `--shadow-sm:rgba(0,0,0,0.05) 0px 1px 2px 0px` (primary CTA), `--shadow-md:rgba(0,0,0,0.1) 0px 1px 3px 0px, rgba(0,0,0,0.1) 0px 1px 2px -1px` (secondary btn hover/active), `--shadow-xl:rgba(255,235,90,0.01) 0px 527px 211px 0px,...` (multi-layer yellow nav glow bleeding past edges); z-index: dropdown 10, modal 100, toast 200
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Bricolage Grotesque','Archivo Black','Mulish',sans-serif` (display >=40px only, 800, positive tracking); `--font-base:'Inter',system-ui,-apple-system,Segoe UI,sans-serif` (300,400,500,600,700); `--font-mono:'Roboto Mono','JetBrains Mono','IBM Plex Mono',monospace` (400, micro-labels/tags/metadata)
- scale: `--text-micro:11px/1.3`; `--text-caption:14px/1.5`; `--text-body-sm:16px/1.5`; `--text-body:18px/1.5`; `--text-body-lg:20px/1.38`; `--text-subheading:28px/1.25`; `--text-heading-sm:40px/1.1`; `--text-heading:55px/1.0` (tracking `2.2px`); `--text-heading-lg:66px/1.0` (tracking `3.3px`); `--text-display:90px/1.0` (tracking `4.5px`)
- icons: Google Material Symbols/Icons; inline arrow glyph (`→`) before Primary CTA label; lightbulb/star icon in hero badge

## COMPONENT OVERRIDES
- btn: Primary CTA `#1a3300` bg, `#fcfaf5` text, Inter 500 16px, pad `19px 40px` (`12px 20px` compact), 6px radius, `--shadow-sm`, `→` prefix; Outline Nav Btn: transparent bg, 1px `#1a3300` border, 6px radius, pad `8px 16px`, Inter 500 14px `#1a3300` ("Log In"); Pastel Accent Btn: Blush/Teal/Mint fill, `#1a3300` text, Inter 500 14-16px, 6px radius
- card: Sticky Note Card: 12-16px radius, 24-28px pad, Mint/Blush/Teal/Terracotta or `#fcfaf5` fill, `#1a3300` text, optional 1px `#1a3300` border, no shadow
- other: Keyword Highlight: rectangular `#ffe95c` wash behind 1-2 headline words (not a border); Decorative Sketches: monoline (1-2px stroke) unfilled imperfect line drawings in `#1a3300`/`#000000` at ~30% opacity

## SECTIONS
- header: floating centered pill container, 16px radius, 1px `#b6b6b6` border, `#fcfaf5` bg, multi-layer yellow `--shadow-xl` glow; left 40x40 `#ffe95c` square with hand-drawn 'lo' monogram in `#1a3300` + Inter 700 20px `#1a3300` wordmark; center Inter 500 14px `#1a3300` links; right "Log In" outline btn + filled primary CTA + theme toggle
- hero: single centered column on `#fcfaf5` (consistent cream canvas, no dark/light band alternation); centered pill badge (`#ffe95c` bg, `#1a3300` 12-14px Inter 500, lightbulb/star icon); Bricolage Grotesque 800 66-90px `#1a3300`, leading 1.0, tracking `0.04-0.05em`, 1-2 words with `#ffe95c` wash; Inter 400 18-20px `#1a3300` subhead (leading 1.5, max-w ~600px); primary CTA stack + Whisper/Pencil Gray 12-14px reassurance ("no credit card required."); ~30% opacity sketch elements
- features: 3 sticky-note cards grid (Mint, Blush, Teal; never two same pastels adjacent); 12-16px radius, 24-28px pad, optional 1px `#1a3300` border, no shadow; Material Icon + Inter 600 24px heading + Inter 400 16px/1.5 body
- how_it_works: 3 steps (horizontal desktop, vertical mobile); number badge, Inter 600/700 heading, Inter 400 16-18px description
- testimonials: 2-3 sticky-note cards; Inter 400 16-18px quote, Inter 600 author, Inter 400 14px muted role/company, Material Icon or initial avatar
- pricing: 3 tiers; highlight 1 recommended (`#ffe95c` accent or `#1a3300` fill); plan name, price, check-icon feature list, CTA (pastel accent btns for secondary, primary CTA for recommended)
- faq: CSS-transition accordion; Inter 600 16-18px questions, Inter 400 16px answers
- cta: centered Bricolage Grotesque display headline, subhead, primary CTA, reassurance caption, `#fcfaf5` canvas with sketches
- footer: `#fcfaf5` bg, 1px `#b6b6b6` top border; secondary link columns, brand logo, nav/legal links, Material Symbols social icons
- extra: Backed-By Logo Strip (below hero CTAs): "Backed by:" Inter 400 12px label + horizontal row of muted gray partner logos at 16-20px height

## DO / DONT
- do: keep page 95% cream + `#1a3300`; set Bricolage Grotesque 800 with `0.04-0.05em` tracking and 1.0 leading; use 6px btn radius & 12-16px card radius; separate layers with fills & 1px borders; set reading copy 18-20px Inter 400/1.5 left-aligned or <=640px
- dont: never use "SayBriefly" or trademarks; never use Bricolage Grotesque <40px or for body/nav/btns; never use `#ffe95c` as CTA bg; never use `#000000` for text (decorative SVG stroke/fill only); never add box-shadows >2px blur (except nav glow & btn lift); never put multiple pastel cards in the same row without cream space; never use product photos, stock imagery, or 3D renders
