# THEME: NOON: drink the daylight
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s Digital; liquid chrome, frosted translucent glass, daylight aurora orbs, blur, amber/violet glow, parallax depth, soft neumorphic tiles; Light default, full Dark Mode mandatory
- brand: NOON, a sun-brewed vitamin-D sparkling beverage brand; original English copy; hand-authored CSS in `@layer` (`tokens, base, layout, components, utilities`) with strict BEM; no inline SVGs or lorem ipsum

## TOKENS
- light: `--primary:#FFB23E` (daylight amber); `--secondary:#B892FF` (liquid violet); `--accent:#5EEAD4` (glacier teal); `--bg-primary:#FFF9F0` (never `#ffffff`; `#fefefe` max if near-white needed); `--bg-secondary:#F6EEDF`; `--text-primary:#1B1230`; `--text-secondary:#4A3B66`; `--text-success:#0E8F6B`; `--text-error:#D93A3A`; `--border-default:rgba(27,18,48,0.10)`; `--glass-bg:rgba(255,255,255,0.55)`; `--glass-border:rgba(255,255,255,0.65)`; `--glass-blur:18px`
- dark: `--bg-primary:#1B1230`; `--bg-secondary:#221533`; `--text-primary:#FFF9F0`; `--text-secondary:rgba(255,249,240,0.72)`; `--text-error:#FF6B6B`; `--text-success:#34D399`; `--border-default:rgba(255,255,255,0.12)`; `--glass-bg:rgba(34,21,51,0.50)`; `--glass-border:rgba(255,255,255,0.14)`; brand colors `#FFB23E`, `#B892FF`, `#5EEAD4` unchanged (pass AA on both)
- shape: `--radius-sm:10px`, `--radius-md:18px`, `--radius-lg:28px`, `--radius-full:999px`; `--shadow-sm`, `--shadow-md`; `--spacing-gap:clamp(1.25rem, 3vw, 2rem)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; `.glass`/`.glass-card`: `var(--glass-bg)` + translucent top-to-bottom gradient, `backdrop-filter:blur(var(--glass-blur)) saturate(160%)` (+ `-webkit-`), `1px solid var(--glass-border)`, `var(--radius-lg)`, `box-shadow:var(--shadow-md), inset 0 1px 0 rgba(255,255,255,0.35)`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.22, 1, 0.36, 1)`; 18-30s alternate infinite aurora orb drift; shine-sweep pseudo-element on `.btn--primary` hover; mouse/scroll `translate3d(...)` hero parallax (only when `pointer: fine` and `prefers-reduced-motion: no-preference`); IntersectionObserver reveals; disable ambient/parallax/entrance motion under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Unbounded'` (500/700) for wordmark & headings; `--font-base:'Inter'` (400/500/600) for body
- scale: chrome gradient `linear-gradient(120deg, #FFB23E, #B892FF 45%, #5EEAD4)` (`background-clip:text; color:transparent;` + hover glow) ONLY on hero H1 & wordmark (`>=2.5rem`), body uses solid `--text-primary`/`--text-secondary`; container `max-width:72rem`, `scroll-margin-top:96px`
- icons: Google Material Symbols Rounded (`wb_sunny`, `water_drop`, `bolt`, filled `star`, `check`, `expand_more`, `light_mode`, `dark_mode`); `font-variation-settings` for filled icons; zero inline SVGs, local files, or emoji

## COMPONENT OVERRIDES
- btn: Pill radius, >=44x44px; `.btn--primary` uses brand gradient + `#1B1230` ink text + clipped shine-sweep pseudo-element + colored hover glow; `.btn--ghost` uses glass recipe; `.btn--loading` reserves label width; `.btn-danger` distinct red in both themes
- card: `.glass` recipe + `--bg-secondary`; hover `translateY(-2px)` + intensified amber/violet glow; `focus-within` border highlight; `.skeleton` shimmer utility; omit `.empty-state` unless dynamic empty area exists
- other: CSS Grid macro layouts + Flexbox internals (`align-items:center` default; `align-items:stretch` permitted for vertical form stacks); soft dual-shadow neumorphism on theme toggle & icon tiles; daylight aurora (3 `aria-hidden` `blur(60px)` orbs `.orb--amber/.orb--violet/.orb--teal` + optional `repeating-linear-gradient` grid faded via radial `mask-image`); `.input-group` wraps `<label>`, `<input>`, `aria-describedby`/`aria-live="polite"` feedback, `aria-invalid="true"` on invalid; `localStorage` key `noon-theme`; no modal required (mobile overlay if built follows modal a11y rules)

## SECTIONS
- header: Sticky glass navbar with `.is-scrolled` deepened blur/shadow; chrome-gradient "NOON" wordmark, anchor links (Features, How It Works, Pricing, FAQ), neumorphic `aria-label="Toggle dark mode"` toggle, "Shop NOON" primary CTA; optional mobile hamburger overlay
- hero: 2-col CSS Grid (1-col mobile); left: glass eyebrow chip (`wb_sunny`), single H1 ("Drink the daylight." with chrome gradient on "daylight"), 1-sentence subcopy, `.btn--primary` (#pricing) + `.btn--ghost` (#how-it-works), 3 glass stat chips ("0 sugar crash", "100% DV vitamin D", "Glass-bottled"); right: parallax abstract CSS "bottle in light" glass panel (`aspect-ratio`, layered gradients, floating glass badge)
- features: `repeat(3, 1fr)` -> 1-col grid of 3 glass cards: neumorphic icon tile (`wb_sunny`, `water_drop`, `bolt`), H3 ("Solar-Brewed", "Liquid Hydration", "Steady Golden Energy"), 2 lines copy
- how_it_works: 3 numbered glass panels (`01`/`02`/`03`) joined by gradient line (horizontal desktop -> vertical mobile): "Brewed at solar noon", "Bottled in liquid glass", "Drink the daylight" (icon, short title, 1 sentence)
- testimonials: 3-col grid of glass cards: 5 filled `star` icons, original quote, brand-gradient initial avatar circle + name + realistic role/city (e.g. "Marathon runner, Lisbon")
- pricing: 3 tiers: "Dawn" (single bottle), "High Noon" (12-pack, featured: elevated glow, gradient border, "Most Popular" glass badge, desktop scale-up, `.btn--primary`), "Golden Hour" (subscription); price + per-unit note, 4-5 `check` features, CTA (`.btn--ghost` on sides)
- faq: 5-6 items (ingredients, caffeine/vitamin D, shipping, glass recycling, cancellation); `<h3><button aria-expanded aria-controls>` + `role="region"` panel via CSS `grid-template-rows: 0fr -> 1fr`, rotating `expand_more` icon
- cta: Large glass panel with violet/amber glow behind it: H2 ("Your golden hour is waiting."), supporting sentence, email `.input-group` + "Join the Noon List" `.btn--primary` (~1.2s simulated loading -> success state + `aria-live` confirmation)
- footer: Brand col (wordmark, tagline, short desc) + 3 link cols (Explore: anchors; Company: About, Careers, Press; Support: Contact, Shipping, Returns); accessible labeled text social links with Material Symbols (no SVG brand icons); dynamic copyright year + legal links

## DO / DONT
- do: Keep glass alpha high enough for >=4.5:1 body / >=3:1 large text contrast in both modes; gate parallax to `pointer: fine` + `prefers-reduced-motion: no-preference`; animate accordion via `grid-template-rows`
- dont: Use `#ffffff` or pure black; apply chrome gradient text below `2.5rem`; use raw inline SVGs, emoji icons, inline script/styles, or lorem ipsum
