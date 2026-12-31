# THEME: Caldera
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat, shadowless volcanic-mineral editorial; warm pumice/limestone canvas lit by molten ember orange (`#fc5000`) as the sole aggressive accent, Plasma Violet halftone hero blocks, Sulfur tags, and ultrabold compressed display type
- brand: invent fictional brand name, product, and English copy; never use "Caldera", its logo, trademarks, or product names

## TOKENS
- light: `--color-ember: #fc5000`; `--color-plasma-violet: #524ae9`; `--color-sulfur: #f5f28e`; `--color-limestone: #f7f6f2`; `--color-pumice: #e2e2df`; `--color-obsidian: #070607`; `--color-chalk: #ffffff`; semantic `--primary: var(--color-ember)`, `--secondary: var(--color-limestone)`, `--bg-primary: var(--color-pumice)`, `--bg-secondary: var(--color-limestone)`, `--text-primary: var(--color-obsidian)`, `--text-secondary: var(--color-obsidian)`, plus `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; canvas must be `#e2e2df` (Pumice), near-white surfaces `#f7f6f2` (Limestone); Chalk `#ffffff` reserved strictly for high-contrast on dark surfaces
- dark: dark overrides under `@media (prefers-color-scheme: dark)` and `.dark`; swap background/text tokens while enforcing contrast pairing
- shape: triple-radius system: `--radius-sm: 16px`, `--radius-md: 20px`, `--radius-lg: 40px` (cards, secondary pills), pills `800px`, inputs `100px`; `--shadow-sm: none`, `--shadow-md: none`; spacing `--spacing-4` to `--spacing-92`, element gap `16px`, card padding `40px`, section gap `80px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-pp-neue-corp-compact: 'Bebas Neue', sans-serif` (Google Fonts substitute); `--font-dm-sans: 'DM Sans', sans-serif` (weight `500` only for body/nav/buttons); `--font-system-sans-serif` fallback
- scale: hero display up to `189px` (`+0.02em` tracking, `"ss06", "ss10"` OpenType where supported); stat metric `80px+`; content card headline `26-32px` Obsidian (`letter-spacing: 0.64px`); body/nav/buttons DM Sans 500 `16px` (`14-16px` stat labels, `12-14px` Sulfur tags); date `12px` system sans Obsidian
- icons: Google Material Symbols only (social icons, close/status icons)

## COMPONENT OVERRIDES
- btn: Primary CTA (`--color-ember` fill, Obsidian text, `800px` radius, `12px 24px` padding, DM Sans 500 `16px`, brightness hover without shadow); Secondary Pill (transparent, `1.5px` Obsidian border, Obsidian text, `40px` radius, `16px` all-around padding, DM Sans 500 `16px`); Outlined Ghost Link (transparent, borderless, Obsidian text, `800px` radius, `0 12px` padding, DM Sans 500 `16px`)
- card: `40px` radius, `40px` padding, shadowless; Stat Feature Card (Ember bg, Chalk text, `80px+` Bebas Neue metric, DM Sans 500 `14-16px` label); Content Card (Limestone bg, borderless, Sulfur `800px` tag with `3-4px / 8-10px` padding in `12-14px` DM Sans 500, `26-32px` headline, `12px` date); Plasma Hero Card (Plasma Violet bg with white halftone dot overlay, `40px` radius, used sparingly)
- other: Dark-Section Input (transparent, `1.5px` Chalk border, `100px` radius, `24px` top/bottom `32px` left `64px` right padding, Chalk text, DM Sans 500, dark sections only); Dotted Divider (`1.5px dotted` Obsidian line, vertical in nav/partner strips, occasional horizontal section breaks); Partner Logo Strip (Limestone bg, `40px` radius, `40px` padding, single-row equal-height logos separated by vertical `1.5px` dotted Obsidian dividers, no individual containers)

## SECTIONS
- header: continues Pumice canvas; logo lockup left; Obsidian DM Sans 500 `16px` nav items (`9px` gaps, optional Limestone `800px` pill container); social icons + CTA + theme toggle right; `1.5px` dotted Obsidian dividers where specified
- hero: `189px` compressed display headline + Hero Halftone Block (`~50%` viewport width, `40px` radius rounded rect, Plasma Violet to Ember gradient with orange halftone dot pattern overlay)
- features: 3 Content Cards with Sulfur tags (and/or Stat Feature Card)
- how_it_works: 3 numbered steps
- testimonials: 2-3 quote cards
- pricing: 3 tiers, 1 featured tier in Ember
- faq: 4-6 questions
- cta: Final CTA with primary + secondary buttons
- footer: secondary links, Material Symbols social icons, `1.5px` dotted Obsidian dividers

## DO / DONT
- do: keep triple-radius discipline (`40px` cards, `800px` pills, `100px` inputs); feature halftone dot motif in hero; use Ember as sole aggressive accent and Sulfur for category tags; pair Bebas Neue compressed display with DM Sans 500
- dont: no shadows (`none`); no rectangular buttons; no pure `#ffffff` page canvas (must use Pumice `#e2e2df`); no extra accent colors; no Regular (400) or Bold (700) DM Sans
