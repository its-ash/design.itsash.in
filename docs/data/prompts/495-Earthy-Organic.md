# THEME: Earthy & Organic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: contemporary sustainable design; natural, warm, authentic, calm, botanical, handcrafted; strict 60/30/10 weight (60% Warm Beige `#F5E6CC`, 30% Forest Green `#2D4F1E` + Slate Grey `#4A4A4A`, 10% Terracotta `#E27D60`)
- brand: fictional sustainable, handcrafted packaging brand; warm, authentic English sustainability copy

## TOKENS
- light: `:root` default; `--primary:#2D4F1E` (Forest Green); `--secondary:#4A4A4A` (Slate Grey); `--accent:#E27D60` (Terracotta); `--accent-strong:#C2583B` (darkened terracotta for `#FEFEFE` AA text); `--bg-primary:#F5E6CC` (Warm Beige, 60%); `--bg-secondary:#FAF1DE`; `--bg-inverse:#2D4F1E`; `--text-primary:#2D4F1E`; `--text-secondary:#4A4A4A`; `--text-on-primary:#F5E6CC`; `--text-success:#3E6B2E`; `--text-error:#B3402A`; `--border-default:rgba(45,79,30,0.18)`; `--border-error:#B3402A`; `--border-success:#3E6B2E`; `--shadow-sm:0 4px 14px rgba(74,74,74,0.12)`; `--shadow-md:0 10px 28px rgba(74,74,74,0.18)`; paper-dot texture `radial-gradient(rgba(74,74,74,0.04) 1px, transparent 1px)` `12px 12px`
- dark: `.dark` + `@media (prefers-color-scheme:dark)`; `--bg-primary:#1E2419`; `--bg-secondary:#2A3122`; `--bg-inverse:#F5E6CC`; `--text-primary:#F2E8D5`; `--text-secondary:#C7BFA6`; `--primary:#8FB573` (sage green); `--accent:#E8906F`; `--accent-strong:#E27D60`; `--text-on-primary:#1E2419` (primary buttons invert: cream fill, dark text); `--text-success:#9CCB7C`; `--text-error:#F2927D`; `--border-default:rgba(245,230,204,0.16)`; `--shadow-sm:0 4px 14px rgba(0,0,0,0.35)`; `--shadow-md:0 10px 28px rgba(0,0,0,0.45)`; paper-dot texture `rgba(245,230,204,0.05)`
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--radius-organic:255px 15px 225px 15px / 15px 225px 15px 255px` (decorative shapes only); `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:220ms`; `--transition-normal:280ms`; `--ease-standard:cubic-bezier(0.25,0.8,0.25,1)`; calm subtle scroll reveals (`opacity`, `translateY(12px)`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:"Fraunces", serif` (soft botanical serif), `--font-base:"Nunito Sans", sans-serif`
- scale: fluid `clamp()` sizing; breakpoints 768px / 1024px
- icons: Google Material Symbols (Rounded) ligatures (`eco`, `recycling`, `spa`, `inventory_2`, `local_shipping`, `workspace_premium`, `format_quote`, `star`, `check_circle`, `expand_more`, `arrow_forward`, `light_mode`, `dark_mode`, `menu`, `close`, `arrow_upward`, `progress_activity`)

## COMPONENT OVERRIDES
- btn: font-weight 600; `.btn--primary` (`--primary` + `--text-on-primary`, inverts in dark); `.btn--accent` (`--accent-strong` + `#FEFEFE` text, max 1 key CTA per viewport); `.btn--outline` (transparent, `1px solid var(--border-default)`, `--primary`); `.btn--ghost`; `.btn--danger`; focus `outline:2px solid var(--accent); outline-offset:3px`; `.is-loading` spinning `progress_activity`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg` (gentle asymmetric welcome), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` at `--transition-fast`; focus-within border shifts to `--primary`; `.skeleton` shimmer; empty state
- other: `body` and `--bg-inverse` bands carry subtle recycled-paper dot texture; `--radius-organic` on decorative shapes/frames/badges only; `.input-group` focus `2px solid var(--primary)` offset 2px, valid (`--border-success` + `check_circle`), invalid (`--border-error` + `--text-error` + icon); FAQ `expand_more` 180deg, single-open; full-screen mobile menu overlay at `--z-modal`; sticky header gains `--shadow-sm` + solid bg past hero; `localStorage` key `theme`

## SECTIONS
- header: sticky translucent `--bg-primary` with `backdrop-filter:blur`; wordmark + `eco` icon; links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; `menu` hamburger <768px
- hero: 2-col flex; Left: terracotta eyebrow badge (`eco` + "Sustainable Packaging"), H1 (`--font-display`, e.g. "Packaging that returns to the earth."), `--text-secondary` subhead, `.btn--accent` "Get a Quote" + `.btn--outline` "See How It Works", trust row (3 mini-stats/cert chips); Right: pure CSS/HTML kraft box/pouch mockup with layered `--radius-organic` shapes, terracotta `workspace_premium` seal badge, `recycling` accents, gentle float; background paper texture + 1 soft low-opacity radial green blob + 1 terracotta blob
- features: eyebrow, H2, 1-line intro; 1->3 col grid; Material Symbol in `--primary`-tinted chip, title, 2-3 sentence copy (100% compostable materials, handcrafted custom design, carbon-neutral delivery)
- how_it_works: 3 steps horizontal desktop with connecting line (vertical mobile); terracotta badge (01/02/03), `design_services` / `precision_manufacturing` / `local_shipping`, title, short text
- testimonials: 3 cards with `format_quote`, 5 `--accent` `star` icons, quote, initials circle avatar (`--primary` fill, `--text-on-primary` initials), name + role/company
- pricing: 3 `.card` tiers: Seedling (starter) / Grove (featured: `.card--featured`, terracotta "Most Popular" badge, emphasized border, slight elevation/scale, `.btn--accent`) / Forest (enterprise); side tiers `.btn--outline`; `check_circle` feature lists
- faq: 5-6 Q&As (materials, compostability certifications, MOQ, customization, shipping, returns), single-open accordion
- cta: full-bleed `--bg-inverse` band (inverted paper-dot texture), H2, supporting line, email `.input-group` + `.btn--accent` submit
- footer: on `--bg-inverse` (or deeper band); wordmark, 1-line mission, social/text links, 3 link cols (Company, Support, Legal), dynamic JS year, `arrow_upward` back-to-top button

## DO / DONT
- do: enforce 60/30/10 visual budget (terracotta <=10%); pair `--bg-inverse` with contrast-compliant ink tokens in both modes; keep motion calm and grounded
- dont: never use pure `#ffffff` (`#FEFEFE` max); never use `--radius-organic` on inputs or dense UI; no inline SVGs, local icons, or emoji icons
