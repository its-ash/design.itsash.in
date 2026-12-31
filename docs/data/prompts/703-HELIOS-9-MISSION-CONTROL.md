# THEME: HELIOS-9 // MISSION CONTROL
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary interactive mission-control console; warm amber signal accents against deep space navy and warm cream paper; precision instrumentation, orbital diagrams, telemetry readouts, launch sequencing, constant micro-feedback
- brand: fictional solar-operations platform `"HELIOS-9 // MISSION CONTROL"`; concise English mission-control copy; mono `// EYEBROW LABELS`; zero lorem ipsum

## TOKENS
- light: (DEFAULT); `--primary:#FFB347` (Helios Amber); `--secondary:#8A8272` (Signal Taupe); `--bg-primary:#F5F0E4` (warm paper derived from `#E8DCC8`, never `#ffffff`); `--bg-secondary:#E8DCC8`; `--text-primary:#0C0F14`; `--text-secondary:#5C5546` (darkened taupe for AA); `--accent-text:#A36200` (darkened amber for text/links); `--border-default:#D6CBB2`; `--text-success:#15803D`; `--border-success:#16A34A`; `--text-error:#B3261E`; `--border-error:#DC2626`
- dark: (`.dark` + `@media (prefers-color-scheme: dark)`); `--primary:#FFB347`; `--secondary:#8A8272`; `--bg-primary:#0C0F14`; `--bg-secondary:#11151C` (raised surfaces `#141922`); `--text-primary:#E8DCC8`; `--text-secondary:#A9A28E`; `--accent-text:#FFB347`; `--border-default:#2A2F3A`; `--text-success:#4ADE80`; `--border-success:#22C55E`; `--text-error:#F87171`; `--border-error:#EF4444`
- shape: `--radius-sm:6px; --radius-md:12px; --radius-lg:20px`; `--shadow-sm`/`--shadow-md` (warm-tinted light, deep black dark); `--spacing-gap:clamp(1rem, 3vw, 2rem)`; container `max-width:72rem`; `--z-nav:900; --z-dropdown:1000; --z-modal:1050; --z-toast:1100`
- motion: `--transition-fast:140ms; --transition-normal:280ms; --ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `conic-gradient` radar sweep (~12s linear infinite), pulsing `box-shadow` beacons, skeleton/badge shimmer, `:nth-child()` stagger scroll-reveal (visible without JS; JS applies pre-reveal state before observing)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter'` (body); `--font-display:'Space Grotesk'` (headings); `--font-mono:'JetBrains Mono'` (eyebrow labels, telemetry chips, prices, step indices)
- scale: fluid `clamp()` sizing; reused `.section-header` (mono `//` eyebrow, display H2, lead paragraph); gradient-ink headline `<span>` (`#0C0F14 -> #A36200` light; `#FFB347 -> #E8DCC8` dark; >=3:1 contrast)
- icons: Google Material Symbols Rounded (`sunny`, `rocket_launch`, `insights`, `explore`, `shield`, `format_quote`, `check`, `expand_more`, `light_mode`, `dark_mode`, `mail`, `language`, `rss_feed`, `progress`, `error`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (amber gradient fill + `#0C0F14` text, ~10:1), `.btn--secondary` (bordered ghost, themed text), `.btn--danger` (distinct in both themes); focus `box-shadow` ring; loading disables double-clicks + rotating `progress` icon or border ring
- card: `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + amber border shift; `.card--featured` (gradient border + shimmering `"MOST POPULAR"` badge); `.card--skeleton` + `.card--empty` defined
- other: Tailwind Play CDN (`https://cdn.tailwindcss.com`, no inline config) for layout/spacing utilities only (`flex`, `grid`, `gap`, `p-*`, `items-center`), fallback custom CSS if offline; BEM for custom classes; `localStorage` key `helios-theme` (all JS in deferred `script.js`, zero inline scripts); modal `"Mission Brief"` (opened by Hero secondary CTA, simulated `"Decrypting transmission..."` loading delay); CSS Grid 2D sections (`repeat(auto-fit, minmax(...))` collapsing <768px)

## SECTIONS
- header: sticky navbar; `sunny` icon in amber-gradient tile + mono wordmark `"HELIOS-9 // MISSION CONTROL"`; anchors (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; `"Initiate Launch"` primary CTA; backdrop blur + shadow on scroll; mobile hamburger disclosure
- hero: 2-col->1-col split over radial amber glow + masked `repeating-linear-gradient` console grid; left: mono eyebrow `"// SOLAR OPERATIONS PLATFORM - MISSION 09"`, gradient-span H1, subcopy, primary CTA (`#pricing`) + secondary CTA (`"View Mission Brief"` -> modal), live 3-chip mono status strip with pulsing beacons (`"ALL SYSTEMS NOMINAL"`, `"UPLINK 98.7%"`, `"SOLAR FLUX STABLE"`); right: `aria-hidden` CSS orbital radar (`aspect-ratio:1/1`, concentric rings, 12s rotating conic sweep, pulsing amber core, corner mono readouts)
- features: 3->1 col; `aspect-ratio:1/1` amber-tinted gradient icon tile, mono index `01`-`03`, H3, copy, `"Learn more"` link (`insights` Real-Time Telemetry, `explore` Autonomous Course Correction, `shield` Radiation-Hardened Security)
- how_it_works: `"Mission Sequence"`, 3->1 col with desktop connector line; large amber mono numerals + icon + H3 + copy: `01 CALIBRATE`, `02 LAUNCH`, `03 COMMAND`; `:nth-child()` staggered reveal
- testimonials: 3 quote cards; `format_quote` icon, quote, CSS gradient-initials avatar, fictional name + role (e.g. `"Dr. Mara Voss - Flight Director, Aegis Orbital"`), Material star rating with accessible text alternative
- pricing: 3->1 col + monthly/annual toggle (`aria-pressed`, animated price swap); Probe (`$0`), Orbiter (`$49/mo`, `.card--featured`, shimmering `"MOST POPULAR"` badge), Flagship (custom); mono tier eyebrow & price, `check` list, full-width `.btn` (clicks demonstrate loading state)
- faq: 5-6 themed Q&As; button + panel CSS height/max-height transition, rotating `expand_more`
- cta: full-width theme-aware gradient band (AA in both modes); liftoff headline, copy, email `.input-group` demonstrating loading->success (`aria-live`) + inline error
- footer: dark ink `#0C0F14` + cream text in light mode, differentiated surface in dark mode; brand blurb, 4 link columns (Product, Company, Resources, Legal), social icons (`mail`, `language`, `rss_feed`), `"© 2025 HELIOS-9 // MISSION CONTROL. All systems nominal."`; hover amber underline

## DO / DONT
- do: default first visit to light theme while honoring `prefers-color-scheme: dark` and persisting in `localStorage`; use `var(--accent-text)` `#A36200` for amber text on light backgrounds
- dont: use raw `#FFB347` as text on light backgrounds; use pure `#ffffff`; put inline `<script>` blocks, `style="..."`, or `onclick` handlers in HTML
