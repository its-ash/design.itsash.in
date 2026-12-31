# THEME: Premium Swiss (Estilo Suico Premium)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Quiet Luxury; symmetrical, minimalist, high-end, precise; exact `0.05em` tracking on headings and uppercase micro-labels; detail-focused product imagery; minimal color; 2px gold top-border hover highlights; `0.4s` controlled transitions
- brand: invented quiet-luxury premium product brand; original English quiet-luxury copy; no lorem ipsum

## TOKENS
- light: default in `:root`; `--primary` `#2F4F4F` (Charcoal Slate); `--secondary` `#B8860B` (Soft Gold, accent-only: borders, large numerals, hover highlights, never small body text); `--bg-primary` `#FEFEFE` (overrides source `#FFFFFF`); `--bg-secondary` `#F5F5DC` (Beige alternating sections); `--text-primary` `#2F4F4F`; `--text-secondary` `#5F6E6E`; `--text-success`/`--border-success` `#006400`; `--text-error`/`--border-error` `#A52A2A`; `--border-default` `rgba(47,79,79,0.18)`; `--border-accent` `#B8860B`; `--bg-contrast` `#2F4F4F` + `--text-on-contrast` `#FEFEFE` (inverted CTA band); `--accent-navy` `#000080` (links, sparingly)
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (mandatory override of source light-only spec); `--bg-primary` `#101414`; `--bg-secondary` `#1C2121`; `--primary` `#F2F0E6`; `--text-on-primary` `#101414`; `--secondary` `#D4AF5E` (brightened gold); `--text-primary` `#F2F0E6`; `--text-secondary` `#AEBBBB`; `--text-success` `#6FBF6F`; `--text-error` `#E08585`; `--border-default` `rgba(242,240,230,0.16)`; `--bg-contrast` `#F2F0E6` + `--text-on-contrast` `#101414`
- shape: `--radius-sm` `0`; `--radius-md` `2px`; `--radius-lg` `4px`; `--shadow-sm` `0 1px 3px rgba(0,0,0,0.06)`; `--shadow-md` `0 10px 30px rgba(0,0,0,0.10)`; `--spacing-gap` `2rem`; `--z-dropdown` `1000`, `--z-modal` `2000`, `--z-toast` `3000`; `.section-divider-minimal` (`2px solid var(--border-accent)` top border)
- motion: `--transition-fast` `0.2s ease-in-out`; `--transition-normal` `0.4s ease-in-out`; `--ease-standard` `ease-in-out`; transition explicit properties only (no `transition: all`); IntersectionObserver toggles `.is-visible` for CSS fade/rise reveals

## TYPOGRAPHY & ICONS
- fonts: Archivo (500, 600, 700) bound to `--font-heading` + Inter (400, 500) bound to `--font-base` (substituting source Univers/Akzidenz-Grotesk); `letter-spacing: 0.05em` on headings and uppercase micro-labels
- scale: fluid `clamp()` typography and spacing; oversized precise `01` / `02` / `03` numerals
- icons: Google Material Symbols Outlined (`check`, `close`, theme toggle, feature icons, social icons)

## COMPONENT OVERRIDES
- btn: uppercase label with `0.05em` tracking; `.btn-primary` (`--primary` bg, `--text-on-primary` text), `.btn-outline` (1px solid `--primary`, fills on hover), `.btn-gold` (`--secondary` bg, black text, reserved for Final CTA), `.btn-danger` (brown-based, distinct in both themes); focus 2px `var(--secondary)` outline + 2px offset; `.is-loading` CSS border spinner replaces label
- card: `--bg-primary` or `--bg-secondary`, 1px `--border-default`, `--shadow-sm`, near-zero radius; hover `translateY(-2px)` + `--shadow-md` + 2px gold top border revealed via `::before` `scaleX` transition; focus-within border `--border-accent`; featured tier uses 2px solid `var(--border-accent)` top border, `"Most Exclusive"` badge, resting `--shadow-md`; `.card-skeleton` fixed `min-height`; `.card-empty`
- other: Tailwind Play CDN for layout utilities + `style.css` (`@layer` / `@apply`) mapped to tokens; flat kebab-case semantic classes matching `.product-detail-grid`, `.image-focus`, `.section-divider-minimal`, `.pricing-card`, `.input-group`, `.faq-item`, `.theme-toggle`, `.nav-link`, `.footer-link` (no BEM); `.image-focus` wraps `picsum.photos` images (`overflow: hidden`, `object-fit: cover`, hover `scale(1.03)` over `var(--transition-normal)`); `stretch` flex exception for equal-height cards; optional plan-detail modal (`rgba(0,0,0,0.5)` backdrop, `--z-modal`, `var(--transition-normal)` opacity + `translateY`)

## SECTIONS
- header: sticky, typographic logo, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, hairline bottom border, mobile menu
- hero: symmetrical 2->1 column layout; uppercase eyebrow preceded by 2px gold rule, precise H1, subcopy, `.btn-primary` + `.btn-outline`; `.image-focus` `picsum.photos` product image; `.section-divider-minimal` below
- features: 3 equal cards with Material Symbol outlined icon, title, copy; hover reveals gold top-border `::before` sweep
- how_it_works: 3 steps with oversized `01`/`02`/`03` numerals, thin connecting hairline on desktop, vertical stack on mobile
- testimonials: beige (`--bg-secondary`) section; typographic quotes with name and role using same card hover language
- pricing: 3 tiers; middle tier featured (2px gold top border, `"Most Exclusive"` badge, resting `--shadow-md`); `check` icon feature lists; precise price typography; per-tier CTAs
- faq: 5-6 items (`<button aria-expanded>` + panel, 180deg rotating chevron, CSS height transition)
- cta: inverted section (`--bg-contrast` bg, `--text-on-contrast` text); headline + `.input-group` email capture + `.btn-gold` submit with loading -> success/error `aria-live`
- footer: secondary columns (Product, Company, Support, Legal), Material Symbol social icons, copyright line, hairline top border, gold underline sweep on link hover

## DO / DONT
- do: implement dark mode despite source light-only spec; use `#FEFEFE` instead of `#FFFFFF`; separate major sections with `.section-divider-minimal`; keep gold accent-only in light mode
- dont: use `transition: all`; mix BEM into the flat kebab-case class naming; reference Univers/Akzidenz-Grotesk; use inline SVGs or local icons
