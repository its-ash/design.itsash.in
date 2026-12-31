# THEME: Elegant Photographic Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Elegant, Minimalist, Visual (2026+ Visual Art era); Swiss/minimalist discipline (strict grid, hairline rules, restrained ornamentation, strong typographic hierarchy, generous whitespace, image zoom micro-interactions); keywords: photography, portfolio, elegant, minimalist, visual, clean, artistic, sophisticated, focused, serene
- brand: fine-art photography studio/portfolio; serene, sophisticated English studio copy (no lorem ipsum); placeholder imagery `https://picsum.photos/seed/<seed>/<width>/<height>` with descriptive `alt` and fixed aspect ratios; secondary `mailto:hello@studio.com`

## TOKENS
- light: DEFAULT in `:root`; `--primary`: `#000000` (buttons, wordmark), `--secondary`: `#000080` (navy links, quiet accents); `--bg-primary`: `#fefefe` (overrides source `#FFFFFF`), `--bg-secondary`: `#F5F5DC` (beige alternating section bands); `--text-primary`: `#333333`, `--text-secondary`: `#6b6b6b`; `--text-success`: `#006400`, `--text-error`: `#A52A2A` (brick brown errors/danger); `--border-default`: `#E0E0E0`, `--border-error`: `#A52A2A`, `--border-success`: `#006400`
- dark: `.dark` class & `@media (prefers-color-scheme: dark)` (mandatory despite source exclusion); `--bg-primary`: `#0f0f0f`, `--bg-secondary`: `#1c1b17`; `--text-primary`: `#f2f2f2`, `--text-secondary`: `#a8a8a8`; `--border-default`: `#333333`; `--primary`: `#f2f2f2`, `--secondary`: `#a9b6e8`; `--text-success`: `#7fc98a`, `--text-error`: `#e59a9a`
- shape: `--radius-sm`: `2px`, `--radius-md`: `4px`, `--radius-lg`: `8px`; `--shadow-sm`: `0 1px 2px rgba(0,0,0,0.06)`, `--shadow-md`: `0 8px 24px rgba(0,0,0,0.10)`; `--spacing-gap`: `1.5rem`; nav `border-bottom: 1px solid var(--border-default)`
- motion: `--transition-fast`: `0.2s ease-in-out`, `--transition-normal`: `all 0.4s ease-in-out`, `--ease-standard`: `ease-in-out`; `--z-dropdown`: `100`, `--z-modal`: `200`, `--z-toast`: `300`; smooth scroll with `scroll-margin-top`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Lora (400/500/600 + italic -> `--font-heading`, `'Lora', serif`) + Inter (400/500 -> `--font-base`)
- scale: fluid `clamp()` serif headlines; small uppercase tracked sans overlines/nav links; Lora italic quotes & overlay captions
- icons: Google Material Symbols Outlined (light weight: `dark_mode`, `light_mode`, `photo_library`, `broken_image`, `close`, `zoom_in`, `check`, `expand_more`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`background: var(--primary); color: var(--bg-primary)` auto-inverts in dark), `.btn--secondary` (`1px solid var(--border-default)`), `.btn--danger` (`--text-error`/`#A52A2A` distinct in both themes)
- card: `.card` (`--bg-primary`, 1px `var(--border-default)`, `--radius-md`); hover `translateY(-2px)` + `--shadow-md`; `.is-skeleton` shimmer on gallery/feature images & lightbox stage; `.card--empty` (`photo_library` icon) for failed loads
- other: Tailwind Play CDN (`cdn.tailwindcss.com`) permitted in markup for layout utilities ONLY (flex, items-center, gap, padding, responsive prefixes); all design tokens/colors/states in `style.css`; required class names `.gallery-grid`, `.image-overlay`, `.nav-discreet`; `.lightbox` modal (`rgba(0,0,0,0.8)` backdrop, prev/next + arrow-key nav, `broken_image` error fallback, body scroll lock)

## SECTIONS
- header: `.nav-discreet` sticky (~64-72px, `border-bottom: 1px solid var(--border-default)`); serif wordmark; uppercase tracked sans links (Features, Process, Testimonials, Pricing, FAQ) with hover underline; theme toggle; compact "Book a Session" `.btn--primary`; mobile hamburger panel (`--z-dropdown`)
- hero: 2-col flex (`align-items: center`); left: uppercase overline, `clamp()` Lora `<h1>`, copy, CTAs ("View the Gallery" + outlined "Book a Session"); right: `.gallery-grid` 2x2 flex-wrap of 4 `<figure>` buttons opening `.lightbox`; hover/focus fades in `.image-overlay` (Lora italic caption + sans meta + `zoom_in`) & zooms image `scale(1.05)` inside `overflow: hidden`
- features: 3 `.card`s in equal-height `stretch` flex row (Fine-Art Portraits, Editorial & Events, Print & Gallery Collections); zoom image, Material icon, Lora title, Inter copy, "Learn more" arrow link
- how_it_works: 3 steps separated by hairline rules; oversized `--text-secondary` Lora numerals ("01", "02", "03"), title, copy (Book a Session -> The Photoshoot -> Receive Your Gallery)
- testimonials: full-width `--bg-secondary` band; 3 `.card`s with large Lora italic quote, small sans attribution (name + role), optional circular portrait
- pricing: 3 `.card` tiers: "Essential", "Signature" (featured: distinct border or `--shadow-md`, elevation, uppercase "Most Popular" pill, `.btn--primary`), "Collector"; serif name, large serif USD price + period, `check` list; CTA loading -> `aria-live` success
- faq: 5-6 items (`<h3><button aria-expanded aria-controls>` + `role="region"`), one panel open at a time, `expand_more` rotates 180deg (sessions, delivery timelines, print licensing, rescheduling, travel)
- cta: full-width `--bg-secondary` band (or dark-overlaid full-bleed photo with AA contrast); Lora headline, copy, email `.input-group` + `.btn--primary`, secondary `mailto:hello@studio.com` link
- footer: `border-top: 1px solid var(--border-default)`; brand col (wordmark, 1-line tagline, Material Symbol social icons) + 2 secondary cols ("Explore": Features, Process, Pricing, FAQ; "Studio": About, Journal, Contact, Privacy, Terms); bottom bar `© 2026` + back-to-top link

## DO / DONT
- do: use Tailwind CDN solely for layout utilities & CSS variables in `style.css` for all visual tokens; preserve `.gallery-grid`, `.image-overlay`, `.nav-discreet`; use `picsum.photos/seed/...` with fixed aspect ratios
- dont: encode colors via Tailwind arbitrary values or hard-coded hex in CSS rules; use `#ffffff`; omit dark mode despite source exclusion; use inline `<style>`/`<script>` or inline SVGs
