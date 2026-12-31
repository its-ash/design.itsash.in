# THEME: Artistic Swiss Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss (2026+ contemporary modern-art gallery); museum-grade minimalism, curated, structured, elegant, asymmetric hairline grid framing high-res artwork, generous whitespace as primary material
- brand: one coherent invented gallery brand (name, tagline, voice); minimalist curated English copy; no lorem ipsum

## TOKENS
- light: `--primary:#000000`; `--secondary:#333333`; `--bg-primary:#fefefe` (substitutes `#FFFFFF`); `--bg-secondary:#E0E0E0`; `--text-primary:#000000`; `--text-secondary:#333333`; `--text-success:#6B8E23` (olive); `--text-error:#800020` (burgundy); `--border-default:#C0C0C0`; `--border-error:#800020`; `--border-success:#6B8E23`; `--accent-burgundy:#800020`; `--accent-teal:#008080`; `--accent-olive:#6B8E23`; `--accent-ochre:#CC7722`; `--focus-ring:#008080`; `--overlay-scrim:rgba(0,0,0,0.75)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--primary:#fefefe`; `--secondary:#C0C0C0`; `--bg-primary:#0D0D0D`; `--bg-secondary:#1C1C1C`; `--text-primary:#fefefe`; `--text-secondary:#C0C0C0`; `--text-success:#9CB35C`; `--text-error:#C2506E`; `--border-default:#333333`; `--border-error:#C2506E`; `--border-success:#9CB35C`; `--accent-burgundy:#C2506E`; `--accent-teal:#4DB6AC`; `--accent-olive:#9CB35C`; `--accent-ochre:#E39A52`; `--focus-ring:#4DB6AC`; `--overlay-scrim:rgba(0,0,0,0.8)`
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px` (buttons/cards use `--radius-sm`); `--shadow-sm:0 1px 2px rgba(0,0,0,0.08)`; `--shadow-md:0 6px 16px rgba(0,0,0,0.12)` (dark mode `rgba(0,0,0,0.6)`/`0.7`); `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem,8vw,7rem)`; `--container-max:72rem`; `--z-dropdown:10` (sticky header); `--z-modal:100`; `--z-toast:200`
- motion: `--ease-standard:ease-in-out`; `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:300ms var(--ease-standard)`; hero `.gallery-nav` 300ms opacity/transform crossfade (pause on hover/focus); optional IntersectionObserver fade-up on steps (visible without JS)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Archivo','Avenir','Helvetica Neue',sans-serif` (Archivo 400,500,700 via Google Fonts; substitutes Avenir)
- scale: display `clamp(2.75rem,6vw,4.75rem)` (`--tracking-tight:-0.02em`), h2 `clamp(1.75rem,3.5vw,2.5rem)`, body `1rem`/`1.6` (`--tracking-base:0.02em`), uppercase eyebrows/wordmark (`--tracking-wide:0.12em`)
- icons: Google Material Symbols (Outlined); glyphs: `dark_mode`, `light_mode`, `add`, `remove` (rotates 45deg), `museum`, `verified`, `local_shipping`, `format_quote`, `check`, chevrons

## COMPONENT OVERRIDES
- btn: uppercase label, `--tracking-wide`, weight 500, `--radius-sm`; `.btn--primary` (`--primary` bg, `--bg-primary` text), `.btn--secondary` (transparent, 1px `--border-default`), `.btn--accent` (`--accent-burgundy`, >=4.5:1 label), `.btn--danger` (`--text-error`); focus via `--focus-ring`; active `scale(0.97)`
- card: `--radius-sm`, padding `>=2rem`, 1px `--border-default` + signature Swiss `border-left:1px solid var(--border-default)` hairline; hover `translateY(-2px)` + `--shadow-md`; focus-within border `--accent-teal`; `.skeleton` shimmer for artwork images
- other: clean custom CSS with required classes `.art-grid`, `.art-grid__item`, `.artwork-info-overlay`, `.gallery-nav`, `.gallery-nav__btn--prev`/`--next`; `.artwork-info-overlay` reveals on hover AND `:focus-within` (`#fefefe` text on `linear-gradient(transparent -> var(--overlay-scrim))`); picsum placeholders (`https://picsum.photos/seed/<artwork-name>/1200/1500`, `/96/96` avatars) with `--radius-sm`, `object-fit:cover`, `loading="lazy"` below fold

## SECTIONS
- header: sticky (`--z-dropdown`), hairline bottom border; uppercase `--tracking-wide` wordmark, anchor nav (Features, How It Works, Pricing, FAQ; hidden `<768px`), theme toggle
- hero: `#top`, `min-height:88vh` asymmetric 2-col grid; left: eyebrow, <=12-word display H1, 1-line subline, `.btn--primary` ("View the Collection") + `.btn--secondary` ("Plan a Visit"), uppercase exhibition dates/locations meta row; right: `.art-grid__item` featured artwork + `.artwork-info-overlay` (title, artist, year, medium) + `.gallery-nav` cycling 3 artworks
- features: `#features`, 3 `.card`s each with Material Symbol in distinct accent (`--accent-teal`, `--accent-olive`, `--accent-ochre`): e.g., Curated Exhibitions (`museum`), Certified Authenticity (`verified`), Worldwide Delivery (`local_shipping`)
- how_it_works: `#how-it-works`, 3 steps with oversized thin numerals `01`/`02`/`03`; desktop 3-col with hairline left borders -> mobile stacked with hairline dividers
- testimonials: `#testimonials`, 3 quote cards with `format_quote`, square 64px picsum avatar, name + role, hairline left border
- pricing: `#pricing`, 3 equal-height `.pricing-tier` cards (`align-items:stretch` exception), e.g., Discovery (Free), Collector, Patron; middle `.pricing-tier--featured` has 4px `--accent-burgundy` top border, "Featured" badge, `.btn--accent` (`.btn--secondary` others); CTA click triggers `.is-loading` (~1s) -> `.is-success` ("Request received, we'll be in touch") -> resets after 3s
- faq: `#faq`, 5-6 items (visiting hours/access, acquiring works, shipping & insurance, authenticity certificates, artist submissions, returns) with `add`/`remove` rotating 45deg, `grid-template-rows:0fr -> 1fr`
- cta: `#visit`, inverted Swiss poster panel (`background:var(--text-primary); color:var(--bg-primary)`), override `.cta-panel .btn--primary` (`background:var(--bg-primary); color:var(--text-primary)`), newsletter `.input-group`, secondary link "See opening hours"
- footer: hairline top border, 4 columns (Wordmark + mission + Instagram/Pinterest/YouTube uppercase text links; Visit; Gallery; Legal), bottom dynamic year copyright + "Back to top"

## DO / DONT
- do: separate sections with 1px `--border-default` hairlines; enforce `:focus-within` parity on `.artwork-info-overlay`
- dont: do NOT add any modals or popups (out of scope); no `#ffffff` (use `#fefefe`); no inline `onclick=` handlers; no hover-only overlays
