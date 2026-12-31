# THEME: Feature-Rich Showcase
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern Corporate & B2B SaaS; clean, benefit-driven showcase with semantic color-coded storytelling
- brand: Invented plausible B2B SaaS product name; polished English benefit-focused marketing copy; zero lorem ipsum; zero external images

## TOKENS
- light: soft cool blue-gray `--bg-primary` (never `#ffffff`; use `#fefefe` where near-white is needed); `--bg-secondary`; `--primary` (corporate blue/indigo); `--secondary` (bright supporting); `--accent` (high-contrast CTA distinct from `--primary`, reserved for primary CTAs and featured pricing tier); `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; semantic text + `-soft` bg pairs: `--benefit`/`--benefit-soft` (green: benefits, solutions, savings), `--problem`/`--problem-soft` (red/orange: pain points), `--feature`/`--feature-soft` (blue/purple: feature cards/icons), `--social-proof`/`--social-proof-soft` (neutral grays: testimonials, logo strip, avatars)
- dark: full light & dark definitions via `@media (prefers-color-scheme: dark)` and `.dark` (`.dark` takes precedence); all semantic families (`--benefit`, `--problem`, `--feature`, `--social-proof`) re-tuned with paired dark bg / light text contrast; distinct `.btn--danger` in both themes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; card grids use `display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 2rem`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-4px)` (`--shadow-sm` to `--shadow-md`); scroll-reveal icon/section animations via IntersectionObserver `.is-visible` with staggered delays

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` + `preconnect`; `--font-heading` (`Plus Jakarta Sans` or `Poppins`); `--font-base` (`Inter`)
- scale: semantic `h1`-`h3` hierarchy; `aria-live="polite"` on dynamic price updates, form errors, and toasts
- icons: Google Material Symbols (Rounded or Outlined) as ligature spans; glyphs: `dark_mode`/`light_mode` (theme toggle), `menu`/`close` (mobile nav), `close`/`error` (problems), `check_circle` (solutions, pricing checklists), `star` (filled/unfilled ratings)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--accent`), `.btn--secondary`, `.btn--danger` (visually distinct in light/dark)
- card: `.card--feature` (`--feature`/`--feature-soft` styled icon container), `.card--benefit` (green), `.card--problem` (red/orange), `.card--testimonial` (neutral), `.card--pricing`, `.card--featured` (elevated middle tier with "Most Popular" badge); hover `translateY(-4px)` + shadow shift
- other: hero tabbed demo (`tablist`/`tab`/`tabpanel`, `aria-selected`, cross-fading panels); billing switch (`role="switch"` or `aria-pressed`, CSS-animated knob, `--benefit` "Save 20%" badge); FAQ accordion (`grid-template-rows: 0fr` to `1fr`, rotating chevron); demo/get-started modal; newsletter/email capture form

## SECTIONS
- header: sticky (`--shadow-sm`, `--z-dropdown` on scroll); text logo, smooth-scroll anchor links, primary CTA, Material Symbol theme toggle (`dark_mode`/`light_mode` with dynamic `aria-pressed`/`aria-label`), mobile slide-down menu (`menu`/`close`)
- hero: `h1`, benefit subheadline, dual CTAs (`--accent` primary + secondary), interactive tabbed feature preview beside CSS-composed dashboard mock (cards, badges, animated div bar chart, pulsing notification dot), neutral `--social-proof` "trusted by" styled text wordmark strip below
- features: 3-card `auto-fit` grid (`minmax(280px, 1fr)`, `gap: 2rem`); `--feature` icon container (scroll-animated `.is-visible`), title, benefit copy, embedded problem-to-solution pair (`--problem` + `close`/`error` line followed by `--benefit` + `check_circle` line)
- how_it_works: 3 numbered steps in `auto-fit` grid; desktop-only CSS pseudo-element connector line, number badges, Material Symbols, staggered scroll-reveal
- testimonials: 3-card `auto-fit` grid using `--social-proof` neutrals; quote, filled/unfilled `star` rating, CSS initials avatar circle, name, role/company
- pricing: Monthly/Annual billing switch ("Save 20%" `--benefit` badge) + 3-tier `auto-fit` grid; middle `.card--featured` ("Most Popular" badge, elevated, `--accent` CTA vs `.btn--secondary` elsewhere); parallel `check_circle` checklists formatted for table-like comparison
- faq: 5-6 realistic Q&As in CSS `grid-template-rows` accordion (`button[aria-expanded]`, `aria-controls`, `region`)
- cta: full-width high-contrast `--primary` band with paired light text, headline, subcopy, email capture form with inline validation + success feedback, short reassurance line
- footer: brand blurb, 4-column `auto-fit` link grid (Product, Company, Resources, Legal; `href="#"` allowed only for unspecified social/legal URLs), Material Symbol social icons, dynamic JS copyright year, subtle top border

## DO / DONT
- do: alternate `--bg-primary` / `--bg-secondary` across sections with paired text tokens; pair semantic colors with icons and text labels (`close`/`error` vs `check_circle`); gate scroll-reveal hiding behind a JS-added `<html>` class; disable all animations/lifts/reveals/spinners under `prefers-reduced-motion`
- dont: use `#ffffff` (use `#fefefe` for near-white), inline SVGs, local icon files, emoji icons, external images, or lorem ipsum; apply `auto-fit` CSS Grid outside Features, How It Works, Testimonials, Pricing, and footer link columns
