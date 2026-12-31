# THEME: Secure Financial Flat Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS personal finance (2026+ Personal Finance; "Secure, Efficient, Intuitive"); crisp flat surfaces, disciplined color blocking, generous whitespace, clear data charts, balance-feedback micro-interactions, status colors (green = positive, red = negative); zero gradients, glows, or skeuomorphism
- brand: Fictional English personal-finance brand (e.g., "FinVault"); realistic corporate/SaaS English copy; no lorem ipsum

## TOKENS
- light: Default: `--primary: #2ECC40` (Emerald Green fills/charts/graphics only; fails AA as small text on light); `--secondary: #005691` (Deep Blue primary CTA fills, headers, trust accents); `--bg-primary: #fefefe` (substitutes `#FFFFFF`); `--bg-secondary: #F0F0F0`; `--text-primary: #333333`; `--text-secondary: #55677A`; `--text-success: #187A28`; `--text-error: #C0392B`; `--border-default: #E1E6EA`; `--border-error: #C0392B`; `--border-success: #187A28`; `--accent-gold: #FFD700`; `--accent-orange: #FF8C00`; `--accent-purple: #9370DB` (chart series & decorative shapes ONLY; fails 4.5:1 on `#FFFFFF` and `#333333`); `--focus-ring` from `--secondary`; contrast pairings: `#005691` fill + `#FFFFFF` text (~7.7:1); `#2ECC40` (~5.9:1), `#FFD700`, `#FF8C00` fills + `#333333` text
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` (`.dark` wins; `localStorage` key `theme`): `--bg-primary: #0D1B26`; `--bg-secondary: #16283A`; `--text-primary: #F0F0F0`; `--text-secondary: #A9BCCB`; `--primary: #2ECC40`; `--secondary: #4DA3D8` for text/accents (`#005691` valid as fill under white text); `--text-success: #4CD964`; `--text-error: #FF6B6B`; `--border-default: #24435C`; `--focus-ring` from `--primary`; positive green & negative red clearly distinguishable
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm`/`--shadow-md` resolve to `none` or `0 1px 2px rgba(0,0,0,0.06)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`; surfaces use borderless color blocking (borders reserved for state/header/footer separation); Tailwind CSS for layout/spacing + BEM for components, plus spec classes `.data-chart-flat`, `.status-indicator`, `.security-icon-simple`
- motion: `--transition-fast: 0.2s`; `--transition-normal: 0.3s`; `--ease-standard: ease-in-out`; state transitions use `var(--transition-fast) var(--ease-standard)` (`0.2s ease-in-out`); chart bars grow on load & status chips pulse on change (reduced-motion aware)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (Google Fonts Inter 400-800; weight-based hierarchy, fluid `clamp()`)
- scale: fluid `clamp()` sizing across headings and body
- icons: Google Material Symbols Outlined (`currentColor`); security: `lock`, `shield`, `verified_user`, `security`, `key`; finance: `savings`, `account_balance`, `wallet`, `payments`, `trending_up`, `trending_down`, `pie_chart`, `bar_chart`, `receipt_long`; UI: `check_circle`, `cancel`, `arrow_forward`, `expand_more`, `close`, `star`, `light_mode`, `dark_mode`, `progress_activity`, `tune`

## COMPONENT OVERRIDES
- btn: flat solid fills, no elevation; `.btn--primary` (`#005691` fill, `#FFFFFF` text), `.btn--accent` (`#2ECC40` fill, `#333333` text), `.btn--ghost` (transparent, Deep Blue text, flat border on hover), `.btn--danger` (flat red fill or border+text); hover `brightness(1.06)` or darker flat token; focus `box-shadow: 0 0 0 3px var(--focus-ring)`; active `scale(0.97)`
- card: color-blocked (`--bg-secondary` on `--bg-primary` & vice versa), `--radius-md`, borderless default; hover `translateY(-2px)` + border-color `--primary` or deepened icon-tile; focus-within highlight; `.skeleton` subtle opacity pulse + empty state defined
- other: `.modal` solid dark backdrop tint (no blur required) for "Confirm your plan" dialog triggered by pricing tier CTAs and Final CTA submit (loading -> success states); `.status-indicator` pairs green/red with `trending_up`/`trending_down` and explicit `+/-` signs; FAQ CSS `grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg rotation

## SECTIONS
- header: sticky color-blocked below `--z-dropdown`; `savings`/`account_balance` + wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, compact `.btn--primary` "Start Free"
- hero: 2-col flex (stacks < ~900px); left: eyebrow badge, H1, subheadline, `.btn--primary` "Start Free" + `.btn--ghost` "See How It Works", trust row of `.security-icon-simple` badges (`lock` "256-bit encryption", `shield` "Bank-level security", `verified_user` "Read-only access"); right: illustrative (`aria-hidden="true"` + sr-only summary) flat dashboard `.card` with balance summary, `.data-chart-flat` flex bar chart (green gain / red loss months, animated height), `.status-indicator` chips (`+12.5% this month` `trending_up` / `-3.2% dining out` `trending_down`), mini transaction list
- features: 3 `.card`s with solid color-block icon tiles (emerald, deep blue, gold): "Smart Budgets" (`savings`), "Bank-Grade Security" (`lock`), "Clear Insights" (`pie_chart`)
- how_it_works: 3 steps `01`/`02`/`03` with pure-CSS connecting line: "Connect your accounts" (`lock`), "Set your budget" (`tune`), "Watch it grow" (`trending_up`)
- testimonials: 3 `.card`s; CSS initials avatar circle, 5 `star` icons in `--accent-gold` (`aria-label="Rated 5 out of 5 stars"`), `<blockquote>`, `<figcaption>` name + role
- pricing: 3 equal-height `.card`s (flex `stretch` exception documented): Free, Pro (`.card--featured` with "Most Popular" badge in `--accent-gold`/emerald, Deep Blue header block or primary border, slightly larger desktop scale, `.btn--primary`), Family (`.btn--ghost`); `/month` price, `check_circle` list; CTAs open confirmation modal
- faq: 5-6 Q&As (security, pricing, data export, cancellation)
- cta: full-width Deep Blue band (`#005691` fill, `#FFFFFF` text), H2, subcopy, `.input-group` email form, `.security-icon-simple` reassurance (`lock` "Free 30-day trial • No credit card required • Cancel anytime")
- footer: brand block + 4 columns (Product, Company, Resources, Legal) + bottom copyright & "All systems operational" `.status-indicator` (green dot + text)

## DO / DONT
- do: enforce contrast pairings (`#005691` + `#FFFFFF`, `#2ECC40`/`#FFD700`/`#FF8C00` + `#333333`); pair green/red status with icons and `+/-` signs; define `.data-chart-flat`, `.status-indicator`, `.security-icon-simple`
- dont: use `#2ECC40` for text on light backgrounds; use `#9370DB` for text or small icons; add gradients, glows, or skeuomorphism; use `#FFFFFF` as `--bg-primary`
