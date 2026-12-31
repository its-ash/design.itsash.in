# THEME: Astryx Chocolate
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm, earthy, organic, cozy, artisanal 2026 Meta aesthetic; generous whitespace, oversized Fraunces headings, soft 12px+ radii, warm brown-tinted shadows, amber accents; pure-CSS textures (layered radial gradients, subtle repeating-gradient grain, blurred decorative blobs); no external images
- brand: "Astryx Chocolate" (fictional artisanal bean-to-bar chocolate brand); all copy in English; BEM naming only (`.hero__title`, `.pricing-card__price`, `.faq__button`); Tailwind CSS utilities or `@layer`/`@apply` mapped 1:1 to tokens; `localStorage` key `astryx-theme`

## TOKENS
- light: `--primary:#965E03` (brand brown fills/links, pair with cream text); `--secondary:#6B2203` (dark chocolate display headings & strong text on beige); `--accent:#C08A2E` (muted amber badges, ratings, highlights); `--bg-primary:#F5F1E8` (beige page); `--bg-secondary:#FBF8F0` (warm cream cards/raised surfaces); `--bg-tertiary:#ECE3CE` (deeper beige alternating bands); `--text-primary:#6B2203`; `--text-secondary:#8C6F52`; `--text-success:#3F7D4E`; `--text-error:#B3361F`; `--border-default:#E2D8C2`; `--border-error:#B3361F`; `--border-success:#3F7D4E`
- dark: `.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) { ... } }`: `--primary:#D19A3F` (lifted amber-brown); `--secondary:#F5EFE2` (cream strong text); `--accent:#C08A2E`; `--bg-primary:#23130A` (deep chocolate); `--bg-secondary:#2F1D0F`; `--bg-tertiary:#180C05`; `--text-primary:#F5EFE2`; `--text-secondary:#C9B496`; `--text-success:#8CC49A`; `--text-error:#E58A73`; `--border-default:rgba(245,239,226,0.16)`; `--border-error:#E58A73`; `--border-success:#8CC49A`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.35)`; `--shadow-md:0 12px 32px rgba(0,0,0,0.45)`
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm:0 2px 8px rgba(107,34,3,0.08)` (warm brown-tinted); `--shadow-md:0 12px 32px rgba(107,34,3,0.14)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; single-col <640px, multi-col >=768px, safe 320px-1920px
- motion: `--transition-fast:175ms`; `--transition-normal:410ms`; `--ease-standard:cubic-bezier(0.24,1,0.4,1)`; `transition:all var(--transition-normal) var(--ease-standard)` base, `var(--transition-fast)` micro-states; optional JS scroll-reveal (visible if JS fails)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Albert Sans` (400,500,600,700) -> `--font-base`; `Fraunces` (400-700, italic optional) -> `--display-font` (all display headings, tier names, step numerals)
- scale: hero `h1` Fraunces `clamp(2.5rem,6vw,4.5rem)`; section titles Fraunces `clamp(2rem,4vw,3rem)`; body Albert Sans `1-1.125rem`, line-height `1.6`
- icons: Material Symbols Rounded (`<span class="material-symbols-rounded">`); signature glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `eco`, `coffee`, `local_shipping`, `format_quote`, `star`, `check`, `check_circle`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn` + `.btn--primary` (brown `--primary` + cream text), `.btn--secondary`, `.btn--ghost`, `.btn--danger`, `.btn--loading`, `.btn--success`, `.btn--error`; Albert Sans 600, `--radius-md`; focus ring via `var(--primary)`
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`, `--spacing-gap`); hover `translateY(-2px)` + `--shadow-md`; focus-within border `--primary`; `.skeleton` shimmer keyframes; `.empty-state` (Material Symbol + guidance text)
- other: `.toast` (bottom-fixed, `role="status"`, `aria-live="polite"`, `--z-toast`); accessible mobile nav drawer (410ms `var(--ease-standard)`, `close` icon, focus trap, body scroll lock, `--z-modal`); `.faq__button` with `expand_more` rotating 180deg; `.input-group` with `check_circle` valid icon

## SECTIONS
- header: sticky translucent `--bg-primary` + backdrop blur, `--z-dropdown`; Fraunces wordmark "Astryx" + small "Chocolate" tag, anchor nav (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`), CTA, theme toggle (`dark_mode`/`light_mode`); <768px collapses to `menu` icon btn opening drawer
- hero: amber-accent eyebrow badge (bean-to-bar / small-batch), Fraunces `h1`, subheadline, 2 CTAs (`Shop the Collection` -> `#pricing` `.btn--primary`; `Our Story` -> `#how-it-works` `.btn--secondary`), trust row with amber `star` icons + review count, CSS-composed warm gradient/texture visual (stacks below text on mobile)
- features: heading + intro + 3 interactive `.card`s (`eco`, `coffee`, `local_shipping`, Fraunces titles, 2-line bodies, "Learn more" links) covering single-origin sourcing, small-batch craftsmanship, ethical/sustainable practices
- how_it_works: 3 steps with oversized Fraunces numerals (`01`/`02`/`03`), title + short copy (choose box -> handcrafted in small batches -> delivered fresh), CSS connector line on desktop only
- testimonials: 3 `.card` quotes on `--bg-tertiary` band; `format_quote` symbol, 5 amber `star` symbols, quote, name + role
- pricing: 3 `.pricing-card` tiers (e.g. Taster Box / Artisan Selection / Connoisseur Circle, ~$29/$59/$99 with clear cadence labels); Fraunces tier name, price, 4-5 check items, CTA; middle `.card--featured` with amber border, "Most Loved" badge, elevated emphasis without layout shift
- faq: 5-6 Q&As (shipping, sourcing, allergens, subscriptions, gifting, returns); single-column max-width ~760px, `--bg-secondary` cards
- cta: full-width dark-chocolate band (cream text pairing in both themes), Fraunces headline, supporting line, newsletter `.input-group` with `.toast` feedback + secondary CTA link
- footer: 4-col grid: brand blurb + Material social icons, `Shop`, `Company`, `Support` links; bottom bar `(c) 2026 Astryx Chocolate`, Privacy/Terms links, back-to-top control

## DO / DONT
- do: mirror `.dark` inside `@media (prefers-color-scheme: dark) { :root:not(.light) { ... } }`; use warm brown-tinted light shadows; pair `--primary` brown buttons with cream text; include `.toast` and mobile drawer
- dont: never use `#ffffff` or `#000` (uses `#FBF8F0` cream instead); never hardcode hex values outside token definitions; never omit any Section 2 component state from CSS
