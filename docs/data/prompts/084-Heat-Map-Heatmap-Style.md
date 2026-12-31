# THEME: Heat Map & Heatmap Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: BI/Analytics, 2020s Modern, Data & Engineering; precise, technical, benefit-driven English copy with plausible metrics (e.g., "render 1M cells at 60 fps")
- brand: HeatGrid (wordmark, copy, footer consistent)

## TOKENS
- light: `--bg-primary:#F5F8FC` (cool blue-tinted off-white, never `#ffffff`); `--bg-secondary:#fefefe`; `--text-primary:#0B1220`; `--primary` (blue for CTAs/links); `--secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; heatmap scale `#0080FF -> #fefefe/#FFE066 -> #FF0000` via `--heat-cold:#0080FF`, `--heat-cool`, `--heat-mid`, `--heat-warm:#FFE066` (badges/highlights), `--heat-hot:#FF0000` (data intensity/danger only), `--gradient-heat`, `--gradient-heat-divergent` (blue<->red for +/-; plus monochromatic single-hue secondary option)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` override (`localStorage` key `theme`, fallback `prefers-color-scheme`); `--bg-primary:#0D1321`; `--bg-secondary:#151D2E`; `--text-primary:#E8EEF7`; adjusted heatmap scale `--heat-cold:#4DA6FF`, `--heat-mid:#1C2434`, `--heat-hot:#FF4D4D` for dark-canvas legibility
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `background-color var(--transition-normal)` on heatmap cells; hero interval cycles `data-intensity` values (disabled under `prefers-reduced-motion`, no `aria-live` spam)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-display`, headings/display) and `Inter` (`--font-base`, body)
- scale: fluid sizing, zero horizontal overflow; heatmap grid reduces columns or cell size on small viewports
- icons: Google Material Symbols (Rounded); glyphs: `grid_on` (wordmark), `bolt`, `compare_arrows`, `public`, `person`, `menu`, `close`; SVG/canvas forbidden for icons (explicit exception: 1 optional decorative geographic mini-map with `role="img"` + accessible name)

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--danger` (hot red, distinct in both modes)
- card: `.card--featured` pricing tier with heat-gradient border/accent and "Most popular" badge using `--heat-warm`
- other: `.heatmap` matrix uses `display:grid` (explicit Flexbox exception); cells are `<button type="button">` with `data-intensity="0".."10"` styled solely via CSS attribute selectors (e.g., `.heatmap__cell[data-intensity="7"]`); hover brightness/scale/outline; click/Enter/Space reveals `.tooltip` (`role="tooltip"`, positioned via CSS modifiers, closes on `Esc`/outside-click/blur); every cell carries `aria-label` (region, value, intensity word); `.legend` with `linear-gradient` `--gradient-heat` bar, min/max labels, numeric ticks

## SECTIONS
- header: sticky nav; `grid_on` + "HeatGrid" wordmark; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle (`aria-pressed`, dynamic `aria-label`); primary CTA "Get Started"
- hero: subtle CSS-only grid texture background; eyebrow badge, H1 ("See your data glow: intensity mapping for modern analytics teams"), subheadline, dual CTAs ("Start free trial", "View live demo"); interactive `.heatmap` matrix + `.legend` centerpiece
- features: 3 cards: (1) Real-Time Intensity Mapping (`bolt`), (2) Divergent +/- Analysis (`compare_arrows`, demonstrates `--gradient-heat-divergent`), (3) Matrix & Geographic Layouts (`public`, optional decorative geo mini-map)
- how_it_works: 3 numbered steps (01/02/03) with icons and CSS-only connecting line: Connect your data source -> Configure your color scale -> Explore, share, decide
- testimonials: 3 Data & Engineering personas (data engineer, analytics lead, CTO): quote, name, role, initials circle or `person` icon, Material Symbol star rating
- pricing: 3 tiers: Starter / Pro (`.card--featured`, "Most popular" badge) / Enterprise; price, check-icon feature list, CTA
- faq: 5-6 accordion items (color scale config, data source integrations, export options, large-dataset performance, accessibility support, divergent scales)
- cta: high-contrast `--gradient-heat` or `--primary` gradient band, H2, supporting line, `.input-group` email form with loading->success states + `aria-live` confirmation
- footer: columns (Product, Resources, Company, Legal), Material Symbol social icons, copyright, small print

## DO / DONT
- do: map cell colors solely via `data-intensity="0".."10"` CSS selectors; pair every cell color with `aria-label`, tooltip, and `.legend` numeric ticks
- dont: never use `element.style`, inline CSS, or hardcoded cell colors in HTML/JS; never use `#ffffff` in light mode; never use SVG/canvas for UI icons (only 1 optional decorative geo mini-map)
