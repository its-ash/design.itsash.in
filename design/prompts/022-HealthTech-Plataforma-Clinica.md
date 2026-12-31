# THEME: HealthTech Clinical Platform
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s HealthTech clinical portal & digital health SaaS; clean, trustworthy, accessible, patient-journey focused; all user-facing copy in English
- brand: complete realistic clinical SaaS copy across all 8 sections (no lorem ipsum; placeholders only where content is unspecified)

## TOKENS
- light: `--primary` emerald (`#10b981` family); `--secondary`; `--bg-primary: #f7faf9` (warm green-tinted near-white, never `#ffffff`); `--bg-secondary: #fefefe` (card surface, overrides source `#FFFFFF`); `--text-primary: #1A1A1A`; `--text-secondary`; `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`
- dark: mandatory full dark mode (overrides source "No") via `@media (prefers-color-scheme: dark)` + `.dark` class; deep neutral backgrounds (never pure black), softened emerald accents, WCAG-compliant light text
- shape: `--radius-sm`; `--radius-md: 12px`; `--radius-lg`; `--shadow-sm`; `--shadow-md: 0 2px 8px rgba(0,0,0,0.08)`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast`; `--transition-normal`; `--ease-standard`; `@keyframes heartbeat` scale pulse on hero heart/monitor icon (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` bound to `--font-base`
- scale: clean SaaS readability hierarchy paired with `--text-primary: #1A1A1A` on light surfaces
- icons: Google Material Symbols exclusively (`calendar_month`, `medical_services`, `verified_user`, `favorite`, `monitor_heart`, `health_and_safety`, `chat`, `shield_lock`, `check_circle`, `person`); raw inline SVGs and local icon files strictly forbidden for icons

## COMPONENT OVERRIDES
- btn: primary filled emerald; secondary outlined/ghost; focus state uses green border + green shadow ring; `.btn-danger` visually distinct in both light and dark themes
- card: `--bg-secondary`, `--border-default`, `--radius-md` (12px), `--shadow-sm`; hover shifts elevation + `translateY(-2px)`; `focus-within` highlights border
- other: form inputs use green border + green shadow focus ring; decorative organic soft-curve inline SVG section separators (`aria-hidden="true"`, `focusable="false"`, layered behind content via `--z` tokens); optional "Book a Demo" / appointment modal (`role="dialog"`, `aria-modal="true"`)

## SECTIONS
- header: semantic `<header>`/`<nav>` with persisted theme toggle (`aria-pressed`, `aria-label`)
- hero: patient-journey/appointments headline + subheadline; primary CTA ("Book an Appointment" / "Start Free Trial"), secondary CTA ("Watch Demo" / "Talk to Sales"); trust signals (HIPAA-ready security, doctor count, patient rating); optional appointment mini-form; heartbeat-animated `favorite` or `monitor_heart` Material Symbol
- features: 3 cards (Online Appointment Scheduling, Secure Patient Records, Doctor-Patient Messaging) pairing Material Symbols with title and short description
- how_it_works: 3 numbered steps (1. Create your account -> 2. Book your appointment -> 3. Attend your consultation) with connecting line/progress indicator, Material Symbol, title, 1-line description; stacks vertically on mobile
- testimonials: 3 cards with quote, name, clinical role (e.g., Cardiologist, Clinic Manager), and `person` icon or initial avatar (no external images)
- pricing: 3 tiers (Basic Free, Professional Recommended, Enterprise) with price, `check_circle` feature list, CTA button; Recommended tier visually elevated (distinct border, "Recommended" badge, stronger shadow)
- faq: 5-6 realistic questions in accessible `<button aria-expanded>` accordion with CSS-animated answer panels
- cta: full-width emerald section with headline, supporting line, email signup form or prominent CTA, high-contrast text pairing
- footer: secondary links (About, Features, Pricing, FAQ, Contact, Privacy Policy, Terms), Material Symbols social icons, copyright line

## DO / DONT
- do: use soft-curve organic inline SVG separators between sections; apply green border + green shadow focus rings on buttons and form fields; disable heartbeat pulse under `prefers-reduced-motion`
- dont: use pure `#ffffff` on light backgrounds/cards or pure black in dark mode; use inline SVG for UI icons or local icon files; omit dark mode despite source spec; let decorative curve separators trap focus or block content
