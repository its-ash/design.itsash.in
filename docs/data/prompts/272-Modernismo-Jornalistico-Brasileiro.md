# THEME: Modernismo Jornalístico Brasileiro (Brazilian Journalistic Modernism)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: structured, dynamic, informative, cultural, artistic, engaging; era: 2026+ Culture in Motion; category: Cultural & Heritage; modernist print design translated to web with azulejo (tile) panel grids, sharp corners, generous editorial whitespace, earthy red and sky blue accents
- brand: "Culture in Motion", fictional Brazilian cultural news portal (cultural events, arts coverage, heritage); English editorial copy only; seeded `https://picsum.photos/seed/<seed>/<w>/<h>` photos with descriptive English `alt` and `loading="lazy"`

## TOKENS
- light: `--primary: #A52A2A` (Earth Red; CTAs, tile shadows, accents, `#FFFFFF` text); `--secondary: #87CEEB` (Sky Blue; secondary surfaces, focus rings, `#000000` text); `--accent-gold: #FFD700` (badges/highlights surface only, `#000000` text); `--accent-green: #228B22` (success); `--accent-orange: #CC5500` (error/danger); `--bg-primary: #FEFEFE` (never `#FFFFFF`); `--bg-secondary: #F5F1E8` (warm paper tint, alternating sections, tile insets); `--text-primary: #000000`; `--text-secondary: #333333`; `--text-on-primary: #FFFFFF`; `--text-success: #228B22`; `--text-error: #CC5500`; `--border-default: #E0E0E0`; `--border-error: #CC5500`; `--border-success: #228B22`
- dark: `--primary: #C0392B` (brightened Earth Red, `#FFFFFF` text); `--secondary: #87CEEB` (`#000000` text); `--accent-gold: #FFD700` (`#000000` text); `--accent-green: #4CAF50`; `--accent-orange: #E87722`; `--bg-primary: #141414`; `--bg-secondary: #1F1F1F`; `--text-primary: #F5F5F0`; `--text-secondary: #B3B3B3`; `--text-on-primary: #FFFFFF`; `--text-success: #4CAF50`; `--text-error: #E87722`; `--border-default: #3A3A3A`; `--border-error: #E87722`; `--border-success: #4CAF50`
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`; `--shadow-tile: 2px 2px 0 0 var(--primary)`, `--shadow-tile-hover: 4px 4px 0 0 var(--primary)`, `--shadow-sm`, `--shadow-md` (soft theme rgba); `--spacing-xs: 0.25rem`, `--spacing-sm: 0.5rem`, `--spacing-md: 1rem`, `--spacing-gap: 1.5rem`, `--spacing-lg: 2rem`, `--spacing-xl: 3rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 0.2s ease-in-out`, `--transition-normal: 0.4s ease-in-out`, `--ease-standard: ease-in-out`; `.content-reveal-transition` hidden state (`opacity: 0; translateY(24px)`) scoped under `html.js`, revealed via IntersectionObserver `.is-revealed` (0.4s ease-in-out, 80-120ms sibling stagger)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto', sans-serif` (400/500/700; body, UI labels, buttons, meta); `--font-serif: 'Playfair Display', serif` (600/700/800 + italic; wordmark, headlines, section/card titles, quotes)
- scale: fluid `clamp()` headings; Roboto 500 slightly letter-spaced button labels; contrasting sans/serif hierarchy
- icons: Google Material Symbols (Outlined); `dark_mode`, `light_mode`, `progress`, `close`, `star`, `check`, `chevron`, social icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Earth Red + `#FFFFFF`), `.btn--secondary` (Sky Blue + `#000000`), `.btn--outline` (transparent + 1px `--primary` border & text), `.btn--danger` (Burnt Orange); hover grows tile shadow (`--shadow-tile` to `--shadow-tile-hover`) + `translate(-1px, -1px)`; `:focus-visible` `--secondary` outline (2-3px offset); active `scale(0.97)`
- card: `.tile-block` & `.cultural-event-card`; `1px solid var(--border-default)`, `--bg-primary` (or `--bg-secondary` inset), `box-shadow: var(--shadow-tile)`, `--radius-sm`; interactive hover/focus-within switches border to Earth Red, shadow to `--shadow-tile-hover`, `translateY(-2px)`, `--transition-normal`; `.tile-block--skeleton` shimmer & empty state defined
- other: pure hand-authored CSS (optional `@layer` reset, tokens, base, components, utilities); CSS Grid allowed for macro azulejo tile layouts/card rows/footer; breakpoints ~480/768/1024px; `.input-group` (Sky Blue focus ring, Forest Green valid + check, Burnt Orange invalid + error icon); `.modal` styled as `.tile-block` w/ `--transition-normal` fade+scale

