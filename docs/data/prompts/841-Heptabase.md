# THEME: Sunlit Research Desk (Heptabase-Inspired)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Sunlit research desk; calm paper-and-whiteboard editorial workspace; product-showcase dominant; 7 seamless sections on Eggshell Canvas; no sidebar
- brand: Fictional brand, product, and English copy; never use "Heptabase", its logo, trademarks, or product names; no lorem-ipsum where copy can be written

## TOKENS
- light: `--color-eggshell-canvas:#fdfcfb` (`--bg-primary`, nav, cards, light buttons; near-white `#fefefe` when needed, never `#ffffff` dominant); `--color-cloud-surface:#f7f7f7` (`--bg-secondary`, muted panels); `--color-paper-beige:#f0f0ea` (feature boxes, warm insets); `--color-whiteboard-gray:#eeeded` (product canvas); `--color-linen-border:#e4ded3` (hairline borders, badges); `--color-graphite:#2e2e2e` (`--text-primary`, `--primary`, logo, dark buttons, chrome); `--color-charcoal-copy:#454545` (`--text-secondary`, icons); `--color-quiet-gray:#6a6972` (tertiary links, helper copy); `--color-disabled-ash:#a8a8a8` (disabled, low-emphasis); `--color-research-blue:#207dff` (editorial links, active accents only); hairline border `1px solid rgba(0,0,0,0.08)`; tool outline `1px solid rgba(0,0,0,0.13)`; translucent card `rgba(252,252,252,0.5)`
- dark: Mandatory `.dark` and `@media (prefers-color-scheme: dark)` overrides inverting surface/text pairings seamlessly while keeping Research Blue accents
- shape: base 4px; scale `4,8,12,16,20,24,28,32,36,40,48,52,60,64,80,128`px; section gap 128px; card padding 16px (standard card 24px); element gap 8px; radius: cards/images 12px, featureCards 8px, badges/inputs/buttons/translucent-cards 6px, pills 9999px, links 0px; shadow: standard cards `none`; floating product preview `0 0 4px rgba(0,0,0,0.03), 0 4px 8px rgba(0,0,0,0.04), 0 16px 26px rgba(0,0,0,0.05)`; pill switcher `0 1px 2px rgba(0,0,0,0.05)`
- motion: standard `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Instrument Sans` (500) for display/section headings; `Inter` (400,450,500,600,700; `--font-base`) for nav, body, buttons, cards; `ui-monospace` (400, 13px, lh 1.60) for technical metadata
- scale: `--text-utility` Inter 400 12px/1.5 (award badge 12px/600); `--text-segmented-control` Inter 500 13px/1 (lh 13px); inline links Inter 400 13px; `--text-caption` Inter 400 14px/1.5 (investor lead-in 14px/500 lh 20px); `--text-body-nav` Inter 400 16px/1.5; `--text-body-strong` Inter 600 16px/1.5; hero copy & editorial blue link Inter 400/500 18px/27px; nav brand Inter 600 18px ls -0.36px; `--text-card-heading` Inter 500 20px/1.5; `--text-section-heading` Instrument Sans 500 36px/1.3 (46.8px) ls -0.54px; sub-display Instrument Sans 500 44px ls -1.45px; `--text-hero-display` Instrument Sans 500 48px/1.3 (62.4px) ls -1.58px
- icons: Google Material Symbols/Icons; small monochrome outlined icons, occasional Research Blue emphasis; compact black H-shaped mark in nav

## COMPONENT OVERRIDES
- btn: Charcoal Pill CTA: `--color-graphite` fill, white Inter 16px/500-600, 9999px radius, `7px 22px` padding (never Research Blue fill); Outlined Tool Button: transparent, `1px solid rgba(0,0,0,0.13)`, Graphite text, 6px radius, `8px 10px 8px 12px` padding, 6px icon-label gap; Editorial Blue Link: `--color-research-blue` Inter 18px/500 lh 27px (prominent) or Quiet Gray Inter 13px/400 (inline), transparent bg, 0px radius
- card: Standard Card: Eggshell Canvas, 12px radius, 24px padding, no shadow, separated by adjacent Cloud Surface or `1px solid rgba(0,0,0,0.08)`; Translucent Workspace Card: `rgba(252,252,252,0.5)`, 6px radius, 16px padding, no shadow, `1px rgba(0,0,0,0.08)` dividers; Paper Feature Box: Paper Beige fill, 8px radius, `16px 17px` padding, Charcoal Copy text, no shadow; Whiteboard Surface: Whiteboard Gray, 12px outer / 10px inner padding, `1px rgba(0,0,0,0.08)` separators, Graphite chrome
- other: Pill Segmented Switcher: Cloud Surface track, 9999px radius, Inter 13px/500 lh 13px, active option Eggshell Canvas + Graphite text + `0 1px 2px rgba(0,0,0,0.05)`, inactive Quiet Gray; Floating Product Preview: Eggshell Canvas frame, 12px corners, preview shadow, contained over soft painterly landscape (pale sky, peach cloud, green, orange; hues restricted to imagery only); Award Outline Badge: transparent/eggshell fill, 1px Linen Border, 6px radius, `8px 12px` padding, Inter 12px/600 label, warm orange/red artwork only inside badge graphic; Investor Proof Row: Inter 14px/500 lh 20px, Disabled Ash lead-in, desaturated gray/Graphite marks, 12px+ gaps, no cards

## SECTIONS
- header: 72px top bar on Eggshell Canvas; left: compact H-shaped mark + brand (Inter 18px/600, ls -0.36px); center: Inter 16px/400 Graphite links on 8px grid; right: account controls + theme toggle
- hero: Centered stack on Eggshell Canvas: 2-option Pill Segmented Switcher, Instrument Sans 48px/500 headline (62.4px lh, ls -1.58px, Graphite), Inter 18px/400 copy (27px lh), Graphite 9999px pill CTA (white Inter 16px/600); below: wide Floating Product Preview (detailed document-heavy desktop workspace screenshot over painterly landscape), Award Outline Badge, centered Investor Proof Row
- features: 3 cards; left-aligned Instrument Sans 36px/500 heading (46.8px lh, ls -0.54px); Paper Beige feature boxes (8px radius, 16px padding) + flat Standard Cards (12px/24px/no shadow) + large workspace demos
- how_it_works: 3 numbered steps with Inter labels, Graphite chrome, Whiteboard Surface demos
- testimonials: Quote, author, role cards on Eggshell/Cloud surfaces
- pricing: 3 tiers with price, features, CTA; Charcoal Pill CTA on primary tier
- faq: Accessible accordion; Inter 16px questions, Charcoal Copy answers
- cta: Centered headline + Charcoal Pill CTA on Eggshell/Cloud band
- footer: Secondary links, brand mark, copyright; Inter 14px Quiet Gray links

## DO / DONT
- do: Eggshell Canvas `#fdfcfb` default; Instrument Sans 500 display (`-1.58px` tracking, `62.4px` lh at 48px); Graphite 9999px pills; flat 12px/24px no-shadow cards; 4px base spacing, 8px icon-label gaps; Research Blue only for links/active accents; separate via `1px rgba(0,0,0,0.08)` or Linen Border; document-heavy workspace screenshots over painterly landscape (no lifestyle photos or decorative illustrations)
- dont: Research Blue as universal filled button; display headlines heavier than 500; replace 9999px pills with 6px rects; drop shadows on standard cards; pure `#ffffff` dominant canvas; section gaps below 128px; gradients in marketing surfaces
