# THEME: Salesforce Lightning (SLDS)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Salesforce Lightning (SLDS): claude-artisan/flat-platform, 2015-present, Corporate & SaaS; dense enterprise layout, hairline-bordered surfaces, token-driven theming, utility icons, neutral professional palette (no gradients, no decorative illustrations)
- brand: Fictional enterprise SaaS CRM platform (e.g. "Vertex CRM"); professional enterprise-SaaS English copy, realistic USD per-user/month pricing, real names/roles/companies, no lorem ipsum

## TOKENS
- light: `--primary:#0176d3`; `--secondary:#04844b`; `--bg-primary:#f3f3f3`; `--bg-secondary:#ffffff` (SLDS waiver of `#fefefe` rule applies ONLY to `--bg-secondary`; extra near-whites use `#fefefe`); `--bg-surface-strong:#f4f6f9`; `--text-primary:#181818`; `--text-secondary:#706e6b`; `--text-success:#04844b`; `--text-error:#ba0517`; `--border-default:#dddbda`; `--border-error:#ba0517`; `--border-success:#04844b`; `--brand-rule:var(--primary)`
- dark: Under `@media (prefers-color-scheme: dark)` and `html.dark` (verify >=4.5:1 WCAG AA): `--bg-primary:#181818`; `--bg-secondary:#232323`; `--bg-surface-strong:#2e2e2e`; `--text-primary:#f3f3f3`; `--text-secondary:#b0afab`; `--primary:#1b96ff`; `--text-success:#4bca81`; `--text-error:#fe5c4d`; `--border-default:#333333`; filled primary buttons switch to dark text (`#181818`) on `#1b96ff`
- shape: `--radius-sm:4px`; `--radius-md:4px`; `--radius-lg:8px`; `--radius-pill:999px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.10)`; `--shadow-md:0 2px 6px rgba(0,0,0,0.12)`; `--shadow-lg:0 4px 14px rgba(0,0,0,0.14)`; dense SLDS spacing (`--space-1:4px` through `--space-24:88px`, `--spacing-gap:var(--space-4)`)
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `'Salesforce Sans', 'Inter', system-ui, sans-serif`; load **Inter** from Google Fonts and bind to `--font-base`/`--font-display` (Salesforce Sans is not on Google Fonts)
- scale: Dense CRM sizing: `--text-xs:0.75rem`; `--text-sm:0.8125rem`; `--text-base:0.875rem` up through `--text-5xl:3.25rem`; fluid `clamp()` for display sizes
- icons: Google Material Symbols (Outlined) via `<link>`; nav mark, mobile menu, theme toggle, feature tiles, arrow links, step icons, quote icon, filled star ratings ("Rated 5 out of 5"), table check/close icons, accordion chevron (rotates 180deg), validation icons; zero inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `.btn` neutral (surface bg, hairline border, `--shadow-sm`, hover shifts to `--bg-surface-strong` light / darker surface dark + `--shadow-md`); `.btn--primary` filled `--primary` + white text (light) / `#181818` text (dark); `:focus-visible` `outline:2px solid var(--primary); outline-offset:1px`; `.btn--danger` distinct in both themes
- card: `.card` `--bg-secondary`, 1px hairline border, **3px top rule in `--brand-rule`** (SLDS signature move on nav and every card container: features, steps, testimonials, pricing, FAQ, CTA), `--radius-sm`, `--shadow-sm`; hover `translateY(-2px)` only on interactive cards; `.card--skeleton` shimmer CSS if async added
- other: Custom CSS ONLY (NO Tailwind; extend `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`, strict BEM); pill-shaped `.badge` with tinted backgrounds in both themes (`.badge--success`, `.badge--neutral`, `.badge--error`); `.input` focus `box-shadow:0 0 0 1px var(--primary)`; optional "Watch demo" dialog at `--z-modal` if included

## SECTIONS
- header: Sticky (`--z-dropdown`), 3px `--brand-rule` / hairline border; Material Symbol + wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, neutral "Sign in" `.btn`, primary "Get started" `.btn--primary`; mobile Material Symbol menu toggles dropdown (`--z-dropdown`)
- hero: Pill `.badge` ("New"), `h1`, copy, primary CTA + secondary "Watch demo" CTA, plus static product-preview `.card` containing an **SLDS-style data table** ("Recent opportunities": Name, Stage, Amount, Close date; 3-4 rows, hairline borders, `--bg-surface-strong` striped rows, `.badge--success`/`.badge--neutral`/`.badge--error` stage badges)
- features: 3 cards in responsive grid; Material Symbol in tinted square, title, description, "Learn more" link + arrow icon; hover lift & focus-within
- how_it_works: 3 numbered steps (`01/02/03`) connected by a hairline rule on desktop (vertical stack on mobile), pairing an icon with title and copy
- testimonials: 3 `.card`s: quote Material Symbol, quote, CSS initials-circle avatar (no external images), name, role, company, 5 filled star Material Symbols ("Rated 5 out of 5")
- pricing: 3 tier `.card`s (middle "Most popular" `.badge` + stronger primary border, `.btn--primary`, neutral elsewhere) + compact **SLDS-style comparison table** below tiers (hairline borders, striped rows, check/close Material Symbols per feature)
- faq: 5-6 enterprise questions (security, integrations, migration, pricing, support, compliance) inside a `.card` with 3px top rule; rotating 180deg chevron, hairline dividers
- cta: Full-width `--bg-surface-strong` band containing a `.card` with heading, copy, email-capture form + inline success confirmation
- footer: Hairline top border; brand blurb, columns (Product, Company, Resources, Legal), newsletter input, bottom copyright + legal links in `--text-secondary`

## DO / DONT
- do: Apply 3px brand-blue top rule + 1px hairline borders across nav and every card container; keep 4px flat radii, 0.875rem base type, compact spacing, and pill-shaped tinted badges
- dont: Do NOT use Tailwind, rounded-organic shapes, gradients, decorative illustrations, large hero imagery, or non-token colors
