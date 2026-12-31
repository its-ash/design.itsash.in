# THEME: Default
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: "mission control behind frosted glass"; calm, dense, technical dark control-room SaaS/infrastructure aesthetic; near-black canvas, `0.5px` hairline borders, `10px`/`12px` pills/cards, whisper-weight `400` headlines, rationed Signal Blue (`#3b82f6`) accents; pure dark UI imagery with zero photography
- brand: fictional SaaS/infrastructure brand, product name, and English copy; never use real brand names, logos, trademarks, or product names

## TOKENS
- light: `#fefefe` near-white canvas if light mode toggled (never default `#ffffff`), paired with dark text
- dark: default; 4 surface levels: Level 0 Void `#0b0c0e` (`--color-void`, canvas/hero/footer), Level 1 Graphite `#131416` (`--color-graphite`, cards/panels), Level 2 Charcoal `#1f1f21` (`--color-charcoal`, nested/inputs), Level 3 Soft Fill `#ffffff0f` (hover/ghost); `--color-smoke:#3c3d3e`, `--color-steel:#71717a`, `--color-fog:#858687`, `--color-ash:#9d9e9f`, `--color-chalk:#cececf`, `--color-snow:#ffffff`, `--color-bone:#f2f2f2`, `--color-ink:#333333`, `--color-signal-blue:#3b82f6`, `--color-arc-blue:#60a5fa`, `--color-ring-blue:#93c5fd`, `--color-mint:#4ade80`, `--color-fern:#22c55e`, `--color-coral:#f87171`, `--color-ember:#ea580c`, `--color-iris:#314ef0`; semantic mappings `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: base `4px` spacing (`4,8,12,16,20,24,28,32,36,48,52,64,68,80,96,116px` as `--spacing-*`), `--spacing-gap:8px`, `max-width:1080px`, section gap `96px`, card padding `28px`; radii: `--radius-xs:5.26px`, `--radius-sm:8.77px`, `--radius-md:12px`, `--radius-lg:16px`, `--radius-xl:20px`, `--radius-2xl:24px`, pills/buttons `10px`, cards `12px`; shadows: primary btn `0 1px 4px rgba(0,0,0,0.1), 0 0 1px rgba(0,0,0,0.1)`, card `inset 0 1px 0 rgba(255,255,255,0.08), 0 0 0 0.5px rgba(255,255,255,0.07), 0 20px 44px rgba(0,0,0,0.14), 0 4px 10px rgba(0,0,0,0.08)`, panel `inset 0 1px 0 rgba(255,255,255,0.09), 0 0 0 0.5px rgba(255,255,255,0.07), 0 16px 36px rgba(0,0,0,0.12)`, icon `0 0 0 1px rgba(0,0,0,0.04), 0 1px 1px -0.5px rgba(0,0,0,0.06), 0 3px 3px -1.5px rgba(0,0,0,0.06)`, plus spec `sm..sm-6`, `subtle..subtle-4`, `xl`, `xl-2`
- motion: `--transition-fast:150ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` `Inter` variable (`400,420,440,450,480,500,580`), OpenType `"ss01" on, "ss03" on`
- scale: sizes `8..18, 32, 42, 44, 48, 52, 64px`; `--text-body-lg` (`14px`, lh `1.43`, ls `-0.32px`); `--text-body-xl` (`16px`, lh `1.5`, ls `0px`); `--text-subheading` (`18px`, lh `1`, ls `-0.61px`); `--text-heading` (`32px`, lh `1.25`, ls `-0.64px`); `--text-heading-lg` (`42px`, lh `1.2`, ls `-0.88px`); `--text-display` (`52px`, lh `1`, ls `-1.3px`); `--text-display-lg` (`64px`, lh `0.94`, ls `-1.28px`); aggressive tight tracking at body sizes
- icons: Google Material Symbols/Icons only; monochrome `24px` (`#858687`/`#b6b6b7`) in tool tiles, `16px` Signal Blue in feature tabs, node-colored `16px` in workflow nodes; forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: Primary Pill (`#f2f2f2` Bone bg, `#333333` text, no border, `10px` radius, `8px 20px` padding, `14px` w400, primary shadow, only bright element); Secondary Pill (`rgba(255,255,255,0.05)` bg, `#ffffff` text, `10px` radius, `8px 16px` padding, `14px` w400); Text Link (`rgba(255,255,255,0.92)`, transparent, no border/padding/radius, `14px` w400)
- card: `12px` radius, `28px` padding, `#131416`; Tabbed Feature Card (`#121316` bg, `12px` radius, `28px 32px` padding, no shadow, left `30%` tab labels with `16px` Signal Blue icon + `#ffffff` `14px` w400 text + white active underline, right `70%` active product mockup); Floating Product Mockup (`rgba(21,22,24,0.8)` bg, `7px` radius, layered shadow `0 100px 106px rgba(0,0,0,0.05), 0 42px 44px rgba(0,0,0,0.04), 0 22px 24px rgba(0,0,0,0.03), 0 12px 12px rgba(0,0,0,0.03)`, top tab bar, data table/workflow canvas, green/blue status badges)
- other: Announcement Bar (`#0b0c0e` full-bleed top strip, `14px` w400 centered, underlined `#ffffff` `'Read more'`, dismissible `x` at 92% opacity); Status Badge (transparent or `rgba(74,222,128,0.1)` bg, `#4ade80` text + `1px` border, `5.26px` radius, `2px 6px` padding, `9-10px` w500, green dot prefix); Workflow Node Card (`#131416`, `1px` `rgba(255,255,255,0.08)` border, `8.77px` radius, `12px` padding, `16px` node-colored icon blue trigger / green action / orange enrichment, `12px` w500 `#ffffff` title, `10px` w400 `#858687` desc, thin connectors with circular handle dots); Data Table Row (`#131416`, `0.5px` `rgba(255,255,255,0.05)` bottom border, `8px 12px` padding, `10-12px` `#cececf` cells, `16px` avatar circles, `#ffffff` company name, right-aligned numbers, `9px` w500 `#858687` sortable headers); Tool Icon Tile (`rgba(255,255,255,0.03)`, `0.5px` `rgba(255,255,255,0.08)` border, `8.77px` radius, `48-64px`, `24px` `#858687`/`#b6b6b7` icon, varied opacity/blur); Logo Strip (`#858687` + `brightness(0) invert(1)`, single row `48-64px` gap)

