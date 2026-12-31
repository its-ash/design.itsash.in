# THEME: Awesomic-Inspired Minimal SaaS
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp editorial monochrome SaaS; white/paper hairline-bordered cards, bold obsidian display type, YC-style ember micro-accents
- brand: invent fictional brand, product, and English copy; never use "Awesomic", its logo, trademarks, or product names

## TOKENS
- light: `--color-obsidian:#09090b` (primary CTAs, hero headlines, dominant ink); `--color-graphite:#18181b` (body/nav/badge text); `--color-slate:#27272a` (secondary headings, elevated dark surfaces); `--color-iron:#3f3f46` (muted text, ghost button text, filled pill bg); `--color-steel:#52525b` (icon strokes, metadata); `--color-fog:#71717a` (helper/tertiary text); `--color-ash:#a1a1aa` (placeholders, disabled, light icons); `--color-mist:#d4d4d8` (subtle borders, secondary fills, link pills); `--color-cloud:#ececee` (primary border); `--color-paper:#f4f4f5` (`--bg-canvas`, card/badge fills); `--color-snow:#ffffff` (`--bg-card`, inputs, ghost buttons); `--bg-subtle:#fafafa`; `--color-ember:#ff5a00` (YC/credential badges only); `--color-magenta-spark:#fe45e2` (rare decorative card accent); plus semantic `--bg-primary`/`--bg-secondary`/`--text-primary`/`--text-secondary`/`--text-success`/`--text-error`/`--border-default`/`--border-error`/`--border-success`
- dark: `--bg-dark:#18181b`; `--bg-deep-dark:#27272a`; full overrides under `.dark` & `@media (prefers-color-scheme:dark)`; `localStorage` persistence + visible toggle (`aria-pressed`/`aria-label`); light bg->dark text, dark bg->light text
- shape: `--radius-sm:12px` (tags, small controls); `--radius-md:14px` (buttons, inputs); `--radius-lg:36px` (cards, large surfaces); `--radius-pill:10000px` (pill CTAs); `--spacing-*` scale 4,8,12,16,20,24,28,32,36,40,48,64,68,80,120px; max-width 1200px, section gap 80px, card pad 28px, element gap 8px; `--shadow-subtle`, `--shadow-subtle-2`..`5`, `--shadow-md` (no shadow on cards, `1px solid var(--color-cloud)` only); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; Tailwind `@layer`/`@apply` mapped to CSS vars + BEM

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'DM Sans',sans-serif` (weights 300-700; single-font rule, substitutes Cosmica)
- scale: `--text-caption:12px`; `--text-body:15px` (body 14-15px w400 graphite); `--text-body-lg:18px`; `--text-subheading:20px`; `--text-heading-sm:32px`; `--text-heading:40px`; `--text-heading-lg:56px`; `--text-display:64px`; hero display 56-64px w600 `line-height:1.12-1.28`; line-heights 1.0-1.8; normal letter-spacing
- icons: Google Material Symbols/Icons (right-arrow icon on dark feature block list items, empty state, modal close, input state); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary Dark (`#09090b` fill, white text, `1.5px solid #2c2e34` border, inset highlight shadow, `14px` radius, `12px 16px` pad); Ghost White (`#ffffff` fill, iron text, `1px` iron border, pill `10000px` radius, `20px` pad); Neutral Light (`#fafafa` fill, graphite text, `14px` radius, `12px 16px` pad, no border)
- card: `#ffffff` bg, `36px` radius, `1px solid var(--color-cloud)` border, `28px` pad, zero drop shadow
- other: Email input (`#ffffff` bg, graphite text, `14px` radius, `12px 16px` pad, `1px` transparent border); Tag pills: outlined (transparent, `1px` cloud border, `12px` radius, `4px 8px` pad, 13px graphite) & filled (iron bg, snow text); Ember badge (`#ff5a00` bg, white text, `12px` radius, `4px 8px` pad, 12px w500, YC-style credential chips only); Stats Block (40-56px w600 obsidian number + 14px w400 steel descriptor); Dark Feature Block (`#18181b`/`#27272a` bg, `28-36px` radius, `24px` pad, 32px w700 white headline, list items prefixed w/ right-arrow icon 20px w500 white)

## SECTIONS
- header: sticky white bar, no border, logo left, centered 14px nav links, login + dark pill CTA right
- hero: 80px vertical pad; split layout: left 56-64px w600 obsidian headline w/ rotating keyword animation; right compact email-capture form + 15px steel copy; logo strip (grayscale logos in fog 60-70% opacity, centered, even spacing, no container)
- features: 3 white cards (`36px` radius, `1px` cloud border), top half full image, bottom `28px` pad w/ 20px w600 obsidian title + outlined tag pills
- how_it_works: 3 steps (number, title, description)
- testimonials: quotes w/ author info
- pricing: 3 tiers w/ feature lists & CTAs
- faq: accordion Q&A
- cta: centered headline + CTA button
- footer: secondary links, logo, copyright
- extra: Breakthrough image section (full-bleed nature photo, 48-64px top corner radius, zero overlay/text)

## DO / DONT
- do: obsidian for all primary CTAs; 36px card radius + 1px cloud border; 14-15px DM Sans w400 graphite body; reserve ember strictly for YC/credential badges; 56-64px w600 `lh 1.12-1.28` display; pill (`10000px`) nav CTAs, `14px` inline buttons; `28px` card pad, `80px` section rhythm
- dont: no new accent colors; no card drop shadows; no display headlines <600 weight; no ember on body text/links/large fills; no container radius <12px; never break single-font DM Sans rule; no pure `#000000` (obsidian `#09090b` is darkest ink)
