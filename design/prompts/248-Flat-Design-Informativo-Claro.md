# THEME: Flat Design Informativo Claro
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clear Informative Flat Design; 2026+ "Uncomplicated Information" era; strict flat corporate & SaaS news/articles platform; legible, structured, modern; zero gradients, decorative shadows, decorative borders, or skeuomorphism
- brand: fictional English news platform (suggested: "ClearPost"); all UI copy in English; zero lorem ipsum

## TOKENS
- light: `--primary: #001F3F` (navy; brand, primary CTAs, header, featured tier; hover `#003366`); `--secondary: #FF8C00` (vibrant orange accent); `--accent-yellow: #FFD700` (decorative/badge fill only with `#333333` text, never text on light); `--accent-green: #2ECC40` (decorative/category accent); `--bg-primary: #fefefe` (page bg; `#FFFFFF` only for card/surface fills); `--bg-secondary: #F5F5F5` (alternating sections, hover); `--text-primary: #333333`; `--text-secondary: #555555`; `--text-success: #1F8A2D`; `--text-error: #CC0000`; `--border-default: #E0E0E0`; `--border-error: #CC0000`; `--border-success: #1F8A2D`
- dark: light flat theme is default/primary; navy-based dark override via `.dark` & `prefers-color-scheme: dark`: `--bg-primary: #001226`; `--bg-secondary: #00284F`; `--text-primary: #F5F5F5`; `--text-secondary: #C9D4E0`; lighten or invert interactive fills to white-fill/navy-text; keep featured pricing tier and `.btn-danger` (`#CC0000` base) distinct
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sparingly); `--shadow-sm: none`; `--shadow-md: none`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `border: none` on decorative surfaces (functional borders via `--border-default` on inputs/dividers)
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: 0.2s ease-in-out`; `--ease-standard: ease-in-out`; max duration `0.3s`; transition explicit properties (`background-color`, `color`, `transform`) only, never `transition: all`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Roboto` (400, 500, 700); `--font-base: 'Roboto', sans-serif`
- scale: body min `16px`, `line-height: 1.6`; headings `line-height: 1.2-1.3`
- icons: Google Material Symbols (Outlined) only; categories: `globe` (World), `business_center` (Business), `science` (Tech & Science), `sports_soccer` (Sports), `palette` (Culture), `insights` (Data); UI: `newspaper` (logo), `menu` (mobile nav), `arrow_forward` (CTAs), `check` (pricing), `chevron_down` (FAQ), `check_circle`, `error`

## COMPONENT OVERRIDES
- btn: flat solid fill, `box-shadow: none`; hover flat color shift (`#001F3F` to `#003366`); active `scale(0.97)`; focus `2px` `outline` with `2px` offset (never `box-shadow`); `.btn-danger` uses Alert Red (`#CC0000`) base
- card: `.news-card-flat` and `.card` use `--radius-md`, `box-shadow: none`; hover flat color shift (`--bg-secondary`) and/or category accent-bar reveal (optional `translateY(-2px)`); focus-within accent outline; article covers use flat palette color blocks + large Material category icon (no external images/photos)
- other: Tailwind CSS (`@layer`/`@apply`) mapped to CSS vars; required classes `.article-grid-flat`, `.category-icon-simple`, `.news-card-flat` (plus `.btn`, `.card`, `.input-group`); CSS Grid permitted ONLY on `.article-grid-flat` (Flexbox everywhere else); no modal/overlay/popup components

## SECTIONS
- header: sticky; skip link; `newspaper` icon + wordmark; smooth-scroll anchors (Features, How It Works, Pricing, FAQ); theme toggle; "Subscribe" `.btn-primary`; mobile collapses behind `menu` icon
- hero: news value-prop headline + subheadline; "Start Reading Free" primary CTA + "Browse Topics" ghost CTA; trust line ("Trusted by 50,000+ daily readers"); 3-card `.article-grid-flat` preview with flat color-block covers + large category icons, category label, headline, meta (author, read time), color-feedback hover
- features: `--bg-secondary` band; 3 `.news-card-flat` cards with `.category-icon-simple`, title, description ("Curated Daily Briefings", "Smart Topic Filters", "Ad-Free Reading")
- how_it_works: 3 steps (`01`, `02`, `03`) with icon, title, description (pick topics -> clean daily briefing -> read ad-free anywhere); flat accent bar/connector between steps; stacks on mobile
- testimonials: 3 flat quote cards with CSS-only colored initials circle avatars (no external images), quote, name, role, publication; flat color-feedback hover
- pricing: 3 tiers: Reader (Free), Pro (featured), Newsroom; 3 columns to 1 on mobile; featured Pro uses `--primary` navy fill, white text, "Most Popular" badge (`#FFD700` bg, `#333333` text), distinct in dark mode; `check` icon feature lists + billing note
- faq: 5-6 real Q&As accordion (`<details>/<summary>` or ARIA button+region); `chevron_down` rotates `180deg`; `0.2s` height transition; no modal
- cta: full-width `--primary` navy band, light text, headline, inline email `.input-group` (visible `<label>`, feedback container with `check_circle` valid / `error` `#CC0000` invalid, `aria-live="polite"`, no reload)
- footer: 4 link columns (Product, Company, Resources, Legal), Material Symbols social icons, dynamic JS year copyright, back-to-top link; underline/color hover feedback

## DO / DONT
- do: communicate depth strictly via solid color shifts and accent-bar/underline reveals; build article covers and testimonial avatars purely with CSS color blocks, Material Symbols, and initials; pair color feedback with icons/text
- dont: use gradients, `box-shadow` (including on focus), decorative borders, skeuomorphism, external images/photos, raw inline SVGs, emoji-as-icons, `transition: all`, transitions > `0.3s`, modals/popups, `#FFD700` as text on light backgrounds, CSS Grid outside `.article-grid-flat`, or lorem ipsum
