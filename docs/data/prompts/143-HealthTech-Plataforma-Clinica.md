# THEME: HealthTech Clinical Platform
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS 2020s HealthTech; clean, trustworthy, accessible digital-health clinic portal covering appointments, doctors, records, and telemedicine.
- brand: Invent one plausible English product name (e.g. "MediFlow") used across logo, copy, and footer. Translate all source concepts from Portuguese to English.

## TOKENS
- light: Default, primary art direction; `--bg-primary:#FFFFFF` (explicit source exception; all other near-white surfaces like cards, inputs, and header must use `#fefefe` or tinted neutrals); `--bg-secondary:#F7FAF9`; `--primary:#047857` (CTAs, links); `--primary-accent:#10B981` (decorative emerald); `--primary-soft:#ECFDF5`; `--secondary:#F5F5F4` (warm neutral); `--text-primary:#1A1A1A`; `--text-secondary:#4B5563`; `--text-success:#15803D`; `--text-error:#B91C1C`; `--border-default:#E5E7EB`; `--border-success:#10B981`; `--border-error:#DC2626`.
- dark: Mandatory alongside light default (`.dark` and `@media (prefers-color-scheme: dark)`); `--bg-primary:#0C1210`; `--bg-secondary:#141C19`; `--text-primary:#F3F7F5`; `--primary:#34D399` (pair with dark text when used as surface); green-tinted dark borders and softened shadows.
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.08)`; `--shadow-md`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`.
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard`; mandatory `@keyframes heartbeat` double scale-pulse ("lub-dub": `1 -> 1.10 -> 1 -> 1.06 -> 1`, ~1.2s, `ease-in-out`, `infinite`) on hero heart/pulse icon; optional IntersectionObserver `.is-visible` gentle fade-up (all content visible without JS); disable heartbeat, transforms, and smooth scroll under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (Google Fonts, weights 400-800).
- scale: Headings 700/800; body `line-height >= 1.6`.
- icons: Google Material Symbols Rounded (`monitor_heart`, `calendar_month`, `medical_services`, `video_call`, `health_and_safety`, `verified`, `check_circle`, `star`, `expand_more`). Exception: organic curve section separators/background shapes may use presentational inline `<svg>` paths (`aria-hidden="true"`, `focusable="false"`), never for functional UI icons.

## COMPONENT OVERRIDES
- btn: `.btn-primary` (emerald solid), `.btn-secondary` (outline), `.btn-ghost`, `.btn-danger` (distinct in both themes).
- card: `--bg-secondary`/`#fefefe` surface, `--border-default`, `--radius-md`/`--radius-lg`, `--shadow-sm`; gentle hover `translateY(-2px)` + `--shadow-md` (trustworthy, not flashy); `.card--featured` uses emerald border, badge, and elevated styling.
- other: Signature green input focus state (green border + `box-shadow: 0 0 0 4px rgba(16,185,129,0.20)`); BEM for custom components (`.card__title`, `.card--featured`), Tailwind utilities for layout/spacing only; `scroll-margin-top` on anchored sections; sticky header gains shadow/solid background on scroll; optional demo/video modal uses `--z-modal`.

## SECTIONS
- header: Sticky; Material icon + product name, anchor nav (Features, How It Works, Pricing, FAQ), sun/moon theme toggle, "Book a Demo" CTA; mobile hamburger (`aria-expanded`/`aria-controls`, `--z-dropdown`).
- hero: Patient-journey headline + subheadline; dual CTAs ("Book an Appointment", "See How It Works"); trust-badge row (compliance-ready, "+500 clinics", "4.9/5 rating") with Material icons; pulsing `monitor_heart` or ECG heartbeat visual; organic curve bottom separator.
- features: 3 cards: Smart Appointment Scheduling (`calendar_month`), Secure Patient Records (`health_and_safety`), Telemedicine Consultations (`video_call`) with soft emerald icon chip, 2-3 line copy, "Learn more" link.
- how_it_works: 3 numbered steps ("01 Create your profile" -> "02 Book your appointment" -> "03 Attend your consultation") with desktop connector line, mobile vertical stack, check/arrow Material icons.
- testimonials: 3 cards with quote, 5-star Material icons + visually hidden text alternative, CSS initials-circle avatar (no external images), name + clinician/patient role.
- pricing: 3 tiers (e.g. Essential, Professional flagged "Most Popular" with emerald border/badge, Clinic/Enterprise); `check_circle` feature lists, per-tier CTA; optional accessible monthly/annual switch (`aria-checked`) updating prices visibly.
- faq: 5-6 items (data security, booking/cancellation, insurance, telehealth requirements, pricing, support/migration) as accessible accordion with rotating chevron.
- cta: Full-width emerald band framed by organic curve separators (AA-verified light text on emerald; adjusted for dark mode); headline, supporting line, email `.input-group` (validation -> loading -> `aria-live` confirmation) + alternative CTA button.
- footer: Organic curve top separator; brand + tagline, secondary link columns (Product, Company, Support, Legal), Material icon social links (`aria-label`), dynamically generated copyright year, theme toggle.

## DO / DONT
- do: Keep light mode as primary default while shipping full dark mode; use `#fefefe` or tinted neutrals on cards/inputs/header so elevation reads against `#FFFFFF`; write specific, realistic English HealthTech copy.
- dont: Never output Portuguese text; never use inline SVGs for functional icons; never use external images or lorem ipsum; never use flashy/aggressive hover motion.
