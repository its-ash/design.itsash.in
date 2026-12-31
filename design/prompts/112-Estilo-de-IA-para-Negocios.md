# THEME: Business AI Style (Estilo de IA para Negocios)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS; 2026+ Business Intelligence; professional, data-driven, user-centric, intuitive, connected, efficient; business blue accents, subtle AI glows, sales progress animations
- brand: Fictional sales AI / CRM intelligence platform in realistic English; no lorem ipsum

## TOKENS
- light: `:root` default; `--primary: #00A1E0` (Business Blue); `--primary-dark: #0077B6` (small text, links, hover for AA); `--secondary: #800080` (Purple AI glow/highlights); `--text-success: #008000`; `--border-success: #008000`; `--accent-warning: #FFA500` (progress bars/highlights); `--accent-dark: #000000`; `--bg-primary: #fefefe` (exception over `#FFFFFF`); `--bg-secondary: #F2F2F2`; `--text-primary: #333333`; `--text-secondary: #555555`; `--text-error: #D32F2F` (sole permitted red extension); `--border-error: #D32F2F`; `--border-default: #E0E0E0`; soft section gradient `linear-gradient(to bottom, #F8F8F8, #fefefe)`
- dark: `.dark` and `@media (prefers-color-scheme: dark)` (mandatory override even though source marks dark mode optional); `--bg-primary: #12181D`; `--bg-secondary: #1C242B`; `--text-primary: #F2F2F2`; `--text-secondary: #AEBAC4`; `--primary: #33B3E6`; `--primary-dark: #66C4EE`; `--border-default: #2E3840`; adjust shadow/glow opacities and footer surfaces for AA contrast
- shape: `--radius-sm: 4px` (base), `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm: 0 2px 5px rgba(0,0,0,0.08)`, `--shadow-md: 0 8px 24px rgba(0,0,0,0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`; `max-width: 1200px` centered container
- motion: `--transition-fast: 0.15s ease-in-out`, `--transition-normal: all 0.3s ease-in-out`, `--ease-standard: ease-in-out`; IntersectionObserver staggered fade-up reveals + sales progress animations (bars, conic ring, counting numbers) disabled under `prefers-reduced-motion` (snap to final values)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: "Inter", "Helvetica Neue", Helvetica, Arial, sans-serif` (Google Fonts Inter 400/500/600/700/800; Helvetica/Arial in fallback stack only)
- scale: clean sans-serif hierarchy; mobile-first breakpoints ~768px, ~1024px
- icons: Google Material Symbols (Rounded); signatures: `insights` (logo), `dark_mode`/`light_mode` (theme toggle), `star`, `check`, `check_circle`, `error`, `expand_more`

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-sm)`, font-weight 600; `.btn--primary` darkens to `--primary-dark` on hover; `.btn--secondary`, `.btn--ghost`, `.btn--danger` (if added); CSS border spinner or animated Material icon on `.btn--loading`
- card: `--bg-secondary` or `#fefefe`, `1px solid var(--border-default)`, `--shadow-sm`, `--radius-md`
- other: required classes `.data-dashboard-animation` (Hero dashboard) and `.workflow-diagram` (How It Works); all charts, progress rings, diagrams, and workflow connectors must be pure CSS (divs, flexbox, gradients, pseudo-elements; no SVG, no chart libraries); modal not required unless added

## SECTIONS
- header: sticky; `insights` icon + wordmark logo; anchor nav (Features, How It Works, Pricing, FAQ); mandatory theme toggle (`dark_mode`/`light_mode`, `aria-pressed`, `localStorage`); compact CTA; mobile hamburger `<button>`
- hero: 2-col flex (stacks mobile); left: eyebrow badge "AI-Powered Sales Intelligence", H1, subheadline, "Start Free Trial" primary + "Book a Demo" ghost, trust line "Trusted by 2,000+ sales teams"; right: `.data-dashboard-animation` CSS dashboard with KPI tiles (Revenue, Win Rate, Pipeline Value), scroll-animated CSS bar chart, `conic-gradient` quarterly goal progress ring, low-opacity `--primary`/`--secondary` AI glow
- features: 3 modular cards (3-col -> 1-col), e.g., "AI Lead Scoring", "Pipeline Automation", "Revenue Forecasting"; Material icon in tinted circle, title, description
- how_it_works: `.workflow-diagram` flex row (column mobile) of 3 steps with 01/02/03 badges and Material icons (e.g., Connect data -> AI analyzes deals -> Close faster), joined by CSS connector line whose fill animates on scroll
- testimonials: 3 cards; five `star` icons (`aria-label="Rated 5 out of 5"`), quote, CSS initials avatar (no external images), name, role, company
- pricing: 3 tiers (Starter / Professional / Enterprise); middle highlighted with "Most Popular" badge, `--primary` border, elevated shadow, primary CTA (others ghost); monthly price, `check` feature list, billing footnote
- faq: 5-6 questions (data security, CRM integrations, onboarding, pricing, AI model transparency); `max-height` CSS transition, `expand_more` rotates 180deg
- cta: full-width business-blue gradient (`--primary` -> `--primary-dark`, optional `--secondary` tint), light text, headline, subheadline, `.input-group` email capture with loading -> success feedback via `aria-live`
- footer: `#333333` surface with `#F2F2F2` text in light mode (adjusted for dark mode); brand + tagline, Product/Company/Resources/Legal columns, Material social icons (no dead icons), copyright with current year

## DO / DONT
- do: enforce light/dark contrast pairing; use `--primary-dark` for blue text/links on light surfaces; build all charts, rings, and connectors in pure CSS; implement full dark mode + toggle despite source marking dark mode optional
- dont: pair `#00A1E0` body text on `#F2F2F2`; use `#FFFFFF` (use `#fefefe`); use inline SVGs or external chart/image assets; ship lorem ipsum or stub sections
