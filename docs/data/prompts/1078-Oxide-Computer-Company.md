# THEME: Oxide-Inspired Dark Infrastructure
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-only in spirit hardware/cloud infrastructure control-room; ultra-sharp `1px` corners, Void -> Carbon -> Graphite surface stepping, `1px` Slate borders without drop shadows, single `400` weight across sans & mono, rationed Phosphor Green (`#00d892`) and Deep Teal (`#002923`)
- brand: fictional infrastructure company, product name, and English marketing copy; never use "Oxide", its logo, trademarks, or product names

## TOKENS
- light: contrast-paired light tokens only as fallback if manually toggled; dark mode is mandatory default presentation
- dark: default; `--color-void-black:#0b0e12` (`--bg-primary`); `--color-carbon:#181a1d` (`--bg-secondary`); `--color-graphite:#1f2124` (`--secondary`); `--color-slate-base:#303235` (`--border-default`); `--color-fog:#5d5e61`; `--color-steel:#818284` (`--text-muted`); `--color-ash:#a3a4a5`; `--color-silver:#bababb` (`--text-secondary`); `--color-bone:#dedede` (`--text-primary`); `--color-phosphor-green:#00d892` (`--text-success`, rationed to active/initialized/selected states, logo mark, text on filled teal buttons); `--color-deep-teal:#002923` (`--primary`, only chromatic fill surface, max 1-2 primary actions per page); `--color-emerald-depth:#005441`; `--color-diagnostic-magenta:#9f3f53` (`--text-error` token mapping, but UI rule restricts it to CLI mockups/diagram annotations/code contexts); `--color-syntax-violet:#c58aff`; `--color-syntax-coral:#ff6285`; `--color-syntax-forest:#006d4a`
- shape: `--radius-sm:1px`, `--radius-md:1px`, `--radius-lg:1px` (never >`1px` on structural elements); `--shadow-subtle:inset 0 0 0 1px oklab(0.77 -0.184 0.054 / 0.15)`; `--shadow-subtle-2:inset 0 0 0 1px oklab(0.79 -0.0002 -0.001 / 0.15)`; `--spacing-4:4px`..`--spacing-128:128px`; `--spacing-gap:12px`; `max-width:1200px`, section gap `80px`, card padding `20px`
- motion: `--transition-fast:150ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-suisseintl:'Inter', system-ui, sans-serif` (human-facing text: headlines, body, nav, footer); `--font-gt-america-mono:'JetBrains Mono', monospace` (technical labels: tabs, badges, button labels, nav annotations, code, metadata, status, captions; never paragraphs >~6 words; never SuisseIntl for technical labels <`14px`); weight `400` ONLY across both (no `600+`/semibold); OpenType `"calt" 0, "ss02", "ss03", "ss06", "ss07", "ss08", "ss09"` on both
- scale: `--text-caption:10px`, `--text-body:14px`, `--text-subheading:20px`, `--text-heading-sm:25px`, `--text-heading:36px`, `--text-display:65px`; display `50-65px` tracking `-0.005em` to `-0.003em`; small sans `11-12px` tracking `+0.044em` to `+0.053em`; mono tracking `+0.014em` to `+0.064em`
- icons: Google Material Symbols only; minimal monoline chevrons and arrows; forbid raw inline SVGs and local icon files

