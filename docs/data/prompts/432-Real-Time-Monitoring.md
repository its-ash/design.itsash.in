# THEME: Real-Time Monitoring
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern; live data updates, status indicators, alert notifications, streaming data visualization, active monitoring telemetry aesthetic
- brand: fictional real-time monitoring / BI-analytics product (invent fitting name); realistic SRE/engineering-lead English copy; all streaming/telemetry simulated client-side (static page exception: do NOT open real WebSockets or network connections)

## TOKENS
- light: cool slate/ice `--bg-primary` (e.g., `#f2f5fa`, never pure white); `--bg-secondary:#fefefe`; `--primary`, `--secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; status tokens `--status-critical:#FF0000`, `--status-warning:#FFA500`, `--status-normal:#22C55E`, `--status-updating:#3B82F6`; chart tokens `--chart-line-1`..`--chart-line-4`, `--stream-highlight`
- dark: `@media (prefers-color-scheme:dark)` + `.dark` on `<html>`; `localStorage` / `prefers-color-scheme` applied before first paint to prevent flash; deep navy/slate (e.g., `--bg-primary:#0b1220`, `--bg-secondary:#111a2e`) with light text; lighten/saturate status hues for WCAG contrast (e.g., critical text `#ff6b6b`; never raw `#FF0000` text on dark)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast` (strictly toasts > modals > dropdowns)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS keyframe pulse/blink on `.status-dot` and critical alert `box-shadow` glow; under `prefers-reduced-motion:reduce`, pulse/blink/spin/stream animations become static or opacity-only, charts update instantly without transitions, and live text updates continue

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-base:Inter`; `--font-mono:'JetBrains Mono'` with `font-variant-numeric:tabular-nums` for all numeric/telemetry readouts (KPIs, prices, timestamps) to prevent jitter
- scale: fluid sizing down to 320px; `h1`-`h3` hierarchy
- icons: Google Material Symbols only (`notifications_active`, `monitoring`, `health_and_safety`, `cable`, `tune`, `bolt`, `check_circle`, `autorenew`, light/dark icons, close/chevron)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (distinct critical alert styling in light & dark); `.is-loading` sets `aria-busy="true"`
- card: `.card` with `--bg-secondary`, subtle border + `--shadow-sm`; `.card--featured` middle pricing tier gets accent border, glow, "Most Popular" badge
- other: Tailwind CSS (`@layer`/`@apply`) or clean CSS mapping to vars (`.btn`, `.card`, `.input-group`, `.status-dot`, `.toast`); JS visual updates allowed ONLY via class toggles, `textContent`, or `el.style.setProperty('--token', value)`; `.status-dot` (`--critical` red pulse+glow, `--warning` orange slower pulse, `--normal` green steady pulse, `--updating` blue blink) ALWAYS paired with visible text label + `aria-label`/sr-only text; `.toast` (`position:fixed`, `--z-toast`, `--critical`/`--warning`/`--normal`, CSS progress bar auto-dismiss, manual close, `aria-live="polite"` or `assertive` for critical, throttled max ~1 every 10s); pure CSS/DOM streaming charts (`.chart__bar` flex containers driven by `--bar-value`, or gradient sparklines); visually-hidden skip-to-content link

## SECTIONS
- header: sticky; Google Icon + product name, anchor nav (Features, How It Works, Pricing, FAQ), `role="status"` connection indicator (pulsing green dot + "Live", periodically cycles to blue "Syncing" for 1-2s), theme toggle (`aria-pressed`, `aria-label`), primary CTA; mobile keyboard-operable nav toggle (`aria-expanded`/`aria-controls`) or stack
- hero: headline, subheadline, dual CTAs ("Start Monitoring Free" primary / "View Live Demo" secondary), live dashboard mock `.card` centerpiece: header row (title, connection dot, auto-refresh badge with spinning `autorenew` + "Updated Xs ago" ticker), KPI chips (CPU / Memory / Latency in mono `tabular-nums` + status dots, ticking live), streaming CSS bar chart (starts as shimmering skeleton, animates in at ~1-2s cadence), 2-3 item alert feed with severity icons & timestamps
- features: 3 `.card`s: (1) Real-Time Alerting (`notifications_active`), (2) Streaming Dashboards (`monitoring`), (3) System Health Overview (`health_and_safety`), each with a live micro-visual (mini sparkline, blinking status grid, or alert row)
- how_it_works: 3 steps: 01 Connect your data sources (`cable`), 02 Configure thresholds (`tune`), 03 Get alerted in real time (`bolt`); horizontal connector desktop -> vertical mobile
- testimonials: 3 quote cards with CSS initials-circle avatars, quote, name, role, company (SRE/engineering-lead copy)
- pricing: 3 tiers (Starter / Pro `.card--featured` / Enterprise); mono-font price, `check_circle` feature list, CTA buttons (secondary / primary / secondary)
- faq: 5 accordion questions (`<details>`/`<summary>` or button + `aria-expanded`/`aria-controls`), CSS-animated open/close, rotating chevron
- cta: full-width accent panel, headline, subcopy, email `.input-group` + primary button (invalid -> inline error; valid -> loading -> success state + success toast)
- footer: brand blurb, 4 link groups (Product, Resources, Company, Legal), social icon buttons with `aria-label`s, copyright, status line ("All systems operational" with pulsing green dot)

## DO / DONT
- do: simulate all streaming, KPI ticks, connection cycling, and throttled toasts locally in `script.js` via `setProperty`; apply theme before first paint; pair every status dot with text/icon; maintain BEM naming
- dont: do NOT open real WebSockets or network connections; do NOT assign direct JS style props like `el.style.height`; do NOT use raw `#FF0000` text on dark backgrounds; do NOT use chart libraries, SVG paths, inline SVGs, local icon files, or lorem ipsum
