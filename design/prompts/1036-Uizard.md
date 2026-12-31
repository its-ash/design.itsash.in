# THEME: Uizard (Violet Aurora over Obsidian)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: violet aurora over obsidian; near-black canvases, single charged violet accent (`#a881fe`), achromatic UI, architectural hairline borders, signature violet outer-glow on primary CTA
- brand: fictional AI design SaaS in English; never use "Uizard", its logos, trademarks, or product names; realistic copy only (no lorem ipsum)

## TOKENS
- light: dark-first system; light fills (`#ffffff`, `#f5f5f5` surfaces) forbidden except white text & generation prompt input fill; keep theme toggle + `.dark` + `prefers-color-scheme` per `common.md`
- dark: `--color-violet-glow:#a881fe` (primary fill/accent/hero glow origin/logo mark, `--primary`); `--color-deep-iris:linear-gradient(0deg,rgb(100,25,255),rgb(168,129,254))`; `--color-soft-lilac:linear-gradient(189.47deg,rgb(204,178,255) 4.76%,rgb(100,25,255) 92.85%)`; `--color-signal-blue:#1e90ff` (nav signup/selected nav/conversion, `--secondary`); `--color-obsidian:#0b0b0b` (page canvas/cards, `--bg-primary`); `--color-void-black:#000000` (deepest tier/shadow base, `--bg-secondary`); `--color-graphite:#2e2e2e` (card borders, `--border-default`); `--color-carbon:#212121` (secondary borders/dividers); `--color-slate:#525252` (muted border accent); `--color-frost:#f5f5f5` (primary text, `--text-primary`); `--color-pure-white:#ffffff` (headlines/prompt input fill); `--color-pewter:#aeaeae` (muted body/metadata, `--text-secondary`); `--text-success:#22c55e`; `--text-error:#ef4444`
- shape: base 4px; `--spacing-4..64,120`; `--page-max-width:1200px`; `--section-gap:80px`; `--card-padding:24px`; `--element-gap:12px`; `--spacing-gap:12px`; `--radius-sm:8px` (inputs/sec btn); `--radius-md:12px` (primary btn); `--radius-lg:16px` (cards); pills `9999px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.3)`; `--shadow-md:rgba(168,129,254,0.64) 0px 2px 12px 0px,rgb(168,129,254) 0px 1px 1px 0px inset` (primary CTA only); `--shadow-xl:rgba(3,3,3,0.12) 0px 12px 30px -4px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Satoshi','Inter',sans-serif` (Google Fonts Inter as Satoshi substitute); `--font-display:'Clash Display','Space Grotesk',sans-serif` (Google Fonts Clash Display as Clash Grotesk substitute, 72px hero headline only)
- scale: `--text-caption:12px` (lh 1.38, ls -0.3px); `--text-body-sm:14px` (lh 1.43, ls -0.154px); `--text-body:16px` (lh 1.4, ls -0.128px); `--text-subheading:18px` (lh 1.33, ls -0.126px); `--text-heading-sm:20px` (lh 1.29, ls -0.12px); `--text-heading:24px` (lh 1.25, ls -0.12px); `--text-heading-lg:40px` (lh 1.2, ls -1px); `--text-display:72px` (lh 1, ls -0.576px)
- icons: Google Material Symbols; violet 4-point sparkle for AI indicators; Pewter social platform glyphs (Twitter/Instagram)

## COMPONENT OVERRIDES
- btn: Primary CTA (`#a881fe` fill, `#ffffff`, Satoshi 16px/540, 12px radius, 12px 24px pad, `--shadow-md` glow; primary generation action only); Secondary CTA (`#1e90ff` fill, `#ffffff`, Satoshi 14px/540, 8px radius, 8px 16px pad; nav signup only); Ghost Nav Link (transparent, Frost `#f5f5f5`, Satoshi 14px/480, 8px h-pad; "AI Design" carries violet sparkle icon)
- card: Obsidian `#0b0b0b` fill, `1px solid #2e2e2e`, 16px radius, 24px pad, 12px element gap; Testimonial Card adds 40px circular avatar, handle Satoshi 14px/560 Frost, body Satoshi 14px/400 Frost, top-right Pewter social icon
- other: Generation Prompt Bar composite capsule (white `#ffffff` input, 8px radius, ~56px height, gray placeholder Satoshi 16px/400, attached right-side violet Generate btn 12px radius with glow, white-to-violet capsule)

## SECTIONS
- header: Obsidian `#0b0b0b`, ~64px height, 1200px max-width centered, no border-bottom; left white wordmark + violet sparkle; center nav Satoshi 14px/480 Frost with 32px gap; right Signal Blue "Sign up for free" btn
- hero: full-width Obsidian canvas with pure-CSS radial gradient bloom (`rgb(204,178,255)` -> `rgb(100,25,255)` at `72.97% 270%`; no hero photos/illustrations/screenshots); centered 72px Clash Display wt 540 Pure White headline; 18px Satoshi 400 Pewter subhead max-width 600px; 56px prompt composite bar below
- features: 3-col card grid (Obsidian, 1px Graphite, 16px radius, 24px pad, 12px gap); Material Icon in Violet Glow, title Satoshi 20px/560 Frost, body Satoshi 14px/400 Pewter
- how_it_works: 3-col layout, 80px section gap above; violet circle numbered badge with white number, title Satoshi 20px/560 Frost, desc Satoshi 14px/400 Pewter
- testimonials: 3-col masonry grid (varying heights, generous gutters) using Testimonial Card spec
- pricing: 3-col card grid (16px radius, 1px Graphite); middle tier highlighted with violet border/glow; name Satoshi 20px/560 Frost, price Satoshi 40px/640 Frost, check-icon feature list Satoshi 14px/400 Pewter, CTA btn
- faq: accordion; question Satoshi 16px/540 Frost, answer Satoshi 14px/400 Pewter, Material Icon expand glyph
- cta: centered Obsidian canvas + subtle violet radial bloom; 40px Satoshi 560 Frost headline, 18px Pewter subhead, primary violet CTA with glow
- footer: Obsidian bg, no border-top; logo left, 4 cols (Product, Company, Resources, Legal) Satoshi 14px/400 Pewter; bottom copyright Satoshi 12px/400 Pewter
- extra: Trust Logo Strip below hero: full-width band, Satoshi 14px/400 caption "Trusted by individuals and teams at the world's boldest companies", evenly spaced monochrome Frost wordmarks at ~30% opacity

## DO / DONT
- do: `#a881fe` exclusively on primary generation action, sparkle icons, hero glow origin; violet outer-glow on primary CTA only; `1px #2e2e2e` card borders, 16px radius; radii 12px btn / 8px input / 16px card / 9999px pill; body 16px/400 Satoshi Frost on Obsidian (Pewter metadata only); Clash Display strictly 72px hero only; 80px section gap / 12px card element gap / 24px card pad; ask user before adding unrequested DOM/HTML
- dont: `#a881fe` on secondary elements; heavy card shadows; light-theme fills (`#ffffff`/`#f5f5f5` surfaces); violet + Signal Blue on same surface; card radius <16px or >20px; Clash Display on subheads/body/labels; gradients on text or small UI (hero bloom & logo mark only)
