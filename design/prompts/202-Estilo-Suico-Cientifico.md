# THEME: Scientific Swiss
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: academic, precise, structured, authoritative, flat Minimalism & Swiss; 1px hairline rules, sharp corners, generous whitespace, strict 12-col grid, numbered sections ("01 Features", "02 Process") with uppercase micro-labels; midnight laboratory dark mode
- brand: fictional open-access online scientific publication (e.g., "AXIOM: An Open Scientific Press"); English copy only; realistic researcher names/affiliations; placeholder allowed only for ISSN

## TOKENS
- light: `--primary:#0047AB` (Scientific Blue); `--primary-deep:#0047AB` (fixed CTA band bg in both modes); `--secondary:#006400`; `--bg-primary:#fefefe` (replaces `#FFFFFF`); `--bg-secondary:#EFEFEF`; `--text-primary:#000000`; `--text-secondary:#6C757D` (use >=16px or darken on gray surfaces); `--text-success:#006400`; `--text-error:#8B0000`; `--accent-gold:#FFD700` (highlight marker bg behind black text or chart accent ONLY); `--border-default:#C0C0C0`; `--border-error:#8B0000`; `--border-success:#006400`
- dark: midnight laboratory (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`); `--bg-primary:#0A0A0A`; `--bg-secondary:#161616`; `--text-primary:#fefefe`; `--text-secondary:#A9B0BA`; `--primary:#4D9FFF`; `--primary-deep:#0047AB` (unchanged, pairs with `#fefefe` text); `--text-success:#6FBF73`; `--text-error:#E57373`; `--border-default:#3A3A3A`; lightened `--border-error`/`--border-success` matching text variants
- shape: `--radius-sm:0`; `--radius-md:2px`; `--radius-lg:4px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.06)`; `--shadow-md:0 4px 12px rgba(0,0,0,0.10)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; 12-col CSS Grid macro layout (`max-width:1200px`), Flexbox components
- motion: `--transition-fast:0.15s ease-in-out`; `--transition-normal:0.2s ease-in-out`; `--ease-standard:ease-in-out`; `.link-highlight` 2px `--primary` underline `scaleX` sweep (0.2s); `.text-highlight` `--accent-gold` `background-size` marker sweep; `.chart__bar` grow-on-load; optional IntersectionObserver reveals (0.2s)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Roboto","Helvetica Neue",Arial,sans-serif` (weights 400,500,700,900; substitutes Akzidenz-Grotesk); `--font-mono:"Roboto Mono","Courier New",monospace` (weights 400,500)
- scale: fluid `clamp()` display headings (`letter-spacing:-0.02em` to `-0.04em`); body `line-height:1.6`; uppercase micro-labels (`letter-spacing:0.12em`); data, metrics, prices, and step numbers in `--font-mono`
- icons: Google Material Symbols (Outlined); glyphs: `light_mode`, `dark_mode`, `progress_activity`, `fact_check`, `public`, `analytics`, `check`, `error`, `expand_more`, `close`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg, white text), `.btn--secondary` (transparent, 1px black border), `.btn--ghost`, `.btn--inverse` (white bg, blue text for CTA band), `.btn--danger` (dark red, distinct in both modes); active `scale(0.97)`
- card: sharp corners, `--bg-primary`, 1px `--border-default`, left-aligned text (justified `align-items` exception); hover border shifts to `--primary` + `--shadow-sm` (optional `translateY(-2px)`); `.card--skeleton`, `.empty-state`
- other: verbatim classes `.article-grid`, `.data-table-clean`, `.link-highlight`, `.text-highlight`, `.chart`/`.chart__bar`; optional Citation & Ethics `.modal` (FAQ uses accordion only)

## SECTIONS
- header: sticky, `--bg-primary`, `border-bottom:1px solid var(--border-default)`; text wordmark ("AXIOM: An Open Scientific Press"); anchor nav (Features, Process, Pricing, FAQ) with `.link-highlight`; theme toggle; "Submit Manuscript" `.btn--primary`; mobile hamburger (`--z-dropdown`)
- hero: 12-col grid; ~7-col display headline with `.text-highlight`, eyebrow ("EST. 2026 . OPEN ACCESS . PEER REVIEWED"), subhead, `.btn--primary` ("Submit Your Research") + `.btn--secondary` ("Browse the Archive"); ~5-col data panel with CSS-only `.chart`/`.chart__bar` (`--primary` fill, `--font-mono` axis labels e.g. "Citations 2021-2026") + 3 mono metrics (Impact Factor, Acceptance Rate, Days to First Decision)
- features: `.article-grid` with 3 `.card`s numbered 01-03 (`fact_check`, `public`, `analytics`): Rigorous Peer Review, Open Access Publishing, Structured Data & Metrics + `.link-highlight` "Learn more"
- how_it_works: 3 steps (01 Submit Your Manuscript, 02 Peer Review, 03 Publish & Index); mono numbers (top-aligned exception), 1px connector rules, flex row -> column on mobile
- testimonials: 3 `<blockquote>` + `<cite>` researcher quotes (name, role, affiliation) with initials monogram in 1px-bordered square (no photos)
- pricing: 3 tiers: Researcher (Free), Laboratory ($49/month, 2px `--primary` border + "Recommended" badge), Institution (Custom); `check` icons in `--text-success`; below cards: `.data-table-clean` comparison table (1px rules, mono numerals, stacks on mobile)
- faq: 5-6 Q&As (APCs, CC BY licensing, review timeline, indexing, data policies) in accordion (`expand_more` rotates 180deg)
- cta: full-bleed `--primary-deep` band (`#fefefe` text in both modes); headline ("Publish with precision."), newsletter `.input-group` + `.btn--inverse` ("Subscribed. Check your inbox." / "Enter a valid email address."), `.link-highlight` ("Read the submission guidelines")
- footer: `--bg-secondary`, 1px top border; brand + 1-line mission + ISSN line; 3 `.link-highlight` groups (Journal, Policies, Connect); bottom copyright + Privacy/Terms/Ethics links

## DO / DONT
- do: organize `style.css` with banners in order (`TOKENS`, `BASE`, `LAYOUT`, `COMPONENTS`, `SECTIONS`, `UTILITIES`, `MEDIA QUERIES`); use clean custom CSS (no framework); keep `.article-grid`, `.data-table-clean`, `.link-highlight` verbatim
- dont: no photos, gradients, illustrations, or external/local images; no `#FFFFFF` bg (use `#fefefe`); no `--accent-gold` as light-bg text; no dead `#`-only links
