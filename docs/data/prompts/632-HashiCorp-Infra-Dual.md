# THEME: HashiCorp Infra Dual
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 enterprise cloud infrastructure; dual-mode rhythm alternating clean light bands with `#15181e` dark bands (Hero, Final CTA); 4 product accent colors; ultra-light dual-layer micro-shadows; tight 2-8px corners (default 5px); uppercase 13px/1.3px-tracked section eyebrows.
- brand: enterprise DevOps, platform engineering, and cloud infrastructure platform; confident English enterprise copy.

## TOKENS
- light: `--bg-primary: #fefefe` (never `#ffffff` for large light surfaces; reserve `#ffffff` for text on dark bands); `--bg-secondary: #f1f2f3` (Light Gray band + card surfaces); `--bg-band-dark: #15181e`; `--primary: #000000`; `--terraform-purple: #7b42bc`; `--vault-yellow: #ffcf25`; `--waypoint-teal: #14c6cb`; `--vagrant-blue: #1868f2`; define AA-darkened text/icon variants of accents on light.
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` + `localStorage`; preserves dual-band alternation: light bands become elevated dark `#1a1e25`, dark bands deepen to `#0d0f13`; lighter accent text/icon variants (`#a97ce0` purple, `#ffd75e` yellow) for AA; black-based micro-shadows; paired `--border-default`, `--border-error`, `--border-success`, `--text-error`, `--text-success`.
- shape: tight radii `--radius-sm: 2px`, `--radius-md: 5px` (default), `--radius-lg: 8px` (no pills, no large rounds); dual-layer micro-shadows only (`0 1px 1px rgba(97,104,117,0.05), 0 2px 4px rgba(97,104,117,0.05)`); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', system-ui, -apple-system, sans-serif` (closest Google Fonts match to HashiCorp Sans) with `font-feature-settings: 'kern'` always enabled.
- scale: headings weight 600-700, tracking `-0.01em` to `-0.02em`; hero H1 fluid `clamp(2.75rem, 5vw + 1.5rem, 5.125rem)` (82px desktop, weight 600); relaxed body `line-height: 1.63-1.69`; `.label-eyebrow` 13px, weight 600, `letter-spacing: 1.3px`, uppercase on every section.
- icons: Google Material Symbols only (feature icons, step markers, quote marks, FAQ chevrons, footer social icons, theme toggle, button arrows, spinners).

## COMPONENT OVERRIDES
- btn: `--radius-md` (5px), weight 600; `.btn-primary` (black on light bands / white on dark bands), `.btn-secondary` (outlined), product variants (`.btn-terraform`, `.btn-vault`, etc.), and `.btn-danger` distinct in both themes.
- card: `--bg-secondary`, `--border-default`, dual-layer micro-shadow, `--radius-lg` (8px).
- other: footer newsletter `.input-group`; "Request a demo" modal triggered by Final CTA secondary action.

## SECTIONS
- header: sticky; wordmark, anchor nav (Features, How It Works, Pricing, FAQ), theme toggle.
- hero: dark band (`#15181e` / `#0d0f13`); uppercase eyebrow, fluid 82px H1, relaxed subcopy, primary + secondary CTAs, subtle CSS-only product-color gradient edge or accent bar (no images).
- features: white band (`#fefefe`); 3 cards, each with one product accent (Terraform Purple `#7b42bc`, Vault Yellow `#ffcf25`, Waypoint Teal `#14c6cb`) as a 2px top border + tinted icon, uppercase eyebrow, title, body.
- how_it_works: Light Gray band (`#f1f2f3`); 3 numbered steps `01`/`02`/`03` with uppercase labels and connecting line.
- testimonials: white band (`#fefefe`); 3 cards with quote icon, quote, CSS-styled initials block (no external images), role, company.
- pricing: white band (`#fefefe`); 3 tiers; middle tier featured with accent border and "Most popular" badge; price + billing period, check-icon feature list, per-tier CTA.
- faq: accessible accordion (`aria-expanded` buttons, rotating chevrons, animated panels).
- cta: dark band (`#15181e` / `#0d0f13`); secondary "Request a demo" action opens modal.
- footer: near-black band; brand + newsletter column, 4 secondary link columns (Product, Resources, Company, Legal), copyright, Material social icons.

## DO / DONT
- do: keep dual-band contrast alternation intact in dark mode (`#1a1e25` vs `#0d0f13`); enable `font-feature-settings: 'kern'`; use dual-layer micro-shadows only.
- dont: never use heavy shadows, pill shapes, or >8px radii; never use pure `#ffffff` for large light surfaces (use `#fefefe`); never use full-saturation accents as small text on light without AA-darkened variants.