## SECTIONS
- header: dismissible Announcement Bar above sticky `72px` Nav Header (transparent over hero -> semi-transparent + backdrop blur + `0.5px` `rgba(255,255,255,0.07)` bottom border on scroll); logo left, centered nav (`Platform` dropdown, `Agent`, `Resources`, `14px` w400), right `Login` text link + `Request a Demo` Bone pill + theme toggle (no sidebar, no mega-menu)
- hero: 2-col split over `#0b0c0e` (headline left `60%`, supporting copy + CTA right `40%`), full-width multi-panel dark product mockup below (chat panel, connected workflow node canvas, form builder); single-row monochrome logo strip below
- features: 3 cards + dark canvas `"Revenue stack"` area with floating Tool Icon Tiles bleeding beyond `1080px` column at varying opacity/blur + tabbed `30%`/`70%` infrastructure showcase
- how_it_works: 3 steps in workflow-node / tabular control-room style
- testimonials: dark control-room quote cards
- pricing: 3 tiers
- faq: accordion
- cta: dark final band with Bone primary pill
- footer: `#171717` bg, `48px` vertical padding, `0.5px` `rgba(255,255,255,0.07)` top border; institutional link columns (`9px` w500 `#71717a` headers, `12px` w400 `#858687` links)

## DO / DONT
- do: weight `400` headlines `32px+`; `#f2f2f2` fill `#333333` text `10px`-radius primary buttons; `0.5px` solid borders (never `1px`); Inter with `ss01`/`ss03`; 3-level surface stack; tight body tracking; Signal Blue only for active states, links, and icon accents; pure dark UI imagery
- dont: weight `600+` headlines; chromatic CTA colors; `1px+` borders; large drop shadows on cards; >1 `500+` weight per text block; UI gradients; green/red as decorative color; photography, lifestyle imagery, light-mode screenshots, or abstract gradients
