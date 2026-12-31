# THEME: CRM Copper Sand
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern SaaS CRM; clean, analytical; modular light cards floating on warm sand canvas; high-contrast copper header; CSS-drawn charts; focus on commercial activity (pipeline, contacts, deals)
- brand: fictional SaaS CRM in English (e.g. "Copperline") used consistently; concrete SaaS copy; no lorem ipsum

## TOKENS
- light: `--primary:#C08532` (copper); `--on-primary:#111827` (fixed graphite text on copper, never flips with theme); `--secondary:#111827` (graphite); `--bg-primary:#F2F1ED` (sand canvas, never pure white); `--bg-secondary:#FEFEFE` (card surfaces, never `#ffffff`); `--bg-inverse:#111827` (footer); `--text-primary:#111827`; `--text-secondary:#4B5563`; `--text-muted:#6B7280` (placeholders/meta/disabled only, never body); `--text-on-inverse:#F2F1ED`; `--text-success:#16A34A`; `--text-error:#DC2626`; `--border-default:#E5E1D8` (sand-tinted); `--border-success:#16A34A`; `--border-error:#DC2626`; optional aliases `--crm-primary:var(--primary)`, `--crm-neutral:var(--bg-primary)`
- dark: cascade `:root` (`color-scheme:light`), `@media (prefers-color-scheme:dark)`, `:root.light`/`:root.dark` (no flash); `--bg-primary:#111827`; `--bg-secondary:#1F2937`; `--bg-inverse:#0B1220`; `--text-primary:#F2F1ED`; `--text-secondary:#9CA3AF`; `--text-muted:#9CA3AF`; `--border-default:#374151`; `--shadow-md:0 18px 45px rgba(0,0,0,0.5)`; keep `--primary:#C08532` and `--on-primary:#111827` unchanged
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:20px`; `--radius-card:var(--radius-md)`; `--shadow-sm:0 6px 16px rgba(15,23,42,0.06)`; `--shadow-md:0 18px 45px rgba(15,23,42,0.08)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; all animations (shimmer, chart growth, accordion, modal) disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Geist:wght@300..800`; `--font-base:'Geist',system-ui,-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif`; custom CSS only (no Tailwind, external frameworks, or CDNs)
- scale: body `letter-spacing:-0.15px`; display headings tighten to `-0.02em`
- icons: `Material+Symbols+Rounded` (`opsz,wght,FILL,GRAD@20..48,300..600,0..1,0`, `'FILL' 0,'wght' 400,'GRAD' 0,'opsz' 24`) substituting source spec "Hugeicons" with clean weight-400 outlined geometry; glyphs: `dark_mode`/`light_mode`, `menu`/`close`, `view_kanban`, `contacts`, `monitoring`, `upload`, `insights`, `format_quote`, `star`, `check_circle`, `error`, `expand_more`, `alternate_email`, `rss_feed`, `public`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (copper bg + `--on-primary` graphite text), `.btn--secondary` (graphite bg + sand text), `.btn--ghost`, `.btn--inverse` (graphite bg + sand text on copper CTA band), `.btn--danger` (`#DC2626`, distinct in both themes); focus ring contrasts surface (copper on cards, graphite on copper header)
- card: `.card--highlight` (2px copper border + "Most popular" copper badge with `--on-primary` text); `.card--skeleton` shimmer; `.card__empty` (Material icon + guidance); `:focus-within` border shifts to copper
- other: Book-a-demo modal (graphite-tinted backdrop, fade+scale from `0.96`, loading -> `check_circle` success panel); CSS-only `.chart__bar` bar charts (`%` heights, `align-items:flex-end`, reveal growth animation, per-bar `aria-label`); strict BEM (only non-BEM classes: `.dark`, `.light`, `.material-symbols-rounded`, `.visually-hidden`)

## SECTIONS
- header: sticky `.header` with fixed copper bg (`--primary`) + `--on-primary` graphite text in both themes; icon + wordmark; links Features, How It Works, Pricing, FAQ (`scroll-margin-top`); theme toggle; CTA opening Book-a-demo modal
- hero: 2-part layout: copy block (eyebrow, H1, subheadline, "Start free trial" -> Pricing scroll, "Book a demo" -> modal) beside sand dashboard preview mockup (Pipeline card with stages/deal counts/progress bars; Activities feed card; CSS Revenue bar chart card) + compact stats row (win-rate lift, active teams, avg response time); Activities card shows `.card--skeleton` ~800ms on load then populates from `script.js` array (or `.card__empty` "No activity yet" if empty)
- features: 3 equal-height cards (`stretch`): Pipeline Management (`view_kanban`), Contact Intelligence (`contacts`), Activity Tracking & Analytics (`monitoring`) with circular copper-tinted icon chip + H3 + description
- how_it_works: 3 steps (01/02/03) with icon badges (`upload` -> `view_kanban` -> `insights`), desktop connector line, vertical stack on mobile
- testimonials: 3 cards with `format_quote`, 5 `star` icons (`aria-label="Rated 5 out of 5"`), quote on pipeline visibility/closing deals, CSS initials-avatar circle, name + role/company
- pricing: Monthly/Annual segmented toggle (`aria-pressed`, ~20% annual discount, `aria-live="polite"` price updates); 3 tiers (Starter $19, Professional $49 `.card--highlight` "Most popular", Enterprise $99 or "Custom") per-user/month, `check_circle` in `--text-success`, wired to trial scroll or demo modal
- faq: 5-6 Q&As (free trial, data import/migration, integrations, security, cancellation, support) with rotating `expand_more` chevron
- cta: full-width fixed copper band with `--on-primary` graphite heading + subcopy, `.btn--inverse` primary CTA, underlined graphite "Book a demo" link
- footer: `--bg-inverse` graphite band + `--text-on-inverse` sand text; 4 columns (Product, Company, Resources, Legal); newsletter `.input-group` with validation + `aria-live` + loading submit; accessible icon-only social buttons (`alternate_email`, `rss_feed`, `public`); copyright

## DO / DONT
- do: keep `--on-primary` (`#111827`) text on every fixed copper surface (`#C08532`) in both themes; use `#FEFEFE` for light cards and `#F2F1ED` for sand canvas; comment flex exceptions (`stretch`, `flex-end`)
- dont: use `#9CA3AF` for body text or `#FFFFFF` on light surfaces; flip copper header/CTA text to light in dark mode; use inline SVGs, icon packages, Tailwind/external CSS frameworks, or lorem ipsum
