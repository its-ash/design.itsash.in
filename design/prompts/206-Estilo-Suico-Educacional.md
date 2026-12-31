# THEME: Swiss Educational Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss (2026+ structured learning); educational, clear, functional, precise, legible, professional, efficient; strict grid discipline, generous whitespace, flat surfaces, hairline borders, progress charts, course-highlight micro-interactions
- brand: "GridLearn", an online course platform for technical skills; real English copy everywhere; no lorem ipsum

## TOKENS
- light: `--primary:#003366`; `--secondary:#6C757D`; `--bg-primary:#fefefe` (replaces `#FFFFFF`); `--bg-secondary:#F5F5F5`; `--bg-inverse:#003366` (Final CTA/Footer); `--text-primary:#003366`; `--text-secondary:#495057`; `--text-muted:#6C757D` (>=24px large text/decorative only, fails AA at body size); `--text-success:#1E8E3E`; `--text-error:#C62828`; `--border-default:#E0E0E0`; `--border-error:#C62828`; `--border-success:#2ECC40`; `--accent-success:#2ECC40` (progress charts); `--accent-highlight:#FF8C00` (oversized numerals/graphics only); `--accent-featured:#8A2BE2` (featured pricing tier)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (class wins); `--bg-primary:#0A1A2B`; `--bg-secondary:#10263F`; `--bg-inverse:#12325A` (verify light text pairing); `--text-primary:#F5F5F5`; `--text-secondary:#AEB9C6`; `--text-muted:#8A97A8`; `--primary:#4DA3FF` (links/focus/borders; dark-mode primary buttons use `#4DA3FF` bg + `#0A1A2B` text); `--accent-featured:#A66BEA`; `--text-success:#4ADE80`; `--text-error:#FF8A80`; `--border-default:#24425F`
- shape: `--radius-sm:0`; `--radius-md:2px`; `--radius-lg:4px` (50% for circular avatars/progress rings); `--shadow-sm:0 1px 2px rgba(0,0,0,0.06)`; `--shadow-md:0 4px 12px rgba(0,0,0,0.10)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:300ms ease-in-out`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; scope transitions to explicit properties (never `transition:all`); `IntersectionObserver` section reveals (opacity + `translateY`, 300ms)

## TYPOGRAPHY & ICONS
- fonts: `--font-heading:"Roboto"` (400,500,700,900); `--font-base:"Open Sans"` (400,600)
- scale: body `line-height:1.5`; oversized Roboto Bold/Black headings; uppercase letter-spaced (0.08em to 0.12em) eyebrow labels; left-aligned text (no centered paragraphs except short CTA headings)
- icons: Google Material Symbols (Outlined); glyphs: `light_mode`, `dark_mode`, `check_circle`, `check`, `star`, `expand_more`

## COMPONENT OVERRIDES
- btn: `--radius-md`, Roboto 500/700; `.btn--primary` (`--primary` bg, `#fefefe` text; dark mode `#4DA3FF` bg, `#0A1A2B` text), `.btn--secondary` (transparent, 1px `--primary` border, `--primary` text), `.btn--featured` (`--accent-featured` bg, `#fefefe` text), `.btn--danger` (`#C62828` bg, `#fefefe` text)
- card: `--bg-secondary` or `#fefefe` surface, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + border `--primary`
- other: custom CSS organized with `@layer` (tokens, base, layout, components, utilities); required classes `.btn`, `.card`, `.input-group`, `.course-grid`, `.progress-chart`, `.icon-info`; CSS Grid for 2D card grids, Flexbox (`align-items:center` default) for linear/component layout; optional course-preview `.modal` (FAQ uses accordion)

## SECTIONS
- header: sticky, `--bg-primary`, `border-bottom:1px solid var(--border-default)`, "GridLearn" Roboto 900 logo, nav (Features, How It Works, Pricing, FAQ), "Start Free" `.btn--primary`, theme toggle, mobile hamburger (`--z-dropdown`)
- hero: 2-col grid; eyebrow ("STRUCTURED ONLINE LEARNING"), H1, subhead, "Browse Courses" (primary) + "See How It Works" (secondary); visual panel: `.course-grid` with 3 mini course cards (title, level tag, `.progress-chart` bar with % e.g. 68%, hover micro-interaction) + `.icon-info` stat tile + stats row (learners, courses, completion rate)
- features: eyebrow + H2 + lede; 3 `.card`s each with 48px bordered `.icon-info` square + Material Symbol, H3, copy; hover inverts icon tile (`--primary` bg, `#fefefe` icon)
- how_it_works: 3 steps with oversized `01`/`02`/`03` numerals (`--accent-highlight`, large text only), icon, H3, description; hairline connector track (vertical/hidden on mobile)
- testimonials: 3 quote cards with circular initials avatar (`--primary` bg, `#fefefe` text), name, role, `star` icons paired with accessible text
- pricing: 3 tiers (Starter/Free, Pro featured, Team); Pro has 2px `--accent-featured` border, "Most Popular" badge, `.btn--featured` (`.btn--secondary` others); `check` lists; optional monthly/annual switch with `aria-live` price update
- faq: 5-6 Q&As in accordion, first item open by default, `expand_more` rotates 180deg, `grid-template-rows:0fr -> 1fr`
- cta: `--bg-inverse` band, light text, H2, subhead, `.input-group` email capture
- footer: `--bg-inverse` band, light text; GridLearn + tagline; 3-4 text-link columns (Platform, Courses, Company, Support); bottom "© 2026 GridLearn" + "Back to top"; text links only (no brand icons)

## DO / DONT
- do: transition explicit properties only; verify `--bg-inverse` light-text contrast in both modes
- dont: no gradients, glassmorphism, blobs, parallax, scroll-jacking, or decorative excess; no centered body paragraphs; no `#ffffff` (use `#fefefe`); no `--text-muted` below 24px
