# THEME: Precision Technology Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Industrial, Precise, Minimalist; 2026+ Nano-Technology (Data & Engineering); technically credible 2nm semiconductor copy (GAA transistors, EUV lithography, ISO Class 1 cleanrooms, yield, wafer volume)
- brand: one credible fictional 2nm semiconductor chip company (e.g., "NANOVA Semiconductor"), consistent across logo, copy, footer

## TOKENS
- light: default (`:root`); `--primary:#003366` (Industrial Blue); `--secondary:#00BFFF` (Electric Blue: accents, glows, focus rings, large highlights only; never small body text on light bg); `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#ECEFF1`; `--bg-alt:#E0E0E0` (exact Light Gray alternating section bands); `--text-primary:#002D62`; `--text-secondary:#36454F` (Charcoal); `--text-success:#008000`; `--text-error:#C62828`; `--text-on-primary:#fefefe`; `--silver:#C0C0C0` (metallic dividers/chip visuals); `--accent-warm:#FFA500` (badges/warnings, always paired with `#002D62` dark text); `--border-default:#E0E0E0`; `--border-strong:#C0C0C0`; `--border-success:#008000`; `--border-error:#C62828`
- dark: overrides source "Dark: No" flag; mandatory via `.dark` + `@media (prefers-color-scheme: dark)` + `localStorage`; `--primary:#00BFFF` paired with `--text-on-primary:#04121F`; `--secondary:#66C7FF`; `--bg-primary:#0A121A`; `--bg-secondary:#16222E`; `--bg-alt:#0F1822`; `--text-primary:#E6EDF5`; `--text-secondary:#9FB0C0`; `--text-success:#4CAF50`; `--text-error:#EF5350`; `--border-default:#263745`; `--border-strong:#36454F`; `--silver:#8FA1B3`
- shape: sharp industrial `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm:0 2px 5px rgba(0,0,0,0.05)`, `--shadow-md:0 8px 24px rgba(0,20,40,0.12)`, `--glow-accent:0 0 12px rgba(0,191,255,0.35)`; `--spacing-gap:1.5rem`, `--spacing-section:clamp(4rem,8vw,7rem)`; `--z-header:900`, `--z-dropdown:1000`, `--z-modal:1100`, `--z-toast:1200`
- motion: `--transition-fast:150ms ease-in-out`, `--transition-normal:300ms ease-in-out`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; hero chip assembly sequence (core scales in, traces draw, glow pulses, scan beam sweeps), animated stat counters via `IntersectionObserver`; all disabled under `prefers-reduced-motion` (counters render final values immediately)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Roboto` (`--font-base`) and `IBM Plex Mono` (`--font-mono`, technical labels, stats, eyebrows, step numbers)
- scale: fluid `clamp()` typography, `scroll-margin-top` on all sections
- icons: Google Material Symbols (Outlined, `.material-symbols-outlined`, `aria-hidden="true"`); suggested: `memory`, `precision_manufacturing`, `bolt`, `analytics`, `schema`, `verified`, `check_circle`, `expand_more`, `arrow_forward`, `star`, `menu`, `close`, `light_mode`, `dark_mode`, `engineering`, `shield_lock`; zero inline SVGs (recreate `circuit-pattern.svg` via 20px layered CSS `repeating-linear-gradient`), zero external images

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--danger` (distinct in both modes); hover adds subtle `--glow-accent`; focus ring uses `--secondary`
- card: `--bg-secondary`, `--border-default`, `--radius-md`; `focus-within` highlights border in `--secondary`; skeleton + empty state classes
- other: mobile nav panel uses modal pattern (opening/open/closing transitions, backdrop, `Esc`/overlay close, focus return); FAQ uses native `<details>`/`<summary>` with `grid-template-rows:0fr->1fr` and 180deg rotating `expand_more`; nav links feature growing circuit-trace underline on hover

## SECTIONS
- header: `position:sticky`, `--bg-primary`, `border-bottom:1px solid var(--border-default)`, `--shadow-sm`; `memory` icon + wordmark, links (Features, How It Works, Pricing, FAQ), theme toggle (`light_mode`/`dark_mode` visibility via CSS), header CTA, mobile hamburger
- hero: 2-col flex; CSS engineering grid + 20px `repeating-linear-gradient` circuit pattern + subtle radial `--secondary` glow; left: mono eyebrow ("2NM PROCESS NODE"), H1, subheadline, dual CTAs ("Request Access", "View Specifications"), 3-stat counter row (e.g., "2 nm process node", "+15% performance", "-30% power per transistor", "99.9% yield target"); right: pure-CSS 2nm chip die (inner core, `--silver` pin traces, pulsing Electric Blue trace network, assembly animation + scan beam)
- features: 3 cards (3->1 col): atomic-level EUV lithography precision, energy efficiency per transistor, cleanroom reliability/yield
- how_it_works: 3-step stepper with CSS gradient circuit-trace line + pulsing dot, mono step numbers: 01 Design & Simulation, 02 Fabrication, 03 Validation & Delivery
- testimonials: 3 cards: quote, 5 `star` icons (`aria-label="Rated 5 out of 5"`), CSS gradient initials avatar, name, role, fictional company
- pricing: 3 tiers: "Research" / "Production" (highlighted, `--accent-warm:#FFA500` "Most Popular" badge with `#002D62` dark text, `--secondary` border, primary CTA) / "Enterprise"
- faq: 5-6 native `<details>`/`<summary>` items (availability, volume minimums, certification, IP security, lead times, support)
- cta: full-width band with CSS circuit/grid background + `--secondary` glow; headline, copy, email `.input-group`, "Talk to Sales" secondary link
- footer: brand + tagline, 4 link groups (Product, Company, Resources, Legal), text-based social links (no brand SVGs), dynamic copyright year, legal bar

## DO / DONT
- do: recreate the 20px circuit pattern with layered CSS `repeating-linear-gradient`; always pair `#00BFFF` surfaces with `#04121F` and `#FFA500` badges with `#002D62`; use native `<details>`/`<summary>` for FAQ
- dont: never use `#00BFFF` for small body text on light backgrounds; never add `circuit-pattern.svg` or any external image/SVG files; never use `#ffffff`
