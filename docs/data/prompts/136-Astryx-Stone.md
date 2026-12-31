# THEME: Astryx Stone
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nature & Organic yet executive and sophisticated (architecture portfolio); mineral design language, stone/slate/warm-gray surfaces, bold geometric typography, 2026 meta-modern (oversized display type, generous whitespace, subtle depth)
- brand: Corporate brand "Astryx"; realistic on-brand English copy; no external images (CSS gradients + initial circles only)

## TOKENS
- light: "Warm Stone" (default): `--bg-primary:#F4F2EF` (Warm White); `--bg-secondary:#FEFEFE` (cards, never `#ffffff`); `--bg-tertiary:#E9E5E0` (alternating bands); `--text-primary:#2C3640` (Warm Dark); `--text-secondary:#647685` (Stone Gray); `--primary:#647685`; `--primary-hover:#556673`; `--secondary:#8494A3` (Slate); `--border-default:#B8C4CE` (Light Stone); `--text-success:#4E7A5A`; `--border-success:#4E7A5A`; `--text-error:#B0493F`; `--border-error:#B0493F`
- dark: "Charcoal Slate": `--bg-primary:#1E272F` (Charcoal); `--bg-secondary:#2C3640` (Warm Dark); `--bg-tertiary:#242E37`; `--text-primary:#F4F2EF`; `--text-secondary:#B8C4CE`; `--primary:#8494A3` (Slate; dark primary buttons pair `#8494A3` bg with `#1E272F` text); `--border-default:#46545F`; adjusted success/error for dark contrast
- shape: `--radius-sm:8px`; `--radius-md:12px` (component default); `--radius-lg:20px`; `--shadow-sm:0 1px 3px rgba(44,54,64,0.10)`; `--shadow-md:0 10px 30px rgba(44,54,64,0.14)` (dark `rgba(0,0,0,0.45)`); `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:175ms`; `--transition-normal:410ms`; `--ease-standard:cubic-bezier(0.24, 1, 0.4, 1)` (`transition: all var(--transition-normal) var(--ease-standard)`; hovers, icon rotations, micro-feedback use fast)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Figtree', sans-serif` (400/500/600); `--display-font:'Montserrat', sans-serif` (600/700/800, bold tight letter-spacing for all headings)
- scale: oversized Montserrat 800 hero H1 with fluid `clamp()`
- icons: Google Material Symbols Rounded (`light_mode`/`dark_mode`, `format_quote`, `star`, `check`, `expand_more`)

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` (stone fill; dark mode `#8494A3` bg + `#1E272F` text), `.btn--secondary` (outlined), `.btn--ghost` (text-only), `.btn-danger` (distinct in both themes)
- card: `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `.card--featured` accent border, elevation, "Most Popular" badge
- other: Tailwind CSS or clean custom CSS with `@layer`/`@apply` mapped to vars + BEM; subtle CSS-only stone-grain texture via low-opacity layered gradients adapting to both themes; optional IntersectionObserver scroll-reveal (visible if JS fails, disabled under reduced motion)

## SECTIONS
- header: sticky "Astryx" Montserrat wordmark, nav links (Features, How It Works, Testimonials, Pricing, FAQ), primary "Get Started" btn, theme toggle; on scroll add subtle backdrop blur + bottom border; mobile hamburger (`aria-expanded`, animated panel, `Esc` closes, focus managed)
- hero: eyebrow, oversized Montserrat 800 `clamp()` H1, subcopy, dual CTAs (primary "Get Started", secondary "See How It Works"), 3-item trust-stat row with Montserrat numerals; subtle CSS mineral texture bg
- features: heading + 3 cards with Material Symbol icon in stone-toned tile, bold title, description
- how_it_works: 3 numbered steps with large Montserrat numerals/badges, icons, titles, descriptions, connected by visual line stacking on mobile
- testimonials: 3 quote cards with `format_quote` icon, quote, contrast-safe 5-star Material `star` rating, CSS initials circle avatar, name + role
- pricing: 3 tiers (e.g. Foundation, Bedrock, Summit) with price, billing note, `check` feature lists, per-tier CTAs; middle `.card--featured` ("Most Popular")
- faq: 5-6 items accordion, one-open-at-a-time, `expand_more` rotating 180deg
- cta: full-width inverted band (`#1E272F` Charcoal bg + `#F4F2EF` Warm White text in light mode; elevated slate band in dark mode), bold Montserrat headline, subcopy, email `.input-group` + loading/success feedback
- footer: wordmark + short tagline, 3-4 link cols (Product, Company, Resources, Legal), Material Symbol social icons, copyright

## DO / DONT
- do: apply subtle CSS-only layered-gradient stone-grain texture in both modes; keep inverted CTA contrast-paired in both modes; pair `#8494A3` dark primary button with `#1E272F` text
- dont: use `#ffffff`, external images, inline SVGs, or emoji icons
