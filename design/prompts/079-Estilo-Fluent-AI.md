# THEME: Fluent AI (Glass & Soft UI)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glass & Soft UI, Fluent Design glassmorphism (translucent surfaces, `backdrop-filter` blur, soft diffuse shadows, dynamic gradients, rounded corners), corporate polish, adaptive, enterprise-grade AI productivity (2026+ era)
- brand: "Fluent AI", AI assistant / productivity copilot; realistic English marketing copy, no lorem ipsum

## TOKENS
- light: `--primary: #0078D4` (corporate blue); `--primary-hover: #106EBE`; `--secondary: #008080` (teal); `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #F2F2F2`; `--bg-glass: rgba(255, 255, 255, 0.62)`; `--text-primary: #2F2F2F`; `--text-secondary: #5D5D5D`; `--text-success: #107C10`; `--text-error: #D13438`; `--border-default: #E1E1E1`; `--border-glass: rgba(255, 255, 255, 0.55)`; `--border-error: #D13438`; `--border-success: #107C10`; accents `--accent-teal: #008080`, `--accent-green: #107C10`, `--accent-purple: #5C2D91`, `--accent-orange: #FF8C00`; `--gradient-surface: linear-gradient(to bottom right, #F2F2F2, #fefefe)`; `--gradient-hero: linear-gradient(135deg, rgba(0,120,212,0.12), rgba(92,45,145,0.10), rgba(0,128,128,0.10))`; `--gradient-cta: linear-gradient(135deg, #0078D4, #5C2D91)`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (`localStorage` key `fluent-ai-theme`); `--primary: #479EF5` (links/icons/text accents on dark); `--primary-hover: #6FB5F8`; `--bg-primary: #1F1F1F`; `--bg-secondary: #2B2B2B`; `--bg-glass: rgba(43, 43, 43, 0.62)`; `--text-primary: #F2F2F2`; `--text-secondary: #C8C8C8`; `--text-success: #6CCB5F`; `--text-error: #FF6B70`; `--border-default: #3D3D3D`; `--border-glass: rgba(255, 255, 255, 0.08)`; `--gradient-surface: linear-gradient(to bottom right, #2B2B2B, #1F1F1F)`; `--shadow-md: 0 4px 8px rgba(0, 0, 0, 0.4)`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.06)`; `--shadow-md: 0 4px 8px rgba(0, 0, 0, 0.1)`; `--shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: all 0.3s ease-in-out`; `--ease-standard: cubic-bezier(0.33, 0, 0.67, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Selawik', 'Segoe UI', Arial, sans-serif`; load Google Fonts `Selawik` (open-source metric-compatible Segoe UI replacement; fallback to `Inter` only if Selawik unavailable)
- scale: hero `h1` `clamp(2.5rem, 6vw, 4rem)`, body `>=1rem`, `line-height >= 1.5`
- icons: Google Material Symbols (Rounded) via Google Fonts stylesheet; header `smart_toy`, toggle `dark_mode`/`light_mode`, features `psychology`/`cloud_sync`/`hub`, rating `star`, pricing `check`, accordion `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-sm`, weight 600); variants `--primary`, `--secondary`, `--ghost`, `--danger`; solid primary buttons keep `#0078D4` fill + white label in both light and dark modes; primary CTAs ("Start free", pricing CTAs) demo ~1.2s `.btn--loading` spinner -> `.btn--success` check state on click
- card: `.card--glass`, `.card--featured`, `.card--skeleton`, `.card--empty`; `.fluent-shadow` required CSS class using `--shadow-md`; `background: var(--bg-glass)`, `backdrop-filter: blur(14px) saturate(140%)`, `border: 1px solid var(--border-glass)`, `border-radius: var(--radius-lg)`; hover `--shadow-lg` + `translateY(-2px)`; glass alpha >= 0.6 so text never sits directly on gradients
- other: clean custom CSS (no framework) organized with `@layer tokens, base, layout, components, utilities`; required reusable classes `.glass-surface`, `.fluent-shadow`, `.assistant-animation`, `.input-group`, `.accordion`, `.badge`; BEM naming (`block__element--modifier`); `IntersectionObserver` scroll-reveal adds `.is-visible`; no modal

## SECTIONS
- header: sticky/fixed `.glass-surface`, `smart_toy` + "Fluent AI" wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), `.btn--primary` "Get Started", theme toggle; mobile <=768px hamburger panel at `--z-dropdown`; JS toggles shadow class on scroll
- hero: 2-col flex; left: eyebrow badge, `h1` with gradient-text accent phrase, subheadline, `.btn--primary` "Start free" + `.btn--ghost` glass "See how it works", trust line; right: `.assistant-animation` glass AI chat card (animated gradient ring/orb, 3 pulsing typing dots, sliding/fading message card, JS count-up stat chips "Tasks automated" / "Hours saved"); bg `--gradient-hero` mesh + 2 slow-drifting blurred orbs (`#0078D4`, `#5C2D91`, `#008080`, low opacity)
- features: 3 `.card--glass` cards in wrapping row; tinted icon badges (`psychology`, `cloud_sync`, `hub`) using `--primary`, `--accent-teal`, `--accent-purple`; topics: Intelligent Automation, Enterprise-Grade Security, Seamless Integrations
- how_it_works: 3-step horizontal stepper on desktop, vertical on mobile; numbered `01`/`02`/`03` badges or Material icons joined by connecting gradient line (Connect tools -> Train assistant -> Automate workflow)
- testimonials: 3 `.card--glass` cards; 5 Material `star` icons (`aria-label="Rated 5 out of 5"`), quote, initial-circle avatars on accent-token gradients (no external images), name + role
- pricing: 3 tiers: Free (`$0`), Pro (`$12`/month, `.card--featured` with `--gradient-cta` top bar, "Most popular" badge, extra elevation in both themes), Enterprise (`Custom`); Material `check` icons (`--text-success`; `--primary` on featured); CTAs Free `.btn--secondary`, Pro `.btn--primary`, Enterprise `.btn--secondary`
- faq: 5-6 Q&As in `.accordion` (`grid-template-rows: 0fr -> 1fr`, `expand_more` rotates 180deg) covering data privacy, integrations, plan limits, cancellation, model updates
- cta: full-width `--gradient-cta` panel, white text, headline, supporting line, glass `.input-group` email capture + `.btn` submit showing inline loading -> "You're on the list!" (`--text-success`) or `--text-error`
- footer: `--bg-secondary` light / visually separated dark surface; brand block, 3-4 link columns (Product, Company, Resources, Legal), Material Symbol social links, copyright + "Back to top" link

## DO / DONT
- do: route all shadow/radius/motion/gradient values through tokens; keep solid primary buttons `#0078D4` with white text in dark mode; disable orb drift, count-ups, shimmer, and typing dots under `prefers-reduced-motion: reduce`; define `.card--skeleton`, `.card--empty`, `.btn--danger` in CSS
- dont: use `#ffffff` as light bg (use `#fefefe`); use inline SVGs, emojis, external images, or CSS frameworks; add a modal; place text directly on background gradients without >= 0.6 glass alpha
