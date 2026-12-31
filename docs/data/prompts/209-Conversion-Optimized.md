# THEME: Conversion-Optimized
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS, 2020s Modern; generous whitespace, large display type, soft radii, subtle elevation; minimalist, form-focused, single-CTA discipline
- brand: Fictional B2B SaaS product (e.g. "Pulseboard: a team analytics platform"); single conversion goal: lead capture via hero form; benefit-led English copy; no lorem ipsum

## TOKENS
- light: `--primary: #4F46E5`; `--primary-foreground: #FEFEFE`; `--secondary: #475569`; `--bg-primary: #F6F8FB`; `--bg-secondary: #FEFEFE` (never `#FFFFFF`); `--text-primary: #0F172A`; `--text-secondary: #475569`; `--text-success: #15803D`; `--text-error: #DC2626`; `--border-default: #E2E8F0`; `--border-success: #15803D`; `--border-error: #DC2626`; `--accent: #0284C7`; `--urgency: #B45309`; `--urgency-bg: #FEF3C7`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; `--primary: #6366F1`; `--primary-foreground: #FEFEFE`; `--secondary: #94A3B8`; `--bg-primary: #0B1220`; `--bg-secondary: #131C31`; `--text-primary: #F1F5F9`; `--text-secondary: #94A3B8`; `--text-success: #4ADE80`; `--text-error: #F87171`; `--border-default: #26324B`; `--border-success: #4ADE80`; `--border-error: #F87171`; `--accent: #38BDF8`; `--urgency: #FBBF24`; `--urgency-bg: #3B2F0B`
- shape: `--radius-sm` (4-6px); `--radius-md` (8-12px); `--radius-lg` (16-24px); `--shadow-sm`; `--shadow-md`; `--shadow-lg` (featured pricing card only); `--spacing-gap`; `--container-max: 1200px`; `--form-max: 600px`; `--z-dropdown`; `--z-modal`; `--z-toast`; `--z-sticky`; `overflow-x: clip` on `html`/`body`; CSS `@layer`: tokens, base/reset, components, utilities
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; hover `scale(1.02)`, active `scale(0.97)`; optional scroll fade-up only if reduced-motion safe and never delaying visibility

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Plus Jakarta Sans` (or `Manrope`) as `--font-display`; `Inter` as `--font-base`
- scale: fluid `clamp()` type and spacing; `scroll-margin-top` on anchor targets to clear sticky header
- icons: Google Material Symbols Rounded (`local_fire_department`, `credit_card_off`, `timer`, `event_busy`, `check_circle`, `check`, `expand_more`, `star`, `light_mode`, `dark_mode`, `error`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (highest-contrast element), `.btn--secondary` (muted), `.btn--ghost`, `.btn--danger` (distinct in both modes); hover `scale(1.02)` + color/brightness shift; `--focus-ring` token
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; `.card--featured` uses `--shadow-lg`, primary border, badge
- other: 2-step hero lead form (`max-width: var(--form-max)` 600px): Step 1 work email, Step 2 full name + company, "Step X of 2" label + animated `.form-progress__bar`, Back control, ~1.5s async submit -> success replacement panel (`check_circle`) + simulated failure path + toast; mobile sticky bottom CTA bar via IntersectionObserver (`safe-area-inset-bottom`, out of tab order when hidden); single-open FAQ accordion (`grid-template-rows: 0fr -> 1fr`)

## SECTIONS
- header: sticky; display-font wordmark; minimal nav (Features, How it works, Pricing, FAQ); theme toggle; primary CTA "Start free trial"
- hero: 2-col desktop (copy left, 2-step form card right); amber urgency badge (`local_fire_department`, "Limited-time launch offer: ends in" + 48h `localStorage` HH:MM:SS countdown with `aria-live="off"` on ticks); H1 + subheadline; trust row (`credit_card_off` "No credit card required", `timer` "14-day free trial", `event_busy` "Cancel anytime"); social proof strip ("Trusted by 4,000+ teams", 4.9/5 stars + hidden text, 4-5 muted fictional client wordmarks in `--text-secondary`)
- features: 3 `.card`s, Material icon, benefit title, 1-2 sentences; one card spotlighted with `--accent`
- how_it_works: 3 steps (`01/02/03` badges), Material icon, CSS-only connector line, ends with text-link CTA to hero form
- testimonials: 3 `.card`s; 5-star rating, quote, concrete metric callout (e.g. "cut reporting time by 60%"), CSS-circle initials avatar (no external images), name, role, company; `--secondary`/trust highlight styling
- pricing: Monthly/Annual segmented toggle (`aria-pressed`, "Save 20%", `data-*` price swap + `aria-live="polite"`); Starter / Pro (`.card--featured`, "Most Popular" badge, "Launch discount applied", primary CTA) / Enterprise (ghost CTA); all CTAs scroll to hero form; `check` checklists, currency/cancel/guarantee footnote
- faq: 5-6 objection-handling items (trial, cancel, security, integrations/migration, support, discounts); single-panel-open accordion
- cta: value recap + countdown urgency reminder + primary CTA smooth-scrolling to hero form and focusing email input + reassurance microcopy
- footer: Product, Company, Legal columns (3-4 links each); text-link contact email; text-label social links (no brand SVGs); dynamic JS copyright year

## DO / DONT
- do: enforce single-CTA discipline (all primary CTAs target free trial / hero form); keep urgency amber clearly distinct from error red in both modes
- dont: no modals, popups, exit interrupts, carousels, or autoplay media; no `#FFFFFF` surfaces (use `#FEFEFE`); no external avatar photos or brand SVGs
