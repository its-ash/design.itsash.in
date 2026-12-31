# THEME: Linear Precision Dark
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 dark-mode-first machined precision-engineering aesthetic; near-black canvas, hairline translucent white-alpha borders, indigo-violet sole chromatic accent, multi-layered inset shadows, Inter Variable cv01/ss03 weight 510
- brand: original fictional SaaS project-tracking / workflow platform for engineering teams; realistic, consistent English copy; no lorem ipsum

## TOKENS
- light: `[data-theme="light"]` + `@media (prefers-color-scheme: light)` low-glare adaptation; `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#f5f6f7`; `--bg-surface:#ededee`; `--bg-header:rgba(254,254,254,0.72)`; `--text-primary:#17181a`; `--text-secondary:rgba(23,24,26,0.64)`; `--primary:#525dbe`; `--secondary:#5e6ad2`; `--accent-hover:#4c56b8`; `--border-default:rgba(8,9,10,0.08)`; `--border-strong:rgba(8,9,10,0.12)`; `--fill-subtle:rgba(8,9,10,0.02)`; `--fill-ghost:rgba(8,9,10,0.04)`; `--fill-ghost-hover:rgba(8,9,10,0.07)`; `--shadow-sm:0 1px 2px rgba(8,9,10,0.08), inset 0 1px 0 rgba(255,255,255,0.6)`; `--shadow-md:0 12px 32px rgba(8,9,10,0.12), 0 2px 8px rgba(8,9,10,0.08), inset 0 1px 0 rgba(255,255,255,0.7)`
- dark: canonical `:root` default; `--bg-primary:#08090a`; `--bg-secondary:#0f1011`; `--bg-surface:#191a1b`; `--bg-header:rgba(8,9,10,0.72)`; `--text-primary:#f7f8f8`; `--text-secondary:rgba(247,248,248,0.64)`; `--text-success:#4cc38a`; `--text-error:#f26d6d`; `--primary:#5e6ad2`; `--secondary:#7170ff`; `--accent-hover:#828fff`; `--border-default:rgba(255,255,255,0.05)`; `--border-strong:rgba(255,255,255,0.08)`; `--border-error:rgba(242,109,109,0.5)`; `--border-success:rgba(76,195,138,0.5)`; `--fill-subtle:rgba(255,255,255,0.02)`; `--fill-ghost:rgba(255,255,255,0.04)`; `--fill-ghost-hover:rgba(255,255,255,0.07)`
- shape: `--radius-sm:6px`; `--radius-md:8px`; `--radius-lg:12px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.45), inset 0 1px 0 rgba(255,255,255,0.04)`; `--shadow-md:0 12px 32px rgba(0,0,0,0.50), 0 2px 8px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,255,0.05)`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem, 10vw, 7.5rem)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:140ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.16, 1, 0.3, 1)`; `prefers-reduced-motion` reduces transitions/animations to `0.01ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter:opsz,wght@14..32,100..900` (`--font-base:'Inter', system-ui, sans-serif`); `font-feature-settings:'cv01', 'ss03'`
- scale: `--weight-ui:510` (body default); `--weight-heading:590`; `--tracking-display:-0.022em` (-1.584px at 72px); `--tracking-heading:-0.018em`; `--tracking-body:-0.003em`; Hero H1 `clamp(2.5rem, 7vw, 4.5rem)` max 2 lines; H2 `2rem-2.5rem`; H3 `1.125rem`; eyebrow `0.75rem` uppercase weight 590 tracking `0.08em`; body `1rem/1.6`; `<meta name="theme-color" content="#08090a">`
- icons: Google Material Symbols Rounded (`opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200`, `FILL 0, wght 500, GRAD 0, opsz 24`, `aria-hidden="true"`); signature `dark_mode`/`light_mode`, `menu`, `arrow_forward`, `format_quote`, `check`, `expand_more`, `progress_activity`, `close`

## COMPONENT OVERRIDES
- btn: `font-weight:590`, `--radius-md`; `.btn--primary` (`--primary` fill, `#fefefe` label; darken fill locally to `#525dbe` if needed for >=4.5:1 AA, never lighten label); `.btn--ghost` (`--fill-ghost`, `--border-strong`, hover `--fill-ghost-hover`); `.btn--danger` distinct red in both themes; `.btn--lg`/`.btn--sm`; `:focus-visible` `0 0 0 2px var(--bg-primary), 0 0 0 4px var(--accent-hover)`; feedback reverts ~3s
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `1.5rem` padding; interactive hover `translateY(-2px)`, border `rgba(255,255,255,0.1)`, `--shadow-md`; `:focus-within` border `rgba(94,106,210,0.55)`
- other: `.input` (`--bg-surface`, `--border-strong`, `min-height:44px`, focus indigo border + `0 0 0 3px rgba(94,106,210,0.25)`); `.accordion__trigger` hover `--fill-subtle`, `grid-template-rows:0fr->1fr` single-open in JS; no unrequested modals; strict BEM, no visual utility classes in HTML (Tailwind only via `@layer`/`@apply` in `style.css` or clean custom CSS); `overflow-x:clip` on `html, body`

