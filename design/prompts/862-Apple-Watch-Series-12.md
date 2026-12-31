# THEME: Apple Watch Series 12 Inspired
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark gallery stage (`#000000` -> `#111111` surface steps) contrasted with crisp Paper `#ffffff` merchandising cards and precision health/battery telemetry
- brand: Invent fictional consumer-electronics brand, product name, logo mark, and English copy; forbid "Apple", Apple logo, trademarks, "Apple Watch", or "SF Pro"

## TOKENS
- light: `--color-gallery-black:#000000`; `--color-charcoal-stage:#111111`; `--color-ink:#1d1d1f`; `--color-porcelain:#f5f5f7`; `--color-paper:#ffffff` (use `#fefefe` where near-white needed; do not default light page bg to pure `#ffffff`); `--color-steel:#86868b`; `--color-graphite:#6e6e73`; `--color-control-charcoal:#333336`; `--color-cloud-gray:#e8e8ed`; `--color-apple-blue:#0071e3` (purchase/focus only); `--color-link-blue:#0066cc` (inline links only); `--color-pulse-red:#ff3037` (health metrics only); `--color-vital-green:#00d959` (battery/health metrics only); `--color-signal-orange:#ff791b` (availability badge text); `--color-new-orange:#b64400` (new-item badge text on light); `--color-burnt-badge-wash:#311400` (badge bg); nav glyph icons `#cccccc`, labels 80% white; map to semantic `--primary/--secondary/--bg-*/--text-*/--border-*`
- dark: `@media (prefers-color-scheme: dark)` and/or `.dark` class; contrast pairing enforced both themes
- shape: `4px` base unit; scale `4/8/12/16/20/24/28/32/40/48/52/76/80/120/144/208` px; section gap `24px`; card padding `16px`; element gap `4px`; radius: cards `28px`, links `10px`, badges `5px`, inputs `980px`, buttons `9999px`, utility controls `36px`; no drop shadows (hierarchy via `#000000` -> `#111111` surface steps + `28px` corners; single subtle shadow `rgb(245,245,247) 0px -1px 0px 0px` where needed)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (SF Pro Display/Text substitute) bound to `--font-base` / `--font-display` / `--font-text`
- scale: Display wt600 at `19/21/28/48/56/64/80px` (`-1.2px` at 80px/84px hero, `-0.576px` at 64px, `-0.28px` at 56px/60px, `-0.144px` at 48px); Text wt400/600 at `10/12/14/17/20/26/34/44px`; nav `12px/400` `-0.12px`; brand `17px/600`; tokens `--text-nav`, `--text-body`, `--text-hero-display`
- icons: Google Material Symbols/Icons via `<link>`; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `#0071e3` `9999px` purchase pill (purchase/focus only); `#0066cc` inline text links only
- card: Black Feature Media Cards (`#000000`, `28px` radius, no shadow); White Merchandising Cards (`#ffffff`, `28px` radius, no shadow, Ink `#1d1d1f` text)
- other: Control Charcoal `#333336` financing capsule; Pill Select Input (`rgba(255,255,255,0.04)` fill, `1px` `#6e6e73` outline, `#f5f5f7` text, `980px` radius); Availability Badge (`#311400` bg, `#ff791b` text, `5px` radius, `4px 6px` padding)

## SECTIONS
- header: Global nav `44px` `#111111`, `12px/400` `-0.12px` 80% white labels, `17px/600` fictional brand name, `#cccccc` glyphs, dark-mode toggle; Local product nav `52px` dark bar, `#f5f5f7` product text, single `#0071e3` purchase pill
- hero: Full-bleed Gallery Black `#000000`, large isolated hardware render center-right, Porcelain `#f5f5f7` `80px/600` (`84px` lh, `-1.2px` tracking) lower-left headline, floating `#333336` financing capsule with `#0071e3` trailing purchase pill, no borders/shadows
- features: 3 Black Feature Media Cards (`#000000`, `28px` radius, no shadow), Porcelain `17px/600` copy + product render; `#ff3037` / `#00d959` reserved for quantified health/battery metrics
- how_it_works: 3 steps in Charcoal Stage `#111111` comparison module (`28px` corners), Porcelain `56px/600` (`60px` lh) lead statement, 3 Gallery Black `#000000` `28px` metric tiles per row (`16px` padding, Steel `#86868b` labels, optional `#00d959`/`#ff3037` values)
- testimonials: White Merchandising Cards (`#ffffff`, `28px` radius, no shadow, Ink `#1d1d1f` text), avatar placeholder, quote, name, role
- pricing: 3 tiers in White Merchandising Cards (Ink text), highlighted tier uses `#0071e3` pill, feature lists, price, CTA, Pill Select Input where needed
- faq: Smooth CSS accordion with `aria-expanded`, Ink on Paper or Porcelain on dark
- cta: Gallery Black `#000000` stage, Porcelain display headline, `#0071e3` purchase pill, Availability Badge where applicable
- footer: Dark field, secondary links in Steel `#86868b` / Link Blue `#0066cc`, compact Inter sizes

## DO / DONT
- do: Use `#fefefe` near-white in light mode; build hierarchy via `#000000`/`#111111` steps + `28px` radius; reserve `#ff3037`/`#00d959` for health/battery metrics and `#0071e3` for purchase/focus; invent fictional copy
- dont: No drop shadows on cards; no pure `#ffffff` default light page bg; no inline SVGs; no real "Apple"/"Apple Watch"/"SF Pro" names or trademarks; no lorem-ipsum-only where real copy is expected
