# THEME: 3D Product Preview
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS; live interactive 3D product preview platform (360 deg rotation, pinch-to-zoom, material switching, AR placement); professional, modern, conversion-focused
- brand: fictional SaaS brand (e.g., "Orbitly"); English copy; no lorem ipsum

## TOKENS
- light: `--bg-primary:#E8E8E8` (Soft Grey); `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#17171C`; `--text-secondary:#55555E`; `--primary:#4F46E5`; `--primary-hover:#4338CA`; `--primary-contrast:#fefefe`; `--secondary:#0EA5E9`; `--text-success:#15803D`; `--text-error:#DC2626`; `--border-default:#D6D6DC`; `--border-error`; `--border-success`; `--viewer-gradient` (studio radial gradient with faint cyan/indigo glows)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` ("Partial/Partial" mode: 3D viewer stage may keep consistent neutral studio backdrop for model legibility while all page chrome switches); `--bg-primary:#0E0E12`; `--bg-secondary:#1A1A21`; `--text-primary:#F4F4F6`; `--text-secondary:#A6A6B3`; `--primary:#818CF8`; `--primary-hover:#A5B4FC`; `--primary-contrast:#101014`; `--secondary:#38BDF8`; `--text-success:#4ADE80`; `--text-error:#F87171`; `--border-default:#2B2B33`; `--border-error:#F87171`; `--border-success:#4ADE80`; deeper `--shadow-sm`/`--shadow-md`
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:22px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap:1rem`; `--spacing-section:clamp(4rem, 8vw, 7rem)`; `--z-header:90`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables `auto-rotate` via JS `matchMedia`, shimmer, pulse, hover transforms, and smooth anchor scroll (opacity fades only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (500-700, `--font-display`) + `Inter` (400-600, `--font-base`)
- scale: fluid `clamp()` display & section spacing; breakpoints ~768px/1024px
- icons: Google Material Symbols Rounded (`font-variation-settings` FILL 0/1 in CSS); `dark_mode`/`light_mode`, `view_in_ar`, `cloud_off`, `close`, `expand_more`, `360`, `palette`, `upload`, `tune`, `rocket_launch`, `star`, `person`, `check`; zero inline SVGs or local icon files (GLB + poster permitted as 3D content assets; footer social links as text links)

## COMPONENT OVERRIDES
- btn: `--radius-md`, weight 600, min 44x44px; `.btn--primary` (filled indigo, `--primary-contrast` text); `.btn--ghost` (transparent, `--border-default`); `.btn--danger` (distinct in both themes); `.btn--icon`; `.btn--ar`; active `scale(0.97)`; `.is-loading` (`::after` CSS spinner); `.is-success`/`.is-error`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border `--primary`; `.skeleton` shimmer keyframe; structured error/empty state (`cloud_off` + guidance + Retry)
- other: clean custom CSS with BEM exclusively (no Tailwind except optional preflight/reset); Google `<model-viewer>` CDN component (`camera-controls`, `touch-action="pan-y"`, `auto-rotate`, `shadow-intensity`, `shadow-softness`, `environment-image="neutral"`, `exposure`, `poster`, `reveal="auto"`, `ar`, `ar-modes="webxr scene-viewer quick-look"`, placeholder GLB e.g. `https://modelviewer.dev/shared-assets/models/Astronaut.glb`, API attrs permitted); `.hero__stage` with `--viewer-gradient`, `--radius-lg`, CSS gradient reflection plane, overlay hint chip ("Drag to rotate · Pinch to zoom · Tap hotspots", fades after first pointer interaction); `.configurator` row of 3-4 `.configurator__swatch` buttons (`aria-pressed`, `aria-label`: Midnight Black, Arctic Silver, Electric Indigo, Cyan Glow) updating `setBaseColorFactor` (or `src` swap fallback); 2-3 `slot="hotspot-..."` pulsing dots ("Seamless finish", "Precision-milled edge"); `slot="ar-button"` `.btn--ar`; "Book a Demo" `.modal` (centered, backdrop fade + panel scale/translateY, focus trap, email form loading->success); native `<details class="faq__item">`/`<summary class="faq__question">` with 180deg rotating `expand_more`

## SECTIONS
- header: sticky `.header`, subtle blur + bottom border; `view_in_ar` + wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, "Book a Demo" `.btn--primary`; mobile `.menu-toggle` dropdown (`--z-dropdown`)
- hero: 2-col (stacks mobile); left: eyebrow ("3D Commerce Platform"), `--font-display` H1 ("Put your product in their hands, before they buy."), subheadline, "Start Free Trial" (`.btn--primary`) + "Book a Demo" (`.btn--ghost`, opens modal), trust line ("Trusted by 2,400+ storefronts · 38% higher add-to-cart"); right: full `.hero__stage` 3D viewer, swatches, hotspots, AR button, hint chip, skeleton
- features: 3 cards: "True 360° Freedom" (`360`), "Material & Color Configurator" (`palette`), "AR-Ready Out of the Box" (`view_in_ar`)
- how_it_works: 3 numbered steps (01 "Upload your model" `upload`, 02 "Configure the experience" `tune`, 03 "Embed & ship" `rocket_launch`) with connecting line, vertical on mobile
- testimonials: 3 cards with quote, 5 filled `star`s, gradient circle avatar with `person` icon (no external images), name, role, company
- pricing: 3 tiers: Starter ($0/mo, 1 model, watermark), Pro ($49/mo, 25 models, AR, hotspots, `.card--pricing-featured` + "Most Popular" badge + stronger border/glow + `.btn--primary`), Enterprise (Custom, SSO, SLA, API); `check` lists, `.btn--ghost` elsewhere
- faq: 5-6 native `<details>` items (formats, performance/LOD, AR support, pricing, storefront integration, accessibility)
- cta: centered H2 ("Ready to ship 3D previews?"), supporting line, `.input-group` email capture + "Start Free Trial" (loading->success, `aria-live`)
- footer: `--bg-secondary` (or darker panel), brand + 1-line desc, 4 link cols (Product, Company, Resources, Legal), text social links, copyright

## DO / DONT
- do: use `<model-viewer>` CDN instead of Three.js; handle `load` fade-in and `error` retry fallback; substitute `#fefefe` for `#ffffff`; pair `#101014` text on `#818CF8` in dark mode
- dont: hand-roll Three.js or custom render loops; use SVGs for footer social icons; use inline `style="..."` (model-viewer component attributes are permitted)