## COMPONENT OVERRIDES
- btn: Filled Primary (`--color-deep-teal` bg, `--color-phosphor-green` text, mono `12px`, tracking `0.053em`, `6px 12px` padding, `1px solid --color-deep-teal`, `1px` radius, reads as clickable status indicator); Outlined Ghost (transparent, `1px` `--color-silver` or `--color-ash` border/text, mono `12px` tracking `0.053em`, `6px 12px` padding, `1px` radius, hover `--color-bone`); Text Link (SuisseIntl `14px` `--color-ash`, no bg/border/underline, hover `--color-bone`); `.btn-danger` uses distinct red UI treatment (never diagnostic magenta)
- card: `--color-carbon` bg, `1px` `--color-slate-base` border, `1px` radius, `20px` padding, no drop shadow (elevation via surface stepping)
- other: Status Badge (`--color-carbon` bg, inset `1px` `--color-phosphor-green` 15% opacity, `--color-phosphor-green` mono `10-11px` tracking `0.064em` uppercase, `1-2px 6-12px` padding, `1px` radius, LED housing look); Nav Link (mono `12px` w400 tracking `0.053em` uppercase, `--color-silver` -> `--color-bone` hover, matching chevron, no bg/border/underline, `20-24px` spacing); Terminal Mockup Panel (`--color-carbon`, `1px` `--color-slate-base` border, `1px` radius, mono `12px` tabs `CLI`/`API`/`CONSOLE` tracking `0.053em`, active `--color-phosphor-green` + `1px` green underline, `13px` mono syntax-colored code with green prompts, `--color-syntax-violet` keys, `--color-syntax-coral` values, green-300 comments, no shadow); CLI Prompt Card (`--color-carbon`, `1px` `--color-slate-base` border, `1px` radius, top `'Rack 6'` `--color-silver` `12px` SuisseIntl + `'INITIALIZED'` `--color-phosphor-green` mono right, bottom full-width `--color-deep-teal` bar `'SIGN IN WITH SSO'` `--color-phosphor-green` mono `12px`); Comparison Grid Diagram (2 equal panels, `1px` `--color-slate-base` vertical divider, dashed `1px` `--color-slate-base` floorplan grid, `--color-phosphor-green` & `--color-diagnostic-magenta` path lines, magenta terminates in `'STATUS ERROR 0x42B-0W'` mono `11px` tracking `0.58px`, bullet list below in `14px` SuisseIntl `--color-silver`)

## SECTIONS
- header: mono uppercase nav links (`20-24px` spacing), logo mark with phosphor green accent, theme toggle
- hero: asymmetric layout: terminal mockup top-left (5/12), full-bleed raw product render right (7/12, no border/radius/blur/gradient overlay, green LED accents), subtle radial gradient vignette behind hero only; lower-left `50-65px` w400 SuisseIntl `--color-bone` headline (tracking `-0.005em` to `-0.003em`), `18px` `--color-steel` subtitle, `'INITIALIZED'` status badge, filled primary + outlined ghost CTAs
- features: 3 cards in row; SuisseIntl title + `14px` body, GT America Mono technical label, Material icon
- how_it_works: 3 steps; mono numerals, SuisseIntl title + `14px` body, connected by `1px` hairline or dashed line
- testimonials: 2-3 quote cards on `--color-carbon`; SuisseIntl quote, mono `11px` attribution
- pricing: 3 tiers; uppercase mono tier name, `36px` SuisseIntl price, `14px` feature list, CTA; middle tier highlighted with `--color-deep-teal` border or surface step
- faq: accordion; `14px` SuisseIntl question, `--color-silver` answer, Material toggle icon
- cta: left-aligned band with `36px` SuisseIntl headline + filled primary button
- footer: `--color-carbon` bg; grayscale customer logo strip (`--color-fog`, `48px` gaps, `'POWERING THE BEST TEAMS'` mono `10px` tracking `0.064em` uppercase `--color-steel`); logo mark left, link columns (`14px` SuisseIntl, `--color-steel` headers, `--color-ash` links, `12px` row gap, no separators)
- extra: technical comparison section using dashed-grid `Comparison Grid Diagram` (no photography) and `CLI Prompt Card`

## DO / DONT
- do: `#002923` as the only filled button bg paired with `#00d892` mono `12px` text; `1px` border-radius on all structural elements; GT America Mono `10-12px` tracking `0.053-0.064em` on every technical label; Void -> Carbon -> Graphite surface stepping with `1px` Slate borders; `50-65px` w400 SuisseIntl headlines with negative tracking; reserve Phosphor Green for active states, logo, status indicators; left-aligned compositions with generous left margin
- dont: radius >`1px` on buttons/badges/cards/nav; drop shadows for elevation; bold (`600+`) or semibold weights; Phosphor Green as background fill/page section/large decorative area; diagnostic magenta for user-facing alerts, form errors, or destructive buttons; centered body text or stacked centered headlines; rounded/blurred/gradient-overlaid product photography; decorative illustrations
