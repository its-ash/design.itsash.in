# THEME: Featurebase
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: quiet, composed near-black "violet-lit support console" stage with luminous multi-column product workspaces rising from the lower edge
- brand: fictional SaaS brand, product, and English copy; NEVER use "Featurebase", its logo, trademarks, or product names

## TOKENS
- light: `#fefefe` where white/near-white needed (not `#ffffff`); semantic tokens (`--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--primary`, `--secondary`) enforcing light-bg/dark-text pairing
- dark: default `--color-void-canvas:#050608`; `--color-ink-surface:#0a0b0f`; `--color-charcoal-panel:#0f1219`; `--color-steel-panel:#151822`; `--color-slate-edge:#1f1e2a`; `--color-cloud-white:#ffffff`; `--color-frost-text:#dee1ea`; `--color-misted-slate:#b2b8cd`; `--color-quiet-slate:#8f94a6`; `--color-signal-violet:#7064f2`; `--color-violet-atmosphere:linear-gradient(to right, rgba(145, 130, 248, 0.1), rgba(192, 132, 252, 0.1), rgba(145, 130, 248, 0.1))`; `--color-slate-lift:linear-gradient(to top, rgba(93, 104, 144, 0.15), rgba(93, 104, 144, 0.1), rgba(0, 0, 0, 0))`; dark feature card fill `rgba(11,12,17,0.8)`; public CTA fill `rgba(255,255,255,0.92)` with Charcoal Panel text; `#f8f9fc` alt feature heading
- shape: `--radius-sm:12px` (buttons, inputs, tab containers); `--radius-md:16px` (cards, product frames); `--radius-lg:24px`; `9999px` (pills, circular launcher); `--spacing-gap:16px`; `--shadow-sm:0 1px 3px 0 rgba(0,0,0,0.1), 0 1px 2px -1px rgba(0,0,0,0.1)`; `--shadow-md:0 0 0 1px rgba(0,0,0,0.4), 0 20px 25px -5px rgba(0,0,0,0.3), 0 8px 10px -6px rgba(0,0,0,0.3)`; `--shadow-lg:0 20px 25px -5px rgba(0,0,0,0.1), 0 8px 10px -6px rgba(0,0,0,0.1)`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:2000`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` weights `400,500,600,700`, fallback `Arial,sans-serif`, bound to `--font-base`
- scale: `--text-caption`; `--text-nav:Inter 14px/500 20px lh`; `--text-body`; `--text-feature-heading:Inter 18px/600` (editorial feature heading `Inter 36px/500 40px lh -0.72px tracking`); `--text-lead:Inter 23px/400` (Frost Text); `--text-section-heading:Inter 36px/500 -0.72px tracking`; `--text-display:Inter 48px/500 66px lh -0.96px tracking` (Cloud White); tab labels `Inter 16px/500 24px lh`
- icons: Google Material Symbols/Icons only (monochrome glyphs; Signal Violet for brand mark, selected-state diamonds, floating chat launcher); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary Public Conversion (`rgba(255,255,255,0.92)` fill, Charcoal Panel text, `12px` radius; header `14px/600 8px 16px` pad with matching border); Outlined Dark Demo (`transparent`, Cloud White/Frost Text `14px/500`, `1px` Slate Edge border, `12px 16px` pad, `12px` radius)
- card: Dark Feature Card (`rgba(11,12,17,0.8)` over Void Canvas, `16px` radius, `--shadow-sm`, `80px` vertical pad on editorial blocks, `16px` separation from white CTA); Product Conversation Card (`Steel Panel` or `Charcoal Panel`, `16px` radius, `16px` pad, `1px` Slate Edge row dividers, Quiet Slate metadata, Signal Violet selected avatars/marks)
- other: Hiring Pill (Ink Surface, `1px` Slate Edge border, `14px/500` muted text, `9999px` radius, `6px-8px` pad); Product Workspace Frame (Charcoal Panel, `16px` radius, `1px` Slate Edge border, `--color-violet-atmosphere` outer glow, left nav rail + conversation list + central message stream + right details panel); Product Navigation Tabs (transparent, `16px/500 24px lh`, Cloud White active / Misted Slate inactive, `12px` radius `12px 16px` pad when surfaced); Floating Support Launcher (`9999px` Signal Violet circle, Cloud White Material chat icon, lower-right edge, compact dark outline/shadow)

## SECTIONS
- header: transparent full-width bar over Void Canvas; fictional logo, Inter `14px/500 20px lh` nav items (`16px 24px` pad, `0px` radius), header conversion button, theme toggle
- hero: centered Void Canvas stack; low-contrast hiring pill, `48px/500` display heading, `23px/400` Frost Text lead, paired white + dark demo buttons, Product Workspace Frame rising from lower edge with violet glow
- features: Product Navigation Tabs switcher above demo + 3 Dark Feature Section Cards (`18px/600` cards or left-aligned `36px/500` editorial copy + wide contained dark support screenshots below/alongside); Partner Logo Strip (centered Frost Text caption above unboxed monochrome Cloud White/Misted Slate logos on Void Canvas)
- how_it_works: 3 steps (number, heading, description, visual; flex row desktop, column mobile)
- testimonials: 2-3 Charcoal Panel `16px`-radius cards (quote, author, role, Material icon avatar) on open black band
- pricing: 3 tiers (tier name, price, features, CTA; middle tier highlighted with Signal Violet border/accent)
- faq: accordion with Material expand/collapse icons
- cta: centered heading, lead, conversion button on Void Canvas with `--color-violet-atmosphere` wash
- footer: secondary links in columns, copyright, Material social icons, Frost/Misted Slate text on Void Canvas
- extra: Floating Support Launcher persisting at lower-right edge

## DO / DONT
- do: use `#050608` default canvas and Ink Surface through Steel Panel for nested layers; set Inter `48px/500 -0.96px` display and `36px/500 -0.72px` section headings; keep Signal Violet in brand mark, selected states, middle pricing border, chat launcher, and soft demo glow
- dont: no bright colored filled public CTAs (keep `rgba(255,255,255,0.92)`); no display headings in `600`/`700` weight; no button radii `<12px` or card radii `>16px`; no Slate Edge dividers replaced by light gray/white; no boxed partner logo cards; no lifestyle photography; no heavy bright shadows; no real "Featurebase" name or marks