## SECTIONS
- header: `position:sticky`, height 64px, `--bg-header`, `backdrop-filter:blur(12px)`, `border-bottom:1px solid var(--border-default)`, `--z-dropdown`; Material Symbol + weight-590 tight-tracked wordmark, 5 anchor links (`scroll-margin-top:5rem`), theme toggle (`theme-preference`), `.btn--sm` primary CTA, `<1024px` `menu` mobile panel
- hero: centered col; optional announcement pill (`--border-strong`, `--fill-ghost`, 999px radius + `arrow_forward`); display H1 (<=2 lines); 36rem max-width `--text-secondary` subhead; `.btn--primary--lg` + `.btn--ghost--lg`; 3-stat social proof row with hairline dividers; simulated product UI panel built purely from `div`s (window bar with neutral dots, sidebar, content rows, chips with 1 indigo accent chip, `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-md`) over radial indigo glow (`alpha<=0.15`), zero images
- features: centered eyebrow + H2 + lede; 1->3 col grid (`>=1024px`); `.card--feature` with 36px `--radius-sm` `--fill-ghost` bordered icon tile + `--accent-hover` icon, H3, `--text-secondary` copy
- how_it_works: 3 steps `01`/`02`/`03` (weight 590, `--accent-hover`), icon, H3, copy; desktop 3-col grid joined by horizontal hairline connector with small indigo node dots; mobile vertical stack with left rail line
- testimonials: 1->3 col (`>=1024px`); `format_quote`, `blockquote` (0.9375-1rem), hairline divider, 40px initials circle (`--fill-ghost`, `--border-strong`, weight 590), `--text-primary` name + `--text-secondary` role/company
- pricing: 3 tiers; middle `.card--pricing--featured` (`rgba(94,106,210,0.6)` border, indigo "Most popular" pill with `#fefefe` text, desktop `translateY(-4px)` + `--shadow-md`); 2.5rem weight-590 price, hairline divider, `--accent-hover` `check` feature list, full-width CTA (primary on featured, ghost elsewhere), billing footnote
- faq: centered max-width 48rem; 5-6 single-open accordion items, first item open by default
- cta: `.cta-panel` (`--bg-secondary`, `--border-default`, `--radius-lg`, `clamp()` padding, subtle indigo radial glow); 2.25rem H2, copy, inline `>=640px` email `.input-group` + primary button (1.2s `.is-loading` -> `--text-success` + check), microcopy "Free 14-day trial · No credit card required."
- footer: `--bg-secondary`, top hairline border; brand col (logo, 1-line tagline, social text links) + 3 link groups (Product, Company, Resources, 4-5 links each); bottom bar with dynamic © year + Privacy, Terms, Status, Security (`--text-secondary`->`--text-primary` + underline on hover)

## DO / DONT
- do: restrict chromatic color strictly to indigo/violet (`#5e6ad2`, `#7170ff`, `#828fff`) plus functional success/error states; keep radial glows at `alpha<=0.15` behind Hero UI & CTA panel only
- dont: add unrequested modals; use pure `#ffffff` in light mode; put visual utility classes in HTML; omit weight `510` or `'cv01', 'ss03'`
