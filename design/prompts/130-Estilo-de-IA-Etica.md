# THEME: Ethical AI Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clean, trustworthy, thoughtful, calm, transparent, non-hype Corporate & SaaS (2026+ Responsible AI era); generous whitespace, modular layout; English copy only.
- brand: Safe conversational AI product; invent one concise product name and use consistently across header, copy, and footer; no lorem ipsum.

## TOKENS
- light: Enforced default on first visit (overrides `prefers-color-scheme` fallback while keeping dark mode toggleable); `--primary: #1A73E8` (Ethical Blue); `--primary-strong: #1557B0`; `--secondary: #34A853`; `--accent-cyan: #00BCD4`; `--accent-yellow: #FBBC05`; `--accent-red: #EA4335`; `--bg-primary: #fefefe` (page canvas); `--bg-secondary: #F8F9FA` (alternating sections, footer); `--bg-surface: #FFFFFF` (cards/elevated surfaces and light hero gradient stop); `--text-primary: #3C4043`; `--text-secondary: #5F6368`; `--text-success: #188038`; `--text-error: #D93025`; `--border-default: #DADCE0`; `--border-success: #34A853`; `--border-error: #EA4335`; hero bg `linear-gradient(to bottom, #F8F9FA, #FFFFFF)`.
- dark: Both `.dark` class and `@media (prefers-color-scheme: dark)` (explicit user choice wins, persisted in `localStorage`; light default on first visit); `--primary: #8AB4F8`; `--primary-strong: #A8C7FA`; `--secondary: #81C995`; `--bg-primary: #202124`; `--bg-secondary: #292A2D`; `--bg-surface: #303134`; `--text-primary: #E8EAED`; `--text-secondary: #9AA0A6`; `--text-success: #81C995`; `--text-error: #F28B82`; `--border-default: #3C4043`; `--border-success: #81C995`; `--border-error: #F28B82`; `--accent-cyan: #4DD0E1`; `--accent-yellow: #FDD663`; `--accent-red: #F28B82`; deeper shadows (`rgba(0,0,0,0.4)` / `rgba(0,0,0,0.5)`); trust glow `rgba(138,180,248,0.15)`; dark hero bg `#202124 -> #171719`.
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 16px`; 1px `--border-default`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.1)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.12)`; `--spacing-gap: 1.5rem`; `--z-header: 900`, `--z-dropdown: 1000`, `--z-modal: 1050`, `--z-toast: 1100`.
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: 0.3s ease-in-out`; `--ease-standard: ease-in-out`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base: "Roboto", Arial, sans-serif` (400/500/700); headings 700 with tight tracking; body 400, line-height 1.6.
- scale: fluid `clamp()` typography; breakpoints ~640/768/1024px.
- icons: Google Material Symbols (Rounded) only; glyphs: `shield`, `verified_user`, `lock`, `forum`, `psychology`, `supervisor_account`, `check_circle`, `error`, `star`, `format_quote`, `expand_more`, `arrow_forward`, `dark_mode`, `light_mode`, `menu`, `close`.

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary`, `.btn--secondary`, `.btn--danger` (distinct in both themes, icon+label); `.is-loading`, `.is-success`, `.is-error`.
- card: `--bg-surface`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` `--primary` border + `.trust-glow`; `.card--skeleton`, `.card--empty`, `.card--featured` (primary border, `.trust-glow`, "Most Trusted" badge).
- other: Custom CSS in `@layer tokens, base, components, utilities` with BEM; exact required effect classes `.conversation-flow-animation` and `.ai-safety-diagram`, plus `.trust-glow` and `.research-progress` (JS adds `.is-visible` on scroll to animate bar width); sticky header gains `.is-scrolled` shadow; FAQ animates via `grid-template-rows: 0fr -> 1fr`; modal optional.

## SECTIONS
- header: Sticky (`.is-scrolled` shadow); shield/verified icon + invented product name; nav links (Features, How It Works, Pricing, FAQ); sun/moon toggle; "Get Started" `.btn--primary`; mobile hamburger opens flex-column panel.
- hero: Gradient bg per tokens; 2-col flex: left eyebrow trust chip ("Responsible AI · 2026", `.trust-glow`), H1 ("Conversational AI you can actually trust"), subhead, dual CTAs ("Start a Safe Conversation" -> `#pricing`, "See How It Works" -> `#how-it-works`), 3 trust chips (`lock` "Private by design", `verified_user` "Independently audited", `supervisor_account` "Human oversight") with hover check micro-interactions; right `.conversation-flow-animation` (3-4 alternating user/AI bubbles with staggered `animation-delay`, cyan AI accents, 3-dot typing indicator); bottom strip of 3 `.research-progress` bars ("Bias reduction 94%", "Harm-free responses 99.2%", "Safety eval pass 98%").
- features: Eyebrow + H2 "Built responsibly, by default" + subtext; 3 `.card--feature` cards (`verified_user` "Transparent by Design", `supervisor_account` "Human Oversight", `lock` "Privacy First") with tinted icon circle, 2-3 line copy, "Learn more" `arrow_forward` -> `#faq`.
- how_it_works: 3 `.step` cards connected by `.ai-safety-diagram` animated gradient progress line: `01` `forum` "You ask" -> `02` `shield` "Guardrails reason" -> `03` `check_circle` "Verified answer"; numbered badges, staggered scroll reveal.
- testimonials: 3 quote cards with `format_quote`, 5 `--accent-yellow` `star` icons, realistic quote, palette-tinted initials avatar, name, role/company (fintech Trust & Safety, healthcare CTO, AI research lead).
- pricing: 3 tiers: Starter $0 (`.btn--secondary` "Start Free"), Pro $20/mo (`.card--featured`, "Most Trusted" glow badge, `.btn--primary` "Go Pro"), Enterprise Custom (`.btn--secondary` "Contact Sales"); `--text-success` `check_circle` feature lists + billing microcopy.
- faq: 5-6 accordion items (harmful outputs, data training policy, human review, compliance, transparency) with 2-3 sentence answers.
- cta: Centered panel (`--bg-surface`, `--radius-lg`, `--shadow-md`, `.trust-glow`); H2 "Build with AI you can trust"; supporting line; inline `.input-group` + `.btn--primary` "Request Access" (loading -> animated check + `aria-live` "Thanks - we'll be in touch"); microcopy "No spam. Your data stays private."
- footer: `--bg-secondary`; brand block (logo, mission, trust badges: "Audited", "End-to-end encrypted", "Human-reviewed"); 4 columns (Product, Company, Resources, Legal); dynamic copyright year + responsible-AI microcopy.

## DO / DONT
- do: Reserve `#FFFFFF` (`--bg-surface`) for cards and light hero gradient stop while keeping `--bg-primary: #fefefe`; use `scroll-margin-top` for sticky header; keep `.trust-glow` subtle in dark mode.
- dont: Never use `#FFFFFF` for `--bg-primary`; never auto-enable dark mode on first visit (default light); no inline SVGs, local icons, or emoji icons.
