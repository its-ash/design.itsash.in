# THEME: SaaS Enterprise Analytics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate, Clean, Data-Driven; 2020s SaaS B2B; Tailwind CSS (mapped to tokens) or clean custom CSS (`.btn`, `.card`, `.section`, `.pricing-tier`), one consistent naming convention
- brand: fictional B2B enterprise analytics SaaS platform; realistic English B2B copy

## TOKENS
- light: `--primary: #1E40AF`; `--secondary: #3B82F6`; `--bg-primary: #F8FAFC`; `--bg-secondary: #FFFFFF`; `--text-primary: #0F172A`; `--text-secondary: #334155`; `--navy: #0F172A`; `--blue: #3B82F6`; `--blue-light: #60A5FA`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: mandatory via `.dark` + `prefers-color-scheme: dark` + `localStorage`; navy `#0F172A` backgrounds, `#F8FAFC` light text, keeping blue accent family
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--shadow-sm`; `--shadow-md: 0 4px 20px rgba(0,0,0,0.15)`; `--spacing-gap`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; glassmorphism cards (`backdrop-filter: blur(12px)`, semi-transparent white bg, `border-radius: 12px`, `1px solid` translucent border, `box-shadow: 0 4px 20px rgba(0,0,0,0.15)`)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` count-up hero counters and `.reveal` / `.reveal--visible` fade/slide-up scroll reveal (render final values / disable motion under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif`
- scale: semantic `h1`-`h3`; 3-card grids 1 col mobile -> 3 cols `>=768px`
- icons: Google Material Symbols only (features, steps, star ratings, check marks, FAQ chevrons)

## COMPONENT OVERRIDES
- btn: `.btn-primary` (blue, hover glow `box-shadow: 0 0 24px rgba(59,130,246,0.45)`), `.btn-outline`; active `scale(0.97)`; focus ring via `--secondary`
- card: glassmorphic `.card`; hover `translateY(-2px)` + soft shadow shift; `:focus-within` border highlight
- other: native `<details>`/`<summary>` FAQ accordion styled in CSS (no JS needed), hover bg shift, open chevron rotation, `focus-visible` ring

## SECTIONS
- header: nav + theme toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- hero: `linear-gradient(135deg, #0F172A, #1E40AF)` bg with subtle blurred `#3B82F6` decorative orbs; two-column flex: left headline (e.g. "Turn enterprise data into decisions."), subcopy, dual CTAs; right mock analytics glass card with 3-4 animated counter cards (e.g. "2.4B events processed", "99.99% uptime", "450+ integrations") + simple CSS bar chart; text-label trust logo strip below
- features: 3 glass `.card` items (Real-time dashboards, 450+ integrations, Enterprise security) with Material Symbol, title, description
- how_it_works: 3 numbered horizontal steps (vertical mobile) with connector line, icon + short copy
- testimonials: 3 glass cards with quote, name, role, company, Material Symbol star rating
- pricing: 3 tiers (Starter, Growth highlighted with `--primary` bg + light text + "Most popular" badge, Enterprise); price, check-icon feature list, CTA
- faq: 5-6 realistic B2B SaaS questions in native `<details>`/`<summary>` CSS accordion
- cta: full-width navy gradient band, headline + single glowing CTA button
- footer: dark navy bg, secondary columns (Product, Company, Resources, Legal), copyright, visible focus rings on links

## DO / DONT
- do: use `IntersectionObserver` for counters and `.reveal` scroll animation; use native `<details>`/`<summary>` for FAQ; document flex alignment exceptions in CSS comments
- dont: no raw inline SVGs or local icon files; no inline `style="..."` or inline `<script>` beyond deferred `script.js`; no unrequested placeholders or lorem ipsum
