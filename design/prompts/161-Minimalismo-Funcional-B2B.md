# THEME: Functional Minimalism B2B
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ digital productivity; clean, professional, minimalist, data-driven; abundant white space, subtle micro-interactions, soft shadows, corporate blue accents, readability and clarity first
- brand: fictional B2B project management SaaS platform; invent one consistent product name (e.g., "FlowMetric"); coherent fictional English copy, authors, companies, and USD pricing

## TOKENS
- light: default; `--primary: #007BFF` (corporate blue: links, large text, icons, accents); `--primary-strong: #0063CC` (AA-safe blue for white-text button fills); `--secondary: #6C757D`; `--bg-primary: #FEFEFE` (page canvas, never `#FFFFFF`); `--bg-secondary: #F8F8F8` (alternating sections, subtle surfaces); `--bg-surface: #FFFFFF` (elevated cards only); `--text-primary: #212529`; `--text-secondary: #6C757D`; `--text-success: #28A745`; `--text-error: #DC3545`; `--accent: #FFC107` (mustard: badge/background use only with `--text-primary` text); `--border-default: #E6E8EA`; `--border-error: #DC3545`; `--border-success: #28A745`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark`); `--bg-primary: #15181C`; `--bg-secondary: #1E2228`; `--bg-surface: #23272E`; `--text-primary: #F8F9FA`; `--text-secondary: #ADB5BD`; `--primary: #4DA3FF` (dark text `#15181C` on `#4DA3FF` buttons); `--border-default: #33383F`; shadows `0 8px 24px rgba(0,0,0,0.45)`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: 0 2px 4px rgba(0,0,0,0.05)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.08)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`; `.container` max-width ~1200px
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: 0.3s ease-in-out`; `--ease-standard: ease-in-out`; subtle micro-interactions only (hover lifts, icon color shifts, 180deg chevron rotation, soft shadow elevation; prefer explicit property transitions over `transition: all`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (Google Fonts weights 400, 500, 600, 700)
- scale: H1 ~48-56px desktop / ~32-40px mobile; leading 1.2 headings / 1.6 body; body 16-18px
- icons: Google Material Symbols Outlined via `.icon-minimal` (20-24px, `currentColor`, no decorative effects)

## COMPONENT OVERRIDES
- btn: `--radius-sm`; `.btn--primary` uses `--primary-strong` (`#0063CC`) + white text in light (`#4DA3FF` + `#15181C` in dark); `.btn--secondary` transparent + `--border-default` + `--text-primary`; `.btn--loading` disables interaction without changing dimensions; `.btn--danger` uses `--text-error`
- card: `--bg-surface` (light) / `--bg-secondary` (dark), 1px `--border-default`, `--radius-md`, `.card-shadow` (`--shadow-sm` + 1px `--border-default`); interactive hover `translateY(-2px)` + `--shadow-md`; define `.card__skeleton` and `.card--empty`
- other: clean token-driven custom CSS in `style.css` + BEM (permitted non-BEM utilities: `.section-spacing` >=96px desktop / >=64px mobile vertical rhythm, `.icon-minimal`, `.card-shadow`, `.container`); skip-to-content link; `scroll-margin-top` on anchor targets; progressive enhancement without JS

## SECTIONS
- header: sticky solid `--bg-primary` + `--border-default` bottom border (`--z-dropdown`); product name + small Material Symbol logo, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), sun/moon theme toggle, compact `.btn--primary` "Get started"; mobile collapses behind hamburger or reduces to logo + toggle + CTA
- hero: `.section-spacing` whitespace; optional eyebrow badge ("New: AI-assisted sprint planning"), H1 value prop, 1-sentence subhead, `.btn--primary` "Start free trial" + `.btn--secondary` "See how it works" (anchor or optional "Watch demo" modal), minimal stat chips ("10,000+ teams", "99.9% uptime", "4.9/5 rating"); visual: CSS-composed dashboard mockup (kanban columns, task cards, bar chart) from tokenized DOM elements
- features: 1 col mobile -> 3 cols >=1024px (`align-items: stretch` commented exception); 3 `.card`s (Project & task management, Real-time analytics & reporting, Team collaboration) with Material Symbol in tinted circle, H3, 2-3 sentences
- how_it_works: 3 steps (01/02/03: number, Material Symbol, H3, short copy) in horizontal row with styled DOM connecting line desktop -> vertical stack mobile
- testimonials: 3 quote `.card`s with 5 `star` icons (`aria-label`), quote, CSS circle initials avatar (e.g. "JD"), name, role, company
- pricing: 3 tiers: Starter (Free), Professional (elevated, `--primary` border + `--accent` `#FFC107` "Most popular" badge with `--text-primary` text, `.btn--primary`), Enterprise (`.btn--secondary`); monthly USD price + check feature lists; optional keyboard-operable monthly/annual toggle (`aria-pressed`)
- faq: 5-6 Q&As (security, pricing, integrations, onboarding, support) via `<details>/<summary>` or button ARIA accordion; chevron rotates 180deg on open
- cta: full-bleed `--primary`/deep-blue band with light text in both themes; H2, 1 supporting sentence, `.input-group` email capture + `.btn--primary` submit + `aria-live` feedback + privacy microcopy
- footer: brand block (logo + 1-line description), 3-4 link columns (Product, Company, Resources, Legal), Material Symbol social icons (`aria-label`), dynamic JS copyright year

## DO / DONT
- do: use `--primary-strong` (`#0063CC`) for white-text buttons in light mode; reserve `#FFFFFF` strictly for `--bg-surface` cards while `--bg-primary` is `#FEFEFE`; keep transitions subtle (0.3s ease-in-out)
- dont: use `#FFC107` yellow as text on light backgrounds; use `#007BFF` with white text for body-size buttons; use parallax or heavy autoplaying animations; mix raw Tailwind utility classes with custom BEM classes
