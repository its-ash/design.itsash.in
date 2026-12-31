# THEME: Bento Curated News
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss; 2026+ intelligent news consumption; personalized news, content curation, bento grid, organized, informative, clean, intuitive, modern, relevant, engaging; strict grid, generous whitespace, typography-led hierarchy, functional color
- brand: "Bento Curated News" (English translation of Portuguese *"Bento Noticias Curadas"*); English-only copy, class names, filenames; seeded `https://picsum.photos/seed/<unique-seed>/...` thumbnails

## TOKENS
- light: default presentation; `--primary: #001F3F` (navy); `--secondary: #FFDAB9` (soft orange); `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #F5F5F5`; `--text-primary: #001F3F`; `--text-secondary: #333333`; `--text-success: #1E7C2E` (AA text contrast; reserve `#2ECC40` for icons/borders/accents); `--text-error: #C62828`; `--border-default: rgba(0,31,63,0.12)`; `--border-error: #C62828`; `--border-success: #2ECC40`; `--accent-emerald: #2ECC40`; `--accent-lavender: #E6E6FA`; `--accent-yellow: #FFD700`; `--accent-orange: #FFDAB9`; light surfaces pair with dark text (`#001F3F`/`#333333`), navy pairs with light text (`#fefefe`/`#FFDAB9`/`#F5F5F5`)
- dark: mandatory; `@media (prefers-color-scheme: dark)` & `.dark`/`[data-theme="dark"]` (class wins); `--bg-primary: #001224`; `--bg-secondary: #00284D` (card surface `#002B4D`); `--text-primary: #F5F5F5`; `--text-secondary: rgba(245,245,245,0.72)`; `--border-default: rgba(245,245,245,0.16)`; deepened shadows; `#FFDAB9`/`#FFD700`/`#2ECC40`/`#E6E6FA` AA-verified on navy
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: 0 2px 5px rgba(0,0,0,0.03)`; `--shadow-md: 0 10px 28px rgba(0,0,0,0.12)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1050`; `--z-toast: 1100`; breakpoints ~640/1024px (zero overflow >=320px)
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: all 0.3s ease-in-out`; `--ease-standard: ease-in-out`; optional subtle scroll fade-in only; reduced-motion skips skeleton phase and disables transforms/slide-ins

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto', sans-serif` (Google Fonts 400/500/700/900 with preconnect)
- scale: bold tight-tracked fluid `clamp()` display, body line-height 1.6-1.7, uppercase letter-spaced eyebrows, single `h1`
- icons: Google Material Symbols Outlined; `grid_view`, category (`science`, `sports_soccer`, `business_center`, `memory`), features (`auto_awesome`, `grid_view`, `chrome_reader_mode`), steps (`tune`, `auto_stories`, `thumb_up`), `star`, `check`, `expand_more`, `progress_activity`, `check_circle`, `error`, footer (`public`, `rss_feed`, `mail`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (navy/light), `.btn-secondary` (outline), `.btn-ghost`, `.btn-danger`; `--radius-md`; `.is-loading` renders rotating `progress_activity` icon spinner
- card: `.card` (`--bg-primary`, 1px `--border-default`, 8px radius, `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`, `:focus-within` border highlight); `.bento-news-card` is a single `<a>` with `.article-thumbnail` + `.summary-hover` overlay (navy gradient scrim, light text, fades/slides in on hover/`:focus-within`; renders statically under headline on `pointer: coarse` or `prefers-reduced-motion`); `.skeleton` shimmer (<=800ms simulated load) & `.empty-state`
- other: clean custom CSS (no framework); lowercase hyphenated classes + `.is-` state prefixes (`.is-open`, `.is-loading`, `.is-invalid`, `.is-valid`); bento tiles use CSS Grid (card internals flex); `.input-group` uses `align-items: stretch`; signup modal ("Create your bento": name + email + submit, `--z-modal`, loading->success inside modal); toast (`role="status"`, `aria-live="polite"`, auto-dismiss ~4s, `--z-toast`)

## SECTIONS
- header: sticky (subtle shadow after scroll); `grid_view` + "Bento Curated News"; anchors (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle ("Switch to dark/light mode"); "Get Started" CTA (opens modal); mobile slide-down panel (`Esc` closes, focus moves/returns)
- hero: 2-col (stacks mobile); left: eyebrow "PERSONALIZED NEWS CURATION", H1, subheadline, "Start Curating - Free" (modal) + "See How It Works" anchor + trust microcopy; right: CSS Grid bento of 4-6 `.bento-news-card` tiles (1 feature span + standard), `.article-thumbnail`, category chip, headline, source + read time, `.summary-hover`
- features: eyebrow + H2 + lede; 3 `.feature-card`s ("Smart Curation" `auto_awesome`, "Your Bento, Your Rules" `grid_view`, "Zero-Noise Reading" `chrome_reader_mode`) in lavender/soft-orange/emerald tinted chips with dark text
- how_it_works: 3 steps (`01`/`02`/`03`) joined by rule on desktop, vertical timeline on mobile ("Pick your interests" `tune`, "We curate your daily bento" `auto_stories`, "Refine as you read" `thumb_up`)
- testimonials: 3 `.testimonial-card`s, 5 `star` icons + accessible "Rated 5 out of 5" label, quote, initial-circle avatar (navy/orange tints), name + role
- pricing: Monthly/Yearly segmented toggle (`aria-pressed`, `data-monthly`/`data-yearly`, "Save 20%" chip); 3 tiers: "Reader" (Free, 1 bento/day, 3 categories), "Curator" ($8/mo or $6/mo yearly, `#FFD700` "Most Popular" chip + navy text, visually elevated navy border/card, unlimited categories/custom layouts/saved searches/offline), "Newsroom" ($16/mo or $13/mo yearly, 5 profiles/shared bentos/priority sources/API); `check` icons
- faq: 5-question ARIA accordion (`button.accordion-trigger` + `role="region"`, `expand_more` 180deg, `grid-template-rows: 0fr -> 1fr`)
- cta: full-bleed navy band (light text, soft-orange accent), H2, supporting line, email `.input-group` + "Get Your First Bento"; timeout simulation -> success + toast "Check your inbox to confirm."
- footer: logo + blurb; 4 columns (Product, Company, Resources, Legal); bottom bar copyright 2026 Bento Curated News + Material Symbols (`public`, `rss_feed`, `mail`)

## DO / DONT
- do: keep light mode as primary design target while shipping full toggleable dark mode; render `.summary-hover` statically on `pointer: coarse` and `prefers-reduced-motion`
- dont: leave any Portuguese strings in copy, classes, or filenames; use `#ffffff` instead of `#fefefe`; use `#2ECC40` as text on light backgrounds
