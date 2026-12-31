# THEME: Andercore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark industrial control-room aesthetic; `#0b0405` canvas, crisp white type, line-based `1px` `#382e30` borders, sharp `4px` corners, single rationed red `#e32735` for primary actions/active states only
- brand: fictional brand, product, and English copy only; never use "Andercore" or real trademarks

## TOKENS
- light: thin `#fefefe` nav bar (do not use pure `#ffffff` for section backgrounds); pair light bg with dark text
- dark: `--color-signal-red:#e32735`; `--color-carbon:#0b0405` (`--bg-primary`); `--color-graphite:#150e0f` (`--bg-secondary`); `--color-steel:#382e30` (`--border-default`); `--color-slate:#858182` (`--text-secondary`); `--color-chalk:#ffffff` (`--text-primary`); `--color-foil:#000000`; `--text-success`/`--text-error`/`--border-error`/`--border-success`: `#e32735`; `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` persisted)
- shape: `--radius-sm:4px`, `--radius-md:4px`, `--radius-lg:4px` (`4px` everywhere, no exceptions); `--shadow-sm:none`, `--shadow-md:none`; spacing `8,16,24,32,40,48,64`px; `--spacing-gap:24px`; max-width `1200px`; section gap `80px`; card pad `32px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`: `'Archivo', sans-serif` (weights 400, 500; `-0.02em` tracking at all sizes; headings 500, never 700+); `--font-mono`: `'Space Mono', monospace` (weight 400; 12px for step counters, serial codes, badges, instrumentation)
- scale: `--text-caption:12px` (lh 1.5, 0); `--text-body-sm:14px` (lh 1.5, `-0.28px`); `--text-body:16px` (lh 1.5, `-0.32px`); `--text-subheading:24px` (lh 1.2, `-0.48px`); `--text-heading:40px` (lh 1.2, `-0.8px`); `--text-display:56px` (lh 1.1, `-1.12px`)
- icons: Google Material Symbols/Icons only

## COMPONENT OVERRIDES
- btn: Primary CTA (`#e32735` fill, white text, Archivo 500 14px, `12px 24px` pad, 4px radius, borderless, no shadow/gradient); Ghost/Dark (`#0b0405`/`#150e0f` fill, 1px `#382e30` border, white text, Archivo 500 14px, `12px 24px` pad, 4px radius)
- card: `#0b0405` canvas, 1px `#382e30` border, `32px` pad, 4px radius; feature cards contain dark-on-dark UI mockup (`#150e0f`/`#1a1213`) with `#e32735` icon/dot accent
- other: Industrial Badge/Tag (transparent, 1px `#858182` border, Space Mono 12px `#858182`, `8px 12px` pad, 4px radius); Step Progress Indicator (horizontal Archivo 14px labels, active `#e32735` + 2px red underline, inactive `#858182`, right-aligned Space Mono 12px `'01','02','03'`); Connector Line (1px `#382e30` with `#ffffff` square junction nodes, terminating in `#e32735` square node/mark linking 3-col cards); Eyebrow (Space Mono 12px or Archivo 12px 500 caps `#858182`, optional 1px `#e32735` underline)

## SECTIONS
- header: thin fixed `#fefefe` bar, no shadow; left fictional wordmark, Archivo 14px dark links, right utility links & CTAs
- hero: full-bleed industrial photography (logistics trucks, construction sites, hard-hat workers in moody/golden-hour light) with dark gradient overlay merging into `#0b0405`; single allowed gradient `linear-gradient(90deg, #ffffff 18%, #e32735)` on overlay edge or connectors only; Archivo 500 56px white headline (lh 1.10, `-1.12px` tracking), muted white 16px subtext, inline red primary + dark ghost CTAs
- features: dark `#0b0405` 3-col grid (`32px` gutters); 3 cards (`1px` `#382e30` border, `32px` pad, 4px radius) with Space Mono 12px bordered eyebrow above, Archivo 500 24px white heading, 400 14px `#858182` body, flat dark UI diagram mockup with `#e32735` dot
- how_it_works: horizontal step progress indicator + 2/3 left text & 1/3 right visual (chat + photo)
- testimonials: dark cards, 1px `#382e30` border, `32px` pad, 4px radius, white Archivo 16px quote, `#858182` attribution
- pricing: dark 3-card grid (`1px` `#382e30`, `32px` pad, 4px radius), Archivo 24px white tier, 40px white price, 14px `#858182` list; red fill CTA on recommended tier, ghost on others
- faq: dark accordion with 1px `#382e30` borders, Archivo 16px white Q, 14px `#858182` A
- cta: dark centered 40px white heading, 16px `#858182` body, red CTA
- footer: dark `#0b0405`, 1px `#382e30` top border, fictional wordmark, Archivo 14px `#858182` secondary links

## DO / DONT
- do: define card/panel edges with `1px` `#382e30` borders on dark; stay dark-dominant after hero; use only photographic, diagrammatic, or typographic visuals
- dont: never use red decoratively or as background fill (single primary action per surface only); no corners other than `4px` (no pills, no 0px); no shadows, glows, or blur elevation; no gradients except white-to-red hero/connector; no heading weight >=700; no Archivo for step counters/serial codes; no illustrations; no alternating light/dark flow
