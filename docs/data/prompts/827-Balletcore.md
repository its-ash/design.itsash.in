# THEME: Balletcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Balletcore fashion & lifestyle studio (curated soft-pink capsule drops + styled membership); delicate, confident, romantic, precise; ballet vocabulary (plie, arabesque, rehearsal, curtain call, en pointe) without kitsch
- brand: Invent one short ballet-evoking name (e.g., Pirouette, En Pointe Atelier, Tulle Story) used consistently; polished English copy in sentence case; no lorem ipsum

## TOKENS
- light: "Morning Rehearsal": `--bg-primary: #fdf3f1`; `--bg-secondary: #fffbfa`; `--bg-surface-strong: #fbe4e3`; `--primary: #c98a9c` (decorative only); `--primary-strong: #9c5568`; `--secondary: #b9a6d9`; `--text-primary: #5a3a3f`; `--text-secondary: #8a6266`; `--text-on-primary: #fffbfa` (pairs ONLY with `--primary-strong`); `--text-success: #3d6b4f`; `--text-error: #a83246`; `--border-default: #e7b8bd`; `--border-success: #7fa389`; `--border-error: #d98c96`; `--ribbon-border: 2px dashed var(--border-default)`; `--satin-fill: linear-gradient(160deg, #fffbfa 0%, #fce8e7 100%)`
- dark: "Midnight Studio" (`.dark` & `@media (prefers-color-scheme: dark) { :root:not(.light) }`): `--bg-primary: #241b1f`; `--bg-secondary: #2f2328`; `--bg-surface-strong: #3a2b31`; `--primary: #d9a4b7`; `--primary-strong: #e0b3c2`; `--secondary: #c5b3e6`; `--text-primary: #f7ecec`; `--text-secondary: #c9a3ab`; `--text-on-primary: #3a2228`; `--text-success: #8fbf9f`; `--text-error: #e59aa5`; `--border-default: #4d3840`; `--border-success: #5f8268`; `--border-error: #a15b66`; `--ribbon-border: 2px dashed var(--border-default)`; `--satin-fill: linear-gradient(160deg, #2f2328 0%, #38262c 100%)`; `--shadow-sm: 0 2px 8px rgba(0,0,0,.32)`, `--shadow-md: 0 8px 20px rgba(0,0,0,.38)`, `--shadow-lg: 0 16px 36px rgba(0,0,0,.45)`
- shape: `--radius-sm: 10px`, `--radius-md: 18px`, `--radius-lg: 28px`, `--radius-pill: 999px`; light shadows `--shadow-sm: 0 2px 8px rgba(90,58,63,.10)`, `--shadow-md: 0 8px 20px rgba(90,58,63,.12)`, `--shadow-lg: 0 16px 36px rgba(90,58,63,.14)`; `--spacing-gap: 1rem`, `--space-1`..`--space-24`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 1000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.2, 0.64, 1)` (refactor raw `.2s` to tokens)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Nunito` (400/600/700, `--font-base`/`--font-sans`: `'Nunito', 'Quicksand', system-ui, sans-serif`) + `Cormorant Garamond` (400-700 roman + italic, `--font-display`: `'Cormorant Garamond', 'Playfair Display', serif`)
- scale: `--text-xs`..`--text-5xl`; section titles pair display serif with exactly one *italic script-accent word*
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `menu`, `checkroom`, `auto_awesome`, `spa`, `star`, `check`, `expand_more`); CSS-only decor (tulle glow, ribbon bows, sparkles) with `aria-hidden="true"` and `pointer-events: none`

## COMPONENT OVERRIDES
- btn: Pill radius, `--satin-fill`, `--ribbon-border`; hover `translateY(-2px)` + `--shadow-md`; focus `2px solid var(--secondary)` `outline-offset: 2px`; active `scale(0.97)` + `translateY(0)`; `.btn--primary` uses `--primary-strong` + `--text-on-primary` (AA override: `#c98a9c` fill fails ~2.8:1); `.btn--ghost` (satin fill + ribbon border); `.btn--danger` distinct in both modes
- card: `--satin-fill`, `--ribbon-border`, `--radius-lg`, `--shadow-md`, `--space-6` padding; hover `translateY(-2px)`; focus-within `--primary` border; `.skeleton` shimmer (~600ms simulated fetch on testimonials, static tint under reduced motion); `.card--empty`
- other: Hand-written BEM component classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`) as base (Tailwind only via `@layer`/`@apply` mapped to tokens); pill `.input` with `--ribbon-border`, focus `var(--primary)` + blush ring; `.nav--scrolled` gains `--shadow-sm` on scroll

## SECTIONS
- header: Sticky `.nav` with `--satin-fill`, `--ribbon-border` bottom, rounded corners; links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA "Join the Studio"; hamburger `<768px`
- hero: `.badge` ("The Soft Rebellion of 2025"), display-serif H1 with 1 italic accent ("Everyday life, danced *en pointe*."), tulle-soft subcopy, primary CTA + ghost CTA ("See How It Works"), trust caption; CSS-only blush radial "stage-light" glows, floating satin ribbon bands, sparkle dot pattern (`aria-hidden`)
- features: 3 `.card`s (3 -> 1 col), Material icons `checkroom`, `auto_awesome`, `spa` (fabric story, styling ease, graceful comfort)
- how_it_works: 3 numbered pill medallions (display serif `01`/`02`/`03`) joined by dashed ribbon connector pseudo-element (vertical on mobile)
- testimonials: 3 `blockquote`/`cite` cards with italic display-serif quotes, `star` ratings, CSS gradient-circle initials avatars (no images), behind ~600ms `.skeleton` simulation
- pricing: 3 tiers: "Rehearsal" (Free), "Principal" (featured: `--satin-fill`, stronger shadow, `scale(1.02)` >=768px, "Most Loved" badge, primary CTA), "Prima" (premium, ghost CTA); `check` icon feature lists; display-serif prices
- faq: 5-6 items in native `<details>`/`<summary>` with `--ribbon-border` dividers and rotating `expand_more`
- cta: Full-width satin panel with `--ribbon-border`, display-serif headline ("Take your bow, join the list"), email form with loading + `aria-live` success ("You're on the list, curtain call soon.") / error
- footer: 4 -> 1 col: brand + tagline, 3 link columns (Explore, Company, Support), text-based social links (Instagram, Pinterest, TikTok), copyright, repeated theme toggle

## DO / DONT
- do: Centered `max-width: 1100px` container; `--space-24` section rhythm; section headers `.badge` -> display-serif title with 1 italic word -> `--text-secondary` subcopy; `scroll-margin-top` on sections
- dont: Pure `#ffffff` (use `#fffbfa` or `#fefefe` max), `#c98a9c` as filled button bg, >1 italic accent word per headline, raw inline SVGs, local/external raster images, kitschy tone