## SECTIONS
- header: sticky; serif wordmark ("Culture in Motion"), anchors (Features, How It Works, Testimonials, Pricing, FAQ), `.btn--primary` "Subscribe", theme toggle, mobile hamburger (`<768px`, `--z-dropdown`)
- hero: 2-col flex (stacks mobile); left: eyebrow "Brazilian Culture · 2026+", serif H1, sans subhead, `.btn--primary` "Explore the Portal" + `.btn--outline` "See How It Works"; right: featured `.cultural-event-card` (seeded picsum, gold date badge w/ `#000000` text, serif title, excerpt, "Read more"); below: CSS marquee news ticker (6-8 English headlines, duplicate `aria-hidden="true"`, pauses hover/focus, off on reduced motion)
- features: 3-col grid of `.tile-block` cards; Material icon in Sky Blue tile chip, serif title, sans body, arrow CTA link ("Cultural Agenda", "Modernist Archive", "Artist Voices")
- how_it_works: 3-col grid (vertical mobile); numbered tile badges `01`/`02`/`03` (Earth Red bg + white numeral), serif titles, sans descriptions, desktop connecting borders
- testimonials: 3 `.tile-block` quote cards; serif italic quote, gold accent (top border or quote mark), 56px rounded seeded picsum avatar, name + role/city (e.g. "Marina Duarte, Reader, São Paulo"), optional `star` rating w/ text alt
- pricing: Monthly/Annual segmented toggle (`aria-pressed` + `aria-live="polite"`); 3 `.tile-block` tiers: "Reader" (Free), "Contributor" (monthly, featured middle tier w/ gold "Most Popular" badge + `#000000` text, elevated shadow, `.btn--primary`), "Institution" (custom); Material `check` lists, `.btn--outline` on others
- faq: 6 English Q&As accordion (`grid-template-rows: 0fr` to `1fr` at `--transition-normal`, rotating `chevron`); below: "Still have questions?" + `.btn--outline` "Contact the Editorial Team" opening `.modal` (name, email, message -> loading -> success)
- cta: full-width band, `--primary` bg + `#FFFFFF` text; serif headline, sans subline, email `.input-group` + `.btn--secondary` "Subscribe" w/ Burnt Orange/Forest Green `aria-live` feedback
- footer: 4-col grid: Brand (wordmark, tagline, Material social icons w/ `aria-label`), Sections (anchors), About (Editorial Team, Our Mission, Contact, Careers), Legal (Privacy Policy, Terms of Use, Cookie Policy); bottom bar: "© 2026 Culture in Motion. All rights reserved." + back-to-top link

## DO / DONT
- do: enforce contrast pairs (`#FEFEFE`/`#000000`, `#141414`/`#F5F5F0`, `#A52A2A`/`#FFFFFF`, `#87CEEB`/`#000000`, `#FFD700`/`#000000`); keep canonical `.tile-block`, `.cultural-event-card`, `.content-reveal-transition` BEM classes
- dont: never use `#FFFFFF` for page/section backgrounds (use `#FEFEFE`; `#FFFFFF` only on saturated/dark surfaces); never leave `.content-reveal-transition` hidden if JS fails or reduced motion is active
