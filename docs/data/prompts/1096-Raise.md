# THEME: Raise
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Sunlit open-ledger aesthetic; crisp `#ffffff` canvas, hairline cool-gray dividers, generous whitespace, typographic hierarchy, and single deep navy (`#0c2764`) as sole saturated color
- brand: Fictional brand name, product, and English copy only; never use "Open Collective", its logo, trademarks, or product names

## TOKENS
- light: `--color-collective-navy:#0c2764` (primary headings, primary CTA fill, brand mark, active nav); `--color-inkwell:#0f172b` (primary body, light-bg button text); `--color-slate-ink:#1d293d` (secondary headings, icon strokes); `--color-pencil-graphite:#314158` (tertiary headings, supporting labels); `--color-muted-slate:#45556c` (secondary body, captions); `--color-distant-mist:#62748e` (helper text, secondary icons, tertiary links); `--color-frost-border:#e2e8f0` (hairline borders, dividers); `--color-silver-whisper:#c3c6cb` (placeholders, disabled chrome, decorative dividers); `--color-paper-white:#ffffff` (canvas, cards, inputs, white buttons; `#fefefe` where near-white needed); `--color-cloud-mist:#f1f5f9` (subtle elevated surface/bands); `--color-success-green:#16a34a`; `--color-success-green-light:#dcfce7`; `--color-warning-amber:#d97706`; `--color-warning-amber-light:#fef3c7`; `--color-error-red:#dc2626`
- dark: `@media (prefers-color-scheme: dark)` & `.dark` (`localStorage` + toggle); adapt `#0c2764` navy accent & neutral scale for legible light-on-dark contrast
- shape: `--radius-sm:8px`; `--radius-md:12px` (system standard for buttons, cards, inputs, badges); `--radius-lg:16px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.05)`; `--shadow-md:rgba(0,0,0,0.1) 0px 10px 15px -3px, rgba(0,0,0,0.1) 0px 4px 6px -4px` (single shadow layer only); `--spacing-gap:16px`; card pad `32px`; section gaps `48-80px`; max-width `1200px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (Google Fonts weights `400, 500, 600, 700, 800`); OpenType `"calt" on, "rlig" on`; letter-spacing `-0.025em` across all sizes (`14px+`); line-height `1.00-1.71`
- scale: `--text-caption:14px`; `--text-body-sm:16px`; `--text-body:18px`; `--text-subheading:20px`; `--text-heading-sm:32px`; `--text-heading:40px`; `--text-heading-lg:60px`; `--text-display:72px`; status pill `12px` wt `600` uppercase
- icons: Google Material Symbols outlined, `1.5-2px` stroke weight, in `#0f172b` or `#62748e`; never filled or multicolored

## COMPONENT OVERRIDES
- btn: `12px` radius; `.btn-primary` filled `#0c2764` navy + white text (`8px 16px` pad in nav, `16px/600`); `.btn-ghost` transparent `#0f172b` text; `.btn-outline` `#ffffff` fill + `1px` `#e2e8f0` border; `.btn-danger` distinct in both themes
- card: `#ffffff` surface, `1px` `#e2e8f0` Frost Border, `12px` radius, `32px` pad, single standard shadow layer
- other: Status Pill Badge: `12px` radius, ~`2px 8px` pad, Inter `12px/600` uppercase tight tracking (`APPROVED` `#dcfce7` bg / `#16a34a` text; `PENDING` `#fef3c7` bg / `#d97706` text, low-saturation only); Inputs: `12px` radius, `1px` `#e2e8f0` border, `#0f172b` text, `#62748e` placeholder; Avatars: circular initials or neutral gray

## SECTIONS
- header: Sticky `#ffffff` bar, `1px` `#e2e8f0` bottom border; left: navy 'C' logomark + wordmark (`#0f172b`, `16px/600`); center: links (`16px/500` `#0f172b` + Material chevron-down); right: ghost 'Log In', filled navy 'Sign Up', theme toggle; mobile hamburger
- hero: Centered stack directly on `#ffffff` (no panel); 2-line headline Inter `60-72px` wt `800` `#0c2764`, tracking `-0.025em`, lh `1.00-1.20`; subtext `18px/400` `#314158` lh `1.63` max-w `640px`; primary navy + secondary ghost CTAs; below: Expense Approval Card (left) & Balance Summary Card (right) overlapping a CSS watercolor placeholder (soft pink/gray gradient washes, organic border-radius, no defined container)
- features: 3-col grid (`1-col` <640px, `2-col` 640-1024px); card with Material Symbol (navy or `#62748e`), heading (`#1d293d`, `20px/600`), body (`#45556c`, `16px/400`)
- how_it_works: 3-step horizontal flow (vertical mobile); navy circle number badge + Material Symbol + heading + description, connected by hairline `#e2e8f0` line/arrow
- testimonials: 2-3 card grid; quote (`#0f172b`, `18px/400`), author (`#0f172b`, `16px/600`), role/company (`#62748e`, `14px/400`), circular avatar placeholder
- pricing: 3-col tiers; middle highlighted (`2px` `#0c2764` border, elevated shadow, "Most Popular" status pill, filled navy CTA); others outlined; plan name, display navy price, muted billing period, check-icon list
- faq: Accordion with `1px` `#e2e8f0` dividers; question (`#0f172b`, `18px/600`) + chevron-down, answer (`#45556c`, `16px/400`)
- cta: Centered headline (`#0c2764`, `40px/700`), subtext (`#314158`, `18px/400`), primary CTA on `#ffffff` or `#f1f5f9` Cloud Mist band
- footer: `#ffffff` bg, `1px` `#e2e8f0` top border; brand + tagline, Product/Company/Resources/Legal link columns, Material Symbol social icons; bottom bar copyright (`#62748e`, `14px`) + secondary links
- extra: Hero Composition Cards (`12px` radius, `32px` pad, `1px` `#e2e8f0`): (1) Expense Approval Card: `32px` circular avatar, title (`16px/600` `#0f172b`), category (`14px/400` `#45556c`), timestamp (`#62748e`), right-aligned amount + currency + status pill + Approve/Reject group when pending; (2) Balance Summary Card: labels (`14px/500` `#45556c`), values (`32px/700` `#0f172b` + lighter USD), `16-24px` vertical stack, typographic hierarchy only

## DO / DONT
- do: Keep `#0c2764` as sole saturated hue (only tiny muted status badges depart); enforce `12px` radius on buttons/cards/inputs/badges; use `32px` card padding & `48-80px` section gaps; build hierarchy via Inter `400-800`; use `#0f172b` body text
- dont: No extra saturated colors; no heavy elevation, glow, or multi-layer shadows; no second display typeface; no colored panel/gradient behind hero headline; no `4px`/`8px` radii on buttons/cards; no pure `#000000` text; no charts/gradients in balance card; no sidebars, mega-menus, or dark sections in light mode
