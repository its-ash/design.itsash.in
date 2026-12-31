# THEME: HeroKit
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark editorial poster aesthetic; obsidian black canvas with single Pale Lemon chromatic accent, massive tight-tracked display type, thin borders, 8px radii, zero shadows, zero gradients, generous negative space, left-anchored alignment
- brand: fictional brand name, product, and English copy required; never use "HeroKit", its logo, trademarks, or product names; no lorem-ipsum-only submissions

## TOKENS
- light: `--color-paper`: `#ffffff` (inverted testimonial/footer surfaces); use `#fefefe` for near-white background (never pure `#ffffff`); `--color-obsidian`: `#000000` (text on light/lemon); `--color-graphite`: `#333333`; `--color-mist`: `#999999`; `--color-steel`: `#808080`
- dark: default obsidian palette: `--color-obsidian`: `#000000` (canvas/cards); `--color-pale-lemon`: `#ffffa7` (single chromatic accent, hero wash, primary CTA, 6px status dot, featured pricing accent, nav hover invert); `--color-electric-yellow`: `#fddd05` (nav "Try for free" button); `--color-paper`: `#ffffff` (text on dark, outlined borders, browser frame border); `--color-graphite`: `#333333` (card border); `--color-mist`: `#999999` (muted/asset name); `--color-steel`: `#808080` (browser traffic-light dots); mirror `.dark` and `@media (prefers-color-scheme: dark)`
- shape: max-width 1200px; `--spacing-*`: 8/12/16/20/24/32/36/40/64/80/128/192px; `--spacing-gap`: 10px; section gap 80px; card padding 20px; element gap 10px; `--radius-sm`/`--radius-md`/`--radius-lg`: 8px (8px strictly everywhere, never mix); `--shadow-sm`/`--shadow-md`: `none` (no shadows, no UI gradients); `--z-dropdown`: 100, `--z-modal`: 200, `--z-toast`: 300
- motion: `--transition-fast`: `150ms ease`; `--transition-normal`: `250ms ease`; `--ease-standard`: `cubic-bezier(0.4, 0, 0.2, 1)`; zero hover elevation or scale on cards

## TYPOGRAPHY & ICONS
- fonts: Google Fonts bound to `--font-base`: `Inter` (PP Neue Montreal substitute) primary, wide grotesque substitute for secondary display, system sans-serif stack for 12px micro labels; weight 400 throughout (weight 500 only for nav links)
- scale: `--text-caption`: 12px; `--text-body-sm`: 16px; `--text-body`: 20px (body strictly 16-20px); `--text-subheading`: 30px (ls -0.6px); `--text-heading`: 32px; `--text-heading-lg`: 50px (ls -1px); `--text-display`: 120px; `--text-display-lg`: 144px (ls -4.8px, lh 1.0); body ls -0.16px; lh 1.0-1.4
- icons: Google Material Symbols/Icons only (pricing checkmarks, UI icons, small lemon bolt icon beside nav wordmark)

## COMPONENT OVERRIDES
- btn: Primary Pale Lemon (`#ffffa7` bg, `#000000` text, 8px radius, 14px 20px padding, Inter 16px w400, ls -0.16px, no border, max 1 per viewport); Nav Electric Yellow (`#fddd05` bg, `#000000` text, 8px radius, 8px 16px padding, 16px w400); Ghost Nav Link (transparent, `#ffffff` text, Inter 16px w500, 14px v-padding, hover inverts to `#ffffa7` bg + `#000000` text); Outlined Ghost (transparent, 1px `#ffffff` border, `#ffffff` text, 8px radius, 8px 16px padding)
- card: Product Gallery Card (`#000000` bg, 1px `#333333` border, 8px radius, 20px padding, edge-to-edge image; footer: 6px `#ffffa7` dot + bullet + 12px uppercase "HERO" `#ffffff` + asset name `#999999`; no hover elevation, scale, or shadow)
- other: Browser Frame Mockup (1px `#ffffff` border, 8px radius, `#0a0a0a` interior, 80-120px centered margin, top bar three 6px `#808080` dots); Status Badge Dot (6px `#ffffa7` circle + 12px uppercase `#ffffff` label, no border/padding)

## SECTIONS
- header: sticky ~56px full-bleed (transparent over canvas, `#000000` on scroll, no bottom border/shadow); left `#ffffff` wordmark + lemon bolt icon; right 3 ghost nav links + Electric Yellow "Try for free" CTA + theme toggle, 10px gap
- hero: full-bleed `#ffffa7` Pale Lemon bg, 80px padding; split layout: left max-width 480px with 120px Inter `#000000` headline (lh 1.0, ls -4.8px), 20px w400 `#000000` subhead, CTA group; right floating 3D render (warm amber bubbles) bleeding off canvas edges
- features: 3-column Product Gallery Card grid, 10px gutters, image + dot/HERO/asset-name footer
- how_it_works: 3 steps, left-anchored editorial layout, 30px subheadings, 20px body, 80px section gaps
- testimonials: quote, author name, role cards on inverted `#ffffff` or `#000000` with border, zero shadows
- pricing: 3 tiers, 8px radius bordered cards, one tier highlighted with `#ffffa7` accent, Material Icon checkmarks
- faq: keyboard-accessible accordion with `aria-expanded` and smooth CSS transitions
- cta: full-bleed `#000000` Obsidian, 80px vertical padding, centered 50px `#ffffff` headline (ls -1px), single `#ffffa7` filled CTA
- footer: inverted `#ffffff` or `#000000` surface, secondary links, 12px system sans-serif micro labels
- extra: Logo Sticker Strip below hero on `#000000`, 12px caption "Works with your favorite site builder" above single horizontal row of white platform logos (no cards, borders, or hover)

## DO / DONT
- do: BEM naming strictly (`.block__element--modifier`); 8px radius everywhere; 80px section gaps and 10px element gaps; 100-120px display headlines at ls -4.8px and lh 1.0; bleed 3D renders off canvas edges; left-anchor editorial copy/nav; full-bleed Obsidian sections with at most one Pale Lemon wash
- dont: never add a second chromatic accent beyond Pale Lemon (except `#fddd05` nav CTA); never use drop shadows, UI surface gradients, or scale-on-hover; never set body <16px or >20px; never mix border radii; never place Pale Lemon on a light section background; never center-align body copy or nav items
